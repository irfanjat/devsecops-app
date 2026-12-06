# DevSecOps CI/CD Pipeline

> A small Flask service delivered through a security-gated CI pipeline: Dockerfile and YAML linting, unit tests, Bandit SAST, Trivy image scanning, OPA/Conftest policy checks for Kubernetes manifests, and a GitOps hand-off to ArgoCD.

## Overview

This repository contains the application and the full GitHub Actions workflow. Kubernetes manifests live in the companion repository [devsecops-config](https://github.com/irfanjat/devsecops-config), which ArgoCD consumes. The workflow scans at several stages, publishes the image to GHCR on `main`, and updates the config repository only when `CONFIG_REPO_PAT` is configured.

The service exposes `/`, `/health` and `/secure`. The `/secure` route is a demonstration endpoint: it only checks that an `Authorization: Bearer ...` header is present, it does not validate a token.

## Architecture

```mermaid
flowchart TD
    Push[Push / pull request] --> Lint
    subgraph Pipeline[DevSecOps workflow]
        Lint[1. Lint<br/>hadolint + yamllint] --> Test[2. Test<br/>pytest]
        Test --> Scan[3. Code scan<br/>Bandit]
        Scan --> Build[4. Build and image scan<br/>Docker + Trivy]
        Build --> Policy[5. Config policy<br/>OPA / Conftest]
        Policy --> Deploy[6. GitOps update<br/>config repo commit]
    end
    Build --> GHCR[(GHCR<br/>ghcr.io/irfanjat/devsecops-app)]
    Deploy --> Config[devsecops-config<br/>k8s/deployment.yaml]
    Config --> Argo[ArgoCD]
    Argo --> K8s[Kubernetes<br/>namespace: devsecops]
    GHCR --> K8s
```

## Pipeline Stages

| Stage | Job | What runs | Notes |
|-------|-----|-----------|-------|
| 1 | `lint` | `hadolint` on `Dockerfile`, `yamllint` on YAML | Fails on hadolint errors above the configured threshold |
| 2 | `test` | `pytest app/test_app.py -v` | Uploads `test-results.xml` as an artifact |
| 3 | `code-scan` | `bandit -r app/ -s B101` | Uploads `bandit-report.json` as an artifact |
| 4 | `build-and-scan` | Docker build, Trivy scan, SARIF upload, GHCR push on `main` | Trivy is currently non-blocking (`continue-on-error: true`); findings are reported but do not stop the push |
| 5 | `config-scan` | `conftest test` against `k8s/deployment.yaml`, `k8s/service.yaml`, `k8s/namespace.yaml` | Uses the Rego policies in `policies/` |
| 6 | `deploy` | Updates the image tag in `devsecops-config` | Runs on `main`; the config-repo steps are skipped unless `CONFIG_REPO_PAT` is set |

Policy checks cover trusted registry (`ghcr.io/`), no `:latest`, explicit tags, required `app` labels, non-root execution, resource limits, and readiness/liveness probes. The manifests also drop Linux capabilities and disable privilege escalation, although those two settings are not currently enforced by a Rego rule.

## Tech Stack

| Category | Tools |
|----------|-------|
| Application | Python 3.12, Flask 3, Gunicorn |
| Tests | pytest |
| CI/CD | GitHub Actions |
| Container | Docker, hadolint, Trivy |
| SAST | Bandit |
| Policy as code | OPA, Conftest, Rego |
| GitOps | ArgoCD, Kubernetes |

## Prerequisites

- Python 3.12 and `pip` for local tests
- Docker for building and scanning the image
- For the full setup script: `gh` authenticated with GitHub, `kubectl`, and optionally `kind`
- GitHub Actions secrets:
  - `GITHUB_TOKEN` is provided automatically and is used for GHCR.
  - `CONFIG_REPO_PAT` is optional; without it the deploy job skips the config commit.
- The cluster must be able to pull `ghcr.io/irfanjat/devsecops-app`.

## Quick Start

```bash
git clone https://github.com/irfanjat/devsecops-app.git
cd devsecops-app

python -m venv .venv
source .venv/bin/activate
pip install -r app/requirements.txt -r app/requirements-dev.txt

pytest app/test_app.py -v
python app/app.py
```

Available endpoints:

```bash
curl http://localhost:5000/
curl http://localhost:5000/health
curl -H "Authorization: Bearer demo" http://localhost:5000/secure
```

Run the container:

```bash
docker build -t devsecops-app:local .
docker run --rm -p 5000:5000 devsecops-app:local
```

Run the local pipeline helper (requires Docker and the tools it invokes):

```bash
chmod +x scripts/local-test.sh
./scripts/local-test.sh
```

`scripts/setup.sh` creates the two GitHub repositories, configures `CONFIG_REPO_PAT`, and optionally creates a `kind` cluster. Review it before running; it performs remote GitHub operations.

## Project Structure

```text
devsecops-app/
├── .github/workflows/devsecops-pipeline.yml   # six-stage pipeline
├── app/
│   ├── app.py                # Flask app: /, /health, /secure
│   ├── test_app.py           # pytest suite
│   ├── requirements.txt      # Flask, Gunicorn
│   └── requirements-dev.txt  # pytest, Bandit
├── Dockerfile                # multi-stage, non-root, Gunicorn
├── .hadolint.yaml
├── k8s/                      # manifests (source of truth is devsecops-config)
│   ├── argocd-app.yaml
│   ├── deployment.yaml
│   ├── namespace.yaml
│   └── service.yaml
├── policies/                 # OPA/Rego policies
│   ├── image-policy.rego
│   ├── required-labels.rego
│   └── security-context.rego
├── scripts/
│   ├── local-test.sh
│   └── setup.sh
└── README.md
```

## Verification

The tests and security checks can be run without a cluster:

```bash
pytest app/test_app.py -v
bandit -r app/ -s B101
docker build -t devsecops-app:test .
docker run --rm aquasec/trivy:latest image --severity CRITICAL,HIGH devsecops-app:test
```

Validate manifests and policies locally:

```bash
kubectl apply --dry-run=client -f k8s/
conftest test k8s/deployment.yaml k8s/service.yaml k8s/namespace.yaml -p policies/
```

Do not deploy from this audit environment. ArgoCD reconciliation is driven by the `devsecops-config` repository.

## Limitations

- Trivy findings are reported but currently non-blocking; the image is pushed on `main` even when Trivy exits non-zero.
- The initial manifests reference `ghcr.io/irfanjat/devsecops-app:v1.0.0`. If that tag is not present in GHCR, the first ArgoCD sync will fail until CI publishes an image.
- `/secure` demonstrates header handling only; it is not a real authentication mechanism.
- The pipeline does not provision a cluster, install ArgoCD, or manage GHCR visibility.
- `setup.sh` creates remote repositories and requires interactive GitHub authentication.
- No staging environment, signing, SBOM generation, or runtime monitoring is included in this repository.

## Related Repository

| Repo | Purpose |
|------|---------|
| **devsecops-app** (this repo) | Application, tests, security pipeline |
| [devsecops-config](https://github.com/irfanjat/devsecops-config) | Kubernetes manifests consumed by ArgoCD |

## Author

Irfan Ali — [github.com/irfanjat](https://github.com/irfanjat)
