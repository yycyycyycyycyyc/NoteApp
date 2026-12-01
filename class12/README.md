# Class 12 - Change the locks, take back the keys (secrets, permissions, Docker)

## Student

- Yuchen Ye (叶与陈) - 2023901708

## What this class asks

Not "how do I close the door" - six classes did that - but: **if one bug gets through anyway, how
much does the attacker get?** Three flaws, one answer: secret in Git history (#12), loose Linux
permissions (#6), insecure container (#13).

## Part 1 - What Git remembers

`web/config.py` was added early and "moved out of the code" on 9 September 2026:

```
$ git log --diff-filter=D --name-only --pretty=format:'%h %ad %s' --date=short -- '*config*'
aac1eb6 2026-09-09 Move config to environment variables
web/config.py
```

The file is gone from the working tree, and still readable from history:

```
$ git show 9f1e9fe:web/config.py        # the commit that added it
# Central configuration for NotesApp.
DB_HOST = "db"           DB_NAME = "notesapp"          DB_USER = "notesapp"
POSTGRES_PASSWORD = "notesapp_pg_p••••••"
JWT_SECRET = "s3cr••"
SECRET_KEY = "dev-sess••••••"
```

`git show aac1eb6^:web/config.py` prints the same bytes - the parent of the commit that deleted it
is the last commit that still had it.

**The values are truncated here on purpose.** A report that reprints a secret puts it straight back
into Git - which is the flaw this class is about. That the command works is proved by the three locks
being changed below, not by reprinting what they used to be.

**Checkpoint:** deleting the file added a page saying "deleted". The old page is still in the
notebook, and in every clone anyone ever made.

And it was moved, not removed - the old password was still live in the current tree:

```
$ git grep -n "<old-db-password>"
docker-compose.yml:7    POSTGRES_PASSWORD: <old-db-password>        # db
docker-compose.yml:25   POSTGRES_PASSWORD: <old-db-password>        # web
web/Dockerfile:17       printf 'DB_PASSWORD=<old-db-password>\n' > /app/config.env
web/app.py:35           os.environ.get("POSTGRES_PASSWORD", "<old-db-password>")
```

(Run with the real string; written as a placeholder here for the reason above.)

Four lines in three files - plus one I did not expect: the Dockerfile **wrote the password into
`/app/config.env` at build time**, so every image carried a copy of it as well.

### My own secret from Class 7

My `JWT_SECRET` is **not** in Git: `docker-compose.yml` reads `${JWT_SECRET:?...}` and the value has
always lived in the local, Git-ignored `.env`. Verified:

```
$ git log --all --oneline -- .env        # (empty - never committed)
$ git grep -nE "JWT_SECRET *= *['\"][A-Za-z0-9]{32,}"   # (no hardcoded strong secret)
```

So this key is not burned - but it is still replaced below, because the point of the class is that
the lock, not the hiding place, is what protects you.

### gitleaks (not installed here)

Not available on the machine I used; the lab notes it would report "no leaks found" on the original
app because the old values look like ordinary words. A clean scan is not proof -
`git grep` for known values is the reliable check.

## Part 2 - Change the locks

Three new secrets, generated with `secrets.token_urlsafe` / `token_hex`, written **only** to `.env`:

| Name | Old value (public) | New |
|---|---|---|
| `POSTGRES_PASSWORD` | the leaked one (live in 4 lines) | random, 24 bytes url-safe |
| `JWT_SECRET` | `s3cr••` (public since 9 Sept) | random, 32 bytes hex |
| `SECRET_KEY` | the leaked one | random, 32 bytes hex |

`git check-ignore -v .env` → `.gitignore:13:.env`, and `git status` never lists it. `.env.example`
is committed with the five **names and no values**.

`docker-compose.yml` now reads all of them from the environment and refuses to start without them:

```yaml
POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Set POSTGRES_PASSWORD in .env (see .env.example)}
```

`web/app.py` keeps no default for any of the three - a secret in code is a secret in Git:

```python
def _required_secret(name: str) -> str:
    value = os.environ.get(name)
    if not value:
        raise RuntimeError(f"{name} is not set. Put it in .env (see .env.example) - never in code.")
    return value

DB_PASSWORD = _required_secret("POSTGRES_PASSWORD")
JWT_SECRET = _required_secret("JWT_SECRET")
SECRET_KEY = _required_secret("SECRET_KEY")
```

Proved it fails closed:

```
$ env -u POSTGRES_PASSWORD -u JWT_SECRET -u SECRET_KEY python3 -c "import app"
RuntimeError: POSTGRES_PASSWORD is not set. Put it in .env (see .env.example) - never in code.
```

### The lock on the database itself

A new value in `.env` does not change the password stored **inside PostgreSQL**. It has to be
altered once (run this on the machine with Docker, with the value from your `.env`):

```bash
docker compose exec -T db psql -U notesapp -d notesapp \
  -c "ALTER ROLE notesapp WITH PASSWORD '$(grep '^POSTGRES_PASSWORD=' .env | cut -d= -f2-)';"
docker compose up -d --build
```

Then the old, public password must be refused - `FATAL: password authentication failed for user
"notesapp"` - while the page still opens (everyone is logged out, because `SECRET_KEY` changed;
that is expected).

I could not run this step: the machine used for this lab has no Docker and no PostgreSQL server.
The command is recorded here rather than claimed as executed.

### The Class 3 / Class 4 keys

`COMMENT_ENCRYPTION_KEY` and `EXPORT_HMAC_KEY` are moved to `.env` **with their existing values
unchanged** - replacing the class 3 key would make every stored grade comment undecryptable, and the
class 4 key would invalidate every signature. In real life you would decrypt and re-encrypt
everything first. (On this machine the two keys were test values, since the real `.env` is local and
Git-ignored.)

## Part 3 - Take back the keys

Found, before the fix:

| What | Evidence |
|---|---|
| The app is **root** | no `USER` directive in `web/Dockerfile` |
| Two files with passwords are **world-writable** | `chmod -R 0777 /var/log/notesapp /app/backups`, `chmod 0666 /app/config.env` |
| The Docker socket of the host is mounted | `- /var/run/docker.sock:/var/run/docker.sock` |
| The whole project tree is mounted | `- .:/host` |
| The database is published to the network | `ports: - "5432:5432"` |

The socket is the serious one: a program that can talk to it can start **any** container with **any**
folder of the host inside. In this lab, seeing the file is the whole proof - we stop there.

Fixed in `web/Dockerfile`:

```dockerfile
RUN useradd --create-home --uid 10001 notesapp \
    && mkdir -p /var/log/notesapp \
    && touch /var/log/notesapp/app.log \
    && chown -R notesapp:notesapp /var/log/notesapp \
    && chmod 700 /var/log/notesapp \
    && chmod 600 /var/log/notesapp/app.log

# /app stays owned by root: the app can read its code but cannot rewrite it.
USER notesapp
```

Three changes in one block: not root; the log is `rw-r-----` for its owner only; and `config.env` and
`backups/users_backup.sql` are **not created at all** - a file that does not exist cannot leak.
`/app` is deliberately *not* chowned: the app does not need to write its own code.

Fixed in `docker-compose.yml`: the whole `volumes:` block under `web` is gone (no socket, no `/host`),
and the `db` service now `expose`s 5432 instead of publishing it - the app talks to `db` over
Docker's own network, so the database has no street door.

## Part 4 - Prove it

What I could verify on this machine (no Docker):

| Check | Result |
|---|---|
| Every tracked file, grepped for the old DB password | none |
| Every tracked file, grepped for the old session key | none |
| `.env` visible to Git | no - `git check-ignore` matches `.gitignore:13` |
| `git status` | only the intended files; no `.env` |
| App refuses to boot without the three secrets | `RuntimeError: POSTGRES_PASSWORD is not set` |
| Full test suite | **13 tests, OK** |
| Login as alice, see her grades | `200`, "My grades" |
| Login as prof.turing, save a grade | `302`, saved |
| Login as admin, ping `127.0.0.1` | `200`, `bytes from 127.0.0.1` |
| Export CSV, verify its HMAC | `200`, `Valid` |

The container-side checkpoints (`id` → `uid=999/10001(notesapp)`, the four `No such file or
directory`, `touch` → `Permission denied`) need a real container and are the one part left to run on
the machine with Docker:

```bash
docker compose up -d --build
docker compose exec web id
docker compose exec web ls -la /var/log/notesapp/app.log /app/config.env /app/backups/users_backup.sql
docker compose exec web touch /app/app.py
```

Expected: `uid=10001(notesapp)`; four `No such file or directory`; `Permission denied`.

What is left for the practical: `ALTER ROLE` once (above), then the browser check as alice,
prof.turing and admin.

### A note on `s3cr3t`

`git grep s3cr3t` still finds it in `class7/README.md` and `web/tests/test_jwt_security.py`. That is
deliberate: it appears as a **rejected** forgery vector - the test proves a token signed with the old
secret now returns `401`. A burned secret is fine to mention; what matters is that it opens nothing.

## The lesson

You cannot take a secret back - Git only adds pages, and every clone has the whole notebook. So a
leaked secret is not fixed by deleting it, only by **changing the lock** so the old key is worthless.
And because you will never close every door, decide now what stands behind it: this app needs one
small user that can write one log file - not root, not a socket to the whole machine.
