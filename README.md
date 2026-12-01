# Flask CI/CD & GHCR Automated Deployment

![CI/CD](https://github.com/Bharani016/flask-cicd-ghcr/actions/workflows/ci-cd.yml/badge.svg)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker%20Buildx-2496ED?style=flat&logo=docker&logoColor=white)
![GHCR](https://img.shields.io/badge/GHCR-ghcr.io-181717?style=flat&logo=github&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%20%7C%203.11%20%7C%203.12-3776AB?style=flat&logo=python&logoColor=white)

An automated end-to-end CI/CD pipeline for a containerized Python Flask application using **GitHub Actions**, **Docker Buildx**, and **GitHub Container Registry (`ghcr.io`)**. Every push and pull request to `main` runs linting, multi-version unit tests, a multi-stage Docker build with runtime smoke testing, automated image publishing on `main`, and failure notifications with rollback guidance.

**Published Container Package:** [ghcr.io/bharani016/flask-cicd-ghcr](https://github.com/Bharani016/flask-cicd-ghcr/pkgs/container/flask-cicd-ghcr)

---

## Features

- **Multi-stage CI/CD pipeline:** Strict sequential stage dependencies (`lint` → `test` → `build` → `publish`)
- **Multi-version test matrix:** Runs `pytest` across Python `3.10`, `3.11`, and `3.12`
- **Container smoke test:** Verifies non-root execution (`uid=1000`, `appuser`) and live HTTP `200 OK` on `/` via Gunicorn
- **Automated GHCR deployment:** Pushes `latest` and immutable `sha-<short>` tags to `ghcr.io` on every merge/push to `main`
- **BuildKit layer caching:** Uses `type=gha` cache in Docker Buildx for fast incremental builds
- **Least-privilege secrets:** Uses scoped `GITHUB_TOKEN` permissions (`contents: read`, `packages: write`, `issues: write`) and optional `NOTIFY_WEBHOOK_URL` — zero hardcoded credentials
- **Automated failure handling:** `notify-failure` job (`if: failure()`) writes rollback guidance to the Job Summary, opens a GitHub Issue on `main` failure, and optionally notifies a webhook

---

## Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── ci-cd.yml                # Multi-stage CI/CD + GHCR publish + failure notifications
├── app/
│   ├── __init__.py
│   └── app.py                       # Flask app (/ and /health routes, env-based DB config)
├── tests/
│   ├── __init__.py
│   └── test_app.py                  # Mocked pytest unit tests
├── assets/
│   ├── 01-pipeline-graph.png        # GitHub Actions passing workflow graph on main
│   ├── 02-ghcr-package.png          # Published GHCR container package & image tags
│   ├── 03-ci-run-logs.png           # Sanitized CI/CD run logs (run 46690036518)
│   └── 04-ghcr-pull-verify.png      # Local docker pull, UID, and HTTP 200 verification
├── Dockerfile                       # Two-stage python:3.12-slim build with non-root appuser
├── .dockerignore                    # Excludes .git, .venv, tests, docs, and assets/
├── .flake8                          # Flake8 config aligned with black (max-line-length=88)
├── requirements.txt                 # Production runtime dependencies
├── requirements-dev.txt             # Lint, formatting, and test dependencies
├── LICENSE
└── README.md
```

---

## Pipeline Architectural Diagram

```mermaid
flowchart LR
    trigger["Push or PR to main"] --> lint["1. lint - flake8 and black"]
    lint -->|"needs lint"| test["2. test - Python 3.10, 3.11, 3.12"]
    test -->|"needs test"| build["3. build - Docker Buildx and Smoke Test"]
    build -->|"needs test and build on main"| publish["4. publish - Push to ghcr.io"]
    publish --> ghcr["ghcr.io/bharani016/flask-cicd-ghcr"]

    lint -.->|"on failure"| notify["notify-failure - Summary, Issue, Webhook"]
    test -.->|"on failure"| notify
    build -.->|"on failure"| notify
    publish -.->|"on failure"| notify
```

### Stage Dependency & Permission Matrix

| Stage | Job Name | `needs` | Trigger Condition | Scoped Permissions |
|---|---|---|---|---|
| 1. Lint | `lint` | `—` | `push` / `pull_request` on `main` | `contents: read` |
| 2. Test | `test` | `[lint]` | `push` / `pull_request` on `main` | `contents: read` |
| 3. Build | `build` | `[test]` | `push` / `pull_request` on `main` | `contents: read` |
| 4. Publish | `publish` | `[test, build]` | `push` to `main` or `v*.*.*` tag | `contents: read`, `packages: write` |
| 5. Notify | `notify_failure` | `[lint, test, build, publish]` | `if: failure()` | `contents: read`, `issues: write` |

- Pull requests validate Stages 1–3 (`lint`, `test`, `build`) without publishing images.
- Deployment (`publish`) is strictly gated on passing `test` and `build` stages (`needs: [test, build]`).

---

## Published Container Package (`ghcr.io`)

- **Registry Package URL:** [https://github.com/Bharani016/flask-cicd-ghcr/pkgs/container/flask-cicd-ghcr](https://github.com/Bharani016/flask-cicd-ghcr/pkgs/container/flask-cicd-ghcr)
- **Tags Published Automatically:**
  - `ghcr.io/bharani016/flask-cicd-ghcr:latest` — latest passing `main` or release build
  - `ghcr.io/bharani016/flask-cicd-ghcr:sha-<short>` — immutable commit-pinned tag (e.g., `sha-8c88f21`)
  - `ghcr.io/bharani016/flask-cicd-ghcr:<major>.<minor>.<patch>` & `:<major>.<minor>` — semantic version tags emitted when pushing a `v*.*.*` Git tag (e.g., `v1.0.0` → `1.0.0`, `1.0`)

### Pull and Run the Published Image

```bash
# Pull the latest published image
docker pull ghcr.io/bharani016/flask-cicd-ghcr:latest

# Verify non-root runtime user (uid=1000 appuser)
docker run --rm ghcr.io/bharani016/flask-cicd-ghcr:latest id

# Run the container on port 8000
docker run -d --name flask-app -p 8000:8000 ghcr.io/bharani016/flask-cicd-ghcr:latest

# Test the root endpoint
curl -i http://localhost:8000/
```

---

## GitHub Repository Secrets Guide

This pipeline follows least-privilege secret management with **zero hardcoded credentials** in code, `Dockerfile`, or workflow YAML:

1. **Built-in `GITHUB_TOKEN` (used for GHCR & Failure Issues):**
   - Automatically provisioned per workflow run by GitHub Actions — no manual PAT creation required.
   - Top-level workflow permissions default to `contents: read`.
   - Write scopes are granted **only** to the specific jobs that require them:
     - `publish`: `packages: write` to push images to `ghcr.io`.
     - `notify_failure`: `issues: write` to open an automated failure alert issue on `main`.
   - `docker/login-action@v3` masks the token (`***`) in all logs and executes `docker logout ghcr.io` during post-job cleanup.

2. **Optional Repository Secret — `NOTIFY_WEBHOOK_URL`:**
   - Used by `notify_failure` to send a JSON alert (`{"text": "..."}`) to Slack, Discord, or an incident webhook if a pipeline stage fails.
   - To configure it in GitHub:
     1. Open **Settings → Secrets and variables → Actions → New repository secret**.
     2. Name: `NOTIFY_WEBHOOK_URL`
     3. Value: your webhook URL (e.g., Slack Incoming Webhook).
   - If unset, the workflow logs `NOTIFY_WEBHOOK_URL secret not configured; skipping webhook notification.` and does not expose or fail on missing credentials.

3. **Runtime Application Secrets (`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`):**
   - Read dynamically from environment variables in `app/app.py` and injected only at container runtime (never baked into image layers).

4. **Log & Image Hygiene Checks:**
   - GitHub Actions automatically redacts any secret value printed to stdout/stderr.
   - Verified `docker history --no-trunc ghcr.io/bharani016/flask-cicd-ghcr:latest` contains zero user passwords, tokens, or private keys.

---

## Failure Notifications & Rollback Considerations

### Automated Failure Notifications

When any job (`lint`, `test`, `build`, or `publish`) fails, `notify_failure` (`if: failure()`) automatically:

1. Writes a structured failure report, stage status breakdown, and rollback command to the run's **GitHub Step Summary**.
2. Opens a **GitHub Issue** titled `CI/CD failure on main (<short-sha>)` when the failure occurs on `main`, linking the failing run and commit SHA.
3. Dispatches an HTTP `POST` alert to `secrets.NOTIFY_WEBHOOK_URL` if configured.

### Rollback Strategy

Because every `main` deployment publishes an immutable commit-tagged image (`sha-<short>`) alongside `latest`, rollbacks do not require rebuilding from scratch:

1. **Immediate Container Rollback (via immutable SHA tag or digest):**
   ```bash
   # Pull the previous known-good commit tag from GHCR
   docker pull ghcr.io/bharani016/flask-cicd-ghcr:sha-<previous-short-sha>

   # Restart the running service with the known-good image
   docker rm -f flask-app
   docker run -d --name flask-app -p 8000:8000 ghcr.io/bharani016/flask-cicd-ghcr:sha-<previous-short-sha>
   ```
2. **Source-Level Rollback (re-promoting `latest` automatically):**
   ```bash
   git revert <bad-commit-sha>
   git push origin main
   ```
   Pushing the revert commit to `main` triggers the full `lint` → `test` → `build` → `publish` pipeline and updates `:latest` to the verified build.

---

## Verification Evidence

### 1. End-to-End Pipeline Graph (`main` Run `#46690036518`)

![GitHub Actions passing pipeline graph](https://raw.githubusercontent.com/Bharani016/flask-cicd-ghcr/main/assets/01-pipeline-graph.png)

### 2. Published GitHub Container Registry Package

![Published GHCR package with latest and sha tags](https://raw.githubusercontent.com/Bharani016/flask-cicd-ghcr/main/assets/02-ghcr-package.png)

### 3. CI/CD Job Summary & Sanitized Logs

![GitHub Actions run breakdown and sanitized stage logs](https://raw.githubusercontent.com/Bharani016/flask-cicd-ghcr/main/assets/03-ci-run-logs.png)

### 4. Local Pull, Non-Root UID & HTTP Smoke Verification

![Local docker pull, appuser UID 1000, and HTTP 200 verification](https://raw.githubusercontent.com/Bharani016/flask-cicd-ghcr/main/assets/04-ghcr-pull-verify.png)

---

## Sanitized CI/CD Run Logs (`main` Run `46690036518`)

Excerpt from `gh run view 46690036518 --log` (commit `8c88f21` on `main`):

```text
lint  Lint with flake8        flake8 app tests (exit 0)
lint  Check formatting        All done! ✨ 🍰 ✨ 4 files would be left unchanged.

test (3.10)  Run pytest -v    3 passed in 0.09s
test (3.11)  Run pytest -v    3 passed in 0.26s
test (3.12)  Run pytest -v    3 passed in 0.22s
  tests/test_app.py::test_home PASSED                                      [ 33%]
  tests/test_app.py::test_health_ok PASSED                                 [ 66%]
  tests/test_app.py::test_health_database_down PASSED                      [100%]

build  Build image (no push)  #16 exporting manifest sha256:79e64787f826f77dccacb3912938f68f8b4e966819dc0537dd62de0d8c1c12d5 done
build  Smoke test the image   Container UID: 1000
build  Smoke test the image   {"message":"Flask app is running"}
build  Smoke test the image   Smoke test passed!

publish  Log in to GHCR       github-token: ***
publish  Log in to GHCR       Logging into ghcr.io...
publish  Log in to GHCR       Login Succeeded!
publish  Generate image tags  ghcr.io/bharani016/flask-cicd-ghcr:latest
publish  Generate image tags  ghcr.io/bharani016/flask-cicd-ghcr:sha-8c88f21
publish  Build and push       "containerimage.digest": "sha256:7444427e436c14d88f8e79b8c3aea53eb17fcfda5af25baf99754b95b3d55ed2"
publish  Build and push       "image.name": "ghcr.io/bharani016/flask-cicd-ghcr:latest,ghcr.io/bharani016/flask-cicd-ghcr:sha-8c88f21"
publish  Post cleanup         Removing login credentials for ghcr.io
```

---

## Run Locally (Without Docker)

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt

flake8 app tests
black --check app tests
pytest -v
```

---

## Git Workflow

Every change followed a single-purpose branch, pull request, merge to `main`, and branch deletion:

| PR | Branch | Purpose |
|----|--------|---------|
| `#1` | `chore/seed-from-task3` | Flask app, unit tests, multi-stage `Dockerfile`, `.dockerignore` |
| `#2` | `ci/pipeline-stages` | Sequential `lint` → `test` matrix → `build` CI stages |
| `#3` | `ci/publish-ghcr` | Automated GHCR container publishing on `main` |
| `#4` | `ci/failure-notifications` | Container HTTP smoke test, deployment summary, `notify_failure` job |
| `#5` | `docs/readme-evidence` | Architectural diagram, secrets/rollback guide, screenshots, run logs |
| `#6` | `docs/fix-readme-links` | Absolute raw GitHub image URLs and Mermaid rendering fix |
| `#7` | `ci/semver-tagging` | Semantic version (`v*.*.*`) tag trigger and GHCR SemVer tagging |

---

## Commit Convention

Commits follow Conventional Commits: `feat`, `fix`, `build`, `chore`, `docs`, `test`, `ci`.

---

## License

MIT License. See `LICENSE`.
