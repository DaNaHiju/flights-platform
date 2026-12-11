# flights-platform

A flight-search app on Kubernetes, delivered via GitOps: every merge to `main` is linted, tested, scanned, built and rolled out by ArgoCD with no manual deploy step.

> **Status:** the active environment is **k3s on a homelab**. An EKS environment was applied and destroyed on 2026-11-17; its run evidence is in [`flights-platform-infra/docs/evidence/`](https://github.com/danahiju/flights-platform-infra/tree/main/docs/evidence).

## Screenshots

![Brisa flight search results with filters and prices in ILS](docs/images/brisa.png)

*Brisa, the flight-search frontend, on live Amadeus data (prices in ILS).*

![Brisa trip review with two tickets and a separate-bookings warning](docs/images/brisa-review.png)

*Step-by-step multi-city selection with separate-ticket warning.*

![ArgoCD application list with 19 Applications Synced and production OutOfSync](docs/images/argocd.png)

*20 ArgoCD Applications via app-of-apps; production stays OutOfSync by design (manual sync, weekend sync window).*

![Grafana dashboard with request rate, error rate, p95 latency and memory panels](docs/images/grafana.png)

*RED dashboard (rate, errors, p95 latency) from Istio metrics during a load test.*

![GitHub Actions run graph for the CI workflow](docs/images/ci.png)

*Monorepo CI: path filter, matrix build of 3 images, MCP job, GitOps tag bump, single required ci-ok gate.*

## How a change reaches the cluster

```mermaid
flowchart TB
    push["git push / PR"] --> ci

    subgraph ci["GitHub Actions"]
        direction LR
        pf["paths-filter"] --> lint["lint"] --> test["test"] --> trivy["Trivy scan"] --> build["image build"]
    end

    ci --> ghcr[("GHCR")]
    ghcr --> app["GitHub App bumps<br/>image tag in manifests repo"]
    app --> argo["ArgoCD"]
    argo --> k3s

    subgraph k3s["k3s cluster (Istio, mTLS STRICT)"]
        web["flights-web"] --> api["flights-api"]
        api --> pg[("PostgreSQL")]
        api -- "reads deals:top, caches" --> redis[("Redis")]
        worker["flights-worker<br/>(CronJob)"] -- "writes deals:top" --> redis
    end

    api --> amadeus["Amadeus API<br/>(external)"]
    worker --> amadeus

    k3s -. metrics .-> prom["Prometheus"]
    k3s -. logs .-> loki["Loki"]
    k3s -. traces .-> jaeger["Jaeger"]
    prom --> am["Alertmanager"]
    prom --> grafana["Grafana"]
```

The `ci-ok` check summarizes the pipeline and is the only check the `main` ruleset requires.

## Stack

| Area | Tools |
|---|---|
| App | Python 3.12, FastAPI, React + Vite, PostgreSQL, Redis |
| Flight data | Amadeus Travel Builder APIs behind a `FlightProvider` interface |
| CI | GitHub Actions, `dorny/paths-filter`, ruff, pytest, Trivy, GHCR |
| Delivery | Helm, ArgoCD (app-of-apps, self-managed), GitHub App for tag bumps |
| Platform | k3s, Istio (mTLS STRICT), External Secrets Operator |
| Observability | Prometheus, Alertmanager, Grafana, Loki, Jaeger, Alloy |
| Infrastructure | Terraform (EKS, VPC, IAM, ECR, remote state) |
| AI integration | Local read-only MCP server exposing flight search as tools (locations, one-way/round-trip, multi-city, deals), used from Claude Code |

## Engineering highlights

**1. ArgoCD drift caused by Istio's own webhook.** Applications for `istio-base` and `istiod` were permanently `OutOfSync`. istiod (field manager `pilot-discovery`) patches its ValidatingWebhookConfiguration at runtime, injecting the `caBundle` and flipping `failurePolicy` from `Ignore` to `Fail`. Ignoring individual JSON pointers was not enough; the fix is `ignoreDifferences` by field manager (`managedFieldsManagers: [pilot-discovery]`), which needs both `ServerSideApply=true` and `RespectIgnoreDifferences=true`. Otherwise a sync still overwrites those fields with the Git version.

**2. A silent upstream failure that motivated the provider abstraction (historical).** The first data source, `fli`, reverse-engineered an internal Google Flights endpoint and returned `None` instead of failing. The API turned that into an empty `200`, and the worker overwrote `deals:top` with an empty list. The fix made the API raise `ProviderUnavailableError`, answered as `502`, and made the worker keep the last good `deals:top` when a refresh yields nothing. The same failure showed up on EKS (searches from the NAT gateway IP began returning `502`), which pushed the app onto a `FlightProvider` interface and then onto the documented Amadeus API.

**3. Dev dependencies shipped in the runtime image.** Trivy failed `build (api)` with 4 HIGH findings (starlette and black). `black`, `pylint` and `pytest` were in the image because `requirements.txt` mixed runtime and dev packages. The fix split runtime and dev requirements and bumped fastapi and starlette, so the image only carries what it runs.

## Related repositories

| Repo | Contents |
|---|---|
| [flights-platform-manifests](https://github.com/danahiju/flights-platform-manifests) | Helm charts, ArgoCD Applications, ExternalSecrets, mesh and observability config (GitOps source of truth) |
| [flights-platform-infra](https://github.com/danahiju/flights-platform-infra) | Terraform: EKS, VPC, IAM, ECR, remote-state backend, plus EKS run evidence |

---

## Overview

Flight search and booking platform: a FastAPI API, a deals worker and a React
frontend, with live flight data from the **Amadeus Travel Builder APIs**.
This repo holds application code, tests, Dockerfiles and CI only.

| Repo | Contents |
|------|----------|
| **flights-platform** (this one) | `flights-api`, `flights-worker`, `flights-web`, GitHub Actions CI |
| [flights-platform-manifests](https://github.com/danahiju/flights-platform-manifests) | Helm charts, ArgoCD Applications, ExternalSecrets (GitOps source of truth) |
| [flights-platform-infra](https://github.com/danahiju/flights-platform-infra) | Terraform (EKS, VPC, IAM, ECR, remote-state backend) |

---

## Architecture

```
 Browser
    │  GET /, GET /api/*            (same origin: no CORS, no key in the browser)
    ▼
 flights-web  (nginx, React build)
    │  /api/*  →  proxy_pass, prefix stripped
    ▼
 flights-api  (FastAPI) ─────────────── Redis ── search, offer, airline and
    │   │                                │        location caches
    │   └── PostgreSQL (bookings)        │
    │                                    │
    │  X-API-Key: $AMADEUS_API_KEY       │
    ▼                                    │
 Amadeus Travel Builder APIs             │
    • GET /api/v3/search/                 flight offers (one-way, round trip)
    • GET /v1/reference-data/airlines     airline code → name
    • GET /v1/reference-data/locations    airport / city typeahead
    ▲                                    │
    │                                    │
 flights-worker (CronJob, every 6 h) ────┘  writes deals:top, read by GET /deals
```

A search, step by step:

1. The user types "madr" in the destination box. `flights-web` waits 250 ms,
   then calls `GET /api/locations?keyword=madr`.
2. `flights-api` normalizes the keyword, answers from Redis if it has it, and
   otherwise asks Amadeus and caches the answer for a day.
3. The user picks *Adolfo Suarez Barajas (MAD)*. The form keeps its
   `search_code`, `MAD+` (the `+` pins that airport; a city pick sends `MAD`,
   covering every airport of the city).
4. `GET /api/flights?origin=TLV&destination=MAD%2B&date=...&adults=2` → `flights-api`
   checks the search cache, then calls Amadeus flight search, resolves every
   airline code to a name in one batched (and cached) lookup, and returns
   provider-neutral offers: price, carriers, local times, duration, stops, the
   checked bags included in the fare (`null` when the airline did not say) and
   the airline **deep link**.
5. "Book" opens the deep link: the purchase happens on the airline's own site.

The form's **Travelers** menu (1–9) is sent as `adults`. Every price is the
total for all travelers, and the rows say so ("total for 2 travelers"). A
deal's "See flights" always searches for one traveler, which is what its price
covers.

Everything after step 4 happens in the browser, on the offers already returned
(no extra API calls). Each step's list can be sorted with the tabs (Best,
Cheapest, Fastest) or the **Sort by** menu: Best, Price, Duration, Departure
time, Arrival time and Stops. Price and Duration are the Cheapest and Fastest
tabs, so both controls always agree. Departure and arrival are the **local**
clock time of the API's string, never converted, of the flight that step shows
(the return flight in the return step). Stops puts nonstop first and breaks ties
by price.

The same lists can be **filtered**, again without calling the API: a panel on
the left (the "Filters" button on a phone) with Stops (Nonstop / 1 / 2+, each
with its count), Airlines, Departure time (local: Morning 05–12, Afternoon
12–18, Evening 18–24, Night 00–05), Max price and Max duration, plus "Clear
filters" and "Showing N of M". Inside a group (say, two airlines) an offer needs
to match any ticked box; across groups it needs to match all of them. Filters
apply to the flight each step shows, so in the return step they look at the
return flight. Sorting and "Show more" work on the filtered list.

### Layout

```
shared/                       Code shared by api and worker (imported as shared.*)
├── providers/
│   ├── base.py               FlightProvider protocol + provider errors
│   ├── amadeus.py            Amadeus client (HTTP) + provider (parsing, lookups)
│   └── __init__.py           get_provider(): picks the implementation
├── schemas.py                Provider-neutral models: FlightOffer, Leg, RoundTripOffer, Location, Deal
├── airports.py               Offline airport name/city/country (airportsdata)
├── cache.py                  Redis JSON helpers (strict and best-effort variants)
└── config.py                 Shared settings, require_env()
services/
├── api/                      FastAPI: /flights, /locations, /deals, /bookings, probes, /metrics
├── worker/                   refresh_deals: cheapest round trip per popular route → Redis
└── web/                      React + Vite, served by nginx-unprivileged
mcp/                          Local MCP server so Claude can search flights through the API (read-only, stdio, no image)
docs/api-contract.md          Endpoints, schemas, env vars, error codes
```

---

## Why Amadeus

The previous source, `fli`, reverse-engineered an internal Google Flights
endpoint: no API key, but also no contract, no SLA, and it broke silently
(it returned `None` instead of failing). Amadeus Travel Builder is a documented,
versioned API with an API key, explicit rate limits, documented error codes,
and airline deep links that turn "Book" into a real booking page.

### The provider abstraction

Nothing outside `shared/providers/` knows which provider is in use:

- **`FlightProvider`** (`shared/providers/base.py`) is the interface:
  `search_one_way`, `search_round_trip`, `search_locations`.
- Every provider returns the models in `shared/schemas.py`, never its own wire
  format. The API, the cache, the bookings table and the frontend only see those.
- Every provider maps its failures onto four errors, and the API maps each one
  to a single HTTP answer (`services/api/app/api/errors.py`):

  | Provider error | HTTP | `error` |
  |---|---|---|
  | `ProviderUnavailableError` (timeout, 5xx, rejected key) | 502 | `provider_unavailable` |
  | `ProviderRateLimitedError` | 503 + `Retry-After` | `provider_rate_limited` |
  | `ProviderNotConfiguredError` (no key) | 503 | `provider_not_configured` |
  | `ProviderBadRequestError` | 400 | `invalid_search` |

- `FLIGHTS_PROVIDER` selects the implementation in `get_provider()`. Adding a
  provider = one new module implementing the protocol + one branch there.
- The search cache key includes the provider name, so a switch never serves
  one provider's offers as another's.

### Destination photos

Deal cards and the strip above the search results show a photo of the
destination, from the Pixabay API, behind a second small interface:

- **`ImageProvider`** (`shared/images/base.py`): `find_destination_image(city,
  country)` returns the image **bytes** plus the photographer credit, or `None`.
  `shared/images/pixabay.py` implements it; `get_image_provider()` picks it.
- Pixabay's rules, enforced in code: results cached (we keep them 30 days),
  images are downloaded and served by the API (never hotlinked), and the UI
  shows "Photo: <user> on Pixabay" linking to the photo page.
- `PIXABAY_API_KEY` is optional. The key travels as a query parameter, so the
  URL is a secret: the provider never puts a URL in an error, and a log filter
  redacts `key=` in httpx's own request logs. Tests assert it is in no log line
  and no response.
- Everything is best effort: no key, a Pixabay error or Redis down answer
  `{"available": false}` and the page keeps its gradient.

---

## How the Amadeus API key is provisioned

The key exists **only in the backend process environment**: never in the
frontend bundle, the image, the code, or Git.

```
 (homelab) kubectl-created Secret        (EKS, not wired yet) AWS Secrets Manager
 external-secrets/flights-amadeus                  │
           │  ClusterSecretStore homelab-secrets   │  ClusterSecretStore aws-secrets-manager
           ▼                                       ▼
 ExternalSecret staging/flights-api-staging-amadeus   (manifests repo, staging only)
           │
           ▼
 Secret flights-api-staging-amadeus  { AMADEUS_API_KEY }
           │                                   │
           ▼  envFrom (optional)               ▼  secretKeyRef (optional)
     flights-api pods                   flights-worker Job
```

- Get a key: request access through the Amadeus Travel Builder access form
  (https://eu1.ironcladapp.com/public-launch/6aaa463f6f95614fe0f6db9d).
- Store it on the homelab: see "Bootstrap: homelab source secrets" in the
  manifests repo's `CLAUDE.md` (one `kubectl create secret` fed from stdin).
- Without a key the services still start; searches answer 503
  `provider_not_configured` and the worker keeps the previous deals.
- The browser only calls `/api/*` on its own origin; it never talks to Amadeus.

---

## Caching strategy

Redis sits in front of every Amadeus call. Reference data changes rarely and is
cached long; prices are live and are cached briefly.

| Key | Content | TTL (env var, default) | Why |
|---|---|---|---|
| `search:{provider}:{o}:{d}:{date}:{adults}:{currency}[:rt:{ret}]` | full search response | `SEARCH_CACHE_TTL`, 600 s | identical searches within 10 min cost no quota |
| `offer:{offer_id}` | one one-way offer | `OFFER_CACHE_TTL`, 600 s | lets `POST /bookings` find the offer the user saw |
| `airline:v2:{code}` | Amadeus's raw airline name, formatted on read (`""` for unknown codes) | `AIRLINES_CACHE_TTL`, 7 days | one batched lookup per new code, then free; a display-format fix needs no cache flush |
| `destination-image:{key}` | a destination photo (bytes, type, credit) or "none" | `DESTINATION_IMAGE_TTL`, 30 days (7 days for "none") | one Pixabay search + download per place; Pixabay requires at least 24 h |
| `locations:{keyword}` | typeahead results | `LOCATIONS_CACHE_TTL`, 1 day | popular prefixes ("lon", "mad") are answered from Redis |
| `deals:top` | worker output | `DEALS_CACHE_TTL`, 7 h | outlives the 6 h CronJob interval |

Also part of the strategy:

- The typeahead is debounced (250 ms) and skips keywords under 2 characters.
- Errors and empty results are never cached: a merchant that failed looks like "no offers", and caching that would keep answering "no flights" after the provider recovers.
- Redis being down makes searches slower (cache misses), not failing.
- Retries are bounded: one retry after a 5xx, one inline wait after a 429 only
  if `Retry-After` ≤ 2 s; timeouts are not retried. Otherwise the client gets
  503 + `Retry-After`.
- Search results are capped with `AMADEUS_MAX_RESULTS_PER_MERCHANT` (20).

---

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

---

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
| POST | `/bookings` | Record a booking against an offer returned by `/flights` |
| GET | `/bookings/{id}` | Get a booking |

Full schemas and error codes: [docs/api-contract.md](docs/api-contract.md).

---

## Use it from Claude (MCP)

`mcp/` is a small read-only [MCP](https://modelcontextprotocol.io) server that lets Claude
Code or the Claude desktop app search flights through this API (locations, one-way and
round-trip search, multi-city, deals). It runs locally and is not deployed. Setup and
registration: [mcp/README.md](mcp/README.md).

---

## CI/CD

GitHub Flow: short-lived branches, PRs into `main`, ruleset `protect-main`
requires the `ci-ok` check. CI (`.github/workflows/ci.yml`) builds only the
services a change touches (`dorny/paths-filter`): lint → test → image build →
Trivy → push to GHCR on `main` → a GitHub App bumps the image tag in the
manifests repo → ArgoCD syncs staging.
`mcp/` has no image: a separate `mcp` job runs ruff and pytest when it changes.

---

## Releases & versioning

Each service (`api`, `worker`, `web`) has its own
[semantic version](https://semver.org) and changelog, managed by
[release-please](https://github.com/googleapis/release-please) from
[Conventional Commits](https://www.conventionalcommits.org). Staging runs every
merge (`sha-<7>`); production runs only released versions (`vX.Y.Z`). There is
no `latest` tag: a tag should always say which build it is.

| Commit title | Release (while below 1.0.0) |
|---|---|
| `fix: ...` | patch, 0.1.0 → 0.1.1 |
| `feat: ...` | minor, 0.1.0 → 0.2.0 |
| `feat!: ...` or a `BREAKING CHANGE:` footer | minor, 0.1.0 → 0.2.0 |
| `docs:`, `ci:`, `chore:`, `test:`, `refactor:` | none |

A commit counts for a service when it changes files under `services/<name>/`.
On a squash merge the title GitHub proposes is what release-please reads, so it
has to follow the format.

### From commit to production

1. A `feat:` or `fix:` lands on `main`. CI builds `sha-<7>` and deploys staging.
2. `.github/workflows/release.yml` opens (or updates) a release PR for the
   service: version bump and `services/<name>/CHANGELOG.md`.
3. Merging the release PR creates the tag (`api-v0.2.0`) and the GitHub release.
4. The same workflow waits for CI to build that commit, then adds the tag
   `v0.2.0` to the image in GHCR by digest. Nothing is rebuilt, so the released
   image is byte for byte the one CI tested and scanned.
5. It opens a PR in
   [flights-platform-manifests](https://github.com/danahiju/flights-platform-manifests)
   that sets `image.tag` in the service's `values-production.yaml`.
6. After that PR is merged, production is synced by hand in ArgoCD.

Only `flights-api` has a `values-production.yaml` today. `worker` and `web`
releases get their image tag but no production PR.

### Good to know

- The release PRs and the manifests PR are opened by the GitHub App, which needs
  Contents and Pull requests write on both repositories, and Issues write on
  this one. A PR opened with the workflow's own `GITHUB_TOKEN` would not trigger
  CI and could never get `ci-ok`.
- A commit that changes only `shared/` rebuilds `api` and `worker` but releases
  neither. To release it, include a change under the service's directory.
- If tagging the image or opening the manifests PR fails, use **Re-run failed
  jobs**. Re-running all jobs finds nothing new to release and skips them.
- Version tags are added in GHCR only, not in ECR.

---

## Not done yet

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
- **Booking**: `POST /bookings` records intent only; the real purchase happens
  on the airline's site through the deep link.

### Future work

- **Watchlist**: track a route and notify when its price drops (replaces the
  simulated bookings flow). Not started.
