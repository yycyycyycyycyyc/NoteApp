FROM python:3.11-slim

WORKDIR /app

# iputils-ping so the admin "test the server" tool can actually ping a host.
RUN apt-get update && apt-get install -y --no-install-recommends iputils-ping \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . /app

# Least privilege (flaws #6 / #13 fixed):
#  - a dedicated user that is NOT root (uid 10001);
#  - the log is owned by that user and open to its owner only (0600);
#  - no config.env and no password backup exist at all - a file that does not exist
#    cannot leak. Secrets arrive as environment variables from .env at run time.
RUN useradd --create-home --uid 10001 notesapp \
    && mkdir -p /var/log/notesapp \
    && touch /var/log/notesapp/app.log \
    && chown -R notesapp:notesapp /var/log/notesapp \
    && chmod 700 /var/log/notesapp \
    && chmod 600 /var/log/notesapp/app.log

# /app stays owned by root: the app can read its code but cannot rewrite it.
USER notesapp

EXPOSE 5000

CMD ["sh", "-c", "python migrate_comments.py && exec python app.py"]
