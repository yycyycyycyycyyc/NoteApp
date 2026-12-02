# Class 13 - Count the tries (brute force and rate limiting)

## Student

- Yuchen Ye (叶与陈) - 2023901708

## What this class asks

Nine flaws are closed and the front door is still a password. Today Eve does not pick the lock - she
tries keys, one after another, and NotesApp answers every time, as fast as it can. Flaw #5: no rate
limiting.

Two attacks, then a counter per account and a counter per address - and a real login must still work.

## The hand-in

```
RATE LIMIT - NotesApp flaw #5 closed
Attack 1:  admin password found after 147 tries, in 0.5 seconds
Attack 2:  4 accounts opened with the one password "teach123"
Fix 1:     counter per account   -> guess.py answers: 200 x 5 , 429 x 195
Fix 2:     counter per address   -> spray.py: FOUND 0 accounts
Proof:     real alice login                 -> 302 (expect: 302)
           alice, right password, blocked   -> 429 (expect: 429)
The price: Eve cannot read alice's grades, but she can keep alice out of her own account for minutes
           at a time - the wait doubles with every burst - from anywhere, for five wrong passwords.
```

## Part 1 - Two ways to guess

**Prediction, written before running.** I expected C: the server answers every one. There is nothing
in the login path that remembers anything between two requests - the class 12 log shows the app
*writes* every failure, which is evidence that it saw them and did nothing with them.

### 1b. Many keys, one door

```
$ python3 guess.py admin passwords.txt
try 146  admin12         -> 200
try 147  admin123        -> 302

147 tries in 0.5 seconds. Answers: {200: 146, 302: 1}
FOUND: admin / admin123
```

147 of 200. **Half a second** for the whole list, because every wrong try is a plain string compare -
the account was still stored in clear text, so no Argon2 work was done on a failed attempt. (Once
`admin123` succeeds, the password is upgraded to Argon2 and the *next* run against that account costs
about 10 seconds instead of 0.5 - slow, but still found.)

### 1c. The notebook nobody reads

```
$ grep -c "login failure username='admin'" /var/log/notesapp/app.log
146
$ grep "login failure username='admin'" ... | awk '{print $1, $2}' | sort -u
2026-12-02 23:06:18      # a single second
```

146 lines, one second. The app saw everything, wrote everything down, and did nothing.

### 1d. One key, many doors

**Prediction:** 4 - the teachers share `teach123` in the seed data, so one password should open all of
them and none of the students.

```
$ python3 spray.py teach123 users.txt
35 accounts, one try each, in 0.8 seconds. Answers: {200: 31, 302: 4}
FOUND: 4 accounts open with 'teach123': ['prof.hopper', 'prof.knuth', 'prof.lovelace', 'prof.turing']
```

Four teachers, under a second, and each of those accounts collected **one** wrong try. The per-account
counter I add next will never see this attack: nothing is repeated.

## Part 2 - Count the tries, per account

A small in-memory notebook: for each key, the timestamps of the recent wrong tries; tries older than
`WINDOW` seconds are forgotten first, so the block lifts by itself.

```python
MAX_TRIES = 5       # wrong tries allowed for one account...
WINDOW = 60         # ...in this many seconds
_tries = {}

def recent_tries(key):
    now = time.time()
    _tries[key] = [t for t in _tries.get(key, []) if now - t < WINDOW]
    return _tries[key]
```

The check goes **before** the password is looked at, so a blocked request costs no Argon2 work; the
count goes where the failure is logged (the shipped code adds the doubling wait from the optional
section at the end on top of this):

```python
user_key = "user:" + username
if len(recent_tries(user_key)) >= MAX_TRIES:
    log(f"login blocked username={username!r}")
    error = "Too many attempts. Wait one minute."
    return render_template("login.html", error=error), 429
...
recent_tries(user_key).append(time.time())
log(f"login failure username={username!r}")
```

```
$ python3 guess.py admin passwords.txt
200 tries in 0.4 seconds. Answers: {200: 5, 429: 195}
Not found.
```

Tries 1-5 answer `200`, from try 6 `429`. Try 147 was the right password and the server never looked
at it.

```
$ python3 spray.py teach123 users.txt
35 accounts, one try each, in 0.7 seconds. Answers: {429: 1, 200: 30, 302: 4}
FOUND: 4 accounts open with 'teach123': [...]
```

Still four. The one `429` is `admin`, left blocked by the attack just before. **The per-account counter
is blind to spraying** - that is the point of the next part.

## Part 3 - Count the tries, per address

A second key: the address the tries come from. Both limits are checked, both are counted.

```python
MAX_TRIES_IP = 20   # a whole classroom can share one address
ip_key = "ip:" + (request.remote_addr or "")
if (len(recent_tries(user_key)) >= MAX_TRIES
        or len(recent_tries(ip_key)) >= MAX_TRIES_IP):
```

Why 20 and not 5: thirty students sit behind one school address and two of them will mistype a
password. A per-address limit lower than the per-account one would lock the classroom.

