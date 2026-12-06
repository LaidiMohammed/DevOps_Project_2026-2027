# DevOps Project (2026–2027)

A Python Flask contact-management web application with automated `pytest` tests.
Clean repository owned by **LaidiMohammed** (repo admin).

Repository: https://github.com/LaidiMohammed/DevOps_Project_2026-2027

## Project structure

* `app.py` — Flask application (port 5000)
* `contacts.csv` — contact data storage
* `test_app.py` — 4 pytest tests
* `requirements.txt` — `Flask>=3.0.0`, `pytest>=8.0.0`
* `.gitignore` — ignores `venv/`, `__pycache__/`, `.pytest_cache/`
* `Dockerfile` — Docker image definition (`python:3.13-slim`)
* `docker-compose.yml` — Compose service (`web`, port 5000:5000, CSV bind mount)
* `.dockerignore` — keeps local junk out of the Docker build context
* `docs/DOCKER.md` — Docker setup documentation
* `docs/TEAM_INSTRUCTIONS.md` — instructions for each team member

The CI/CD workflow is added by the CI/CD member on the `cicd` branch; each teammate
adds their own deliverable on their own branch so `git log` shows who did what.

## Team roles

| Member | Role | Branch | Deliverable / status |
|---|---|---|---|
| LaidiMohammed | Git / repository responsible | `main` | repo creation, base commit, branch protection, PR merges — done |
| Daira Islam (`dairaislem06-netizen`) | Docker | `docker` | `Dockerfile` + `docker-compose.yml` (PRs #1, #2 merged), docs — done |
| djawedch | CI/CD | `cicd` | `.github/workflows/ci.yml` (tests + Docker build) — in progress |

**Read `docs/TEAM_INSTRUCTIONS.md` before starting.**

## Local setup (Windows PowerShell)

```powershell
git clone https://github.com/LaidiMohammed/DevOps_Project_2026-2027.git
cd DevOps_Project_2026-2027
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
pytest                     # expected: 4 passed
python app.py              # http://127.0.0.1:5000
deactivate
```

Linux/macOS: `python3 -m venv venv`, `source venv/bin/activate`.

# Docker Setup

This project is containerized using a `Dockerfile` (`python:3.13-slim`), running `app.py` on port `5000` with persistent CSV storage.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)

## File

- `Dockerfile` — Builds the `python:3.13-slim` image, installs dependencies from `requirements.txt`, copies `app.py` and `contacts.csv`, exposes port `5000`, and configures a health check on `http://127.0.0.1:5000/`.

## Build and Run

1. Build the Docker image:

```bash
docker build -t annuaire-contacts:latest .
```

2. Run the container with `contacts.csv` mounted for persistence:

- **Linux / macOS / Git Bash:**
  ```bash
  docker run -d \
    --name annuaire-contacts \
    -p 5000:5000 \
    -v "$(pwd)/contacts.csv:/app/contacts.csv" \
    --restart unless-stopped \
    annuaire-contacts:latest
  ```
- **Windows PowerShell:**
  ```powershell
  docker run -d --name annuaire-contacts -p 5000:5000 -v "${PWD}/contacts.csv:/app/contacts.csv" --restart unless-stopped annuaire-contacts:latest
  ```

3. Open the application in your browser:

```text
http://localhost:5000
```

### Useful Docker Commands

- View logs:
  ```bash
  docker logs -f annuaire-contacts
  ```
- Check container status and health:
  ```bash
  docker ps
  ```
- Stop and remove the container:
  ```bash
  docker stop annuaire-contacts
  docker rm annuaire-contacts
  ```

## Persistence & Health Check

- **Data persistence:** Host `./contacts.csv` is bind-mounted to `/app/contacts.csv` in the container, so contact changes persist even if you stop, remove, and recreate the container. Make sure `contacts.csv` exists as a file on the host before starting the container.
- **Health check:** Docker polls `http://127.0.0.1:5000/` every `30s` (with a `5s` timeout, `5s` start period, and `3` retries).

# Docker Setup

This project is containerized using Docker and Docker Compose (`python:3.13-slim`), running `app.py` on port `5000` with persistent CSV storage.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/) (included with Docker Desktop)

## Files

- `Dockerfile` — Builds the `python:3.13-slim` image, installs dependencies from `requirements.txt`, copies `app.py` and `contacts.csv`, exposes port `5000`, and configures a health check on `http://127.0.0.1:5000/`.
- `docker-compose.yml` — Defines the `web` service (`annuaire-contacts`), maps port `5000:5000`, mounts `./contacts.csv` into `/app/contacts.csv`, sets `restart: unless-stopped`, and configures the container health check.

## Run with Docker Compose (Recommended)

Build and start the container in the background:

```bash
docker compose up -d --build
```

The application will be available at:

```text
http://localhost:5000
```

### Useful Docker Compose Commands

- View logs:
  ```bash
  docker compose logs -f
  ```
- Check container status and health:
  ```bash
  docker compose ps
  ```
- Stop and remove the container:
  ```bash
  docker compose down
  ```

## Run with Docker CLI (Alternative)

Build the image:

```bash
docker build -t annuaire-contacts:latest .
```

Run the container with `contacts.csv` mounted for persistence:

```bash
docker run -d \
  --name annuaire-contacts \
  -p 5000:5000 \
  -v "$(pwd)/contacts.csv:/app/contacts.csv" \
  --restart unless-stopped \
  annuaire-contacts:latest
```

## Persistence & Health Check

- **Data persistence:** Host `./contacts.csv` is bind-mounted to `/app/contacts.csv` in the container, so contact changes persist across container restarts. Make sure `contacts.csv` exists as a file on the host before starting the container.
- **Health check:** Docker polls `http://127.0.0.1:5000/` every `30s` (with a `5s` timeout, `5s` start period, and `3` retries).
