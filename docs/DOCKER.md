# Docker Setup

The Flask contact app is containerized with a `Dockerfile` based on `python:3.13-slim`
and can be run with Docker Compose. It listens on port **5000** and stores contacts in
`contacts.csv`.

Docker artifacts added by **Daira Islam (`dairaislem06-netizen`)** in PRs #1 and #2.
This file was added during documentation cleanup; the Dockerfile and compose file are hers.

## Prerequisites

* [Docker](https://docs.docker.com/get-docker/)
* [Docker Compose](https://docs.docker.com/compose/install/) (included with Docker Desktop)

## Files

* `Dockerfile` — base image `python:3.13-slim`; sets `PYTHONDONTWRITEBYTECODE=1`,
  `PYTHONUNBUFFERED=1`, `PIP_NO_CACHE_DIR=1`; `WORKDIR /app`; copies and installs
  `requirements.txt` first (Docker layer caching); copies `app.py` and `contacts.csv`;
  exposes `5000`; adds a health check; runs `python app.py`.
* `docker-compose.yml` — service `web`, builds from the local Dockerfile, image
  `annuaire-contacts:latest`, port mapping `5000:5000`, bind mount
  `./contacts.csv:/app/contacts.csv`, `restart: unless-stopped`, health check.
* `.dockerignore` — excludes `venv/`, `__pycache__/`, `.pytest_cache/`, `.git/`,
  `docs/` and `*.md` from the build context.

## Run with Docker Compose (recommended)

```bash
docker compose up -d --build
docker compose ps          # status and health
docker compose logs -f     # follow logs
docker compose down        # stop and remove
```

Open http://localhost:5000.

## Run with Docker CLI (alternative)

```bash
docker build -t annuaire-contacts:latest .
docker run -d --name annuaire-contacts -p 5000:5000 \
  -v "$(pwd)/contacts.csv:/app/contacts.csv" \
  --restart unless-stopped annuaire-contacts:latest
```

Windows PowerShell volume syntax: `-v "${PWD}/contacts.csv:/app/contacts.csv"`.

## Persistence and health check

* The host `./contacts.csv` is bind-mounted to `/app/contacts.csv`, so contact changes
  survive container restarts. The file must exist on the host before starting.
* The health check polls `http://127.0.0.1:5000/` every 30s (5s timeout, 5s start period,
  3 retries). `docker compose ps` should show the container as healthy.
