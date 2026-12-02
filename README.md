# NotesApp

## Student

Yuchen Ye

A small grades application used throughout the Computer Security course. Teachers
record grades and comments for their classes, students read their own grades, and an
admin manages users and classes.

## Run it

You need Docker with the Compose plugin.

```
git clone https://github.com/yycyycyycyycyyc/NoteApp.git notesapp
cd notesapp
cp .env.example .env      # create it first, then fill in POSTGRES_PASSWORD and SECRET_KEY
python3 create_comment_key.py
python3 create_export_key.py
python3 create_jwt_secret.py
docker compose up
```

The first start builds the image, launches PostgreSQL, and loads the seed data
automatically. Startup also migrates any legacy plaintext comments to AES-GCM ciphertext. The generated keys remain in the Git-ignored `.env` file. When it is ready, open:

```
http://localhost:8080
```

## Test accounts

| Role    | Username      | Password   |
|---------|---------------|------------|
| Student | `alice`       | `alicepw`  |
| Teacher | `prof.turing` | `teach123` |
| Admin   | `admin`       | `admin123` |

(There are ~30 students in total; each student's password is their username + `pw`,
e.g. `bob` / `bobpw`.)

## Stack

- Python 3.11 + Flask (server-rendered Jinja2 pages and a small JSON API)
- PostgreSQL 15
- Docker Compose (`web` and `db` services)

## Coursework

- [Class 2 exploration and initial threat model](class2/README.md)
- [Class 3 symmetric encryption lab](class3/README.md)
- [Project 1 threat model](project1/README.md)
- [C3 encrypted grade comments](comment-encryption.md)
- [C4 HMAC-protected CSV exports](hmac-export.md)
- [C5a HTTPS traffic audit](class5/README.md)
- [C5b password storage audit](class5/password-audit/README.md)
- [Class 7 JWT login fix](class7/README.md)
- [Class 8 IDOR access-control fix](class8/README.md)
- [Class 6 forged-token lab (JWT alg:none and a guessable secret)](class6/README.md)
- [Class 9 injection fix (SQL injection and command injection)](class9/README.md)
- [Class 10 stored XSS fix](class10/README.md)
- [Class 11 CSRF fix](class11/README.md)
- [Class 12 secrets, permissions and container hardening](class12/README.md)
- [Class 13 rate limiting (brute force and credential stuffing)](class13/README.md)

To run the HTTPS lab configuration on Windows:

```powershell
.\generate-https-certificate.ps1
docker compose -f docker-compose.yml -f docker-compose.https.yml up -d --build
```

Open `https://localhost:8443`; plain HTTP on `http://localhost:8080` redirects to HTTPS.

## Reset

```
docker compose down -v   # wipes the database volume
docker compose up        # reloads the seed data
```

## Updating your fork

The course repository is sometimes updated. Your fork does **not** update by itself.
To pull the latest changes into your fork:

**Easiest (GitHub website):** open your fork, and if it says *"This branch is behind
KristenPire/NoteApp"*, click **Sync fork → Update branch**. Then, in your local clone:

```
git pull
```

**Command line (keeps your own commits):**

```
git remote add upstream https://github.com/KristenPire/NoteApp.git   # once
git fetch upstream
git merge upstream/main
git push
```

Then **rebuild**, because the app code is baked into the Docker image:

```
docker compose up --build
```

A plain `docker compose up` would keep running the old image.
