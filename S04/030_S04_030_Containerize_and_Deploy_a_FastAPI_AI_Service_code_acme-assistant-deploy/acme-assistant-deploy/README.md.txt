# acme-assistant-deploy

Section 4 (Cloud, Networking, Containers & CI/CD) of the Generative AI FDE Program: Acme's assistant API
from Section 3 leaves the laptop. This repo holds a snapshot of `acme-assistant-api` (tag `s03-final`, see
`app/VERSION`) and, lecture by lecture, everything needed to ship it: the target architecture, network,
IAM, a production Dockerfile, a Compose stack, AWS infrastructure as code and a CI/CD pipeline.
Acme Corp and its people are fictional.

**What runs and what is reference.** This course has no AWS account and no GitHub remote. The container
image, the scan, the Compose stack (api + Postgres + Qdrant), the smoke test and a local registry run
**for real** on your machine (Section 4, Video 8). Everything under `infra/`, `iam/`, `.github/` and the AWS
commands in `docs/` is **reference — not run in this course**: reviewed files that a team with an AWS
account and a GitHub repository would use. (`infra/` was synthesized offline once to check it:
`cdk synth` with the placeholder context in `cdk.json`, `cfn-lint`: 0 errors, 1 warning W3005 from the
CDK pattern. Nothing was deployed.)

```
acme-assistant-deploy/
├── app/                  acme-assistant-api at s03-final (+ small Section 4 changes, see app/VERSION)
├── Dockerfile            multi-stage, non-root, health check      .dockerignore
├── requirements.txt      what the image installs (runtime pins + psycopg)
├── compose.yaml          api + migrate + db (Postgres 16) + qdrant, file secrets
├── compose.override.yaml dev only: --reload + watch (make dev)
├── .env.example          Compose settings, no secrets            secrets/   git-ignored key files
├── scripts/              make_secrets.py, smoke.sh
├── docs/                 architecture, network, iam-and-cost, ci-cd, deploy-runbook
├── iam/                  task/execution role policies, GitHub OIDC trust + deploy policies   (reference)
├── infra/                AWS CDK app: network, registry, service, budgets stacks             (reference)
├── .github/              ci.yml, deploy.yml, dependabot.yml                                  (reference)
└── Makefile, tasks.ps1   the same targets for make and for PowerShell
```

## Checkpoints (one git tag per lecture)

