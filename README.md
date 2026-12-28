# Brisa: a flight-search platform delivered with GitOps

[![CI](https://github.com/DaNaHiju/flights-platform/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/DaNaHiju/flights-platform/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/DaNaHiju/flights-platform)](https://github.com/DaNaHiju/flights-platform/releases)

Brisa searches real flights and compares single and separate tickets. The app is the workload; the project is the platform around it: every merge to `main` is linted, tested, built, scanned and rolled out to staging by ArgoCD, with no manual deploy step.

![Brisa flight search results with filters and prices in ILS](docs/images/brisa.png)

**What it demonstrates**

- **GitOps delivery**: three repositories (app, manifests, infrastructure), ArgoCD app-of-apps, 20 Applications.
- **CI/CD for a monorepo**: only the services a change touches are built; one required check protects `main`.
- **Security in the pipeline**: SAST, secret, dependency, image and IaC scanning. HIGH and CRITICAL findings fail the build.
- **Service mesh**: Istio with mTLS STRICT and deny-by-default authorization between the meshed services.
- **Observability**: metrics, logs, traces and alerts, all configured from Git.
- **Infrastructure as code**: an EKS environment in Terraform, applied, documented and destroyed.

> **Status:** staging runs on a **k3s homelab**, so there is no public URL. EKS was applied and destroyed on 2026-11-17 ([run evidence](https://github.com/danahiju/flights-platform-infra/tree/main/docs/evidence)). Production is defined in Git with a manual sync and is not running yet.

## How a change reaches the cluster

```mermaid
flowchart TB
    push["git push / PR"] --> ci

    subgraph ci["GitHub Actions"]
        direction LR
        pf["paths-filter"] --> lint["lint"] --> test["test"] --> build["image build"] --> trivy["Trivy image scan"]
        sec["gitleaks, Semgrep,<br/>Trivy config"]
    end

    ci -- "main only" --> ghcr[("GHCR")]
    ghcr --> app["GitHub App bumps the<br/>image tag in the manifests repo"]
    app --> argo["ArgoCD"]
    argo --> k3s

    subgraph k3s["k3s cluster, namespace staging"]
        subgraph mesh["Istio mesh (mTLS STRICT)"]
            gw["ingress gateway"] --> web["flights-web"] --> api["flights-api"]
        end
        api --> pg[("PostgreSQL")]
        api -- "reads deals, caches" --> redis[("Redis")]
        worker["flights-worker<br/>(CronJob)"] -- "writes deals" --> redis
    end

    api --> amadeus["Amadeus API<br/>(external)"]
    worker --> amadeus

    k3s -. metrics .-> prom["Prometheus"]
    k3s -. logs .-> loki["Loki"]
    k3s -. traces .-> jaeger["Jaeger"]
    prom --> am["Alertmanager"]
    prom --> grafana["Grafana"]
```

CI never holds cluster credentials: it writes a tag to Git, and ArgoCD pulls it from inside the cluster.

## Screenshots

![ArgoCD application list with 19 Applications Synced and production OutOfSync](docs/images/argocd.png)

*ArgoCD: 19 Applications Synced. Production is OutOfSync because its sync is manual and has not been run.*

![Grafana dashboard with request rate, error rate, p95 latency and memory panels](docs/images/grafana.png)

*Rate, errors and p95 latency from Istio metrics during a load test.*

![GitHub Actions run graph for the CI workflow](docs/images/ci.png)

*Monorepo CI: path filter, matrix build of three images, MCP job, GitOps tag bump and the single required `ci-ok` gate (captured before the `security` job was added).*

![Brisa trip review with two tickets and a separate-bookings warning](docs/images/brisa-review.png)

*Step-by-step multi-city selection, with a warning when the trip is two separate tickets.*

## Stack

| Area | Tools |
|---|---|
| App | Python 3.12, FastAPI, React + Vite, PostgreSQL, Redis |
| Flight data | Amadeus Travel Builder APIs behind a `FlightProvider` interface |
| CI | GitHub Actions, `dorny/paths-filter`, ruff, pytest, GHCR, release-please |
| Security | Semgrep, gitleaks, Trivy (image and config) |
| Delivery | Helm, ArgoCD (app-of-apps, self-managed), GitHub App for tag bumps |
| Platform | k3s, Istio, External Secrets Operator |
| Observability | Prometheus, Alertmanager, Grafana, Loki, Alloy, Jaeger |
| Infrastructure | Terraform (EKS, VPC, IAM, ECR, remote state) |
| AI integration | Read-only [MCP server](mcp/README.md) that lets Claude search flights through the API |

## Problems solved along the way

**1. ArgoCD drift caused by Istio's own webhook.** Applications for `istio-base` and `istiod` were permanently `OutOfSync`. istiod (field manager `pilot-discovery`) patches its ValidatingWebhookConfiguration at runtime, injecting the `caBundle` and flipping `failurePolicy` from `Ignore` to `Fail`. Ignoring individual JSON pointers was not enough; the fix is `ignoreDifferences` by field manager (`managedFieldsManagers: [pilot-discovery]`), which needs both `ServerSideApply=true` and `RespectIgnoreDifferences=true`. Otherwise a sync still overwrites those fields with the Git version.

**2. A silent upstream failure that motivated the provider abstraction (historical).** The first data source, `fli`, reverse-engineered an internal Google Flights endpoint and returned `None` instead of failing. The API turned that into an empty `200`, and the worker overwrote `deals:top` with an empty list. The fix made the API raise `ProviderUnavailableError`, answered as `502`, and made the worker keep the last good `deals:top` when a refresh yields nothing. The same failure showed up on EKS (searches from the NAT gateway IP began returning `502`), which pushed the app onto a `FlightProvider` interface and then onto the documented Amadeus API.

**3. Dev dependencies shipped in the runtime image.** Trivy failed `build (api)` with 4 HIGH findings (starlette and black). `black`, `pylint` and `pytest` were in the image because `requirements.txt` mixed runtime and dev packages. The fix split runtime and dev requirements and bumped fastapi and starlette, so the image only carries what it runs.

## Repositories

| Repo | Contents |
|---|---|
| **flights-platform** (this one) | `flights-api`, `flights-worker`, `flights-web`, the MCP server and CI |
| [flights-platform-manifests](https://github.com/danahiju/flights-platform-manifests) | Helm charts, ArgoCD Applications, ExternalSecrets, mesh and observability config (GitOps source of truth) |
| [flights-platform-infra](https://github.com/danahiju/flights-platform-infra) | Terraform: EKS, VPC, IAM, ECR, remote-state backend, plus EKS run evidence |

## Documentation

| Document | Contents |
|---|---|
| [Architecture](docs/architecture.md) | Request flow, provider abstraction, API key provisioning, caching |
| [API contract](docs/api-contract.md) | Endpoints, schemas, error codes, environment variables |
| [Releases](docs/releases.md) | From a commit to a versioned production image |
| [MCP server](mcp/README.md) | Setup and tools |

## Running locally

Prerequisites: Python 3.12, Node 22, Docker 24+.

```bash
git clone https://github.com/danahiju/flights-platform.git
cd flights-platform

# The key comes from your shell, never from a file in the repo.
read -rs AMADEUS_API_KEY && export AMADEUS_API_KEY

# api + worker + PostgreSQL + Redis (compose passes AMADEUS_API_KEY through)
docker-compose up --build
# API: http://localhost:8000   docs: http://localhost:8000/docs

# Frontend dev server (proxies /api to localhost:8000)
cd services/web && npm ci && npm run dev
```

Without `AMADEUS_API_KEY` everything starts; flight and location searches
answer 503 `provider_not_configured`. `PIXABAY_API_KEY` works the same way and
is optional: without it the destination photos are replaced by a gradient.

### Tests and lint

The suites never reach Amadeus: the gateway is an `httpx.MockTransport` with
canned responses (`services/api/tests/amadeus_fixtures.py`) and Redis is an
in-memory fake. Conftest removes `AMADEUS_API_KEY` and `PIXABAY_API_KEY` from the environment.

```bash
pip install -r services/api/requirements-dev.txt -r services/worker/requirements-dev.txt ruff==0.17.2
ruff check services/api services/worker shared
pytest -q services/api      # one run per service: both have a `tests` package
pytest -q services/worker
cd services/web && npm ci && npm run lint && npm test
```

## API endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Liveness probe |
| GET | `/ready` | Readiness probe (Postgres + Redis) |
| GET | `/metrics` | Prometheus metrics (`provider_errors_total{provider,reason}` among them) |
| GET | `/flights?origin=&destination=&date=&adults=&return_date=` | Live offers; one-way, or round trip with `return_date` |
| GET | `/locations?keyword=` | Airport/city typeahead |
| GET | `/destination-image?city=&country=` | Photo of a place (Pixabay, cached): `{available, url, credit_user, credit_url}` |
| GET | `/destination-image/file/{key}` | The cached photo's bytes |
| GET | `/deals?limit=` | Top cached deals from `FLIGHTS_DEFAULT_ORIGIN` |

Full schemas and error codes: [docs/api-contract.md](docs/api-contract.md).

## CI/CD

GitHub Flow: short-lived branches and PRs into `main`. The `protect-main` ruleset
requires one check, `ci-ok`, which summarizes every job in
[`ci.yml`](.github/workflows/ci.yml):

- **`build`** (one leg per changed service): lint → test → image build → Trivy
  image scan → push to GHCR on `main`.
- **`security`** (every change): gitleaks over the full Git history, Semgrep on
  the code, and Trivy on the Dockerfiles.
- **`mcp`**: ruff and pytest, when `mcp/` changes. It has no image.
- **`update-manifests`** (`main` only, after `build` and `security` pass): a GitHub
  App bumps the image tag in the manifests repo, and ArgoCD syncs staging.

| Layer | Tool | Fails the build on |
|---|---|---|
| SAST | Semgrep | severity ERROR |
| Secrets | gitleaks | any finding |
| Dependencies and image | Trivy | HIGH, CRITICAL with a fix available |
| Dockerfiles, Helm, Terraform | Trivy config, in each repo's CI | HIGH, CRITICAL |

## Releases & versioning

Each service has its own semantic version and changelog, managed by release-please
from Conventional Commits. Staging gets every merge (`sha-<7>`); production only
takes released versions (`vX.Y.Z`), promoted by digest without a rebuild. There is no
`latest` tag. Details: [docs/releases.md](docs/releases.md).

## Not done yet

- **Production**: defined in Git, never synced.
- **Production / EKS key wiring**: the Amadeus ExternalSecret exists for
  staging only. Production and EKS need the key in AWS Secrets Manager and the
  `amadeus` block enabled in their values; production is synced manually.
- **Multi-city as one Amadeus call**: the frontend still runs multi-city as two
  independent one-way searches (two tickets). Amadeus supports multi-city
  natively (up to 6 bounds) with one fare.
- **Key rotation without restart**: `envFrom` is read at container start, so a
  rotated key needs a pod restart (no Reloader in the cluster).
- **Circuit breaker**: repeated Amadeus failures are retried per request; there
  is no shared breaker across pods.
- **Egress policy**: the mesh allows any outbound host; a `ServiceEntry` for
  `api.amadeus.com` plus `REGISTRY_ONLY` would tighten it.
- **No booking**: Brisa sells nothing; the purchase happens on the airline's
  site through the deep link.

### Future work

- **Watchlist**: track a route and notify when its price drops. Not started.
