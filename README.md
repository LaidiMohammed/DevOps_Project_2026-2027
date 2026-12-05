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

## Docker

Full instructions are in `docs/DOCKER.md`.

```bash
docker compose up -d --build     # build and start
docker compose ps                # status / health
docker compose logs -f           # follow logs
docker compose down              # stop and remove
```

The app is then available at http://localhost:5000. `contacts.csv` is bind-mounted so
contact changes persist across container restarts. The health check polls `/` every 30s.

## CI/CD

The CI/CD member adds `.github/workflows/ci.yml` on the `cicd` branch. It runs on every
`push` and `pull_request`: a `test` job (venv + `pip install -r requirements.txt` +
`pytest`) followed by a `docker-build` job (`needs: test`) that builds the image.
A green check on the PR is the proof.
