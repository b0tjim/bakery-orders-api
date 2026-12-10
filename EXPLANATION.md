# How this project was built, and why

A step-by-step walkthrough of the decisions behind `bakery-orders-api`, in the
order the [ROADMAP](ROADMAP.md) built it. The goal is that every file in this
repo can be explained in an interview: what it does, why it exists, and what
the alternative would have been.

## The big picture

The project is a small order API for a cottage bakery (Dang Good Pies). The
business logic is deliberately tiny (create an order, list it, move it from
`pending` to `picked_up`) so the interesting part is everything *around* the
code: config, database migrations, tests, containers, CI/CD and metrics.

It is also the foundation for the other four portfolio projects:

| Later project | What it reuses from here |
|---|---|
| azure-terraform-platform | The container image and the `DATABASE_URL` setting |
| k8s-observability-lab | `/health` for probes, `/metrics` for Prometheus |
| gitops-argocd-platform | The published image, deployed via ArgoCD |

Because of that, a few choices (an env-var-only config, a `/health` endpoint,
a non-root image, Prometheus metrics) were made early so later projects would
not have to change this one.

---

## Step 1: Project skeleton

**What:** `pyproject.toml`, `.gitignore`, `.env.example`, an `app/` package and
an MIT license.

**Why:**
- `pyproject.toml` is the modern single place for dependencies *and* tool
  config (pytest, ruff). No `requirements.txt` + `setup.py` + `setup.cfg` split.
- Dev-only tools (pytest, httpx, ruff) sit in an optional `[dev]` extra, so the
  production image never installs them.
- `.env.example` documents every setting with placeholder values. The real
  `.env` is git-ignored, so secrets never land in the repo.
- MIT license: the repo is public and meant to be read by recruiters.

## Step 2: FastAPI app with `/health`

**What:** `app/main.py` creates the app and a `GET /health` returning
`{"status": "ok"}`, plus the first test.

**Why FastAPI:** type hints drive request validation and generate the OpenAPI
docs at `/docs` for free. It is the most common choice for new Python APIs.

**Why `/health` first:** every runtime this project will meet (Docker,
Compose, Kubernetes, Azure Container Apps) needs a cheap endpoint to ask "is
this process alive?". It deliberately does *not* touch the database: a
liveness probe that fails when Postgres blips would make the orchestrator
restart healthy containers.

## Step 3: Configuration from environment variables

**What:** `app/config.py` defines a `Settings` class with `pydantic-settings`;
`get_settings()` is wrapped in `@lru_cache`.