| Tag | Video | Adds |
|---|---|---|
| `s04-v1` | 1 · AWS fundamentals | `docs/architecture.md`, `docs/architecture.svg` (target architecture, component → reason) |
| `s04-v2` | 2 · VPC networking | `infra/stacks/network.py` (VPC, 2 AZs, public / app / data subnets, 1 NAT, S3 gateway endpoint, SG chain), `docs/network.md` (every allowed flow) |
| `s04-v3` | 3 · IAM and cost | `iam/task-role-policy.json`, `iam/execution-role-policy.json` (+ trust and bucket policies), roles built from them in `infra/stacks/service.py`, Bob's budget in `infra/stacks/budgets.py`, `docs/iam-and-cost.md` |
| `s04-v4` | 4 · Dockerfiles | `Dockerfile` (multi-stage: venv in `/opt/venv`, `python:3.12-slim` runtime, non-root uid 10001, `HEALTHCHECK`, exec-form `CMD`), `.dockerignore`, `requirements.txt` (the image's runtime pins), `make image` |
| `s04-v5` | 5 · Docker Compose | `compose.yaml` (api, one-off migrate, Postgres 16, Qdrant; health-ordered startup; file secrets), `compose.override.yaml` (dev: `--reload`, `develop.watch`), `.env.example`, `secrets/` (git-ignored), `scripts/make_secrets.py`, `make secrets / up / down`; the app reads `*_FILE` secrets (see `app/VERSION`) |
| `s04-v6` | 6 · ECS Fargate | `infra/stacks/registry.py` (ECR `acme-assistant`: immutable tags, scan on push, lifecycle), `infra/stacks/service.py` (Fargate behind the ALB, image by digest, secret injected, circuit breaker with rollback, `/healthz`, 30 s deregistration delay, 2–4 tasks), `infra/app.py` wiring network → registry → service, `infra/express-mode.sh`, `infra/task-definition.json`, `docs/deploy-runbook.md` |
| `s04-v7` | 7 · CI/CD | `.github/workflows/ci.yml` (lint, test, image + Trivy, synth + cfn-lint) and `deploy.yml` (OIDC, ECR push, deploy by digest, staging → approval → production), SHA-pinned actions, `.github/dependabot.yml`, `iam/github-*.json`, `scripts/smoke.sh`, `docs/ci-cd.md` |
| `s04-final` | 8 · Hands-on | `make scan / smoke / registry / push`, `tasks.ps1` (Windows), local-equivalent table in `docs/architecture.md`, local checks in `docs/deploy-runbook.md`, this README |

`git checkout s04-v5` (for example) takes you to the end of that lecture.

## Quick start

You need git, Python 3.12 (only for `scripts/make_secrets.py`; any Python 3 works) and Docker with Compose v2:
**macOS / Windows** Docker Desktop (on Windows with the WSL2 backend); **Linux** Docker Engine + the compose
plugin (add yourself to the `docker` group, or use rootless Docker). An NVIDIA API key (build.nvidia.com)
is needed for answers from the model; everything else works without it.

**macOS / Linux**

```bash
git clone <this repo> acme-assistant-deploy && cd acme-assistant-deploy
make image                    # docker build -t acme-assistant:dev .
make scan                     # Docker Scout: CRITICAL/HIGH CVEs that already have a fix
cp .env.example .env          # no secrets in it; set API_PORT=18000 if port 8000 is taken
make secrets                  # random DB password + your NVIDIA key (asked, not echoed) -> secrets/
make up                       # docker compose up -d --wait: migrate, db, qdrant, api -- all healthy
docker compose ps
curl -s localhost:8000/v1/ask -H 'Content-Type: application/json' -H 'X-Acme-User: lena' \
  -d '{"question": "How many weeks of parental leave do I get in Germany?"}'
make smoke BASE=http://localhost:8000     # needs curl and jq
make down                     # docker compose down -v: containers, network AND volumes
```

**Windows (PowerShell, Docker Desktop with WSL2)**

```powershell
git clone <this repo> acme-assistant-deploy; cd acme-assistant-deploy
.\tasks.ps1 image
.\tasks.ps1 scan
Copy-Item .env.example .env
.\tasks.ps1 secrets           # python scripts/make_secrets.py
.\tasks.ps1 up
Invoke-RestMethod localhost:8000/v1/ask -Method Post -ContentType application/json `
  -Headers @{"X-Acme-User"="lena"} -Body '{"question": "How many weeks of parental leave do I get in Germany?"}'
.\tasks.ps1 down
```
`.gitattributes` keeps LF line endings for every text file, so scripts copied into images don't break on a
Windows checkout. `scripts/smoke.sh` is bash: run it from Git Bash or WSL. In WSL2 the Linux steps work as-is.

**Notes**
- Port 8000 taken (`port is already allocated`)? Set `API_PORT` in `.env`. Postgres and Qdrant publish no ports at all.
- `make up` uses `compose.yaml` only (`COMPOSE_FILE` in `.env`); `make dev` adds `compose.override.yaml`
  (`--reload` and `docker compose watch`).
- Secrets are files mounted under `/run/secrets` (`NVIDIA_API_KEY_FILE`, `DB_PASSWORD_FILE`); the key is not in the
  container's environment. On Linux a file secret keeps its host owner and mode: `make secrets` writes them
  with mode 644 there so the container users can read them (dev machines only).
- Apple Silicon builds `linux/arm64`. For x86_64 targets: `docker buildx build --platform linux/amd64 ...`
  (emulated, slower). Fargate runs both.
- Scan results change as CVEs are published. Findings in the base image's OS packages are fixed by rebuilding
  on a refreshed base: `docker build --pull -t acme-assistant:dev .`
- A local registry stands in for ECR: `make registry` (port 5050; macOS AirPlay Receiver often holds 5000), then
  `make push` prints the image digest. Deploy by digest; roll back by deploying the previous digest.

## Shipping it to AWS (reference — not run in this course)

With an AWS account and the roles in `iam/`, the pipeline in `.github/workflows/deploy.yml` builds once,
pushes to ECR and deploys the digest. By hand, see `docs/deploy-runbook.md`; the simplest path is
ECS Express Mode (`infra/express-mode.sh`, `aws ecs create-express-gateway-service`). AWS App Runner is
closed to new customers (App Runner Developer Guide, "AWS App Runner availability change"), so it is not used.
