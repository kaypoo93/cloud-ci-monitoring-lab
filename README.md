# Cloud CI Monitoring Lab

A hands-on lab that builds a simple Python application and wires it to an automated Continuous Integration (CI) pipeline using GitHub Actions.

---

## Overview

Every push to this repository triggers a GitHub Actions workflow that checks out the code, sets up a Python environment, runs the application, and confirms a successful build. The goal is to demonstrate a minimal but complete CI pipeline that can be extended with tests, linting, or deployment steps.

---

## Project Structure

```
cloud-ci-monitoring-lab/
├── app.py                        # Application entry point
└── .github/
    └── workflows/
        └── ci.yml                # GitHub Actions CI pipeline definition
```

---

## Application

**`app.py`** is the application under CI. It currently prints a confirmation message to stdout:

```python
print("CI/CD Lab Running Successfully")
```

This acts as a placeholder that proves the Python environment is configured correctly and the pipeline can execute code end-to-end.

---

## CI Pipeline

The pipeline is defined in `.github/workflows/ci.yml` and runs on every push to any branch.

### Trigger

```yaml
on:
  push:
```

### Runner

Each job runs on a fresh `ubuntu-latest` GitHub-hosted runner.

### Steps

| Step | Action | Purpose |
|------|--------|---------|
| Checkout repository | `actions/checkout@v4` | Pulls the latest code onto the runner |
| Set up Python | `actions/setup-python@v5` | Installs Python 3.x |
| Run application | `python app.py` | Executes the application and validates it runs without error |
| Print Python version | `python --version` | Logs the exact Python version for traceability |
| Build success | `echo "..."` | Confirms all prior steps completed successfully |

---

## Getting Started

### Prerequisites

- A GitHub account
- Git installed locally

### Running the Application Locally

```bash
python app.py
```

Expected output:

```
CI/CD Lab Running Successfully
```

### Triggering the CI Pipeline

Push any change to the repository:

```bash
git add .
git commit -m "your message"
git push
```

GitHub Actions picks up the push automatically. Navigate to the **Actions** tab in your GitHub repository to monitor the run in real time.

---

## Extending the Pipeline

Some natural next steps for this lab:

- **Add tests** — introduce `pytest` and a test file, then add a `Run tests` step before the build success message.
- **Add linting** — run `flake8` or `ruff` to enforce code style.
- **Branch protection** — require the CI workflow to pass before merging pull requests.
- **Notifications** — add a step that posts to Slack or email on failure.
- **Deployment** — append a deploy step that ships the app to a cloud provider once the build passes.