**Why:**
- The [12-factor app](https://12factor.net/config) rule: config lives in the
  environment, not the code. The same image runs locally, in CI and in Azure;
  only `DATABASE_URL` changes.
- pydantic-settings validates and types the values, and also reads a local
  `.env` file for convenience.
- `lru_cache` parses the environment once. Tests can call
  `get_settings.cache_clear()` to re-read it (the migration test does this).

## Step 4: SQLAlchemy models and the session dependency

**What:** `app/database.py` (engine, `SessionLocal`, `get_db`) and
`app/models.py` (`Order` has many `OrderItem`s).

**Decisions:**
- **SQLAlchemy 2.0 style** (`Mapped[...]`, `mapped_column`): fully typed, the
  current recommended API.
- **`get_db()` yields one session per request** and the `with` block always
  closes it, even on errors. Making it a FastAPI dependency is what lets tests
  swap in a different database (step 9).
- **`pool_pre_ping=True`** checks a pooled connection before using it, so a
  restarted database does not cause one failed request per stale connection.
- **`Numeric(8, 2)` for prices**, mapped to Python `Decimal`. Floats cannot
  represent money exactly (`0.1 + 0.2 != 0.3`).
- **`cascade="all, delete-orphan"` and `ondelete="CASCADE"`**: items cannot
  exist without their order, enforced both in the ORM and in the database.
- **`status` is indexed** because listing orders by status is the main query
  the bakery would run ("what is still baking?").
- **`created_at` uses `server_default=func.now()`** so the database, not the
  app server's clock, stamps the time.

## Step 5: Pydantic schemas

**What:** `app/schemas.py` separates what clients *send* (`OrderCreate`) from
what the API *returns* (`OrderRead`).

**Why separate models:** the client must not be able to set `id`, `status` or
`created_at`. Keeping input and output schemas apart makes that impossible
rather than something to remember.

**Validation at the boundary:** quantity must be 1-100, price must be positive
with at most 2 decimal places, an order needs at least one item, and
`OrderStatus` is an enum. Bad input is rejected with a 422 before any database
code runs.

`from_attributes=True` lets FastAPI build the response straight from the ORM
object.

## Steps 6-7: The endpoints

**What:** `app/routers_orders.py` with `POST /orders`, `GET /orders`
(optional `?status=` filter), `GET /orders/{id}` and
`PATCH /orders/{id}/status`.

**Decisions:**
- **An `APIRouter`** keeps order routes out of `main.py`, so the app file only
  wires things together.
- **`201 Created`** for the POST, **`404`** for a missing order: standard HTTP
  semantics that clients and tests can rely on.
- **`PATCH .../status`** rather than a general `PUT`: the only thing that
  changes in a bakery order's life is its status, so the API only allows that.
- **`DbSession = Annotated[Session, Depends(get_db)]`** avoids repeating the
  dependency on every endpoint.
- Listing is ordered by `id` so results are deterministic (and testable).

## Step 8: Alembic migrations

**What:** `alembic.ini`, `migrations/env.py` and one revision that creates
`orders` and `order_items`.

**Why not `Base.metadata.create_all()` in production:** `create_all` can only
create missing tables. It cannot add a column to an existing table full of real
orders. Alembic gives versioned, reviewable, reversible schema changes.

`env.py` reads the URL from the same `get_settings()`, so there is exactly one
source of truth for where the database is.

## Step 9: Tests

**What:** `tests/conftest.py` gives every test a `TestClient` backed by a fresh
in-memory SQLite database, using `app.dependency_overrides[get_db]`.

**Why SQLite for unit tests:** fast, needs no Docker, and each test starts
from an empty database so tests cannot leak into each other. `StaticPool`
keeps the single in-memory connection alive across requests (otherwise each
new connection would see an empty database).

**The trade-off and how it is covered:** SQLite is not Postgres. The real
Postgres path is exercised by Docker Compose and, later, the Kubernetes smoke
test. `test_migrations.py` also runs the real Alembic migrations and uses
`compare_metadata` to assert they match the models exactly, which catches the
classic bug of editing a model and forgetting the migration.

Tests cover the happy paths plus the error cases: 404s and several 422
validation failures.

## Step 10: Ruff

**What:** `ruff check` and `ruff format --check`, configured in
`pyproject.toml` with the pycodestyle, pyflakes, isort, pyupgrade and bugbear
rule sets.

**Why Ruff:** one fast tool replaces flake8, isort and black. Formatting is
enforced in CI so code review never argues about style.

## Step 11: Multi-stage, non-root Dockerfile

**What:** a `builder` stage installs dependencies into a virtualenv; the
`runtime` stage copies only that venv plus the migration files.

**Why:**
- **Multi-stage** keeps pip caches, build files and the source tree out of the
  final image, so it is smaller and has less to attack.
- **`python:3.12-slim`** over Alpine: Alpine's musl libc often forces
  compiling Python wheels from source; slim uses the prebuilt ones.
- **Non-root user (`uid 10001`)**: if the app is compromised, the attacker is
  not root in the container. Kubernetes `runAsNonRoot` (used later) requires
  this.
- **`HEALTHCHECK`** uses Python's own `urllib`, so no `curl` is installed just
  for the probe.
- **`.dockerignore`** keeps `.git`, `.env`, caches and tests out of the build
  context (faster builds, no secrets baked in).

## Step 12: docker-compose for local dev

**What:** Postgres 16 + the API, with `docker compose up --build`.

**Decisions:**
- The database has a `pg_isready` healthcheck and the API uses
  `depends_on: condition: service_healthy`, so the API never starts before
  Postgres accepts connections.
- The API container runs `alembic upgrade head` before `uvicorn`, so a fresh
  checkout gets a correct schema with one command.
- A named volume (`pgdata`) keeps data between restarts.
- Credentials come from `.env` with safe local defaults (`change-me`).

## Steps 13-14: CI

**What:** `.github/workflows/ci.yml` runs on every push to `main` and every
pull request: `lint` and `test` in parallel, then `docker` (build only, not
pushed) once both pass.

**Decisions:**
- **`permissions: contents: read`**: least privilege for the workflow token.
- **pip caching** in `setup-python` and **GitHub Actions layer caching**
  (`cache-from/to: type=gha`) for Docker, so repeat runs are quick.
- **`needs: [lint, test]`**: no point building an image from broken code.
- Building (without pushing) on every PR proves the Dockerfile still works
  before anything is released.

## Step 15: Release to GHCR on version tags

**What:** `.github/workflows/release.yml` triggers on `v*` tags, logs in to
`ghcr.io` with the built-in `GITHUB_TOKEN` and pushes the image.

**Why:**
- **GHCR** is free for public repos and lives next to the code. No Docker Hub
  account or stored password: the workflow's own token is enough, with
  `packages: write` granted only to this job.
- **Tags, not every commit:** `main` is tested on every push, but an image is
  *released* only when a human decides by tagging.
- **`docker/metadata-action`** turns `v0.1.0` into the tags `0.1.0`, `0.1`
  and `latest`, so consumers can pin exactly or follow a minor line.

**Honest status:** the automation that built this repo could not push git
tags, so `v0.1.0` still has to be pushed by hand
(`git tag -a v0.1.0 -m "v0.1.0" && git push origin v0.1.0`) to trigger the
first publish.

## Step 16: Dependabot

**What:** weekly update PRs for pip, the Docker base image and GitHub Actions.

**Why:** dependencies go stale and pick up CVEs. Dependabot opens a PR, CI
tests it, and a human merges. Including the `github-actions` ecosystem keeps
`actions/checkout@v4` and friends current too.

## Step 17: Prometheus `/metrics`

**What:** `app/metrics.py` adds an HTTP middleware that records
`http_requests_total` (counter) and `http_request_duration_seconds`
(histogram), exposed at `/metrics`.

**Decisions:**
- **`prometheus-client`** is the official library and the exposition format
  every Prometheus/Grafana setup understands. This is what
  `k8s-observability-lab` scrapes.
- **Label by route template, not raw path.** `/orders/{order_id}` instead of
  `/orders/1`, `/orders/2`, ... Each unique label value is a separate time
  series in Prometheus; raw paths would grow forever (a "cardinality
  explosion"). Unknown paths all share the label `unmatched`.
- **Counter + histogram** give the RED metrics (Rate, Errors via the `status`
  label, Duration) that most dashboards and alerts are built on.
- `/metrics` is hidden from the OpenAPI docs because it is for machines.

## Steps 18-19: README and badges

The README explains what the project demonstrates, shows a Mermaid
architecture diagram (GitHub renders it natively, so no image file to keep in
sync), and gives copy-paste commands to run, test and call the API. Badges show
CI status at a glance.

## Step 20: Release polish

The version is set to `0.1.0` in `pyproject.toml` and `main.py`. The tag push
is the one manual step left (see step 15).

---

## Things deliberately left out (and what to say if asked)

- **Authentication.** A real bakery would need it; adding it here would bury
  the DevOps story. Next step would be an API key or OAuth2 via FastAPI's
  security utilities.
- **Async database driver.** Sync SQLAlchemy in FastAPI's thread pool is
  simple and plenty fast for a bakery's traffic.
- **Postgres in CI tests.** SQLite keeps CI fast; the migration test plus
  Compose and the Kubernetes smoke test cover Postgres. A `services: postgres`
  job in CI would be the upgrade.
- **Image signing / SBOM.** A natural next step for the release workflow
  (e.g. `cosign`, `docker/build-push-action` with `sbom: true`).

## Likely interview questions

- *Why is the session a dependency?* One session per request, always closed,
  and replaceable in tests.
- *How do you change the schema?* Edit `models.py`, run
  `alembic revision --autogenerate`, review it, commit; the test fails if you
  forget.
- *Why does the container run as a non-root user?* Least privilege, and
  Kubernetes can enforce it.
- *How does an image get to production?* Push a `v*` tag, the release workflow
  publishes to GHCR, and the Terraform/ArgoCD projects pull that tag.
- *Why label metrics by route template?* To keep Prometheus cardinality bounded.