```
$ python3 spray.py teach123 users.txt
35 accounts, one try each, in 0.1 seconds. Answers: {200: 20, 429: 15}
FOUND: 0 accounts open with 'teach123': []
```

Twenty doors, then the twenty-first is refused. The teachers sit after position 20 in the list, so Eve
never reaches them - and on the way she is now visible in the log.

## Part 4 - Prove it, and see the price

The counters live in memory, so a restart forgets them - that is also how I test "wait one minute"
without waiting 60 seconds of real time (I then let the minute run out properly as well).

```
real alice login (fresh process)          -> 302   the door still opens for the right key
Eve guesses alice, 200 passwords          -> {200: 5, 429: 195}, Not found
alice, right password, from her address   -> 429   Eve locked alice out
bob, right password                       -> 302   untouched
alice, one minute later                   -> 302   the lock opens by itself
```

`grep "login blocked"` shows the app saying it, in the log, at the moment it refused:

```
2026-12-02 23:06:57 login blocked username='alice'
```

**The price:** the counter does not know who is typing. Five wrong passwords per minute per account is
enough for Eve to keep alice out of her own account - indefinitely, if she is patient - while never
learning alice's password. That is why the block has to expire by itself - and why a *correct* login
clears it (see the optional part): a lock that never lifts is not a fix, it is a second flaw.

For the same reason, one improvement suggests itself (the optional part of the lab): key the per-account
counter on `username + "@" + address`. Then Eve only locks alice out from Eve's own address - and an
attacker with a thousand addresses gets the old behaviour back, which is exactly why the per-address
limit has to exist as well.

## What changed

`web/app.py` only: the `recent_tries` block above `@app.route("/login")`, the two-key check just under
the two `request.form.get` lines, and two `append` calls above the existing failure log line. The
optional part adds `_cooldown`, `_strikes`, `wait_seconds`, `blocked_for`, `start_cooldown`, and clears
the debt on a successful login.

One detail worth noting: the class 11 CSRF hook already skips the login endpoint
(`request.endpoint != "login"`), because an anonymous client has no session token yet. So the lab's
scripts could POST to `/login` unchanged - otherwise every try would have answered `400` before
reaching the password check.

The three lab files (`passwords.txt`, `guess.py`, `spray.py`) and `users.txt` are not in the repository.

## Optional - making the lock harder to use against alice

A flat one-minute block is a metronome: Eve waits it out and comes back at exactly the same rate. So
the wait doubles after each burst, and a correct login pays the debt off.

```python
MAX_WAIT = 3600
_cooldown = {}   # key -> the moment the current block ends
_strikes = {}    # key -> how many blocks this key has collected

def wait_seconds(key):
    return min(WINDOW * (2 ** _strikes.get(key, 0)), MAX_WAIT)
```

Measured with the window shrunk to 2 seconds so the growth is visible in real time (the shipped value
is 60), five bursts of five wrong tries each:

| burst | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| wait, window 2 s | 2 s | 4 s | 8 s | 16 s | 32 s |
| wait, window 60 s | 1 min | 2 min | 4 min | 8 min | 16 min |

At 60 s the fifth burst already blocks for a quarter of an hour and the sixth is capped at one hour.
Eve's 200-password list is 20 bursts: **flat minute = 20 minutes total; doubling = about 21 hours** for
the same list. After one bad morning, alice's own account is worth a 32-minute wait - the price of the
design, now paid by the wrong person.

Two checks on the backoff itself:

```
first burst after a fresh start   -> 200 x 5, 429 x 195   (the required checkpoint still holds)
same run again, immediately       -> 200 x 429            (the cooldown outlives the window)
alice logs in correctly           -> 302, then the next burst waits 2 s again, not 64
```

The last line is the one that matters: `_strikes` and `_cooldown` for that account are dropped on a
successful login, so the debt is not permanent.

**The variant I tested and did not ship**: keying the account counter on
`username + "@" + address`. Eve then locks alice out only from her own address, so alice can still get
in - which is exactly the trap. Eve with a thousand addresses gets the old behaviour back, which is why
the per-address counter must stay. The flat-username key is the conservative choice: it protects the
account even when the attacker moves.

---

## How this was run

No Docker and no PostgreSQL on the machine used, so the app ran against a small SQLite compatibility
layer with the same `%s` placeholder API; Flask routing, Argon2 and the templates are the real ones.
The "before" numbers come from a checkout of the tree before this change, the "after" numbers from the
fixed tree - same database seed, fresh counters for each run. To keep the per-address limit honest,
Eve's guesses were sent from `127.0.0.2` and alice's own login from `127.0.0.1`, so the two addresses
are genuinely different.

## The lesson

Weak passwords are not fixed by counting - counting makes guessing *slow*, and slow is what buys you
time: time for a human to notice, time for a strong password to stay safe. A counter that cannot tell
who is typing also becomes a weapon, so every limit needs a way out. Authentication is not one good
check; it is a set of costs, paid by the attacker more than by the user.
