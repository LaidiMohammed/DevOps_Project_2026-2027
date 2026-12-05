# DevOps Project (2026–2027)

A Python Flask contact-management web application with automated `pytest` tests.
This is the **clean repository** owned by **LaidiMohammed** (repo admin).

Repository: https://github.com/LaidiMohammed/DevOps_Project_2026-2027

## Project structure (base commit)

* `app.py` — Flask application (port 5000)
* `contacts.csv` — contact data storage
* `test_app.py` — 4 pytest tests
* `requirements.txt` — `Flask>=3.0.0`, `pytest>=8.0.0`
* `.gitignore` — ignores `venv/`, `__pycache__/`, `.pytest_cache/`
* `docs/TEAM_INSTRUCTIONS.md` — **instructions for each team member**

Docker files and the CI/CD workflow are **not** in the base commit on purpose:
each teammate adds their own deliverables on their own branch, so the Git history
shows who really did what.

## Team roles

| Member | Role | Branch | Deliverable |
|---|---|---|---|
| LaidiMohammed (repo owner) | Git / repository responsible | `main` | repo creation, base commit, branches, branch protection, PR merges |
| Teammate 1 | CI/CD | `cicd` | `.github/workflows/ci.yml` (tests + Docker build) |
| Teammate 2 | Docker | `docker` | `Dockerfile`, `docker-compose.yml`, `.dockerignore`, `docs/DOCKER.md` |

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
