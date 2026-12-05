# Team Instructions — clean repository

Repo: https://github.com/LaidiMohammed/DevOps_Project_2026-2027 (public, owner: LaidiMohammed)

The old repository had messy commits, so we restarted clean. **Base commit contains only
the Flask app + tests + this instruction file.** Each member adds their own part on their
own branch and opens a Pull Request. This way `git log` shows exactly who did what — which
is what the teacher checks.

## Golden rules for everyone

1. **Never commit directly to `main`.** Work on your own branch and open a PR.
2. **Never overwrite `README.md` with a different document.** Add docs under `docs/`.
3. **Do not push `venv/`, `__pycache__/` or `.pytest_cache/`** — `.gitignore` handles them.
4. After your PR is merged, run `git switch main` + `git pull`.
5. If your branch was created before a merge, update it first:
   `git switch main && git pull && git switch <your-branch> && git merge main`.

---

## 1. Git owner / responsible — LaidiMohammed (already done)

Done in the base setup:

```bash
gh repo create DevOps_Project_2026-2027 --public --description "..."
git clone https://github.com/LaidiMohammed/DevOps_Project_2026-2027.git
# added app.py, contacts.csv, requirements.txt, test_app.py, .gitignore, README.md, docs/TEAM_INSTRUCTIONS.md
git add .
git commit -m "Initial commit: Flask app, pytest suite and team instructions"
git push origin main
# created the two role branches from main:
git branch cicd
git branch docker
git push origin cicd
git push origin docker
```

Still to do by the owner (admin only):

* Add the two teammates as collaborators: GitHub → Settings → Collaborators → Add people,
  or `gh api -X PUT repos/LaidiMohammed/DevOps_Project_2026-2027/collaborators/USERNAME`.
* Enable branch protection on `main`: Settings → Branches → Add rule for `main`:
  * Require a pull request before merging
  * Require status checks to pass → after CI is merged, select `test` and `docker-build`
  * Do not allow bypassing / force pushes
* Review and merge PRs from `cicd` and `docker` (merge `docker` first, then `cicd`).
* Add the teacher as a collaborator if the project must stay private; this repo is public
  so the teacher can just open the URL.

What to say to the teacher: *"I created the repository, made the initial commit with the
app and tests, created the two role branches, enabled branch protection on `main`, and
merged the PRs."*

---

## 2. CI/CD member — Teammate 1 (branch `cicd`)

Your mission: add a GitHub Actions workflow that tests the app **and** builds the Docker
image after the Docker teammate's work is merged.

```bash
git clone https://github.com/LaidiMohammed/DevOps_Project_2026-2027.git
cd DevOps_Project_2026-2027
git switch cicd
# If the branch does not exist locally: git switch -c cicd origin/cicd
```

Create `.github/workflows/ci.yml` with this content (write it yourself, then commit):

```yaml
name: CI

on:
  push:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository
        uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: pip
      - name: Create virtual environment
        run: python -m venv venv
      - name: Install dependencies
        run: |
          source venv/bin/activate
          pip install -r requirements.txt
      - name: Run tests
        run: |
          source venv/bin/activate
          pytest

  docker-build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository
        uses: actions/checkout@v4
      - name: Build Docker image
        if: hashFiles('Dockerfile') != ''
        run: docker build -t annuaire-contacts:latest .
```

Important details to understand (the teacher will ask):

* `on: [push, pull_request]` → CI runs on every push and on every PR **before** merge.
* `test` job: checkout → Python 3.11 → venv → `pip install -r requirements.txt` → `pytest`.
  Expected: **4 passed**. A failed test makes the job fail and blocks the PR.
* `docker-build` has `needs: test` → it only starts if tests passed. This is how CI and
  Docker connect.
* `if: hashFiles('Dockerfile') != ''` → the build step is skipped if the Dockerfile does
  not exist yet on your branch. **`hashFiles()` must be on a step, not a job** — putting
  it in a job-level `if` makes GitHub reject the whole workflow file.
* `ubuntu-latest` is a fresh GitHub-hosted runner; that is why dependencies are installed
  on every run.

Then:

```bash
git add .github/workflows/ci.yml
git commit -m "Add GitHub Actions CI workflow"
git push origin cicd
gh pr create --base main --head cicd --title "CI/CD: add GitHub Actions pipeline" --body "Runs pytest and builds the Docker image after tests pass"
```

Check your PR: `gh pr checks <number>` → both jobs green.
After the Docker PR is merged, re-run to see `docker build` actually execute.

What to say to the teacher: *"I wrote the GitHub Actions workflow. It triggers on push and
pull request, runs the 4 pytest tests, and then builds the Docker image only if the tests
passed. A green check on the PR is the proof."*

---

## 3. Docker member — Teammate 2 (branch `docker`)

Your mission: containerize the app. **Branch only from the current `main`** and only ADD
files — never delete `app.py`, `requirements.txt`, `test_app.py`, `contacts.csv` or
`.gitignore`, and never replace the root `README.md`.

```bash
git clone https://github.com/LaidiMohammed/DevOps_Project_2026-2027.git
cd DevOps_Project_2026-2027
git switch docker
# If your local branch is outdated: git switch main && git pull && git switch docker && git merge main
```

Create these files:

**`Dockerfile`**
```dockerfile
FROM python:3.13-slim
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py contacts.csv ./
EXPOSE 5000
HEALTHCHECK --interval=30s --timeout=5s --start-period=5s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/')" || exit 1
CMD ["python", "app.py"]
```

**`docker-compose.yml`**
```yaml
services:
  web:
    build:
      context: .
      dockerfile: Dockerfile
    image: annuaire-contacts:latest
    container_name: annuaire-contacts
    ports:
      - "5000:5000"
    volumes:
      - ./contacts.csv:/app/contacts.csv
    environment:
      - PYTHONUNBUFFERED=1
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/')"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 5s
```

**`.dockerignore`**
```
venv/
__pycache__/
.pytest_cache/
.git/
docs/
*.md
```

**`docs/DOCKER.md`** — your own documentation: prerequisites, files explained, commands,
port 5000, CSV bind mount (persistence), health check.

Commands to verify and submit:

```bash
docker build -t annuaire-contacts:latest .
docker compose up -d --build
docker compose ps          # should show healthy
curl http://localhost:5000
docker compose down

git add Dockerfile docker-compose.yml .dockerignore docs/DOCKER.md
git commit -m "Add Dockerfile and docker-compose configuration"
git push origin docker
gh pr create --base main --head docker --title "Docker: containerize Flask app" --body "Adds Dockerfile, compose, .dockerignore and docs; app on port 5000"
```

What to say to the teacher: *"I wrote the Dockerfile based on python:3.13-slim, installed
requirements first for layer caching, exposed port 5000 and added a health check. The
compose file maps 5000:5000 and bind-mounts contacts.csv so data persists."*

---

## 4. Merge order (Git owner)

1. Docker PR `docker → main` (adds Dockerfile so CI can build).
2. CI/CD PR `cicd → main` (now `docker build` really runs).
3. Everyone: `git switch main && git pull`.

After merging, add `test` and `docker-build` as required checks in the branch protection
rule, and add a CI badge to `README.md`:

```markdown
[![CI](https://github.com/LaidiMohammed/DevOps_Project_2026-2027/actions/workflows/ci.yml/badge.svg)](https://github.com/LaidiMohammed/DevOps_Project_2026-2027/actions/workflows/ci.yml)
```
