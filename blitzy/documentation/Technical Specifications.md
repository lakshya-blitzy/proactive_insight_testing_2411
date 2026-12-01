# Technical Specification

# 1. Introduction

## 1.1 Executive Summary

`Proactive Insights Testing – 101` is a compact, self-contained shop application built on FastAPI and SQLite. Its own README states the purpose plainly: a "Compact FastAPI + SQLite sample shop application for repository scanning and test-generation validation. This is a demo fixture, not production-ready commerce software" (`README.md`, line 4). The entire system is 13 tracked files: one HTTP entry point (`app.py`), four supporting modules for persistence, schema, validation and password hashing (`database.py`, `models.py`, `schemas.py`, `security.py`), a single-page browser front end (`templates/index.html`, `static/app.js`), a pinned dependency manifest, a container recipe, a README, and a two-file pytest suite.

The application implements the smallest complete commerce vertical slice that still exercises a real API, real persistence, real validation and real credential handling: user registration and login, product creation and listing, and order creation and retrieval, served over eight HTTP routes and persisted in a file-backed SQLite database (`shop.db`) that is created automatically at startup.

| Attribute | Value | Source |
|---|---|---|
| Application identity | FastAPI app titled `Shop Demo API`, version `1.0.0` | `app.py`, line 12 |
| Runtime | Python 3.10+ per README; `python:3.12-slim` in the container image | `README.md`, line 15; `Dockerfile`, line 1 |
| Persistence | SQLite file `./shop.db`, three tables (`users`, `products`, `orders`) | `database.py`, line 4; `models.py` |
| Exposed surface | 8 routes: `/`, `/health`, `/users`, `/login`, `/products` (GET, POST), `/orders` (POST), `/orders/{order_id}` | `app.py`, lines 16-64 |

### Core Business Problem

The repository is not commerce software and does not address a commerce market problem. It exists to give automated repository-analysis and test-generation tooling a target that is small enough to read in full yet complete enough to be non-trivial. The README frames the deliverable as that fixture and prescribes the validation scope it is meant to support: unit tests for input validation and password hashing, integration tests for API/database persistence and error handling, an end-to-end register → login → create product → place order → retrieve order workflow, and non-functional checks for concurrency, response-time baselines, invalid-input handling, and dependency/security scanning (`README.md`, lines 30-34). The rendered page repeats the same framing to anyone who opens the app: "Sample application for Proactive Insights Testing validation" (`templates/index.html`, line 3).

Two credentials-handling choices are central to that problem statement. Passwords are never stored in plaintext: `security.py` derives a salted PBKDF2-HMAC-SHA256 digest over 120,000 iterations and stores a self-describing `salt_hex$digest_hex` string that verification re-derives and compares in constant time (`security.py`, lines 3-14). Input validation is enforced at the API boundary by Pydantic v2 models whose constraints mirror the column widths, so malformed bodies are rejected with HTTP 422 before any handler runs (`schemas.py`, lines 3-16).

### Key Stakeholders and Users

| Stakeholder | Interest in the system | How the system serves it |
|---|---|---|
| Validation and test-generation tooling (and the engineers evaluating it) | A complete, bounded repository to scan, analyze and generate tests against | Full vertical slice in 13 files with a documented scan scope (`README.md`, lines 30-34) |
| Developers running the demo locally | Start the API and inspect it in seconds | Three-command setup, `uvicorn app:app --reload`, UI at `/`, interactive docs at `/docs` (`README.md`, lines 14-23) |
| Students and reviewers of the security and validation units | A readable reference for salted password hashing and schema-level input validation | `security.py` (standard library only) and `schemas.py` (three Pydantic models) |
| HTTP clients and the bundled browser page | Exercising the commerce workflow | Eight JSON routes plus a "Load products" page that fetches `/products` (`static/app.js`, lines 1-9) |

The system deliberately has no authenticated end-user population. Login returns a `user_id` and nothing else — no token, cookie or session (`app.py`, lines 32-37) — so the intended users are tooling, developers and reviewers, not real customers; the README states directly that the demo must not be used for real customer data (`README.md`, line 36).

### Business Impact and Value Proposition

Value is measured in reproducibility and readability rather than revenue, adoption or latency. Four properties carry that value:

- **Deterministic environment.** Every third-party version is exactly pinned with `==` in `requirements.txt`, including `fastapi==0.115.12`, `sqlalchemy==2.0.38`, `pydantic[email]==2.10.6` and `uvicorn[standard]==0.34.0`, so installs are reproducible without a lockfile.
- **Zero external dependencies at runtime.** The app performs no outbound calls, reads no environment variables or configuration files, and persists only to a local SQLite file (`database.py`, line 4); a checkout runs offline after `pip install`.
- **Self-provisioning state.** `Base.metadata.create_all(bind=engine)` runs at import (`app.py`, line 11), so the schema exists before the first request and no migration step precedes a run; `shop.db` is git-ignored (`.gitignore`, line 5).
- **An executable definition of done.** The pytest suite encodes the expected behavior: `/health` returns exactly `{"status": "ok"}`, an invalid product price yields 422, and the end-to-end purchase asserts an order total of `99.98` for two units at `49.99` (`tests/test_api.py`, lines 6-11; `tests/test_e2e.py`, lines 7-19).

The repository defines no service-level objectives, latency budgets, availability targets or adoption metrics, so no KPI can be quoted from it; the only measurable objectives it states are the four validation tracks in `README.md` (lines 30-34), which are treated as success criteria in section 1.2.3. Current-state caveats that bound this value — the absence of any authentication token, inventory enforcement, update/delete routes, and the unresolved Git merge-conflict markers left in `README.md` (lines 1, 37-39) — are enumerated in section 1.3.2.


## 1.2 System Overview

The system is a single Python package with no internal layering beyond module boundaries: one FastAPI application object, one persistence bootstrap, one declarative model module, one validation module, one crypto module, and one static front end. Requests arrive over HTTP, are validated by Pydantic models, executed by synchronous route handlers against a request-scoped SQLAlchemy session, and persisted to a SQLite file. The sub-sections below describe the project's business context, the components and the technical approach that realize that flow, and the criteria by which the system's success is judged.

### 1.2.1 Project Context

**Business context and market positioning.** The repository sits in an engineering-validation program, not a market. Both the README and the rendered page describe it as a fixture for "repository scanning and test-generation validation" and explicitly disclaim production commerce status (`README.md`, line 4; `templates/index.html`, line 3). Its name is an identifier of that program rather than a product brand — `Proactive Insights Testing – 101` at the top of the README (`README.md`, line 2) and `proactive_insight_testing_2411` in the second half of the unresolved merge block (`README.md`, line 38) — and the repository history is three commits beginning "Initial commit", with the working branch `0112_01` and remote branches `origin/0112_01`, `origin/2411_01` and `origin/main`, consistent with per-exercise evaluation branches rather than release branches.

| Dimension | Assessment | Evidence |
|---|---|---|
| Positioning | Demonstration and validation fixture, explicitly "not production-ready commerce software" | `README.md`, line 4 |
| Delivery model | Runnable locally in three commands, or as a single container on port 8000 | `README.md`, lines 14-23; `Dockerfile` |
| Commercial surface | No pricing, licensing, tenancy, billing or support artifacts in the tree | `git ls-files` (13 files, no `LICENSE`) |
| Change history | Three commits, merge of two initial setups with a README conflict resolution | `git log` (`5b2157e`, `0037d5b`, `8b13e1d`) |

**Current system limitations.** The project replaces no earlier system: there is no legacy implementation, migration path, compatibility shim or adaptation layer anywhere in the tree, and history starts at an initial setup commit. The limitations that matter are therefore the deliberate simplifications the fixture carries, each of which a reader must weigh before treating any behavior as production intent:

| Limitation | Observed behavior | Evidence |
|---|---|---|
| No authentication state | Login returns `{"message": "Login successful", "user_id": id}`; no token, cookie or session is issued, and no route reads an identity | `app.py`, lines 32-37 |
| Login payload is a registration payload | `POST /login` takes `UserCreate`, so a `name` of 2-80 characters is mandatory to log in although it is unused | `app.py`, line 33; `schemas.py`, lines 3-6 |
| No inventory enforcement | `stock` is validated (`ge=0`) and persisted, but no handler reads or decrements it when an order is placed | `schemas.py`, line 11; `models.py`, line 16; `app.py`, lines 49-58 |
| Float money | `price` and `total` are `Float` columns rounded to two decimals on order creation; no currency field exists | `models.py`, lines 15, 24; `app.py`, line 56 |
| No schema versioning | The schema is created with `Base.metadata.create_all` at import; there is no Alembic or other migration tooling | `app.py`, line 11 |
| Documentation defect | `README.md` still contains Git conflict markers (`<<<<<<< HEAD`, `=======`, `>>>>>>> origin/main`) around the real documentation | `README.md`, lines 1, 37-39 |

**Integration with the existing enterprise landscape.** No integration exists in either direction. A repository-wide search for `os.environ`, `getenv` and configuration modules returns nothing, so the app has no externalized configuration; a search for `jwt`, `oauth`, `bearer`, `api key`, `cookie` and `authorization` returns nothing, so no identity provider is involved; and no module issues an outbound HTTP request. The complete set of integration points the system exposes is therefore: an HTTP listener (`uvicorn app:app --host 0.0.0.0 --port 8000` per `Dockerfile`, and `--reload` for local work per `README.md`, line 21), static assets mounted at `/static` (`app.py`, line 13), server-rendered HTML from `templates/` (`app.py`, lines 14, 16-18), the FastAPI-generated interactive documentation at `/docs` (`README.md`, line 23), and the `./shop.db` SQLite file as the sole data store (`database.py`, line 4).

### 1.2.2 High-Level Description

**Primary system capabilities.** The application exposes exactly eight routes, verified by counting `@app.` decorators in `app.py` (eight occurrences). Every mutation validates its body through a Pydantic model first, so invalid input is answered with HTTP 422 before handler code executes.

| Capability | Route | Behavior and status codes |
|---|---|---|
| Demo page | `GET /` | Renders `templates/index.html` as `HTMLResponse` with a `request` context (`app.py`, lines 16-18) |
| Liveness probe | `GET /health` | Returns the constant `{"status": "ok"}` with no database or template access (`app.py`, lines 20-22) |
| User registration | `POST /users` | 201 on success with `{id, name, email}`; 409 "Email already registered" when the email exists; stores only the PBKDF2 hash (`app.py`, lines 24-30) |
| Login | `POST /login` | 200 with `{message, user_id}`; 401 "Invalid credentials" for unknown email or failed verification (`app.py`, lines 32-37) |
| Product listing | `GET /products` | All products ordered by `id`, unpaginated (`app.py`, lines 39-41) |
| Product creation | `POST /products` | 201; persists `Product(**payload.model_dump())` and returns the row (`app.py`, lines 43-47) |
| Order creation | `POST /orders` | 201; 404 "User not found" or "Product not found"; total computed server-side as `round(price * quantity, 2)` (`app.py`, lines 49-58) |
| Order retrieval | `GET /orders/{order_id}` | 200 with the order; 404 "Order not found" (`app.py`, lines 60-64) |

**Major system components.** The modules are independent and small; the dependency direction is one-way from `app.py` into every other module, and every persistence module imports only `database.py`'s `Base`.

| Component | File | Responsibility |
|---|---|---|
| HTTP application | `app.py` | FastAPI instance `Shop Demo API` v1.0.0, static mount, Jinja2 environment, schema creation at import, all eight handlers |
| Persistence bootstrap | `database.py` | SQLite engine on `./shop.db`, `SessionLocal` factory, `Base`, and the `get_db()` dependency that yields a session and closes it in `finally` |
| Data model | `models.py` | Three SQLAlchemy 2.x declarative tables: `users`, `products`, `orders`, with no relationships, timestamps or validators |
| Request schemas | `schemas.py` | Three Pydantic v2 models (`UserCreate`, `ProductCreate`, `OrderCreate`) whose constraints mirror the columns |
| Credential handling | `security.py` | `hash_password` and `verify_password` using only `hashlib`, `hmac` and `os` |
| Browser front end | `templates/index.html`, `static/app.js` | One page with a "Load products" button that fetches `/products` and prints the JSON, or an error message on failure |
| Dependency manifest | `requirements.txt` | Seven exactly pinned packages covering runtime and test needs in one list |
| Container recipe | `Dockerfile` | `python:3.12-slim`, installs the manifest, copies the tree, exposes 8000 |
| Test suite | `tests/test_api.py`, `tests/test_e2e.py` | Health and validation checks, plus the register → login → product → order → retrieve workflow |

**Core technical approach.** The design favors directness over abstraction:

- **Synchronous handlers with a per-request session.** All handlers are plain `def` functions, and the six database-backed routes declare `db: Session = Depends(get_db)` (`app.py`). `get_db()` opens a session, yields it, and closes it in a `finally` block (`database.py`, lines 8-13), so transaction scope is exactly one request; handlers call `db.commit()` and `db.refresh()` explicitly because the session factory sets `autocommit=False, autoflush=False` (`database.py`, line 5).
- **Validation at the boundary, plain ORM objects on return.** Request bodies are typed as Pydantic models, which yields automatic 422 responses and OpenAPI documentation; responses are returned as raw ORM instances or hand-built dicts with no `response_model`, so no response-shaping layer exists anywhere in the code.
- **Errors as explicit HTTP exceptions.** The only control-flow mechanism for failures is `HTTPException` with 401, 404 and 409 status codes; there is no custom exception handler, middleware, CORS configuration or logging setup in the codebase.
- **Credential storage without third-party crypto.** `hash_password` draws a fresh 16-byte `os.urandom` salt, derives PBKDF2-HMAC-SHA256 over 120,000 iterations, and returns `salt_hex + "$" + digest_hex`, so the salt travels inside the stored string and no separate salt column is needed (`security.py`, lines 3-6). `verify_password` splits on `$`, re-derives, compares with `hmac.compare_digest`, and returns `False` on `ValueError` or `TypeError` so malformed stored values fail closed (`security.py`, lines 8-14).
- **State provisioned by the application itself.** Importing `app.py` runs `Base.metadata.create_all(bind=engine)` (`app.py`, line 11), creating `shop.db` and its tables on first start and leaving existing data intact on later starts.

```mermaid
flowchart LR
  subgraph Clients
    Browser["Browser page<br/>index.html + app.js"]
    APIClient["HTTP client / pytest TestClient"]
  end
  subgraph FastAPIApp["FastAPI application (app.py)"]
    Routes["8 route handlers"]
    Schemas["Pydantic schemas<br/>(schemas.py)"]
    Security["password hashing<br/>(security.py)"]
  end
  subgraph Persistence
    SessionDep["get_db() request-scoped session<br/>(database.py)"]
    ORM["SQLAlchemy models<br/>(models.py)"]
    SQLite[("SQLite file ./shop.db")]
  end
  Browser -->|"GET /products"| Routes
  APIClient --> Routes
  Routes --> Schemas
  Routes --> Security
  Routes --> SessionDep
  SessionDep --> ORM
  ORM --> SQLite
```

### 1.2.3 Success Criteria

**Measurable objectives.** The repository defines its objectives executably, as assertions in the pytest suite, plus a handful of structural properties that a fresh checkout must satisfy. Each row is verifiable without reading intent.

| Objective | Expected result | Verification |
|---|---|---|
| Liveness endpoint contract | `GET /health` body is exactly `{"status": "ok"}` | `tests/test_api.py`, lines 6-7 |
| Input validation rejects bad business values | `POST /products` with `price: -1` returns 422 | `tests/test_api.py`, lines 9-11 |
| Full purchase workflow succeeds | 201 for registration, login, product and order; order total equals `99.98` for two units at `49.99`; retrieval returns 200 | `tests/test_e2e.py`, lines 7-19 |
| Reproducible install | Every dependency exactly pinned with `==`, no ranges or hashes | `requirements.txt` |
| Cold-start readiness | `shop.db` and its tables exist before the first request, with no migration step | `app.py`, line 11; `README.md`, line 36 |
| Container operability | Single process serving `app:app` on `0.0.0.0:8000` | `Dockerfile` |

**Critical success factors.** The fixture only serves its purpose while it stays small and self-sufficient: 13 tracked files that a reviewer can read end to end; zero outbound network calls and zero configuration or secret inputs, so it runs offline after `pip install -r requirements.txt`; storage confined to one local SQLite file that is git-ignored; crypto and validation implemented with the standard library and Pydantic rather than bespoke code; and a documented scan scope that names the four validation tracks the fixture is meant to support (`README.md`, lines 30-34).

**Key performance indicators.** The repository defines none: there is no SLA, latency budget, throughput target, availability objective, error-rate threshold or adoption metric in any file, and the only performance-adjacent text is the README's request for "response-time baselines" as a scanning activity rather than a stated target (`README.md`, line 34). The observable signals the code already provides for anyone measuring it are the constant `/health` response for liveness checks (`app.py`, lines 20-22) and the fixed status-code contract (401, 404, 409, 422) for error-rate accounting.

One measurement caveat follows from the tests themselves: both modules build `TestClient(app)` at import and therefore exercise the real application against the real `./shop.db` (`tests/test_api.py`, lines 1-4; `tests/test_e2e.py`, lines 1-5), isolating runs by generating a unique buyer email per test rather than by swapping in a separate database (`tests/test_e2e.py`, line 8). Repeated runs accumulate rows in `shop.db`, which any baseline built on row counts or timings must account for.


## 1.3 Scope

Scope is defined by what the eight handlers, three tables and three schemas actually implement. Everything the code performs is in scope; everything a reader might reasonably expect from a shop application but that has no statement in the tree is out of scope.

### 1.3.1 In-Scope

**Core features and functionalities.** The must-have capabilities are the full commerce vertical slice: identity creation with hashed credentials, credential verification, catalog write and read, order write and read by identifier, a liveness endpoint, and one browser page that consumes the catalog read. Each capability below is exercised by the shipped test suite or reachable over HTTP from a fresh start.

| Capability group | In-scope behavior | Evidence |
|---|---|---|
| Identity | Register a user with `name`, `email`, `password`; reject duplicate email with 409; persist only a salted PBKDF2 hash | `app.py`, lines 24-30; `security.py`, lines 3-6 |
| Credential verification | Compare a supplied password against the stored hash in constant time; answer 401 on mismatch or unknown email | `app.py`, lines 32-37; `security.py`, lines 8-14 |
| Catalog | Create a product with a positive price and non-negative stock; list all products ordered by `id` | `app.py`, lines 39-47; `schemas.py`, lines 8-11 |
| Ordering | Create an order for an existing user and product with `quantity >= 1`, computing `total` server-side; retrieve an order by `id` | `app.py`, lines 49-64; `schemas.py`, lines 13-16 |
| Operability | Constant `/health` response; server-rendered demo page; static asset serving; auto-created SQLite schema | `app.py`, lines 11-22 |
| Input validation | Type and range validation of every request body with 422 rejection before handler execution | `schemas.py`, lines 3-16 |

**Primary user workflows.** The single documented workflow is the one the end-to-end test executes, and it is the only path that touches every table in sequence:

1. `POST /users` with name, email and password → 201, returns `id` (`tests/test_e2e.py`, lines 9-11).
2. `POST /login` with the same email, password and a name value → 200, returns `user_id` (`tests/test_e2e.py`, lines 12-13).
3. `POST /products` with name, price and stock → 201, returns the created product including `id` (`tests/test_e2e.py`, lines 14-15).
4. `POST /orders` with `user_id`, `product_id`, `quantity` → 201, returns the order with server-computed `total` (`tests/test_e2e.py`, lines 16-18).
5. `GET /orders/{order_id}` → 200 with the persisted order (`tests/test_e2e.py`, line 19).

A second, browser-driven workflow is in scope: `GET /` renders the page, and the "Load products" button issues `GET /products` and prints the JSON, or an "Unable to load products" message on a non-OK response (`static/app.js`, lines 1-9). Every other route is reachable only from an HTTP client or `/docs`.

**Essential integrations.** The system has no external integrations; its integrations are internal and fixed by code:

| Integration | Mechanism | Evidence |
|---|---|---|
| Database | SQLAlchemy engine bound to `sqlite:///./shop.db` with `check_same_thread=False`, one session per request injected by `Depends(get_db)` | `database.py`, lines 4-13 |
| Templating and static assets | `Jinja2Templates(directory="templates")` and `StaticFiles` mounted at `/static` | `app.py`, lines 13-14 |
| API documentation | FastAPI's generated OpenAPI schema and `/docs` UI, advertised in the README | `README.md`, line 23; `app.py`, line 12 |
| Container runtime | Single `uvicorn` process started from the image on port 8000 | `Dockerfile` |

**Key technical requirements.** The in-scope technical contract that implementations and tests can rely on:

| Requirement | Value | Evidence |
|---|---|---|
| Python and framework | Python 3.10+ per README, `python:3.12-slim` in the image; FastAPI `0.115.12`, Pydantic v2 `2.10.6` | `README.md`, line 15; `Dockerfile`, line 1; `requirements.txt` |
| Password policy and storage | 8-128 character password, random 16-byte salt, PBKDF2-HMAC-SHA256 over 120,000 iterations, `salt_hex$digest_hex` format | `schemas.py`, line 6; `security.py`, lines 4-6 |
| Field constraints | User name 2-80, product name 2-120, `price > 0`, `stock >= 0`, `quantity >= 1`, `email` must be a valid address | `schemas.py`, lines 3-16 |
| Storage model | SQLite file in the process working directory; `users.email` unique; `orders.user_id` and `orders.product_id` foreign keys | `database.py`, line 4; `models.py`, lines 4-24 |
| Status-code contract | 201 for all three creations, 200 for reads and login, 401 for bad credentials, 404 for missing user/product/order, 409 for duplicate email, 422 for invalid bodies | `app.py`; `tests/test_api.py`, line 11 |

**Implementation boundaries.** The system's edges are narrow enough to state precisely.

| Boundary | Definition | Evidence |
|---|---|---|
| System boundary | One Python process serving one ASGI app; no background workers, queues, schedulers or inter-service calls | `Dockerfile`; `app.py` |
| User groups covered | Anonymous HTTP callers; a single un-roled "customer" concept with no admin, staff or tenant distinction | `models.py`, lines 4-9; absence of role columns |
| Geographic and market coverage | None by design; the app binds a local interface for local or single-container use and carries no locale, currency or tax handling | `README.md`, lines 21-23; `Dockerfile` |
| Data domains included | Identity (`users`), catalog (`products`), orders (`orders`); no cart, payment, shipment or audit domain | `models.py` |

The three included data domains are fully specified as follows.

| Domain | Table | Fields | Notes |
|---|---|---|---|
| Identity | `users` | `id` PK, `name` String(80), `email` String(160) unique indexed, `password_hash` String(256) | Hash only; no plaintext, no salt column, no reset or change path |
| Catalog | `products` | `id` PK, `name` String(120), `price` Float, `stock` Integer default 0 | `stock` is stored but never decremented |
| Ordering | `orders` | `id` PK, `user_id` FK, `product_id` FK, `quantity` Integer, `total` Float | Totals frozen at creation; no status, currency or line items |

### 1.3.2 Out-of-Scope

**Explicitly excluded capabilities.** Each exclusion below was confirmed by repository-wide search rather than by absence from a diagram, so it describes the code as it stands.

| Excluded capability | Evidence of absence |
|---|---|
| Authentication tokens, sessions or cookies | Login returns only `message` and `user_id`; searches for `jwt`, `token`, `oauth`, `bearer`, `cookie`, `authorization` and `session_id` return no matches (`app.py`, lines 32-37) |
| Authorization and per-user data access | `GET /orders/{order_id}` fetches by primary key with no caller identity check (`app.py`, lines 60-64); no route reads an identity header |
| Inventory management | No handler reads, decrements or validates `stock`; orders of any `quantity` succeed regardless of stock (`app.py`, lines 49-58) |
| Update and delete operations | No `PUT`, `PATCH` or `DELETE` route exists; the eight decorators in `app.py` are GET and POST only |
| Read endpoints beyond the two defined | No `GET /users`, `GET /users/{id}`, `GET /products/{id}` or order listing route exists |
| Pagination, filtering and search | No handler accepts query parameters; `GET /products` returns every row ordered by `id` (`app.py`, lines 39-41) |
| Payment, cart, checkout, tax and shipping | No table, schema, route or UI element covers them; the page offers only a products fetch (`templates/index.html`; `static/app.js`) |
| Response contracts and serialization control | No `response_model`, custom serializer or response envelope exists; ORM instances are returned directly (`app.py`, lines 43-64) |
| Observability and resilience controls | No `logging`, middleware, exception handler, metrics, tracing, retry or rate limiting anywhere in the tree |
| Configuration and secret management | No `os.environ` or `getenv` usage, no settings module, no `.env` file (only a `.gitignore` entry for one); engine URL and PBKDF2 parameters are hard-coded |
| Schema migration path | Only `Base.metadata.create_all` at import; no migration tooling or version table (`app.py`, line 11) |
| CORS and transport security | No CORS middleware and no TLS termination in the app or `Dockerfile` |
| Delivery automation and packaging | No CI configuration, no `LICENSE`, no package metadata, no `Makefile` (`git ls-files` returns 13 files) |
| Documentation hygiene | `README.md` retains unresolved merge-conflict markers at lines 1 and 37-39 |

**Future phase considerations.** The repository contains no roadmap, backlog, TODO markers or versioned phase plan, so no future phase is specified here. The only forward-looking statements in the tree are the README's "Suggested scan scope", which proposes the validation activities the fixture should support, and the "Features" list, which describes capabilities already implemented (`README.md`, lines 6-12, 30-34). Any extension — tokens, inventory enforcement, order status, migrations — would be new scope rather than planned scope.

**Integration points not covered.** Nothing in the system talks to a payment processor, email or notification provider, external identity provider, product information source, analytics pipeline, message broker, cache, object store or enterprise data warehouse. No retry, webhook or callback handling exists for any such system, and no configuration surface would allow one to be connected without code changes.

**Unsupported use cases.** The following uses fall outside both the implementation and the stated intent:

| Use case | Why unsupported |
|---|---|
| Real customer or personal data | README states directly that the demo must not be used for real customer data, and authentication is "simplified for test-fixture purposes" (`README.md`, line 36) |
| Production commerce operations | README disclaims production readiness; absence of inventory control, payment, refunds and audit trail (`README.md`, line 4) |
| Multi-user or multi-tenant serving at scale | Single SQLite file with a shared engine and `check_same_thread=False` (`database.py`, line 4); no pooling, tenant isolation or write-contention handling |
| Regulated or audited workloads | No audit log, access log, data-retention control, PII minimization beyond password hashing, or encryption at rest |
| Administrative and self-service account management | No admin routes, password reset, password change, email verification or account deletion |
| Financial accuracy guarantees | Money stored as `Float` with a rounded total; no integer minor units, currency field or tax computation (`models.py`, lines 15, 24; `app.py`, line 56) |


## 1.4 References

- `README.md` - project title and purpose as a scanning/test-generation fixture, disclaimer of production readiness, feature list, local run and test instructions, "Suggested scan scope" validation tracks, the "simplified authentication / no real customer data" warning, and the unresolved merge-conflict markers at lines 1 and 37-39
- `app.py` - FastAPI app identity (`Shop Demo API` v1.0.0), static mount, Jinja2 environment, `Base.metadata.create_all` at import, the eight route handlers with their status codes and error messages, and the server-side order total computation
- `database.py` - SQLite engine on `./shop.db` with `check_same_thread=False`, `sessionmaker(autocommit=False, autoflush=False)`, and the `get_db()` request-scoped dependency
- `models.py` - the `users`, `products` and `orders` tables with column types, uniqueness, foreign keys and the `stock` default
- `schemas.py` - Pydantic v2 request models and every field constraint (name lengths, `EmailStr`, password length, `price > 0`, `stock >= 0`, `quantity >= 1`)
- `security.py` - PBKDF2-HMAC-SHA256 hashing with a 16-byte random salt and 120,000 iterations, the `salt_hex$digest_hex` storage format, and constant-time verification that fails closed
- `requirements.txt` - the seven exactly pinned dependencies that establish the stack and its versions
- `Dockerfile` - `python:3.12-slim` base image, install-and-copy steps, `EXPOSE 8000`, and the single `uvicorn app:app` command
- `.gitignore` - ignores for `shop.db`, `.venv`, `.env`, `__pycache__/` and `.pytest_cache/`
- `templates/index.html` - the single demo page, its "Shop Demo" heading, validation-fixture wording and "Load products" button
- `static/app.js` - the browser workflow that fetches `/products` and renders JSON or an error message
- `tests/test_api.py` - the `/health` response contract and the 422 rejection of a negative product price
- `tests/test_e2e.py` - the register → login → create product → place order → retrieve order workflow, the `99.98` order total assertion, and the module-level `TestClient` against the real database
- `templates/` - contained the single rendered page used by `GET /`
- `static/` - contained the single client-side script mounted at `/static`
- `tests/` - contained the two pytest modules that encode the measurable objectives
- Git history and branches (`5b2157e`, `0037d5b`, `8b13e1d`; branches `0112_01`, `main`, `origin/0112_01`, `origin/2411_01`, `origin/main`; `git ls-files`) - established the 13-file footprint, the absence of CI/license/migration artifacts, and the per-exercise branch structure

No web sources were used; every statement in this section is grounded in the repository files listed above.


# 2. Product Requirements

## 2.1 Feature Catalog

### 2.1.1 Catalog Overview

The catalog contains thirteen features, and every one of them is implemented in the repository rather than proposed: each maps to one or more route handlers in `app.py`, to a supporting module (`security.py`, `schemas.py`, `database.py`, `models.py`), or to a shipped artifact (`templates/index.html`, `static/app.js`, `Dockerfile`, `tests/`). The set is closed — a repository-wide search of the thirteen tracked files finds no route, module or asset outside these features.

| Feature ID | Feature name | Category | Priority |
|---|---|---|---|
| F-001 | User Registration | Identity and Access | Critical |
| F-002 | Password Hashing and Verification | Security | Critical |
| F-003 | User Login | Identity and Access | Critical |
| F-004 | Product Creation | Catalog Management | Critical |
| F-005 | Product Listing | Catalog Management | High |
| F-006 | Order Creation | Ordering | Critical |
| F-007 | Order Retrieval | Ordering | High |
| F-008 | Request Body Validation | API Contract | High |
| F-009 | Health Check | Operability | Medium |
| F-010 | Browser Demo Page and Static Assets | Presentation | Low |
| F-011 | SQLite Persistence and Schema Provisioning | Data Management | Critical |
| F-012 | Container Packaging | Delivery | Medium |
| F-013 | Automated Acceptance Test Suite | Quality Assurance | High |

**Priority rationale.** Critical marks a feature without which the one documented user workflow — register → login → create product → place order → retrieve order (`README.md`, lines 30-34) — cannot complete, or a feature that protects stored credentials (F-002). High marks the read paths and the boundary guarantee the workflow depends on (F-005, F-007, F-008) and the executable acceptance check itself (F-013). Medium covers operability and delivery conveniences that no workflow step consumes (F-009, F-012). Low covers the demonstration page, which `static/app.js` alone depends on (F-010).

| Priority | Feature count | Feature IDs |
|---|---|---|
| Critical | 6 | F-001, F-002, F-003, F-004, F-006, F-011 |
| High | 4 | F-005, F-007, F-008, F-013 |
| Medium | 2 | F-009, F-012 |
| Low | 1 | F-010 |

**Status.** All thirteen features carry status Completed at the baseline commit `5b2157e` ("Resolve README merge conflict"), the last commit on the working branch `0112_01`. Completed here means the behavior exists in the source tree; it is not a claim of runtime verification, because the repository ships no CI workflow, no test-runner configuration and no installed environment (the repository root holds only `.git`, `.gitignore` and `.pytest_cache` beyond the tracked files).

| Status | Feature count | Feature IDs |
|---|---|---|
| Completed | 13 | F-001 through F-013 |
| Proposed / Approved / In Development | 0 | None — no backlog, roadmap, TODO marker or unimplemented stub exists in the tree |

### 2.1.2 F-001 — User Registration

| Feature ID | Category | Priority | Status |
|---|---|---|---|
| F-001 | Identity and Access | Critical | Completed |

**Overview.** `POST /users` accepts `name`, `email` and `password`, rejects an email that is already registered with HTTP 409 "Email already registered", stores a PBKDF2 hash in place of the password, and answers HTTP 201 with only `id`, `name` and `email` (`app.py`, lines 24-30).

**Business value.** Registration creates the identity record that every order references through `orders.user_id` (`models.py`, line 21), so it is the first step of the only documented end-to-end workflow (`README.md`, line 33) and the fixture's principal target for authentication-flow scanning.

**User benefits.** One request produces a usable account, a duplicate attempt returns an explicit conflict rather than a second account, and the response omits all credential material.

**Technical context.** The handler runs synchronously with a request-scoped session (`db: Session = Depends(get_db)`), performs a `SELECT` on `User.email` before inserting (`app.py`, line 26), then calls `db.add`, `db.commit` and `db.refresh` (`app.py`, line 29) so the generated primary key is available for the response dict.

**Dependencies.**

- **Prerequisite features:** F-002 (the hash it stores), F-008 (body validation), F-011 (engine, session and `users` table).
- **System dependencies:** `database.get_db`, `models.User`, `schemas.UserCreate`, `security.hash_password`.
- **External dependencies:** `fastapi==0.115.12`, `sqlalchemy==2.0.38`, `pydantic[email]==2.10.6` (`requirements.txt`).
- **Integration requirements:** JSON over HTTP `POST /users`; documented in the generated OpenAPI schema at `/docs`; exercised by `tests/test_e2e.py`, lines 9-11.

### 2.1.3 F-002 — Password Hashing and Verification

| Feature ID | Category | Priority | Status |
|---|---|---|---|
| F-002 | Security | Critical | Completed |

**Overview.** `security.py` provides exactly two functions. `hash_password` draws a fresh 16-byte `os.urandom` salt, derives PBKDF2-HMAC-SHA256 over 120,000 iterations and returns `salt_hex + "$" + digest_hex` (`security.py`, lines 3-6). `verify_password` splits the stored string, re-derives the digest with the embedded salt and compares with `hmac.compare_digest`, returning `False` on `ValueError` or `TypeError` (`security.py`, lines 8-14).

**Business value.** Credential material is never stored or returned in plaintext, the salt travels inside the stored string so no second column exists, and the implementation needs no third-party cryptography. It is the unit-level target named in the README scan scope ("Unit: input validation and password hashing/verification", `README.md`, line 31).

**User benefits.** A database dump does not reveal passwords, per-user salts prevent cross-account precomputation, and verification fails closed instead of raising on a malformed stored value.

**Technical context.** The module imports only `hashlib`, `hmac` and `os`. Iterations and salt size are hard-coded rather than configured, and the stored value is 97 characters (32 hex salt + `$` + 64 hex digest), comfortably inside the `String(256)` column (`models.py`, line 9).

**Dependencies.**

- **Prerequisite features:** none.
- **System dependencies:** consumed by F-001 (`app.py`, line 28) and F-003 (`app.py`, line 35); persists into `users.password_hash`.
- **External dependencies:** Python standard library only — no package in `requirements.txt` is required.
- **Integration requirements:** imported at `app.py`, line 9; unit-testable as pure functions with no session or framework involvement.

### 2.1.4 F-003 — User Login

| Feature ID | Category | Priority | Status |
|---|---|---|---|
| F-003 | Identity and Access | Critical | Completed |

**Overview.** `POST /login` looks up the user by email and returns HTTP 200 with `{"message": "Login successful", "user_id": <id>}` when the supplied password verifies, or HTTP 401 "Invalid credentials" when the email is unknown or the password does not match (`app.py`, lines 32-37).

**Business value.** It proves that the stored hash verifies against user input, closing the credential loop that F-001 and F-002 open, and it is step two of the documented workflow (`tests/test_e2e.py`, lines 12-13).

**User benefits.** A single, uniform 401 covers both failure modes, so the response does not distinguish an unknown account from a wrong password.

**Technical context.** The handler declares `payload: UserCreate` (`app.py`, line 33), so it reuses the registration schema: a `name` of 2-80 characters is mandatory and then unused, and the same 8-128 character password rule applies. No token, cookie, session or identity header is produced or consumed; `README.md`, line 36 states that authentication is "simplified for test-fixture purposes".

**Dependencies.**

- **Prerequisite features:** F-001 (the account), F-002 (verification), F-008 (body validation), F-011 (persistence).
- **System dependencies:** `models.User`, `schemas.UserCreate`, `security.verify_password`, `database.get_db`.
- **External dependencies:** `fastapi==0.115.12`, `sqlalchemy==2.0.38`, `pydantic==2.10.6`.
- **Integration requirements:** JSON over HTTP `POST /login`; exercised by `tests/test_e2e.py`, lines 12-13, which posts `name`, `email` and `password`.

### 2.1.5 F-004 — Product Creation

| Feature ID | Category | Priority | Status |
|---|---|---|---|
| F-004 | Catalog Management | Critical | Completed |

**Overview.** `POST /products` validates `name` (2-120 characters), `price` (greater than zero) and `stock` (zero or more), persists the row and answers HTTP 201 with the stored product including its generated `id` (`app.py`, lines 43-47).

**Business value.** It supplies the catalog rows an order must reference, so it is the third step of the documented workflow (`tests/test_e2e.py`, lines 14-15), and it is the fixture's demonstration of domain-range validation rejecting bad input.

**User benefits.** A single call creates a product; a negative price or blank name is refused with 422 before any row is written.

**Technical context.** The handler persists `Product(**payload.model_dump())` (`app.py`, line 45), relying on the deliberate name-for-name correspondence between `ProductCreate` (`schemas.py`, lines 8-11) and the `Product` model (`models.py`, lines 11-16). It returns the ORM instance directly, so the response carries `id`, `name`, `price` and `stock` with no response-shaping layer.

**Dependencies.**

- **Prerequisite features:** F-008 (validation), F-011 (persistence and the `products` table).
- **System dependencies:** `models.Product`, `schemas.ProductCreate`, `database.get_db`.
- **External dependencies:** `fastapi==0.115.12`, `sqlalchemy==2.0.38`, `pydantic==2.10.6`.
- **Integration requirements:** JSON over HTTP `POST /products`; verified for rejection by `tests/test_api.py`, lines 9-11, and for success by `tests/test_e2e.py`, lines 14-15.

### 2.1.6 F-005 — Product Listing

| Feature ID | Category | Priority | Status |
|---|---|---|---|
| F-005 | Catalog Management | High | Completed |

**Overview.** `GET /products` returns every product ordered by ascending `id` as a JSON array of full rows (`app.py`, lines 39-41).

**Business value.** It is the catalog read path and the only endpoint the browser page consumes, which makes it the seam between the API and the shipped front end.

**User benefits.** One unauthenticated request yields the whole catalog without query parameters or paging setup.

**Technical context.** The body is the single expression `db.query(Product).order_by(Product.id).all()` — the only `order_by` in the codebase and the only query with no filter, limit or offset. There is no pagination, search, sorting option or response model, so the payload size grows with the table.

**Dependencies.**

- **Prerequisite features:** F-004 (rows to list), F-011 (persistence).
- **System dependencies:** `models.Product`, `database.get_db`.
- **External dependencies:** `fastapi==0.115.12`, `sqlalchemy==2.0.38`.
- **Integration requirements:** consumed by `static/app.js`, line 5 (`fetch("/products")`); no test in the suite asserts this route, since `tests/test_api.py` and `tests/test_e2e.py` never issue `GET /products`.

### 2.1.7 F-006 — Order Creation

| Feature ID | Category | Priority | Status |
|---|---|---|---|
| F-006 | Ordering | Critical | Completed |

**Overview.** `POST /orders` accepts `user_id`, `product_id` and `quantity`, answers 404 "User not found" or "Product not found" when either reference is missing, computes `total` on the server as `round(product.price * payload.quantity, 2)` and answers HTTP 201 with the stored order (`app.py`, lines 49-58).

**Business value.** This is the system's transaction of record: it joins identity, catalog and pricing into one persisted row and is the fourth step of the documented workflow, where the total is asserted to equal `99.98` for two units at `49.99` (`tests/test_e2e.py`, lines 16-18).

**User benefits.** The client never supplies a price or total, so the amount charged cannot be set by the caller; a wrong user or product identifier produces an explicit 404 rather than a dangling row.

**Technical context.** The handler issues two primary-key lookups (`app.py`, lines 51-52) and then writes `Order(user_id, product_id, quantity, total)`. `stock` is neither read nor decremented, so quantity is unbounded above one; the order carries no status, currency or line items, and the total is frozen at creation.

**Dependencies.**

- **Prerequisite features:** F-001 and F-004 (the referenced user and product), F-008 (validation), F-011 (persistence and the `orders` table).
- **System dependencies:** `models.Order`, `models.User`, `models.Product`, `schemas.OrderCreate`, `database.get_db`.
- **External dependencies:** `fastapi==0.115.12`, `sqlalchemy==2.0.38`, `pydantic==2.10.6`.
- **Integration requirements:** JSON over HTTP `POST /orders`; end-to-end coverage at `tests/test_e2e.py`, lines 16-18.

### 2.1.8 F-007 — Order Retrieval

| Feature ID | Category | Priority | Status |
|---|---|---|---|
| F-007 | Ordering | High | Completed |

**Overview.** `GET /orders/{order_id}` returns the stored order as JSON, or HTTP 404 "Order not found" when no row has that identifier (`app.py`, lines 60-64).

**Business value.** It is the read-back that makes persistence observable, and the final step of the documented workflow (`tests/test_e2e.py`, line 19).

**User benefits.** An order can be confirmed after creation by identifier, with the server-computed total included in the response.

**Technical context.** The path parameter is typed `int`, so a non-integer path is rejected by FastAPI with 422 before the handler runs. The query filters on primary key alone and never examines a caller identity, so any order is readable by anyone who knows its number — a deliberate simplification consistent with the absence of authentication state anywhere in the application.

**Dependencies.**

- **Prerequisite features:** F-006 (the order), F-011 (persistence).
- **System dependencies:** `models.Order`, `database.get_db`.
- **External dependencies:** `fastapi==0.115.12`, `sqlalchemy==2.0.38`.
- **Integration requirements:** HTTP `GET /orders/{order_id}`; exercised at `tests/test_e2e.py`, line 19, which asserts status 200 for the freshly created order.

### 2.1.9 F-008 — Request Body Validation

| Feature ID | Category | Priority | Status |
|---|---|---|---|
| F-008 | API Contract | High | Completed |

**Overview.** Three Pydantic v2 models enforce the API's input contract: `UserCreate` (name 2-80, a valid email address, password 8-128), `ProductCreate` (name 2-120, price greater than zero, stock zero or more) and `OrderCreate` (`quantity` at least 1, integer identifiers) (`schemas.py`, lines 3-16). FastAPI rejects a non-conforming body with HTTP 422 before any handler executes.

**Business value.** It is a single, declarative boundary that keeps malformed data out of every write path and generates the request schemas published at `/docs`; it is the "input validation" unit the README names as a scan target (`README.md`, line 31).

**User benefits.** Errors arrive as structured 422 responses identifying the offending fields instead of as handler exceptions or partially written rows.

**Technical context.** Constraints mirror the column widths (`name` 80 and 120, `email` 160, `password_hash` 256). `EmailStr` requires the `email` extra of `pydantic==2.10.6`. Validation covers types and ranges only: there is no cross-field rule, no password-complexity rule, no normalization (no case folding or trimming anywhere in the code), and no response model, so outgoing payloads are unvalidated.

**Dependencies.**

- **Prerequisite features:** none.
- **System dependencies:** imported by `app.py`, line 8; every write handler declares one of the three models.
- **External dependencies:** `pydantic[email]==2.10.6` with `email-validator` resolved through the `[email]` extra and therefore not pinned.
- **Integration requirements:** automatic 422 responses on `POST /users`, `POST /login`, `POST /products` and `POST /orders`; asserted by `tests/test_api.py`, lines 9-11.

### 2.1.10 F-009 — Health Check

| Feature ID | Category | Priority | Status |
|---|---|---|---|
| F-009 | Operability | Medium | Completed |

**Overview.** `GET /health` returns the constant object `{"status": "ok"}` (`app.py`, lines 20-22).

**Business value.** It gives any supervisor, container orchestrator or test runner a liveness signal that does not depend on the database, the templates or the filesystem.

**User benefits.** A checker learns whether the process is serving requests without side effects and without credentials.

**Technical context.** The handler takes no parameters, opens no session and renders nothing, so it survives a database outage; it reports neither version, uptime nor dependency status. The response body is asserted exactly by `tests/test_api.py`, lines 6-7.

**Dependencies.**

- **Prerequisite features:** none.
- **System dependencies:** the FastAPI application object only.
- **External dependencies:** `fastapi==0.115.12`.
- **Integration requirements:** HTTP `GET /health`; the `Dockerfile` declares no `HEALTHCHECK` directive, so no container-level probe consumes it by default.

### 2.1.11 F-010 — Browser Demo Page and Static Assets

| Feature ID | Category | Priority | Status |
|---|---|---|---|
| F-010 | Presentation | Low | Completed |

**Overview.** `GET /` renders `templates/index.html` as HTML (`app.py`, lines 16-18), the `/static` directory is mounted as a static asset route (`app.py`, line 13), and the page's "Load products" button fetches `GET /products` and prints the JSON, or the message `Unable to load products: <detail>` on failure (`static/app.js`, lines 1-9).

**Business value.** It makes the API demonstrable to a human without an HTTP client, and the page states the project's purpose in the rendered text ("Sample application for Proactive Insights Testing validation", `templates/index.html`, line 3).

**User benefits.** One click shows the catalog; renderings use `textContent`, so payload text is displayed literally and never interpreted as markup.

**Technical context.** `Jinja2Templates` is configured with `directory="templates"` and the handler passes a `request` context, but the template contains no Jinja syntax and receives no variables. The DOM contract is the two identifiers `load` and `output`. The script throws `new Error("HTTP <status>")` for a non-2xx response rather than parsing the body, and there is no form, navigation, styling, framework or inline script.

**Dependencies.**

- **Prerequisite features:** F-005 (the endpoint it calls).
- **System dependencies:** `templates/index.html`, `static/app.js`, the `/static` mount `app.py`, line 13.
- **External dependencies:** `jinja2==3.1.5`, plus the browser's `fetch` and `JSON` globals.
- **Integration requirements:** `GET /` and `GET /static/app.js`; not covered by the test suite.

### 2.1.12 F-011 — SQLite Persistence and Schema Provisioning

| Feature ID | Category | Priority | Status |
|---|---|---|---|
| F-011 | Data Management | Critical | Completed |

**Overview.** `database.py` builds one SQLAlchemy engine on `sqlite:///./shop.db` with `check_same_thread=False`, a `SessionLocal` factory with `autocommit=False` and `autoflush=False`, the declarative `Base`, and the `get_db()` generator that yields a session and closes it in a `finally` block (`database.py`, lines 4-13). `models.py` declares the three tables `users`, `products` and `orders` (`models.py`, lines 4-24). Importing `app.py` runs `Base.metadata.create_all(bind=engine)`, so the file and its tables exist before the first request (`app.py`, line 11).

**Business value.** Storage requires no server, no configuration and no migration step, which is what lets a fresh checkout run offline after a single `pip install`; the README states that `shop.db` "is created automatically at runtime" (`README.md`, line 36).

**User benefits.** Data survives process restarts in one local file that is git-ignored (`.gitignore`, `shop.db`), and every request works against a freshly opened, reliably closed session.

**Technical context.** The schema has no `relationship()`, no timestamps, no cascade or `ondelete` rule, no `PRAGMA foreign_keys` (so SQLite does not enforce the two foreign keys), and money in `Float` for both `products.price` and `orders.total`. One engine is shared across the framework's threadpool workers, and `create_all` never alters an existing schema.

**Dependencies.**

- **Prerequisite features:** none — every write and read feature depends on it.
- **System dependencies:** `models.User`, `models.Product`, `models.Order`, consumed by all six database-backed handlers through `Depends(get_db)`.
- **External dependencies:** `sqlalchemy==2.0.38`; SQLite itself ships with the Python runtime.
- **Integration requirements:** the `./shop.db` file in the process working directory; `docker` deployments therefore keep state inside the container's writable layer.

### 2.1.13 F-012 — Container Packaging

| Feature ID | Category | Priority | Status |
|---|---|---|---|
| F-012 | Delivery | Medium | Completed |

**Overview.** The `Dockerfile` builds on `python:3.12-slim`, sets `WORKDIR /app`, installs the pinned manifest with `pip install --no-cache-dir -r requirements.txt`, copies the tree, exposes port 8000 and starts `uvicorn app:app --host 0.0.0.0 --port 8000` (`Dockerfile`, lines 1-7).

**Business value.** It packages the demo as one reproducible artifact that needs no local Python toolchain, and it is the only place that fixes the process's bind address and port.

**User benefits.** A single `docker build` and `docker run -p 8000:8000` yields the API, the page and `/docs` without environment setup.

**Technical context.** The image inherits exact pinning from `requirements.txt` but resolves the `[standard]` and `[email]` extras at build time. It runs as root, declares no `HEALTHCHECK`, ships no `.dockerignore` (so `COPY . .` copies whatever sits in the build context), and terminates no TLS.

**Dependencies.**

- **Prerequisite features:** F-011 (the application must import and create its schema) and F-001 through F-010 (the behavior packaged).
- **System dependencies:** `requirements.txt`, `app.py`.
- **External dependencies:** the base image `python:3.12-slim`, and `uvicorn[standard]==0.34.0` as the server.
- **Integration requirements:** inbound TCP on port 8000; no other port, volume or service is declared.

### 2.1.14 F-013 — Automated Acceptance Test Suite

| Feature ID | Category | Priority | Status |
|---|---|---|---|
| F-013 | Quality Assurance | High | Completed |

**Overview.** Two pytest modules provide the executable definition of done. `tests/test_api.py` asserts that `GET /health` returns exactly `{"status": "ok"}` and that a product with a negative price is rejected with 422 (`tests/test_api.py`, lines 6-11). `tests/test_e2e.py` registers a buyer, logs in, creates a product, places an order for two units and asserts the total is `99.98`, then retrieves the order with status 200 (`tests/test_e2e.py`, lines 7-19).

**Business value.** It converts the README's documented workflow (`README.md`, lines 30-34) into assertions that a runner can execute, which is the repository's stated reason to exist as a validation fixture.

**User benefits.** `pytest -v` gives an immediate pass/fail signal across liveness, validation and the full commerce path.

**Technical context.** Both modules construct `TestClient(app)` at import time and drive the real application in process, so requests cross the framework and Pydantic boundaries but no socket. There is no `conftest.py`, fixture, dependency override, database isolation or cleanup: the end-to-end test writes real rows into `./shop.db` and isolates repeat runs only by generating a unique buyer email per run (`tests/test_e2e.py`, line 8). No test covers `GET /products`, the duplicate-email 409, the 401 login path, the 404 paths, `GET /`, or the static asset.

**Dependencies.**

- **Prerequisite features:** F-001 through F-011 (the behavior under test).
- **System dependencies:** `app.py` must be importable from the repository root, and importing it creates the SQLite schema.
- **External dependencies:** `pytest==8.3.4` as the runner and `httpx==0.28.1` as the transport `TestClient` requires.
- **Integration requirements:** in-process ASGI invocation with no network; the suite shares the developer's `./shop.db`.


## 2.2 Functional Requirements

### 2.2.1 F-001 — User Registration Requirements

Requirements realized by `create_user` (`app.py`, lines 24-30) under the `UserCreate` schema (`schemas.py`, lines 3-6).

| Requirement ID | Description | Acceptance Criteria | Priority |
|---|---|---|---|
| F-001-RQ-001 | Register a user from name, email and password | `POST /users` with name "Test Buyer", a unique valid email and an 8-128 character password returns 201; the body keys are exactly `id`, `name`, `email` | Must-Have |
| F-001-RQ-002 | Reject an email that is already registered | A second `POST /users` with the same email returns 409 with detail "Email already registered"; the `users` row count is unchanged | Must-Have |
| F-001-RQ-003 | Store credentials only as a derived hash | The persisted `users.password_hash` matches `<32 hex>$<64 hex>`; the response contains no `password` or hash field | Must-Have |
| F-001-RQ-004 | Return the generated identifier | The returned `id` equals the new `users.id` and is accepted as `orders.user_id` by `POST /orders` | Must-Have |
| F-001-RQ-005 | Reject non-conforming bodies before persistence | A 1-character or 81-character name, an invalid email, or a 7-character password each return 422 and create no row | Must-Have |

| Requirement ID | Complexity | Input Parameters | Output / Response |
|---|---|---|---|
| F-001-RQ-001 | Low | JSON body `{name, email, password}` | 201 `{id, name, email}` |
| F-001-RQ-002 | Low | Same body with an existing email | 409 `{"detail": "Email already registered"}` |
| F-001-RQ-003 | Low | Plaintext password, body-only | Row with `password_hash` String(256); no credential in the response |
| F-001-RQ-004 | Low | None beyond RQ-001 | Integer `id` from the SQLite primary key |
| F-001-RQ-005 | Low | Body outside the `UserCreate` constraints | 422 validation detail |

| Requirement ID | Business & Data Rules | Security & Compliance | Performance & Data Requirements |
|---|---|---|---|
| F-001-RQ-001 | Email is compared by exact equality with no case folding or trimming anywhere in the code | Plaintext password exists only in the request body and handler memory | No stated latency target; one indexed `SELECT` plus one `INSERT` |
| F-001-RQ-002 | Uniqueness is enforced first by a pre-insert `SELECT`; the unique index on `users.email` is the backstop | The 409 discloses that an email is registered | No stated target; two statements per request |
| F-001-RQ-003 | `password_hash` is `nullable=False`; PBKDF2-HMAC-SHA256, 120,000 iterations, 16-byte salt | Hash never logged, returned or transported; README forbids real customer data (`README.md`, line 36) | Stored value is 97 characters inside String(256) |
| F-001-RQ-004 | `id` is `INTEGER PRIMARY KEY`; needed because `orders.user_id` is a `NOT NULL` foreign key | None | Schema-dependent, populated by `db.refresh` after commit |
| F-001-RQ-005 | Password rule is length only; no complexity rule exists | The 422 body is FastAPI's default validation detail, returned unmodified and unredacted | No writes occur on rejection |

### 2.2.2 F-002 — Password Hashing and Verification Requirements

Requirements realized by `hash_password` and `verify_password` (`security.py`, lines 3-14).

| Requirement ID | Description | Acceptance Criteria | Priority |
|---|---|---|---|
| F-002-RQ-001 | Produce a self-describing salted digest | `hash_password("StrongPass123")` returns a string matching `<32 lowercase hex>$<64 lowercase hex>` | Must-Have |
| F-002-RQ-002 | Draw a fresh salt on every call | Two calls with the same password return different strings, and both verify successfully | Must-Have |
| F-002-RQ-003 | Verify by re-deriving with the embedded salt | `verify_password(correct, stored)` returns `True`; a wrong password returns `False` | Must-Have |
| F-002-RQ-004 | Fail closed on unusable input rather than propagate an error | A stored string without the `$` separator, or with a non-hex salt, returns `False`; a password that cannot be encoded returns `False` | Must-Have |

| Requirement ID | Complexity | Input Parameters | Output / Response |
|---|---|---|---|
| F-002-RQ-001 | Low | `password: str` | 97-character `str`: `salt_hex + "$" + digest_hex` |
| F-002-RQ-002 | Low | `password: str` supplied twice | Two unequal strings, both of which verify |
| F-002-RQ-003 | Low | `password: str`, `stored: str` | `bool` |
| F-002-RQ-004 | Low | Malformed `stored`, or a password that cannot be encoded | `False`, with no exception escaping |

| Requirement ID | Business & Data Rules | Security & Compliance | Performance & Data Requirements |
|---|---|---|---|
| F-002-RQ-001 | Salt is 16 bytes from `os.urandom`; digest is PBKDF2-HMAC-SHA256 over 120,000 iterations | The salt travels inside the stored value, so no separate salt column or plaintext exists | Hard-coded cost: 120,000 iterations per hash; no stated latency target |
| F-002-RQ-002 | A new salt is generated per call | Identical passwords yield unrelated stored values, defeating cross-account precomputation | Same cost as RQ-001 |
| F-002-RQ-003 | Iterations are not stored, so changing the constant would invalidate existing hashes | Comparison uses `hmac.compare_digest`, so it is constant-time | One derivation per verification, equal to the hash cost |
| F-002-RQ-004 | Failure is reported as `False`, which callers treat as bad credentials | Only `ValueError` and `TypeError` are caught; a stored value of `None` would raise `AttributeError` (`security.py`, line 13), unreachable while the column is `NOT NULL` | No database access; pure computation |

### 2.2.3 F-003 — User Login Requirements

Requirements realized by `login` (`app.py`, lines 32-37).

| Requirement ID | Description | Acceptance Criteria | Priority |
|---|---|---|---|
| F-003-RQ-001 | Authenticate a registered user | `POST /login` with the registered email and correct password returns 200 with body `{"message": "Login successful", "user_id": <id>}` | Must-Have |
| F-003-RQ-002 | Reject an unknown email | Returns 401 with detail "Invalid credentials" | Must-Have |
| F-003-RQ-003 | Reject a wrong password | Returns 401 with the same status and detail as RQ-002 | Must-Have |
| F-003-RQ-004 | Issue no credential artifact | The response sets no cookie, carries no token field, and no other route reads an identity | Must-Have |
| F-003-RQ-005 | Accept the registration schema as its body contract | A login body without `name` returns 422 even though the handler never uses `name` | Should-Have |

| Requirement ID | Complexity | Input Parameters | Output / Response |
|---|---|---|---|
| F-003-RQ-001 | Low | JSON `{name, email, password}` typed as `UserCreate` | 200 `{message, user_id}` |
| F-003-RQ-002 | Low | Body with an unregistered email | 401 `{"detail": "Invalid credentials"}` |
| F-003-RQ-003 | Low | Correct email with a wrong password | 401 `{"detail": "Invalid credentials"}` |
| F-003-RQ-004 | Low | Any accepted login | Absence of `Set-Cookie` and of any token field |
| F-003-RQ-005 | Low | Body missing `name` or carrying a 1-character name | 422 validation detail |

| Requirement ID | Business & Data Rules | Security & Compliance | Performance & Data Requirements |
|---|---|---|---|
| F-003-RQ-001 | Lookup by `users.email` equality, then `verify_password` against the stored hash | The supplied password is never compared to plaintext and is never stored | One indexed `SELECT` plus one PBKDF2 derivation per attempt |
| F-003-RQ-002 | An absent user short-circuits before any hash derivation runs | The response does not distinguish an unknown account from a wrong password | One indexed `SELECT` only |
| F-003-RQ-003 | The wrong-password path performs the full hash verification | Identical 401 detail to RQ-002, so the pair leaks no distinction | One `SELECT` plus one derivation |
| F-003-RQ-004 | Session state is deliberately out of scope; `README.md`, line 36 calls authentication "simplified for test-fixture purposes" | No cookie, token, header or server-side session exists, and no CSRF surface is introduced | No session store, cache or token table |
| F-003-RQ-005 | Schema reuse is the cause: the handler declares `payload: UserCreate` (`app.py`, line 33) | `name` is discarded, so no additional data is stored or exposed | No additional query |

### 2.2.4 F-004 — Product Creation Requirements

Requirements realized by `create_product` (`app.py`, lines 43-47) under `ProductCreate` (`schemas.py`, lines 8-11).

| Requirement ID | Description | Acceptance Criteria | Priority |
|---|---|---|---|
| F-004-RQ-001 | Create a product | `POST /products` with name "Test Keyboard", price 49.99 and stock 10 returns 201 with `id`, `name`, `price`, `stock` | Must-Have |
| F-004-RQ-002 | Reject a non-positive price | `price` of 0 or -1 returns 422 and creates no row | Must-Have |
| F-004-RQ-003 | Reject a negative stock | `stock` of -1 returns 422 | Must-Have |
| F-004-RQ-004 | Enforce the name length window | A 1-character or 121-character name returns 422 | Should-Have |
| F-004-RQ-005 | Default an omitted stock to zero | A body without `stock` is rejected as missing by the schema, and a persisted row created with `stock: 0` reads back as 0 | Could-Have |

| Requirement ID | Complexity | Input Parameters | Output / Response |
|---|---|---|---|
| F-004-RQ-001 | Low | JSON `{name, price, stock}` | 201 full row `{id, name, price, stock}` |
| F-004-RQ-002 | Low | `price <= 0` | 422 validation detail |
| F-004-RQ-003 | Low | `stock < 0` | 422 validation detail |
| F-004-RQ-004 | Low | `len(name)` outside 2-120 | 422 validation detail |
| F-004-RQ-005 | Low | `stock` omitted from the body | 422 (the field is required by the schema; the column default applies only on direct ORM inserts) |

| Requirement ID | Business & Data Rules | Security & Compliance | Performance & Data Requirements |
|---|---|---|---|
| F-004-RQ-001 | Payload fields map one-to-one to `Product` columns through `payload.model_dump()` (`app.py`, line 45) | No authentication or authorization is required; any caller may add catalog rows | One `INSERT` plus `db.refresh`; no stated latency target |
| F-004-RQ-002 | `price` is `Float NOT NULL`; the lower bound lives only in the schema, since the table carries no `CHECK` constraint | A direct database write could bypass the rule | No index on `price`; no stated target |
| F-004-RQ-003 | `stock` is `Integer NOT NULL` with a column default of 0 | No upper bound exists, so any non-negative value is accepted | No stated target |
| F-004-RQ-004 | The window matches the `String(120)` column width | None | None |
| F-004-RQ-005 | The schema requires the field, so the column default is unreachable through HTTP | None | None |

### 2.2.5 F-005 — Product Listing Requirements

Requirements realized by `list_products` (`app.py`, lines 39-41).

| Requirement ID | Description | Acceptance Criteria | Priority |
|---|---|---|---|
| F-005-RQ-001 | List the whole catalog | `GET /products` returns 200 with a JSON array containing every `products` row | Must-Have |
| F-005-RQ-002 | Order results by ascending identifier | `id` values appear in non-decreasing order | Should-Have |
| F-005-RQ-003 | Require no credentials | A request with no headers or credentials returns 200 | Must-Have |
| F-005-RQ-004 | Return an empty array for an empty catalog | Against a freshly created `shop.db`, the response is 200 with `[]` | Could-Have |

| Requirement ID | Complexity | Input Parameters | Output / Response |
|---|---|---|---|
| F-005-RQ-001 | Low | None — no path, query or body parameters | 200, JSON array of `{id, name, price, stock}` |
| F-005-RQ-002 | Low | None | Array ordered by `id` |
| F-005-RQ-003 | Low | None | 200 without any credential header |
| F-005-RQ-004 | Low | None | 200 `[]` |

| Requirement ID | Business & Data Rules | Security & Compliance | Performance & Data Requirements |
|---|---|---|---|
| F-005-RQ-001 | Unpaginated: the payload grows with the table, since the query has no `limit` or `offset` | The entire catalog is public, with no owner or tenant filtering | One full-table `SELECT`; no stated latency target |
| F-005-RQ-002 | `order_by(Product.id)` is the only ordering clause in the codebase | None | Ordering is satisfied by the primary-key index |
| F-005-RQ-003 | Read access is anonymous by design | No authorization check exists on any read route | None |
| F-005-RQ-004 | Serialization is FastAPI's default over ORM instances | None | None |

### 2.2.6 F-006 — Order Creation Requirements

Requirements realized by `create_order` (`app.py`, lines 49-58) under `OrderCreate` (`schemas.py`, lines 13-16).

| Requirement ID | Description | Acceptance Criteria | Priority |
|---|---|---|---|
| F-006-RQ-001 | Create an order and persist it | `POST /orders` with an existing user, an existing product of price 49.99 and quantity 2 returns 201 with the stored row | Must-Have |
| F-006-RQ-002 | Compute the total on the server | Returned `total` equals `round(price * quantity, 2)`, i.e. 99.98 in the case above | Must-Have |
| F-006-RQ-003 | Reject an unknown user | Returns 404 with detail "User not found" and writes no `orders` row | Must-Have |
| F-006-RQ-004 | Reject an unknown product | Returns 404 with detail "Product not found" and writes no row | Must-Have |
| F-006-RQ-005 | Require a quantity of at least one | `quantity` of 0 or -1, or a non-integer value, returns 422 | Must-Have |
| F-006-RQ-006 | Accept an order regardless of available stock | An order whose `quantity` exceeds `products.stock` still returns 201, and `stock` is unchanged afterwards | Should-Have |

| Requirement ID | Complexity | Input Parameters | Output / Response |
|---|---|---|---|
| F-006-RQ-001 | Medium | JSON `{user_id, product_id, quantity}` | 201 `{id, user_id, product_id, quantity, total}` |
| F-006-RQ-002 | Medium | Product price and requested quantity; no client price or total field exists in the schema | Float `total` rounded to two decimals |
| F-006-RQ-003 | Low | `user_id` with no matching row | 404 `{"detail": "User not found"}` |
| F-006-RQ-004 | Low | `product_id` with no matching row | 404 `{"detail": "Product not found"}` |
| F-006-RQ-005 | Low | `quantity < 1` or non-integer | 422 validation detail |
| F-006-RQ-006 | Low | `quantity` greater than `stock` | 201, with `products.stock` unchanged |

| Requirement ID | Business & Data Rules | Security & Compliance | Performance & Data Requirements |
|---|---|---|---|
| F-006-RQ-001 | Two primary-key lookups precede the insert (`app.py`, lines 51-52); the row stores the resolved `user_id` and `product_id` | No caller identity is required, so any client may order as any user | Three statements: two `SELECT`s and one `INSERT`; no stated latency target |
| F-006-RQ-002 | `total` is `Float` and frozen at creation; no currency, tax or line-item data exists | The client cannot influence price, because no price field is accepted | `round(..., 2)` on a binary float; no decimal or minor-unit arithmetic |
| F-006-RQ-003 | The check is a read, and no transaction spans the lookup and insert | Foreign-key enforcement is not enabled (`PRAGMA foreign_keys` is never set), so the application check is the only guard | One indexed `SELECT`; a concurrent delete between read and insert would yield a dangling reference |
| F-006-RQ-004 | Same pattern as RQ-003 for `products` | Same absence of database-level enforcement | One indexed `SELECT` |
| F-006-RQ-005 | The upper bound is unbounded; only the lower bound is validated | None | None |
| F-006-RQ-006 | No handler reads `stock`; it is stored and validated but never decremented (`models.py`, line 16) | Overselling is possible by design in this fixture | No additional query beyond the product lookup already performed |

### 2.2.7 F-007 — Order Retrieval Requirements

Requirements realized by `get_order` (`app.py`, lines 60-64).

| Requirement ID | Description | Acceptance Criteria | Priority |
|---|---|---|---|
| F-007-RQ-001 | Retrieve a stored order by identifier | `GET /orders/{id}` for an existing order returns 200 with `id`, `user_id`, `product_id`, `quantity`, `total` | Must-Have |
| F-007-RQ-002 | Report an unknown order | A non-existent identifier returns 404 with detail "Order not found" | Must-Have |
| F-007-RQ-003 | Reject a non-integer identifier | `GET /orders/abc` returns 422 without reaching the handler | Should-Have |

| Requirement ID | Complexity | Input Parameters | Output / Response |
|---|---|---|---|
| F-007-RQ-001 | Low | Path parameter `order_id: int` | 200 full `orders` row |
| F-007-RQ-002 | Low | Unused identifier | 404 `{"detail": "Order not found"}` |
| F-007-RQ-003 | Low | Non-integer path segment | 422 validation detail |

| Requirement ID | Business & Data Rules | Security & Compliance | Performance & Data Requirements |
|---|---|---|---|
| F-007-RQ-001 | The query filters on primary key only; no join is performed to expose user or product detail | No identity is required or checked, so any client knowing the id reads the order | One primary-key `SELECT`; no stated latency target |
| F-007-RQ-002 | Absence is reported as 404 rather than an empty body | The response does not reveal whether the order belonged to another user | One primary-key `SELECT` |
| F-007-RQ-003 | Path typing performed by FastAPI | None | Rejected before any database access |

### 2.2.8 F-008 — Request Body Validation Requirements

Requirements realized by the three Pydantic models (`schemas.py`, lines 3-16) as applied by FastAPI.

| Requirement ID | Description | Acceptance Criteria | Priority |
|---|---|---|---|
| F-008-RQ-001 | Reject bodies that violate declared types or ranges | Each of the four body-accepting routes returns 422 for a body outside its schema | Must-Have |
| F-008-RQ-002 | Validate before any handler code runs | A rejected product or order creates no row and produces no side effect | Must-Have |
| F-008-RQ-003 | Constrain lengths to column capacity | User name 2-80, product name 2-120, password 8-128, and `EmailStr` syntax for email | Must-Have |
| F-008-RQ-004 | Perform no normalization of accepted input | Values are persisted exactly as supplied; no trimming, case folding or coercion beyond declared types occurs | Could-Have |

| Requirement ID | Complexity | Input Parameters | Output / Response |
|---|---|---|---|
| F-008-RQ-001 | Low | HTTP request bodies on `POST /users`, `/login`, `/products`, `/orders` | 422 with FastAPI's validation detail array |
| F-008-RQ-002 | Low | Invalid body on any write route | 422; no `INSERT` and no commit |
| F-008-RQ-003 | Low | String and numeric fields of the three models | 422 naming the offending field |
| F-008-RQ-004 | Low | Valid body containing surrounding whitespace or mixed-case email | Row storing the value verbatim |

| Requirement ID | Business & Data Rules | Security & Compliance | Performance & Data Requirements |
|---|---|---|---|
| F-008-RQ-001 | Constraints mirror column widths: `String(80)`, `String(120)`, `String(160)`, `String(256)` | The 422 body is FastAPI's unmodified detail, which the application neither filters nor redacts | No database access on rejection |
| F-008-RQ-002 | Every write route declares a model parameter, so validation is unavoidable for HTTP callers | Malicious or malformed input cannot reach a handler | Cheapest possible rejection: no query, no transaction |
| F-008-RQ-003 | `EmailStr` requires the `email` extra of `pydantic==2.10.6` (`requirements.txt`) | Email syntax checking reduces malformed identity records | Validation is in-process; no external service call |
| F-008-RQ-004 | No cross-field or password-complexity rule exists; validation is per-field | Absence of normalization means two otherwise identical emails can coexist under different casing | None |

### 2.2.9 F-009 — Health Check Requirements

Requirements realized by `health` (`app.py`, lines 20-22) and asserted by `tests/test_api.py`, lines 6-7.

| Requirement ID | Description | Acceptance Criteria | Priority |
|---|---|---|---|
| F-009-RQ-001 | Report process liveness | `GET /health` returns 200 with a body equal to exactly `{"status": "ok"}` | Must-Have |
| F-009-RQ-002 | Serve the check without storage or template dependencies | The handler declares no session dependency, opens no file and renders no template | Should-Have |

| Requirement ID | Complexity | Input Parameters | Output / Response |
|---|---|---|---|
| F-009-RQ-001 | Low | None | 200 `{"status": "ok"}` |
| F-009-RQ-002 | Low | None | Same constant body regardless of database reachability |

| Requirement ID | Business & Data Rules | Security & Compliance | Performance & Data Requirements |
|---|---|---|---|
| F-009-RQ-001 | The body is a hard-coded dictionary, so the contract cannot drift without a code change | Unauthenticated by design; exposes no version, uptime or dependency detail | Constant work: no I/O, no query, negligible latency |
| F-009-RQ-002 | Liveness conflates with readiness: no dependency check is reported | Endpoint reveals only that the process answered | Safe to poll frequently because it touches no resource |

### 2.2.10 F-010 — Browser Demo Page Requirements

Requirements realized by the `home` handler (`app.py`, lines 16-18), the `/static` mount (`app.py`, line 13), `templates/index.html` and `static/app.js`.

| Requirement ID | Description | Acceptance Criteria | Priority |
|---|---|---|---|
| F-010-RQ-001 | Serve the demo page | `GET /` returns 200 HTML containing "Shop Demo" and a script tag pointing at `/static/app.js` | Must-Have |
| F-010-RQ-002 | Serve the browser script as a static asset | `GET /static/app.js` returns 200 with the script body | Must-Have |
| F-010-RQ-003 | Load products on demand | Clicking `#load` writes "Loading..." and then the two-space-indented JSON of `GET /products` into `#output` | Should-Have |
| F-010-RQ-004 | Report a failed load | A non-2xx response writes `Unable to load products: HTTP <status>` into `#output` | Should-Have |

| Requirement ID | Complexity | Input Parameters | Output / Response |
|---|---|---|---|
| F-010-RQ-001 | Low | None | 200 `text/html` rendering `templates/index.html` |
| F-010-RQ-002 | Low | None | 200 JavaScript from `static/app.js` |
| F-010-RQ-003 | Low | Click on the button element with id `load` | `#output` shows pretty-printed JSON array |
| F-010-RQ-004 | Low | Non-2xx or network failure from `GET /products` | `#output` shows the error message |

| Requirement ID | Business & Data Rules | Security & Compliance | Performance & Data Requirements |
|---|---|---|---|
| F-010-RQ-001 | The template receives only `request`; it contains no Jinja syntax and no injected data | Page is anonymous; no session or identity is displayed | One template render and one static read per visit |
| F-010-RQ-002 | `StaticFiles` mounted at `/static` exposes the whole directory | Only `app.js` is present; no directory listing or upload path exists | Served in-process by Starlette |
| F-010-RQ-003 | Serialization uses `JSON.stringify(body, null, 2)`; no filtering or sorting happens client-side | Output is written with `textContent`, so payload text is never interpreted as markup | One `fetch` per click; no polling or retry |
| F-010-RQ-004 | The error branch does not parse the response body | Message includes the status code only, exposing no server detail | Same single request |

### 2.2.11 F-011 — SQLite Persistence and Schema Provisioning Requirements

Requirements realized by `database.py` (lines 4-13), `models.py` (lines 4-24) and the import-time `create_all` (`app.py`, line 11).

| Requirement ID | Description | Acceptance Criteria | Priority |
|---|---|---|---|
| F-011-RQ-001 | Provision the schema before the first request | Importing `app.py` creates `shop.db` and the tables `users`, `products`, `orders` | Must-Have |
| F-011-RQ-002 | Scope one session to each request | Each of the six database-backed routes receives a session that is closed when the request ends | Must-Have |
| F-011-RQ-003 | Persist the declared schema | Tables carry the columns, types and nullability in `models.py`, including the unique index on `users.email` | Must-Have |
| F-011-RQ-004 | Preserve existing data across restarts | Restarting against an existing `shop.db` retains all rows, because `create_all` never drops or alters | Must-Have |
| F-011-RQ-005 | Commit writes explicitly | A write is durable only after the handler's `db.commit()`; `autocommit` and `autoflush` are off | Must-Have |
| F-011-RQ-006 | Serve concurrent threads from one engine | A single engine, created with `check_same_thread=False`, is shared by all requests | Should-Have |

| Requirement ID | Complexity | Input Parameters | Output / Response |
|---|---|---|---|
| F-011-RQ-001 | Low | Import of `app.py` | `./shop.db` with three tables |
| F-011-RQ-002 | Low | Injected `db: Session = Depends(get_db)` | Session closed in the generator's `finally` block |
| F-011-RQ-003 | Low | `models.py` declarations | Tables with primary keys, `NOT NULL` columns and the unique `users.email` index |
| F-011-RQ-004 | Low | An existing database file | Unchanged existing rows and schema |
| F-011-RQ-005 | Low | Explicit `db.add` / `db.commit` / `db.refresh` | Persisted row with populated primary key |
| F-011-RQ-006 | Medium | Concurrent HTTP requests | One shared engine across threadpool workers |

| Requirement ID | Business & Data Rules | Security & Compliance | Performance & Data Requirements |
|---|---|---|---|
| F-011-RQ-001 | No migration tool exists; `create_all` is the only schema mechanism and cannot alter an existing table | Database file is git-ignored (`.gitignore`), so no data enters version control | Startup work is proportional to table count; no stated target |
| F-011-RQ-002 | Transaction scope equals request scope, so a handler's commit finalizes exactly its own work | Session is always closed, preventing file-handle growth | One connection checkout per request |
| F-011-RQ-003 | `orders.user_id` and `orders.product_id` are foreign keys, but no `PRAGMA foreign_keys` is set, so SQLite does not enforce them | No encryption at rest, no row-level access control, no audit columns | `users.email` and both foreign keys are unindexed beyond the primary keys and the email unique index |
| F-011-RQ-004 | Schema evolution requires manual intervention, since `create_all` ignores changed column definitions | None | None |
| F-011-RQ-005 | Callers must commit; a handler that returns before committing loses the write | None | SQLite serializes writes to the single file; contention grows with concurrent writers |
| F-011-RQ-006 | `check_same_thread=False` is required because sync handlers run in the threadpool | Shared engine means one connection pool across all callers | No pool sizing, timeout or busy-handler tuning is configured |

### 2.2.12 F-012 — Container Packaging Requirements

Requirements realized by the `Dockerfile` (lines 1-7).

| Requirement ID | Description | Acceptance Criteria | Priority |
|---|---|---|---|
| F-012-RQ-001 | Build a self-contained image | `docker build` completes from `python:3.12-slim` installing the pinned `requirements.txt` | Must-Have |
| F-012-RQ-002 | Serve the application on port 8000 | Container start runs `uvicorn app:app --host 0.0.0.0 --port 8000`; `EXPOSE 8000` is declared; `GET /health` answers from the host | Must-Have |
| F-012-RQ-003 | Require no external service or configuration | The container starts with no environment variables, config files, volumes or sidecars | Must-Have |
| F-012-RQ-004 | Confine state to the container filesystem | `shop.db` is written at `/app/shop.db`; no `VOLUME` is declared, so state ends with the container | Could-Have |

| Requirement ID | Complexity | Input Parameters | Output / Response |
|---|---|---|---|
| F-012-RQ-001 | Low | Build context containing the tracked tree | Runnable image |
| F-012-RQ-002 | Low | `docker run -p 8000:8000` | HTTP service on 8000, including `/health` and `/docs` |
| F-012-RQ-003 | Low | None | Service starts without configuration input |
| F-012-RQ-004 | Low | None | `/app/shop.db` inside the container's writable layer |

| Requirement ID | Business & Data Rules | Security & Compliance | Performance & Data Requirements |
|---|---|---|---|
| F-012-RQ-001 | Version pinning is inherited from `requirements.txt`; the `[standard]` and `[email]` extras resolve transitively at build time | Image installs with no hashes or lockfile verification | Build requires network access to the package index |
| F-012-RQ-002 | Single process, single port; no worker count or reload flag is set | Runs as root, terminates no TLS, and declares no `HEALTHCHECK` | One uvicorn worker process serves all requests |
| F-012-RQ-003 | All state and configuration are hard-coded in the image | No secrets are injected; none are needed | Cold start limited by `create_all` |
| F-012-RQ-004 | `COPY . .` copies the working tree, and no `.dockerignore` exists, so local artifacts would enter the image | Data inside the image layer is unprotected | Container restart resets all data |

### 2.2.13 F-013 — Automated Acceptance Test Suite Requirements

Requirements realized by `tests/test_api.py` (lines 6-11) and `tests/test_e2e.py` (lines 7-19).

| Requirement ID | Description | Acceptance Criteria | Priority |
|---|---|---|---|
| F-013-RQ-001 | Provide a runnable suite with no external services | `pytest` collects three tests from the two modules and runs them in process | Must-Have |
| F-013-RQ-002 | Pin the liveness contract | `test_health` passes only while `GET /health` returns exactly `{"status": "ok"}` | Must-Have |
| F-013-RQ-003 | Pin the validation contract | `test_product_validation` passes only while `price: -1` yields 422 | Must-Have |
| F-013-RQ-004 | Pin the commerce workflow end to end | The workflow test asserts 201 for registration, product and order, 200 for login and retrieval, and `total == 99.98` | Must-Have |
| F-013-RQ-005 | Remain repeatable without manual cleanup | Each run generates a unique buyer email, so a re-run does not trip the 409 duplicate guard | Should-Have |

| Requirement ID | Complexity | Input Parameters | Output / Response |
|---|---|---|---|
| F-013-RQ-001 | Low | Repository root on `sys.path`; `pytest` and `httpx` installed | Collected node ids and a pass/fail exit status |
| F-013-RQ-002 | Low | In-process `GET /health` | Assertion on the decoded JSON body |
| F-013-RQ-003 | Low | In-process `POST /products` with `price: -1` | Assertion on status 422 |
| F-013-RQ-004 | Medium | In-process calls to `/users`, `/login`, `/products`, `/orders`, `/orders/{id}` | Assertions on status codes and the order total |
| F-013-RQ-005 | Low | `uuid.uuid4().hex[:8]` in the buyer email | A fresh identity per run |

| Requirement ID | Business & Data Rules | Security & Compliance | Performance & Data Requirements |
|---|---|---|---|
| F-013-RQ-001 | `TestClient(app)` is built at import in both modules, so collection imports the application and creates the schema | Tests post plaintext credentials ("StrongPass123"), which security review flags as fixture-only | In-process ASGI dispatch: no socket, no server startup cost |
| F-013-RQ-002 | The assertion compares the whole body, not a key | None | One request |
| F-013-RQ-003 | Only the status code is asserted; the validation body is unchecked | None | One request |
| F-013-RQ-004 | The flow writes real rows to `./shop.db`; no fixture, override or rollback isolates them | No cleanup runs, so test data accumulates in the developer database | Five sequential requests plus one `PBKDF2` derivation for the login |
| F-013-RQ-005 | Uniqueness is the only isolation mechanism; a fixed email would fail on the second run | None | Negligible |


## 2.3 Feature Relationships

### 2.3.1 Feature Dependency Map

Arrows point from a feature to the feature it requires. Every edge below is traceable to a call, an import or a schema reference; no relationship was inferred from naming alone.

```mermaid
flowchart TB
  subgraph Foundation
    F011["F-011 SQLite persistence<br/>and schema provisioning"]
    F008["F-008 Request body validation"]
    F002["F-002 Password hashing<br/>and verification"]
  end
  subgraph Identity
    F001["F-001 User registration"]
    F003["F-003 User login"]
  end
  subgraph Catalog
    F004["F-004 Product creation"]
    F005["F-005 Product listing"]
  end
  subgraph Ordering
    F006["F-006 Order creation"]
    F007["F-007 Order retrieval"]
  end
  subgraph Surface
    F009["F-009 Health check"]
    F010["F-010 Browser demo page"]
    F012["F-012 Container packaging"]
    F013["F-013 Acceptance test suite"]
  end
  F001 --> F002
  F001 --> F008
  F001 --> F011
  F003 --> F001
  F003 --> F002
  F003 --> F008
  F003 --> F011
  F004 --> F008
  F004 --> F011
  F005 --> F004
  F005 --> F011
  F006 --> F001
  F006 --> F004
  F006 --> F008
  F006 --> F011
  F007 --> F006
  F007 --> F011
  F010 --> F005
  F012 --> F011
  F013 --> F001
  F013 --> F003
  F013 --> F004
  F013 --> F006
  F013 --> F007
```

| Feature | Prerequisite features | Depended on by | Evidence |
|---|---|---|---|
| F-001 | F-002, F-008, F-011 | F-003, F-006, F-013 | `app.py`, line 28 calls `hash_password`; `models.py`, line 21 makes `orders.user_id` a foreign key to `users.id` |
| F-002 | None | F-001, F-003 | `app.py`, lines 9, 28, 35 |
| F-003 | F-001, F-002, F-008, F-011 | F-013 | `app.py`, lines 33-36 |
| F-004 | F-008, F-011 | F-005, F-006, F-013 | `app.py`, line 45; `models.py`, line 22 foreign key |
| F-005 | F-004, F-011 | F-010 | `app.py`, lines 40-41; `static/app.js`, line 5 |
| F-006 | F-001, F-004, F-008, F-011 | F-007, F-013 | `app.py`, lines 51-56 |
| F-007 | F-006, F-011 | F-013 | `app.py`, lines 62-63; `tests/test_e2e.py`, line 19 |
| F-008 | None | F-001, F-003, F-004, F-006 | `schemas.py` imported at `app.py`, line 8 and declared as the body type of all four POST handlers |
| F-009 | None | None in code; available to external probes | `app.py`, lines 20-22 |
| F-010 | F-005 | None | `static/app.js`, line 5 |
| F-011 | None | All six database-backed features, plus F-012 and F-013 | `database.py`; `app.py`, line 11 |
| F-012 | F-011 and the packaged application (F-001 to F-010) | None | `Dockerfile`, line 7 starts `app:app` |
| F-013 | F-001, F-003, F-004, F-006, F-007, F-011 | None | `tests/test_e2e.py`, lines 7-19 |

### 2.3.2 Integration Points

| Integration point | Mechanism | Features | Evidence |
|---|---|---|---|
| Inbound JSON API | ASGI routes served by uvicorn; eight handlers | F-001 to F-009 | `app.py`, lines 16-64; `Dockerfile`, line 7 |
| Same-origin browser call | `fetch("/products")` from the page's script | F-005, F-010 | `static/app.js`, line 5 |
| Static asset route | `StaticFiles(directory="static")` mounted at `/static` | F-010 | `app.py`, line 13 |
| HTML rendering | `Jinja2Templates(directory="templates")` serving `index.html` with a `request` context | F-010 | `app.py`, lines 14, 16-18 |
| Generated API documentation | FastAPI's automatic OpenAPI schema and `/docs` UI | F-008 for request schemas; all routes | `app.py`, line 12; `README.md`, line 23 |
| Relational storage | SQLAlchemy engine bound to `sqlite:///./shop.db` | F-011 and every write/read feature | `database.py`, line 4 |
| In-process test invocation | `TestClient(app)` calls the ASGI app with no socket | F-013 | `tests/test_api.py`, line 4; `tests/test_e2e.py`, line 5 |
| Container entry | `uvicorn app:app --host 0.0.0.0 --port 8000` with `EXPOSE 8000` | F-012 | `Dockerfile`, lines 6-7 |

No outbound integration exists: the code performs no HTTP client call, reads no environment variable, opens no queue, cache or mail connection, and consults no external identity provider.

### 2.3.3 Shared Components

| Shared component | Path | Used by | Shared role |
|---|---|---|---|
| Declarative `Base` and the three models | `models.py`, lines 4-24 | F-011 and all database-backed features | Single schema definition for `users`, `products`, `orders` |
| Engine and `SessionLocal` factory | `database.py`, lines 4-5 | Every database-backed feature | One SQLite file, one session factory, `autocommit`/`autoflush` disabled |
| `get_db` dependency | `database.py`, lines 8-13 | Six routes (`/users`, `/login`, `/products` GET and POST, `/orders`, `/orders/{id}`) | Request-scoped session, closed in `finally` |
| Pydantic request models | `schemas.py`, lines 3-16 | F-001, F-003, F-004, F-006 | Boundary validation and generated request schemas |
| Credential functions | `security.py`, lines 3-14 | F-001, F-003 | Hash on write, constant-time verification on read |
| FastAPI application object | `app.py`, line 12 | Every feature, plus F-013 | Route registration, OpenAPI generation, error handling |
| HTTP error contract | `app.py`, lines 27, 36, 53, 54, 63 | F-001, F-003, F-006, F-007 | `HTTPException` with a single `detail` string and status 401/404/409 |
| SQLite database file | `sqlite:///./shop.db` | Every database-backed feature | Sole durable state; git-ignored |
| Pinned dependency manifest | `requirements.txt` | F-012 (image build), F-013 (runner and transport) | Single source of every third-party version |
| DOM identifiers `load` and `output` | `templates/index.html`, line 4 | F-010 internally | Contract between the page and `static/app.js` |

### 2.3.4 Common Services

| Common service | Provided by | Consumers | Contract |
|---|---|---|---|
| Session management | `get_db()` generator | Six database-backed routes | Exactly one session per request; committed by the handler; always closed |
| Credential hashing and verification | `security.hash_password` / `security.verify_password` | F-001, F-003 | `salt_hex$digest_hex` storage format; `bool` result; no exceptions on malformed strings |
| Request validation | Pydantic models applied by FastAPI | Four POST routes | HTTP 422 before handler execution; no partial writes |
| Error reporting | `HTTPException` | F-001, F-003, F-006, F-007 | `{"detail": "<message>"}` with 401, 404 or 409 |
| Schema provisioning | `Base.metadata.create_all` at import | Every database-backed feature | Tables exist before the first request; existing tables are never altered |
| Response serialization | FastAPI's default encoding of returned ORM rows and dicts | All eight routes | Full column set in responses; no `response_model` narrowing |

### 2.3.5 Related Process Flowcharts

The registration and login flow, as implemented by `app.py`, lines 24-37 and `security.py`, lines 3-14:

```mermaid
flowchart TD
  subgraph RegistrationFlow
    RegBody["POST /users body"] --> RegValid{"UserCreate<br/>valid?"}
    RegValid -->|"no"| Reg422["422 validation detail"]
    RegValid -->|"yes"| RegDup{"users row with<br/>this email?"}
    RegDup -->|"yes"| Reg409["409 Email already registered"]
    RegDup -->|"no"| RegHash["hash_password:<br/>16-byte salt, 120k iterations"]
    RegHash --> RegInsert["INSERT users row,<br/>commit and refresh"]
    RegInsert --> Reg201["201 id, name, email"]
  end
  subgraph LoginFlow
    LogBody["POST /login body"] --> LogValid{"UserCreate<br/>valid?"}
    LogValid -->|"no"| Log422["422 validation detail"]
    LogValid -->|"yes"| LogLookup{"users row with<br/>this email?"}
    LogLookup -->|"no"| Log401["401 Invalid credentials"]
    LogLookup -->|"yes"| LogVerify{"verify_password<br/>matches?"}
    LogVerify -->|"no"| Log401
    LogVerify -->|"yes"| Log200["200 message, user_id"]
  end
```

The catalog read, order placement and order retrieval flow, covering `app.py`, lines 39-64 and `static/app.js`, lines 1-9:

```mermaid
flowchart TD
  subgraph CatalogReadFlow
    Click["Click #load"] --> Fetch["fetch /products"]
    Fetch --> FetchOk{"response.ok?"}
    FetchOk -->|"yes"| RenderJson["#output = 2-space JSON"]
    FetchOk -->|"no"| RenderErr["#output = Unable to load products"]
  end
  subgraph OrderCreateFlow
    OrdBody["POST /orders body"] --> OrdValid{"OrderCreate<br/>valid?"}
    OrdValid -->|"no"| Ord422["422 validation detail"]
    OrdValid -->|"yes"| OrdUser{"User exists?"}
    OrdUser -->|"no"| Ord404U["404 User not found"]
    OrdUser -->|"yes"| OrdProduct{"Product exists?"}
    OrdProduct -->|"no"| Ord404P["404 Product not found"]
    OrdProduct -->|"yes"| OrdTotal["total = round price x quantity, 2"]
    OrdTotal --> OrdInsert["INSERT orders row"]
    OrdInsert --> Ord201["201 order row with total"]
  end
  subgraph OrderReadFlow
    GetReq["GET /orders/:id"] --> GetExists{"row exists?"}
    GetExists -->|"yes"| Get200["200 order row"]
    GetExists -->|"no"| Get404["404 Order not found"]
  end
  Ord201 --> GetReq
```

Catalog write order, for completeness: `POST /products` validates `ProductCreate`, persists `Product(**payload.model_dump())` and returns the row with 201 (`app.py`, lines 43-47); F-005's listing in the leftmost flow assumes at least one such row exists.


## 2.4 Implementation Considerations

### 2.4.1 Technical Constraints

| Feature | Constraint | Source | Consequence for implementers |
|---|---|---|---|
| F-001 | The duplicate check and the insert are separate statements with no transaction spanning them and no `IntegrityError` handling | `app.py`, lines 26-29 | A concurrent registration of the same email would surface as an unhandled error (HTTP 500) instead of the documented 409 |
| F-002 | Salt size, algorithm and iteration count are hard-coded, and the stored format carries no algorithm or iteration metadata | `security.py`, lines 4-7 | Raising the iteration count would invalidate every existing hash, because verification re-derives with the constant rather than the stored value |
| F-003 | The handler declares `payload: UserCreate` and issues no credential | `app.py`, lines 33-37 | No later handler can learn who is calling, and a login body must carry an unused `name` |
| F-004 | Persistence relies on `payload.model_dump()` keys matching column names exactly | `app.py`, line 45 | Renaming a column, or adding a non-nullable column without a default, breaks creation until the schema and the model move together |
| F-005 | The handler returns ORM instances and declares no return type | `app.py`, lines 40-41 | The response shape is bound to the table definition and no response schema appears in OpenAPI |
| F-006 | User and product existence is enforced by application reads, and SQLite foreign keys are never enabled | `app.py`, lines 51-54; `models.py`, lines 21-22 | The price read and the order insert are not atomic, and a delete between them produces an order referencing a missing row |
| F-007 | The identifier is typed `int` and the response is an ORM row | `app.py`, lines 61-64 | Non-integer paths are answered with 422, and the payload changes whenever the table does |
| F-008 | Rules live only in the Pydantic models: there are no database `CHECK` constraints, no cross-field rules and no response models | `schemas.py`, lines 3-16 | Any writer outside HTTP can persist rows that violate the API's rules |
| F-009 | The body is a constant dictionary with no dependency, version or build information | `app.py`, lines 20-22 | The endpoint cannot serve as a readiness probe for the database |
| F-010 | The template receives only `request`; the page's contract with the script is two element ids; the script assumes a same-origin API | `templates/index.html`, line 4; `static/app.js`, line 1 | Renaming `load` or `output` breaks the page silently, and there is no build, bundling or type check |
| F-011 | Engine URL, pragmas and session flags are literals; schema creation is `create_all` and nothing else | `database.py`, lines 4-5; `app.py`, line 11 | No environment-specific database, and no way to evolve a schema without manual intervention |
| F-012 | The image runs as root, declares no `HEALTHCHECK` and ships no `.dockerignore` | `Dockerfile`, lines 1-7 | Orchestrators get no probe, files land as root, and `COPY . .` carries untracked files into the image |
| F-013 | There is no `conftest.py`, fixture, dependency override or cleanup, and `TestClient(app)` is built at import | `tests/test_api.py`, line 4; `tests/test_e2e.py`, line 5 | A run requires the dependencies installed and a writable working directory, and it mutates the developer's `shop.db` |

### 2.4.2 Performance Requirements

The repository states no latency, throughput or availability objective for any feature (see section 1.2.3); the README asks only for "response-time baselines" as a scanning activity (`README.md`, line 34). The table records the work each feature performs, which is the only observable performance fact available.

| Feature | Work per request | Stated target | Dominant cost |
|---|---|---|---|
| F-001 | One indexed `SELECT`, one `INSERT`, one hash | None | One PBKDF2 derivation over 120,000 iterations |
| F-002 | One hash or verify call | None | 120,000 PBKDF2-HMAC-SHA256 iterations |
| F-003 | One indexed `SELECT` plus one derivation | None | PBKDF2 derivation on the matching path; the unknown-email path skips it |
| F-004 | One `INSERT` plus `db.refresh` | None | SQLite write and commit |
| F-005 | One full-table `SELECT` with no limit | None | Row count and payload size — grows without bound |
| F-006 | Two indexed `SELECT`s plus one `INSERT` | None | Two lookups and a write, no stated bound |
| F-007 | One primary-key `SELECT` | None | Negligible relative to the others |
| F-008 | In-process Pydantic validation, no I/O | None | Linear in body size |
| F-009 | Constant response, no I/O | None | Negligible; safe to poll |
| F-010 | One template render, one static read, one `fetch` per click | None | One API round trip per click |
| F-011 | One connection checkout and one session close per request | None | SQLite write serialization when requests mutate |
| F-012 | One uvicorn process, single worker | None | Single-core serving; no worker or thread configuration |
| F-013 | Six in-process requests per suite run | None | One PBKDF2 derivation in the login step |

### 2.4.3 Scalability Considerations

| Feature | Limit | Cause | Mitigation present in code |
|---|---|---|---|
| F-001 | Registration throughput bounded by PBKDF2 CPU and one SQLite writer | CPU-bound hashing and a single-file database | None |
| F-002 | Hashing cost is fixed per call with no parallelism control | Hard-coded parameters | None |
| F-003 | Every successful login costs a full derivation; every failed one costs a `SELECT` | No cache, lockout or rate limit | None |
| F-004 | Writes serialize against all other writers | Single SQLite file | None |
| F-005 | The endpoint returns every row, so responses grow with the catalog | No `limit`, `offset` or filter | None — the first feature to strain as data grows |
| F-006 | Each order costs two reads and one write; no batching | Per-request handler | `check_same_thread=False` allows multi-threaded serving but not parallel writes |
| F-007 | Primary-key lookups scale with table size only through the index | No replica or cache | Primary-key index exists |
| F-008 | Validation cost is linear in body size | In-process Pydantic | None |
| F-009 | Designed for frequent polling | No I/O in the handler | None |
| F-010 | One API call per click; no client caching | No cache headers or client store | None |
| F-011 | One SQLite file with no pool sizing, busy timeout or pragma tuning | Literal engine configuration | None |
| F-012 | A single uvicorn worker serves all traffic | `CMD` sets no `--workers` | None |
| F-013 | Sequential in-process requests; test data accumulates across runs | No fixtures or cleanup | Unique buyer email per run only |

### 2.4.4 Security Implications

| Feature | Implication | Evidence | Residual exposure |
|---|---|---|---|
| F-001 | The 409 discloses that an email is registered, and there is no rate limit or CAPTCHA | `app.py`, lines 26-27 | Account enumeration and bulk account creation are unthrottled |
| F-002 | Per-call 16-byte salt, PBKDF2-HMAC-SHA256 and `hmac.compare_digest` are sound; storage format is unversioned and a `None` stored value would raise `AttributeError` | `security.py`, lines 3-14 | No pepper, no key rotation, no algorithm metadata |
| F-003 | A single uniform 401 avoids distinguishing unknown accounts from wrong passwords; no token is issued | `app.py`, lines 35-36 | No lockout, throttling or anomaly detection; unlimited online guessing against a known email |
| F-004 | Creation is unauthenticated and unauthorized | `app.py`, lines 43-47 | Any caller can add catalog rows, including arbitrary prices |
| F-005 | The whole catalog is readable anonymously and unpaginated | `app.py`, lines 39-41 | Bulk extraction of catalog data |
| F-006 | The total is computed server-side, so clients cannot set a price or total | `app.py`, lines 55-56 | Any caller can place an order as any `user_id`; no idempotency key, so a retry creates a second order |
| F-007 | Orders are read by identifier with no ownership check | `app.py`, lines 60-64 | Sequential integer ids make order enumeration trivial (insecure direct object reference by design) |
| F-008 | Malformed input is rejected before handlers, and no raw SQL is constructed anywhere | `schemas.py`; `app.py` uses ORM query APIs only | The 422 body is FastAPI's default detail, returned without review or redaction |
| F-009 | Exposes liveness only, with no version or dependency information | `app.py`, lines 20-22 | Minimal, and unauthenticated by design |
| F-010 | Payload rendering uses `textContent`, so response text is never interpreted as markup | `static/app.js`, lines 3, 7, 8 | No CSRF surface, since no cookie-based session exists |
| F-011 | Passwords are stored only as PBKDF2 hashes; there is no encryption at rest, audit trail or access control on the file | `models.py`, line 9; `database.py`, line 4 | Anyone with filesystem access reads all orders and hashes |
| F-012 | The container runs as root and terminates no TLS | `Dockerfile`, lines 1-7 | Compromise of the process is compromise of the container's files and its database file |
| F-013 | A literal test password and a live database are used | `tests/test_e2e.py`, lines 9, 12 | Test data persists in `shop.db`; no credential is exposed that exists outside the fixture |

### 2.4.5 Maintenance Requirements

| Feature | Maintenance obligation | Trigger | Evidence |
|---|---|---|---|
| F-001 | Keep `UserCreate` limits in step with `users` column widths; add unique-violation handling if concurrent registration matters | Schema change or concurrency requirement | `schemas.py`, lines 4-6; `models.py`, lines 7-9 |
| F-002 | Any parameter change needs a versioned storage format or rehash-on-login, neither of which exists | Security-parameter review | `security.py`, lines 4-6 |
| F-003 | Introducing real identity means adding token issuance plus a dependency read by protected routes | Requirement for authorization | `app.py`, lines 32-37 |
| F-004 | Adding a product field requires a change to model, schema and any consumer of `model_dump()` | Catalog change | `app.py`, line 45 |
| F-005 | Pagination and a response model must be added before the catalog grows | Data growth or client change | `app.py`, lines 39-41 |
| F-006 | Stock enforcement, currency precision and idempotency are each absent and each requires handler, schema and model changes | Commerce requirement | `app.py`, lines 49-58 |
| F-007 | An ownership check requires an identity mechanism the system does not have | Authorization requirement | `app.py`, lines 60-64 |
| F-008 | Every new field needs a matching constraint, and both write paths and the suite must be re-verified | Model change | `schemas.py`, lines 3-16 |
| F-009 | Adding build or dependency reporting changes a contract that a test asserts exactly | Operability requirement | `tests/test_api.py`, lines 6-7 |
| F-010 | The `load`/`output` ids are an untyped contract, and the script has no test coverage | UI change | `templates/index.html`, line 4; `static/app.js` |
| F-011 | No migration path: schema change needs manual intervention or new tooling, and backups of `shop.db` are manual | Schema change | `app.py`, line 11 |
| F-012 | Rebuild the image on any dependency change and add a `.dockerignore` to keep the context clean | Dependency or deployment change | `Dockerfile`, lines 3-5 |
| F-013 | Coverage must extend to `GET /products`, the 409, 401 and 404 paths, `GET /` and the static asset; isolation needs fixtures | Behavior change | `tests/test_api.py`; `tests/test_e2e.py` |

### 2.4.6 Cross-Cutting Constraints

| Constraint | Evidence | Consequence |
|---|---|---|
| No configuration surface: every tunable is a literal in source | No `os.environ` or `getenv` usage anywhere; `database.py`, line 4; `security.py`, lines 4-6 | Database location, PBKDF2 cost and bind address change only by editing code |
| No observability: no logging, metrics, tracing or custom exception handler | Repository-wide search for `logging`, `logger`, `middleware`, `metrics` returns nothing | Failures such as an unhandled `IntegrityError` leave no application-level trace |
| No delivery automation: no CI workflow, `pytest.ini`, `pyproject.toml` or `Makefile` | Repository root holds only `.git`, `.gitignore` and `.pytest_cache` beyond the tracked files | Nothing enforces that the suite passes before a change lands |
| Dependency pinning is partial: the seven direct requirements are exact, but the `[standard]` and `[email]` extras resolve transitively | `requirements.txt`, lines 2 and 4 | Reproducibility depends on index state at install time for `uvicorn`'s and `pydantic`'s extras |
| Runtime version documented two ways: "Python 3.10+" in prose, `python:3.12-slim` in the image | `README.md`, line 15; `Dockerfile`, line 1 | Local runs and container runs can differ in interpreter version |
| State is a single git-ignored SQLite file | `.gitignore` (`shop.db`); `database.py`, line 4 | Test runs, local runs and container runs each accumulate data independently and indefinitely |
| Documentation defect: the README still contains unresolved conflict markers | `README.md`, lines 1, 37-39 | The project's own feature list and scan scope are readable only between markers |


## 2.5 Traceability and Requirement Baseline

### 2.5.1 Traceability Matrix

Each row traces a feature's requirements from identifier to implementation to the evidence that verifies it. Where no automated assertion exists, the row names the manual check that establishes the behavior, so every requirement remains testable.

| Feature | Requirement IDs | Implementation | Verification |
|---|---|---|---|
| F-001 | F-001-RQ-001 to F-001-RQ-005 | `app.py`, lines 24-30; `schemas.py`, lines 3-6; `security.py`, lines 3-6; `models.py`, lines 4-9 | `tests/test_e2e.py`, lines 9-11 assert RQ-001 and RQ-004; RQ-002, RQ-003 and RQ-005 are manual |
| F-002 | F-002-RQ-001 to F-002-RQ-004 | `security.py`, lines 3-14 | Manual: call both functions directly — no unit test imports `security.py` |
| F-003 | F-003-RQ-001 to F-003-RQ-005 | `app.py`, lines 32-37 | `tests/test_e2e.py`, lines 12-13 assert RQ-001; RQ-002 to RQ-005 are manual |
| F-004 | F-004-RQ-001 to F-004-RQ-005 | `app.py`, lines 43-47; `schemas.py`, lines 8-11; `models.py`, lines 11-16 | `tests/test_e2e.py`, lines 14-15 assert RQ-001; `tests/test_api.py`, lines 9-11 assert RQ-002; RQ-003 to RQ-005 are manual |
| F-005 | F-005-RQ-001 to F-005-RQ-004 | `app.py`, lines 39-41 | Manual: `GET /products` after creating a product; the suite never calls this route |
| F-006 | F-006-RQ-001 to F-006-RQ-006 | `app.py`, lines 49-58; `schemas.py`, lines 13-16; `models.py`, lines 18-24 | `tests/test_e2e.py`, lines 16-18 assert RQ-001 and RQ-002 (total 99.98); RQ-003 to RQ-006 are manual |
| F-007 | F-007-RQ-001 to F-007-RQ-003 | `app.py`, lines 60-64 | `tests/test_e2e.py`, line 19 asserts RQ-001; RQ-002 and RQ-003 are manual |
| F-008 | F-008-RQ-001 to F-008-RQ-004 | `schemas.py`, lines 3-16 | `tests/test_api.py`, lines 9-11 assert the product-price case of RQ-001 and RQ-002; the remaining routes and RQ-003 to RQ-004 are manual |
| F-009 | F-009-RQ-001 to F-009-RQ-002 | `app.py`, lines 20-22 | `tests/test_api.py`, lines 6-7 assert RQ-001; RQ-002 is manual |
| F-010 | F-010-RQ-001 to F-010-RQ-004 | `app.py`, lines 13-18; `templates/index.html`; `static/app.js` | Manual: open `/`, click "Load products", and force a failure by stopping the API — no test covers the page or the asset |
| F-011 | F-011-RQ-001 to F-011-RQ-006 | `database.py`, lines 4-13; `models.py`, lines 4-24; `app.py`, line 11 | RQ-001 is implicitly exercised because importing `app` in both test modules creates the schema; RQ-002 to RQ-006 are manual |
| F-012 | F-012-RQ-001 to F-012-RQ-004 | `Dockerfile`, lines 1-7; `requirements.txt` | Manual: `docker build`, `docker run -p 8000:8000`, then `GET /health`; no pipeline builds the image |
| F-013 | F-013-RQ-001 to F-013-RQ-005 | `tests/test_api.py`, lines 6-11; `tests/test_e2e.py`, lines 7-19 | Self-verifying: the requirements are the assertions themselves |

### 2.5.2 Coverage Summary

| Feature | Requirements | Asserted by the suite | Manual verification only |
|---|---|---|---|
| F-001 | 5 | 2 | 3 |
| F-002 | 4 | 0 | 4 |
| F-003 | 5 | 1 | 4 |
| F-004 | 5 | 2 | 3 |
| F-005 | 4 | 0 | 4 |
| F-006 | 6 | 2 | 4 |
| F-007 | 3 | 1 | 2 |
| F-008 | 4 | 0 | 4 |
| F-009 | 2 | 1 | 1 |
| F-010 | 4 | 0 | 4 |
| F-011 | 6 | 1 (implicit) | 5 |
| F-012 | 4 | 0 | 4 |
| F-013 | 5 | 5 | 0 |
| **Total** | **57** | **15** | **42** |

Two requirements are partially asserted: F-008-RQ-001 and F-008-RQ-002 are checked only through the `POST /products` negative-price case (`tests/test_api.py`, lines 9-11), leaving the `/users`, `/login` and `/orders` validation paths unverified by the suite.

| Requirement ID | Asserted part | Unasserted part |
|---|---|---|
| F-008-RQ-001 | 422 for `POST /products` with `price: -1` | 422 for bad `POST /users`, `POST /login` and `POST /orders` bodies |
| F-008-RQ-002 | No product row for the rejected price | No-write guarantee for the other three POST routes |

The forty-two manual-only requirements share six recurring checks: `POST /users` with a duplicate email expecting 409; direct invocation of `hash_password` and `verify_password`; `POST /login` with a wrong password or unknown email expecting 401; `GET /products` ordering and empty-catalog behavior; `POST /orders` with unknown identifiers expecting 404 and with `quantity: 0` expecting 422; `GET /orders/{id}` for a missing identifier expecting 404. Two further checks are structural — the page and static asset require a browser, and the image requires a Docker build.

### 2.5.3 Requirement Versions

| Version | Basis | Change | Status |
|---|---|---|---|
| 1.0 | Commit `5b2157e`, working branch `0112_01` | Initial derivation of all 57 requirements and 13 features from the source tree | Current baseline |
| — | — | No earlier version exists: the repository's history is three commits (`8b13e1d` initial commit, `0037d5b` initial setup, `5b2157e` README conflict resolution) | Not applicable |

**Change-control rule.** A requirement's version advances when any of the following changes: the handler lines cited in its traceability row, the schema constraint it names, the persisted column it relies on, or the test assertion that verifies it. Because every requirement cites at least one such location, any functional change is detectable by diffing those locations against this baseline. No requirement in this section is aspirational, so adding one requires new code rather than new prose.

### 2.5.4 Assumptions and Constraints

**Assumptions.**

| ID | Assumption | Basis |
|---|---|---|
| A-1 | Every requirement describes behavior at commit `5b2157e`; none describes intended future behavior | No backlog, roadmap, TODO marker or stub exists in the tree |
| A-2 | "Completed" means implemented in source, not runtime-verified | No CI workflow, no test-runner configuration, no installed environment in the repository |
| A-3 | `shop.db` is disposable runtime state owned by whoever runs the app or the suite | `.gitignore`; `README.md`, line 36; tests write without cleanup |
| A-4 | FastAPI's framework-level behavior — 422 for schema violations, OpenAPI generation, path-parameter typing — holds as released in `fastapi==0.115.12` and `pydantic==2.10.6` | `requirements.txt`, lines 1 and 4; no handler overrides these behaviors |
| A-5 | The README's stated purpose, a demo fixture for scanning and test-generation validation, is authoritative product intent | `README.md`, line 4; user context |

**Constraints imposed on the product.**

| ID | Constraint | Affected requirements |
|---|---|---|
| C-1 | No authentication token, session or identity mechanism exists, so no requirement can assume a caller identity | F-003-RQ-004, F-007-RQ-001 |
| C-2 | Inventory is stored but never enforced, so no requirement may assume stock validation | F-006-RQ-006 |
| C-3 | Money is stored as `Float` with a rounded total and no currency, so no requirement may assume exact decimal accounting | F-006-RQ-002, F-004-RQ-001 |
| C-4 | Schema evolution is limited to `create_all`, so no requirement may assume a migration step | F-011-RQ-001, F-011-RQ-004 |
| C-5 | There is no configuration surface; database URL, PBKDF2 parameters and bind address are literals | F-002-RQ-001, F-011-RQ-001, F-012-RQ-002 |
| C-6 | There is no delivery automation, so no requirement may assume a build or test gate runs automatically | F-012-RQ-001, F-013-RQ-001 |
| C-7 | Persistence is a single SQLite file with no pool or pragma tuning, so no requirement may assume concurrent write scaling | F-011-RQ-006, F-005-RQ-001 |
| C-8 | The README contains unresolved merge markers, so documentation-derived requirements are read from lines 2-36 only | F-013-RQ-001 and any citation of `README.md` |

### 2.5.5 Related Technical Specifications

| Section | Relationship to this section |
|---|---|
| Section 1.1 Executive Summary | States the fixture's purpose and stakeholders; every Critical feature here exists to serve the workflow it names |
| Section 1.2 System Overview | Describes the components, request flow and success criteria that the features decompose into requirements; sub-section 1.2.2 lists the eight routes that F-001 to F-010 map onto |
| Section 1.3 Scope | Fixes the in-scope capabilities and the explicit exclusions that constrain requirement wording, notably absent tokens, inventory enforcement, update and delete routes, pagination and migrations |
| Section 1.4 References | Collects the introduction-level sources for the repository and its dependencies |


## 2.6 References

- `app.py` — the eight route handlers, the FastAPI application object, the `/static` mount, the Jinja2 environment and the import-time `create_all`; source of every status code, error detail and response body asserted in this section.
- `schemas.py` — the three Pydantic v2 request models whose lengths and ranges define the validation requirements in F-008 and the input contracts of F-001, F-003, F-004 and F-006.
- `security.py` — `hash_password` and `verify_password`: salt size, PBKDF2-HMAC-SHA256 iteration count, storage format and the `(ValueError, TypeError)` guard behind F-002.
- `models.py` — the `users`, `products` and `orders` tables, their column types, nullability, unique index and foreign keys; basis of F-011 and of the data requirements in F-001, F-004 and F-006.
- `database.py` — the SQLite engine URL, `connect_args`, session factory flags and the `get_db()` lifecycle underpinning F-011-RQ-002 and F-011-RQ-005.
- `requirements.txt` — the seven exactly pinned dependencies that fix the external dependencies of every feature and the reproducibility constraint noted in 2.4.6.
- `Dockerfile` — base image, pinned install, `EXPOSE 8000` and the uvicorn `CMD` that define F-012.
- `README.md` — stated purpose and feature list (lines 2-12), the run and test commands (lines 14-28), the four suggested scan tracks (lines 30-34) and the demo-data disclaimer (line 36); also the unresolved conflict markers at lines 1 and 37-39.
- `templates/index.html` — the served page, its `load` and `output` element ids, and the `/static/app.js` reference behind F-010.
- `static/app.js` — the click handler, `fetch("/products")` call, JSON rendering and error branch behind F-010 and the F-005 integration point.
- `templates/` — single-page presentation assets: `index.html` only, with no other template, stylesheet or asset.
- `static/` — the browser script directory mounted at `/static`; `app.js` only.
- `tests/test_api.py` — the health-body assertion and the negative-price 422 assertion used as verification evidence in 2.5.
- `tests/test_e2e.py` — the register → login → product → order → retrieve workflow and its `99.98` total assertion, used as verification evidence in 2.5.
- `tests/` — the complete two-module pytest suite: its `TestClient` usage, uuid email uniqueness and absence of fixtures or database isolation.
- `.gitignore` — confirmation that `shop.db`, `.venv`, `.env`, `__pycache__` and `.pytest_cache` stay out of version control, which makes the database disposable state.

No web sources were consulted; every fact in this section derives from the files above and the repository's Git history (`git log`: `5b2157e`, `0037d5b`, `8b13e1d`).


# 3. Technology Stack

## 3.1 Programming Languages

Three languages ship in this repository and no fourth appears anywhere in the tree: Python behind the HTTP surface, JavaScript in the one browser script, and HTML in the one template. `git ls-files` reports 13 tracked files — 7 Python modules (5 application modules, 2 test modules), `static/app.js`, `templates/index.html`, plus `requirements.txt`, `Dockerfile`, `README.md` and `.gitignore` — so the language inventory is settled by file count rather than by preference.

| Language | Layer it serves | Files | Runtime basis |
|---|---|---|---|
| Python (CPython) | Handlers, persistence, validation, password hashing, tests | `app.py`, `database.py`, `models.py`, `schemas.py`, `security.py`, `tests/test_api.py`, `tests/test_e2e.py` | "Requires Python 3.10+" (`README.md`, line 15); `FROM python:3.12-slim` (`Dockerfile`, line 1) |
| JavaScript (ES2017) | One browser interaction with the API | `static/app.js` | Executed by the client browser; the project ships no JS runtime |
| HTML5 | Page markup, server-rendered | `templates/index.html` | Rendered through `Jinja2Templates` and returned as `HTMLResponse` (`app.py`, lines 4, 14, 16-18) |

### 3.1.1 Python — Application Language

Every server-side behavior in the system is Python: eight route handlers, three ORM models, three request schemas, two password functions, the engine and session factory, and both test modules. Selecting one language for the whole server means the same interpreter runs the framework, the ORM, the validator, the crypto and the test client, so no inter-process boundary, serialization layer or second toolchain exists.

**Version basis.** The repository states its interpreter floor in prose and in its image, and the two differ:

| Concern | Value | Evidence |
|---|---|---|
| Documented floor | Python 3.10+ | `README.md`, line 15 |
| Container interpreter | CPython 3.12 (`python:3.12-slim`, Debian slim, glibc) | `Dockerfile`, line 1 |
| Byte-compiled artifacts | `cpython-312` tag on the cached test modules | `tests/__pycache__/test_api.cpython-312-pytest-9.2.0.pyc` |
| Lowest floor among direct pins | `fastapi`/`pydantic`/`sqlalchemy`/`jinja2`/`pytest`/`httpx` declare `Requires-Python` ≥3.7–3.8; `uvicorn`/`starlette` ≥3.9 | Wheel metadata of each pinned distribution |

The effective floor is set by the unpinned transitive layers rather than by the direct pins: a resolution of `requirements.txt` against the current index pulls distributions that themselves require Python ≥3.10 (`anyio`, `click`, `greenlet`, `watchfiles`, `email-validator`) and, for `websockets` 17.4, ≥3.11. A 3.10 host therefore resolves to older transitive versions than the 3.12 image does — the documented floor and the image version are not interchangeable (this is the same divergence recorded for packaging in section 2.4.6).

**Language features actually used.** The code is deliberately plain Python; there is no metaprogramming, custom base class, dataclass, `match` statement, protocol or generic type in the tree.

| Feature | Where it appears | Purpose |
|---|---|---|
| Type-annotated parameters (no return annotations) | `app.py` handlers, `database.py`, `security.py` | Framework reads annotations for body parsing, dependency injection and path typing |
| Decorators | Eight `@app.get`/`@app.post` decorators in `app.py` | Route registration only |
| Generator function | `get_db()` with `yield` inside `try/finally` (`database.py`, lines 8-13) | FastAPI dependency that closes the session after the response |
| Declarative subclasses | 3 SQLAlchemy models (`models.py`), 3 Pydantic models (`schemas.py`) | Schema and validation declaration; no hand-written classes exist |
| Exception handling | `try/except (ValueError, TypeError)` in `verify_password` (`security.py`, lines 9-13); `try/finally` in `get_db` | Fail-closed verification and guaranteed session close |
| Keyword unpacking | `Product(**payload.model_dump())` (`app.py`, line 45) | Schema fields map directly onto table columns |
| Synchronous handlers only | All eight handlers declared `def`, never `async def` | FastAPI runs them in the AnyIO worker threadpool |

**Selection criteria and constraints.** Python suits this fixture for three reasons visible in the code: the framework supplies validation and OpenAPI generation from the same type annotations the handlers already need; the standard library covers the crypto requirement without a third-party dependency (`hashlib.pbkdf2_hmac`, `hmac.compare_digest`, `os.urandom` in `security.py`, lines 1-14); and synchronous handlers let SQLAlchemy's blocking sqlite3 driver be used directly with a request-scoped session, so no async database driver is required. The constraints that follow are equally concrete: the manifest must be installed before any import succeeds, the app must run with the repository root as the working directory because every module import is flat (`from database import Base, engine, get_db`, `app.py`, line 6) and `shop.db` resolves relative to the process working directory (`database.py`, line 4), and no build, packaging or type-check step exists to catch an error the interpreter does not.

### 3.1.2 JavaScript — Browser-Side Language

The only JavaScript in the repository is `static/app.js`, nine lines that attach a click listener to `#load`, call `fetch("/products")`, and write either the pretty-printed JSON or an error string into `#output`. The language level is modern ES2017 and unstyled by any build step:

| Element used | Line | Consequence |
|---|---|---|
| Arrow function with `async` | `static/app.js`, line 1 | Requires a browser with native `Promise`/`async` support (any current browser) |
| `await fetch(...)` and `response.ok` check | lines 5-6 | One same-origin HTTP call per click; no API base URL, client library or retry |
| `JSON.stringify(json, null, 2)` into `textContent` | line 7 | Output rendered as text, never as markup, so API payloads cannot inject HTML |
| Template literal in the catch branch | line 8 | Error text prefixed "Unable to load products:" |

There is no TypeScript, `package.json`, `node_modules`, bundler, transpiler, minifier or lint configuration in the tree, and repository-wide searches for `package.json`, `npm`, `yarn`, `node_modules`, `typescript` and `require(` return no matches. The script is served verbatim by `StaticFiles` mounted at `/static` (`app.py`, line 13) and loaded by the page's `<script src="/static/app.js">` (`templates/index.html`, line 4). The choice is justified by the single interaction the page performs; the constraint it accepts is that the file has no type checking, no automated test, and an untyped contract with the page limited to the two element ids `load` and `output`.

### 3.1.3 HTML — Server-Rendered Markup

`templates/index.html` is a four-line HTML5 document: a doctype, an `<html lang="en">` with a viewport meta tag, an `h1`, a `button#load`, a `pre#output`, and the script tag. It reaches the client through `Jinja2Templates(directory="templates")` and `TemplateResponse("index.html", {"request": request})` (`app.py`, lines 14, 16-18), yet it contains no Jinja expression, loop or filter — the template engine is a pass-through, present to demonstrate server-side rendering rather than to interpolate data.

HTML is the only presentation language present. There is no stylesheet: `templates/index.html` carries no `<style>` block and no `<link rel="stylesheet">`, and `static/` contains only `app.js`. Searches for `<style`, `stylesheet`, `tailwind` and `css` across the tree return no matches. The page therefore renders with browser default styling, and the reference stack's CSS framework (TailwindCSS) has no counterpart here.

### 3.1.4 Languages Named in the Reference Stack but Absent

The reference stack supplied with this specification names several languages and client platforms. None of them exists in this repository, and the absence is verifiable rather than incidental: `git ls-files` yields 13 files, a search for `*.ts`, `*.tsx`, `*.jsx`, `*.swift`, `*.kt`, `*.m` and `*.css` across the tree returns nothing, and case-insensitive greps for `typescript`, `react`, `tailwind`, `electron`, `swift`, `kotlin` and `objective-c` return no matches.

| Referenced technology | Status here | Effect on the delivered system |
|---|---|---|
| TypeScript (React, React Native) | Absent | No SPA, no mobile client, no typed front end, no transpile step; the browser client is nine lines of plain JavaScript |
| TailwindCSS | Absent | No CSS pipeline or design system; the page is unstyled |
| Swift, Kotlin, Objective-C | Absent | No iOS, Android or macOS client exists |
| Electron / desktop shell | Absent | No desktop packaging target; the only delivery artifact is a single container image (`Dockerfile`) |

The result is a two-language delivery: Python compiles nothing and JavaScript is served as written, so the build step is limited to installing Python packages (see section 3.6.2).

## 3.2 Frameworks & Libraries

Seven frameworks and libraries carry the runtime, and two more are test-only. Each is chosen for a job the fixture genuinely performs, and each is pinned in `requirements.txt`; nothing in the stack is imported speculatively.

| Layer | Component and version | Role in this system | Evidence |
|---|---|---|---|
| HTTP framework | FastAPI 0.115.12 | Routing, dependency injection, automatic 422 validation, OpenAPI/docs | `app.py`, lines 1-4, 12-64 |
| ASGI toolkit | Starlette 0.46.2 (transitive) | ASGI application base, static files, templating, `TestClient` | installed by FastAPI; `app.py`, lines 3-4 |
| ASGI server | uvicorn 0.34.0 with `[standard]` | Serves `app:app` on `0.0.0.0:8000` | `Dockerfile`, line 7; `README.md`, line 21 |
| ORM | SQLAlchemy 2.0.38 | Engine, session factory, declarative models, query API | `database.py`, lines 1-6; `models.py` |
| Validation | Pydantic 2.10.6 with `[email]` | Request-body schemas, `EmailStr`, field constraints | `schemas.py`, lines 1-16 |
| Templating | Jinja2 3.1.5 | Renders `templates/index.html` | `app.py`, line 14 |
| Crypto | Python standard library | PBKDF2-HMAC-SHA256 hashing and constant-time comparison | `security.py`, lines 1-14 |
| Testing | pytest 8.3.4, httpx 0.28.1 | Test runner and the HTTP transport behind `TestClient` | `tests/test_api.py`, `tests/test_e2e.py` |

```mermaid
flowchart LR
  Client["Browser or HTTP client"] --> Uvicorn["uvicorn 0.34.0<br/>uvloop loop + httptools parser"]
  Uvicorn --> Starlette["Starlette 0.46.2<br/>ASGI application layer"]
  Starlette --> FastAPI["FastAPI 0.115.12<br/>routing, Depends, OpenAPI"]
  FastAPI --> Pydantic["Pydantic 2.10.6<br/>body validation, 422 on failure"]
  Pydantic --> Handler["Synchronous handler<br/>app.py"]
  Handler --> SQLAlchemy["SQLAlchemy 2.0.38<br/>one Session per request"]
  SQLAlchemy --> Sqlite3["stdlib sqlite3 driver"]
  Sqlite3 --> DBFile[("shop.db")]
  Handler --> Jinja2["Jinja2 3.1.5<br/>templates/index.html"]
  Handler --> StaticFiles["StaticFiles mount /static<br/>app.js"]
  Handler --> Crypto["stdlib hashlib, hmac, os<br/>security.py"]
  Tests["pytest 8.3.4 + Starlette TestClient<br/>on httpx 0.28.1"] -.-> FastAPI
```

### 3.2.1 FastAPI 0.115.12 — HTTP Framework

`app = FastAPI(title="Shop Demo API", version="1.0.0")` (`app.py`, line 12) is the whole application object, and the eight `@app.get`/`@app.post` decorators in the same file are its entire route table. FastAPI contributes four capabilities the code leans on directly:

- **Annotation-driven request parsing.** `payload: UserCreate` on a POST handler makes FastAPI validate the JSON body against the Pydantic model before the handler runs, producing the 422 response that `tests/test_api.py` (lines 9-11) asserts for `price: -1`.
- **Dependency injection.** `db: Session = Depends(get_db)` on the six database-backed routes (`app.py`, lines 25, 33, 40, 44, 50, 61) hands each request its own session without a global or a decorator.
- **Typed path parameters.** `order_id: int` (`app.py`, line 61) makes non-integer paths fail with 422 rather than reaching the query.
- **Generated OpenAPI and documentation.** The README advertises `/docs` (`README.md`, line 23); the schema is derived from the same models and annotations, and no OpenAPI file is hand-written.

The framework choice replaces the reference stack's Flask: FastAPI is the reason the repository needs no separate validation layer, no serializer configuration and no OpenAPI document. The constraints it imposes are equally visible — Pydantic v2 semantics govern every body (`model_dump()`, `Field` constraints), Starlette supplies the static-file and templating classes used at `app.py`, lines 3-4, and nothing in the code overrides the framework defaults for documentation routes, so `/docs`, `/redoc` and `/openapi.json` are all live.

### 3.2.2 uvicorn 0.34.0 with `[standard]` — ASGI Server

`CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]` (`Dockerfile`, line 7) starts the service; `uvicorn app:app --reload` (`README.md`, line 21) starts it for development. The `[standard]` extra is not cosmetic — it changes the running server's implementation because uvicorn selects both by import:

| Setting | Default | Resolved implementation here | Source |
|---|---|---|---|
| `loop` | `"auto"` | `uvloop` (installed by `[standard]`) | `uvicorn/config.py`, line 184; `uvicorn/loops/auto.py` |
| `http` | `"auto"` | `httptools` protocol (installed by `[standard]`) | `uvicorn/config.py`, line 185; `uvicorn/protocols/http/auto.py` |
| `--workers` | not set | one worker process | `Dockerfile`, line 7 |

The extra also installs `watchfiles` (which powers `--reload`), plus `websockets`, `python-dotenv` and `PyYAML`, none of which any application module imports — the app exposes no WebSocket route and reads no `.env` file or YAML configuration. The operational constraint follows from the single-worker `CMD`: concurrency comes from uvicorn's event loop dispatching the synchronous handlers onto AnyIO's threadpool, not from multiple processes; `--proxy-headers`, `--limit-concurrency`, `--timeout-keep-alive` and TLS flags are all unset, so the container terminates plain HTTP.

### 3.2.3 SQLAlchemy 2.0.38 — ORM and Database Toolkit

`create_engine("sqlite:///./shop.db", connect_args={"check_same_thread": False})`, the `sessionmaker(autocommit=False, autoflush=False, bind=engine)` factory and `declarative_base()` (`database.py`, lines 4-6) are the entire persistence setup, and the three models in `models.py` use the classic `Column` declarative style rather than 2.0's `Mapped`/`mapped_column` annotations. The library supplies four things the handlers rely on: the engine and connection handling against the stdlib `sqlite3` driver, the request-scoped `Session` injected by `Depends(get_db)`, the `Query` API used for every read (`db.query(User).filter(...)`, `db.query(Product).order_by(Product.id).all()`), and `Base.metadata.create_all(bind=engine)` (`app.py`, line 11) as the only schema-provisioning mechanism. Two constraints matter for maintainers: the dependency direction is one-way — `models.py` imports `Base` from `database.py`, and `app.py` imports both — and there is no `relationship()`, cascade, event listener or migration tool, so referential integrity depends on SQLite's foreign-key pragma, which no code enables.

### 3.2.4 Pydantic 2.10.6 with `[email]` — Data Validation

`schemas.py` defines the only validation rules in the system with `BaseModel`, `EmailStr` and `Field`: `UserCreate` (name 2-80, valid email, password 8-128), `ProductCreate` (name 2-120, `price > 0`, `stock >= 0`) and `OrderCreate` (`quantity >= 1`, integer ids). The `[email]` extra supplies `email-validator`, which `EmailStr` imports at class-definition time — without it the module fails to import, so the extra is a hard runtime requirement rather than a nicety. Pydantic v2 also brings its compiled core (`pydantic_core==2.27.2`, an exact pin) and the `model_dump()` method used at `app.py`, line 45 to project a schema onto table columns. The framework exposes the constraints as HTTP 422 responses with FastAPI's default error body, and nothing in the code adds `response_model`, cross-field validators or a custom error handler, so validation is strictly inbound.

### 3.2.5 Jinja2 3.1.5 — Templating

`Jinja2Templates(directory="templates")` (`app.py`, line 14) and the single `TemplateResponse` call (lines 16-18) are the whole templating footprint. Starlette builds the Jinja2 `Environment` with `autoescape` defaulted to `True` (`starlette/templating.py`, line 113), so any value interpolated into the template in future would be HTML-escaped by default; today the template interpolates nothing, so autoescaping is a safeguard rather than active behavior. Jinja2 pulls in `MarkupSafe 3.0.4` as its only dependency.

### 3.2.6 Python Standard Library — Password Hashing

`security.py` imports only `hashlib, hmac, os` (line 1) and implements the fixture's credential handling: `os.urandom(16)` for a per-call salt, `hashlib.pbkdf2_hmac("sha256", ..., 120_000)` for derivation, `salt.hex() + "$" + digest.hex()` as the stored format, and `hmac.compare_digest` for constant-time verification wrapped in `try/except (ValueError, TypeError): return False`. Deliberately absent are `passlib`, `bcrypt`, `argon2-cffi` and `cryptography` — repository-wide searches for `passlib` and `bcrypt` return no matches — which keeps the dependency surface free of native crypto builds while satisfying the README's "PBKDF2 password hashing" feature claim (`README.md`, line 8). The constraint this choice accepts, documented in section 2.4.1 (F-002), is that the algorithm and 120,000 iteration count are hard-coded and carry no version metadata, so no rehash-on-login path exists.

### 3.2.7 pytest 8.3.4 and httpx 0.28.1 — Test Frameworks

Both test modules do the same two things: `from fastapi.testclient import TestClient` and `client = TestClient(app)` at import (`tests/test_api.py`, lines 1-4; `tests/test_e2e.py`, lines 1-5). Starlette's `TestClient` is an `httpx` client over an in-process ASGI transport, which is why `httpx` is a pinned requirement even though no application module performs HTTP: Starlette 0.46.2 requires `httpx >=0.27.0,<0.29.0` for it, and the 0.28.1 pin satisfies that window exactly. The suite is plain functions with bare `assert` statements — no fixtures, no `conftest.py`, no plugin, no coverage tool — and `pytest -v` from the repository root (`README.md`, line 26) is the only documented way to run it. One inconsistency is visible in the working tree: the cached bytecode is tagged `pytest-9.2.0` (`tests/__pycache__/test_api.cpython-312-pytest-9.2.0.pyc`) while the manifest pins 8.3.4, so the last recorded local run used a different pytest major version than the pinned one.

### 3.2.8 Compatibility Requirements Between Components

The pins are mutually constrained, and the resolution below shows why they cannot be upgraded independently.

| Constraint | Declared requirement | Satisfied by | Source |
|---|---|---|---|
| FastAPI → Starlette | `starlette >=0.40.0,<0.47.0` | 0.46.2 | `fastapi` wheel metadata |
| FastAPI → Pydantic | `pydantic >=1.7.4,<3.0.0` (several 1.x excluded) | 2.10.6 | `fastapi` wheel metadata |
| Pydantic → core | `pydantic-core ==2.27.2` | 2.27.2 | `pydantic` wheel metadata |
| Pydantic `EmailStr` → email-validator | `email-validator >=2.0.0` under the `email` extra | 2.4.0 | `schemas.py`, line 1; `pydantic` metadata |
| Starlette `TestClient` → httpx | `httpx >=0.27.0,<0.29.0` | 0.28.1 | `starlette` wheel metadata |
| uvicorn → click, h11 | `click >=7.0`, `h11 >=0.8` | 8.5.1, 0.16.0 | `uvicorn` wheel metadata |
| SQLAlchemy → greenlet | `greenlet !=0.4.17` on x86_64/aarch64 | 3.5.6 | `SQLAlchemy` wheel metadata |
| Jinja2 → MarkupSafe | `MarkupSafe >=2.0` | 3.0.4 | `jinja2` wheel metadata |
| pytest | `pluggy <2,>=1.5` | pluggy 1.7.0 | `pytest` wheel metadata |

Two integration requirements are not expressed in the manifest at all and must be honored operationally: every application module imports its siblings by flat top-level name (`from database import Base, engine, get_db`, `app.py`, line 6; `from database import Base`, `models.py`, line 2), so the process working directory must be the repository root for `app:app` to import; and the SQLite location is relative (`sqlite:///./shop.db`), so the write path follows the working directory rather than the code.

### 3.2.9 Frameworks Named in the Reference Stack but Absent

| Referenced framework | Status here | Why it does not apply |
|---|---|---|
| Flask | Absent — FastAPI is the framework | FastAPI already provides annotation-driven validation and OpenAPI generation; adding Flask would duplicate the HTTP layer |
| LangChain | Absent (no `langchain` match anywhere) | The system makes no model or LLM calls; its behavior is deterministic CRUD over three tables |
| React with TypeScript | Absent | The only client is one server-rendered page with a single button (`templates/index.html`) |
| TailwindCSS | Absent | No stylesheet exists at all, so there is no CSS pipeline to configure |
| React Native | Absent | No mobile client or mobile build target exists |
| ElectronJS | Absent | No desktop application exists; delivery is a single container image |

The pattern is consistent: this repository uses one server framework, one ORM, one validator and one template engine, and every reference-stack framework would add a layer with no consumer in the code.

## 3.3 Open Source Dependencies

The project has exactly one dependency manifest, `requirements.txt`, 129 bytes holding seven `==` pins and no comments, options, hashes, environment markers or version ranges. Resolving that manifest on CPython 3.12 against the public PyPI index produces 30 distributions: the 7 direct pins and 23 transitive dependencies. Every version in this sub-section comes from the pinned manifest or from the resolved distributions' own metadata.

### 3.3.1 Direct Pinned Dependencies

| Distribution | Pin | License | Role |
|---|---|---|---|
| `fastapi` | `==0.115.12` | MIT | HTTP framework, routing, dependency injection, OpenAPI (`app.py`, line 1) |
| `uvicorn[standard]` | `==0.34.0` | BSD-3-Clause | ASGI server for container and local runs (`Dockerfile`, line 7) |
| `sqlalchemy` | `==2.0.38` | MIT | ORM, engine, sessions, models (`database.py`, `models.py`) |
| `pydantic[email]` | `==2.10.6` | MIT | Request schemas and email validation (`schemas.py`) |
| `jinja2` | `==3.1.5` | BSD-3-Clause | Template rendering for `templates/index.html` (`app.py`, line 4) |
| `pytest` | `==8.3.4` | MIT | Test runner (`tests/`) — test-only |
| `httpx` | `==0.28.1` | BSD-3-Clause | Transport under `TestClient` (`tests/`) — test-only |

Two structural facts follow from the file. First, runtime and test dependencies share one flat list: installing the application installs `pytest` and `httpx`, and installing the test suite is the same command. Second, every pin is exact, so the seven direct versions are reproducible; nothing in the file constrains the transitive layers below them.

### 3.3.2 Extras and What They Add

Two of the seven entries request extras, which is where unpinned surface enters the dependency graph.

| Extra | Members it pulls (all unpinned) | Consequence in this system |
|---|---|---|
| `uvicorn[standard]` | `uvloop` (non-Windows, non-PyPy), `httptools >=0.6.3`, `watchfiles >=0.13`, `websockets >=10.4`, `python-dotenv >=0.13`, `PyYAML >=5.1`, `colorama` on Windows | Determines the running server: uvloop event loop and httptools HTTP parser; `watchfiles` enables `--reload`. `websockets`, `python-dotenv` and `PyYAML` are installed but unused by application code |
| `pydantic[email]` | `email-validator >=2.0.0`, which itself requires `dnspython >=2.0.0` and `idna >=2.0.0` | Required for `EmailStr` in `schemas.py`, line 1; without it the schema module fails to import |

FastAPI's own `standard` and `all` extras (which would add `fastapi-cli`, `python-multipart`, `itsdangerous`, `ujson`, `orjson`, `pydantic-settings`) are **not** requested, which is why the application accepts JSON bodies only and offers no form or multipart handling.

### 3.3.3 Resolved Transitive Closure

The 23 transitive distributions below are what a fresh resolution of the pinned manifest installs. Their versions are a property of the index at install time, not of the repository, so they can move between two builds of the same commit.

| Transitive distribution | Resolved version | License | Minimum Python |
|---|---|---|---|
| `starlette` | 0.46.2 | BSD-3-Clause | ≥3.9 |
| `pydantic-core` | 2.27.2 | MIT | ≥3.8 |
| `annotated-types` | 0.8.0 | MIT | ≥3.10 |
| `typing-extensions` | 4.16.0 | PSF-2.0 | ≥3.9 |
| `anyio` | 4.16.0 | MIT | ≥3.10 |
| `idna` | 3.20 | BSD-3-Clause | ≥3.9 |
| `certifi` | 2026.11.20 | MPL-2.0 | ≥3.7 |
| `httpcore` | 1.0.9 | BSD-3-Clause | ≥3.8 |
| `h11` | 0.16.0 | MIT | ≥3.8 |
| `click` | 8.5.1 | BSD-3-Clause | ≥3.10 |
| `uvloop` | 0.23.0 | MIT | ≥3.8.1 |
| `httptools` | 0.9.0 | MIT | ≥3.9 |
| `watchfiles` | 1.3.0 | MIT | ≥3.10 |
| `websockets` | 17.4 | BSD-3-Clause | ≥3.11 |
| `python-dotenv` | 1.2.4 | BSD-3-Clause | ≥3.10 |
| `PyYAML` | 6.0.4 | MIT | ≥3.10 |
| `MarkupSafe` | 3.0.4 | BSD-3-Clause | ≥3.9 |
| `greenlet` | 3.5.6 | MIT AND PSF-2.0 | ≥3.10 |
| `email-validator` | 2.4.0 | Unlicense | ≥3.10 |
| `dnspython` | 2.9.2 | ISC | ≥3.11 |
| `iniconfig` | 2.3.1 | MIT | ≥3.10 |
| `packaging` | 26.4 | Apache-2.0 OR BSD-2-Clause | ≥3.10 |
| `pluggy` | 1.7.0 | MIT | ≥3.10 |

The closure groups cleanly by origin: the web stack (`starlette`, `anyio`, `idna`, `h11`, `click`), the performance/server extras (`uvloop`, `httptools`, `watchfiles`, `websockets`, `python-dotenv`, `PyYAML`), the validation stack (`pydantic-core`, `annotated-types`, `typing-extensions`, `email-validator`, `dnspython`), persistence (`greenlet`), templating (`MarkupSafe`), the test HTTP client (`httpx`, `httpcore`, `certifi`) and the test runner (`pluggy`, `iniconfig`, `packaging`). No database driver appears because SQLAlchemy's SQLite dialect uses the interpreter's built-in `sqlite3` module; it also means adding PostgreSQL, MySQL or MongoDB later would add a driver that is not currently present.

### 3.3.4 Registry, Pinning and Reproducibility Posture

- **Registry.** Public PyPI only, reached through plain `pip`. No `--index-url`, `--extra-index-url`, `--trusted-host` or private mirror appears in `Dockerfile` or `README.md`; nothing in the tree references an internal package repository.
- **Installer.** `pip install --no-cache-dir -r requirements.txt` (`Dockerfile`, line 4) installs into the image's system interpreter as root; local setup uses a `venv` plus the same command (`README.md`, lines 18-21).
- **Pin granularity.** Direct pins are exact; transitive versions are free. There is no lock file, no constraints file and no hash list, so two builds of one commit can differ in up to 23 versions.
- **Tooling absent.** No `pyproject.toml`, `setup.py`, `setup.cfg`, `Pipfile`, `poetry.lock`, `uv.lock` or `requirements-dev.txt` exists; searches for `poetry`, `pipenv`, `conda`, `uv` and `pyproject` return no matches. `requirements.txt` is simultaneously the build input and the only dependency documentation.
- **License surface.** All 30 distributions are permissive or public-domain except `certifi` (MPL-2.0) and `packaging` (Apache-2.0 OR BSD-2-Clause), both of which are file-level copyleft or permissive alternatives and impose no distribution obligation on the application's own code. `dnspython` (ISC), `email-validator` (Unlicense) and `typing-extensions` (PSF-2.0) round out the non-MIT/BSD group. No `LICENSE` file exists in the repository to state the application's own terms.
- **Security implications.** Three consequences follow from the pin posture. First, a fresh image build can silently pick up newer transitive versions, including security fixes and regressions alike, because only seven of 30 versions are fixed. Second, `pip install` runs during the image build with no hash verification, so index or network compromise reaches the runtime directly. Third, every dependency in the closure is version-floating with respect to the upstream project: an audit has to record the resolved set (as in 3.3.3) rather than read `requirements.txt`.

### 3.3.5 Dependency-to-Code Usage Map

Every direct dependency except the two test packages is imported by application code, and the extras-only members are the only installed distributions with no importer of their own.

| Dependency | Imported at | Exercised by |
|---|---|---|
| `fastapi` | `app.py`, lines 1-4 (`FastAPI`, `HTTPException`, `Depends`, `Request`, `HTMLResponse`, `StaticFiles`, `Jinja2Templates`) | All eight routes; `/docs` and `/openapi.json` |
| `sqlalchemy` | `database.py`, lines 1-2; `models.py`, line 1; `app.py`, line 5 | `create_all` at import, every DB-backed route |
| `pydantic` | `schemas.py`, line 1 | Every POST body; 422 responses |
| `jinja2` | Indirectly via `Jinja2Templates` (`app.py`, line 4) | `GET /` |
| `uvicorn` | Not imported — launched as a console script | `Dockerfile`, line 7; `README.md`, line 21 |
| `pytest` | Not imported — test runner | `pytest -v` over `tests/` |
| `httpx` | Indirectly via `fastapi.testclient.TestClient` | `tests/test_api.py`, `tests/test_e2e.py` |
| `uvloop`, `httptools` | Selected by uvicorn's `auto` settings | Every served request in the container |
| `watchfiles` | Used by uvicorn `--reload` | Local development only |
| `websockets`, `python-dotenv`, `PyYAML` | Not imported anywhere | Nothing — installed as a side effect of `[standard]` |

The last row is the clearest supply-chain observation in the stack: three installed distributions exist solely because `uvicorn[standard]` bundles them, and the application exposes no WebSocket endpoint, loads no `.env` file and parses no YAML.

## 3.4 Third-Party Services

The system integrates with no third-party service. It issues no outbound HTTP request, holds no credential for any external system, and reads no configuration that could point it at one. The reference stack's service layer — AWS, Auth0, a monitoring tool — has no counterpart anywhere in the tree, and the absences below were each confirmed by repository-wide search rather than inferred from a diagram.

| Service category | Status | Evidence of absence |
|---|---|---|
| External REST/SOAP APIs | None | No outbound HTTP client in application code; the only URL in the tree is `http://127.0.0.1:8000` in `README.md`, line 23 |
| Identity provider (Auth0, OIDC, SAML) | None | Searches for `auth0`, `jwt`, `jose`, `oauth`, `bearer` return no matches |
| Payment, email or notification providers | None | No route, table, key or URL references them |
| Monitoring, APM, error reporting | None | Searches for `logging`, `metrics`, `tracer`, `sentry`, `datadog` return no matches |
| Cloud SDKs and managed services | None | Searches for `aws`, `boto3`, `google-cloud`, `azure` return no matches |
| Secrets or configuration services | None | No `os.environ`, `getenv`, settings module or `.env` load anywhere |

### 3.4.1 External APIs and Outbound Integrations — None

`app.py` imports nothing that speaks HTTP outward: its imports are FastAPI, SQLAlchemy's `Session`, and the four local modules (lines 1-9). No `requests`, `httpx`, `urllib`, `aiohttp`, `socket` or cloud SDK appears in application code — `httpx` is installed only as the transport beneath the test `TestClient`. There is no webhook receiver, callback handler, queue producer, message broker client or scheduled job. The full set of network interfaces the system owns is therefore: one inbound HTTP listener on port 8000, one static-file mount, and one database file on the local filesystem.

### 3.4.2 Browser-Loaded Documentation Assets — The Only Third-Party Fetch

One third-party interaction exists, and it happens in the user's browser rather than in the application: because `app.py` line 12 constructs `FastAPI()` without overriding any documentation setting, the default `/docs` page references Swagger UI assets on a public CDN (`https://cdn.jsdelivr.net/npm/swagger-ui-dist@5/swagger-ui-bundle.js` and the matching CSS, `fastapi/openapi/docs.py`, lines 56 and 66), and the default `/redoc` page references `redoc@next` (line 191). The application server itself never resolves those URLs; a browser that opens `/docs` or `/redoc` does. The README points users at `/docs` (`README.md`, line 23), so this CDN fetch is a normal consequence of using the advertised API console. The constraints are that the API console requires internet access from the client and that the version of the Swagger UI bundle is pinned only to major version 5 by FastAPI's default URL.

### 3.4.3 Authentication Services — Local PBKDF2 in Place of an Identity Provider

There is no Auth0 or any other identity service in the stack. Credential handling is entirely local: `hash_password` and `verify_password` in `security.py` (lines 3-14) use `hashlib`, `hmac` and `os`, `users.password_hash` stores the `salt_hex$digest_hex` string (`models.py`, line 9), and `POST /login` returns `{"message": "Login successful", "user_id": ...}` with no token, cookie or session (`app.py`, lines 32-37). The integration requirement that follows is the inverse of a typical one: there is nothing to configure, no client id, no secret and no callback URL, and there is equally no SSO, MFA, token refresh, revoke or user-provisioning capability. Any real identity service would be new scope requiring a handler-level identity dependency that no route currently reads (see section 2.4.4, F-003).

### 3.4.4 Monitoring, Logging and Telemetry — None

The application contains no logging statement, no middleware, no metrics endpoint, no tracing hook and no error-reporting SDK. What operators can observe is limited to what uvicorn emits by itself: its default logging configuration and access log are active (`uvicorn/config.py`, lines 194-196 set `log_config=LOGGING_CONFIG`, `access_log=True`), so request lines and startup messages reach stdout — and, in the container, the Docker log stream. `GET /health` answers a constant `{"status": "ok"}` without touching the database or templates (`app.py`, lines 20-22), so it confirms the process is alive but cannot confirm storage readiness (section 2.4.1, F-009). No external monitoring tool is configured, and the stack requires none.

### 3.4.5 Cloud Services and Managed Infrastructure — None

Nothing in the repository identifies a cloud provider. There is no Terraform, CloudFormation, Pulumi, Kubernetes or Helm manifest (no `*.tf` or `*.yml`/`*.yaml` file exists), no cloud SDK in `requirements.txt`, no managed database connection string and no object-storage client. The delivery artifact is a single container image (`Dockerfile`) that runs uvicorn on port 8000 and writes SQLite to its own working directory, so the deployment target is whatever container host the operator supplies. Section 3.6.5 records the resulting infrastructure gap in full.

### 3.4.6 Configuration Surface for External Services — None

A service integration normally begins with configuration. Here there is none to extend: no module reads `os.environ`, no settings object exists, `.env` appears only as a `.gitignore` entry (line 6) and is never loaded, and `python-dotenv` — which could load it — is installed only as a `uvicorn[standard]` side effect and imported by nothing. The database URL and PBKDF2 parameters are string and integer literals (`database.py`, line 4; `security.py`, lines 4-6). Connecting the system to any third-party service would therefore require a code change and a new dependency, not a configuration change.

## 3.5 Databases & Storage

Storage is one SQLite file, reached through one SQLAlchemy engine, and nothing else. There is no secondary database, no cache, no object store and no search index; the three tables in `models.py` are the entire persisted state, and `shop.db` is the only artifact that survives a process restart.

### 3.5.1 Primary Database: SQLite

| Property | Value | Evidence |
|---|---|---|
| Engine URL | `sqlite:///./shop.db` — a relative path, so the file lands in the process working directory (`/app/shop.db` in the image) | `database.py`, line 4 |
| Driver | The CPython standard library's `sqlite3` module via SQLAlchemy's pysqlite dialect; no third-party driver is installed | `database.py`, line 1; resolved closure contains no database driver |
| Connection argument | `check_same_thread=False`, allowing the pooled connection to be used from uvicorn's worker threads | `database.py`, line 4 |
| Connection pool | `QueuePool`, SQLAlchemy 2.0's default for file-based SQLite, with no sizing, timeout or recycle options set | `sqlalchemy/dialects/sqlite/pysqlite.py` defaults; `database.py`, line 4 |
| Schema creation | `Base.metadata.create_all(bind=engine)` at import time | `app.py`, line 11 |
| File lifecycle | Created on first start if absent; git-ignored, so no data or schema ships with the code | `.gitignore`, line 5; `README.md`, line 36 |

SQLite's own defaults apply unchanged, and each has a concrete consequence:

- **Foreign keys are not enforced.** No `PRAGMA foreign_keys = ON` is issued and SQLAlchemy does not enable it, so the `ForeignKey("users.id")` and `ForeignKey("products.id")` declarations on `orders` (`models.py`, lines 21-22) are documentation rather than constraints; referential integrity rests on the handler's lookups at `app.py`, lines 51-54.
- **Write concurrency is single-writer.** One file, rollback journaling by default (no `journal_mode=WAL`), no busy timeout configured — concurrent writes serialize, which is the limit recorded in section 2.4.3.
- **Declared string widths are advisory.** SQLite does not enforce `VARCHAR(n)`, so `String(80)`/`String(120)`/`String(256)` (`models.py`) constrain documentation only; the real length rules live in Pydantic (`schemas.py`) and apply solely to HTTP callers.
- **Money is floating point.** `products.price` and `orders.total` are `Float` (`models.py`, lines 15, 24), and the total is rounded at write time with `round(product.price * payload.quantity, 2)` (`app.py`, line 56); no currency column or integer minor-unit representation exists.
- **No encryption or access control on the file.** Anyone with filesystem access to `shop.db` reads every order and every PBKDF2 hash (`models.py`, line 9).

### 3.5.2 Secondary Databases and Alternative Engines — None

No second data store of any kind is configured or installed:

| Candidate store | Status | Evidence |
|---|---|---|
| MongoDB | Absent | No `pymongo`, `motor` or `mongodb` match anywhere |
| PostgreSQL / MySQL | Absent | `psycopg`, `psycopg2`, `asyncpg`, `pymysql` are SQLAlchemy extras, none requested; the resolved closure contains no driver |
| Redis / Memcached | Absent | No `redis` or `memcache` match anywhere |
| Document, search or time-series store | Absent | No client library and no connection string in the tree |

The engine URL is a literal (`database.py`, line 4), so moving to another engine requires a code change plus a new dependency rather than a configuration change — the constraint already recorded for F-011 in section 2.4.1.

### 3.5.3 Persistence Strategy and Session Lifecycle

Persistence uses SQLAlchemy's ORM with an explicit unit-of-work per request: the factory sets `autocommit=False` and `autoflush=False` (`database.py`, line 5), so handlers control when SQL is emitted and must call `db.commit()` and `db.refresh()` themselves — which they do on all three write paths (`app.py`, lines 29, 46, 57). Reads use the `Query` API (`db.query(...).filter(...)`, `order_by(Product.id).all()`), and no handler rolls back explicitly, so a failed commit surfaces as an unhandled exception and the session closes without its transaction.

```mermaid
sequenceDiagram
  participant H as Route handler
  participant D as get_db dependency
  participant S as SQLAlchemy Session
  participant E as Engine QueuePool
  participant F as shop.db file
  H->>D: request begins, Depends evaluated
  D->>S: SessionLocal()
  D-->>H: yield session
  H->>S: query, add, commit, refresh
  S->>E: checkout connection
  E->>F: SQL over stdlib sqlite3
  F-->>E: rows or rowcount
  E-->>S: result
  H->>D: response returned
  D->>S: close() in finally
```

The strategy has three properties worth stating plainly: transaction scope equals request scope because the session is opened and closed by the dependency (`database.py`, lines 8-13); the identities of returned objects live only for that request, so responses are serialized while the session is still open; and there is no seeding of reference data, no soft-delete flag, no audit table and no retention policy on the single file.

### 3.5.4 Schema Provisioning and Evolution

`Base.metadata.create_all(bind=engine)` runs when `app.py` is imported, before the application serves a request (`app.py`, lines 11-12). It creates missing tables and indexes and leaves existing ones untouched, which makes cold start self-provisioning but gives no path for change: nothing in the repository alters a column, backfills data or records a schema version. `alembic`, `migrate` and `version_table` appear nowhere in the tree, and the image ships no entrypoint script that could run one. The practical consequence, already recorded as F-011, is that changing `models.py` has no effect on an existing `shop.db`; the only remedies the repository supports are deleting the file or editing it by hand.

### 3.5.5 Caching — None

No caching tier exists at any layer. The application sets no cache headers, uses no in-process memoization and holds no second-level ORM cache; the only caching behavior is the session's per-request identity map, which disappears when the session closes. `GET /products` therefore executes a full-table query on every call (`app.py`, lines 39-41), and `GET /orders/{order_id}` performs a primary-key lookup each time (`app.py`, line 62). Static assets are served by Starlette's `StaticFiles` from disk with its own `ETag`/`Last-Modified` handling and no CDN or reverse proxy in front, so the browser's HTTP cache is the only cache in the system.

### 3.5.6 File and Object Storage

The only storage besides the database is the local filesystem of the container: `static/` is mounted into the ASGI app for `/static` (`app.py`, line 13), `templates/` is read by the Jinja2 environment (`app.py`, line 14), and both are copied into the image by `COPY . .` (`Dockerfile`, line 5). There is no object store, no bucket, no upload path and no volume declaration.

| Storage concern | Observed state | Evidence |
|---|---|---|
| Durable state location | `./shop.db` inside the container's writable layer | `database.py`, line 4; `Dockerfile`, lines 2, 7 |
| Container volume | No `VOLUME` instruction, so database data is lost when the container is removed | `Dockerfile`, lines 1-7 |
| Build context hygiene | No `.dockerignore`, so a local `shop.db`, `.venv` and `__pycache__` are all copied into the image by `COPY . .` — `.gitignore` has no effect on `COPY` | `Dockerfile`, line 5; `.gitignore` |
| Static asset delivery | Served by the app process from the image filesystem | `app.py`, line 13 |
| Backups and retention | No script, cron job, dump or retention setting anywhere in the tree | repository-wide search

## 3.6 Development &amp; Deployment

The toolchain is deliberately minimal: a virtualenv, `pip`, `uvicorn` and `pytest` on a developer machine, and a single-stage Docker image in delivery. There is no build automation, no CI pipeline, no infrastructure code and no configuration mechanism beyond editing literals in source.

### 3.6.1 Local Development Toolchain

`README.md`, lines 14-28 define the entire documented workflow, and it is the only procedure the repository offers:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --reload        # then open http://127.0.0.1:8000 and /docs
pytest -v
```

| Tool | Role | Evidence |
|---|---|---|
| `python -m venv` | Isolated interpreter; `.venv/` is git-ignored | `README.md`, lines 18-19; `.gitignore`, line 4 |
| `pip` | Sole package installer, using the flat manifest | `README.md`, line 20; `Dockerfile`, line 4 |
| `uvicorn --reload` | Development server with `watchfiles`-based auto-reload | `README.md`, line 21; `uvicorn[standard]` extra |
| `pytest -v` | Runs both test modules from the repository root | `README.md`, lines 26-28 |
| `git` | Only version control present; branch `0112_01` with `main` and `origin/2411_01` also present | `git log` (3 commits), `git branch -a` |

Absent from the toolchain: any formatter, linter, type checker, pre-commit hook, coverage tool or task runner. Searches for `black`, `ruff`, `flake8`, `mypy`, `pre-commit`, `tox`, `nox`, `coverage`, `Makefile`, `pyproject` and `tox.ini` return no matches, so code style and type correctness are enforced only by review. The `README.md` in the working tree still contains unresolved merge-conflict markers (`README.md`, lines 1, 37-39), so the documented commands must be read from between those markers.

### 3.6.2 Dependency Installation and Build System

There is no build step in the compiled sense — Python is interpreted and `static/app.js` is served as written — so "build" means resolving and installing the manifest.

| Build concern | Observed state | Evidence |
|---|---|---|
| Build input | `requirements.txt` alone: 7 exact pins, 129 bytes | `requirements.txt` |
| Build command | `pip install --no-cache-dir -r requirements.txt` | `Dockerfile`, line 4 |
| Package metadata | None: no `pyproject.toml`, `setup.py`, `setup.cfg`, `Pipfile`, lock file or `Makefile` | repository-wide search |
| Installability | The app is not installable as a package; modules import each other by flat name (`from database import ...`), so the repository root must be the import root and working directory | `app.py`, line 6; `models.py`, line 2 |
| Artifact produced | The source tree plus installed site-packages; no wheel, sdist or bundle | `Dockerfile`, lines 4-5 |
| Reproducibility | Direct pins fixed, transitive versions resolved at install time (see section 3.3.4) | `requirements.txt`; resolved closure |

### 3.6.3 Containerization with Docker

`Dockerfile` is seven lines and single-stage. Each instruction has a delivery consequence:

| Instruction | Consequence |
|---|---|
| `FROM python:3.12-slim` | Debian-slim CPython 3.12 base, tagged by version not digest, so the base image can move between builds |
| `WORKDIR /app` | All relative paths resolve here, including `sqlite:///./shop.db`, `static/` and `templates/` |
| `COPY requirements.txt .` then `RUN pip install --no-cache-dir -r requirements.txt` | Dependencies install as **root** into the system interpreter, in their own layer so source edits do not invalidate them |
| `COPY . .` | Copies the whole build context with no `.dockerignore`, so a local `shop.db`, `.venv/` and `__pycache__/` can enter the image |
| `EXPOSE 8000` | Declares the port the process listens on; no TLS, no reverse proxy |
| `CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]` | One uvicorn worker, plain HTTP, bound to all interfaces |

Security and operability implications follow directly: the container runs as **root** (no `USER` instruction), declares no `HEALTHCHECK` (so orchestrators must probe `/health` externally), declares no `VOLUME` for `shop.db`, installs from PyPI without hash verification during the build, and terminates no TLS. These are the same findings recorded as F-012 in section 2.4.1.

### 3.6.4 CI/CD — Absent

Nothing in the repository automates verification, image building or release. There is no `.github/` directory, no workflow YAML, and no `Jenkinsfile`, `.gitlab-ci.yml`, `azure-pipelines.yml` or `.circleci/` configuration — searches for `github`, `actions`, `workflow` (outside the test function name `test_customer_purchase_workflow`) and any `*.yml`/`*.yaml` file return nothing. The reference stack's GitHub Actions has no counterpart.

| CI/CD capability | Status | Consequence |
|---|---|---|
| Automated test run on change | Absent | Nothing enforces that `pytest` passes before a change lands (section 2.4.6) |
| Lint, type check, dependency or security scan | Absent | The README's "dependency/security scanning" is a suggested activity (`README.md`, line 34), not a pipeline step |
| Image build and publish | Absent | The image is built by hand wherever it is needed |
| Artifact versioning or release tagging | Absent | No tag, changelog or release artifact exists; history is three commits on branch `0112_01` |
| Deployment trigger | Absent | Deployment is whatever the operator runs against the Dockerfile |

### 3.6.5 Infrastructure as Code and Hosting — Absent

No provisioning or orchestration code exists: no `*.tf` file, no CloudFormation or Pulumi program, no Kubernetes manifest, no Helm chart, no `docker-compose.yml`, and no AWS, GCP or Azure SDK in the manifest. Hosting is therefore undeclared — the deliverable is one container image exposing port 8000. Two limits shape any host it lands on: SQLite writes serialize against a single file, and the container filesystem is ephemeral without a mounted volume, so running more than one replica would give each replica a separate database.

### 3.6.6 Runtime Configuration and Secrets

The application has no configuration surface. Every operational value is a literal in source: the engine URL and `check_same_thread` flag (`database.py`, line 4), the SQLite path inside it, the PBKDF2 algorithm, salt size and 120,000 iterations (`security.py`, lines 4-5), and the bind address and port in the `CMD` (`Dockerfile`, line 7).

| Configuration concern | Observed state | Evidence |
|---|---|---|
| Environment variables | Never read — no `os.environ` or `getenv` anywhere | repository-wide search |
| `.env` file | Listed in `.gitignore` (line 6) but never created or loaded; `python-dotenv` is installed only via `uvicorn[standard]` and imported by nothing | `.gitignore`; `requirements.txt` |
| Settings module or config file | None | repository-wide search |
| Secrets | None to manage: no API key, token, certificate or external credential exists | sections 3.4.1, 3.4.3 |
| Per-environment behavior | None: local and container runs differ only by interpreter version and working directory | `README.md`, line 15; `Dockerfile`, line 1 |

Changing the database location, the PBKDF2 cost or the listening port therefore requires a source edit and a rebuild — the constraint recorded for F-011 and in section 2.4.6.

### 3.6.7 Deployment Topology and Build Flow

```mermaid
flowchart LR
  Repo["Repository tree<br/>13 tracked files"] -->|"python -m venv + pip install -r"| Venv["Virtualenv with 30 distributions<br/>from public PyPI"]
  Venv -->|"uvicorn app:app --reload"| LocalRun["Local server<br/>127.0.0.1:8000 with /docs"]
  Repo -->|"docker build"| Img["Single-stage image<br/>python:3.12-slim plus COPY . ."]
  Img -->|"docker run -p 8000:8000"| Container["Container process as root<br/>one uvicorn worker"]
  Container --> Serving["uvloop event loop<br/>httptools HTTP parser"]
  Serving --> AppObj["FastAPI app object<br/>app.py"]
  AppObj --> DbFile[("shop.db in /app")]
  LocalRun --> DbLocal[("shop.db in repository root")]
  Tests["pytest -v<br/>TestClient against app"] -.-> DbLocal
  BrowserClient["Browser on /docs"] -.->|"loads Swagger UI from CDN"| Cdn["cdn.jsdelivr.net"]
```

The topology is a single process in a single container with a file-backed database beside it. There is no separate application tier, worker tier, cache, queue, load balancer or managed service in the picture, and the only external network dependency at runtime is the browser's fetch of the Swagger UI assets described in section 3.4.2.

## 3.7 References

- `requirements.txt` — the seven exact pins and the two extras that determine every version and transitive layer in the stack.
- `Dockerfile` — `python:3.12-slim` base, `pip install --no-cache-dir`, `COPY . .`, `EXPOSE 8000`, single-worker `uvicorn` `CMD`, and the absence of `USER`, `HEALTHCHECK`, `VOLUME` and `.dockerignore`.
- `app.py` — the `FastAPI` application object, the eight routes, `Depends(get_db)`, the `StaticFiles` mount, the Jinja2 environment, `create_all` at import, and the `HTTPException` status-code contract.
- `database.py` — `sqlite:///./shop.db` engine URL, `check_same_thread=False`, `sessionmaker(autocommit=False, autoflush=False)`, `declarative_base()`, and the `get_db()` generator dependency.
- `models.py` — the three tables, their column types (including `Float` money and advisory `String(n)` widths), and the foreign keys that SQLite does not enforce.
- `schemas.py` — the Pydantic v2 models, `EmailStr`, and every field constraint the API enforces.
- `security.py` — PBKDF2-HMAC-SHA256 with `os.urandom(16)` salt and 120,000 iterations, `salt_hex$digest_hex` storage format, and `hmac.compare_digest` verification.
- `templates/index.html` — the four-line HTML5 page, the `#load` and `#output` element ids, the `/static/app.js` script reference, and the absence of any stylesheet.
- `static/app.js` — the ES2017 `fetch("/products")` handler that defines the browser-side language level.
- `static/` — contains only `app.js`, establishing that no CSS or front-end asset pipeline exists.
- `templates/` — the single Jinja2 template directory bound at `app.py`, line 14.
- `tests/test_api.py` — `TestClient(app)` usage and the health and 422 validation assertions.
- `tests/test_e2e.py` — the end-to-end workflow executed through the same in-process test client.
- `tests/__pycache__/` — bytecode tagged `cpython-312` and `pytest-9.2.0`, evidencing the interpreter used and the pytest version divergence from the 8.3.4 pin.
- `.gitignore` — `__pycache__/`, `*.py[cod]`, `.pytest_cache/`, `.venv/`, `shop.db` and `.env`, establishing which runtime artifacts are excluded from version control.
- `README.md` — the documented Python 3.10+ floor, virtualenv/pip/uvicorn/pytest commands, the `/docs` advertisement, the feature list, and the unresolved conflict markers at lines 1 and 37-39.
- [web] PyPI release metadata for the 30 resolved distributions (`fastapi` 0.115.12, `starlette` 0.46.2, `uvicorn` 0.34.0, `pydantic` 2.10.6, `pydantic-core` 2.27.2, `sqlalchemy` 2.0.38, `jinja2` 3.1.5, `markupsafe` 3.0.4, `email-validator` 2.4.0, `dnspython` 2.9.2, `httpx` 0.28.1, `httpcore` 1.0.9, `certifi`, `idna`, `anyio`, `h11`, `click`, `uvloop`, `httptools`, `watchfiles`, `websockets`, `python-dotenv`, `PyYAML`, `greenlet`, `annotated-types`, `typing-extensions`, `pytest` 8.3.4, `pluggy`, `iniconfig`, `packaging`) — versions, licenses, `Requires-Python` floors and `Requires-Dist` constraints used throughout sections 3.2 and 3.3.
- [web] `fastapi` 0.115.12 distribution source, `fastapi/openapi/docs.py` — the default Swagger UI and ReDoc CDN asset URLs behind `/docs` and `/redoc`.
- [web] `starlette` 0.46.2 distribution source, `starlette/templating.py` — `autoescape` defaulted to `True` for `Jinja2Templates`, and the `httpx >=0.27.0,<0.29.0` requirement of the test client extra.
- [web] `uvicorn` 0.34.0 distribution source, `uvicorn/config.py`, `uvicorn/loops/auto.py`, `uvicorn/protocols/http/auto.py` — `loop="auto"`/`http="auto"` selecting uvloop and httptools, and the default logging configuration and access log.
- [web] `sqlalchemy` 2.0.38 distribution source, `sqlalchemy/dialects/sqlite/pysqlite.py` — `QueuePool` as the default pool for file-based SQLite databases.

# 4. Process Flowchart

## 4.1 System Workflows

Every workflow in this system is a synchronous HTTP request/response cycle. `app.py` declares exactly eight route handlers (lines 16, 20, 24, 32, 39, 43, 49, 60), six of which obtain a database session through `db: Session = Depends(get_db)`. There is no message broker, scheduler, worker, websocket or background task anywhere in the thirteen tracked files: repository-wide searches for `BackgroundTasks`, `async def`, `redis`, `celery`, `lifespan`, `on_event` and `add_middleware` return zero matches. The single lifecycle event outside a request is the import-time call `Base.metadata.create_all(bind=engine)` (`app.py`, line 11), which provisions the SQLite schema before the application serves anything.

### 4.1.1 Core Business Processes

The system serves one business story, stated in `README.md` line 33 as "register → login → create product → place order → retrieve order". `tests/test_e2e.py` lines 7-19 executes that story end to end, and it is the only narrative the code supports.

#### High-Level System Workflow

```mermaid
flowchart TD
    subgraph ClientBoundary["Client Boundary"]
        Browser["Browser page<br/>templates/index.html + static/app.js"]
        DocsClient["HTTP client or Swagger UI at /docs"]
        TestClient["pytest TestClient<br/>tests/test_api.py, tests/test_e2e.py"]
    end
    subgraph AppBoundary["FastAPI Application Boundary - app.py"]
        Router["Route dispatch<br/>8 handlers"]
        Contract["Pydantic request model<br/>schemas.py"]
        Secrets["security.py<br/>hash_password / verify_password"]
        Deps["Depends get_db<br/>session per request"]
    end
    subgraph DataBoundary["Data Boundary"]
        Engine["SQLAlchemy engine<br/>sqlite:///./shop.db"]
        Sqlite[("shop.db<br/>users, products, orders")]
    end
    Browser -->|"GET /, GET /products"| Router
    DocsClient -->|"JSON over HTTP"| Router
    TestClient -->|"in-process ASGI"| Router
    Router --> Contract
    Contract -->|"422 on violation"| Router
    Router --> Secrets
    Router --> Deps
    Deps --> Engine
    Engine --> Sqlite
```

#### Journey Inventory

| Journey | Trigger | Handler and file location | Persistence effect |
|---|---|---|---|
| J-1 Service liveness | `GET /health` | `health()` — `app.py` 20-22 | None; no session opened |
| J-2 Catalog read in browser | `GET /`, `GET /static/app.js`, then `GET /products` | `home()` 16-18, `list_products()` 39-41 | Read-only |
| J-3 Buyer registration | `POST /users` | `create_user()` 24-30 | Inserts one `users` row |
| J-4 Buyer login | `POST /login` | `login()` 32-37 | Read-only; no session state created |
| J-5 Product publication | `POST /products` | `create_product()` 43-47 | Inserts one `products` row |
| J-6 Order placement | `POST /orders` | `create_order()` 49-58 | Inserts one `orders` row after two reads |
| J-7 Order confirmation | `GET /orders/{order_id}` | `get_order()` 60-64 | Read-only |
| J-8 Acceptance run | `pytest -v` | `tests/test_api.py`, `tests/test_e2e.py` | Applies J-3 through J-7 against the real `./shop.db` |

J-1 is deliberately isolated: `health()` takes no parameters and touches neither the database nor the templates, so it answers even when `shop.db` is unreachable. J-2 exposes the only user-interface touchpoint for a human; J-3 through J-7 are reached over HTTP directly or through the generated Swagger UI at `/docs`, because `templates/index.html` contains no form and `static/app.js` calls exactly one endpoint.

#### Detailed Flow: Identity (F-001, F-002, F-003, F-008)

```mermaid
flowchart TD
    R0(["Consumer sends POST /users"]) --> R1["Validate body as UserCreate<br/>name 2-80, EmailStr, password 8-128"]
    R1 --> R2{"Contract satisfied?"}
    R2 -->|"No"| R3["422 Unprocessable Entity<br/>handler never executes"]
    R2 -->|"Yes"| R4["SELECT users WHERE email equals payload.email"]
    R4 --> R5{"Existing row found?"}
    R5 -->|"Yes"| R6["409 Email already registered"]
    R5 -->|"No"| R7["hash_password: 16-byte salt,<br/>PBKDF2-HMAC-SHA256 120,000 rounds"]
    R7 --> R8["INSERT users, then add, commit, refresh"]
    R8 --> R9{"Commit succeeded?"}
    R9 -->|"Yes"| R10(["201 id, name, email<br/>password_hash never returned"])
    R9 -->|"No unhandled error"| R11["500 Internal Server Error<br/>framework default, no handler exists"]
    R10 --> L0(["Consumer sends POST /login<br/>body typed as UserCreate"])
    L0 --> L1{"Contract satisfied?<br/>name is required but unused"}
    L1 -->|"No"| R3
    L1 -->|"Yes"| L2["SELECT users WHERE email equals payload.email"]
    L2 --> L3{"User found AND<br/>verify_password true?"}
    L3 -->|"No"| L4["401 Invalid credentials<br/>unknown email and wrong password merge"]
    L3 -->|"Yes"| L5(["200 message and user_id<br/>no token, cookie or session issued"])
```

Two properties of this flow carry operational weight. First, `verify_password` (`security.py` lines 8-14) fails closed: a malformed stored hash returns `False` and therefore a 401, never an exception. Second, both branches of the login decision return the same 401 body, so the response does not disclose whether the email exists. Neither step produces an authentication artefact — `POST /login` returns `{"message": "Login successful", "user_id": <id>}` (`app.py`, line 37) and no subsequent request carries identity.

#### Detailed Flow: Catalog (F-004, F-005, F-010)

```mermaid
flowchart TD
    P0(["Client requests GET /"]) --> P1["Jinja2Templates renders index.html<br/>no template variables consumed"]
    P1 --> P2(["200 text/html"])
    P2 --> P3["Browser fetches /static/app.js<br/>from the StaticFiles mount"]
    P3 --> P4{"Visitor clicks the load button?"}
    P4 -->|"No"| P5(["Page idle, output element keeps placeholder text"])
    P4 -->|"Yes"| P6["output text set to Loading..."]
    P6 --> P7["fetch GET /products"]
    P7 --> P8{"response.ok?"}
    P8 -->|"No"| P9(["output text set to<br/>Unable to load products: HTTP status"])
    P8 -->|"Yes"| P10["Body parsed as JSON and stringified into output"]
    P10 --> P11(["Catalog rendered as plain text"])
    N0(["Client sends POST /products"]) --> N1["Validate body as ProductCreate<br/>name 2-120, price greater than 0, stock 0 or more"]
    N1 --> N2{"Contract satisfied?"}
    N2 -->|"No"| N3["422 Unprocessable Entity<br/>no row written"]
    N2 -->|"Yes"| N4["Product built from payload.model_dump"]
    N4 --> N5["INSERT products, then add, commit, refresh"]
    N5 --> N6(["201 product row with generated id"])
    Q0(["Client sends GET /products"]) --> Q1["SELECT products ORDER BY id<br/>no filter, limit or offset"]
    Q1 --> Q2(["200 JSON array of every row"])
```

`GET /products` is the only endpoint the shipped front end calls (`static/app.js`, line 5), and the branch at `app.js` line 6 discards the response body on a non-2xx status, so the visitor sees `Unable to load products: HTTP 500` rather than the server's JSON detail.

#### Detailed Flow: Ordering (F-006, F-007)

```mermaid
flowchart TD
    O0(["Client sends POST /orders<br/>user_id, product_id, quantity 1 or more"]) --> O1{"Contract satisfied?"}
    O1 -->|"No"| O2["422 Unprocessable Entity"]
    O1 -->|"Yes"| O3["SELECT users WHERE id equals user_id"]
    O3 --> O4["SELECT products WHERE id equals product_id"]
    O4 --> O5{"User row exists?"}
    O5 -->|"No"| O6["404 User not found"]
    O5 -->|"Yes"| O7{"Product row exists?"}
    O7 -->|"No"| O8["404 Product not found"]
    O7 -->|"Yes"| O9["total equals round of price times quantity, 2 places"]
    O9 --> O10["INSERT orders<br/>stock is never read or decremented"]
    O10 --> O11["add, commit, refresh"]
    O11 --> O12(["201 order row, total frozen at creation"])
    G0(["Client sends GET /orders/{order_id}"]) --> G1{"order_id parsed as integer?"}
    G1 -->|"No"| G2["422 path validation"]
    G1 -->|"Yes"| G3["SELECT orders WHERE id equals order_id"]
    G3 --> G4{"Row exists?"}
    G4 -->|"No"| G5["404 Order not found"]
    G4 -->|"Yes"| G6(["200 order row<br/>no ownership or identity check"])
```

Both lookups in `create_order` execute before either existence test (`app.py`, lines 51-54), so a request that names an unknown user still performs the product query. The price used for `total` is read from the `products` row at insert time and is never recalculated: an order is a price snapshot, not a live reference. `quantity` has no upper bound in `OrderCreate` (`schemas.py`, line 16), and `stock` participates in no decision, so an order for 1,000 units of a ten-unit product succeeds.

#### Decision Points

| ID | Location | Condition evaluated | Outcome when true / false |
|---|---|---|---|
| DP-01 | `schemas.py` 3-16 via FastAPI | Request body satisfies the Pydantic model | 422 returned to caller / handler runs |
| DP-02 | `app.py` 26 | `User` row already has `payload.email` | 409 "Email already registered" / hash and insert |
| DP-03 | `app.py` 35 | `user` is truthy and `verify_password` returns `True` | 200 with `user_id` / 401 "Invalid credentials" |
| DP-04 | `app.py` 53 | User row exists for `payload.user_id` | continue to DP-05 / 404 "User not found" |
| DP-05 | `app.py` 54 | Product row exists for `payload.product_id` | write the order / 404 "Product not found" |
| DP-06 | `app.py` 63 | Order row exists for `order_id` | 200 with the row / 404 "Order not found" |
| DP-07 | `app.py` 61 (via type hint) | `order_id` is a valid `int` path segment | handler runs / 422 path validation |
| DP-08 | `static/app.js` 4 | Browser `fetch` resolves without throwing | parse and render / jump to catch |
| DP-09 | `static/app.js` 6 | `response.ok` is true | render JSON / throw `HTTP <status>` |
| DP-10 | `app.py` 11 | Schema objects absent from `shop.db` at import | `CREATE TABLE` executed / no-op, existing schema untouched |

DP-10 is the only decision the runtime makes outside a request, and `create_all` only ever creates missing tables — it never alters an existing one, so a changed `models.py` has no effect on an existing `shop.db`.

#### Error Handling Paths

| Status | Trigger | Body shape | Recovery expected of the caller |
|---|---|---|---|
| 422 | Body or path fails Pydantic validation | FastAPI `detail` array naming each field | Correct the payload and resend |
| 401 | Unknown email or wrong password on `POST /login` | `{"detail": "Invalid credentials"}` | Re-submit with valid credentials; nothing is locked or rate-limited |
| 404 | Missing user, product or order row | `{"detail": "<Entity> not found"}` | Create the referenced entity first, then resend |
| 409 | Email already present on `POST /users` | `{"detail": "Email already registered"}` | Log in, or register with another address |
| 500 | Unhandled exception, for example a commit failure or a duplicate-email race between DP-02 and the insert | Framework default error response | Retry manually; see 4.3.2 for the mechanics and the absence of retry logic |
| Network / non-2xx in browser | `fetch` rejects or `response.ok` is false | Text `Unable to load products: <detail>` in the output element | Click the button again; the page holds no other state |

### 4.1.2 Integration Workflows

The application integrates with exactly three counterparties: an HTTP client (browser, curl or the Swagger UI), the SQLite file in the process working directory, and — through the generated documentation pages only — two public CDNs that serve the Swagger UI and ReDoc assets referenced by `fastapi==0.115.12`. No outbound call is made by application code.

#### Data Flow Between Systems

| Source | Destination | Payload | Mechanism |
|---|---|---|---|
| Browser page (`static/app.js` line 5) | `GET /products` on the same origin | No parameters, no credentials | Relative `fetch`, no CORS configuration exists |
| HTTP client or `/docs` UI | `app.py` handlers | JSON bodies matching `UserCreate`, `ProductCreate` or `OrderCreate` | HTTP over the uvicorn listener on port 8000 |
| `app.py` handlers | `shop.db` via `SessionLocal` | ORM `User`, `Product`, `Order` instances | SQL emitted by SQLAlchemy 2.0.38 over `sqlite:///./shop.db` |
| `app.py` responses | Caller | Raw ORM instances for products and orders; explicit dicts for users and login | No `response_model` anywhere, so responses are serialised from the object as-is |
| pytest `TestClient` | `app.py` in the same process | Same JSON bodies as HTTP clients | In-process ASGI call, no socket opened (`tests/test_api.py` line 4, `tests/test_e2e.py` line 5) |

Two asymmetries in that table shape the integration contract. `POST /users` returns a filtered dict `{"id", "name", "email"}` (`app.py`, line 30) while `POST /products`, `POST /orders` and `GET /orders/{order_id}` return the ORM instance itself, so column changes surface directly in those responses. And because no `response_model` is declared for any route, there is no output validation or field filtering beyond what the handlers build.

#### API Interaction Matrix

| Operation | Request model | Success | Failure statuses |
|---|---|---|---|
| `GET /` | none | 200 HTML from `templates/index.html` | 500 if the template is missing |
| `GET /health` | none | 200 `{"status": "ok"}` | none reachable; no dependencies touched |
| `POST /users` | `UserCreate` | 201 `{id, name, email}` | 422, 409 |
| `POST /login` | `UserCreate` | 200 `{message, user_id}` | 422, 401 |
| `GET /products` | none | 200 JSON array | 500 on database error |
| `POST /products` | `ProductCreate` | 201 product row | 422 |
| `POST /orders` | `OrderCreate` | 201 order row | 422, 404 user, 404 product |
| `GET /orders/{order_id}` | path `int` | 200 order row | 422 path, 404 order |

#### Integration Sequence: Catalog Read

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant A as FastAPI app
    participant T as Jinja2Templates
    participant S as StaticFiles mount
    participant D as get_db session
    participant Q as SQLite shop.db
    B->>A: GET /
    A->>T: TemplateResponse index.html with request
    T-->>B: 200 text/html
    B->>S: GET /static/app.js
    S-->>B: 200 application/javascript
    B->>A: GET /products
    A->>D: dependency opens SessionLocal
    D->>Q: SELECT products ORDER BY id
    Q-->>D: all rows
    D-->>A: ORM Product instances
    A-->>B: 200 JSON array
    Note over D,Q: session closed in finally with no commit
```

#### Integration Sequence: Order Placement

```mermaid
sequenceDiagram
    autonumber
    participant C as HTTP client
    participant A as FastAPI handler create_order
    participant V as Pydantic OrderCreate
    participant D as get_db session
    participant Q as SQLite shop.db
    C->>V: POST /orders JSON
    V-->>A: validated payload or 422
    A->>D: session from dependency
    A->>Q: SELECT users WHERE id equals user_id
    A->>Q: SELECT products WHERE id equals product_id
    alt user or product missing
        A-->>C: 404 User not found or Product not found
        Note over D: no add, no commit, session closed
    else both present
        A->>A: total equals round of price times quantity, 2 places
        A->>D: add Order
        A->>D: commit
        D->>Q: INSERT INTO orders
        A->>D: refresh
        D->>Q: SELECT inserted row
        A-->>C: 201 order JSON
    end
```

#### Integration Sequence: Rejected Registration

```mermaid
sequenceDiagram
    autonumber
    participant C as HTTP client
    participant A as FastAPI handler create_user
    participant D as get_db session
    participant Q as SQLite shop.db
    C->>A: POST /users JSON
    A->>Q: SELECT users WHERE email equals payload email
    Q-->>A: existing row
    A-->>C: 409 Email already registered
    Note over A,Q: HTTPException raised before add, commit or hash computation
    D->>D: dependency teardown closes the session
```

The third sequence shows the shape every early exit shares: the `HTTPException` is raised before the handler's `db.add`/`db.commit` pair, so no partial write is possible, and the generator in `database.py` lines 8-13 closes the session in its `finally` block. No rollback call appears anywhere in the codebase; the discard relies on the session being closed with an uncommitted transaction.

#### Event Processing and Batch Sequences

Neither exists in application code. There is no event bus, no queue consumer, no scheduled job, no webhook, no streaming response and no `async def` handler — all eight handlers are synchronous `def` functions, so each occupies a worker thread from the framework's threadpool for its full duration. The closest analogues in the repository are:

- **Import-time schema provisioning** (`app.py`, line 11) — a single `CREATE TABLE` sweep executed once per process start, before the first request, outside any request-scoped transaction.
- **The pytest run** (`README.md`, lines 25-28) — `tests/test_e2e.py` executes the five business steps in order inside one test function, writing real rows into `./shop.db` and isolating repeats only by generating a unique buyer email at line 8. There is no teardown, so each run leaves a user, a product and an order behind.
- **The container build** (`Dockerfile`, lines 1-7) — a sequential `FROM`, `COPY requirements.txt`, `pip install --no-cache-dir`, `COPY . .`, `EXPOSE`, `CMD` chain with no build-time test step.


## 4.2 Flowchart Requirements

### 4.2.1 Modeling Elements, System Boundaries and Timing

Diagram conventions used throughout this section: stadium nodes mark start and end points, rectangles mark process steps executed by application code, diamonds mark decisions the code actually evaluates, cylinders mark the `shop.db` data store, `subgraph` blocks mark system boundaries, `sequenceDiagram` blocks mark integration order, and `stateDiagram-v2` blocks mark persisted state transitions. Every node in this section corresponds to a statement in `app.py`, `schemas.py`, `security.py`, `database.py`, `models.py` or `static/app.js`; no branch is drawn that the code does not evaluate.

#### Start and End Points

| Workflow | Start point | Terminal points |
|---|---|---|
| J-1 Liveness | `GET /health` received | 200 `{"status": "ok"}` — no other outcome is reachable |
| J-2 Catalog read | `GET /` served, page loaded, button clicked | JSON rendered in the output element, or `Unable to load products: <detail>` |
| J-3 Registration | `POST /users` with a valid JSON body | 201 with `id`, `name`, `email`; or 409; or 422 |
| J-4 Login | `POST /login` with a valid JSON body | 200 with `user_id`; or 401; or 422 |
| J-5 Product publication | `POST /products` | 201 with the product row; or 422 |
| J-6 Order placement | `POST /orders` | 201 with the order row; or 404 user; or 404 product; or 422 |
| J-7 Order confirmation | `GET /orders/{order_id}` | 200 with the order row; or 404; or 422 on a non-integer path |
| J-8 Acceptance run | `pytest -v` | Two tests pass, or the first failing assertion aborts with a traceback |

#### Process Steps and Step Counts

| Workflow | Application steps | Persistence steps | Branching steps |
|---|---|---|---|
| J-3 Registration | validate, duplicate lookup, hash, insert, respond (5) | `add`, `commit`, `refresh` (`app.py` line 29) | 2 (DP-01, DP-02) |
| J-4 Login | validate, lookup, verify, respond (4) | none | 2 (DP-01, DP-03) |
| J-5 Product publication | validate, materialise model, insert, respond (4) | `add`, `commit`, `refresh` (line 46) | 1 (DP-01) |
| J-6 Order placement | validate, user lookup, product lookup, price computation, insert, respond (6) | `add`, `commit`, `refresh` (line 57) | 3 (DP-01, DP-04, DP-05) |
| J-7 Order confirmation | path validation, lookup, respond (3) | none | 2 (DP-07, DP-06) |
| J-2 Catalog read | render template, serve script, click, fetch, status check, render (6) | none | 3 (DP-08, DP-09, and the fetch outcome) |

#### Decision Diamonds

The complete decision inventory is DP-01 through DP-10 in section 4.1.1 and DP-11 in 4.3.1. Three properties are worth stating explicitly because they constrain any flowchart drawn from this code:

- No decision compares a quantity against stock, so no "sufficient stock" diamond exists even though `products.stock` is persisted and validated (`models.py` line 16, `schemas.py` line 11).
- No decision inspects a caller identity, so no "authorised?" diamond exists on any read or write path.
- Only one decision is evaluated by the browser (DP-08 and DP-09 in `static/app.js`), and it distinguishes a resolved `fetch` from a thrown error and a 2xx status from a non-2xx status.

#### System Boundaries

| Boundary | Inside | Outside | Crossing mechanism |
|---|---|---|---|
| Browser / server | Rendered page, `app.js`, the click handler | All route handlers | `fetch` on the same origin; no CORS middleware is configured |
| Application / data | Handlers, Pydantic models, `security.py`, the `Session` | `shop.db` file and SQLite itself | SQL emitted by SQLAlchemy through the engine in `database.py` line 4 |
| Process / container | `uvicorn` serving `app:app` on port 8000 | The host, and any container runtime | `EXPOSE 8000` and the bind to `0.0.0.0` in `Dockerfile` lines 6-7 |
| Test / application | `tests/` modules | `app.py` imported in process | `TestClient(app)`, which bypasses the socket and the uvicorn listener entirely |
| Application / third party | Everything above | Swagger UI and ReDoc assets fetched from public CDNs when `/docs` or `/redoc` is opened | Browser-side only; no server-side outbound call exists in the codebase |

#### User Touchpoints

| Touchpoint | Actor | Interaction available |
|---|---|---|
| `GET /` page (`templates/index.html`) | Human visitor | One button, `#load`, and one output region, `#output` |
| `GET /products` via the button | Human visitor | Read-only catalog listing rendered as text |
| `/docs` and `/redoc` | Developer or tester | Full request construction for all eight routes, generated from the handlers and Pydantic models |
| `README.md` run instructions (lines 14-28) | Developer or tester | Clone, install, `uvicorn app:app --reload`, `pytest -v` |
| There is no touchpoint for | — | Registering, logging in, creating a product or placing an order from the shipped page |

#### Error States and Recovery Paths

| Error state | Where it is produced | Recovery path defined in code |
|---|---|---|
| 422 field or path violation | FastAPI validation before the handler | None — the caller must correct and resend |
| 401 invalid credentials | `app.py` line 36 | None — no lockout, no counter, no audit record |
| 404 missing user / product / order | `app.py` lines 53, 54, 63 | None — the caller creates the missing entity and resends |
| 409 duplicate email | `app.py` line 27 | None — the caller logs in or uses another address |
| 500 unhandled exception | Framework default error response | None inside the app; the session is closed by dependency teardown and the request is lost |
| Browser fetch failure | `static/app.js` line 8 | The visitor clicks the button again; no automatic retry exists |
| Database file locked or unavailable | SQLite / SQLAlchemy raising `OperationalError` | None — it surfaces as a 500; `GET /health` still reports `ok` because it never queries the database |

#### Timing and SLA Considerations

No service-level objective, request timeout, rate limit, throughput target or latency budget is declared anywhere in the repository — not in `app.py`, `database.py`, `Dockerfile`, `README.md` or the tests. `README.md` line 34 lists "response-time baselines" only as a target for scanning, which makes the baseline a measurement to be taken rather than a documented commitment. The timing properties that follow from the code are:

| Timing property | Evidence |
|---|---|
| Registration and login each spend one PBKDF2 derivation of 120,000 SHA-256 rounds per call | `security.py` lines 5 and 11; invoked from `app.py` line 28 and line 35 |
| A failed login against an unknown email skips the derivation entirely, because `not user or not verify_password(...)` short-circuits (`app.py` line 35) | Unknown-email responses are measurably faster than wrong-password responses |
| Every read is served from the file with no cache; `GET /products` returns the whole table ordered by id with no limit | `app.py` lines 39-41 |
| One session is opened and closed per request; nothing is pooled at the application level beyond the engine's connection pool | `database.py` lines 8-13 |
| Concurrent writers contend on SQLite's single write lock; the engine passes only `check_same_thread=False`, so pysqlite's default five-second busy timeout applies before a lock waits turn into an `OperationalError` | `database.py` line 4 |
| All eight handlers are synchronous `def` functions, so each occupies one threadpool worker for its whole duration, including the PBKDF2 derivation | `app.py` lines 17, 21, 25, 33, 40, 44, 50, 61 |
| The container starts `uvicorn` with no timeout, worker-count or keep-alive flags, so server defaults apply | `Dockerfile` line 7 |
| `GET /health` performs no I/O and therefore has the shortest and most predictable response of any route | `app.py` lines 20-22 |
| A cold start performs schema provisioning before the first request | `app.py` line 11 |

### 4.2.2 Validation Rules and Authorization Checkpoints

#### Business Rules at Each Step

| ID | Rule as enforced by the code | Enforcement point | Gaps |
|---|---|---|---|
| BR-01 | A customer account is identified by a unique email address | `app.py` line 26 application check plus the `unique=True` index on `users.email` (`models.py` line 8) | The check and the insert are separate statements with no `IntegrityError` handling, so a concurrent duplicate surfaces as a 500 rather than a 409 |
| BR-02 | Passwords are stored only as PBKDF2-HMAC-SHA256 hashes with a per-user 16-byte salt | `security.py` lines 3-6 | The plaintext password travels in the request body over plain HTTP; no transport security is configured |
| BR-03 | Login succeeds only when the supplied password verifies against the stored hash | `app.py` lines 34-36 | No attempt limit, delay or lockout; `name` is mandatory on login although unused |
| BR-04 | A product price must be greater than zero and stock zero or more | `schemas.py` lines 8-11 | No upper bound and no currency or precision rule; money is stored as `Float` (`models.py` lines 15, 24) |
| BR-05 | An order may reference only an existing user and an existing product | `app.py` lines 51-54 | Two lookups then an insert, not one atomic statement; SQLite foreign keys are never enabled (`PRAGMA foreign_keys` appears nowhere) |
| BR-06 | An order's total is computed by the server and is not client-supplied | `app.py` lines 55-56 | `round(price * quantity, 2)` on a `Float`; no tax, discount, currency or rounding policy |
| BR-07 | Order quantity is at least one | `schemas.py` line 16 | No maximum, and stock is never checked or decremented |
| BR-08 | An order remains readable by identifier indefinitely | `app.py` lines 60-64 | No ownership check, no expiry, no cancellation or update path |
| BR-09 | Product listings are returned in ascending identifier order | `app.py` line 41 | No filtering, sorting option, pagination or limit |
| BR-10 | Health reports `ok` whenever the process can serve a request | `app.py` lines 20-22 | It cannot report database health, because it never touches the database |

#### Data Validation Requirements

| Layer | Constraint enforced | Where declared |
|---|---|---|
| Request body | `UserCreate`: `name` 2-80 characters, `email` a valid address, `password` 8-128 characters | `schemas.py` lines 3-6 |
| Request body | `ProductCreate`: `name` 2-120 characters, `price` greater than 0, `stock` 0 or more | `schemas.py` lines 8-11 |
| Request body | `OrderCreate`: `user_id` and `product_id` integers, `quantity` at least 1 | `schemas.py` lines 13-16 |
| Path parameter | `order_id` coerced to `int`; a non-integer path is rejected before the handler | `app.py` line 61 |
| Persistence | `NOT NULL` on every business column; `users.email` unique and indexed | `models.py` lines 4-24 |
| Absent by design | No string normalisation (no trim, no case folding anywhere in the code), no password-complexity rule, no cross-field rule, no response validation (`response_model` is nowhere used), no content-type restriction beyond FastAPI's default | Repository-wide searches return zero matches |

Column widths in `models.py` (`name` 80 and 120, `email` 160, `password_hash` 256) mirror the schema limits in `schemas.py`, which is why a stored value cannot exceed its column through the API. Because SQLite does not enforce `VARCHAR` lengths, that guarantee rests entirely on the Pydantic layer.

Two validation behaviours warrant explicit attention because they are commonly assumed to exist and do not: the duplicate-email rule is enforced case-sensitively and only for the exact string supplied (no case folding exists in the codebase), so `Buyer@Example.com` and `buyer@example.com` are two distinct accounts; and a fresh registration is not marked verified, confirmed or active, because `users` has no such column.

#### Authorization Checkpoints

There are none. The complete authorisation posture of the application is:

- No route declares an authentication dependency; `Depends` appears only as `Depends(get_db)` on the six database-backed routes.
- `POST /login` returns a `user_id` and nothing else — no token, cookie, session identifier or header is produced, and no later request carries any caller identity.
- `POST /orders` accepts any `user_id` in the body, so an order can be created on behalf of any registered user.
- `GET /orders/{order_id}` filters on the primary key only and never compares the caller to `orders.user_id`, so any order is readable by anyone who knows its number.
- `POST /products` and `GET /products` are equally open; there is no admin or role concept anywhere in `models.py`.
- `README.md` line 36 states the position plainly: "Authentication is simplified for test-fixture purposes; do not use this demo for real customer data."

For diagramming purposes this makes every request path a single unauthenticated lane — there is no "is the caller permitted?" diamond to draw on any workflow in section 4.1.

#### Regulatory and Compliance Checks

No regulatory control is implemented. Specifically, and verified by repository-wide search: there is no audit log or event history, no data-retention or deletion path (no `DELETE` route exists), no consent record, no subject-access export, no field-level encryption, no transport encryption, no PII masking in responses, no password-expiry or reuse policy, and no logging of any kind (`logging` and `print` return zero matches in the codebase). The only compliance-relevant artefacts are the PBKDF2 hashing in `security.py` (which keeps plaintext credentials out of storage) and the README warning quoted above, which states that the fixture must not hold real customer data. Any workflow diagram that needs a compliance checkpoint must therefore show it as absent rather than as a step.


## 4.3 Technical Implementation

### 4.3.1 State Management

The application keeps no state in memory between requests. Durable state lives entirely in three SQLite tables, request state lives in one `Session` handed to the handler by `Depends(get_db)`, and the only cross-request artefacts are the rows those handlers commit. Nothing in the codebase holds a module-level cache, a session store, a lock or a counter: the module-level objects in `app.py` are the application instance, the static mount, the template engine and the call to `create_all`.

#### Identity State

```mermaid
stateDiagram-v2
    [*] --> Anonymous
    Anonymous --> Registered: POST /users returns 201
    Anonymous --> Anonymous: 409 duplicate email or 422 invalid body
    Registered --> LoginVerified: POST /login returns 200
    Registered --> Anonymous: POST /login returns 401
    LoginVerified --> Anonymous: response carries only message and user_id
    note right of LoginVerified
        No token, cookie, session identifier
        or server-side session exists, so the
        system has no post-login state to hold.
    end note
```

The `LoginVerified` state is instantaneous: it describes one successful response and never a subsequent request. This is why no workflow in section 4.1 contains an identity check — there is no state for such a check to read.

#### Order Lifecycle

```mermaid
stateDiagram-v2
    [*] --> ValidatedRequest: OrderCreate accepted
    ValidatedRequest --> RejectedUser: user row absent
    ValidatedRequest --> RejectedProduct: product row absent
    ValidatedRequest --> Persisted: total computed, commit, refresh
    RejectedUser --> [*]
    RejectedProduct --> [*]
    Persisted --> Readable: GET /orders with the identifier returns the row
    Readable --> Readable: any later read by the same identifier
    Persisted --> [*]
    note right of Persisted
        orders has no status, currency, line-item
        or timestamp column, so no transition to
        cancelled, paid, shipped or refunded exists.
    end note
```

An order therefore has exactly two durable outcomes — absent or frozen. The `total` written at commit is the only price ever associated with it, and there is no update or delete route for any table.

#### Product and Stock Lifecycle

```mermaid
stateDiagram-v2
    [*] --> ValidatedRequest: ProductCreate accepted
    ValidatedRequest --> Persisted: commit and refresh
    ValidatedRequest --> [*]: 422 invalid body
    Persisted --> Listed: GET /products includes the row
    Listed --> Listed: every later listing
    Persisted --> [*]
    note right of Persisted
        stock is written once at creation and never
        read again, so placing an order does not move
        a product toward a sold-out or reserved state.
    end note
```

`stock` is validated at the boundary (`schemas.py` line 11) and stored (`models.py` line 16), but no code path reads it after insertion: `create_order` computes the total from `price` alone. Empirically, a product created with `stock` 10 still reports 10 after an order for two units.

#### Request-Scoped Session and Transaction Lifecycle

```mermaid
stateDiagram-v2
    [*] --> SessionOpen: get_db yields SessionLocal
    SessionOpen --> Pending: db.add
    Pending --> Committed: db.commit at app.py line 29, 46 or 57
    Committed --> Refreshed: db.refresh
    Pending --> Discarded: HTTPException raised before commit
    SessionOpen --> Discarded: read-only handler returns
    Committed --> Closed: dependency teardown
    Refreshed --> Closed: dependency teardown
    Discarded --> Closed: dependency teardown
    Closed --> [*]
    note right of Discarded
        No rollback call exists in the codebase.
        Closing the session discards the uncommitted
        transaction, and the pooled connection is
        released with an implicit rollback.
    end note
```

DP-11 is the decision that separates `Committed` from `Discarded`: whether the handler reached its `db.commit()` before raising or returning. Because every application-level rejection (409, 401, 404) is raised before the `db.add`/`db.commit` pair, those paths cannot leave a partial row; the only way to reach `Discarded` with pending work is an exception raised by `db.commit` itself, as happens under the duplicate-email race documented below.

#### Data Persistence Points

| Table | Provisioned by | Rows written by | Mutated or deleted by |
|---|---|---|---|
| `users` | `create_all` at `app.py` line 11 | `add`/`commit`/`refresh` at `app.py` line 29 | Nothing — no update or delete route exists |
| `products` | `create_all` at `app.py` line 11 | `app.py` line 46 | Nothing — `stock` is never decremented |
| `orders` | `create_all` at `app.py` line 11 | `app.py` line 57 | Nothing — `total` is frozen at creation |

The database file itself is created by the engine on first connection at the relative path `./shop.db` (`database.py` line 4), which resolves against the process working directory: `/app/shop.db` inside the container from `WORKDIR /app` (`Dockerfile` line 2). The file is git-ignored (`.gitignore`, `shop.db`) and no volume is declared, so container state lives in the writable layer and disappears with the container. Schema provisioning is create-only: `create_all` never alters an existing table, so a changed model against an existing `shop.db` leaves the old columns in place.

#### Caching Requirements

No caching layer exists at any tier, and none is required by the current design.

| Caching mechanism | Present | Evidence |
|---|---|---|
| Application-level object or query cache | No | No cache library in `requirements.txt`; no module-level dictionary or `lru_cache` in any file |
| HTTP cache headers on JSON | No | Observed responses from `/health` and `/products` carry only `content-length`; no `Cache-Control`, `ETag` or `Last-Modified` |
| Cache validators on static assets | Yes, by framework default | `/static/app.js` returns `etag` and `last-modified`, set by Starlette's `StaticFiles` from file metadata |
| Server-side session store | No | `POST /login` returns `user_id` only; no cookie is set |
| Connection reuse | Yes | The single engine built at `database.py` line 4 pools connections across requests |
| Prepared statements or result caching | No | Each handler builds and executes its query per request |

The practical consequence is that every `GET /products` re-reads the whole table in identifier order. `sessionmaker(autocommit=False, autoflush=False)` (`database.py` line 5) additionally means pending changes are not flushed implicitly before a query, so handlers must commit explicitly to persist anything.

#### Transaction Boundaries

| Boundary | Scope | Statements inside | Commit and teardown |
|---|---|---|---|
| Schema provisioning | Process start, before the first request | `Base.metadata.create_all(bind=engine)` against its own connection | Committed as DDL by SQLAlchemy; outside any request transaction |
| Registration | One `POST /users` request | `SELECT` on email, `INSERT` on `users` | `db.commit()` then `db.refresh()` at line 29; session closed in `finally` |
| Product publication | One `POST /products` request | `INSERT` on `products` | Same pattern at line 46 |
| Order placement | One `POST /orders` request | `SELECT` on `users`, `SELECT` on `products`, `INSERT` on `orders` | Same pattern at line 57 |
| Read-only request | One `GET` on a database-backed route | A single `SELECT` | No commit; the transaction is discarded at close |
| Cross-request | None | — | No distributed or multi-request transaction exists |

Three properties follow and matter for any flow analysis:

- **No atomicity between the duplicate check and the insert.** `app.py` line 26 selects, line 29 inserts, and no `IntegrityError` handling exists. Twenty simultaneous registrations for one fresh email against the running application produced one 201, five 409s and fourteen 500s, so the race is reachable in practice, not merely theoretical.
- **No idempotency.** Two identical `POST /orders` calls create two orders; there is no idempotency key, dedupe rule or unique constraint beyond the primary key.
- **No optimistic concurrency control.** No table has a version or timestamp column, and no handler compares a previously read value before writing, so concurrent writes cannot be detected or rejected at the application level. SQLite serialises the writes themselves (`journal_mode` observed as `delete`), and the engine passes only `check_same_thread=False`, leaving pysqlite's default five-second busy timeout in force.

### 4.3.2 Error Handling

#### Error Handling Flowchart

```mermaid
flowchart TD
    Start(["Inbound request"]) --> Route{"Path matches a route<br/>and method is allowed?"}
    Route -->|"Method not allowed"| M405["405 Method Not Allowed"]
    Route -->|"No such path"| NF404["404 Not Found from the framework"]
    Route -->|"Yes"| Val{"Body and path satisfy<br/>the Pydantic model?"}
    Val -->|"No"| V422["422 detail array with loc, msg, ctx"]
    Val -->|"Yes"| Handler["Handler runs with a request-scoped session"]
    Handler --> App{"Application check fails?"}
    App -->|"Duplicate email"| C409["409 Email already registered"]
    App -->|"Bad credentials"| C401["401 Invalid credentials"]
    App -->|"Missing user, product or order"| C404["404 entity not found"]
    App -->|"All checks pass"| Write["add, then commit, then refresh"]
    Write --> Commit{"Commit raises?"}
    Commit -->|"IntegrityError unique email"| E500["500 Internal Server Error<br/>plain text, no handler"]
    Commit -->|"OperationalError lock or IO"| E500
    Commit -->|"No"| OK(["2xx with JSON body"])
    C409 --> Close["Dependency teardown closes the session<br/>no rollback call exists"]
    C401 --> Close
    C404 --> Close
    Close --> Out(["Response returned to caller"])
    V422 --> Out
    E500 --> Out
    OK --> Out
    M405 --> Out
    NF404 --> Out
```

Each error class was observed against the running application: 422 with a `loc`/`msg` detail array, 409 and 404 with a `detail` string, 405 for a method the route does not declare, and the plain-text body `Internal Server Error` for an unhandled exception.

#### Error Taxonomy

| Class | Detection point | Response body shape | Persistence effect |
|---|---|---|---|
| Request validation | FastAPI/Pydantic before the handler | `{"detail": [{"type", "loc", "msg", "input", "ctx"}]}` | None; handler never runs |
| Path validation | Type coercion of `order_id` | Same array with `loc: ["path", "order_id"]` | None |
| Business rejection | `HTTPException` inside the handler | `{"detail": "<message>"}` | None; raised before `add` |
| Duplicate-insert race | SQLAlchemy `IntegrityError` at commit | Plain text `Internal Server Error` | The losing transaction is discarded |
| Storage failure | `OperationalError` (lock, IO, missing file permissions) | Plain text `Internal Server Error` | Undetermined from the response |
| Render failure | Jinja2 raising inside `home()` | Plain text `Internal Server Error` | None |
| Client-side failure | `fetch` rejection or non-2xx | Text `Unable to load products: <detail>` in the page | None |

The application never distinguishes these classes in its own output beyond the status code, because no exception handler is registered: repository-wide searches for `exception_handler` and `add_middleware` return zero matches, so Starlette's default `ServerErrorMiddleware` produces the 500 body.

#### Retry Mechanisms

None exist, at any layer.

| Potential retry point | Implementation | Consequence |
|---|---|---|
| HTTP client | `static/app.js` calls `fetch` once and moves to `catch` | A transient failure needs a manual click |
| Server-side handler | No loop, no `tenacity`, no backoff, no circuit breaker | A failed commit is not re-attempted |
| Database connection | No `pool_pre_ping`, no `connect_args` timeout or retry, no reconnect logic in `database.py` | A lost connection surfaces immediately as a 500 |
| Process supervision | `Dockerfile` declares no `HEALTHCHECK` and no restart policy | Restart behaviour is left to the operator |
| Test suite | No pytest retry plugin in `requirements.txt` | A flaky failure is a failure |

Callers are therefore responsible for every retry. That is safe for reads and for the idempotent-looking `POST /users` only up to a point: a retried registration after a 500 is unpredictable, because the first attempt may have committed.

#### Fallback Processes

| Fallback | Where | Behaviour |
|---|---|---|
| Fail-closed verification | `security.py` lines 13-14 | A malformed or non-string stored hash returns `False`, producing 401 rather than an exception |
| Short-circuit credential check | `app.py` line 35 | `not user or not verify_password(...)` skips the 120,000-round derivation when the email is unknown, making unknown-email failures faster than wrong-password failures |
| Guaranteed session cleanup | `database.py` lines 10-13 | `finally: db.close()` runs on success, on `HTTPException` and on unhandled exceptions alike |
| Independent liveness | `app.py` lines 20-22 | `/health` answers without touching the database, so it stays green while storage is unavailable |
| Degraded read path in the browser | `static/app.js` line 8 | The page prints an error string and keeps its previous content rather than breaking |
| Application-level storage fallback | Absent | No secondary store, no in-memory fallback, no read-through cache; storage failure becomes a 500 |
| Health-driven degradation | Absent | `/health` cannot report storage trouble, so no orchestrator can react to it |

The last two rows are the significant gap: the health endpoint is the only signal an operator has, and it is blind to the dependency that every business route needs.

#### Error Notification Flows

```mermaid
sequenceDiagram
    autonumber
    participant U as Caller or browser
    participant F as FastAPI and Starlette defaults
    participant A as Handler with session
    participant D as SQLite shop.db
    U->>F: request
    F->>F: route and validate
    F->>A: validated call
    A->>D: SELECT and INSERT
    D-->>A: IntegrityError or OperationalError
    A-->>F: unhandled exception propagates
    F-->>U: 500 plain text Internal Server Error
    Note over A,F: No exception handler, no logging call,<br/>no metric and no alert exists in the application
```

Notification reaches the caller only through the HTTP status and body. Inside the application there is no `logging` call, no `print`, no metrics client and no alerting hook — all three searches return zero matches across every tracked file. The only diagnostic record is whatever the ASGI server writes to its own standard output, whose access log reports method, path and status but nothing about the failure's cause, and which the `Dockerfile` neither configures nor redirects.

#### Recovery Procedures

| Failure | Recovery available today |
|---|---|
| 422 validation error | Correct the field named in `detail[].loc` and resend |
| 409 duplicate email | Attempt `POST /login` with the existing credentials, or register a different address |
| 401 invalid credentials | Resend with the correct email and password; there is no reset or unlock path |
| 404 missing entity | Create the user or product first, then resend the order; there is no lookup-by-email route to discover an existing `user_id`, so the caller must have recorded it from the 201 response |
| 500 after a write | Re-read the affected record by identifier (orders only) or retry the login (users); for products there is no lookup-by-name filter, so the caller must list the catalog to see whether the row landed |
| 500 from a duplicate-registration race | The losing transaction left no row; retrying the registration after the winner commits returns 409 |
| Corrupt or unwanted data | Delete `shop.db` and restart the process; `create_all` recreates empty tables. There is no seed, backup, restore or repair tooling |
| Process crash | Restart; committed rows survive in `shop.db`, uncommitted work is lost |

Two recovery limitations are structural rather than incidental. No API exists to enumerate users, read a single product, or discover an order by user, so recovery from a write whose response was lost depends on data the caller already holds. And because there is no delete or update route on any table, a mistaken write — an order with a chaotic `quantity`, a duplicated order from a retried request, a product priced at `0.01` — can only be undone outside the application, by direct database access that the codebase does not provide.


## 4.4 Required Diagrams

### 4.4.1 Diagram Catalog

Every diagram family this section requires is present, and each one is grounded in the handlers, models and browser script rather than in intended behaviour.

| Diagram family | Diagram ID | Located in | What it establishes |
|---|---|---|---|
| High-level system workflow | D-01 | 4.1.1 | The three boundaries (client, application, data) and the three counterparties that reach the application |
| Detailed process flows per core feature | D-02 identity, D-03 catalog, D-04 ordering | 4.1.1 | Per-feature step order, the decisions each handler evaluates, and every error exit |
| Integration sequence diagrams | D-06 catalog read, D-07 order placement, D-08 rejected registration, D-09 error notification | 4.1.2 and 4.3.2 | Cross-boundary call ordering, commit placement and dependency teardown |
| Error handling flowchart | D-05 | 4.3.2 | The complete failure taxonomy from routing through commit failure |
| State transition diagrams | D-10 identity, D-11 order, D-12 product and stock, D-13 session and transaction | 4.3.1 | Persisted states, their reachable transitions and the transaction lifecycle |
| End-to-end swimlane workflow | D-14 | 4.4.2 | The full journey across five actor and system lanes in execution order |

Diagram conventions, uniform across all fourteen diagrams: stadium shapes are start and end points; rectangles are steps the code performs; diamonds are decisions the code evaluates; cylinders are the SQLite data store; `subgraph` blocks are swimlanes or boundaries; labels on edges quote the branch condition the code tests. No diagram shows a queue, worker, cache, retry or identity check, because none exists.

### 4.4.2 End-to-End Swimlane Workflow

D-14 traces the documented journey — catalog read, registration, login, product publication, order placement, order confirmation — across the lanes that actually execute each step: the buyer or API consumer, the browser script, the FastAPI handlers, `security.py`, and the session and SQLite data store. Error responses occupy a sixth lane because every one of them is raised before a commit and leaves no row behind.

```mermaid
flowchart TB
    subgraph BuyerLane["Actor: buyer or API consumer"]
        B1["Open the catalog"]
        B2["Register a buyer"]
        B3["Log in"]
        B4["Publish a product"]
        B5["Place an order"]
        B6["Confirm the order"]
        B9(["Order confirmed"])
    end
    subgraph ClientLane["Actor: browser page static/app.js"]
        C0["Click the load button"]
        C1["fetch GET /products"]
        C2{"response.ok?"}
        C3(["Show Unable to load products message"])
        C4(["Render product JSON as text"])
    end
    subgraph ApiLane["System: FastAPI handlers in app.py"]
        V1["Validate body as UserCreate"]
        V2["Validate body as UserCreate again"]
        V3["Validate body as ProductCreate"]
        V4["Validate body as OrderCreate"]
        A2["create_user: duplicate email check"]
        A3["login: lookup plus verify decision"]
        A4["create_product: build row from payload"]
        A5["create_order: load user then product"]
        A6["get_order: load by identifier"]
    end
    subgraph SecurityLane["Module: security.py"]
        S1["hash_password: 16-byte salt, 120000 rounds"]
        S2["verify_password: compare_digest, fail closed"]
    end
    subgraph DataLane["Data: session per request, then SQLite shop.db"]
        R1["SELECT products ORDER BY id"]
        R2["SELECT users, then SELECT products"]
        R3["SELECT orders by id"]
        W1["add, commit, refresh user"]
        W2["add, commit, refresh product"]
        W3["add, commit, refresh order"]
        T1[("users")]
        T2[("products")]
        T3[("orders")]
    end
    subgraph ErrorLane["Errors raised before any commit"]
        E1["422 detail array"]
        E2["409 Email already registered"]
        E3["401 Invalid credentials"]
        E4["404 entity not found"]
        E5["500 Internal Server Error"]
    end
    B1 --> C0
    C0 --> C1
    C1 --> R1
    R1 --> T2
    T2 --> C2
    C2 -->|"No"| C3
    C2 -->|"Yes"| C4
    C4 --> B2
    B2 --> V1
    V1 --> A2
    A2 --> S1
    S1 --> W1
    W1 --> T1
    T1 --> B3
    B3 --> V2
    V2 --> A3
    A3 --> S2
    S2 --> B4
    B4 --> V3
    V3 --> A4
    A4 --> W2
    W2 --> T2
    T2 --> B5
    B5 --> V4
    V4 --> A5
    A5 --> R2
    R2 --> W3
    W3 --> T3
    T3 --> B6
    B6 --> A6
    A6 --> R3
    R3 --> B9
    V1 --> E1
    V2 --> E1
    V3 --> E1
    V4 --> E1
    A2 --> E2
    A3 --> E3
    A5 --> E4
    A6 --> E4
    W1 --> E5
    W2 --> E5
    W3 --> E5
```

The lane assignment exposes the shape of the system: the buyer lane advances only when a previous request succeeded; the browser lane participates in the catalog read alone, because the shipped page offers no control for the other four requests; the security lane is entered exactly twice, once per credential operation; and the error lane receives an edge from every handler decision, with only the three commit nodes able to reach the 500 response.

### 4.4.3 Decision Point Inventory

| ID | Decision | Condition evaluated | Where it is first shown |
|---|---|---|---|
| DP-01 | Request body valid | Model constraints in `schemas.py` satisfied | 4.1.1 identity flow |
| DP-02 | Email already registered | `db.query(User).filter(User.email == payload.email).first()` truthy | 4.1.1 identity flow |
| DP-03 | Credentials valid | `user` truthy and `verify_password` returns `True` | 4.1.1 identity flow |
| DP-04 | User exists for the order | `db.query(User).filter(User.id == payload.user_id).first()` truthy | 4.1.1 ordering flow |
| DP-05 | Product exists for the order | `db.query(Product).filter(Product.id == payload.product_id).first()` truthy | 4.1.1 ordering flow |
| DP-06 | Order exists | `db.query(Order).filter(Order.id == order_id).first()` truthy | 4.1.1 ordering flow |
| DP-07 | Path segment is an integer | FastAPI coercion of `order_id: int` | 4.1.1 ordering flow |
| DP-08 | Fetch resolved | `await fetch("/products")` did not throw | 4.1.1 catalog flow |
| DP-09 | Response is 2xx | `response.ok` | 4.1.1 catalog flow |
| DP-10 | Schema must be created | Tables absent from `shop.db` at import time | 4.1.1 decision table |
| DP-11 | Transaction committed | Handler reached `db.commit()` before returning or raising | 4.3.1 session lifecycle |

Four decisions that a reader might expect are absent from this inventory because the code never evaluates them: stock sufficiency, caller authorisation, ownership of the requested order, and duplicate-order or idempotency detection.

### 4.4.4 Timing Constraints and Requirement Traceability

| Workflow | Binding timing property in the code | Requirement reference |
|---|---|---|
| J-1 Liveness | No I/O; constant response independent of the database | F-009 (section 2.1), Section 3.6 |
| J-2 Catalog read | Full-table read ordered by id on every request, and no cache validators on the JSON response | F-005, F-010 |
| J-3 Registration | One PBKDF2 derivation of 120,000 rounds plus one `SELECT` and one `INSERT` on the request thread | F-001, F-002, F-008, F-011 |
| J-4 Login | One derivation only when the email exists, so the unknown-email path returns sooner | F-003, F-002 |
| J-5 Product publication | Single `INSERT`; no derivation, no lookup | F-004, F-008 |
| J-6 Order placement | Two `SELECT`s then one `INSERT`, serialised against other writers by SQLite's write lock | F-006, F-011 |
| J-7 Order confirmation | One primary-key `SELECT`; no ownership evaluation | F-007, F-011 |
| Schema provisioning | Executed once per process start, before the first request is served | F-011 |
| Container start | `uvicorn` with default worker, timeout and keep-alive settings on port 8000 | F-012 (section 3.6) |

No numeric latency target, timeout value, concurrency limit or availability objective is declared anywhere in the repository, so no workflow in this section carries a contractual timing constraint. The only quantified timing facts the code fixes are the 120,000 PBKDF2 iterations per credential operation (`security.py` lines 5 and 11) and pysqlite's default five-second busy timeout imposed by the engine configuration at `database.py` line 4. `README.md` line 34 names "response-time baselines" as a scan target, which makes response time an item to be measured by the test effort rather than a documented service level.


## 4.5 References

- `app.py` — the entry point for every workflow in this section: import-time `create_all` (line 11), the eight route handlers (lines 16-64), every decision point (DP-01 through DP-07, DP-10), every `HTTPException` (409, 401, 404, 404, 404) and the three `add`/`commit`/`refresh` transaction boundaries (lines 29, 46, 57).
- `database.py` — the engine on `sqlite:///./shop.db` with `check_same_thread=False` (line 4), the `autocommit=False`/`autoflush=False` session factory (line 5) and the `get_db` generator whose `finally: db.close()` defines request-scoped session teardown (lines 8-13).
- `models.py` — the three tables and their constraints: `users.email` unique and indexed (line 8), `products.stock` (line 16), the two foreign keys and `orders.total` as `Float` (lines 21-24), and the absence of status, timestamp, relationship and cascade columns.
- `schemas.py` — the request contracts that drive every 422 path: `UserCreate` (lines 3-6), `ProductCreate` (lines 8-11) and `OrderCreate` (lines 13-16).
- `security.py` — the PBKDF2-HMAC-SHA256 derivation with a 16-byte salt and 120,000 rounds (lines 3-6) and the fail-closed `verify_password` (lines 8-14) that produces every 401 path.
- `static/app.js` — the browser-side journey: click handler on `#load` (line 1), `fetch("/products")` (line 5), the `response.ok` decision (line 6) and the error message text (line 8).
- `templates/index.html` — the single user touchpoint, with the `#load` button and `#output` region and no Jinja logic.
- `tests/test_e2e.py` — the executable definition of the purchase journey (register, login, create product, order two units, assert `99.98`, retrieve the order).
- `tests/test_api.py` — the health assertion and the 422 product-validation case.
- `README.md` — the documented workflow and scan scope (lines 30-34), the run and test instructions (lines 14-28) and the fixture warning that authentication is simplified and real customer data must not be used (line 36).
- `Dockerfile` — the process boundary: `python:3.12-slim`, `WORKDIR /app`, the pinned install, `EXPOSE 8000` and the `uvicorn` command with no timeout, worker or restart flags (lines 1-7).
- `requirements.txt` — the exact runtime and test pins that fix the framework behaviour described here (`fastapi==0.115.12`, `uvicorn[standard]==0.34.0`, `sqlalchemy==2.0.38`, `pydantic[email]==2.10.6`, `jinja2==3.1.5`, `pytest==8.3.4`, `httpx==0.28.1`).
- `.gitignore` — confirms `shop.db` is untracked and therefore that all persisted workflow state lives outside version control.
- `static/`, `templates/`, `tests/` — the three folders holding the presentation, template and acceptance-test assets referenced throughout; together with the eight root files they are the repository's entire content.
- No external web source was consulted for this section. Behaviour described as observed was executed against the pinned dependency set above on Python 3.12.3: the two test modules plus targeted requests covering 200, 201, 401, 404, 405, 409, 422 and 500 outcomes, a 20-thread concurrent registration probe, and inspection of the generated SQLite schema and pragmas.


# 5. System Architecture

## 5.1 High-Level Architecture

### 5.1.1 System Overview

**Architecture style.** The repository implements a **single-process, layered monolith** with an **embedded relational datastore**. One Python process imports `app.py`, which constructs the FastAPI application object (`app.py:12`), mounts the static asset directory at `/static` (`app.py:13`), configures Jinja2 templating against `templates/` (`app.py:14`), and creates the relational schema as an import-time side effect (`app.py:11`). Every capability in the repository — HTTP interface, HTML page, JSON API, password hashing, persistence, and the test harness — executes inside that one process. There are no internal network hops, no service-to-service calls, no worker tier, no message broker, and no cache tier.

The style follows directly from the stated purpose: `README.md:4` describes the project as a "Compact FastAPI + SQLite sample shop application for repository scanning and test-generation validation… a demo fixture, not production-ready commerce software." The whole runtime surface is five Python modules totalling 131 lines (`app.py` 64, `models.py` 24, `schemas.py` 16, `security.py` 14, `database.py` 13), one four-line HTML template, one nine-line browser script, and a seven-line `Dockerfile`.

**Layers in runtime call order.**

1. **Transport/serving layer** — `uvicorn[standard]==0.34.0` (`requirements.txt:2`) serves ASGI over TCP port 8000, started by `CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]` (`Dockerfile:7`). Certificate termination, reverse proxying and multi-worker supervision are absent from both the Dockerfile and the application.
2. **Routing and dependency-injection layer** — the FastAPI 0.115.12 router dispatches the eight declared operations (`app.py:16`, `20`, `24`, `32`, `39`, `43`, `49`, `60`) and injects a request-scoped `Session` into the six database-backed handlers through `Depends(get_db)`.
3. **Contract validation layer** — Pydantic 2.10.6 models in `schemas.py:3-16` validate and coerce every request body before handler code runs; a violation short-circuits to `422` (asserted by `tests/test_api.py:9-11`).
4. **Application logic layer** — the eight synchronous `def` handlers in `app.py`, executed by Starlette on the anyio threadpool rather than on the event loop, which is why `check_same_thread=False` appears in `database.py:4`.
5. **Security utility layer** — `security.py:3-14`, a stateless pure-function module holding the only cryptography in the codebase: PBKDF2-HMAC-SHA256 with a 16-byte `os.urandom` salt and 120,000 iterations, verification by `hmac.compare_digest`.
6. **Persistence layer** — SQLAlchemy 2.0.38 declarative entities (`models.py:4-24`) bound to a lazily created engine and a `sessionmaker(autocommit=False, autoflush=False)` (`database.py:4-6`), with the session lifecycle owned by the `get_db()` generator (`database.py:8-13`).
7. **Storage layer** — a single SQLite file `./shop.db` resolved against the process working directory (`database.py:4`), which is `/app/shop.db` inside the image.
8. **Presentation layer** — the Jinja2 template `templates/index.html` returned for `GET /` (`app.py:16-18`) and the browser script `static/app.js` served through the static mount.

**Architectural principles observed in code.**

- **One deployable artifact, zero external configuration.** A repository-wide search of every `.py`, `.js`, `.html`, `.txt` and the `Dockerfile` finds no `os.environ`, `getenv`, `dotenv` or `BaseSettings`; database URL, application title, version and port are literals. The same image therefore behaves identically in every environment, and behaviour cannot be retargeted without a code change.
- **Validation at the boundary.** Every accepted input shape is declared once in `schemas.py`; handlers treat payloads as already validated and coerce nothing themselves.
- **Thin write handlers with one uniform step sequence.** Each mutating handler performs `db.add` → `db.commit()` → `db.refresh()` in three adjacent statements (`app.py:29`, `46`, `57`), so the unit of work is exactly one request.
- **Stateless request handling.** Login returns `{"message": "Login successful", "user_id": …}` (`app.py:37`) and sets no cookie, token or session record; the process keeps no per-client state between requests.
- **Deliberate demo simplifications.** No authentication enforcement on any endpoint, no inventory mutation on order creation (verified: `stock` stays at 10 after ordering 2), `Float` for money, no migrations, no logging, no CORS, no response models. These are consequences of the fixture purpose, not oversights hidden in the code.

**System boundaries.**

| Boundary | Inside | Outside |
|---|---|---|
| Process | One `uvicorn` process, one worker, all five modules and the test harness | Any second-service boundary; nothing else is deployed |
| Network | Plain HTTP on `0.0.0.0:8000`; same-origin static and API | TLS termination, reverse proxy, gateway, WAF |
| Data | `./shop.db` SQLite file in the process working directory | Any external database, cache, queue or object store |
| Client | `templates/index.html` plus `static/app.js` in the browser | Third-party front-end frameworks or hosted UI |
| Build | Seven exact pins in `requirements.txt` installed during image build | Runtime package installation, registry-side config |

**Major interfaces.** The published surface is eight HTTP operations plus framework-generated documentation and the static mount: `GET /` (HTML page), `GET /health` (constant JSON, no database access), `POST /users` (`201` / `409` / `422`), `POST /login` (`200` / `401` / `422`), `GET /products` (array of products), `POST /products` (`201` / `422`), `POST /orders` (`201` / `404` / `422`), `GET /orders/{order_id}` (row / `404` / `422`), `/static/*` (asset mount), and `/docs`, `/redoc`, `/openapi.json` served by FastAPI itself. Only `GET /products` is consumed by the bundled UI (`static/app.js:5`); the remaining operations are reachable over HTTP directly or through the generated Swagger UI. Endpoint-level contracts are detailed in 5.2.2.

**Architectural assumptions.**

- Traffic is low-volume and effectively single-writer; the SQLite file and the absence of pooling, retries and timeouts are acceptable only under that assumption.
- The process working directory is writable, because the schema is created on import and the database path is relative.
- The deployment target is one container with no persistent volume; the data file lives and dies with the container.
- Clients are trusted: no endpoint authenticates a caller, and `GET /orders/{order_id}` does not check ownership against the caller.
- Exactly one instance runs at a time; a second instance pointed at the same file would introduce write contention and split data.

### 5.1.2 Core Components

| Component Name | Primary Responsibility | Key Dependencies & Integration Points | Critical Considerations |
|---|---|---|---|
| ASGI Server Runtime | Serve HTTP on port 8000; own process lifecycle | `uvicorn[standard]==0.34.0`; loads the `app:app` object (`Dockerfile:7`) | Single worker and no TLS or proxy config; only default server logging exists |
| HTTP Application & Router (`app.py:12-14`) | Instantiate the app, mount `/static`, configure Jinja2, publish OpenAPI/docs | FastAPI 0.115.12, Starlette 0.46.2, Jinja2 3.1.5; entry point for the server | No middleware, CORS, exception handlers or lifespan hooks; title/version are literals |
| Route Handler Layer (`app.py:16-64`) | Implement the eight operations and their business rules | `schemas.py`, `models.py`, `security.py`, `Depends(get_db)` | No `response_model`, so ORM rows are serialized directly and response schemas are untyped; handlers are sync `def` |
| Request Contract Layer (`schemas.py:3-16`) | Validate and coerce request bodies; produce 422 details | Pydantic 2.10.6 with `email-validator`; invoked by the router | `UserCreate` is reused for `/login`, so `name` is mandatory when logging in |
| Password Security Module (`security.py:3-14`) | Hash and verify passwords | Python stdlib `hashlib`, `hmac`, `os` only | 120,000-iteration PBKDF2 inline; one hash format; no pepper, rotation or rehash path |
| Schema Provisioning & Session Layer (`database.py:4-13`) | Create the engine, session factory and request-scoped session; create tables | SQLAlchemy 2.0.38; called from `app.py:11` and via `Depends` | DDL runs at import; no migrations; `check_same_thread=False`; no rollback path |
| ORM Data Model (`models.py:4-24`) | Map `users`, `products`, `orders` to tables | Declarative base from `database.py:6` | Foreign keys are declared but unenforced (`PRAGMA foreign_keys = 0`); no relationships, timestamps or cascade rules |
| SQLite Datastore (`./shop.db`) | Durable state for users, products and orders | SQLAlchemy engine over the local file | Single-writer contention; rollback journal (`journal_mode = delete`), not WAL; container-local and gitignored |
| Browser UI (`templates/index.html`, `static/app.js`) | Render the product list on demand | `fetch("/products")` against the same origin; `/static` mount | Read-only demo surface; no register, login or checkout path in the UI |
| Verification Harness (`tests/test_api.py`, `tests/test_e2e.py`) | Exercise health, validation and the full purchase workflow in-process | `fastapi.testclient.TestClient`, pytest 8.3.4, httpx 0.28.1 | No fixtures or dependency overrides, so tests read and write the real `./shop.db` |

The interaction model that binds these components — including the static mount and the in-process test path — is diagrammed in 5.2.1, and each component's internals are described in 5.2.2 through 5.2.7.

### 5.1.3 Data Flow Description

**Boot flow.** `app:app` resolution imports `app.py`, which imports `database.py` (`app.py:6`) and therefore constructs the engine and session factory; `models.py` registers the three tables on the declarative base; `app.py:11` then issues `Base.metadata.create_all(bind=engine)`, creating `shop.db` and any missing tables on first import. Only after that does FastAPI build route metadata and begin accepting connections. Import therefore has a durable side effect: starting the process in a fresh directory creates a database file, and starting it in a read-only directory fails before serving.

**Read path (`GET /products`).** The server hands the request to Starlette, FastAPI resolves `Depends(get_db)` and opens a `Session`, the handler issues `db.query(Product).order_by(Product.id).all()` (`app.py:41`), the returned ORM instances are encoded by FastAPI's `jsonable_encoder` — which reads instance attributes and skips SQLAlchemy's `_sa_*` keys — and the rendered array is returned as JSON. `get_db`'s `finally` closes the session. This path is the only one exercised by the bundled UI: `static/app.js:5-8` fetches `/products` on button click, pretty-prints the body into `<pre id="output">`, and replaces the panel with `Unable to load products: <message>` on a non-OK status.

**Registration path (`POST /users`).** JSON arrives, Pydantic validates `UserCreate` (`name` 2–80, `EmailStr`, `password` 8–128), the handler runs an exact-match existence query on `User.email` (`app.py:26`), raises `409` if a row exists, otherwise derives `salt_hex$digest_hex` through `hash_password` (`security.py:3-6`) and inserts `User(name, email, password_hash)` (`app.py:28`). `db.commit()` persists the row, `db.refresh()` loads the generated `id`, and the handler returns an explicitly constructed `{id, name, email}` dictionary (`app.py:30`) — the hash never leaves the process. Because the uniqueness decision is a read followed by a separate insert, concurrent submissions of the same email can pass the check together and one insert fails at the database: a 20-way concurrent probe against one fresh address produced one `201`, twelve `409` responses and seven unhandled `IntegrityError`s, which surface to clients as `500`.

**Login path (`POST /login`).** The body is validated against the same `UserCreate` contract, so `name` is required even though the handler ignores it (`app.py:33`). The handler looks the user up by email and verifies the submitted password against the stored hash with `hmac.compare_digest` (`security.py:12`); a missing user and a wrong password both yield `401 "Invalid credentials"` (`app.py:36`). Success returns `{"message": "Login successful", "user_id": …}` with no credential artifact, so no downstream request is authenticated by this result.

**Order path (`POST /orders`).** The body is validated against `OrderCreate` (`user_id`, `product_id`, `quantity ≥ 1`). The handler loads the referenced user and product by primary key (`app.py:51-52`), raises `404 "User not found"` or `404 "Product not found"`, then writes `Order(user_id, product_id, quantity, total=round(product.price * quantity, 2))` (`app.py:55-56`). No inventory is read or written: `products.stock` is never mutated anywhere, so `stock` is descriptive data only. `GET /orders/{order_id}` later performs a single primary-key lookup and returns the row or `404 "Order not found"` (`app.py:61-63`).

**Presentation path.** `GET /` renders `templates/index.html` through `Jinja2Templates` (`app.py:14`, `18`). The template contains no Jinja placeholders, so the only injected value is the `request` object. `/static` is served by Starlette's static files handler mounted at `app.py:13`.

**Data transformation points.**

| Transformation | Location | Behaviour | Failure mode |
|---|---|---|---|
| JSON body → typed payload | FastAPI + `schemas.py` | Type coercion, `EmailStr` syntax check, `Field` bounds; runs before handler code | `422` with a structured `detail` array; handler never executes |
| Plaintext password → stored hash | `security.py:3-6` | 16-byte random salt, 120,000 PBKDF2-HMAC-SHA256 iterations, `salt_hex$digest_hex` | Malformed stored value returns `False` from `verify_password` rather than raising |
| Validated payload → ORM row | `Product(**payload.model_dump())` (`app.py:45`), explicit kwargs (`app.py:28`, `55-56`) | Contract field names map one-to-one onto column names | A schema/column divergence raises at runtime and yields `500` |
| ORM instance → JSON | FastAPI `jsonable_encoder` | Instance attribute order preserved (`name, price, stock, id` observed for products); `_sa_*` keys dropped | No response model, so the OpenAPI response schema is `{}` and the contract is undocumented |
| Price × quantity → order total | `app.py:56` | Binary floating-point multiplication rounded to two decimals via `round(..., 2)` | `Float` money accumulates representation error; no currency or rounding policy is stored |
| Request → SQL | SQLAlchemy engine | Parameter binding over a single SQLite connection file | `IntegrityError` on the duplicate-email race; no retry or mapping to `409` |

**Key stores and caches.** The only persistent store is `shop.db` holding `users`, `products` and `orders` (`models.py:5`, `12`, `19`). There is no cache, session store, Redis, message queue, object store or search index anywhere in the repository, and the only in-memory state is the module-level engine, declarative base, session factory and Jinja2 environment created at import. The browser retains product JSON solely as text inside the `#output` element. Consequently every read hits SQLite, and repeat reads of the product list are not accelerated by any layer.

### 5.1.4 External Integration Points

| System Name | Integration Type & Direction | Data Exchange Pattern & Format | SLA Requirements |
|---|---|---|---|
| Browser client (same origin) | User-facing UI, inbound | Request/response over HTTP/1.1; HTML for `GET /`, JSON for `GET /products`, `app.js` for behaviour | None declared; the UI replaces content with `Unable to load products: <status>` on failure (`static/app.js:8`) |
| HTTP API consumers (curl, Swagger UI, ReDoc) | Programmatic client, inbound | Request/response; JSON bodies, HTTP status codes, OpenAPI document at `/openapi.json` | None declared; no rate limits, timeouts, quotas or versioning |
| jsDelivr CDN (Swagger UI 5, ReDoc) | Asset delivery, browser outbound | HTTPS `GET` of pre-built JS/CSS bundles referenced by the generated `/docs` and `/redoc` pages | None declared; documentation pages degrade if the CDN is unreachable, while the API itself is unaffected |
| SQLite file `./shop.db` | Embedded datastore, read/write | SQL over a local file with the default rollback journal | None declared; durability is whatever the container filesystem provides |
| Container host / runtime | Deployment substrate | TCP `:8000` published via `EXPOSE 8000` (`Dockerfile:6`) | None declared; no `HEALTHCHECK` in the image, although `GET /health` returns `{"status": "ok"}` for external probes |
| PyPI (image build time) | Supply chain, inbound during build | HTTPS download of the seven exact pins in `requirements.txt` plus transitive wheels (`Dockerfile:4`) | None declared; versions pinned with `==`, but no hashes and no lock file |

**Absent integrations, stated explicitly.** A repository-wide search of every source, data and configuration file finds no third-party SaaS client, payment gateway, email or SMS provider, identity provider, OAuth/JWT library, message broker, object store, monitoring agent or outbound HTTP client in application code. The server makes no network calls at runtime; the only outbound traffic associated with the system is the browser's request for documentation assets from the CDN named above. `httpx==0.28.1` (`requirements.txt:7`) is present solely as the transport used by `TestClient` in the test harness, not as an application dependency.


## 5.2 Component Details

### 5.2.1 Component Interaction Model

All component interactions are in-process function calls or SQL statements; the only network edges are the client-to-server HTTP hop, the browser's fetch of static assets, and the browser's fetch of documentation bundles from a CDN. `uvicorn` holds the single FastAPI application object, the router resolves a session through `Depends(get_db)` before invoking any handler, and only the persistence component touches `shop.db`.

```mermaid
flowchart TD
    Browser["Browser<br/>templates/index.html + static/app.js"]
    Client["HTTP client<br/>curl / Swagger UI"]
    Uvicorn["uvicorn 0.34.0<br/>single worker, 0.0.0.0:8000"]
    App["FastAPI app object<br/>app.py:12-14"]
    Docs["Generated docs<br/>/docs, /redoc, /openapi.json"]
    Tpl["GET / template response<br/>templates/index.html"]
    Static["StaticFiles mount<br/>/static"]
    Router["Eight route handlers<br/>app.py:16-64"]
    Schemas["Pydantic contracts<br/>schemas.py:3-16"]
    Security["security.py<br/>PBKDF2 hash / verify"]
    Session["get_db session<br/>database.py:8-13"]
    Orm["ORM entities<br/>models.py:4-24"]
    Sqlite[("shop.db<br/>SQLite file")]
    Tests["tests/ pytest + TestClient"]

    Browser -->|"GET / and GET /static/app.js"| Uvicorn
    Client -->|"JSON request"| Uvicorn
    Uvicorn --> App
    App --> Docs
    App --> Tpl
    App --> Static
    App --> Router
    Router -->|"raw body"| Schemas
    Router -->|"plaintext or stored hash"| Security
    Router -->|"dependency resolution"| Session
    Session --> Orm
    Orm -->|"SELECT / INSERT / COMMIT"| Sqlite
    Security -->|"salt_hex$digest_hex"| Router
    Tests -.->|"in-process ASGI calls"| App
    Static -.->|"script fetched by browser"| Browser
```

The dotted edges mark the two paths that never traverse a socket within the repository: the test harness drives the ASGI application directly, and the static script is fetched by the browser that already loaded the HTML page.

### 5.2.2 HTTP Application and Routing Component

| Aspect | Detail |
|---|---|
| Purpose and responsibilities | Build the application object, mount static assets, configure Jinja2, publish generated documentation, dispatch the eight operations, inject the request-scoped session, and trigger schema creation at import (`app.py:11-14`) |
| Technologies and frameworks | FastAPI 0.115.12 over Starlette 0.46.2; Jinja2 3.1.5 for templates; uvicorn 0.34.0 as the ASGI server; all handlers declared as synchronous `def` |
| Key interfaces | The eight HTTP operations listed below, plus `/static/*`, `/docs`, `/docs/oauth2-redirect`, `/redoc` and `/openapi.json` that the framework adds automatically |
| Data persistence requirements | None of its own; it owns the import-time call that provisions the schema on the engine from `database.py` |
| Scaling considerations | One process and one worker; synchronous handlers run on the anyio worker threadpool, so concurrency is bounded by that thread limit rather than by the event loop, and each concurrent request may hold its own SQLite connection |

| Operation | Request contract and behaviour | Success | Failures |
|---|---|---|---|
| `GET /` | Renders `index.html` with the `request` object only (`app.py:16-18`) | `200` HTML | `500` if the template is missing (verified: plain-text `Internal Server Error`) |
| `GET /health` | Constant `{"status": "ok"}`; no database or template access (`app.py:20-22`) | `200` JSON | None |
| `POST /users` | `UserCreate`; duplicate-email pre-check, PBKDF2 hash, insert, return `{id, name, email}` (`app.py:24-30`) | `201` | `409` duplicate email, `422` invalid body, `500` on the duplicate race |
| `POST /login` | `UserCreate`; lookup by email and verify hash, return `{message, user_id}` (`app.py:32-37`) | `200` | `401` bad email or password, `422` invalid body (including a missing `name`) |
| `GET /products` | `db.query(Product).order_by(Product.id).all()`; no pagination or filtering (`app.py:39-41`) | `200` array | None |
| `POST /products` | `ProductCreate`; `Product(**payload.model_dump())`, insert, return row (`app.py:43-47`) | `201` | `422` invalid body |
| `POST /orders` | `OrderCreate`; resolve user and product, compute `total`, insert, return row (`app.py:49-58`) | `201` | `404` unknown user or product, `422` invalid body |
| `GET /orders/{order_id}` | Primary-key lookup of the order, no caller check (`app.py:60-64`) | `200` | `404` unknown order, `422` non-integer path segment |

Because no handler declares a `response_model`, ORM instances are returned directly and the generated OpenAPI document contains an empty schema (`{}`) for every success body; only the request contracts appear under `components.schemas`. Unmatched paths return `404 {"detail": "Not Found"}` and a known path with an unsupported method returns `405`, both from framework defaults.

### 5.2.3 Request Validation Component

| Aspect | Detail |
|---|---|
| Purpose and responsibilities | Declare the accepted request shapes, enforce field constraints and types, and produce the `422` detail that the router returns before handler code runs (`schemas.py:3-16`) |
| Technologies and frameworks | Pydantic 2.10.6 with the `email-validator` extra; `EmailStr` performs a syntax check without deliverability lookups, so validation issues no network calls |
| Key interfaces | Three models used as handler parameter types: `UserCreate`, `ProductCreate`, `OrderCreate` |
| Data persistence requirements | None; contracts are transient |
| Scaling considerations | Validation cost is negligible relative to password hashing; the component is pure and stateless, so it adds no shared state per request |

| Model | Fields and constraints | Consumed by |
|---|---|---|
| `UserCreate` | `name` 2–80 chars, `email` `EmailStr`, `password` 8–128 chars | `POST /users` (all fields used); `POST /login` (only `email` and `password` used, yet `name` is still mandatory — a missing `name` returns `422`) |
| `ProductCreate` | `name` 2–120 chars, `price` > 0, `stock` ≥ 0 | `POST /products` |
| `OrderCreate` | `user_id` integer, `product_id` integer, `quantity` ≥ 1 | `POST /orders` |

Validation failures surface as FastAPI's default body: a `detail` array whose entries carry `loc`, `msg` and `type` (for example `loc: ["body", "name"]` for a missing login name, or `greater_than` for a negative price). The suite pins one of these behaviours at `tests/test_api.py:9-11`.

### 5.2.4 Password Security Component

| Aspect | Detail |
|---|---|
| Purpose and responsibilities | Derive a salted password hash at registration and verify a submitted password at login without ever exposing stored material (`security.py:3-14`) |
| Technologies and frameworks | Python standard library only: `hashlib.pbkdf2_hmac("sha256", …)`, `os.urandom(16)`, `hmac.compare_digest` |
| Key interfaces | `hash_password(password: str) -> str` returning `salt_hex + "$" + digest_hex`; `verify_password(password: str, stored: str) -> bool` splitting on the first `$`, re-deriving with the stored salt and comparing in constant time |
| Data persistence requirements | The result is stored in `users.password_hash` (`String(256)`); the encoded value is 97 characters (observed), so the column is sufficient; the hash is written at `app.py:28`, read only at `app.py:35`, and never placed in a response |
| Scaling considerations | Each hash and each verification costs roughly 20 ms of CPU (measured median 19.6 ms for both operations), which dominates the cost of registration and login; it is deliberately CPU-bound work executed on the threadpool, so sustained login volume would saturate CPU long before SQLite becomes the bottleneck |

`verify_password` is the only defensive code in the application: a stored value that cannot be split or hex-decoded returns `False` instead of raising, so a malformed row degrades to `401` rather than `500`. There is no algorithm identifier, iteration count or version stored alongside the digest, so no rehashing-on-login upgrade path exists, and no pepper or rate limiting is present.

### 5.2.5 Persistence and Data Model Component

| Aspect | Detail |
|---|---|
| Purpose and responsibilities | Own the engine and session factory, provide one session per request, create tables at import, and map the three entities to tables (`database.py:4-13`, `models.py:4-24`, `app.py:11`) |
| Technologies and frameworks | SQLAlchemy 2.0.38 (`create_engine`, `sessionmaker`, `declarative_base`); SQLite via Python's built-in driver |
| Key interfaces | `engine`, `SessionLocal`, `Base`, and the `get_db()` generator that yields a `Session` and closes it in `finally`; handlers receive it through `Depends(get_db)` |
| Data persistence requirements | A single file `sqlite:///./shop.db` relative to the process working directory; `connect_args={"check_same_thread": False}`; `autocommit=False`, `autoflush=False`; journal mode `delete` (verified), i.e. rollback journal rather than WAL |
| Scaling considerations | SQLite permits one writer at a time; a 20-way concurrent write probe produced `201: 1`, `409: 12` and seven unhandled `IntegrityError`s, showing both the app-level race and writer serialization; read scaling is bounded by one file and one process, and horizontal scaling would require replacing the engine URL and adding migrations |

| Table | Columns | Constraints observed |
|---|---|---|
| `users` | `id`, `name` `String(80)`, `email` `String(160)`, `password_hash` `String(256)` | `id` primary key with index; `email` unique with index and `NOT NULL`; others `NOT NULL` |
| `products` | `id`, `name` `String(120)`, `price` `Float`, `stock` `Integer` | `id` primary key with index; `stock` default `0`; all `NOT NULL` |
| `orders` | `id`, `user_id`, `product_id`, `quantity`, `total` `Float` | `user_id` and `product_id` carry `FOREIGN KEY` clauses to `users.id` and `products.id`; no cascade or `ondelete` |

Foreign keys are declared in the DDL but not enforced: a direct connection reports `PRAGMA foreign_keys = 0`, and the application never enables the pragma, so orphaned `orders` rows are possible. There are no ORM `relationship()` declarations, so the handler composing an order performs its lookups explicitly and no eager/lazy loading strategy exists. No timestamps or audit columns are defined, so row age cannot be determined from data. Schema evolution is manual: there is no migration tool in the repository and startup only issues `create_all`, which creates missing tables but never alters existing ones.

### 5.2.6 Presentation Component

| Aspect | Detail |
|---|---|
| Purpose and responsibilities | Provide a minimal browser surface that lists products and a scripted behaviour for loading them (`templates/index.html`, `static/app.js`) |
| Technologies and frameworks | One Jinja2 template served through `Jinja2Templates` (`app.py:14`); plain HTML5 and one inline-free JavaScript file; no CSS framework, bundler, or front-end package manifest |
| Key interfaces | `GET /` for the page and `GET /static/app.js` for behaviour; the script issues `fetch("/products")` and writes the pretty-printed JSON into `#output`, replacing content with `Unable to load products: <status>` on failure |
| Data persistence requirements | None; nothing is stored client-side — no cookie, local storage or session storage is used |
| Scaling considerations | Static assets are served by the application process itself, so asset traffic consumes the same capacity as API traffic; there is no CDN or cache header configuration for `/static` |

The template contains no Jinja placeholders, so the render step injects only the `request` object. The UI exposes a single read operation: registration, login, product creation, order placement and order retrieval have no browser path and are reachable only over HTTP or through the generated Swagger UI.

### 5.2.7 Verification Harness Component

| Aspect | Detail |
|---|---|
| Purpose and responsibilities | Verify the health endpoint, one validation rule and the complete purchase journey in-process (`tests/test_api.py`, `tests/test_e2e.py`) |
| Technologies and frameworks | pytest 8.3.4 with `fastapi.testclient.TestClient`, which uses `httpx` 0.28.1 as its transport; both are pinned in `requirements.txt` alongside runtime packages |
| Key interfaces | Module-level `client = TestClient(app)` in each file; calls to the same eight operations a network client would use |
| Data persistence requirements | No fixtures, no dependency overrides and no teardown: the suite uses the real engine, so running it creates or mutates `./shop.db`; isolation comes only from unique `uuid4`-derived email addresses |
| Scaling considerations | Sequential by default and fast (three tests in 0.42 s on the pinned stack); because it shares the production database file, parallel execution would reintroduce the duplicate-email race and data accumulation |

| Test | Coverage | Assertion |
|---|---|---|
| `test_health` | `GET /health` | Body equals `{"status": "ok"}` |
| `test_product_validation` | `POST /products` with `price: -1` | Status `422`, handler never runs |
| `test_customer_purchase_workflow` | Register → login → create product → create order → fetch order | `201`/`200`/`201`/`201`/`200` and `total == 99.98` for `49.99 × 2` |

### 5.2.8 State Transition Diagrams

Entity lifecycle is the only state the system models; there is no session state to transition, because login issues no credential artifact. Account transitions:

```mermaid
stateDiagram-v2
    [*] --> Absent
    Absent --> Registered: POST /users 201, hash stored
    Absent --> DuplicateRejected: email already present, 409
    Absent --> InvalidPayload: contract violation, 422
    Registered --> Verified: POST /login 200, hash matches
    Registered --> LoginRejected: POST /login 401, hash mismatch
    Verified --> Verified: no token, cookie or session is issued
    DuplicateRejected --> [*]
    InvalidPayload --> [*]
    LoginRejected --> [*]
```

Order transitions, including the two reference lookups that precede the insert:

```mermaid
stateDiagram-v2
    [*] --> Received: POST /orders
    Received --> InvalidPayload: OrderCreate violation, 422
    Received --> UserMissing: user_id absent from users, 404
    Received --> ProductMissing: product_id absent from products, 404
    Received --> Inserted: both references resolved
    Inserted --> Committed: db.commit()
    Committed --> Retrievable: db.refresh() supplies the id
    Retrievable --> Fetched: GET /orders/id 200
    Fetched --> [*]
    InvalidPayload --> [*]
    UserMissing --> [*]
    ProductMissing --> [*]
```

No transition touches `products.stock`: the inventory column is never read or written during ordering, so `Received → Inserted` changes exactly one table.

### 5.2.9 Sequence Diagrams for Key Flows

Registration, showing dependency resolution, validation, the duplicate check and the hashing step:

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant R as FastAPI router
    participant V as UserCreate
    participant D as get_db session
    participant H as PBKDF2 security.py
    participant S as SQLite shop.db

    C->>R: POST /users {name, email, password}
    R->>D: resolve Depends(get_db)
    D-->>R: Session
    R->>V: validate body
    alt invalid payload
        V-->>C: 422 detail
    else valid
        R->>S: SELECT users WHERE email = ?
        alt email exists
            R-->>C: 409 Email already registered
        else email free
            R->>H: hash_password(password)
            H-->>R: salt_hex$digest_hex
            R->>S: INSERT users + COMMIT
            S-->>R: row with generated id
            R-->>C: 201 {id, name, email}
        end
    end
    R->>D: session closed in finally
```

Order placement, showing both lookups before the insert and the absence of an inventory step:

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant R as create_order handler
    participant S as SQLite shop.db

    C->>R: POST /orders {user_id, product_id, quantity}
    R->>S: SELECT users WHERE id = user_id
    R->>S: SELECT products WHERE id = product_id
    alt user missing
        R-->>C: 404 User not found
    else product missing
        R-->>C: 404 Product not found
    else both found
        R->>R: total = round(price * quantity, 2)
        R->>S: INSERT orders + COMMIT
        S-->>R: row with generated id
        R-->>C: 201 {id, user_id, product_id, quantity, total}
    end
```

Both diagrams omit the body-validation step's session closing order, which the code makes incidental: `get_db` closes whatever session it opened regardless of outcome, and no handler issues a rollback.


## 5.3 Technical Decisions

### 5.3.1 Decision Summary

The table records every architectural decision that the code actually embodies, with the evidence that fixes it and the consequence a maintainer inherits. None of these decisions is recorded in the repository itself; each is reconstructed from the implementation.

| ID | Decision | Rationale evidenced by the code | Consequence accepted |
|---|---|---|---|
| ADR-001 | One deployable unit: a single FastAPI process containing UI, API, security and persistence | `README.md:4` frames the project as a scanning/test-generation fixture; the whole surface fits five small modules plus one `Dockerfile` | No independent scaling, fault isolation or partial deployment; one crash stops API and UI together |
| ADR-002 | Contract-first request validation through Pydantic models | A single declaration in `schemas.py:3-16` yields coercion, `422` details and OpenAPI request schemas | No `response_model` anywhere, so success bodies are untyped in `/openapi.json` and the response contract is undocumented |
| ADR-003 | Synchronous `def` handlers over blocking SQLAlchemy | Zero `async def` in the codebase; every database call is blocking, so plain functions keep the code uniform | Concurrency is bounded by the anyio threadpool, not the event loop; no async driver path exists |
| ADR-004 | A SQLite file as the only datastore | `database.py:4` hard-codes `sqlite:///./shop.db`; `README.md:36` states the file is created at runtime | Single writer; FK pragma off; data bound to the container filesystem |
| ADR-005 | Schema provisioned by `create_all` at import, with no migrations | `app.py:11` runs `Base.metadata.create_all(bind=engine)`; no migration tooling exists | Importing the app has a durable side effect; existing tables are never altered; startup fails on a read-only working directory |
| ADR-006 | One session per request, created and closed by a generator dependency | `database.py:8-13` yields a `SessionLocal` and closes it in `finally`; six handlers use `Depends(get_db)` | No explicit transaction block, no `rollback()`, no mapping of `IntegrityError` to a domain error |
| ADR-007 | Password hashing with PBKDF2-HMAC-SHA256, 120,000 iterations, per-password random salt, stdlib only | `security.py:3-6`; the only third-party crypto-free option that satisfies the README's "PBKDF2 password hashing" feature | ~20 ms CPU per hash or verify; no algorithm identifier, iteration record, pepper or rehash-on-login path |
| ADR-008 | Login verifies credentials but issues no credential artifact | `app.py:37` returns only `{message, user_id}`; no cookie, token or session exists anywhere | The system has no authenticated surface and no authorization rules; every endpoint is public |
| ADR-009 | No configuration layer: literals for database URL, title, version and port | No `os.environ`, `getenv`, `dotenv` or `BaseSettings` in any file | Behaviour cannot be retargeted without editing code; secrets cannot be injected at deploy time |
| ADR-010 | No cache tier of any kind | No Redis, in-memory cache, HTTP cache-control or session store appears in any file | Every read reaches SQLite; the product list is re-queried on each request |
| ADR-011 | Monetary values stored and computed as binary floating point | `models.py:15`, `models.py:24` use `Float`; `app.py:56` applies `round(price * quantity, 2)` | Representation error can accumulate; no currency column, no integer-minor-unit convention |
| ADR-012 | Single-container packaging with no orchestration manifests | `Dockerfile:1-7` only installs requirements and runs one uvicorn process | No `HEALTHCHECK`, no volume, no non-root user, no replica or resource configuration |

### 5.3.2 Architecture Style Decisions

The chosen style is a layered monolith because the fixture's purpose is behavioural coverage of a small API surface, not operational scale. Layering is explicit at the module level — `schemas.py` (contracts), `app.py` (routing and logic), `security.py` (hashing), `models.py` (mapping), `database.py` (engine and session) — with imports flowing one way; `models.py` imports `database.py`, and `app.py` imports all four. The one layering deviation is that business logic lives in the router module rather than a service layer: `app.py` performs the duplicate-email check, the order-total computation and the reference lookups inline.

| Chosen approach | Alternative not taken | Why the alternative is absent here | Cost of the choice made |
|---|---|---|---|
| Single process, single worker (`Dockerfile:7`) | Multiple uvicorn workers or a process manager | SQLite write contention and import-time DDL make extra workers counterproductive | No CPU parallelism for the ~20 ms hashing work; one long request competes with all others |
| Module-level layering inside one package | Service/repository package structure | Only eight operations exist; a service layer would add indirection without reuse | Handlers mix routing, validation assumptions and persistence, so unit-testing logic requires the HTTP layer |
| Synchronous handlers on the threadpool | `async def` handlers with an async database driver | SQLAlchemy's sync API and the SQLite driver are blocking; async would add a driver dependency | Threadpool saturation under load; thread-per-request memory cost |
| Front-end served by the application | Separate static site or CDN-hosted bundle | The UI is four lines of HTML and nine lines of JavaScript | Static asset traffic consumes API capacity and shares its failure domain |

### 5.3.3 Communication Pattern Decisions

All communication is **synchronous request/response over HTTP with JSON bodies**, and every internal boundary is an ordinary Python call. There are no events, queues, webhooks, background tasks, retries or timeouts anywhere in the repository, so a client's request is the complete unit of work: the response is emitted only after the database commit returns.

| Pattern | How it is realised | Consequence |
|---|---|---|
| Client–server request/response | Starlette routing over uvicorn; `GET`/`POST` only — no `PUT`, `PATCH` or `DELETE` handler exists | No partial-update or delete semantics; unsupported methods return framework `405` |
| In-process dependency injection | `Depends(get_db)` on the six database-backed handlers | Session lifecycle is declarative, but the only injection seam is the database session |
| Direct ORM access from handlers | `db.query(...)` calls in `app.py:26`, `34`, `41`, `51-52`, `62` | No repository abstraction; a storage change touches every handler |
| No inter-service messaging | No broker client, no `BackgroundTasks`, no scheduler, no `on_event`/lifespan hook | Side effects are limited to what a single request can complete synchronously |

The one asymmetry worth noting is that the browser and API clients speak the same protocol but not the same volume of it: the bundled UI calls only `GET /products`, while register, login, product creation and order placement are exercised by tests and external clients only.

### 5.3.4 Data Storage Decisions

SQLite was chosen for zero operational cost: no server to run, no credentials, and a database file that materialises on first import. SQLAlchemy supplies the mapping and dialect independence, which is the practical escape hatch — `database.py:4` is the only place the URL appears, so a move to a client/server database is a one-line change plus migrations. Table design is minimal and denormalised by intent: three tables, integer surrogate keys, no relationships, no timestamps, no soft deletes.

| Decision | Evidence | Trade-off |
|---|---|---|
| Embedded SQLite file resolved against the process working directory | `database.py:4`; `.gitignore:5` excludes `shop.db` | Data is container-local and lost when the container is replaced; a relative path makes the location depend on how the process is started |
| Rollback journal, default isolation, no WAL | `PRAGMA journal_mode` returns `delete` on the created file; no pragma statements in code | Readers and the single writer contend; no concurrent-writer throughput |
| Foreign keys declared but not enforced | `FOREIGN KEY` clauses present in the `orders` DDL; `PRAGMA foreign_keys` returns `0` | Orphaned orders are possible; referential integrity depends on the handler's two lookups |
| Uniqueness enforced at both application and database level | Pre-check at `app.py:26`; `UNIQUE` index on `users.email` | Correct in the sequential case; under concurrency the pre-check races and the database raises an unhandled `IntegrityError` |
| Schema created, never evolved | `app.py:11`; no Alembic or SQL scripts in the repository | Adding a column requires deleting the file or manual DDL; existing deployments cannot be migrated |
| Flat scalar types for money | `Float` in `models.py:15`, `models.py:24`; `round(..., 2)` at `app.py:56` | Simplicity versus exactness: accumulated rounding error is possible and no currency is recorded |

### 5.3.5 Caching Strategy

The system has **no caching layer**, and that is a deliberate consequence of the fixture's shape rather than an omission. Measured against the pinned stack, a product read costs about 1.4 ms end-to-end and a health check about 1.0 ms, so a cache would add invalidation complexity for a saving smaller than the noise of a network hop. There is also no session or token cache to manage, because login issues no credential, and no second-level ORM cache, because `SessionLocal` is created with default caching per session and every session is discarded at request end.

| Caching concern | Current behaviour | Implication |
|---|---|---|
| Application data cache | None; `app.py:41` queries products on every request | Reads always reflect committed state; no staleness or invalidation logic to reason about |
| HTTP caching | No `Cache-Control`, `ETag` or conditional-request handling, including for `/static` | Browsers and intermediaries must refetch; asset traffic repeats |
| Session/credential cache | Not applicable — no server-side session exists | No cache to invalidate on logout or password change |
| Query/identity map | Per-request session only, closed in `get_db`'s `finally` | No cross-request identity reuse; no stale-object risk |

If the system grew, the first justified cache would be the product list, invalidated on `POST /products`; the second would be HTTP caching of `/static`, which requires no application logic at all.

### 5.3.6 Security Mechanism Decisions

Security is confined to password storage. The selection of PBKDF2-HMAC-SHA256 with a per-password 16-byte salt and 120,000 iterations is a defensible password-storage choice, implemented entirely with the standard library so that no crypto package enters the dependency set. Verification uses `hmac.compare_digest` (`security.py:12`), avoiding a timing side channel in comparison, and the hash format is a single `$`-delimited pair with no algorithm or cost metadata.

| Mechanism | Implementation | Assessment against the system's own goals |
|---|---|---|
| Password storage | Salted PBKDF2-HMAC-SHA256, 120,000 iterations, 97-character encoded value in `String(256)` | Adequate for a fixture; the absent algorithm identifier blocks future parameter upgrades without a data migration |
| Password verification | Constant-time digest comparison; malformed stored values return `False` | Fails closed and never raises, so bad rows produce `401` rather than `500` |
| Credential transport | Plaintext password in a JSON body over unencrypted HTTP; no TLS termination in the image | Acceptable only on a trusted local network; the README explicitly warns against real customer data |
| Authentication enforcement | None — no dependency, middleware or token check on any route | Every operation is anonymous, including product creation and order retrieval |
| Authorization | None — `GET /orders/{order_id}` returns any order to any caller | Order data is enumerable by sequential identifier |
| Abuse resistance | None — no rate limiting, lockout, CAPTCHA or request size limit | Login and hashing endpoints can be hammered; each attempt costs ~20 ms of server CPU |
| Secret management | None — no secrets exist to manage, since there is no signing key, API key or external credential | Cannot be misconfigured, but also cannot be rotated |

The single security regression the code does avoid is hash disclosure: `password_hash` is written at `app.py:28` and read at `app.py:35` only, and `POST /users` returns an explicitly constructed dictionary rather than the ORM row, so the digest never reaches a response body.

### 5.3.7 Request-Handling Decision Tree

The tree mirrors the order in which gates are applied: framework routing, dependency resolution, body validation, handler preconditions, and the single persistence failure mode that is not mapped to a domain response.

```mermaid
flowchart TD
    Req["Incoming HTTP request"] --> Match{"Path and method match a route?"}
    Match -->|"no such path"| NotFound["404 Not Found<br/>framework default"]
    Match -->|"path, unsupported method"| NotAllowed["405 Method Not Allowed<br/>framework default"]
    Match -->|"matched"| NeedsDb{"Handler declares Depends(get_db)?"}
    NeedsDb -->|"no: GET / and GET /health"| Simple["Handler executes immediately"]
    NeedsDb -->|"yes"| Session["SessionLocal opened for the request"]
    Session --> Valid{"Body satisfies the Pydantic contract?"}
    Valid -->|"no"| Unprocessable["422 detail array<br/>handler never runs"]
    Valid -->|"yes"| Handler["Handler business logic"]
    Simple --> Ok["2xx JSON or HTML response"]
    Handler --> Precondition{"Domain precondition satisfied?"}
    Precondition -->|"email already stored"| Conflict["409 Email already registered"]
    Precondition -->|"email unknown or hash mismatch"| Unauthorized["401 Invalid credentials"]
    Precondition -->|"referenced row absent"| MissingRow["404 User, Product or Order not found"]
    Precondition -->|"yes"| Write{"Commit succeeds?"}
    Write -->|"IntegrityError from the duplicate race"| ServerError["500 Internal Server Error<br/>plain text, no rollback call"]
    Write -->|"yes"| Ok
```


## 5.4 Cross-Cutting Concerns

### 5.4.1 Monitoring and Observability

Operational visibility rests on a single constant-response endpoint. `GET /health` (`app.py:20-22`) returns `{"status": "ok"}` without touching the database, the templates or the filesystem, so it reports process liveness only: a healthy response coexists with an unwritable database, a missing table or a saturated writer. The `Dockerfile` declares no `HEALTHCHECK` (`Dockerfile:1-7`), so nothing in the packaged system probes the endpoint unless an external orchestrator is configured to do so, and no orchestrator manifest exists in the repository.

| Signal | Available in the repository | Gap |
|---|---|---|
| Liveness | `GET /health` returning a constant body | No readiness distinction; a DB failure is invisible to the probe |
| Metrics | None — no Prometheus client, counters, timers or metrics middleware | Request rates, error rates, latency and hashing cost are unmeasured |
| Dependency health | None — the health handler issues no query | Database availability and file writability are never surfaced |
| Alerting/tracing | None — no APM agent, OpenTelemetry, Sentry or webhook | Failures are discovered only by a client receiving an error |

Because there is no configuration layer (no environment variables are read anywhere), even a deployment-time toggle for metrics or probes would require a code change.

### 5.4.2 Logging and Tracing

The application contains **no logging of its own**: no `logging` import, no `logger`, no `print`, and therefore no record of which user registered, which order was created, or which handler raised. All output comes from uvicorn's default configuration — startup lines, one access line per request, and a traceback for unhandled exceptions, all on standard streams.

| Concern | Current behaviour | Consequence |
|---|---|---|
| Request logging | uvicorn default access log: method, path, status, client address | Traffic is visible, but with no correlation to application events |
| Application events | None — no log statements in `app.py`, `security.py`, `database.py`, `models.py`, `schemas.py` | Domain outcomes (409 duplicate, 401 mismatch, 404 missing) leave no audit trail |
| Correlation and tracing | No request ID, trace header, span or context propagation | Tracebacks from concurrent requests cannot be tied to a specific call |
| Format and destination | Unstructured text on stderr/stdout, collected only if the runtime collects it | No structured fields, no log levels per module, no central aggregation |
| Sensitive data | Password material is never logged because nothing is logged | A latent risk if logging is added later: handlers hold plaintext payload objects |

### 5.4.3 Error Handling Patterns

Error handling is entirely declarative and local. Each handler raises `HTTPException` with a literal message for the four expected domain outcomes — `409 "Email already registered"` (`app.py:27`), `401 "Invalid credentials"` (`app.py:36`), `404 "User not found"` / `"Product not found"` (`app.py:53-54`), `404 "Order not found"` (`app.py:63`) — and Pydantic produces `422` before any handler runs. Nothing else is caught: `app.py` has no `try` block, `get_db` has no `rollback()`, and no custom exception handler or middleware exists.

| Error class | Detection point | Client-visible result | Server-side effect |
|---|---|---|---|
| Contract violation | Pydantic, before the handler | `422` with a `detail` array of `loc`, `msg`, `type` | Handler not executed; a session may still have been opened and is closed in `finally` |
| Unknown path / wrong method | Starlette routing | `404 {"detail": "Not Found"}` / `405` JSON | None |
| Duplicate email (sequential) | `app.py:26` pre-check | `409 "Email already registered"` | No insert attempted |
| Duplicate email (concurrent) | SQLite `UNIQUE` constraint during commit | `500` with body `Internal Server Error` (`text/plain`) | Unhandled `IntegrityError` propagates through the dependency generator; session closed, no rollback call |
| Bad credentials / unknown user | `app.py:35` | `401 "Invalid credentials"` (identical for both) | PBKDF2 verification cost paid; no state change |
| Missing reference row | `app.py:53-54`, `app.py:63` | `404` with the specific message | Read-only; nothing committed |
| Malformed stored hash | `security.py:13-14` | `401` via the normal mismatch path | Defensive `except (ValueError, TypeError)` returns `False` |
| Missing template or unwritable database | Filesystem access | `500` plain text, or no listener at all if import fails | Traceback on stderr; process may terminate during startup |

There are no retries, circuit breakers, fallbacks, timeouts or dead-letter paths, and no idempotency keys, so a client that resubmits a failed registration either succeeds on the retry or receives `409` — an order submission that fails after commit cannot be distinguished from one that never committed.

### 5.4.4 Authentication and Authorization Framework

The system has **verification without enforcement**. `POST /login` proves knowledge of the stored password by recomputing PBKDF2 and comparing digests in constant time, then returns the user identifier and nothing else (`app.py:37`). No token, cookie, header, session record or signature is produced, consumed or validated anywhere in the repository, and no route declares a security dependency, so the effective authorization model is: every operation is anonymous.

| Control | Present | Detail |
|---|---|---|
| Credential verification | Yes | PBKDF2-HMAC-SHA256, 120,000 iterations, per-password salt, constant-time comparison (`security.py:3-14`) |
| Password policy | Yes, at the contract level | 8–128 characters via `Field(min_length=8, max_length=128)`; no complexity, breach or history check |
| Session or token issuance | No | Login response contains only `message` and `user_id`; no `Set-Cookie`, no bearer token |
| Endpoint protection | No | `POST /products`, `POST /orders` and `GET /orders/{order_id}` are callable by anyone |
| Object-level authorization | No | `GET /orders/{order_id}` performs a primary-key lookup with no ownership check, so orders are enumerable |
| Role or permission model | No | No roles, scopes, admin concept or ownership column beyond `orders.user_id` |
| Transport security | No | Plain HTTP in the image; no TLS, HSTS or secure-cookie configuration |
| Abuse controls | No | No rate limiting, lockout, throttling or request-size limit; each login attempt costs ~20 ms of CPU |
| Cross-origin policy | Implicit deny | No CORS middleware, so browsers block cross-origin reads by default; no `OPTIONS` handling is required because no preflight-simple cross-origin use is supported |

`README.md:36` states the intent plainly — "Authentication is simplified for test-fixture purposes; do not use this demo for real customer data" — so this model is a documented scope boundary rather than an undocumented gap.

### 5.4.5 Performance Requirements and SLAs

No SLA, latency target, throughput target, timeout or resource limit is declared anywhere in the repository: not in the README, the `Dockerfile`, or the code. The only quantitative performance facts are the measurements below, taken against the pinned dependency set on CPython 3.12 in-process, and they are baseline observations rather than commitments.

| Operation | Measured cost | Dominant factor |
|---|---|---|
| `security.hash_password` / `verify_password` | 19.6 ms median each | 120,000 PBKDF2-HMAC-SHA256 iterations, single-threaded CPU |
| `GET /health` | 1.04 ms median | Framework dispatch and JSON encoding only |
| `GET /products` | 1.38 ms median | Query plus ORM-to-JSON encoding of all rows |
| `POST /users` | 25.6 ms median | PBKDF2 hashing plus insert and commit |
| Full suite (`pytest`) | 0.42 s for three tests | TestClient startup, one registration, one order flow |

Structural limits follow from the architecture rather than from tuning: authentication throughput is roughly `1 / 0.0196 s ≈ 51` hash operations per second per core; synchronous handlers occupy the anyio threadpool, so request concurrency is thread-bounded; SQLite serialises writers, and multiple concurrent registrations of the same address produced unhandled `IntegrityError`s in a 20-way probe; `GET /products` returns the entire table with no pagination, no filtering and no limit, so response size grows linearly with catalogue size; and there are no query or statement timeouts, so a slow query holds its thread until it completes.

### 5.4.6 Disaster Recovery and Data Durability

There is no disaster-recovery capability in the repository. `shop.db` is excluded from version control (`.gitignore:5`), the image declares no volume (`Dockerfile:1-7`), and the process runs as root with a single worker writing to the container filesystem. Durability therefore equals the durability of the container's writable layer: replacing the container discards all users, products and orders.

| Aspect | State | Recovery implication |
|---|---|---|
| Backup | None — no dump, snapshot, export endpoint or scheduled job | No recoverable copy exists outside the container filesystem |
| Replication | None — single file, single process | No failover target; a second instance pointed at the same file would contend for the write lock |
| Write-ahead log | Not enabled (`journal_mode = delete`) | Recovery after a crash relies on the rollback journal alone; no incremental log to ship |
| Restore procedure | Undefined | The only viable restore is copying a `shop.db` file into the working directory while the process is stopped |
| Schema recovery | Automatic and destructive-safe only for a fresh file | `create_all` at import recreates missing tables, so a lost file yields an empty, valid schema — recovery means an empty shop, never the old data |
| Secret/config recovery | Not applicable, then blocking | Nothing is stored in `.env` (it is gitignored and unused), but recovery of configuration would require editing code |
| Deployment rollback | Image tags only | Rolling back the image does not roll back the database file; a schema change applied manually would persist |

The practical recovery-time and recovery-point objectives are both undefined; under the shipped configuration any host-level failure implies complete loss of state and a restart into an empty database.

### 5.4.7 Error Handling Flow

The diagram traces a request through validation, domain exceptions and the one unhandled failure mode, and shows where an error stops being a structured JSON contract.

```mermaid
flowchart TD
    Start["Request accepted by the router"] --> Validate{"Pydantic validation passed?"}
    Validate -->|"no"| V422["422 JSON body<br/>detail array of loc, msg, type"]
    Validate -->|"yes"| Logic["Handler executes"]
    Logic --> Domain{"HTTPException raised?"}
    Domain -->|"409 duplicate email"| J409["JSON detail, application level"]
    Domain -->|"401 bad credentials"| J401["JSON detail, application level"]
    Domain -->|"404 missing user, product or order"| J404["JSON detail, application level"]
    Domain -->|"no"| Write{"Commit or filesystem access throws?"}
    Write -->|"IntegrityError from the duplicate race"| E500["500 Internal Server Error<br/>text/plain from the framework"]
    Write -->|"no"| Success["2xx response with JSON or HTML"]
    E500 --> Trace["Traceback written by uvicorn<br/>no application log entry"]
    E500 --> CloseOnly["get_db finally closes the session<br/>no rollback is issued"]
```


## 5.5 References

All statements in this section derive from the repository at commit `5b2157e` and, where behaviour is asserted, from executing that code in an isolated copy with the pinned dependency set on CPython 3.12. No external documentation or web source was consulted; version facts come from `requirements.txt` and framework behaviour was observed directly.

- `app.py` — application construction, static and template mounts, import-time schema creation, all eight route handlers, `HTTPException` messages, order total computation, absence of authentication dependencies
- `app.py:11` — `Base.metadata.create_all(bind=engine)` executed at import
- `app.py:16-64` — handler bodies establishing read, write and order flows and status codes
- `database.py` — `sqlite:///./shop.db`, `check_same_thread=False`, session factory settings, `get_db()` lifecycle with `finally` close and no rollback
- `models.py` — `users`, `products`, `orders` table and column definitions, unique index, foreign keys, `Float` money columns
- `schemas.py` — `UserCreate`, `ProductCreate`, `OrderCreate` field constraints and the login schema reuse
- `security.py` — PBKDF2-HMAC-SHA256 parameters, salt generation, encoded hash format, constant-time verification, defensive `except` clause
- `requirements.txt` — the seven exact version pins, including `pytest` and `httpx` shipped with runtime packages
- `Dockerfile` — `python:3.12-slim` base, `WORKDIR /app`, `pip install --no-cache-dir -r requirements.txt`, `EXPOSE 8000`, single uvicorn `CMD`, absence of `VOLUME`, `USER` and `HEALTHCHECK`
- `README.md` — stated purpose as a demo fixture, feature list, local run instructions, automatic `shop.db` creation, simplified-authentication warning, and the unresolved merge-conflict markers retained at `HEAD`
- `.gitignore` — exclusion of `shop.db`, `.env`, `__pycache__/`, `.pytest_cache/` and `.venv/`
- `templates/index.html` — the single-page shell with `#load` button and `#output` panel, and the absence of Jinja placeholders
- `static/app.js` — the sole browser API call (`fetch("/products")`) and its error text path
- `tests/test_api.py` — health assertion and the `price: -1` → `422` contract assertion
- `tests/test_e2e.py` — register → login → create product → create order → retrieve order journey, `uuid4` email isolation, `total == 99.98` assertion
- `static/` — static asset directory mounted at `/static`
- `templates/` — Jinja2 template directory backing `GET /`
- `tests/` — the only test package; no `conftest.py`, fixtures or dependency overrides


# 6. SYSTEM COMPONENTS DESIGN

## 6.1 Core Services Architecture

### 6.1.1 Applicability Determination

**Core Services Architecture is not applicable for this system.**

The repository contains no separately deployable service, no network boundary between internal components, no service registry, no worker or queue tier, and no distributed datastore. It is a single-process layered monolith with one embedded SQLite file, as established in section 5.1.1. Five conditions, each verifiable in the tree, make a core-services architecture inapplicable:

- **One process.** `Dockerfile:7` starts exactly one server — `CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]` — with no `--workers` flag, and uvicorn 0.34.0 defaults to a single worker process. No supervisor, process manager, or multi-process launcher exists anywhere in the repository.
- **One import graph, not a service graph.** `app.py:6-9` imports `database`, `models`, `schemas` and `security` by flat module name; the entire runtime is five Python modules totalling 131 lines. There is no RPC client, HTTP client, or serialization layer between them — components call each other as Python functions inside one interpreter.
- **One datastore, embedded.** `database.py:4` creates the engine for `sqlite:///./shop.db`; SQLite is a library linked into the process, not a server reached over a socket. There is no second datastore, cache, broker or object store.
- **No distributed-system vocabulary in the tree.** A case-insensitive text search of every file for `celery|redis|rabbit|kafka|worker|gunicorn|replica|kubernetes|haproxy|load.?balanc|circuit|retry|backoff|timeout|healthcheck|prometheus|metric|telemetry|trace|sentry|autoscal|horizont` returns a single incidental match — the string `initial-scale` in a viewport meta tag at `templates/index.html:2`. No such construct exists to document.
- **No configuration surface to distribute.** A repository-wide search finds no `os.environ`, `getenv`, `dotenv` or `BaseSettings`; the database URL, bind port, application title, version and PBKDF2 cost are literals in source (`database.py:4`, `Dockerfile:7`, `app.py:12`, `security.py:5`).

The purpose stated in `README.md:4` — "Compact FastAPI + SQLite sample shop application for repository scanning and test-generation validation… a demo fixture, not production-ready commerce software" — accounts for the shape: a fixture needs one artifact that starts with one command, so distributed structure would work against its intent. (`README.md` still carries unresolved merge-conflict markers at lines 1, 37 and 39, so only the text between them is authoritative.)

| Distributed pattern | Present | What exists instead |
|---|---|---|
| Separately deployable services | No | Eight routes in one FastAPI app object (`app.py:12-14`) |
| Inter-service protocol (RPC/messaging) | No | Synchronous Python function calls between imported modules |
| Service discovery | No | Decorator-time route registration; the only client uses the same-origin path `/products` (`static/app.js:5`) |
| Load balancing / replicas | No | One container, one uvicorn worker |
| Circuit breaking, retries, fallbacks | No | Literal `HTTPException` branches plus a browser error message (`static/app.js:8`) |
| Distributed or replicated data | No | One `shop.db` file with `journal_mode=delete` |

Because the subject matter is nevertheless real — a single service boundary with internal component boundaries, one concurrency budget, and one set of failure modes — the remaining sub-sections document the **in-process analogues** of each required area and record every distributed pattern as absent with the evidence that proves its absence. Readers should treat sections 6.1.2 through 6.1.5 as a description of the one service the system actually deploys, never as evidence that other services exist. The component inventory in section 5.1.2 and the per-component internals in section 5.2 remain the primary references for what each module does; this section addresses the interaction, scaling and resilience properties that sit above them.


### 6.1.2 In-Process Service Boundaries and Responsibilities

The system's lifecycle boundary is one uvicorn process; inside it, the code separates into ten components with distinct responsibilities and one owned boundary each. The boundaries are boundaries of **responsibility and data shape**, not of deployment: none of these components can be started, stopped, versioned or scaled on its own.

| Component | Primary responsibility | Boundary it owns | Evidence |
|---|---|---|---|
| ASGI runtime (uvicorn 0.34.0) | Accept TCP connections on `0.0.0.0:8000`; own process lifecycle and default access logging | The process and network boundary | `Dockerfile:7`, `requirements.txt:2` |
| HTTP application and router | Instantiate the app object, register eight operations, mount `/static`, bind Jinja2 | The HTTP routing boundary; the OpenAPI surface | `app.py:12-14`, `app.py:16-64` |
| Request contract layer | Validate and coerce request bodies; short-circuit violations | The input trust boundary | `schemas.py:3-16`, asserted by `tests/test_api.py:9-11` |
| Business operation handlers | Execute the eight operations and their literal domain rules | The transaction boundary per request | `app.py:16-64` |
| Credential module | Derive and verify password hashes; hold the only cryptography | The plaintext-to-digest boundary | `security.py:3-14` |
| Persistence and session layer | Build the engine and session factory; hand out one `Session` per request and close it | The connection and unit-of-work boundary | `database.py:4-13` |
| Relational model | Declare the three tables and their indexes and foreign keys | The schema boundary | `models.py:4-24` |
| SQLite datastore | Hold durable state in one file | The durability boundary | `database.py:4`, `.gitignore:5` |
| Browser client | Render the shell page and load products on demand | The client boundary | `templates/index.html:1-4`, `static/app.js:1-9` |
| Verification harness | Drive the real app object in-process | Not a runtime component; never deployed | `tests/test_api.py:1-4`, `tests/test_e2e.py:1-5` |

**What actually separates these components.** Four real boundaries exist, and each is thin:

| Boundary | Crossing mechanism | What crosses | Enforcement |
|---|---|---|---|
| Network / client | HTTP/1.1 on port 8000, same origin for the bundled UI | JSON bodies, status codes, HTML, static bytes | None beyond Pydantic request validation; no TLS, no CORS policy, no rate limit |
| Request contract | Pydantic model construction inside the router | A validated payload object | Enforced inbound (`schemas.py`); **unenforced outbound** — no handler declares `response_model`, so ORM rows are serialized as-is (`app.py:41`, `47`, `58`, `64`) |
| Persistence | `Depends(get_db)` yields a `Session`, closed in a `finally` block | One SQLAlchemy session per request | Enforced by the dependency generator (`database.py:8-13`); no explicit `rollback()` and no error mapping |
| Trust | Every route is anonymous; no security dependency is declared on any of the eight | Caller identity: nothing | Absent by design; section 5.4.4 records the resulting authorization model |

**Coupling that rules out independent scaling.** Cross-component state is held in module-level singletons created at import: `engine`, `SessionLocal` and `Base` in `database.py:4-6`. Every route, the ORM models and the schema-creation call at `app.py:11` share exactly these objects, and `app.py:11` also performs DDL (`Base.metadata.create_all`) as an import-time side effect. Any change to that engine — a different URL, different pool settings, a remote or sharded database — changes the behaviour of every component at once, which is the structural reason this system is documented as a monolith rather than as a set of services.

**Diagram 6.1-1 — Component boundaries and request paths** (indexed in 6.1.6):

```mermaid
flowchart TB
    subgraph ClientTier["Client tier - outside the trust boundary"]
        UI["templates/index.html<br/>4-line HTML shell"]
        JS["static/app.js<br/>fetch('/products')"]
        APIClient["External HTTP client<br/>curl, Swagger UI, ReDoc"]
    end

    subgraph ProcessTier["One OS process - uvicorn 0.34.0, one worker, TCP 0.0.0.0:8000"]
        Router["HTTP application and router<br/>app.py:12-14"]
        StaticMount["Static mount /static<br/>app.py:13"]
        Templates["Jinja2 environment<br/>app.py:14"]
        Validation["Request contract layer<br/>schemas.py:3-16"]
        Handlers["Business operation handlers<br/>app.py:16-64 - eight sync defs"]
        Credential["Credential module<br/>security.py:3-14"]
        SessionLayer["Session and engine layer<br/>database.py:4-13"]
        Model["Relational model<br/>models.py:4-24"]
    end

    subgraph DataTier["Persistence - inside the process, outside the heap"]
        DBFile[("shop.db SQLite file<br/>journal_mode=delete")]
    end

    subgraph TestTier["Verification harness - never deployed"]
        Client["TestClient over the ASGI app<br/>tests/test_api.py and tests/test_e2e.py"]
    end

    UI -->|"GET / - HTML"| Router
    JS -->|"GET /products - JSON"| Router
    APIClient -->|"HTTP/1.1 - JSON"| Router
    Router --> StaticMount
    Router --> Templates
    Router --> Validation
    Validation --> Handlers
    Handlers --> Credential
    Handlers --> SessionLayer
    SessionLayer --> Model
    SessionLayer --> DBFile
    Client -.->|"in-process ASGI call, no socket"| Router
```

Every arrow inside `ProcessTier` is a synchronous Python call on the calling thread. The only arrow that leaves the process is the client's HTTP request; the only arrow that reaches durable state terminates at one file.


### 6.1.3 Service Interaction and Communication Patterns

The system has exactly one communication protocol between independent failure domains — HTTP/1.1 on TCP port 8000 — and it is used only between clients and the process. Every exchange inside the process is a synchronous Python call. There is no RPC, no message broker, no event bus, no shared cache and no callback protocol anywhere in the tree (verified by the keyword search recorded in 6.1.1).

| Interaction | Mechanism | Payload exchanged | Evidence |
|---|---|---|---|
| Browser → API | HTTP `GET /products`, same origin | JSON array of product rows | `static/app.js:5-7` |
| External client → API | HTTP on eight operations plus `/static/*` and `/docs` | JSON bodies, status codes, HTML, asset bytes | `app.py:16-64` |
| Router → handler | Starlette dependency resolution, then a direct call | Validated payload object; a `Session` injected via `Depends(get_db)` on the six database-backed routes | `app.py:25`, `33`, `40`, `44`, `50`, `61` |
| Handler → credential module | Ordinary function call in the same interpreter | Plaintext `str` in, `salt_hex$digest_hex` out (97 characters observed) | `app.py:28`, `35`, `security.py:3-14` |
| Handler → persistence | SQLAlchemy `Session` methods: `query`, `add`, `commit`, `refresh` | ORM instances and scalars | `app.py:26`, `29`, `41`, `46`, `51-52`, `57`, `62` |
| Session → datastore | Parameterized SQL over the embedded SQLite library | Rows and write transactions on one file | `database.py:4-5`, `models.py:4-24` |
| Router → template engine | `TemplateResponse("index.html", {"request": request})` | The request object only; the template holds no placeholders | `app.py:14`, `18`, `templates/index.html:1-4` |
| Test harness → app | In-process ASGI dispatch through `TestClient` | The same objects a socket request would produce, with no socket | `tests/test_api.py:1-4`, `tests/test_e2e.py:1-5` |

**Synchronous by construction.** All eight handlers are declared `def`, not `async def` (`app.py:16-64`); Starlette therefore runs each one on the anyio worker-thread pool, whose default limit in this dependency set is 40 tokens. Nothing in the repository defers work: there are no `BackgroundTasks`, no coroutines, no `asyncio` usage, no thread creation and no lock primitives (verified by search). A request therefore occupies one thread for its entire duration, and its database work occupies one pooled connection for the length of the handler body.

**The contract is the persistence schema.** Because no handler declares `response_model`, the response body is produced by encoding ORM instances directly (`app.py:41`, `47`, `58`, `64`): `models.py:4-24` is simultaneously the storage schema and the wire contract, and a column rename changes the public API. Request contracts are enforced in one direction only — `schemas.py:3-16` validates inbound bodies, and `UserCreate` is reused verbatim for `POST /login` (`app.py:33`), which is why the login body must carry a `name` the handler ignores (recorded in section 5.2).

**Service discovery — absent.** Routes are bound to paths at import by decorator (`app.py:16-64`); the only in-repository client calls the relative path `/products` with no base URL, port or environment lookup (`static/app.js:5`). There is no registry, no DNS-based discovery, no health-check-driven endpoint list and no service mesh. Adding a second instance would require an out-of-repository proxy to learn about it, because nothing in the code advertises itself.

**Load balancing — absent.** `Dockerfile:7` starts one uvicorn worker, and uvicorn 0.34.0 assigns `workers = 1` when `--workers` and `WEB_CONCURRENCY` are unset. There is no reverse proxy, upstream block, `SO_REUSEPORT` configuration or client-side load balancing anywhere. Distribution of requests across instances is wholly a hosting concern, and section 3.6.5 records that no hosting definition exists.

**Circuit breaking — absent.** Three partial analogues exist, none of which constitutes a breaker:

- `GET /health` returns the constant `{"status": "ok"}` without touching the database, templates or filesystem (`app.py:20-22`), so it reports process liveness and cannot detect a dependency failure. The `Dockerfile` declares no `HEALTHCHECK`, so even this signal is only used if an external orchestrator probes it.
- The browser wraps its single fetch in `try/catch` and replaces the output panel with `Unable to load products: <message>` on a non-OK status or network error (`static/app.js:6-8`) — a presentation fallback with no state, no threshold and no probe, so nothing is shed or short-circuited.
- The only timeout in the system is the `sqlite3` module default of 5 seconds on a locked database, because `database.py:4` passes no `timeout` argument; a probe confirmed a second writer blocks 5.0 s and then raises `database is locked`.

**Retry and fallback — absent, with non-idempotent consequences.** No server-side retry, backoff, jitter or dead-letter path exists, and no operation accepts an idempotency key (`schemas.py:3-16` has no idempotency or client-reference field). The consequence of a client retry after an ambiguous failure therefore differs per operation:

| Operation | Retry after ambiguous failure | Evidence |
|---|---|---|
| `GET /health`, `GET /products`, `GET /orders/{id}` | Safe; reads have no side effect | `app.py:20-22`, `39-41`, `60-64` |
| `POST /users` | Guarded by accident: the pre-check returns `409` if the first attempt committed | `app.py:26-27` |
| `POST /login` | Safe; the handler mutates nothing and returns the user id | `app.py:32-37` |
| `POST /products` | Duplicates the catalogue entry; `products.name` has no unique constraint | `models.py:11-16`, `app.py:43-47` |
| `POST /orders` | Duplicates the order and its total; `stock` is never decremented, so nothing limits repeats | `app.py:49-58`, `models.py:18-24` |

**Diagram 6.1-2 — Request interaction for `POST /orders`, the system's longest internal call chain** (indexed in 6.1.6):

```mermaid
sequenceDiagram
    autonumber
    participant C as Client - browser, curl or Swagger UI
    participant U as uvicorn - one worker, thread per request
    participant R as Router and dependency injection
    participant V as Pydantic OrderCreate
    participant H as create_order handler
    participant S as Session from get_db
    participant D as shop.db SQLite

    C->>U: POST /orders with user_id, product_id, quantity
    U->>R: dispatch on an anyio worker thread
    R->>V: construct and validate the payload
    alt validation fails
        V-->>C: 422 with a detail array, handler never runs
    else validation passes
        R->>S: open Session, checkout a pooled connection
        R->>H: call handler with payload and session
        H->>D: SELECT users WHERE id = user_id
        H->>D: SELECT products WHERE id = product_id
        alt a referenced row is missing
            H-->>C: 404 User not found or Product not found
        else both rows exist
            H->>D: INSERT orders then COMMIT - one write transaction
            H->>D: SELECT the inserted row - db.refresh
            H-->>C: 201 with the ORM row encoded as JSON
        end
        S->>S: finally block closes the Session
    end
```

The chain contains no network hop after the request arrives: the handler reaches durable state through the same process's SQLite library, which is why the failure model in 6.1.5 is a set of in-process exceptions rather than a set of dependency timeouts.


### 6.1.4 Scalability Design

Scaling is bounded by three structural facts rather than by tuning: one worker process, one shared thread/connection budget, and one SQLite writer. The figures below are measurements taken on the pinned dependency set in-process (CPython 3.12.3, `journal_mode=delete`, `synchronous=2`) and are baselines, not commitments; no SLA or performance target is declared anywhere in the repository (section 5.4.5).

| Direction | What the code supports | Hard limit | Evidence |
|---|---|---|---|
| Vertical (bigger process) | Nothing to configure — the process already uses all cores it is given, one thread per request | CPU-bound work per request is fixed: PBKDF2 at 120,000 iterations costs 19.95 ms per hash and 19.93 ms per verification, capping credential operations near 50 per second per core | `security.py:5`, measured |
| Horizontal (more replicas) | Stateless request handling means replicas need no shared session or sticky routing | Each replica gets its **own** `shop.db`, because the path is relative to the working directory and the image declares no volume; pointing replicas at one file instead produces lock contention and 500s | `database.py:4`, `Dockerfile:1-7`, measured lock probe |
| Data tier | Single embedded file, no server process to scale | One write transaction at a time; a competing writer waits 5.0 s and then raises `database is locked` | `database.py:4`, measured |

**Auto-scaling triggers and rules — none exist.** No metric, counter, timer or instrumentation is emitted, `GET /health` returns a constant body, and the `Dockerfile` declares no `HEALTHCHECK` (section 5.4.1). An orchestrator therefore has exactly one signal to act on — process liveness — and no rule in the repository defines thresholds, cooldowns, minimum or maximum replica counts, or scale-down behaviour.

| Candidate signal | Available | Why it cannot drive scaling today |
|---|---|---|
| Liveness | Yes — `GET /health` | Constant `{"status": "ok"}`; healthy even when the database is unusable |
| Readiness | No | No dependency probe exists, so a replica cannot report that it is able to serve |
| Request rate, latency, error rate | No | No middleware, metrics endpoint or access-log parsing in the repository |
| Queue or pool saturation | No | Pool and threadpool state is never exported |
| Database contention | No | `database is locked` surfaces only as a per-request 500 in the response body |

**Resource allocation strategy — implicit, and smaller than it looks.** Nothing in the repository declares CPU, memory, disk or process limits, because no compose file, Kubernetes manifest or host definition exists (section 3.6.5). The effective allocation is the composition of three framework defaults plus one hard limit:

| Resource | Effective value | Source |
|---|---|---|
| Worker processes | 1 per container | `Dockerfile:7`; uvicorn 0.34.0 defaults `workers` to 1 |
| Concurrent requests | 40 threads per process | anyio default thread limiter, used by every sync `def` handler |
| Database connections | 15 maximum — pool size 5 plus overflow 10, 30 s checkout timeout | SQLAlchemy 2.0 file-SQLite default `QueuePool`, unpinned in `database.py:4` |
| Disk | Entirely unmanaged; `shop.db` lives on the container filesystem with no volume | `Dockerfile:1-7`, `.gitignore:5` |

The two ceilings compose: at most **15** concurrent database-touching requests can be served, and the 16th thread waits on pool checkout for up to 30 seconds before SQLAlchemy raises `TimeoutError`, which reaches the client as an unhandled 500 in the manner described in section 5.4.3. The remaining 25 threadpool tokens absorb requests that never touch the database (`GET /`, `/static/*`, `/health`) and any threads blocked on the pool.

**Performance optimization techniques — what is in the code and what is missing.** Present: primary-key and unique indexes on all three tables (`models.py:6`, `8`, `13`, `20`), which serve both lookups and the `ORDER BY id` in `app.py:41`; rejection of invalid bodies by Pydantic before any database work (`tests/test_api.py:9-11`); a health route that performs no I/O (`app.py:20-22`); and framework-level offloading of sync handlers to the threadpool instead of blocking the event loop. Missing, each with the line that would need to change: pagination or a limit on `GET /products` (`app.py:41` returns the whole table, and response time grows linearly with catalogue size); elimination of the post-write `db.refresh()` round trip (`app.py:29`, `46`, `57`); response models to narrow serialization (`app.py:41-64`); write-ahead logging to separate readers from the writer (`database.py:4` sets no `journal_mode`); caching of the product list (no cache tier exists); and a configurable PBKDF2 cost (`security.py:5` hard-codes 120,000).

**Capacity planning guidelines.** Derived from the measurements and defaults above:

| Dimension | Measured bound | Planning rule |
|---|---|---|
| Credential operations (`POST /users`, `POST /login`) | ~50 per second per core at 19.95 ms per hash | Size for the login peak, not the catalogue peak; each concurrent attempt also consumes a thread and a connection |
| Single-row write transactions | ~3.7 ms each, ~269 per second on this host disk | Treat ~270 writes/s as the ceiling of one process and one file; batched commits reach ~59,000 rows/s, which is why per-request commits dominate cost |
| Concurrent database requests | 15 pooled connections | Plan for a 15-request in-flight budget per replica; the 16th waits up to 30 s and then fails |
| Concurrent requests of any kind | 40 threads | Requests that spend the thread waiting on the pool reduce the capacity available to non-database routes |
| Product list size | Unbounded — full table per request | Scale the response budget with row count; no offset/limit parameters exist |

**Diagram 6.1-3 — Scalability architecture: one process, three concurrency ceilings, and the replica hazard** (indexed in 6.1.6):

```mermaid
flowchart TB
    subgraph Shipped["Shipped topology - one container, one process"]
        Load["HTTP requests<br/>no rate limit, no admission control"]
        Threads["anyio worker threads<br/>40 tokens"]
        Pool["SQLAlchemy QueuePool<br/>5 connections plus 10 overflow<br/>30 s checkout timeout"]
        Writer["SQLite writer<br/>one write transaction at a time"]
        Queue["Threads waiting on checkout"]
        Exhaust["sqlalchemy TimeoutError<br/>unhandled, reaches client as 500"]
        Disk[("shop.db<br/>container filesystem, no volume")]
    end

    subgraph ReplicaHazard["What horizontal scaling does today - no shared data tier"]
        RepA["Replica A"]
        RepB["Replica B"]
        DiskA[("its own shop.db")]
        DiskB[("its own shop.db")]
        Shared[("one shop.db on a shared volume<br/>5 s lock waits, database is locked")]
    end

    Load --> Threads
    Threads --> Pool
    Pool --> Writer
    Writer --> Disk
    Threads -->|"all 15 connections busy"| Queue
    Queue -->|"30 s exceeded"| Exhaust
    RepA --> DiskA
    RepB --> DiskB
    RepA -.->|"if a volume were mounted"| Shared
    RepB -.->|"if a volume were mounted"| Shared
```

Reads scale with replicas only if the data tier is replaced; writes cannot scale horizontally against one SQLite file at all, because the write lock is held for the duration of each commit.


### 6.1.5 Resilience Patterns

Resilience in this system is entirely local and negative: faults are not absorbed, they are either prevented at the validation boundary or allowed to surface as a 500. There is no `try` block in `app.py`, no exception handler, no middleware, no retry, no timeout on application code, and no bulkhead beyond the framework defaults (verified by search for `try`, `add_middleware`, `exception_handler`, `lifespan`, `on_event`).

| Mechanism | Status | Detail | Evidence |
|---|---|---|---|
| Boundary fault isolation | Present | Invalid bodies are rejected with 422 before any handler, connection work or write | `schemas.py:3-16`, `app.py:25` |
| Fail-closed credential verification | Present | Malformed or non-string stored hashes return `False` instead of raising, so a corrupted row yields 401, not 500 | `security.py:8-14` |
| Connection cleanup | Present | The dependency generator closes the session in a `finally` block, releasing the pooled connection on success and on error | `database.py:8-13` |
| Transaction rollback | Implicit | No handler calls `rollback()`; a failed write is discarded when `close()` ends the transaction, without being reported as a domain error | `database.py:8-13` |
| Exception mapping | Absent | No handler converts database errors into HTTP statuses; `IntegrityError` and `OperationalError` propagate as framework 500s (section 5.4.3) | `app.py:24-64` |
| Timeouts, retries, backoff | Absent | The only timeout is `sqlite3`'s 5.0 s busy wait, inherited because `database.py:4` passes no `timeout` argument | `database.py:4`, measured |
| Admission control, rate limiting | Absent | No 429 or 503 is produced anywhere; the only statuses in the code are 200, 201, 401, 404, 409 and framework 422/500 | `app.py:24-64` |
| Health and readiness | Partial | One liveness route that never touches a dependency; no readiness route, no `HEALTHCHECK` in the image | `app.py:20-22`, `Dockerfile:1-7` |
| Degradation inside the UI | Present | Any non-OK status or network error becomes a readable message in the output panel | `static/app.js:6-8` |
| Crash recovery | Restart only | A restarted process recreates missing tables at import from an empty file | `app.py:11` |

**Disaster recovery procedures.** No recovery procedure exists in the repository, and section 5.4.6 records the full inventory. The operational facts that determine recovery are: `shop.db` is excluded from version control (`.gitignore:5`), the image declares no volume (`Dockerfile:1-7`), `journal_mode` is `delete` and `synchronous` is `FULL` (measured), so crash consistency rests on the rollback journal alone with no log to ship. Recovery is therefore manual — stop the process, place a `shop.db` file in the working directory, restart — and no restore has ever been tested because no artefact to restore from is produced. Recovery point and recovery time objectives are undefined; a host-level failure means the shop returns empty, with schema recreated by `app.py:11` and no rows.

**Data redundancy approach.** There is one copy of the data, in one file, written by one process. No replication, snapshot, dump, export endpoint or scheduled job exists, and there is no second datastore to fall back to. Referential integrity adds no safety net: the `PRAGMA foreign_keys` setting is `0` on a fresh connection (measured) and nothing in `database.py` enables it, so declared foreign keys are unenforced. No endpoint deletes users or products, so orphaned orders cannot arise through the published API, but direct writes to the file can create them freely.

**Failover configurations.** None. There is no second instance, no standby, no leader election, no shared volume, no load balancer to steer traffic and no drain or shutdown configuration declared anywhere; the container's restart policy is whatever the (absent) host definition decides. Because the data tier follows the container, failover would produce a running service with an empty database rather than a stale one, which is the worst of the two outcomes for a shop.

**Service degradation policies.** The system degrades by failing individual requests, never by shedding load or reducing functionality deliberately:

| Condition | Behaviour | Evidence |
|---|---|---|
| Database file locked or unavailable | Every database-backed request returns 500; `GET /`, `/static/*`, `/health` and `/docs` keep working because none of them opens a session | `app.py:13-22`, `39-64` |
| Duplicate email submitted concurrently | The losing insert raises `IntegrityError` from the `UNIQUE` constraint and becomes a 500 rather than a 409; a 20-way probe recorded in section 5.1.3 produced 1 success, 12 conflicts and 7 such failures | `models.py:8`, `app.py:26-29` |
| Load above the connection budget | Requests queue for up to 30 s on pool checkout, then raise `TimeoutError` and become 500s; nothing returns 429 or 503 | measured, section 6.1.4 |
| Slow query or large product list | The request holds its thread and connection until it completes; no statement timeout exists | `app.py:41` |
| API unreachable from the browser | The page stays usable and reports `Unable to load products: <message>` with no automatic retry | `static/app.js:6-8` |
| Malformed stored hash | Verification returns `False` and the login responds 401 | `security.py:13-14` |

**Diagram 6.1-4 — Resilience pattern implementation: where each failure stops** (indexed in 6.1.6):

```mermaid
flowchart TD
    Req["Incoming request"] --> Probe{"Database-backed route?"}
    Probe -->|"no - GET /, /static, /health, /docs"| NoDb["Served with no session opened<br/>health always answers 200 ok"]
    Probe -->|"yes"| Valid{"Pydantic validation passes?"}
    Valid -->|"no"| R422["422 detail array<br/>handler never runs"]
    Valid -->|"yes"| DbOk{"SQLite answers within the 5 s busy wait?"}
    DbOk -->|"no - lock held by another writer"| R500L["OperationalError database is locked<br/>unhandled, becomes 500"]
    DbOk -->|"yes"| Domain{"Domain rule or constraint fails?"}
    Domain -->|"concurrent duplicate email"| R500I["IntegrityError unhandled, becomes 500"]
    Domain -->|"sequential duplicate, bad credentials, missing row"| R4xx["409, 401 or 404 with a JSON detail"]
    Domain -->|"no"| OK["2xx with JSON or HTML"]
    R422 --> Endpoint["No retry, no queue, no circuit breaker<br/>the failure returns to the caller"]
    R500L --> Endpoint
    R500I --> Endpoint
    R4xx --> Endpoint
    OK --> Endpoint
```

The shape of this diagram is the resilience finding: every path terminates at the client, because the process owns no mechanism that could compensate, retry or shed.


### 6.1.6 Required Diagrams

All diagrams required of this section are Mermaid.js sources embedded in the sub-sections above, each with a caption naming its identifier. Because the system deploys one service, the "service interaction" requirement is met by two complementary views: the boundary view and the per-request interaction view.

| Diagram | Caption and location | What it establishes |
|---|---|---|
| 6.1-1 | Component boundaries and request paths — 6.1.2 | The single process, the ten in-process components, the four real boundaries and the one network hop; shows that no arrow between components leaves the process |
| 6.1-2 | Request interaction for `POST /orders` — 6.1.3 | The longest internal call chain: validation, injected session, two reference reads, one write transaction with `db.refresh`, and session close |
| 6.1-3 | Scalability architecture — 6.1.4 | The three concurrency ceilings (40 threads, 15 pooled connections, one writer), where overload becomes a 500, and the replica hazard of a per-container database |
| 6.1-4 | Resilience pattern implementation — 6.1.5 | Where each failure class stops: 422 at validation, 4xx for domain rules, 500 for lock and constraint faults, and the absence of any compensating mechanism |

Two further views live in adjacent sections and are not repeated here: the layered call ordering and architectural assumptions in section 5.1.1, and the error-classification table in section 5.4.3, which enumerates the client-visible result and the server-side effect for every failure mode.


### 6.1.7 References

- `app.py` — the whole runtime surface: eight route decorators (lines 16, 20, 24, 32, 39, 43, 49, 60), six `Depends(get_db)` injections, the import-time `Base.metadata.create_all` (line 11), the app and static/Jinja2 setup (lines 12-14), the constant-body health route (lines 20-22), and the sync `def` handler bodies that fix the transaction and error-handling model.
- `database.py` — the engine URL and `check_same_thread=False` (line 4), the `sessionmaker` settings (line 5), and the `get_db` generator whose `finally` block owns connection release (lines 8-13); the reason the system has one shared, non-configurable data tier.
- `models.py` — the three tables, their primary-key and unique indexes (lines 6, 8, 13, 20) and the declared-but-unenforced foreign keys (lines 21-22).
- `schemas.py` — the only inbound contract enforcement (`UserCreate`, `ProductCreate`, `OrderCreate`), including the absence of any idempotency or client-reference field.
- `security.py` — PBKDF2-HMAC-SHA256 with a 16-byte salt and 120,000 iterations (lines 3-6) and the fail-closed verification path (lines 8-14) that governs credential cost and credential failure behaviour.
- `Dockerfile` — single-stage image, `EXPOSE 8000`, and the one-worker `CMD` (line 7) with no `USER`, `HEALTHCHECK` or `VOLUME`, which fixes the process model, resource allocation and failover options.
- `requirements.txt` — the seven exact pins that fix the framework behaviour relied on here (FastAPI 0.115.12, uvicorn 0.34.0, SQLAlchemy 2.0.38, Pydantic 2.10.6).
- `README.md` — the stated demo-fixture purpose (line 4) that explains the single-service shape; also the source of the unresolved merge-conflict markers at lines 1, 37 and 39.
- `.gitignore` — line 5 excludes `shop.db`, establishing that no data artefact is ever versioned.
- `static/app.js` — the only in-repository client: the same-origin `fetch("/products")` (line 5) and the `Unable to load products` fallback (line 8).
- `templates/index.html` — the four-line shell page whose `load`/`output` element ids are the DOM contract with `static/app.js`.
- `tests/` — contains `tests/test_api.py` and `tests/test_e2e.py`; both drive the real app object through `TestClient` in-process, and their assertions (422 on invalid price, 201/200/201/201/200 across the purchase flow) are the executable evidence for the contract and degradation behaviour described above.
- [web] SQLAlchemy 2.0 documentation, "SQLite" dialect and "Connection Pooling" — confirmed that file-based SQLite defaults to `QueuePool` with `pool_size=5`, `max_overflow=10` and `pool_timeout=30`, which produces the 15-connection and 30-second checkout ceiling in 6.1.4.
- [web] Uvicorn 0.34.0 source (`config.py`, `main.py`) and settings documentation — confirmed that `workers` defaults to 1 unless `--workers` or `WEB_CONCURRENCY` is set, so the shipped image runs one worker process.
- [web] Starlette "Thread Pool" and AnyIO "Working with threads" documentation — confirmed the 40-token default thread limiter that bounds `def` path operations, and hence the concurrency budget in 6.1.4.
- [web] FastAPI "Concurrency and async / await" — confirmed that synchronous `def` path operations are executed in an external threadpool, which is why the eight handlers consume thread tokens rather than the event loop.


## 6.2 Database Design

### 6.2.1 Applicability and Scope

**Database Design is applicable to this system.** Persistence is structural rather than incidental: the schema is declared in code, created as an import-time side effect of starting the application, and exercised by six of the eight HTTP operations.

- `database.py:4` binds the process to one SQLite file through a SQLAlchemy 2.0 engine, and `database.py:8-13` hands out one `Session` per request.
- `models.py:4-24` declares three mapped tables with primary keys, secondary indexes, one unique constraint and two foreign keys.
- `app.py:11` executes `Base.metadata.create_all(bind=engine)` at import, so DDL runs as part of application startup rather than as a separate provisioning step.
- Six routes inject a session — `db: Session = Depends(get_db)` at `app.py:25`, `33`, `40`, `44`, `50`, `61` — and every one of them reads or writes these tables.

The design is therefore fully documentable, and equally, most of the enterprise database concerns the section prompt names are absent by construction. The table below states, for each area this section must address, what the repository actually contains.

| Area | Status in this repository | Primary evidence |
|---|---|---|
| Relational schema | Present — 3 tables, 14 columns, surrogate integer keys | `models.py:4-24`; `sqlite_master` |
| Secondary indexes | Present — 4, of which 1 is `UNIQUE` | `models.py:6`, `8`, `13`, `20` |
| Declarative foreign keys | Present but unenforced — `PRAGMA foreign_keys = 0` | `models.py:21-22`; measured pragma |
| `CHECK` / domain constraints | Absent — validated only by Pydantic at the HTTP boundary | `schemas.py:3-16` |
| Migration tooling and schema version | Absent — no Alembic, no version table, `PRAGMA user_version = 0` | repository-wide search; measured pragma |
| Partitioning or sharding | Absent — one file, one table space | `database.py:4` |
| Replication, standby, failover | Absent — one writer, one file | `database.py:4`, `Dockerfile:7` |
| Backup and restore automation | Absent — no dump, script, job or export endpoint | repository-wide search |
| Application cache tier | Absent — no Redis, Memcached, `lru_cache` or ORM second-level cache | repository-wide search |
| Retention and archival jobs | Absent — no `DELETE` path, no timestamp column, no TTL | `models.py:4-24`; `app.py:16-64` |
| Audit trail and change history | Absent — no audit table, no trigger, no application log | `models.py:4-24`; section 5.4.2 |
| Row-level access control | Absent — all eight routes are anonymous | `app.py:16-64`; section 5.4.4 |

**Scope boundaries with adjacent sections.** Section 3.5 establishes *why* the store is SQLite and what the storage layer is; this section establishes how the data inside it is shaped, constrained, evolved, protected and reached. The concurrency ceilings that follow from a single writer and a 15-connection pool are quantified in section 6.1.4, the durability and disaster-recovery position in section 5.4.6, and the authentication and authorization model that leaves every table readable through the API in section 5.4.4. Those findings are cited here where they bear on the schema, not restated.

**What the schema is for.** `README.md:4` describes the repository as a "Compact FastAPI + SQLite sample shop application for repository scanning and test-generation validation… a demo fixture, not production-ready commerce software", and `README.md:36` adds "do not use this demo for real customer data". The schema is correspondingly minimal — users, products and single-line orders, with no lifecycle columns — and that intent explains most of the gaps recorded in 6.2.6 through 6.2.11. (`README.md` still contains unresolved merge-conflict markers at lines 1, 37 and 39; only the text between them is authoritative.)

**Evidence basis.** The DDL in this section is the SQL SQLAlchemy emits for the mapped classes, and the catalog, pragma, query-plan and timing figures were observed against a database file produced by the application's own `create_all` on a scratch working directory, so they describe the file the shipped code creates. `requirements.txt:3` pins SQLAlchemy 2.0.38 while the probe environment had 2.1.6 installed; the DDL text and the SQLite-side behaviour quoted here are dialect-level and identical across those versions, and pool sizing is taken from section 6.1.4 rather than re-derived.


### 6.2.2 Entity-Relationship Model

The schema contains three entities and no join table. `Order` is the only associative entity, and because it carries its own payload (`quantity`, `total`) and has no parent order-header entity, it behaves as an **order line**: one order row represents exactly one product bought by one user. A multi-line order cannot be represented without a schema change.

| Entity | Table | Grain — one row is | Domain meaning |
|---|---|---|---|
| `User` | `users` | One registered shopper account | Identity (`name`), login handle (`email`), credential verifier (`password_hash`) |
| `Product` | `products` | One catalogue item | Display name, unit price, an on-hand counter (`stock`) |
| `Order` | `orders` | One product purchased by one user at one quantity | Purchase record with the amount charged (`total`) |

**Relationships and how they are enforced.**

| Relationship | Columns | Cardinality | Enforcement |
|---|---|---|---|
| `users` → `orders` | `orders.user_id` → `users.id` | One user to zero or more orders; each order has exactly one user | Declared `ForeignKey` (`models.py:21`) but not enforced by SQLite; guaranteed only by the existence check at `app.py:51` |
| `products` → `orders` | `orders.product_id` → `products.id` | One product to zero or more orders; each order references exactly one product | Declared `ForeignKey` (`models.py:22`) but not enforced; guaranteed only by the existence check at `app.py:52` |
| `users` ↔ `products` | — | None | No direct relationship exists |

**Diagram 6.2-1 — Entity-relationship diagram of the persisted schema** (indexed in 6.2.12):

```mermaid
erDiagram
    USERS {
        INTEGER id PK "rowid alias; ix_users_id is redundant"
        VARCHAR_80 name "NOT NULL"
        VARCHAR_160 email "NOT NULL, UNIQUE via ix_users_email, BINARY collation"
        VARCHAR_256 password_hash "NOT NULL, salt_hex dollar digest_hex, 97 chars"
    }
    PRODUCTS {
        INTEGER id PK "rowid alias; ix_products_id is redundant"
        VARCHAR_120 name "NOT NULL, not unique"
        FLOAT price "NOT NULL, REAL affinity, no CHECK"
        INTEGER stock "NOT NULL, Python-side default 0, no DDL DEFAULT, never decremented"
    }
    ORDERS {
        INTEGER id PK "rowid alias; ix_orders_id is redundant"
        INTEGER user_id FK "NOT NULL, REFERENCES users id, unenforced"
        INTEGER product_id FK "NOT NULL, REFERENCES products id, unenforced"
        INTEGER quantity "NOT NULL, no CHECK"
        FLOAT total "NOT NULL, snapshot of price times quantity"
    }
    USERS ||--o{ ORDERS : "user_id"
    PRODUCTS ||--o{ ORDERS : "product_id"
```

**Key design.** All three tables use a single-column surrogate integer primary key. In SQLite `INTEGER PRIMARY KEY` is an alias for the internal `rowid`, so identifiers are monotonic per table, allocated implicitly, and reused after the highest row is deleted — no sequence object, UUID or application-assigned key exists. The only natural key in the schema is `users.email`, which is protected by a `UNIQUE` index (`models.py:8`); `products.name` has none, so duplicate catalogue entries are permitted, and `orders` has no natural key at all, so nothing distinguishes two identical order rows submitted moments apart.

**Referential navigation is manual.** No `relationship()`, `backref` or `join()` appears anywhere in the repository. Relationships exist only as foreign-key columns plus the two handler lookups (`app.py:51-52`) and therefore:

- There is no lazy or eager loading, so no N+1 risk and also no object-graph navigation; a caller that wants the user behind an order must issue a second query, and `GET /orders/{order_id}` returns bare identifiers instead of nested objects.
- There are no cascades, no orphan policies and no `ondelete` clauses. Because enforcement is off (`PRAGMA foreign_keys = 0`), an order referencing a non-existent user or product commits without error; a probe inserting `user_id = 99999, product_id = 99999` succeeded. Through the published API no such row can be created — no delete endpoint exists for users or products — but any direct write to the file can create orphans freely.

**Derived and denormalized attributes.**

| Attribute | Derivation | Consequence |
|---|---|---|
| `orders.total` | Computed server-side as `round(product.price * payload.quantity, 2)` at `app.py:55-56`, never accepted from the client (`OrderCreate` in `schemas.py:13-16` carries only `user_id`, `product_id`, `quantity`) | The row is the record of what was charged; recalculating from current `products.price` later would not reproduce it if the price changed |
| `products.stock` | Client-supplied on create, defaulted to `0` in Python when omitted (`models.py:16`) | Decorative with respect to orders: `app.py:49-58` never reads, checks or decrements it, so an order neither reserves nor consumes inventory |
| `users.password_hash` | `salt_hex + "$" + digest_hex` from `security.py:3-6`, 97 characters for every row | The plaintext password exists only inside the request; the stored form is self-describing and carries its own salt |

**Concepts the model does not represent.** There is no order status or state machine, no `created_at`/`updated_at` on any table, no currency, no shipping address, no payment instrument, no cart, no category or SKU, no stock ledger, no soft-delete flag, no tenant or organisation column, and no attribution column other than `orders.user_id` — which is taken from the request body rather than from an authenticated identity (section 5.4.4). Each of those absences constrains what later sub-sections can report: retention cannot be time-based because no time is stored, and audit is impossible at the record level because nothing records who created a row or when.


### 6.2.3 Physical Schema and Data Models

The physical database is one file created by `Base.metadata.create_all` from the three mapped classes. Its catalog contains exactly three tables and four indexes — no views, no triggers, no `sqlite_sequence` row (no `AUTOINCREMENT` is used) and no stored procedures, which SQLite does not support.

| Physical property | Value | Effect on the design |
|---|---|---|
| File | `./shop.db`, 32,768 bytes when empty, created on first start | One file per running process working directory (`database.py:4`) |
| Page size | 4,096 bytes | Every row is far smaller than one page; no overflow pages and no large-object handling |
| Encoding | UTF-8 | Unicode storage is implicit; no collation is declared, so all text comparison is `BINARY` (case-sensitive) |
| Journal mode | `delete` (rollback journal) | Writers exclusive; no write-ahead log to ship or read from |
| Synchronous | `2` (`FULL`) | One `fsync` per commit — durability at the cost of per-write latency |
| Page cache | `-2000` (2 MiB) | SQLite caches pages in the process heap; no shared cache between processes |
| Auto-vacuum | `0` (off) | Freed pages are reused but the file never shrinks; no `VACUUM` runs anywhere |
| Object count | 3 tables, 4 indexes, 0 views, 0 triggers | The entire persistent contract is declared in `models.py:4-24` |

**`users` — one row per account.**

| Column | Declared type → affinity | DDL constraints | Notes |
|---|---|---|---|
| `id` | `INTEGER` → INTEGER | `PRIMARY KEY` (rowid alias) | Implicit, monotonic, reusable after top-row delete |
| `name` | `VARCHAR(80)` → TEXT | `NOT NULL` | Width unenforced; the real ceiling is `schemas.py:4` (`min_length=2, max_length=80`) |
| `email` | `VARCHAR(160)` → TEXT | `NOT NULL`, `UNIQUE` via `ix_users_email` | Case-sensitive uniqueness: `Case@Example.com` and `case@example.com` both insert successfully, and nothing in `app.py:26-28` normalizes case |
| `password_hash` | `VARCHAR(256)` → TEXT | `NOT NULL` | Always 97 characters (`salt_hex` + `$` + `digest_hex`), leaving 159 characters of headroom for a future algorithm prefix |

**`products` — one row per catalogue entry.**

| Column | Declared type → affinity | DDL constraints | Notes |
|---|---|---|---|
| `id` | `INTEGER` → INTEGER | `PRIMARY KEY` (rowid alias) | — |
| `name` | `VARCHAR(120)` → TEXT | `NOT NULL` | Not unique; a 500-character name was accepted and stored intact in a column declared `VARCHAR(120)` |
| `price` | `FLOAT` → REAL | `NOT NULL` | IEEE-754 binary float; `price > 0` is enforced only by `schemas.py:10`, so a direct insert of `-5.0` succeeds |
| `stock` | `INTEGER` → INTEGER | `NOT NULL` | The `default=0` at `models.py:16` is applied by SQLAlchemy in Python; the DDL has **no** `DEFAULT` clause, so any non-ORM insert must supply the column. `stock >= 0` exists only in `schemas.py:11` — a direct insert of `-3` succeeds |

**`orders` — one row per purchase, physically expressed as:**

```sql
CREATE TABLE orders (id INTEGER NOT NULL, user_id INTEGER NOT NULL,
  product_id INTEGER NOT NULL, quantity INTEGER NOT NULL, total FLOAT NOT NULL,
  PRIMARY KEY (id), FOREIGN KEY(user_id) REFERENCES users (id),
  FOREIGN KEY(product_id) REFERENCES products (id))
```

| Column | Declared type → affinity | DDL constraints | Notes |
|---|---|---|---|
| `id` | `INTEGER` → INTEGER | `PRIMARY KEY` (rowid alias) | The only handle the API exposes for an order (`app.py:60-64`) |
| `user_id` | `INTEGER` → INTEGER | `NOT NULL`, `FOREIGN KEY` → `users.id` | Index absent; foreign key unenforced |
| `product_id` | `INTEGER` → INTEGER | `NOT NULL`, `FOREIGN KEY` → `products.id` | Index absent; foreign key unenforced |
| `quantity` | `INTEGER` → INTEGER | `NOT NULL` | `>= 1` enforced only by `schemas.py:16`; no upper bound, so a single order can request any quantity regardless of `stock` |
| `total` | `FLOAT` → REAL | `NOT NULL` | Computed at `app.py:56` as `round(price * quantity, 2)`; stored as REAL, so the two-decimal rounding is a display convention rather than a fixed-point guarantee |

**Type affinity is the physical reality behind the declared types.** SQLite applies affinity rules rather than type enforcement, and the observed storage classes follow them exactly.

| Declared in `models.py` | Affinity | What SQLite actually enforces | Observed |
|---|---|---|---|
| `String(80/120/160/256)` | TEXT | Nothing about length; columns accept any length up to the global limit | `typeof(name)` returned `text` for a 500-character value |
| `Float` | REAL | Nothing about precision or scale; stores an 8-byte IEEE-754 value | `typeof(price)` and `typeof(total)` returned `real`; `0.1 + 0.2` evaluates to `0.30000000000000004` |
| `Integer` | INTEGER | Range of a signed 64-bit integer | `typeof(id)` returned `integer`; identifiers are rowids |
| (none) | — | Any column can hold any storage class despite its affinity | A text value in `stock` would be stored as text, not rejected |

**Consequences that shape the rest of this section.** Declared widths are documentation, so the schema is not a validation layer: every domain rule the shop has (`price > 0`, `stock >= 0`, `quantity >= 1`, name and password lengths, email syntax) lives in `schemas.py:3-16` and therefore applies only to HTTP callers, never to data written by a script, a restore or a repair. Because no column is nullable, partial or unknown facts cannot be recorded — a product cannot exist without a price, and an order cannot exist without a quantity. Money is a binary float, so `orders.total` is exact only to the two decimal places applied by `round()` at write time.


### 6.2.4 Indexes and Constraints

The database has four indexes, all created implicitly by `index=True` on a column. Three of them duplicate the primary key, and only one is ever chosen by the query planner.

```sql
CREATE UNIQUE INDEX ix_users_email ON users (email)
CREATE INDEX ix_users_id ON users (id)
CREATE INDEX ix_products_id ON products (id)
CREATE INDEX ix_orders_id ON orders (id)
```

**Index inventory.**

| Index | Definition and source | Unique | Planner behaviour and verdict |
|---|---|---|---|
| `ix_users_email` | `users(email)`, `models.py:8` | Yes | Chosen: `SEARCH users USING INDEX ix_users_email (email=?)` for the registration pre-check and the login lookup (`app.py:26`, `34`). The one index that earns its cost — it serves both the uniqueness rule and the only equality filter in the system |
| `ix_users_id` | `users(id)`, `models.py:6` | No | Never chosen. `INTEGER PRIMARY KEY` is a rowid alias, so `WHERE id = ?` reports `SEARCH users USING INTEGER PRIMARY KEY (rowid=?)`; a scan already returns rows in `ORDER BY id` order. Redundant |
| `ix_products_id` | `products(id)`, `models.py:13` | No | Never chosen. `SELECT * FROM products ORDER BY id` (`app.py:41`) reports `SCAN products`, and the rowid scan satisfies the ordering without help. Redundant |
| `ix_orders_id` | `orders(id)`, `models.py:20` | No | Never chosen. `GET /orders/{id}` (`app.py:62`) reports `SEARCH orders USING INTEGER PRIMARY KEY (rowid=?)`. Redundant |

**Access paths and query plans.** Plans were read from `EXPLAIN QUERY PLAN` on the application's own database file and re-confirmed on a 20,000-user / 50,000-order dataset after `ANALYZE`; the plan choices did not change with data volume.

| Access path | Caller | Plan | Index used |
|---|---|---|---|
| `users WHERE email = ?` | `app.py:26`, `app.py:34` | `SEARCH users USING INDEX ix_users_email (email=?)` | `ix_users_email` |
| `users WHERE id = ?` | `app.py:51` | `SEARCH users USING INTEGER PRIMARY KEY (rowid=?)` | rowid B-tree |
| `products WHERE id = ?` | `app.py:52` | `SEARCH products USING INTEGER PRIMARY KEY (rowid=?)` | rowid B-tree |
| `orders WHERE id = ?` | `app.py:62` | `SEARCH orders USING INTEGER PRIMARY KEY (rowid=?)` | rowid B-tree |
| `products ORDER BY id` | `app.py:41` | `SCAN products` | none, none needed |
| `orders WHERE user_id = ?` | no caller today | `SCAN orders` | none — index absent |
| `orders WHERE product_id = ?` | no caller today | `SCAN orders` | none — index absent |

Three conclusions follow. **(1) Three of the four indexes are dead weight**: every insert into `users`, `products` and `orders` maintains a B-tree that no statement consults, so write cost is paid for no read benefit. **(2) Foreign-key columns are unindexed**: `orders.user_id` and `orders.product_id` have no index, so any future per-user or per-product history query scans the whole `orders` table, and so would a referential-integrity check if enforcement were ever enabled. **(3) Nothing indexes `products.name`**, so no name lookup can be supported without a schema change.

**Constraint inventory — every declared and undeclared rule.**

| Constraint | Declared in | Enforced by | Behaviour on violation |
|---|---|---|---|
| Primary key on `users`, `products`, `orders` | `models.py:6`, `13`, `20` | SQLite rowid | Not reachable — identifiers are assigned by the database, never supplied by a caller |
| `NOT NULL` on all 14 columns | `models.py:4-24` | SQLite | `IntegrityError` with no handler, surfacing as `500` (section 5.4.3) |
| `UNIQUE (users.email)` | `models.py:8` | SQLite unique index | Sequential duplicate is caught first by the pre-check at `app.py:26` and returns `409`; a concurrent duplicate loses the race and raises `IntegrityError` → `500` |
| `FOREIGN KEY (orders.user_id) → users.id` | `models.py:21` | **Nothing** — `PRAGMA foreign_keys = 0` on every connection | Orphan order rows are accepted; the probe inserting `user_id = 99999` committed |
| `FOREIGN KEY (orders.product_id) → products.id` | `models.py:22` | **Nothing** — same pragma | Orphan order rows are accepted |
| `price > 0` | `schemas.py:10` only | Pydantic at the HTTP boundary | `422`; a direct insert of `-5.0` is stored |
| `stock >= 0` | `schemas.py:11` only | Pydantic | `422`; a direct insert of `-3` is stored |
| `quantity >= 1` | `schemas.py:16` only | Pydantic | `422`; no maximum, so quantity is unrelated to `stock` |
| `name` length 2–80 / 2–120 | `schemas.py:4`, `schemas.py:9` | Pydantic | `422`; `VARCHAR` widths enforce nothing |
| `email` syntax | `schemas.py:5` (`EmailStr`) | Pydantic | `422` |
| `password` length 8–128 | `schemas.py:6` | Pydantic | `422`; the stored hash is a fixed 97 characters |
| `CHECK` constraints of any kind | **Absent** | — | No database-level domain rule exists |
| `UNIQUE (products.name)` | **Absent** | — | Duplicate catalogue entries are permitted (`POST /products` is not idempotent) |
| `UNIQUE (orders.user_id, orders.product_id)` or an idempotency key | **Absent** | — | A retried `POST /orders` inserts a second identical order |

**Where each rule is actually enforced.** The schema is the weakest of the three layers available, which matters for any operation that does not pass through FastAPI.

| Rule | Database | HTTP layer (Pydantic) | Direct write to `shop.db` |
|---|---|---|---|
| Column presence | Yes (`NOT NULL`) | Yes | Yes |
| Primary key uniqueness | Yes | Not applicable | Yes |
| Email uniqueness | Yes (case-sensitive) | Pre-check gives `409` | Yes |
| Referential integrity | **No** | Handler `404` checks only | **No** |
| Value ranges (`price`, `stock`, `quantity`) | **No** | Yes | **No** |
| String lengths and formats | **No** | Yes | **No** |
| Cross-table consistency (`stock` vs `quantity`) | **No** | **No** | **No** |

The practical reading: the database protects column presence and one uniqueness rule and nothing else. Every other invariant recorded in 6.2.3 is a property of the request pipeline, so an import script, an administrative `ALTER`, a restore of an older file or a future second writer can all produce rows the application would never have created.


### 6.2.5 Data Flow, Storage and Retrieval

All persistence passes through a single, short stack: a handler receives a `Session` from `Depends(get_db)`, calls ORM methods on it, and the dependency closes it. Nothing bypasses this path — the repository contains no raw SQL (`text()`, `execute()` and literal `SELECT`/`INSERT` statements appear nowhere), no stored procedures, no views, no triggers and no full-text index.

| Layer | Object and configuration | Consequence |
|---|---|---|
| Request contract | `schemas.py:3-16` — `UserCreate`, `ProductCreate`, `OrderCreate` | Invalid bodies never reach a session |
| Unit of work | `SessionLocal` from `sessionmaker(autocommit=False, autoflush=False)` (`database.py:5`), one instance per request | No implicit flush or commit; handlers must call `commit()` explicitly |
| Identity map | `expire_on_commit` left at its default `True` | Every write is followed by a re-read of the row on first attribute access |
| Connection pool | `QueuePool`, `pool_size=5`, `max_overflow=10`, 30 s checkout timeout (section 6.1.4) | At most 15 concurrent database requests per process |
| Thread affinity | `connect_args={"check_same_thread": False}` (`database.py:4`) | Pooled connections may be used by any uvicorn worker thread |
| Driver and file | SQLAlchemy's pysqlite dialect over the standard library `sqlite3`, one file | In-process access, no socket, no network hop |

**Statements emitted per operation.** Counts are from an engine-level statement capture, and the totals include the re-read that `expire_on_commit` triggers after every write.

| Route | Statements in order | Tables | Transaction pattern |
|---|---|---|---|
| `POST /users` | `SELECT users WHERE email = ?` (pre-check) → `INSERT INTO users` → `SELECT users WHERE id = ?` | `users` | Read, then one write transaction with commit |
| `POST /login` | `SELECT users WHERE email = ?` | `users` | Read only; never commits |
| `GET /products` | `SELECT products … ORDER BY products.id` (no `LIMIT`) | `products` | Read only |
| `POST /products` | `INSERT INTO products` → `SELECT products WHERE id = ?` | `products` | One write transaction with commit |
| `POST /orders` | `SELECT users WHERE id = ?` → `SELECT products WHERE id = ?` → `INSERT INTO orders` → `SELECT orders WHERE id = ?` | `users`, `products`, `orders` | Two reads, then one write transaction with commit |
| `GET /orders/{order_id}` | `SELECT orders WHERE id = ? LIMIT ? OFFSET ?` | `orders` | Read only |

**Diagram 6.2-2 — Data flow from caller to persisted row** (indexed in 6.2.12):

```mermaid
flowchart LR
    subgraph Callers["Callers - anonymous, no identity asserted"]
        Browser["Browser UI<br/>static/app.js loads products"]
        ApiClient["API client<br/>curl or Swagger UI"]
    end

    subgraph Process["FastAPI process - one uvicorn worker"]
        Contract["Pydantic request contracts<br/>schemas.py"]
        Credential["Credential module<br/>security.py PBKDF2"]
        Writers["Write handlers<br/>POST users, products, orders"]
        Readers["Read handlers<br/>POST login, GET products, GET orders id"]
        UnitOfWork["Session per request<br/>autocommit False, autoflush False"]
        Pool["QueuePool<br/>5 plus 10 overflow connections"]
    end

    subgraph Store["shop.db - single SQLite file, journal_mode delete"]
        Users[("users")]
        Products[("products")]
        Orders[("orders")]
        EmailIdx["ix_users_email<br/>UNIQUE, consulted"]
        DeadIdx["ix_users_id, ix_products_id, ix_orders_id<br/>maintained, never consulted"]
    end

    Browser --> Contract
    ApiClient --> Contract
    Contract --> Writers
    Contract --> Readers
    Writers --> Credential
    Writers --> UnitOfWork
    Readers --> UnitOfWork
    Credential -->|"97-char salt and digest"| UnitOfWork
    UnitOfWork --> Pool
    Pool --> Users
    Pool --> Products
    Pool --> Orders
    Users --- EmailIdx
    Users -.-> DeadIdx
    Products -.-> DeadIdx
    Orders -.-> DeadIdx
```

**Transaction boundaries.** Every write handler performs exactly one commit, immediately after `db.add(...)`, and the dependency's `finally` block then closes the session (`database.py:10-13`). No handler calls `rollback()`, and no route spans more than one transaction, so the granularity of atomicity is a single HTTP request against a single row. `POST /orders` is the only operation that reads two tables before writing one, and it does so **outside** any locking that would prevent the referenced product's price from changing between the read and the insert — the `total` is computed from the value read moments earlier, and nothing re-validates it.

**The post-write `SELECT` is caused by expiry, not by `db.refresh()`.** Because `expire_on_commit` defaults to `True` and `database.py:5` does not override it, every committed instance is expired and reloaded on first attribute access. Capturing statements for the same insert with and without the explicit `db.refresh()` at `app.py:29`, `46` and `57` produced an identical pair (`INSERT` then `SELECT`), so removing the `refresh()` call would not reduce round trips — only setting `expire_on_commit=False` would.

**Retrieval characteristics.** Reads use the ORM `Query` API exclusively and are of two shapes: primary-key lookups (`app.py:51`, `52`, `62`) that resolve through the rowid B-tree, and one unfiltered, unpaginated, unordered-by-anything-but-id scan of the whole `products` table (`app.py:41`). No handler filters, sorts by another column, aggregates, or joins, so the schema's only equality predicate in practice is `users.email`. Responses serialize ORM instances directly — no `response_model` narrows them (`app.py:41-64`) — which makes the column list in `models.py` the wire contract as well as the storage contract.

**Sensitive-data flow.** The plaintext password travels from `UserCreate` into `security.hash_password` and never reaches the database: only the 97-character `salt_hex$digest_hex` string is written to `users.password_hash`, and `POST /login` recomputes PBKDF2 over the submitted plaintext and compares with `hmac.compare_digest` (`security.py:8-14`). By contrast, `users.name`, `users.email` and the whole of `orders` are stored in clear text with no column-level encryption, so anyone who can read the file can reconstruct every account and every purchase.


### 6.2.6 Migration and Versioning Strategy

The repository has **no migration system**. Schema evolution consists of exactly one operation — `Base.metadata.create_all(bind=engine)` at `app.py:11` — executed as an import-time side effect, and `create_all` is conditional by default: it checks for each table and index in `sqlite_master` and creates only what is missing. It never alters, renames or drops an existing object.

| Migration capability | Status | Evidence |
|---|---|---|
| Migration tool | Absent — no `alembic`, `migrate` or `version_table` anywhere; the pinned dependency set contains no migration library | `requirements.txt:1-7`; repository-wide search |
| Migration or revision files | Absent — no `migrations/`, `alembic.ini` or version directory | repository tree |
| Schema version marker | Absent — `PRAGMA user_version` is `0` and never written; the DDL has no version table | measured pragma |
| Provisioning step | Import-time `create_all`, idempotent per start, additive only | `app.py:11` |
| Data migration or backfill | Absent — no script, hook, seed or fixture exists | repository-wide search |
| Rollback / down-migration | Absent | — |
| Version coupling to the application | None — `FastAPI(title="Shop Demo API", version="1.0.0")` at `app.py:12` versions the API surface only | `app.py:12` |

**What a schema change actually does.** Because the only mechanism is additive, the effect of editing `models.py` depends on the kind of change, and it is decided per object by `create_all`'s existence check.

| Change to `models.py` | Effect on an existing `shop.db` | Resulting behaviour |
|---|---|---|
| Add a new table | Created on next start | Works; the new table starts empty |
| Add a new index | Created on next start | Works; the index is built over existing rows |
| Add a column to an existing table | **Not applied** — no `ALTER` is issued | Every query on that table selects the new column and raises `OperationalError: no such column`, surfacing as an unhandled `500` (section 5.4.3) |
| Rename a column | New name absent, old name retained | Same `no such column` failure; the old data becomes unreachable through the ORM |
| Change a column type or width | **Not applied** | No error, because SQLite does not enforce widths or types (6.2.3); the change is simply inert |
| Drop a column or table | **Not applied** | The removed mapping disappears from the ORM while the data remains in the file, accessible only by direct SQL |
| Change a constraint or add `CHECK` | **Not applied** | The rule is documented in code but absent from the database |

**The only recovery path the repository supports** is deleting `shop.db` and letting the next start recreate it, which is correct for a fresh state and destructive for a populated one. Any other change requires hand-written `ALTER TABLE` statements executed outside the application, against a file the application does not version, back up or lock. That gap is already recorded as F-011 in section 2.4.1 and as the provisioning finding in section 3.5.4; for database design the operative consequence is that **the schema has no compatibility contract at all** — a code release and a database file are assumed to match, and nothing checks that assumption.

**Versioning strategy, stated positively.** The schema version *is* the file: a `shop.db` created by an older `models.py` keeps the old structure forever, and a new one gets the current structure. There is no stamp to compare, no compatibility negotiation at startup and no upgrade path, so three situations are indistinguishable to the running process: an empty file just created, a file from an older release and a file from a newer release whose tables happen to match. Only the first is guaranteed correct.

**Operational coupling.** `Dockerfile:7` starts uvicorn directly with no entrypoint script, so the DDL runs on every container start against whatever `shop.db` the working directory holds. Because the image declares no volume (section 5.4.6), the common case is a fresh file, which is why the absence of migrations has gone unnoticed: the shipped deployment never upgrades a database, it recreates one. Test runs trigger the same path — `tests/test_api.py` and `tests/test_e2e.py` import `app`, so `create_all` runs in the pytest working directory too.

**What a change procedure would have to look like today**, in the absence of tooling:

| Step | Action required | Why the repository cannot do it |
|---|---|---|
| Capture | Copy `shop.db` aside before the release | No backup mechanism exists (6.2.9) |
| Apply | Run `ALTER TABLE` by hand for each changed column | `create_all` never alters |
| Backfill | Populate new columns for existing rows | No migration script or hook exists |
| Verify | Query the file directly to confirm structure | No schema check runs at startup |
| Roll back | Restore the copied file together with the older image | Nothing links an image version to a schema version |


### 6.2.7 Archival, Retention and Data Lifecycle

The data lifecycle is **insert-only**. No statement in the repository deletes or updates a row: the tree contains no `.delete()`, `.update()`, `DELETE` or `UPDATE`, the router exposes no `PUT`, `PATCH` or `DELETE` operation (`app.py:16-64`), and no table carries a soft-delete, status or version column.

| Entity | Delete path through the API | Update path through the API | Retention rule |
|---|---|---|---|
| `users` | None | None — even the password cannot be changed | None defined |
| `products` | None | None — price and stock are fixed at creation | None defined |
| `orders` | None | None | None defined |

**There is no archival or retention mechanism of any kind.**

| Capability | Status | Consequence |
|---|---|---|
| Time-based retention | Impossible as designed — no table has a timestamp column, so age cannot be computed from stored data | Nothing can be expired by age even with external tooling |
| `DELETE` / purge path | Absent — no endpoint, statement or job | Rows live as long as the file does |
| Archive or export | Absent — no dump, export endpoint, or file rotation | No copy leaves the file; `.gitignore:5` excludes `shop.db`, so version control is not an archive either |
| Scheduled maintenance | Absent — no scheduler, cron entry, background task or `VACUUM` | Freed pages are reused but the file never shrinks (`auto_vacuum = 0`) |
| Test-data lifecycle | Absent — no fixture, teardown or truncation; tests import `app`, which creates and uses `./shop.db` in the pytest working directory | Every test run permanently adds rows to the same file: `tests/test_e2e.py:8` generates a fresh `buyer-<uuid>@example.com` per run, so registers, products and orders accumulate without bound |
| Container discard | The only purge that exists | Removing the container discards all state (section 5.4.6) |

**Growth is unbounded in rows and in response size.** Nothing prunes any table, and the only bulk read — `GET /products` (`app.py:39-41`) — returns the entire catalogue with no `LIMIT`, offset or filter, so the more the shop is used, the larger every catalogue response becomes, while each individual row stays small enough to fit a single 4 KiB page. `orders` grows one row per purchase and is never summarised, so reporting totals require scanning the table each time (no index exists on either foreign-key column).

**Erasure and the referential trap.** A data-subject deletion request cannot be honoured through the published API at all. Performing it directly against the file has two hazards the schema does not mitigate: `PRAGMA foreign_keys = 0` means nothing blocks or cascades the removal of a user who has orders, so a `DELETE FROM users` leaves orphaned `orders` rows that still contain `user_id` values pointing at nothing; and because the deletion order is not enforced by anything, correctness depends on the operator deleting `orders` before `users` by hand. There is likewise no anonymisation path — the only identity fields (`users.name`, `users.email`) are stored in clear text and are joined to purchase history by `orders.user_id`.

**What a retention design would need, none of which exists today:** a timestamp column on each table (no temporal column is declared), a status or soft-delete flag (none is declared), a purge job or scheduled statement (no scheduler exists), an export format for archival (no serialisation beyond the default JSON responses), and a defined retention period for each entity (nothing in `README.md`, the code or the tests states one).


### 6.2.8 Caching Policy

There is **no application cache**. No Redis, Memcached, disk cache, `functools.lru_cache`, response middleware, HTTP cache header or ORM second-level cache appears anywhere in the repository, and no route returns a caching directive. Every read executes against the file.

| Cache | What it holds | Scope and eviction | Evidence |
|---|---|---|---|
| SQLAlchemy identity map | ORM instances already loaded in the current `Session` | One request; instances are expired on `commit()` and discarded when the dependency closes the session | `database.py:5`, `8-13` |
| SQLAlchemy compiled-SQL cache | Statement compilation output, never row data | Process-wide, keyed by statement structure | Engine internals; no configuration in `database.py:4` |
| SQLite page cache | 2 MiB of database pages (`cache_size = -2000`) | Per connection, LRU-evicted by SQLite | measured pragma |
| Operating-system page cache | File blocks | Host-managed, shared by all readers of the file | implied by `sqlite:///./shop.db` (`database.py:4`) |
| Browser HTTP cache | `static/app.js` and other `/static/*` assets, via `StaticFiles` `ETag`/`Last-Modified` | Client-managed | `app.py:13` |
| JSON response cache | **None** — no `Cache-Control`, `ETag` or `Expires` on any API response, and no proxy sits in front | Not cached | `app.py:16-64` |

**Only the incidental layers are present**, and none of them caches query results across requests. The identity map is a correctness feature, not a performance one: within `POST /orders` the `User` and `Product` objects loaded at `app.py:51-52` are reused from the map for the insert, and because `autoflush=False` (`database.py:5`) nothing is flushed until the explicit `commit()`. After that commit, `expire_on_commit=True` discards the loaded state, so the follow-up read of the inserted row is served from the database, not from memory (6.2.5).

**Consequences.**

- `GET /products` performs a fresh full-table scan on every call (`app.py:41`); with no cache tier and no pagination, both the query cost and the response size scale with the catalogue on each request.
- `POST /login` recomputes PBKDF2 at 120,000 iterations on every attempt (`security.py:5`), roughly 20 ms of CPU per call (section 5.4.5); a credential cache does not exist, by design or otherwise.
- Repeated `GET /orders/{order_id}` calls each perform a rowid lookup; SQLite's page cache makes that cheap, but nothing avoids the round trip.
- No invalidation logic exists anywhere, which is the compensating advantage: there is no stale-read class of bug, because there is nothing to go stale.

**What adding a cache would require**, stated as design constraints the current schema imposes: any cache of catalogue or order data needs an invalidation trigger, and the schema provides none — no `updated_at` column, no version column and no change feed, so invalidation would have to be event-driven from the write handlers at `app.py:43-47` and `app.py:49-58` or time-based with an accepted staleness window. Correctness is helped by the fact that the two tables a cache would target (`products`, `orders`) are append-only in this system, so only `products` is a meaningful cache candidate while any product update path remains absent.


### 6.2.9 Partitioning, Replication and Backup Architecture

None of the three exists. The data tier is one embedded file written by one process, and the design deliberately excludes every mechanism that would require a second copy or a second writer.

| Capability | Status | Evidence |
|---|---|---|
| Table or range partitioning | Absent — the whole schema is three B-trees in one file; SQLite offers no partition DDL and no `ATTACH` is used | `database.py:4`; `sqlite_master` |
| Sharding or federation | Absent — the URL is a literal relative path with no shard key, routing table or second engine | `database.py:4` (the only URL in the tree) |
| Read replicas | Absent — no second engine, no replica URL, no balancing logic | repository-wide search |
| Log shipping or change data capture | Absent, and impossible as configured — `journal_mode` is `delete`, so there is no write-ahead log to ship | measured pragma |
| Standby or failover node | Absent — `Dockerfile:7` starts one process and declares no peer | `Dockerfile:1-7` |
| Backup job, script or dump | Absent — no `.backup`, `VACUUM INTO`, `dump`, cron entry or export endpoint | repository-wide search |
| Persistent volume | Absent — no `VOLUME` instruction, so `shop.db` lives in the container's writable layer | `Dockerfile:1-7` |
| Data in version control | Absent by policy — `shop.db` is ignored | `.gitignore:5` |

**Diagram 6.2-3 — Replication architecture: what ships versus what a second instance would produce** (indexed in 6.2.12):

```mermaid
flowchart TB
    subgraph Shipped["Shipped topology - no replication"]
        Load["Callers<br/>browser, curl, Swagger UI"]
        Proc["Single uvicorn process<br/>one writer"]
        Journal["Rollback journal<br/>journal_mode delete, synchronous FULL"]
        File[("shop.db<br/>container writable layer, no volume")]
        Load --> Proc
        Proc -->|"one commit at a time"| File
        Proc --> Journal
        Journal --> File
    end

    subgraph ReplicaReality["If a second replica were started today"]
        RepA["Replica A"]
        RepB["Replica B"]
        FileA[("shop.db A - isolated catalogue")]
        FileB[("shop.db B - isolated catalogue")]
        Shared[("one shop.db on a shared volume")]
        LockFail["Writers block 5 s<br/>then database is locked, surfaced as 500"]
        RepA --> FileA
        RepB --> FileB
        RepA -.->|"only if a volume were mounted"| Shared
        RepB -.->|"only if a volume were mounted"| Shared
        Shared -.-> LockFail
    end

    subgraph Absent["Never present in this repository"]
        WAL["Write-ahead log stream"]
        Standby["Standby node"]
        Ship["Log shipping or CDC agent"]
        Backup["Backup artefact or snapshot"]
        Snapshot[("recoverable copy")]
        Backup -.-> Snapshot
    end
```

**What durability does exist.** The rollback journal plus `synchronous = FULL` gives per-commit crash consistency: a process killed mid-transaction leaves the journal to undo the partial write, and committed rows survive a crash. That is the full extent of the fault-tolerance design. The recovery point is the last successful commit; the recovery time is however long a process restart takes; but there is no artefact to restore *from* if the container's writable layer is lost, so the durability guarantee ends at the container boundary. Sections 6.1.5 and 5.4.6 record the same position from the resilience and disaster-recovery angles; the database-design reading is that **replication factor is one and backup frequency is zero**.

**Failure modes and their data effect.**

| Failure | Data effect | Recovery path in the repository |
|---|---|---|
| Process crash or killed container | Committed rows durable; in-flight transaction rolled back | Restart; `create_all` finds the tables present and changes nothing |
| Container removed or replaced | All rows lost with the writable layer | None — restart produces an empty, correctly shaped database |
| Host disk loss or file corruption | All rows lost, or a partial file that fails on open | None |
| Two processes sharing one file | Writers block for 5 s and then raise `database is locked`, surfacing as `500` | None; avoid by running one instance |
| Concurrent writers in one process | Serialized behind the single write lock | Automatic; each request waits, bounded by the 5 s busy timeout |

**Why a shared volume is not a replication strategy here.** Mounting one `shop.db` into several containers gives them a common file but not a replication protocol: SQLite coordinates through file locks, and the measured outcome of a competing writer is a five-second wait followed by `database is locked` (section 6.1.5). Because `journal_mode` stays `delete`, there is no WAL for readers to consult independently of the writer, so read scaling across processes is unavailable too.

**Options a backup architecture would have to choose between**, each blocked by something the repository does not have:

| Option | How it would work with this schema | Blocker today |
|---|---|---|
| Offline file copy | Copy `shop.db` while no process holds it | No maintenance window, scheduler or runbook exists |
| Online backup from the process | SQLite's backup API or `VACUUM INTO` invoked by application code | No code path and no endpoint; would need a new dependency-free module |
| WAL plus log shipping | Enable `journal_mode = WAL`, ship the log to another host | `database.py:4` sets no pragma; no shipper exists |
| Volume snapshot | Snapshot the filesystem holding the file | `Dockerfile:1-7` declares no volume, so there is nothing to snapshot |


### 6.2.10 Performance Optimization

Performance behaviour is set by four facts: three raw values per row, seven total statements across the whole API, one writer, and Python-side credential hashing that dominates every write to `users`.

**Optimizations that are present.**

| Pattern | Where | Effect |
|---|---|---|
| Rowid primary-key lookup | `app.py:51`, `52`, `62` report `SEARCH … USING INTEGER PRIMARY KEY (rowid=?)` | Point reads cost one B-tree descent, the fastest access SQLite offers |
| Equality index on the hot filter | `ix_users_email` serves both `POST /login` and the `POST /users` pre-check (`app.py:26`, `34`) | Login and duplicate detection avoid a table scan |
| No joins and no lazy loading | No `relationship()` or `join()` in the tree | No N+1 query class exists; a handler's statement count is fixed |
| Rejection before database work | `schemas.py:3-16` runs inside FastAPI before the handler body | Invalid requests never check out a connection |
| Connection reuse | `QueuePool` (5 + 10, 30 s timeout) created once at import | No connection is opened per request; SQLite connections are cheap but not free |
| Single-round-trip list read | `app.py:41` fetches the whole catalogue in one statement | No per-row query loop |
| Bounded statement shapes | Every query is a primary-key or single-predicate lookup, or one unfiltered scan | No query in the system can degenerate into a nested loop |

**Optimizations that are missing, with the measured cost of each.**

| Issue | Evidence | Effect |
|---|---|---|
| Unbounded, unpaginated list read | `app.py:41` — no `LIMIT`, offset or filter | Latency and payload grow linearly with catalogue size on every call |
| Three redundant indexes | `ix_users_id`, `ix_products_id`, `ix_orders_id` are never chosen by the planner (6.2.4) | Every insert maintains three extra B-trees for no read benefit |
| Four statements per order | `SELECT users` → `SELECT products` → `INSERT orders` → `SELECT orders` (captured) | Two reads that a join would collapse, plus a re-read forced by `expire_on_commit` |
| No index on foreign-key columns | `orders.user_id`, `orders.product_id` | Any per-user or per-product query scans the table |
| Per-row commit with full `fsync` | one commit per request, `synchronous = FULL` | 4.05 ms median per `add + commit + refresh`, i.e. roughly 247 writes per second |
| No bulk path | no `add_all`, no `executemany`, no batch endpoint | The 177× advantage of batching (below) is unavailable to any client |
| Credential hashing on the request thread | `security.py:5`, 120,000 PBKDF2 iterations | ~20 ms of CPU per registration or login (section 5.4.5), dominating write latency for `users` |
| No statement timeout | no `timeout`/`busy_timeout` configuration in `database.py:4` beyond SQLite's 5 s default | A contended write waits 5 s and then fails; a slow read holds its connection until it finishes |

| Measured operation | Result | Interpretation |
|---|---|---|
| `add` → `commit` → `refresh`, one row | 4.05 ms median (~247 rows/s) | The per-request pattern used by all three write handlers |
| `add_all` of 2,000 rows in one commit | 45.7 ms (~43,768 rows/s) | Batching is ~177× faster per row on the same file |
| Statement capture for one `POST /orders` | 4 statements | 2 reads, 1 write, 1 post-commit re-read |
| Writer blocked by an open reader transaction | failed after 5.00 s with `database is locked`; succeeded in 4.8 ms once the reader released | A lingering read session blocks every writer for the busy timeout |

**Connection pooling.** `database.py:4` passes only `connect_args={"check_same_thread": False}`, so the driver applies SQLAlchemy's file-SQLite default: `QueuePool` with `pool_size=5`, `max_overflow=10` and `pool_timeout=30` seconds (section 6.1.4 and the vendor documentation cited in 6.2.13). There is no `pool_recycle`, no `pool_pre_ping` and no per-request connection. Because the pool is created at import and bound to a single file, its 15-connection ceiling is the concurrency budget for the whole process: the 16th concurrent database request waits on checkout and then raises `sqlalchemy` `TimeoutError` as an unhandled `500`. Sessions are not held beyond the request — the dependency closes them in a `finally` block (`database.py:10-13`) — which is what keeps 15 connections sufficient for a demo workload.

**Read/write splitting is absent and would be blocked by the current configuration.** Every statement, read or write, goes through the same engine to the same file, and `journal_mode` is `delete`, so there is no configuration in which readers consult an independent structure. The measured consequence of concurrency within the shipped design is asymmetric: a reader that holds an open transaction (which the app does for the whole duration of any database-backed handler) blocks a writer for the full 5 s busy timeout and then causes `database is locked`, while a reader can still read during another connection's uncommitted write and is only excluded during the brief exclusive phase at commit. Enabling WAL would remove the reader-blocks-writer case and is the single highest-leverage change available; it requires one pragma and no schema change.

**Batch processing is absent from the application.** Each request inserts exactly one row (`app.py:29`, `46`, `57`), no endpoint accepts an array, and no code path uses bulk insertion. The measured 43,768 rows/s bulk figure shows the capability exists in the driver, so a bulk path would be a code change with no schema impact — but it would also collide with the missing idempotency and uniqueness constraints noted in 6.2.4, since a bulk endpoint amplifying retries would amplify duplicates too.


### 6.2.11 Compliance Considerations

The repository implements **no compliance programme**, and the README states the boundary directly: `README.md:36` — "Authentication is simplified for test-fixture purposes; do not use this demo for real customer data". What follows records the controls that do exist and the specific gaps a compliance review would raise, because the schema itself is what makes several of them unfixable without a design change.

**Data retention rules.** None are defined. Every table is insert-only, no table carries a timestamp, and no purge path exists (6.2.7). The only retention boundary the system enforces is the lifetime of the container: state disappears when the container is replaced. That is not a retention policy but the absence of durable storage (section 5.4.6).

**Backup and fault tolerance policies.** None are defined. Replication factor is one, backup frequency is zero, and no recovery point or recovery time objective is stated anywhere in the repository (6.2.9, section 5.4.6). Crash consistency — rollback journal plus `synchronous = FULL` — protects a committed row from a process crash, but it cannot protect it from loss of the container's writable layer.

**Privacy controls.**

| Control | Status | Detail |
|---|---|---|
| Password confidentiality | Present | PBKDF2-HMAC-SHA256, 120,000 iterations, a fresh 16-byte salt per password, constant-time comparison, plaintext never persisted (`security.py:3-14`); malformed stored hashes fail closed to `401` |
| Credential agility | Absent | The stored form is `salt_hex$digest_hex` with no algorithm identifier and no iteration count, and `verify_password` hard-codes 120,000 (`security.py:11`); raising the cost would invalidate every existing hash rather than allow a gradual rehash |
| Encryption at rest | Absent | `shop.db` is a plain file; anyone with filesystem access reads every name, email, hash and order without a credential |
| Encryption in transit | Absent | The image serves plain HTTP on port 8000 with no TLS terminator declared (`Dockerfile:7`) |
| Data minimisation | Partial | Only `name`, `email`, a password verifier and purchase lines are stored — no address, payment, phone or date of birth — but `users.email` and `users.name` are stored in clear text and linked to purchase history by `orders.user_id` |
| Pseudonymisation or masking | Absent | Identifiers are direct and nothing is masked in storage or in responses |
| Erasure (right to delete) | Absent | No delete endpoint or statement; a direct `DELETE` leaves orphaned orders because foreign keys are unenforced and no cascade exists (6.2.7) |
| Access or export of one's own data | Absent | No endpoint lists a user's orders or returns an account; `GET /orders/{order_id}` returns any order to any caller (section 5.4.4) |
| Consent or purpose records | Absent | No consent, purpose or lawful-basis column exists |

**Audit mechanisms.**

| Mechanism | Status | Consequence |
|---|---|---|
| Audit or history table | Absent — three tables, none append-only-by-trigger and none recording a change log | No record of who changed what, because nothing is ever changed |
| Temporal attribution | Absent — no `created_at` or `updated_at` column | The time of a registration or purchase cannot be recovered from the data at all |
| Actor identity | Absent — all eight routes are anonymous and `orders.user_id` comes from the request body (`app.py:50-57`) | A stored order proves only which id the caller claimed, not who placed it |
| Application logging | Absent — no logging, logger or `print` anywhere (section 5.4.2) | Domain outcomes such as `409`, `401` and `404` leave no trail; only uvicorn's access line records a request |
| Database triggers for change capture | Absent | No mechanism could capture direct writes outside the application either |

**Access controls.** SQLite offers no roles, grants or users: the only database-level control is file-system permission on `shop.db`, and the image runs as root with no `USER` instruction (`Dockerfile:1-7`). At the application layer every route is anonymous (section 5.4.4), so the practical access model is that **any caller can read any order by identifier** (`app.py:60-64` performs a primary-key lookup with no ownership check) and **any caller can create an order for any `user_id`** (`app.py:49-58` accepts the field from the body). Table-level authorization, row-level security and column masking do not exist in any layer.

| Compliance concern | Current state | Design change required to address it |
|---|---|---|
| Retention and deletion of personal data | Impossible through the API; manual SQL risks orphaned orders | Delete or anonymise endpoints, plus a cascade or explicit multi-table delete |
| Auditability of access to orders | No actor, no timestamp, no log | Timestamp columns, authenticated identity, an audit table and request logging |
| Confidentiality of stored personal data | Plain file, plain HTTP, root process | Encryption at rest, TLS termination, a non-root user and a volume |
| Recoverability of personal data | No backup, no restore path | Any backup mechanism from 6.2.9 plus a tested restore procedure |
| Password strength governance | Cost and format are fixed in code with no algorithm identifier | A versioned hash format so cost can be raised without invalidating rows |


### 6.2.12 Required Diagrams

All three diagram classes the section requires are Mermaid.js sources embedded in the sub-sections above, each captioned with an identifier.

| Diagram | Required class | Location | What it establishes |
|---|---|---|---|
| 6.2-1 | Database schema diagram (ERD) | 6.2.2 | The three entities and their 14 columns with declared types, key and constraint annotations, the two optional-to-many relationships, and which indexes are maintained but never consulted |
| 6.2-2 | Data flow diagram | 6.2.5 | The single persistence path — caller, Pydantic contract, credential module, session unit of work, pool, and the three tables — with the consulted and dead indexes drawn distinctly |
| 6.2-3 | Replication architecture | 6.2.9 | The shipped single-writer topology with no replication, and the two outcomes of adding a second instance: isolated per-container files, or a shared file that converts writers into `database is locked` failures |

**Two views the design does not need a diagram for.** A partitioning diagram is omitted because no partitioning exists: one file, one table space, three B-trees (6.2.9). A cache-topology diagram is omitted because no cache tier exists: the only caches are the session identity map, SQLite's 2 MiB page cache, the operating-system page cache and the browser's asset cache (6.2.8). Drawing either would document an absence already stated in its sub-section.

**Related views in adjacent sections, not repeated here:** the component boundary diagram and the request-interaction sequence in sections 6.1.2 and 6.1.3, the session-to-file sequence diagram in section 3.5.3, and the error-handling flow in section 5.4.7.


### 6.2.13 References

- `models.py` — the entire schema declaration: the three mapped classes and their tables (`User` lines 4-9, `Product` lines 11-16, `Order` lines 18-24), the four `index=True` indexes and the `UNIQUE` constraint on `users.email` (lines 6, 8, 13, 20), the Python-side `stock` default (line 16), and the two declared `ForeignKey` columns (lines 21-22).
- `database.py` — the engine URL and `check_same_thread=False` (line 4), the `sessionmaker(autocommit=False, autoflush=False)` factory whose `expire_on_commit` default drives the post-write re-read (line 5), and the `get_db` generator that opens one session per request and closes it in `finally` (lines 8-13).
- `app.py` — the import-time `create_all` DDL side effect (line 11), the version literal on the app object (line 12), the eight routes, the pre-check that turns a unique violation into `409` (line 26), the two referential lookups behind `POST /orders` (lines 51-52), the server-computed order total (lines 55-56), and the unpaginated catalogue read (line 41).
- `schemas.py` — the only domain-rule enforcement in the system: `price > 0` (line 10), `stock >= 0` (line 11), `quantity >= 1` (line 16), name and password lengths (lines 4, 6, 9) and `EmailStr` (line 5), plus the absence of a total or idempotency field in `OrderCreate` (lines 13-16).
- `security.py` — PBKDF2-HMAC-SHA256 with a 16-byte salt and 120,000 iterations, the `salt_hex$digest_hex` storage format (lines 3-6), and the fail-closed verification with the hard-coded iteration count (lines 8-14).
- `requirements.txt` — the seven exact pins, including SQLAlchemy 2.0.38 (line 3) and the absence of any migration, driver or cache library.
- `Dockerfile` — single-stage image, `COPY . .`, `EXPOSE 8000`, and the one-worker `CMD` (line 7) with no `USER`, `VOLUME` or `HEALTHCHECK`, which fixes the file's location, its durability and the replica hazard.
- `README.md` — the demo-fixture purpose (line 4) and the "do not use this demo for real customer data" boundary (line 36); also the source of the unresolved merge-conflict markers at lines 1, 37 and 39.
- `.gitignore` — line 5 excludes `shop.db`, establishing that no data artefact is versioned and therefore that version control is not an archival path.
- `tests/test_api.py` — imports `app`, so the suite triggers `create_all` against the working-directory database (lines 1-4); asserts the `422` produced before any database work (lines 9-11).
- `tests/test_e2e.py` — the register → login → product → order → retrieve flow against the real file (lines 7-19), including the per-run unique buyer at line 8 that makes test data accumulate without bound.
- `static/app.js` — the only in-repository client of the database-backed API: a same-origin `fetch("/products")` (line 5), cited in the data flow diagram.
- `tests/` — folder containing the two test modules above; no `conftest.py`, fixture or in-memory override exists, which is why test runs write to `./shop.db`.
- [web] SQLite, *Foreign Key Support* and *Pragma statements supported by SQLite* (https://www.sqlite.org/foreignkeys.html, https://www.sqlite.org/pragma.html) — confirmed that foreign-key enforcement is off by default and must be enabled separately on every connection, which is the basis for treating the declared keys as unenforced.
- [web] SQLite, *Datatypes In SQLite*, *Quirks, Caveats, and Gotchas* and the *FAQ* (https://www.sqlite.org/datatype3.html, https://www.sqlite.org/quirks.html, https://www.sqlite.org/faq.html) — confirmed the affinity rules that map `VARCHAR(n)` to TEXT and `FLOAT` to REAL, and that length arguments in parentheses are neither enforced nor truncated.
- [web] SQLAlchemy 2.0 documentation, *Describing Databases with MetaData* and *Working with Database Metadata* (https://docs.sqlalchemy.org/en/20/core/metadata.html, https://docs.sqlalchemy.org/en/20/tutorial/metadata.html) — confirmed `create_all` defaults to `checkfirst=True` and never alters existing tables, migrations being delegated to a separate tool such as Alembic.
- [web] SQLAlchemy 2.0 documentation, *Session API* and *Session Basics* (https://docs.sqlalchemy.org/en/20/orm/session_api.html, https://docs.sqlalchemy.org/en/20/orm/session_basics.html) — confirmed `expire_on_commit` defaults to `True`, so every commit expires instances and forces the reload observed after each write.
- [web] SQLAlchemy 2.0 documentation, *SQLite* dialect, *Connection Pooling* and *Engine Configuration* (https://docs.sqlalchemy.org/en/20/dialects/sqlite.html, https://docs.sqlalchemy.org/en/20/core/pooling.html, https://docs.sqlalchemy.org/en/20/core/engines.html) — confirmed file-based SQLite uses `QueuePool` with `pool_size=5`, `max_overflow=10` and `pool_timeout=30` in 2.0, producing the 15-connection ceiling.


## 6.3 Integration Architecture

### 6.3.1 Applicability Determination and Integration Landscape

**External-system integration is not applicable to this system. Inbound API integration is.**

The repository contains no third-party service, no partner endpoint, no message broker, no API gateway and no outbound client of any kind: `app.py` imports only FastAPI, SQLAlchemy's `Session` and four local modules (lines 1-9), and a repository-wide search for `requests`, `httpx`, `aiohttp`, `smtplib`, `socket`, `boto3`, `redis`, `celery`, `kafka`, `rabbit`, `amqp`, `sqs`, `webhook`, `grpc`, `graphql`, `oauth`, `jwt`, `bearer` and `api_key` over all thirteen tracked files returns exactly two hits — the six `Depends(get_db)` injections in `app.py` and the `httpx==0.28.1` test-only pin in `requirements.txt`. There is therefore no external system contract, no gateway to configure and no third-party failure mode to document.

That verdict does not make the whole section inapplicable, because the repository does publish an integration surface and does cross a process boundary. Eight HTTP operations are exposed for arbitrary clients (`app.py:16-64`), one bundled browser client consumes them (`static/app.js:5-7`), an OpenAPI document is served for tooling (`/openapi.json`), and durable state crosses into a separate artefact, the `shop.db` file (`database.py:4`). Those four surfaces are the subject of this section; every outward-facing integration category is recorded as absent, with the evidence that proves it.

| Integration surface | Direction | Mechanism | Evidence |
|---|---|---|---|
| Bundled browser UI | Inbound | Same-origin `fetch("/products")`, JSON in, JSON rendered as text | `static/app.js:1-9`, `templates/index.html:4` |
| Arbitrary HTTP clients | Inbound | HTTP/1.1, JSON bodies, 8 operations | `app.py:16-64` |
| API tooling and consoles | Inbound | Auto-generated OpenAPI 3.1 document and its HTML viewers | `app.py:12`, probed `/openapi.json`, `/docs`, `/redoc` |
| Durable state | Process → file | SQLAlchemy over the embedded `sqlite3` library, one `shop.db` | `database.py:4-5`, `models.py:4-24` |
| Verification harness | In-process | `TestClient` dispatches ASGI calls with no socket | `tests/test_api.py:1-4`, `tests/test_e2e.py:1-5` |
| Third-party services | None | No outbound client, no credential, no configurable endpoint | Keyword search, `requirements.txt` |

| Required area | Status | What exists instead |
|---|---|---|
| API design | Present but minimal | 8 operations with Pydantic-validated bodies; no authentication, authorization, rate limit or versioning |
| Message processing | Absent | Synchronous request/response only; no event, queue, stream or batch construct |
| External systems | Absent | One browser-side CDN fetch for the documentation consoles; nothing else leaves the client |
| API gateway | Absent | The container publishes port 8000 directly with no proxy, ingress or TLS terminator |

**Why the shape is this narrow.** `README.md:4` states the artefact's purpose: a "Compact FastAPI + SQLite sample shop application for repository scanning and test-generation validation… a demo fixture, not production-ready commerce software." A fixture needs one command to start and one file to hold state, so every integration point that would normally require a credential, a network peer or an operational contract is deliberately absent. The corresponding structural facts are that the entire runtime is five modules in one process started by a single `CMD` (`Dockerfile:7`), that no module reads `os.environ`, `getenv`, `dotenv` or a settings object (repository-wide search returns no match), and that the database URL is the string literal `"sqlite:///./shop.db"` (`database.py:4`). An integration that cannot be configured cannot be pointed at an external system.

**Three invariants govern every boundary crossing in this system**, and each is directly observable in the tree:

1. **No credential crosses a boundary outward.** Nothing is transmitted to a peer, because there is no peer; the only secret-shaped value the system handles, `users.password_hash`, is stored as `salt_hex$digest_hex` (`models.py:9`, `security.py:6`) and never returned by any handler — `POST /users` responds with `id`, `name` and `email` only (`app.py:30`).
2. **No message leaves the process.** Every interaction is a caller waiting on a response on the same TCP connection. There is no producer, consumer, subscriber, scheduler or background task anywhere; the only `addEventListener` and `await` in the tree are the browser's click handler and its `fetch` (`static/app.js:1-7`).
3. **The only state shape that crosses a boundary is an untyped JSON encoding of the tables.** No handler declares a `response_model` (no match anywhere in the tree), so responses are ORM rows serialized by FastAPI's default encoder (`app.py:41`, `47`, `58`, `64`). `models.py` is simultaneously the storage schema and the wire contract — the reason a column rename is a breaking API change, documented in 6.3.2.5.

Integration topology is therefore three hops at most, and only one of them is a network hop:

```mermaid
flowchart LR
    subgraph Untrusted["Client side - outside the system boundary"]
        Browser["Browser<br/>templates/index.html + static/app.js"]
        Tool["HTTP client<br/>curl, Swagger UI, ReDoc, SDK"]
    end

    subgraph Proc["One uvicorn process - HTTP/1.1, port 8000, plaintext"]
        Api["FastAPI app object<br/>app.py:12 - 8 operations"]
        Docs["Documentation consoles<br/>/docs, /redoc, /openapi.json"]
    end

    subgraph Store["Local artefact - no network protocol"]
        File[("shop.db<br/>SQLite, journal_mode=delete")]
    end

    Cdn["jsDelivr and Google Fonts<br/>browser-fetched UI assets"]

    Browser -->|"HTTP GET /products"| Api
    Browser -->|"HTTP GET /"| Api
    Tool -->|"HTTP 8 operations"| Api
    Tool -->|"HTTP GET"| Docs
    Browser -.->|"only when /docs is opened"| Cdn
    Api -->|"SQLAlchemy over sqlite3"| File
```

The dotted edge is the only third-party contact in the entire architecture, and it originates in the user's browser rather than in the application (6.3.4.1). Every other arrow is inbound. The system is a provider of one HTTP API and a consumer of nothing.


### 6.3.2 API Design

The integration contract is eight operations on one transport, generated from decorators and Pydantic models. Nothing between the socket and the handler modifies the exchange: `app.py` registers no middleware, no exception handler, no router prefix, no `response_model` and no security dependency (verified by search for `add_middleware`, `middleware`, `exception_handler`, `APIRouter`, `include_router`, `response_model`, `dependencies=`, `lifespan`, `on_event`). What an integrating client sees is therefore exactly FastAPI 0.115.12's default behaviour over uvicorn 0.34.0's default protocol handling, shaped by the eight function bodies in `app.py:16-64`.

#### 6.3.2.1 Protocol Specifications

One protocol, one port, no negotiation. `Dockerfile:7` starts `uvicorn app:app --host 0.0.0.0 --port 8000` with no `--ssl-*`, `--http`, `--root-path` or `--limit-concurrency` flag, so the process binds plaintext TCP 8000 and serves whatever uvicorn's default protocol handler provides.

| Property | Value | Evidence |
|---|---|---|
| Application protocol | HTTP/1.1 only; no HTTP/2 and no ALPN | uvicorn 0.34.0 enumerates only `auto`, `h11`, `httptools`, all HTTP/1.1 parsers |
| Parser in the shipped image | `httptools`, selected by `--http auto` because `uvicorn[standard]` installs it | `requirements.txt:2`, uvicorn `protocols/http/auto.py` |
| Transport security | None — plaintext HTTP; `is_ssl` is `False` because no certificate is configured | `Dockerfile:7`, uvicorn `Config.is_ssl` |
| Process concurrency | One worker, one process | `Dockerfile:7`, uvicorn `Config.workers` default `1` |
| Media type in and out | `application/json`; HTML for `GET /`; `text/javascript` for static assets | Applies to all eight routes; measured response headers |
| Alternative representations | None — `Accept: application/xml` still returns `application/json` | Measured |
| Compression | None — no `GZipMiddleware` is installed | No middleware registered |
| CORS | None — `OPTIONS /products` with an `Origin` header returns 405 with no `access-control-*` headers | Measured |
| WebSocket upgrade | None — no route accepts an upgrade, though the `websockets` library is installed by the extra | `app.py:16-64` |
| Trailing-slash handling | `GET /products/` returns 307 to `/products` | Starlette `redirect_slashes` default; measured |
| Undeclared methods | `PUT`/`DELETE /products`, `GET /orders`, `GET /users` return 405 | Measured |
| Body size limit | None declared; no `Content-Length` cap, proxy or limit flag | `Dockerfile:7`, `app.py` |

| Operation | Purpose | Success | Failure statuses the code can return |
|---|---|---|---|
| `GET /` | Serve the HTML shell | 200 `text/html` | None |
| `GET /health` | Liveness constant `{"status": "ok"}` | 200 | None |
| `POST /users` | Register a user | 201 `{id, name, email}` | 409, 422 |
| `POST /login` | Verify a credential | 200 `{message, user_id}` | 401, 422 |
| `GET /products` | List the whole catalogue | 200 JSON array | None |
| `POST /products` | Create a catalogue entry | 201 product row | 422 |
| `POST /orders` | Create an order | 201 order row | 404 (user), 404 (product), 422 |
| `GET /orders/{order_id}` | Retrieve one order | 200 order row | 404, 422 (non-integer path) |

**Wire conventions that constrain an integrator.** Request bodies must be `application/json`: a `text/plain` body and a malformed JSON body both produce 422 rather than 400 or 415 (measured). Path parameters are typed by signature (`order_id: int`), so `GET /orders/not-an-int` returns 422 with `type: int_parsing` (measured). No route declares query parameters, and undeclared ones are ignored rather than rejected — `GET /products?limit=1` returns the entire table and `GET /products?foo=bar` returns 200 (measured). Responses are fully materialised before they are sent; there is no streaming response, no long-poll, no server-sent event and no `Content-Range` or pagination header. The only caching primitive in the system is the `ETag` Starlette emits for the static mount (`/static/app.js`).

**One transport fact matters most for integration: the channel is plaintext.** Credentials in `POST /users` and `POST /login` bodies (`schemas.py:3-6`) cross the network unencrypted, and there is no redirect-to-HTTPS, HSTS header or TLS terminator anywhere in the repository. Any client that requires confidentiality must supply encryption at a layer this repository does not contain.

#### 6.3.2.2 Authentication Methods

No authentication mechanism is in force on any route. The only credential-handling code is the password verification inside `POST /login`, and it issues no artefact a client could present on a later request.

| Mechanism | Present | Evidence |
|---|---|---|
| API key | No | No key header is read; no key appears in the tree |
| HTTP Basic / Digest | No | No credential header is parsed by any handler |
| Bearer token or JWT | No | `Authorization: Bearer nonsense` on `GET /products` returns 200 (measured) |
| Session cookie | No | `POST /login` returns no `Set-Cookie` header (measured) |
| OAuth2 / OIDC / SAML | No | OpenAPI `components.securitySchemes` is absent; `/docs/oauth2-redirect` is an unused framework default page |
| Mutual TLS | No | No TLS layer exists |
| Password verification | Yes, non-issuing | `POST /login` re-derives PBKDF2 and compares digests (`app.py:34-37`, `security.py:8-14`) |

**What `POST /login` actually does.** It looks the user up by email, verifies the submitted password against the stored `salt_hex$digest_hex`, and returns `{"message": "Login successful", "user_id": <id>}` with status 200 (`app.py:32-37`). Failure returns 401 `{"detail": "Invalid credentials"}`. The successful response carries no token, no expiry, no cookie and no session identifier, and nothing in the database records that a login happened — so the endpoint is a credential check, not an authentication gateway. A client that calls it gains no capability it did not already have.

**Two contract defects an integrator will hit.** First, `POST /login` is bound to `UserCreate` (`app.py:33`), so the login body must include a `name` of at least two characters even though the handler never reads it: `{"email": "...", "password": "..."}` returns 422 on `body.name` (measured). Second, because no identity is established, the `user_id` in an `POST /orders` body (`schemas.py:13-16`) is an unverified claim about who the caller is; the handler only checks that the referenced row exists (`app.py:51-53`).

**Credential storage is local and reasonably configured**, which bounds the integration risk to transport rather than storage: PBKDF2-HMAC-SHA256 with a 16-byte `os.urandom` salt and 120,000 iterations, a fresh salt per call, constant-time comparison, and fail-closed handling of malformed stored values (`security.py:3-14`). The plaintext password is required to be 8-128 characters with no complexity rule (`schemas.py:6`).

#### 6.3.2.3 Authorization Framework

There is no authorization framework: no subject, no role, no scope, no policy, no ownership check and no tenant boundary exists in the codebase. `app.py` contains six `Depends(get_db)` declarations and no other dependency (lines 25, 33, 40, 44, 50, 61), so no route can even observe who is calling.

| Route | Caller identity needed | What is actually enforced | Evidence |
|---|---|---|---|
| `GET /products` | None | Nothing; the full catalogue is public | `app.py:39-41` |
| `POST /products` | None | Nothing; any anonymous caller can write the catalogue | `app.py:43-47` |
| `POST /users` | None | Uniqueness of email only, against a 409 | `app.py:26-27` |
| `POST /login` | Credentials in the body | Correct password for the supplied email, against a 401 | `app.py:34-36` |
| `POST /orders` | None | That the referenced user and product rows exist, against 404s | `app.py:51-54` |
| `GET /orders/{order_id}` | None | Existence of the row only | `app.py:60-64` |
| `GET /`, `GET /health` | None | Nothing | `app.py:16-22` |

**Consequence: order records are readable by enumeration.** Because `GET /orders/{order_id}` filters on the identifier alone and takes the caller's identity from nowhere, any client can read any order by iterating integers; the response includes `user_id`, `product_id`, `quantity` and `total` (`models.py:18-24`, `app.py:64`). The system therefore has no object-level authorization, and the only barrier to bulk disclosure is the absence of a list endpoint — `GET /orders` returns 405 (measured).

**No administrative surface exists.** Nothing distinguishes a privileged caller, so there is no route that only some callers may use, no write that is gated more tightly than any other, and no audit record of who performed one. Section 5.4.4 records the resulting application-wide authorization posture; this section records only its integration consequence: a client of this API cannot be granted, scoped or revoked access, because the API has no concept of a client.

#### 6.3.2.4 Rate Limiting Strategy

No rate limiting, quota, admission control or backpressure mechanism exists. No status the code can produce is 429 or 503 (the only statuses are 200, 201, 401, 404 and 409 from `app.py:16-64`, plus the framework's 307, 405, 422 and 500), and no middleware, counter, bucket or store for counters appears in the tree.

| Control | Present | Observable consequence |
|---|---|---|
| Per-client request quota | No | An unlimited number of requests is accepted per connection and per client |
| Concurrent-request cap | No | The `CMD` sets no `--limit-concurrency`, so uvicorn admits requests until the threadpool and pool are exhausted |
| Request-size cap | No | Bodies are bounded only by the client's willingness to send them |
| Payload-value sanity limits | No | `POST /orders` with `quantity: 1000000000` returns 201 and writes a corresponding `total` (measured) |
| `Retry-After` or throttling contract | No | No response header or status exists to signal throttling to a client |

**The only implicit brake is computational cost.** Every `POST /users` and `POST /login` performs PBKDF2-HMAC-SHA256 at 120,000 iterations (`security.py:5`), measured in section 6.1.4 at roughly 19.95 ms per hash; an unauthenticated caller can therefore consume a core's worth of hashing at roughly 50 attempts per second, and the endpoints that carry that cost are reachable without any identity. The concurrency ceilings that end up throttling such a caller are the framework defaults documented in 6.1.4 — 40 anyio worker threads and 15 pooled SQLite connections — and they manifest as latency and eventual 500s, never as a 429.

For an integrating client this means there is no throttling contract to honour and no negotiated backoff to implement. It also means the system offers no defence against a retry storm from an integrating client, because nothing distinguishes a retry from a first attempt: no operation accepts an idempotency key (`schemas.py:3-16` has no such field), and two identical `POST /orders` calls produce two rows with distinct ids (measured).

#### 6.3.2.5 Versioning Approach

Versioning is declarative only. `app.py:12` passes `title="Shop Demo API", version="1.0.0"`, and that string appears solely as `info.version` in the generated OpenAPI document — no URL, header, media type or negotiation mechanism carries it.

| Mechanism | Present | Evidence |
|---|---|---|
| Version in the URL path | No | `/v1/products` and `/api/products` both return 404 (measured) |
| Version in a request header | No | No handler reads a version or `Accept-Version` header |
| Version in the media type | No | `Accept` is ignored; `application/json` is unconditional (measured) |
| Version in the OpenAPI document | Yes, as metadata | `info.version` is `1.0.0`; nothing enforces it |
| Deprecation policy, sunset headers, changelog | No | No `Deprecation`, `Sunset` or `Link` header; no changelog file in the tree |
| Backward-compatibility guarantee | No | Nothing constrains a schema change |

**The de facto contract is the ORM model, and that makes every schema edit a breaking change.** Because no handler declares a `response_model`, response bodies are the tables themselves (`app.py:41`, `47`, `58`, `64`): renaming `products.price` in `models.py:15`, adding a column, or changing `Float` to another type alters what every client receives with no version boundary to absorb it. Request bodies are versioned no better, since `schemas.py` is consumed directly by the handlers with no compatibility layer.

**What an integrator can rely on instead of a version.** Two things, both literal: the exact dependency pins (`fastapi==0.115.12`, `uvicorn[standard]==0.34.0`, `sqlalchemy==2.0.38`, `pydantic[email]==2.10.6`, `jinja2==3.1.5` in `requirements.txt:1-7`), which fix the framework behaviour the contract depends on, and the field names in `models.py:4-24`. There is no negotiated stability promise beyond those, and deploying a changed schema means redeploying the whole process, since `Base.metadata.create_all` runs at import (`app.py:11`) with no migration tool in the tree.

#### 6.3.2.6 Documentation Standards

Documentation is entirely framework-generated. Because `app.py:12` overrides none of FastAPI's documentation settings, three default endpoints are live — all confirmed 200: `/openapi.json` serving an OpenAPI **3.1.0** document, `/docs` serving Swagger UI, `/redoc` serving ReDoc, plus the unused `/docs/oauth2-redirect` helper. `README.md:23` advertises the console ("API docs at http://127.0.0.1:8000/docs"), making it the documented entry point for integrators.

| Documentation artefact | Status | Gap an integrator notices |
|---|---|---|
| Operation list and paths | Complete | All 8 operations present with correct methods |
| Request body schemas | Complete | `UserCreate`, `ProductCreate`, `OrderCreate` with constraints (`minLength`, `exclusiveMinimum`, `minimum`) |
| Validation-error schema | Complete | `HTTPValidationError` and `ValidationError` are generated |
| Response schemas | Empty | Every JSON operation documents its body as `{}` — no `response_model` exists anywhere |
| Declared error responses | Partial | Only 422 (and 200/201) are documented; the 401, 404 and 409 the handlers raise appear nowhere |
| `servers` (base URL) | Absent | The document has no host or base path; clients must be told the address out of band |
| Tags, summaries, descriptions | Absent | Operations are untagged and carry only their function names |
| Security schemes | Absent | `components.securitySchemes` does not exist, correctly reflecting that nothing is protected |
| Examples | Absent | No request or response examples anywhere |
| Committed spec snapshot | Absent | No OpenAPI file, changelog or API guide in the tree |

**The documentation is honest about what it can generate and silent about everything a client most needs.** The two absences that matter most are the empty response schemas and the undeclared error statuses: a schema-driven client generated from this document will type every success response as an empty object and will not know that 401, 404 or 409 must be handled, nor that a 500 can arrive with a different content type (6.3.3.5). The request side is the opposite — request bodies, constraints and the 422 envelope are complete enough to generate typed clients.

**The prose documentation is thin and partly corrupted.** `README.md` supplies run and test commands, a feature list and a suggested scan scope, but it also carries unresolved merge-conflict markers at lines 1, 37 and 39 introducing a competing heading (`# proactive_insight_testing_2411`), so only the text between them describes the system. No Python module carries a docstring or an endpoint description, and the repository contains no `docs/` folder, no changelog, and no written API guide. Section 3.4.2 records the browser-side consequence: opening `/docs` or `/redoc` makes the client fetch Swagger UI (`cdn.jsdelivr.net/npm/swagger-ui-dist@5`), ReDoc (`redoc@next`) and Google Fonts, so the console requires internet access from the browser.


### 6.3.3 Message Processing

**Message processing is not applicable to this system.** There is no message broker, no queue table, no producer, no consumer, no scheduler, no stream, no batch job and no event construct of any kind. Every interaction the system performs is a caller that sends one HTTP request and blocks for its response, and every state change is one row written inside one request-scoped transaction.

The evidence is exhaustive rather than selective. A search of all thirteen tracked files for `celery`, `redis`, `kafka`, `rabbit`, `amqp`, `sqs`, `sns`, `queue`, `worker`, `schedul`, `stream`, `websocket`, `event`, `batch`, `hook` and `BackgroundTasks` returns no application match; the only hits in the entire tree are `addEventListener` and `await fetch` in `static/app.js:1-7`, which are browser DOM and HTTP calls, not message processing. The dependency manifest (`requirements.txt:1-7`) contains no messaging client, and `app.py` imports nothing beyond FastAPI, SQLAlchemy's `Session` and four local modules.

The five required areas are therefore recorded as absent with the construct that stands in their place, and the one genuinely load-bearing subject — how failures travel back to an integrating client — is documented in full in 6.3.3.5.

#### 6.3.3.1 Event Processing Patterns

No event-driven pattern exists: no domain event is named, emitted, published or consumed, there is no event log or outbox table, and no component reacts to a state change made by another. `models.py:4-24` declares three entity tables and no event, audit or history table.

| Pattern | Present | What exists instead |
|---|---|---|
| Publish/subscribe | No | Handler returns its result to the caller of that same request |
| Domain events and listeners | No | Business rules are executed inline in the handler body |
| Outbox or change-data-capture | No | The commit is the end of the request, not the start of another step |
| Event sourcing or audit trail | No | Rows are updated in place; no history of changes is kept |
| Competing consumers or fan-out | No | One process, one worker, one synchronous path per request |

**One piece of event-like reasoning is present, and it is deliberate.** `POST /orders` computes `total = round(product.price * quantity, 2)` and stores that value on the order row (`app.py:55-56`), rather than recomputing it from the current product price on read. The order therefore captures the price at the moment of purchase, so a later catalogue price change does not alter historical totals. The same handler never decrements `products.stock` (`models.py:16` is written only by `POST /products`), so no inventory event, reservation or compensation exists — the catalogue's `stock` field is descriptive data, not a resource the ordering path consumes. Any real inventory integration would have to introduce the first event, lock or compensation step in the system.

**The only asynchronous seam in the architecture is outside the process.** The browser's click handler resolves its own promise and renders whatever arrives (`static/app.js:1-9`); nothing on the server side is deferred, queued or retried.

#### 6.3.3.2 Message Queue Architecture

No queue exists in any form: no broker connection, no client library, no queue or job table, no producer or consumer function, no dead-letter destination, no visibility timeout and no delivery guarantee to reason about.

| Queue concern | Status | Evidence |
|---|---|---|
| Broker or transport | None | No messaging client in `requirements.txt`; no connection string in the tree |
| Queue, topic or subscription | None | Three entity tables only (`models.py:4-24`) |
| Producer and consumer | None | Eight synchronous handlers; no worker entry point |
| Retry, backoff, dead-letter | None | No retry loop, no attempt counter, no failure table |
| Delivery semantics | Not applicable | The HTTP response is the only delivery |

**What serves as the durable buffer is the database file itself.** A committed row in `shop.db` is the only record that a request ever succeeded, and a caller that loses its response has no way to ask the system what happened other than to query for the resulting row — which is possible only for orders, through `GET /orders/{order_id}` (`app.py:60-64`), and not for users or products, whose creation responses are the only copy of the assigned id beyond the table itself (no `GET /users` or `GET /products/{id}` route exists; `GET /users` returns 405, measured). There is no status resource, no reconciliation endpoint and no message identity a client could use to deduplicate.

#### 6.3.3.3 Stream Processing Design

No stream processing exists. The system produces no unbounded or incrementally delivered data: no server-sent events, no chunked streaming response, no WebSocket route, no long-poll, no tail-follow of the database, and no consumer group, offset, window, watermark or exactly-once consideration anywhere in the tree.

Every response is fully materialised before transmission — the handlers return Python objects and FastAPI encodes them, and no handler returns a generator, `StreamingResponse`, `FileResponse` or async iterator. The largest payload the system can produce is the entire product table in one body (`app.py:41`, `ORDER BY id`, no limit), whose size grows linearly with catalogue rows and which cannot be paged, since no route accepts `limit`, `offset`, `cursor` or `since` parameters (undeclared query parameters are ignored — `GET /products?limit=1` returns every row, measured).

The only continuously readable artefact is `shop.db` itself, which an external tool could open directly; nothing in the repository does so, and that file is excluded from version control (`.gitignore:5`). Any consumer that tails it would be reading the internal storage of a running process rather than a supported interface, with no schema stability guarantee beyond 6.3.2.5.

#### 6.3.3.4 Batch Processing Flows

No batch workflow exists: no scheduler, cron entry, timer, worker loop, job queue, bulk endpoint, import, export, reconciliation or data-retention task. Nothing in the repository runs on a schedule, and `Dockerfile:7` starts one server process with no companion process.

| Batch-shaped construct | What it is | Why it is not batch processing |
|---|---|---|
| `Base.metadata.create_all(bind=engine)` | One-shot DDL at import (`app.py:11`) | Runs once per process start; no data, no iteration, no schedule |
| `GET /products` full-table read | Whole-catalogue response (`app.py:41`) | A single synchronous read; the client receives everything at once, unpaged |
| `pytest -v` | Three test functions run sequentially (`README.md:27`) | A developer command, never part of the runtime |
| `pip install -r requirements.txt` | Image build step (`Dockerfile:3-4`) | Build-time only, outside the running system |

**Writes are strictly one row per transaction.** `POST /users`, `POST /products` and `POST /orders` each add exactly one entity and commit once (`app.py:29`, `46`, `57`); there is no bulk-create route, no `bulk_save_objects`, no executemany path and no multi-row import. Because `POST /orders` neither decrements stock nor verifies it, no nightly reconciliation job is required to repair inventory, and because nothing is ever deleted through the API, no purge or archival task exists either. The consequence for an integrating client is that any volume operation must be a client-side loop of individual requests, each of which pays a full PBKDF2 or transaction cost, with no server-side batch affordance.

#### 6.3.3.5 Error Handling Strategy

Error handling is the one integration behaviour with real structure, and it has exactly three layers: Pydantic rejects malformed input before a handler runs, the handler raises an explicit `HTTPException` for four known domain conditions, and everything else escapes to the framework as a 500. There is no `try` block, no `except` clause, no `@app.exception_handler`, no middleware and no explicit `rollback()` anywhere in `app.py` (verified by search), so the HTTP response is the complete and only error record a client receives.

| Failure class | Status | Body the client receives | Evidence |
|---|---|---|---|
| Invalid body, malformed JSON, wrong content type | 422 | `{"detail": [ {type, loc, msg, input, ctx} ]}` | `schemas.py:3-16`, measured |
| Non-integer path parameter | 422 | Same `detail` array with `type: int_parsing` | Measured |
| Unknown route or trailing-slash variant | 404 / 307 | `{"detail": "Not Found"}` / empty with `Location` | Measured |
| Undeclared method on a known path | 405 | `{"detail": "Method Not Allowed"}` | Measured |
| Duplicate email, sequential | 409 | `{"detail": "Email already registered"}` | `app.py:26-27` |
| Wrong password or unknown email | 401 | `{"detail": "Invalid credentials"}` | `app.py:35-36` |
| Unknown user, product or order | 404 | `{"detail": "<entity> not found"}` | `app.py:53-54`, `63` |
| Duplicate email, concurrent | **500** | `text/plain` — `Internal Server Error` | `app.py:26-29`, measured |
| Database locked or unavailable | **500** | `text/plain` — `Internal Server Error` | `database.py:4`, section 6.1.5 |
| Any other unhandled exception | **500** | `text/plain` — `Internal Server Error` | Framework default |

**The envelope is consistent for every 4xx and inconsistent for 5xx.** Statuses 401, 404, 405 and 409 all return a JSON object with a string `detail`; 422 returns the same key with an array of field-level objects; but the 500 path returns `text/plain; charset=utf-8` with the literal body `Internal Server Error` (measured on nine of ten concurrent duplicate-email submissions). A client that parses `response.json()` unconditionally will raise on a server error before it can inspect the status code, which is the single most consequential defect an integrator must code around.

**Two failure modes are reachable from ordinary client behaviour, not from infrastructure faults.** The first is the non-atomic duplicate-email check: `POST /users` reads for an existing email and then inserts (`app.py:26-29`) without a transaction guard or a caught `IntegrityError`, so concurrent registrations of one address fail the loser at the database's `UNIQUE` constraint (`models.py:8`) — measured at 1 success and 11 server errors across twelve parallel attempts, and 9 of 10 in a second run. An integrating client that retries registrations in parallel will see 500s where 409 is the truthful answer. The second is write-lock contention: the engine passes no `timeout` (`database.py:4`), leaving `sqlite3`'s 5000 ms busy timeout in force (measured `busy_timeout=5000`), after which an `OperationalError` also escapes as a 500 rather than as a 503 or a retry signal.

**Nothing compensates, retries or records.** No handler retries a failed statement, exposes a request or correlation identifier, writes a log line (uvicorn's access log is the only record of the request line and status), or converts a database fault into a domain error. Transaction scope is still safe — the dependency closes the session in a `finally` block (`database.py:8-13`), so a failed write is discarded and the connection is returned to the pool — but the failure is invisible to the system beyond the status code the client receives.

**Retry behaviour an integrating client must implement itself**, derived from 6.3.3.1 and 6.1.3: reads (`GET /health`, `GET /products`, `GET /orders/{id}`) are safe to retry; `POST /users` is safe because the sequential duplicate guard returns 409, but only if retries are serialised; `POST /products` and `POST /orders` are **not** idempotent and will duplicate rows on retry, since no operation accepts an idempotency key and two identical order submissions produce two distinct orders with two distinct ids (measured). A 500 carries no indication of whether the write committed, so an integrating client cannot distinguish a retryable transport fault from a completed side effect.


### 6.3.4 External Systems

**The system integrates with no external system.** It calls no partner API, holds no third-party credential, reads no endpoint configuration, and contains no interface for a legacy system, no gateway configuration and no external service contract. `app.py` imports only framework and local modules (lines 1-9), `requirements.txt` lists seven packages of which every one is a framework, server or test tool, and no module reads `os.environ`, `getenv` or `dotenv` (repository-wide search returns no match), so there is not even a configuration point at which an external endpoint could be introduced without a code change.

One third-party contact does exist, and it is browser-side rather than application-side: the documentation consoles. Everything else in this sub-section is a record of absence, and the absences are what an integrator needs in order to know the system will not call out, authenticate to anything, or accept a callback.

#### 6.3.4.1 Third-Party Integration Patterns

| Pattern | Present | Evidence |
|---|---|---|
| Outbound REST/SOAP client | No | No `requests`, `httpx`, `aiohttp`, `urllib` or `socket` import in application code |
| Webhook or callback receiver | No | Eight routes, none accepting an external event payload |
| OAuth/OIDC client or identity provider | No | No `oauth`, `jwt`, `jose` or `passlib` reference; credentials verified locally |
| Payment, tax, shipping or inventory provider | No | No such route, table, key or URL in the tree |
| Email, SMS or notification provider | No | No `smtplib`; no template beyond the shell page |
| Cloud SDK, object storage or managed queue | No | No `boto3`, `google-cloud` or `azure` dependency or reference |
| Analytics, APM or error reporting | No | No SDK, no metrics endpoint, no logging statement |
| Secrets or configuration service | No | No environment read; `.env` is only a `.gitignore` entry (line 6), never loaded |

**The single third-party fetch in the architecture is the API console's assets.** Because `app.py:12` overrides none of FastAPI's documentation defaults, a browser that opens `/docs` or `/redoc` loads them from public CDNs. Measured against this build, the pages reference `https://cdn.jsdelivr.net/npm/swagger-ui-dist@5/swagger-ui-bundle.js` and the matching CSS for Swagger UI, `https://cdn.jsdelivr.net/npm/redoc@next/bundles/redoc.standalone.js` for ReDoc, Google Fonts stylesheet `https://fonts.googleapis.com/css?family=Montserrat...|Roboto...`, and `https://fastapi.tiangolo.com/img/favicon.png`.

Three constraints follow, and they are the only third-party integration risks in the system: the console stops working without internet access from the browser; the asset versions float (`swagger-ui-dist@5` and `redoc@next` are major-version and moving-tag references, not pins), so the console's rendering can change without any change to this repository; and the server itself never resolves those URLs, so a network-restricted deployment still serves the JSON API and `/openapi.json` normally. Section 3.4.2 records the same dependency from the third-party-services perspective.

**Adding a real integration would be new construction, not configuration.** With no HTTP client dependency, no settings surface and no outbound code path, a third-party integration requires a new package in `requirements.txt`, a new configuration mechanism (which does not exist), a handler or background path to invoke it, and an error-mapping strategy — none of which the current error model (6.3.3.5) can express, since it has no retry, timeout or compensating action.

#### 6.3.4.2 Legacy System Interfaces

No legacy interface exists. The system speaks JSON over HTTP and nothing else; it imports no file, exports no file, exchanges no fixed-width record, mounts no share, opens no socket other than its HTTP listener, and connects to no database server — SQLite is a library linked into the process, not a peer with its own protocol.

| Legacy interface type | Present | Evidence |
|---|---|---|
| SOAP/WSDL, EDI, fixed-width or CSV exchange | No | No parser, sample file or schema in the tree |
| FTP/SFTP, file drop or shared directory | No | No transfer code, no mounted path, no watched directory |
| Mainframe bridge, message switch or RPC stub | No | No client, stub or protocol dependency |
| Foreign RDBMS link (ODBC, JDBC, database link) | No | One SQLAlchemy URL, `sqlite:///./shop.db` (`database.py:4`) |
| Batch import or scheduled reconciliation | No | No scheduler or job exists (6.3.3.4) |

**The only persisted interchange artefact is the database file, and it is not an interface.** `shop.db` is created at runtime in the process working directory (`database.py:4`) and excluded from version control (`.gitignore:5`); no endpoint exports or imports it, no backup or dump routine exists, and nothing in the repository reads it except the application itself. A legacy system could only be reached by pointing an external tool at that file, which would couple it to the internal schema described in section 6.2 with none of the stability guarantees an interface would provide (6.3.2.5).

#### 6.3.4.3 API Gateway Configuration

No gateway, reverse proxy, ingress controller, service mesh or TLS terminator is configured, because no infrastructure definition exists in the repository: there is no compose file, no Kubernetes or Helm manifest, no NGINX or Traefik configuration, no `*.tf` file and no CI workflow. The delivery artefact is one container image that publishes the application port directly (`Dockerfile:6-7`: `EXPOSE 8000`, `CMD uvicorn app:app --host 0.0.0.0 --port 8000`).

| Gateway function | Present | What exists instead |
|---|---|---|
| Reverse proxy or ingress | No | The container binds `0.0.0.0:8000` and is reached directly |
| TLS termination | No | Plaintext HTTP; uvicorn `is_ssl` is `False` (measured) |
| Routing, path prefix or host rules | No | No `root_path`, no proxy rewrite; `/v1/*` and `/api/*` both 404 (measured) |
| Authentication or authorization offload | No | No gateway and no in-app authorization to offload (6.3.2.3) |
| Edge rate limiting or WAF | No | No policy exists anywhere (6.3.2.4) |
| Request/response transformation | No | Responses are ORM rows encoded as-is; no schema layer to transform at |
| Health-based routing | No | No `HEALTHCHECK` in the image; `/health` returns a constant without probing the database |

**The proxied-deployment behaviour is worth stating precisely, because it is the first thing a gateway would change.** In uvicorn 0.34.0, `proxy_headers` defaults to `True` but `forwarded_allow_ips` defaults to `127.0.0.1` (measured on the pinned version). `Dockerfile:7` sets neither, so a proxy on a different address will have its `X-Forwarded-Proto`, `X-Forwarded-For` and `X-Forwarded-Host` ignored: the 307 redirect Starlette emits for a trailing-slash request (`GET /products/` → `/products`) will be built from the proxy hop rather than the public host (measured `Location` is absolute, not relative), and the client address in uvicorn's access log will be the proxy's. `root_path` is also empty (measured), so a gateway that mounted the application under a path prefix such as `/shop` would need `--root-path` added to the `CMD`, which the image does not have.

**There is therefore no edge layer to document, and nothing in the repository prevents or requires one.** Any gateway an operator supplies is an external addition whose behaviour is defined outside this codebase, and section 3.6.5 records the deployment gap in full.

#### 6.3.4.4 External Service Contracts

No external service contract exists — no third-party schema, no SLA, no quota, no credential, no callback agreement and no protocol binding to any system outside this repository. The contracts that matter here are the ones this system **publishes** to its consumers, because those are the interfaces an integrator depends on.

| Published contract | Counterparty | Enforced by | Gap |
|---|---|---|---|
| HTTP API, 8 operations, JSON | Any client; the bundled UI | Pydantic inbound only; no `response_model` | Responses untyped in the OpenAPI document (6.3.2.6) |
| OpenAPI 3.1 document at `/openapi.json` | Swagger UI, ReDoc, code generators | Generated at app construction | No `servers`, no tags, no error responses documented |
| `shop.db` relational schema | Any tool opening the file directly | None | Unsupported, unversioned, excluded from the repository |
| Dependency pins | The deployment environment | `requirements.txt:1-7` (all `==`) | Extras' transitive packages unpinned |

**The bundled client is the only party whose expectations are visible in code, and it expects very little.** `static/app.js:5-8` issues `fetch("/products")`, treats any non-2xx as an error without parsing the body, pretty-prints the parsed JSON into a text node with `JSON.stringify(..., null, 2)`, and on any failure writes `Unable to load products: <message>`. It assumes a JSON array, does not validate the field names, sets no timeout, performs no retry, and uses the same-origin path with no base URL. Because it renders with `textContent` rather than `innerHTML`, the payload is displayed literally and never interpreted as markup — the client is safe against content injection but blind to any schema change.

**The documentation consoles consume the second contract, and they consume it with the same looseness.** Swagger UI and ReDoc render whatever the OpenAPI document declares, and because that document declares empty response schemas and no security schemes, a generated client from it will type success bodies as empty objects while correctly handling only 200/201/422 responses. The published contract is accurate about the request side and silent about the response side — the practical constraint an integrating team must plan for.


### 6.3.5 Integration Flow Diagrams

Three integration flows exist, one per client type, and each terminates at the same eight operations. The diagrams below are the Mermaid.js sources; every arrow, status code and branch corresponds to a line in `app.py`, `static/app.js` or `templates/index.html`, and the statuses shown were confirmed against the running application.

**Diagram 6.3-1 — End-to-end integration flow: two client types, one process, one file**

```mermaid
flowchart TB
    subgraph Clients["Client side - outside the trust boundary"]
        Browser["Browser<br/>templates/index.html + static/app.js"]
        ApiClient["API client<br/>curl, generated SDK, Swagger UI"]
    end

    subgraph Edge["No gateway, no TLS - direct TCP 8000"]
        Server["uvicorn 0.34.0<br/>HTTP/1.1, one worker, plaintext"]
    end

    subgraph App["FastAPI app object - app.py:12"]
        Validate["Request validation<br/>schemas.py:3-16"]
        Handlers["Eight synchronous handlers<br/>app.py:16-64"]
        Cred["PBKDF2 hash and verify<br/>security.py:3-14"]
        Session["Session per request<br/>get_db, database.py:8-13"]
    end

    subgraph Store["Local artefact"]
        Db[("shop.db<br/>SQLite file")]
    end

    Browser -->|"GET / and /static/app.js"| Server
    Browser -->|"GET /products"| Server
    ApiClient -->|"JSON request, 8 operations"| Server
    Server --> Validate
    Validate -->|"invalid body, 422"| Server
    Validate --> Handlers
    Handlers --> Cred
    Handlers --> Session
    Session --> Db
    Handlers -->|"2xx JSON or 4xx detail"| Server
    Session -.->|"database fault, 500 text/plain"| Server
    Server -->|"response"| ApiClient
```

The only branch that bypasses validation is the dotted one: a fault inside the session reaches the client as a plain-text 500 with no JSON envelope (6.3.3.5).

**Diagram 6.3-2 — Key integration flow: the full commerce sequence end to end**

This is the flow the repository's own end-to-end test exercises (`tests/test_e2e.py:7-19`), with the branches each handler can take added from `app.py`.

```mermaid
sequenceDiagram
    autonumber
    participant C as Integrating client
    participant A as uvicorn and router
    participant V as Pydantic schema
    participant H as Handler in app.py
    participant S as Session from get_db
    participant D as shop.db

    C->>A: POST /users with name, email, password
    A->>V: build UserCreate
    V-->>C: 422 detail array when a field is invalid
    V->>H: create_user(payload, session)
    H->>D: SELECT users WHERE email
    alt email already registered
        H-->>C: 409 Email already registered
    else new email
        H->>H: hash_password, PBKDF2 120000
        H->>D: INSERT user, COMMIT, refresh
        H-->>C: 201 id, name, email
    end

    C->>A: POST /login with name, email, password
    A->>H: login(payload, session)
    H->>D: SELECT users WHERE email
    alt no row or digest mismatch
        H-->>C: 401 Invalid credentials
    else password verified
        H-->>C: 200 message and user_id, no token issued
    end

    C->>A: POST /products with name, price, stock
    A->>H: create_product(payload, session)
    H->>D: INSERT product, COMMIT, refresh
    H-->>C: 201 product row

    C->>A: POST /orders with user_id, product_id, quantity
    A->>V: build OrderCreate
    A->>H: create_order(payload, session)
    H->>D: SELECT user WHERE id
    H->>D: SELECT product WHERE id
    alt user or product missing
        H-->>C: 404 User not found or Product not found
    else both exist
        H->>H: total = round(price times quantity, 2)
        H->>D: INSERT order, COMMIT, refresh
        H-->>C: 201 order row
    end

    C->>A: GET /orders with the returned id
    A->>H: get_order(order_id, session)
    H->>D: SELECT orders WHERE id
    H-->>C: 200 order row, or 404 Order not found
```

Two properties of this flow are integration constraints rather than conveniences: the login step issues nothing the later steps present, so `POST /orders` succeeds for any existing `user_id` regardless of whether a login ever happened; and `stock` is never read or written by `POST /orders`, so the flow has no reservation step.

**Diagram 6.3-3 — Bundled client integration flow: page load, asset load and on-demand fetch**

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant A as FastAPI app
    B->>A: GET /
    A-->>B: 200 text/html index.html
    B->>A: GET /static/app.js
    A-->>B: 200 text/javascript with ETag
    B->>B: register click listener on the load button
    B->>A: GET /products on click
    alt 2xx with a JSON body
        A-->>B: JSON array of product rows
        B->>B: pretty-print into the output element as text
    else non-2xx or network failure
        A-->>B: status only, body never parsed
        B->>B: show Unable to load products and the message
    end
```

| Diagram | Caption | What it establishes |
|---|---|---|
| 6.3-1 | End-to-end integration flow | The complete set of hops: two client types, one plaintext port, eight handlers and one file, with the single fault branch that skips the JSON envelope |
| 6.3-2 | Key integration flow, full commerce sequence | Operation ordering, every branch a handler can take, and the two integration constraints — no token issued, no stock reserved |
| 6.3-3 | Bundled client integration flow | The browser's three requests, the exact payload expectation (`JSON` array) and the absence of retry, timeout or schema validation on the client side |


### 6.3.6 API Architecture Diagrams

The API's architecture is one flat router over three layers that never change per request: an HTTP transport with no middleware, a validation boundary, and a session-per-request dependency. There are no routers, no tags, no prefixes and no versioned mounts — every path is attached to the single `app` object at import (`app.py:16-64`), so the surface is exactly the eight decorators plus the static mount and the three documentation endpoints FastAPI adds by default.

**Diagram 6.3-4 — API architecture: published surface, per-request layers and the contract source of truth**

```mermaid
flowchart TB
    subgraph Surface["Published surface - app.py:12-14"]
        Ops["Eight operations on eight paths"]
        DocEndpoints["/docs, /redoc, /openapi.json"]
        StaticMount["/static mount - app.js"]
    end

    subgraph Layers["Per-request layers - none configurable"]
        Transport["uvicorn HTTP/1.1<br/>no middleware, no CORS, no compression"]
        Router["Starlette routing<br/>exact path match"]
        Deps["Depends(get_db)<br/>6 of 8 operations"]
        Valid["Pydantic validation<br/>422 before the handler runs"]
        Body["Handler body<br/>HTTPException or ORM row"]
    end

    subgraph Sources["Contract source of truth"]
        Schemas["schemas.py<br/>request shapes only"]
        Models["models.py<br/>request and response shape"]
    end

    Ops --> Transport
    Transport --> Router
    Router --> Valid
    Router --> Deps
    Valid --> Body
    Deps --> Body
    Schemas -.->|"request schema and constraints"| Valid
    Models -.->|"serialized as-is, no response_model"| Body
    DocEndpoints -.->|"generated from"| Schemas
    DocEndpoints -.->|"cannot see, because no response model"| Models
    StaticMount -.->|"served with ETag, no cache policy"| Transport
```

The two dotted edges into the documentation endpoints are the architecture's most consequential gap: the generated OpenAPI document is derived from `schemas.py` and therefore describes request bodies precisely, while `models.py` — the real response contract — is invisible to it (6.3.2.6).

**Diagram 6.3-5 — API contract surface by resource, including absent operations**

```mermaid
flowchart LR
    subgraph UsersRes["User resource"]
        UCreate["POST /users<br/>201, 409, 422"]
        ULogin["POST /login<br/>200, 401, 422"]
        UAbsent["read, update, delete<br/>ABSENT - GET /users is 405"]
    end

    subgraph ProdRes["Product resource"]
        PList["GET /products<br/>200, whole table, unpaged"]
        PCreate["POST /products<br/>201, 422"]
        PAbsent["GET, PUT, DELETE /products/{id}<br/>ABSENT"]
    end

    subgraph OrderRes["Order resource"]
        OCreate["POST /orders<br/>201, 404, 422"]
        OGet["GET /orders/{id}<br/>200, 404, 422"]
        OAbsent["GET /orders list, update, delete<br/>ABSENT - GET /orders is 405"]
    end

    subgraph OpsRes["Operational endpoints"]
        Health["GET /health<br/>200 constant body"]
        Home["GET /<br/>200 HTML shell"]
    end
```

| Resource | Operations exposed | Operations absent | Integration consequence |
|---|---|---|---|
| Users | `POST /users`, `POST /login` | Read, update, delete | An id is obtainable only from the creation response or the table |
| Products | `GET /products`, `POST /products` | Read one, update, delete | No way to correct a catalogue entry or fetch one product |
| Orders | `POST /orders`, `GET /orders/{id}` | List, update, delete | Ids are guessable and enumerable; no way to list a client's orders |
| Operational | `GET /health`, `GET /` | Readiness, metrics, version | Liveness only; no signal that the database is usable |

**The surface is append-only, and that is an architectural constraint on integrators rather than an oversight to work around.** No route performs an update or a delete: the only write methods are the three `POST`s (`app.py:24`, `43`, `49`), `GET /users`, `GET /orders`, `PUT` and `DELETE` all return 405 (measured), and no handler mutates an existing row. Once a user, product or order exists, the API offers no operation that changes or removes it — correcting data requires direct access to `shop.db`, which is exactly the unsupported interface described in 6.3.4.2. An integrating client must therefore treat the API as a write-once record store with a single read path per entity, and must decide its own compensating strategy, because the server provides none.


### 6.3.7 Message Flow Diagrams

The system's unit of message flow is one HTTP request and one HTTP response on the same connection. There is no other message: no published event, no consumed command, no queued envelope, no callback. What follows is the lifecycle that message takes through the framework's routing and the handler's branches, the shape of the payload at each exit, and the one race in the codebase that makes two identical requests end in different envelopes.

**Diagram 6.3-6 — Request/response message lifecycle: how each exit shape is reached**

```mermaid
flowchart TD
    Req["HTTP request arrives<br/>plaintext, no middleware"] --> Known{"Registered path<br/>and method?"}
    Known -->|"unknown path"| R404p["404 JSON<br/>detail Not Found"]
    Known -->|"unlisted method"| R405["405 JSON<br/>detail Method Not Allowed"]
    Known -->|"trailing slash variant"| R307["307 with absolute Location<br/>no body"]
    Known -->|"yes"| Valid{"Body and path params<br/>pass Pydantic?"}
    Valid -->|"no"| R422["422 JSON<br/>detail array of field errors"]
    Valid -->|"yes"| Exec["Handler runs<br/>session from Depends(get_db)"]
    Exec --> Fault{"Uncaught database<br/>exception?"}
    Fault -->|"IntegrityError - concurrent insert"| R500a["500 text/plain<br/>Internal Server Error"]
    Fault -->|"OperationalError - lock held past 5 s"| R500b["500 text/plain<br/>Internal Server Error"]
    Fault -->|"no"| Domain{"Explicit HTTPException<br/>raised?"}
    Domain -->|"duplicate email"| R409["409 JSON<br/>detail Email already registered"]
    Domain -->|"bad credentials"| R401["401 JSON<br/>detail Invalid credentials"]
    Domain -->|"missing user, product or order"| R404d["404 JSON<br/>detail entity not found"]
    Domain -->|"no"| Commit["COMMIT one row, refresh, encode"]
    Commit --> Ok["2xx JSON<br/>ORM row serialized directly"]
```

Every exit at or above the handler is JSON with a `detail` key; the two exits below it are plain text. That single divergence is the message-flow fact an integrating client must encode: parse the body only after checking the content type, and never assume a JSON error envelope.

**Diagram 6.3-7 — Message flow of the reachable race: two identical registrations, two different envelopes**

```mermaid
sequenceDiagram
    autonumber
    participant C1 as Client A
    participant C2 as Client B
    participant H as create_user handler
    participant D as shop.db
    C1->>H: POST /users with email clash@example.com
    C2->>H: POST /users with the same email
    H->>D: A - SELECT users WHERE email, no row found
    H->>D: B - SELECT users WHERE email, no row found
    H->>D: A - INSERT user and COMMIT
    H-->>C1: 201 id, name, email
    H->>D: B - INSERT user, UNIQUE constraint on users.email violated
    H-->>C2: 500 text/plain Internal Server Error
    Note over H,D: No handler catches IntegrityError, so the truthful 409 never reaches Client B
```

Measured on the pinned dependency set: twelve parallel registrations of one address produced one 201 and eleven 500s; a second run of ten produced one 201 and nine 500s. The outcome is not probabilistic in the business sense — the data is correct, one row exists — but the status the losing client receives is wrong, and it is wrong in the one envelope that carries no diagnostic (see 6.3.3.5 and, for the persistence view, section 6.2).

| Message class | Body the client receives | Handling an integrator must add |
|---|---|---|
| Success (200, 201) | ORM row or object encoded as JSON, no wrapper, no metadata | Read field names from `models.py`; there is no envelope to version |
| Validation failure (422) | `detail` array of `{type, loc, msg, input, ctx}` | Map field paths to its own error surface; `loc` begins with `body` or `path` |
| Domain failure (401, 404, 405, 409) | `detail` string | Correlate by status only; the string is not machine-readable |
| Redirect (307) | No body, absolute `Location` | Re-issue with the canonical path, or avoid trailing slashes |
| Server failure (500) | `text/plain` — `Internal Server Error` | Do not parse as JSON; treat as opaque and decide its own retry policy |

| Operation | Safe to retry blindly | What the client can learn after a 500 |
|---|---|---|
| `GET /health`, `GET /products`, `GET /orders/{id}` | Yes | Nothing to learn; reads have no side effect |
| `POST /users` | Yes, if serialised | A retry returning 409 proves the earlier write committed |
| `POST /products` | No | Nothing — duplicate rows, and no read-by-id route to check |
| `POST /orders` | No | Nothing — the id was never received, and there is no list route to search |

**The message flow has no correlation, sequencing or acknowledgement layer.** No request identifier is generated or echoed, no deduplication key is accepted, no response header carries the request's identity, and the only server-side record of a request is uvicorn's access log line (access logging is on by default in 0.34.0 and the `CMD` does not disable it). An integrating client that needs at-least-once or exactly-once behaviour has no server-side facility to build on: it must serialise its own writes and reconcile through the one read path per resource that exists.

| Diagram | Caption | What it establishes |
|---|---|---|
| 6.3-6 | Request/response message lifecycle | The complete set of exit shapes and the point where the envelope changes from JSON to plain text |
| 6.3-7 | Concurrent duplicate registration race | The one message flow that produces a wrong status under ordinary client behaviour, with the measured distribution |


### 6.3.8 External Dependency Inventory

Every external dependency in the system is a library on the server side or a browser-fetched asset on the client side. There is no external service dependency of any kind. The manifest is seven exact pins (`requirements.txt:1-7`), but both extras — `uvicorn[standard]` and `pydantic[email]` — pull transitive packages that the manifest does not pin, so the full installed surface is larger than the file and can drift between builds.

| Package | Pinned version | Role in the integration contract | Manifest line |
|---|---|---|---|
| `fastapi` | 0.115.12 | Defines the eight operations, generates the OpenAPI 3.1.0 document, produces 422 validation envelopes, serves `/docs` and `/redoc` | 1 |
| `uvicorn[standard]` | 0.34.0 | The HTTP/1.1 listener on port 8000; owns access logging and all transport behaviour (no TLS, no HTTP/2) | 2 |
| `sqlalchemy` | 2.0.38 | Engine, session factory and ORM serialization that make `models.py` the response contract | 3 |
| `pydantic[email]` | 2.10.6 | Request-body validation of all three `*Create` schemas; the 422 envelope shape | 4 |
| `jinja2` | 3.1.5 | Renders the HTML shell served by `GET /` | 5 |
| `pytest` | 8.3.4 | Runs the three verification tests; not imported by the runtime | 6 |
| `httpx` | 0.28.1 | Transport underneath `fastapi.testclient.TestClient`; no application code imports it | 7 |

| Transitive dependency | Source extra | Consequence for the integration |
|---|---|---|
| `httptools` | `uvicorn[standard]` | Provides the actual HTTP/1.1 parser, because `--http auto` prefers it over `h11` |
| `h11` | uvicorn core requirement | The fallback parser; its presence means the protocol is HTTP/1.1 either way |
| `uvloop`, `watchfiles`, `python-dotenv`, `PyYAML`, `websockets` | `uvicorn[standard]` | None is used by the application: `python-dotenv` loads no configuration and `websockets` serves no upgrade |
| `email-validator` | `pydantic[email]` | Enables `EmailStr`; removing it would turn every `email` field into a runtime error |
| `starlette`, `anyio`, `greenlet`, `click`, `typing_extensions` | fastapi, uvicorn, sqlalchemy, pydantic | Framework internals that fix the 405/307/500 defaults and the sync-handler threadpool behaviour |

| Dependency class | Present | Evidence |
|---|---|---|
| HTTP client library used by application code | No | No `requests`, `httpx`, `aiohttp` or `urllib` import outside the test harness |
| Database driver or server client (PostgreSQL, MySQL, Mongo) | No | Only `sqlite:///./shop.db` through the standard library's `sqlite3` |
| Message broker or job scheduler client | No | No such package in the manifest or the tree |
| Cloud SDK, object storage client or secrets manager | No | No `boto3`, `google-cloud` or `azure` reference |
| Identity provider client | No | No `oauth`, `jwt`, `jose` or `passlib` reference |
| Monitoring, tracing or error-reporting SDK | No | No instrumentation package, no logging statement |
| Platform runtime | Yes | `python:3.12-slim` base image (`Dockerfile:1`); CPython 3.12.3 observed at runtime |

**The unpinned extra surface is a real reproducibility gap for anyone integrating against this build.** A fresh install of the pinned manifest resolved `httptools 0.9.0`, `uvloop 0.23.0`, `websockets 17.4`, `watchfiles 1.3.0`, `python-dotenv 1.2.4`, `PyYAML 6.0.4`, `email-validator 2.4.0`, `starlette 0.46.2`, `anyio 4.16.0`, `h11 0.16.0`, `greenlet 3.5.6`, `click 8.5.1` and `typing_extensions 4.16.0` — none of which the manifest constrains. Since the transport behaviour an integrator depends on (HTTP/1.1 only, 405 and 307 defaults, the 500 plain-text body) lives partly in `httptools`, `h11` and `starlette`, two builds of the same manifest months apart can differ in the edges of the contract while the manifest is byte-identical.

**The complete list of third-party endpoints the system can contact during normal operation** is browser-side only and appears here for completeness: `cdn.jsdelivr.net/npm/swagger-ui-dist@5` (Swagger UI bundle and CSS), `cdn.jsdelivr.net/npm/redoc@next` (ReDoc standalone bundle), `fonts.googleapis.com` (ReDoc's font stylesheet) and `fastapi.tiangolo.com/img/favicon.png`. All four load only when a human opens `/docs` or `/redoc`; the application server contacts no external endpoint under any circumstance.


### 6.3.9 References

- `app.py` — the entire inbound integration surface: the app object with `title="Shop Demo API", version="1.0.0"` (line 12), the static mount and Jinja2 binding (lines 13-14), all eight handlers (lines 16-64), every `HTTPException` branch (409 at line 27, 401 at line 36, 404 at lines 53-54 and 63), the `UserCreate` reuse on `/login` (line 33), the order `total` computation (lines 55-56), and the import-time `create_all` (line 11). No middleware, `response_model`, exception handler or security dependency exists anywhere in it.
- `schemas.py` — the only request contract: `UserCreate` with `name` 2-80 and `password` 8-128 (lines 3-6), `ProductCreate` with `price > 0` and `stock >= 0` (lines 8-11), `OrderCreate` with `quantity >= 1` (lines 13-16); no idempotency or client-reference field.
- `models.py` — the response contract, because no `response_model` exists: `users` with a unique indexed email (line 8), `products` with no unique name and a `stock` column that no order path writes (lines 11-16), `orders` with declared foreign keys (lines 18-24).
- `database.py` — the `sqlite:///./shop.db` engine with `check_same_thread=False` and no `timeout` argument (line 4), the session factory (line 5) and the `get_db` generator whose `finally` closes the session (lines 8-13).
- `security.py` — PBKDF2-HMAC-SHA256, 16-byte salt, 120,000 iterations producing `salt_hex$digest_hex` (lines 3-6), and the fail-closed verification (lines 8-14) that makes a malformed hash a 401 rather than a 500.
- `static/app.js` — the only in-repository client: the click listener, `fetch("/products")`, the non-2xx throw, the pretty-printed render and the `Unable to load products` fallback (lines 1-9).
- `static/` — contains only `static/app.js`; served at `/static` with an `ETag` and no cache policy.
- `templates/index.html` — the four-line HTML shell, including the `load` and `output` element ids and the `/static/app.js` script reference (line 4).
- `templates/` — contains only `index.html`; no Jinja placeholders, so `GET /` is effectively a static response.
- `Dockerfile` — `python:3.12-slim`, the seven-step image, `EXPOSE 8000` (line 6) and the plaintext, one-worker `CMD` with no `--ssl-*`, `--root-path`, `--limit-concurrency`, `HEALTHCHECK`, `VOLUME` or `USER` (line 7).
- `requirements.txt` — the seven exact pins that fix framework behaviour (lines 1-7) and, by inclusion, the unpinned extras `uvicorn[standard]` and `pydantic[email]`.
- `README.md` — the stated demo-fixture purpose and the "not production-ready" warning (line 4), the advertised `/docs` console (line 23), and the unresolved merge-conflict markers at lines 1, 37 and 39.
- `.gitignore` — `shop.db` excluded (line 5) and `.env` excluded but never loaded (line 6).
- `tests/test_api.py` — the `TestClient` wiring (lines 1-4), the `/health` payload assertion (lines 6-7) and the 422 price-validation assertion (lines 9-11).
- `tests/test_e2e.py` — the full commerce flow that this section's key integration sequence mirrors: register, login, create product, create order with `total == 99.98`, retrieve order (lines 7-19).
- `tests/` — contains the two pytest modules; the suite drives the app in-process, so it exercises the contract without a socket.
- [web] uvicorn 0.34.0 source, `uvicorn/config.py`, `uvicorn/protocols/http/auto.py`, `uvicorn/README.md` and `docs/settings.md` — confirmed that release ships only HTTP/1.1 parsers (`auto`, `h11`, `httptools`), that TLS is created solely from `--ssl-keyfile`/`--ssl-certfile`, and that the defaults are `host=127.0.0.1`, `port=8000`, `workers=1`, `proxy_headers=True`, `forwarded_allow_ips='127.0.0.1'` and `access_log=True`; together these fix the protocol, gateway and logging statements in 6.3.2.1 and 6.3.4.3.


## 6.4 Security Architecture

### 6.4.1 Applicability and Security Posture

**Determination.** Security Architecture is applicable to this system, but it documents **one implemented control and thirteen absent domains** rather than a layered design. The repository contains exactly one security mechanism — salted password hashing with a constant-time verification reachable through `POST /login` (`security.py:3-14`, `app.py:32-37`). A text search of every `.py` file for `jwt`, `token`, `cookie`, `role`, `admin`, `permission`, `audit`, `logging`, `logger`, `os.environ`, `getenv`, `SECRET_KEY`, `tls`, `https`, `CORS`, `middleware`, `rate_limit`, `lockout`, `csrf`, `nonce`, `encrypt`, `fernet`, `pepper`, `bcrypt`, `argon` and `scrypt` returns **no match anywhere in the repository**; `session` matches only SQLAlchemy's `Session` and `sessionmaker`, and `Depends` matches only the `get_db` session injector. Whatever this section reports about sessions, tokens, roles, permissions, transport security, key management and audit therefore reports an absence, evidenced by that search and by the runtime probes cited as it proceeds.

`README.md:36` states the boundary in the repository's own words — "Authentication is simplified for test-fixture purposes; do not use this demo for real customer data" — and `README.md:4` calls the code "a demo fixture, not production-ready commerce software". (`README.md` still carries unresolved merge-conflict markers at lines 1, 37 and 39; only the text between them is authoritative.)

#### 6.4.1.1 Implemented Controls and Absent Domains

| Security domain | Status | Primary evidence |
|---|---|---|
| Credential storage | Implemented | PBKDF2-HMAC-SHA256, 16-byte `os.urandom` salt, 120,000 iterations, `salt_hex$digest_hex` (`security.py:3-6`) |
| Credential verification | Implemented | Recompute and compare with `hmac.compare_digest`; malformed stored hash fails closed (`security.py:8-14`) |
| Input contract enforcement | Implemented | Pydantic field rules in `schemas.py:3-16`, `422` before any handler runs |
| Injection resistance | Implemented implicitly | ORM-only data access; no raw SQL, `text()` or `execute()` in the tree (section 6.2.5) |
| Identity record | Partial | `users` holds `id`, `name`, `email`, `password_hash` and nothing else (`models.py:4-9`) |
| Identity management lifecycle | Absent | No status, disabled flag, role, MFA secret, last-login or credential-change path |
| Multi-factor authentication | Absent | No OTP/TOTP/WebAuthn/FIDO code, dependency, column or endpoint |
| Session management | Absent | Login returns `{"message", "user_id"}` only; no cookie, no server-side session, no session table |
| Token handling | Absent | No JWT, API key, bearer header, signing key or token table exists |
| Authorization | Absent | No role or permission model; no route declares a security dependency |
| Object-level authorization | Absent | `GET /orders/{order_id}` is a bare primary-key lookup (`app.py:60-64`) |
| Audit logging | Absent | No `logging` import, no logger, no audit table (section 5.4.2) |
| Encryption at rest | Absent | `sqlite:///./shop.db`, a plaintext file (`database.py:4`) |
| Encryption in transit | Absent | Plain HTTP on port 8000; no TLS listener or terminator declared (`Dockerfile:7`) |
| Key management | Absent | No key or secret is read, stored or referenced; no `.env` is used |
| Security headers, CORS, CSRF | Absent | Responses carry only `date`, `server`, `content-length`, `content-type` |

**What "applicable but minimal" means in practice.** Every request that reaches this service is anonymous, and the only place where a security decision is made is inside the login handler. The security architecture is therefore not a pipeline of filters but a single function call, and the rest of this section maps what that implies for each area the section brief names.

#### 6.4.1.2 Standard Practices That Substitute for Absent Controls

Where no specific control exists, the repository relies — deliberately, given its fixture purpose — on generic properties of its stack and its data minimisation. These are the practices that would be inherited by any deployment of it, and they are the whole of the compensating posture.

| Practice | Where it comes from | Residual risk |
|---|---|---|
| Password-only secret storage | Only a 97-character verifier is persisted; plaintext never reaches the database (`security.py:3-6`, `app.py:28`) | Nothing else about an account is protected |
| Salted, slow hashing with constant-time comparison | PBKDF2-HMAC-SHA256, per-password salt, `hmac.compare_digest` | Cost is below current guidance and cannot be raised without invalidating stored rows (6.4.2.2) |
| Identical failure message for both bad-credential cases | One `401 "Invalid credentials"` for unknown address and wrong password (`app.py:35-36`) | A 12.2× response-time difference still distinguishes the cases (6.4.2.1) |
| Parameterised queries through the ORM | Every read and write goes through SQLAlchemy `Query` objects (`app.py:26-63`) | Not applicable — no dynamic SQL exists |
| Schema-first request contracts | Pydantic rejects malformed types, lengths and ranges before the handler body (`schemas.py:3-16`) | Validation applies to HTTP callers only, never to the database file |
| No cookie-based authentication | Login sets no cookie | No CSRF surface exists for the JSON API; the same absence removes any cross-site credential |
| Same-origin-only browser access | No CORS middleware, so browsers deny cross-origin reads by default | Server-to-server clients are unaffected — they are already unrestricted |
| Data minimisation | Only name, email, a password verifier and purchase lines are stored | The name and email are stored in clear text |
| Repository hygiene | `.gitignore:5-6` excludes `shop.db` and `.env` | No `.dockerignore` exists, so the same exclusions do not apply to the image build (6.4.4.3) |
| Documented scope boundary | `README.md:36` forbids real customer data | A statement of intent, not an enforced control |

#### 6.4.1.3 Scope Boundaries with Adjacent Sections

Surrounding sections already treat parts of this ground from their own angle; this section is the full treatment and the place where the security claims are made in one view.

| Adjacent section | What it establishes there | What this section adds |
|---|---|---|
| 5.4.4 Authentication and Authorization Framework | A summary table of the same omissions, framed as a cross-cutting concern | The full control-level treatment: hashing parameters, the timing oracle, enumeration, policy boundaries, enforcement-point analysis |
| 5.4.2 Logging and Tracing | That no application logging exists | Why the absence defeats audit, non-repudiation and intrusion detection (6.4.3.6) |
| 6.2.11 Compliance Considerations | Compliance gaps read from the schema | Compliance gaps read from the security controls, with NIST/OWASP baselines named (6.4.6) |
| 6.2.7 Archival, Retention and Data Lifecycle | The absent delete and purge paths | Their security consequence for erasure and data-subject rights (6.4.6) |
| 6.1 Core Services Architecture | Component decomposition and concurrency | Which component boundary is a trust boundary, and where nothing authenticates (6.4.4.6) |
| 3.2 Frameworks & Libraries | The pinned dependency set | Supply-chain posture of that set: exact pins, no hashes, no scanning (6.4.4.3) |


### 6.4.2 Authentication Framework

The authentication framework does one thing: it verifies that a submitted password matches a stored verifier. It issues nothing — no session, no cookie, no token, no signed claim — so authentication never turns into an authenticated context. Every route other than `POST /login` is served to whoever asks, which is why section 6.4.3 reports an authorization model of "anonymous" rather than a set of rules.

#### 6.4.2.1 Identity Management

An identity is one row in `users`, created by `POST /users` (`app.py:24-30`) and never modified or removed afterwards. The record is the entire identity model: there is no status column, no verified flag, no role, no MFA attribute, no timestamp, no password-change path and no delete path (section 6.2.7).

| Attribute | Stored form | Security consequence |
|---|---|---|
| `id` | `INTEGER PRIMARY KEY`, monotonic rowid | The only handle returned by login; sequential, so identities are trivially enumerable |
| `email` | `VARCHAR(160)`, `UNIQUE` via `ix_users_email`, `BINARY` collation | The login handle; case-sensitive uniqueness permits duplicate accounts for one mailbox |
| `name` | `VARCHAR(80)`, `NOT NULL` | Display data only; accepted and **ignored** at login, so it is not a second factor or a check |
| `password_hash` | `VARCHAR(256)`, always 97 characters (`models.py:9`) | The sole credential verifier; never returned by any response |

**The login handle is case-sensitive and never normalised.** `app.py:26` and `app.py:34` compare `User.email == payload.email` exactly, and no `lower()`/`casefold()` exists anywhere in the tree. Registering `ALICE@example.com` while `alice@example.com` already exists returns `201`, not `409` — verified — so one mailbox can own several unrelated accounts holding unrelated order histories. A caller who registered with a differently-cased address cannot be found by the canonical spelling, and the same address typed with different case at login resolves to whichever row matches byte for byte.

**Identity lifecycle is absent.** Because no route updates or deletes a user, an account cannot be disabled, its password cannot be rotated, and a compromise cannot be contained through the API. There is also no compromise signal to act on: nothing records a login attempt, successful or failed (6.4.3.6).

**Two enumeration oracles are exposed.** `POST /users` answers `409 "Email already registered"` for an address already present (`app.py:26-27`), which confirms membership of any address to an unauthenticated caller. `POST /login` answers with the same body and status in both failure cases, but not in the same time: measured medians were **21.5 ms for a known address with a wrong password** (PBKDF2 is executed) and **1.76 ms for an unknown address** (no hashing occurs), a 12.2× difference that is stable enough to classify addresses over HTTP.

**Registration proves nothing about the address.** `EmailStr` validates syntax only (`schemas.py:5`); no confirmation mail, challenge or verification token exists, so any caller can claim any syntactically valid address, including one belonging to another person.

#### 6.4.2.2 Credential Hashing and Verification

The entire credential mechanism is 14 lines in `security.py`. It is the strongest security control in the repository and it is implemented correctly in its details, but it is fixed in place: neither the algorithm nor the cost can be changed without invalidating every stored row.

| Parameter | Observed value | Assessment |
|---|---|---|
| Algorithm | PBKDF2-HMAC-SHA256 via `hashlib.pbkdf2_hmac` (`security.py:5`, `11`) | Sound choice; FIPS-140 aligned; no memory-hardness |
| Iterations | `120_000`, hard-coded in both functions | Below the 600,000 that OWASP recommends for PBKDF2-HMAC-SHA256; roughly one fifth of current guidance |
| Salt | `os.urandom(16)` — 128 bits, fresh per password, stored beside the digest | Above NIST's 32-bit minimum; correctly random and unique |
| Stored format | `salt_hex + "$" + digest_hex`, exactly 97 characters | Carries the salt but **no algorithm identifier and no iteration count** |
| Comparison | `hmac.compare_digest` (`security.py:12`) | Constant-time; not vulnerable to prefix timing |
| Measured cost | 19.5 ms median per `hash_password`; ~21.5 ms per full login | ~51 hashes per second per core, so the login endpoint is a cheap CPU-exhaustion target |
| Failure handling | `except (ValueError, TypeError): return False` (`security.py:13-14`) | Fails closed on a malformed stored value, and the caller turns it into the standard `401` |

**The format has no agility.** The stored string is salt and digest only, and `verify_password` hard-codes `120_000` (`security.py:11`). Raising the iteration count — the one action that keeps pace with hardware — would make every existing verifier fail, locking out every account, because verification cannot tell an old-cost digest from a new one. NIST SP 800-63B-4 expects the scheme and cost factor to be stored per password for exactly this reason; both are missing here, and the unused headroom in `VARCHAR(256)` (159 characters) makes adding a `pbkdf2_sha256$120000$` prefix a storage-compatible change.

**One robustness gap, not reachable over HTTP.** `verify_password` splits the stored value before entering the guarded block, so a `None` argument raises `AttributeError` — verified — rather than returning `False`, because the handler catches only `ValueError` and `TypeError`. The HTTP path cannot reach it: `users.password_hash` is `NOT NULL`, and `app.py:35` short-circuits when no row is found.

#### 6.4.2.3 Password Policies

The policy is length, and only length. It is declared once in `UserCreate` (`schemas.py:6`) and enforced by Pydantic before any handler body runs.

| Rule | Enforced value | Where | Gap against NIST SP 800-63B-4 |
|---|---|---|---|
| Minimum length | 8 characters | `schemas.py:6` | 15 required for a single-factor password; 8 is permitted only when the password is one factor of MFA, and no MFA exists (6.4.2.4) |
| Maximum length | 128 characters | `schemas.py:6` | Meets the "permit at least 64" recommendation; PBKDF2 has no truncation cliff |
| Composition rules | None | — | Aligned: NIST forbids composition requirements |
| Breach-list screening | None | — | Missing: comparison against a compromised-password blocklist is required |
| History, rotation, expiry | None | — | Aligned: no periodic rotation is required by NIST, but there is also no forced change on suspicion of compromise |
| Pepper | None | — | Optional under NIST; absent here |
| Strength feedback to the user | None | — | Rejections surface only as a generic `422` field error |

**Measured boundaries** (unique address per attempt): 1 character → `422`; 7 → `422`; 8 → `201`; 128 → `201`; 129 → `422`. The literal string `password` is accepted, as is `aaaaaaaa`, and non-ASCII passwords such as `Ünïcødé123` are accepted because the value is UTF-8 encoded before hashing. Passwords are compared as raw bytes with no Unicode normalisation, so the same visual password in a different normalisation form produces a different verifier.

**The same policy is applied to login, not only to registration.** `POST /login` is typed with `UserCreate` (`app.py:33`), so a submitted password shorter than 8 characters is rejected with `422` before the stored verifier is consulted, and the `name` field is mandatory even though it is unused — verified: omitting `name` returns `422 "Field required"`. Two consequences follow. First, an account created before the minimum was raised — or restored from another source — could never authenticate. Second, the login endpoint leaks policy detail and a request-shape difference between valid and invalid input before any credential check occurs.

#### 6.4.2.4 Multi-Factor Authentication

**No MFA exists in any form.** There is no one-time-password, TOTP, HOTP, WebAuthn, FIDO2, push, SMS or recovery-code code path; no `otp`, `totp` or `mfa` token appears in the tree; `users` has no secret, counter, credential or backup-code column; the pinned dependency set in `requirements.txt:1-7` contains no authentication library; and no route accepts a second factor. Login verifies one knowledge factor and returns.

The consequence is a second-order compliance effect: because a password is the *only* factor, the current 8-character minimum is the floor NIST reserves for passwords that are one factor of MFA, and a single-factor deployment is expected to require 15. Adding a second factor, or raising the minimum, is therefore the cheapest way to close the largest policy gap in 6.4.6 — and the second option is a one-line change in `schemas.py:6` because the stored format does not encode length.

#### 6.4.2.5 Session Management

**There are no sessions.** `POST /login` returns `{"message": "Login successful", "user_id": <id>}` (`app.py:37`) and the response carries no `Set-Cookie` header — verified on a live request. No session table, no server-side session store, no signed cookie, no `SessionMiddleware` and no dependency that reads an ambient credential exists anywhere.

| Session concern | State | Effect |
|---|---|---|
| Session creation | Absent — login emits a plain JSON body | A successful login changes no server state and grants no capability |
| Session storage | Absent — no table, no Redis, no in-process store | Nothing to expire, revoke or invalidate |
| Session identifier | Absent — ids are not issued, only echoed as `user_id` | No fixation, rotation or hijacking class exists, because no credential is carried |
| Idle and absolute timeout | Absent, and not applicable | Requests are anonymous regardless of elapsed time |
| Logout | Absent — no `/logout` route exists | A client "logs out" only by forgetting the id it was shown |
| Concurrent-session control | Absent | Unlimited simultaneous use; nothing to limit |

The absence removes a whole class of defects — session fixation, cookie theft, cross-site request forgery, stale-session revocation — but it removes them by removing authentication from every request that follows login. The practical model is that a caller who has proven a password is indistinguishable from one who has not.

#### 6.4.2.6 Token Handling

**No tokens are issued, consumed or validated.** There is no JWT, JWS, API key, opaque bearer string, HMAC-signed payload or refresh mechanism; `token`, `jwt` and `bearer` return zero matches across the repository; `openapi.json` declares no `securitySchemes` and no operation declares a security requirement — verified against the live schema. The only value login discloses is the raw integer `user_id`, which is itself a primary key that increments from 1.

| Token concern | State | Consequence |
|---|---|---|
| Issuance | Absent | A caller cannot obtain a verifiable assertion of identity |
| Signing key material | Absent — no key is read, generated or configured | Nothing is signed, so nothing needs a key; adding tokens would require the missing key management of 6.4.4.3 |
| Validation and expiry | Absent | No `exp`, `iat`, `aud`, `iss` or clock-skew handling exists to be validated |
| Revocation | Absent, and not applicable | Because credentials are not carried, there is nothing to revoke — and nothing to protect |
| Disclosure of identifiers | `user_id` returned in plain text (`app.py:37`) | An integer identity that is guessable and, per 6.4.3.4, sufficient to act on another user's data |

The absence is safe in isolation and harmful in combination: `POST /orders` trusts a `user_id` supplied in the request body (`app.py:50-57`) precisely because there is no token to contradict it.

#### 6.4.2.7 Authentication Flow

The diagram traces the only credential decision in the system, including the two failure branches whose timing differs.

```mermaid
flowchart TD
    Client["Anonymous caller<br/>browser, curl or Swagger UI"] --> Login["POST /login<br/>app.py:32-37"]
    Login --> Schema{"UserCreate validation<br/>name 2-80, EmailStr, password 8-128"}
    Schema -->|"invalid"| R422["422 detail array<br/>no database or hash work"]
    Schema -->|"valid"| Lookup["SELECT users WHERE email = ?<br/>ix_users_email equality index"]
    Lookup --> Found{"Row found?"}
    Found -->|"no"| R401Fast["401 Invalid credentials<br/>about 1.8 ms, no hashing"]
    Found -->|"yes"| Hash["PBKDF2-HMAC-SHA256<br/>120000 iterations, stored salt<br/>about 20 ms"]
    Hash --> Compare{"compare_digest<br/>match?"}
    Compare -->|"no"| R401Slow["401 Invalid credentials<br/>about 21.5 ms"]
    Compare -->|"yes"| R200["200 message plus user_id<br/>no token, no cookie, no session"]
    R200 --> Next["Every subsequent request<br/>carries no credential<br/>and is served anonymously"]
    R401Fast --> Client
    R401Slow --> Client
    R422 --> Client
    Next --> Client
```

| Step | Behaviour | Security reading |
|---|---|---|
| Contract check | `UserCreate` validates `name`, `email` and `password` (`schemas.py:3-6`) | Rejects malformed input early; also rejects short passwords before the credential check |
| Identity lookup | Single indexed equality on `users.email` (`app.py:34`) | Case-sensitive; no normalisation; one round trip |
| Not found | Immediate `401`, identical message | Message is uniform, response time is not — 12.2× faster than a real check |
| Verification | PBKDF2 over the submitted password with the stored salt (`security.py:11`) | Correctly salted and constant-time compared; ~20 ms of CPU per attempt with no throttle |
| Malformed verifier | `ValueError`/`TypeError` → `False` → `401` | Fails closed by design |
| Success | `{"message", "user_id"}` | No artifact is issued, so success grants no authority over later requests |


### 6.4.3 Authorization System

There is no authorization system. No route declares a security dependency — inspecting the live application's route table shows an empty dependency list for every path — so the router makes no access decision before a handler runs, and every handler trusts its inputs. The authorization model is therefore **"anonymous, full access"**, and it is uniform: the same absence of rules applies to creating a product and to reading someone else's order.

#### 6.4.3.1 Effective Authorization Model

| Route | Identity required | Effect any anonymous caller can achieve | Evidence |
|---|---|---|---|
| `GET /` | None | Renders the demo page | `app.py:16-18` |
| `GET /health` | None | Liveness signal; DB untouched | `app.py:20-22` |
| `POST /users` | None | Creates an account for any syntactically valid address; `409` discloses existing addresses | `app.py:24-30` |
| `POST /login` | None — this *is* the verification step | Confirms a password; returns a `user_id` and no credential | `app.py:32-37` |
| `GET /products` | None | Full catalogue dump, unpaginated | `app.py:39-41` |
| `POST /products` | None | Inserts catalogue entries at any price and stock | `app.py:43-47` |
| `POST /orders` | None | Creates an order attributed to **any** `user_id` supplied in the body | `app.py:49-58` |
| `GET /orders/{order_id}` | None | Reads **any** order by sequential primary key | `app.py:60-64` |
| `GET /docs`, `/redoc`, `/openapi.json` | None | Discloses the complete API contract, schemas and models | verified `200` on each |

Verified end to end against the running application: an anonymous `POST /products` returned `201`, an anonymous `POST /users` returned `201`, an anonymous `POST /orders` naming another user's identifier returned `201`, and an anonymous `GET /orders/{id}` for an order belonging to a different user returned `200` with the full row.

**No principal object exists.** There is no `User` instance threaded through a request, no `current_user`, no context variable, no request-scoped identity and no dependency that could provide one. The only place a caller-supplied identity enters a handler is `OrderCreate.user_id` (`schemas.py:14`), which is read as data, not as a claim.

#### 6.4.3.2 Role-Based Access Control

**No role model exists at any layer.** `models.User` has four columns and none of them is `role`, `is_admin`, `is_staff`, `scope`, `group`, `org`, `tenant` or `active` (`models.py:4-9`); the strings `role`, `admin` and `permission` do not appear in the repository; and there is no enum, constant or configuration defining any role vocabulary.

| RBAC element | Present | Consequence |
|---|---|---|
| Subject attribute (role, group, scope) | Absent | No request can be classified beyond "has a body typed as X" |
| Role definition and assignment | Absent | No path assigns capabilities; no administrative concept exists |
| Role-to-permission mapping | Absent | There is nothing for a check to consult |
| Separation of duties | Absent | Catalogue writes and purchase writes are equally available to everyone |

The functional consequence is the one that matters operationally: `POST /products` is the catalogue-mutating operation and is exposed to the same anonymous caller as `GET /products`. Any actor who can reach the service can add, rename or reprice inventory, and nothing distinguishes that actor from a shopper — which is why the demo cannot be placed in front of real traffic even with a TLS terminator and a network ACL in place.

#### 6.4.3.3 Permission Management

Permission management is absent in every form: there is no permission table, no policy document, no policy-as-code file, no attribute source (department, ownership, classification) and no administrative endpoint that would grant or revoke anything. The `users` table stores identity attributes only — a name, an address and a verifier — so there is no data from which a permission decision could be derived even if a decision point existed.

| Management capability | State | Effect |
|---|---|---|
| Grant / revoke permissions | Absent | Authority cannot be delegated or withdrawn |
| Permission introspection | Absent | No caller can ask what it is allowed to do |
| Attribute source for ABAC | Absent — no ownership, department, clearance or tenant column | No rule richer than "anyone" can be expressed against stored data |
| Administrative interface | Absent | The only privileged action available, catalogue mutation, needs no privilege |

#### 6.4.3.4 Resource Authorization

Object-level authorization is the sharpest gap, because the schema does contain an ownership relationship that the code never consults. `orders.user_id` records who an order belongs to (`models.py:21`), yet retrieval resolves the row by primary key alone.

```python
order = db.query(Order).filter(Order.id == order_id).first()   # app.py:62 — no owner predicate
```

| Resource | Ownership recorded | Ownership checked | Observed behaviour |
|---|---|---|---|
| `Order` (read) | Yes — `orders.user_id` | **No** | Any caller reads any order; order `2` belonging to user `9` returned `200` with `user_id`, `product_id`, `quantity` and `total` to an unrelated caller |
| `Order` (create) | Yes — taken from the request body | **No** | Any caller creates an order attributed to any existing `user_id`; verified `201`, no relationship to the caller required |
| `Product` (write) | No owner concept | **No** | Any caller inserts catalogue entries |
| `User` (read of one's own record) | Yes — `users.id` | **No**, and no such route exists | Accounts are not readable individually, but `POST /login` confirms an address and `409` confirms registration |

**Order identifiers are sequential and unauthenticated**, so the collection is enumerable by iterating `GET /orders/1`, `/2`, `/3`, with `404` marking the gap and `200` returning the purchase. Because `orders` carries no timestamp and no actor (`models.py:18-24`), a leaked row cannot even be attributed to a moment in time, let alone to the caller who read it.

**Diagram 6.4-2 — Authorization flow, showing the absent decision point** (indexed in 6.4.7):

```mermaid
flowchart TD
    Req["HTTP request with no credential<br/>no Authorization header, no cookie"] --> Route["Starlette router matches path<br/>and method"]
    Route --> Deps{"Any security dependency declared?"}
    Deps -->|"no - every route reports an empty list"| Contract["Pydantic body contract<br/>type, length and range only"]
    Deps -->|"would be the enforcement point"| Deny["403 or 401<br/>never reached: no such dependency exists"]
    Contract -->|"invalid"| R422["422 Validation error<br/>only authorization-like refusal"]
    Contract -->|"valid"| Handler["Handler executes with full authority"]
    Handler --> Read{"Read or write?"}
    Read -->|"read"| Lookup["Primary-key or full-table query<br/>no owner predicate"]
    Read -->|"write"| Insert["Insert row<br/>identity taken from the request body"]
    Lookup --> Resp["200 with the full ORM row<br/>any caller, any owner"]
    Insert --> Resp2["201 with the created row<br/>attribution unverified"]
    Resp --> Done["No access decision was ever made"]
    Resp2 --> Done
    R422 --> Done2["Rejection based on shape, not on identity"]
```

#### 6.4.3.5 Policy Enforcement Points

Four layers exist in the request path and only the first two enforce anything. The table records each layer, what it actually enforces, and what bypasses it.

| Layer | What it enforces | Bypass |
|---|---|---|
| Pydantic contracts (`schemas.py:3-16`) | Type, presence, length and numeric range of request bodies; `422` before the handler | Any caller that satisfies the shape passes; no identity dimension |
| Database constraints (`models.py:4-24`) | Primary keys, `NOT NULL`, the unique index on `users.email` | Direct writes to `shop.db`; foreign keys are unenforced (section 6.2.4) |
| Handler checks (`app.py:51-54`, `62-63`) | Existence of the referenced user, product or order; `404` otherwise | Existence is not authorization — a valid identifier for another user's row passes |
| Network and filesystem | Whatever the deployment imposes; the image itself binds `0.0.0.0:8000` as root with no reverse proxy, TLS terminator or firewall declared | Anyone who can reach port 8000 is a full-access client |

**The framework offers the enforcement point and the code does not use it.** FastAPI resolves a route's `dependencies` list before the handler runs, and `Depends` is already imported and used for the database session (`app.py:1`, `25`). A security dependency would fit the existing structure; none is declared, and the live route table confirms an empty list for all eight application paths plus the four documentation paths.

#### 6.4.3.6 Audit Logging

**No audit trail exists.** There is no `logging` import, no logger, no audit table, no trigger and no `print` in the repository (section 5.4.2); the only record of a request is uvicorn's access line, which carries method, path, status and client address and nothing about the identity or the domain outcome.

| Event a reviewer would need | Recorded | What exists instead |
|---|---|---|
| Successful login | No | An access-log line for `POST /login` with status `200` |
| Failed login | No | An access-log line with status `401`; no attempt count, so brute force is invisible |
| Account creation | No | An access-log line with status `201` |
| Duplicate-registration probe | No | An access-log line with status `409` |
| Order creation and who it was for | No | An access-log line with status `201`; the `user_id` came from the body and was never verified |
| Catalogue mutation and by whom | No | An access-log line with status `201`; no actor exists to name |
| Read of another user's order | No | An access-log line with status `200`; object-level access is indistinguishable from a legitimate read |

**Three independent gaps defeat non-repudiation.** No log statement exists, so outcomes are unrecorded; no timestamp column exists on any table (section 6.2.7), so the data itself cannot be time-ordered; and no authenticated identity exists (6.4.2.5), so even a complete request log could not attribute an action to a person rather than to an address that claimed an identifier. `orders.user_id` records what the caller asserted, not who called.

**Integrity and retention of whatever logs do exist** are outside the application's control: uvicorn writes unstructured text to stderr/stdout, the `Dockerfile` starts it directly with no log driver, rotation or collector (`Dockerfile:7`), and logs therefore live and die with the container's streams.


### 6.4.4 Data Protection

Data protection in this system consists of one irreversible transformation — the password verifier — applied to one field. Everything else is stored, transported and returned in clear. No encryption library, no key store and no masking rule appears anywhere in the repository: `encrypt`, `crypt`, `fernet`, `cipher` and `ssl` return zero matches across all source files.

#### 6.4.4.1 Data Classification

The classification below is what the code's treatment implies, not a policy the repository declares — no sensitivity label, data dictionary or handling rule exists in it.

| Data element | Classification | Stored form | Reaches a caller |
|---|---|---|---|
| Submitted password | Secret | Never persisted; exists in memory for the duration of the request (`app.py:28`, `35`) | No |
| `users.password_hash` | Sensitive verifier | 97-character PBKDF2 string, plaintext column (`models.py:9`) | No — never emitted by any response |
| `users.email` | Personal identifier | Clear text, uniquely indexed (`models.py:8`) | Yes — returned by `POST /users`; confirmable via `409` and by login timing |
| `users.name` | Personal data | Clear text (`models.py:7`) | Yes — returned by `POST /users` |
| `orders` (`user_id`, `product_id`, `quantity`, `total`) | Behavioural and commercial | Clear text (`models.py:18-24`) | Yes — every column, to any caller (`app.py:58`, `64`) |
| `products` (`name`, `price`, `stock`) | Public catalogue | Clear text (`models.py:11-16`) | Yes — complete table dump (`app.py:41`) |
| OpenAPI document | Public | Generated at runtime | Yes — `/docs`, `/redoc`, `/openapi.json` all reachable anonymously |

**The one effective redaction is structural, not a masking rule.** `POST /users` builds its response from three named fields — `{"id", "name", "email"}` (`app.py:30`) — so the verifier is excluded by construction rather than filtered out. Every other route returns an ORM instance directly, with no `response_model` narrowing it (`app.py:41`, `47`, `58`, `64`), so the mapped column list is the wire contract for products and orders alike.

#### 6.4.4.2 Encryption at Rest

**Nothing is encrypted at rest.** `database.py:4` opens `sqlite:///./shop.db`, a standard SQLite file with no cipher layer: no SQLCipher, no `PRAGMA key`, no application-level column encryption and no envelope encryption appears in the code or the dependency pins (`requirements.txt:1-7`). The `Dockerfile` declares no volume and no host-level encryption, so the file lives in the container's writable layer in plaintext.

| Data at rest | Protection | Effect of reading the file |
|---|---|---|
| `users.password_hash` | PBKDF2-HMAC-SHA256, 120,000 iterations, per-password 128-bit salt | Offline guessing costs ~20 ms per candidate on one core — the only data whose exposure is damped |
| `users.name`, `users.email` | None | Directly readable; identities are reconstructed immediately |
| `orders` | None | Complete purchase history with user attribution in clear |
| `products` | None | Public data; disclosure is immaterial |

The practical consequence is that filesystem read access is equivalent to full data access, and it is obtained through the weakest available boundary: the process runs as root (`Dockerfile:1-7` has no `USER` instruction), so any file in the container filesystem — including the database — is writable by the application itself if it were ever compromised through an injection or deserialisation flaw.

#### 6.4.4.3 Key Management and Secret Handling

**No key management exists, because no key exists.** The repository reads no environment variable — `os.environ`, `getenv` and `dotenv` return zero matches — and holds no constant that could serve as signing or encryption material: there is no `SECRET_KEY`, no algorithm/key identifier and no key file. `.gitignore:6` excludes `.env`, but no `.env` is present and no code would load one, so the exclusion documents an intention that was never implemented.

| Key-management concern | State | Consequence |
|---|---|---|
| Key generation and storage | Absent | Nothing to protect, and no place to put a key when one is needed |
| Configuration source | Absent — no environment variable is read by any module | The database URL, port and hashing cost are all literals in source |
| Rotation, versioning, retirement | Absent | No key material exists to rotate |
| HSM, KMS or TEE integration | Absent | Plaintext file and process memory are the only stores |
| Integration with a platform secret store | Absent, and blocked by the missing configuration layer | A deployment cannot inject a secret without a code change |

**Secret handling in the build is the weakest link.** There is no `.dockerignore`, so `COPY . .` (`Dockerfile:5`) copies the entire build context — including a developer's `.env` or a populated `shop.db` if one happens to be present, since the `.gitignore` exclusions have no effect on image build — and always copies `tests/` into the runtime image. The base image is the floating tag `python:3.12-slim` rather than a digest (`Dockerfile:1`), the process runs as root, and nothing in the image drops capabilities or sets a read-only root filesystem.

**Supply-chain posture of the dependency set** (`requirements.txt:1-7`): all seven packages are pinned to exact versions — FastAPI 0.115.12, uvicorn[standard] 0.34.0, SQLAlchemy 2.0.38, pydantic[email] 2.10.6, Jinja2 3.1.5, pytest 8.3.4, httpx 0.28.1 — which prevents silent drift. Beyond pinning, nothing is in place: no hash pinning (`--require-hashes`), no lock file, no vulnerability scanner, no Dependabot configuration, no CI pipeline and no `pip-audit` target in the repository. `pytest` and `httpx` are runtime-installed into the production image (`Dockerfile:4`) even though they are development-only tools.

#### 6.4.4.4 Encryption in Transit and Secure Communication

**All traffic is plain HTTP.** The container serves `uvicorn app:app --host 0.0.0.0 --port 8000` with no `--ssl-keyfile`, `--ssl-certfile` or proxy-header configuration (`Dockerfile:7`), and a TLS handshake attempted against the listening port fails with `SSL: WRONG_VERSION_NUMBER` — verified against the running application. There is no documented terminator, sidecar or ingress in the repository, and no `--proxy-headers` means a proxy added in front would not be trusted for client-address derivation either.

| Communication control | State | Evidence |
|---|---|---|
| TLS listener or termination | Absent | `Dockerfile:7`; failed handshake on the live port |
| HSTS, HTTPS redirect | Absent | No middleware; no `Strict-Transport-Security` on any response |
| Secure or `HttpOnly` cookie flags | Not applicable | No cookie is ever set |
| Bind address | `0.0.0.0`, all interfaces | Every host network path reaches the full API |
| Server banner | `Server: uvicorn` returned | Framework disclosure to every client |
| Security headers (CSP, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `Cache-Control`) | All absent | Response headers are exactly `date`, `server`, `content-length`, `content-type` |
| Cross-origin policy | Implicit deny — no CORS middleware | Browsers block cross-origin reads; server-to-server clients are unaffected |
| `WWW-Authenticate` on `401` | Absent | Deviates from RFC 9110 §15.5.2, which requires a challenge on a `401` response |

The absence of CORS and CSRF defences is not a compensating strength so much as a coincidence of having no cookie to protect: because no credential is ever carried, there is nothing for a cross-site request to abuse, and equally nothing for a cross-site request to steal.

#### 6.4.4.5 Data Masking Rules

**No masking, tokenisation, pseudonymisation or field-level redaction rule exists.** Responses serialise ORM instances as-is, and the classification in 6.4.4.1 shows the personal identifiers travelling unmodified. The rules that follow are therefore what the code does, stated as the de facto policy:

| Data | De facto rule | Where it is implemented |
|---|---|---|
| Password verifier | Never emitted, and never logged because nothing is logged | Response dict built from three fields at `app.py:30`; login returns only `message` and `user_id` (`app.py:37`) |
| Email and name | Emitted in full at creation; confirmed by `409` and by login response timing thereafter | `app.py:27`, `app.py:30` |
| Order rows | Emitted in full to any caller, including another user's purchases | `app.py:58`, `app.py:64` |
| Products | Emitted in full, entire table per request | `app.py:41` |
| Identifiers | Sequential integers exposed everywhere; no opaque handle, UUID or hash is used | `models.py:6`, `13`, `20` |

**No output-size or field-selection control exists either.** With no `response_model`, no field allow-list, no pagination and no `LIMIT` on `GET /products`, a caller cannot narrow a response and the service cannot withhold a column short of a code change — which is the same absence that makes masking impossible to add without touching the handlers.

#### 6.4.4.6 Security Zones and Trust Boundaries

The system has two real zones, one control at the outer boundary (none), and two zones that its design would need and does not have.

```mermaid
flowchart LR
    subgraph Untrusted["Untrusted zone - no controls applied"]
        Browser["Browser<br/>same-origin fetch of /products"]
        ScriptedClient["Scripted client<br/>curl, httpx, Swagger UI"]
        UnknownActor["Unauthenticated actor<br/>any path that reaches the port"]
    end

    subgraph Boundary1["Boundary 1 - TCP 8000, plain HTTP, no control"]
        PlainPort["All interfaces, no TLS<br/>no authentication, no rate limit<br/>no allow-list or WAF"]
    end

    subgraph AppZone["Zone 1 - application process and container filesystem"]
        UvicornProc["uvicorn single worker<br/>runs as root, reveals Server header"]
        Router["FastAPI router<br/>8 application routes<br/>zero security dependencies"]
        Contract["Pydantic contracts<br/>shape and range only"]
        Credential["PBKDF2 credential module<br/>the only security control"]
        SessionUnit["SQLAlchemy session per request"]
        Assets["/static and /templates<br/>served from the same filesystem"]
    end

    subgraph Boundary2["Boundary 2 - in-process engine, no credential"]
        Engine["sqlite engine<br/>check_same_thread false"]
    end

    subgraph DataZone["Zone 2 - data at rest, unencrypted"]
        DbFile[("shop.db plaintext<br/>container writable layer<br/>no volume, no backup")]
        Verifiers["users.password_hash<br/>97-character verifier"]
        Identities["users.name and users.email<br/>clear text"]
        OrderRows["orders rows<br/>clear text with attribution"]
    end

    subgraph MissingZones["Zones this repository does not have"]
        KeyZone["Key and secret zone<br/>no env vars, no KMS, no HSM"]
        OpsZone["Operations zone<br/>no audit log, no metrics, no alerting"]
    end

    Browser --> PlainPort
    ScriptedClient --> PlainPort
    UnknownActor --> PlainPort
    PlainPort --> UvicornProc
    UvicornProc --> Router
    UvicornProc --> Assets
    Router --> Contract
    Contract --> Credential
    Router --> SessionUnit
    SessionUnit --> Engine
    Engine --> DbFile
    DbFile --- Verifiers
    DbFile --- Identities
    DbFile --- OrderRows
    KeyZone -.->|"nothing to hold: no key is used"| Credential
    OpsZone -.->|"no record leaves the process"| Router
```

| Boundary | Control that would normally sit on it | What is there instead |
|---|---|---|
| Untrusted client → service | TLS, authentication, rate limiting, request-size cap | A plain `0.0.0.0:8000` socket inside a root container |
| Service → data store | Separate credential, least-privilege database user, network hop | A same-process embedded engine opening a relative-path file |
| Service → secret store | Injector, KMS call, HSM binding | No secret layer of any kind (6.4.4.3) |
| Service → operations | Audit stream, metrics, alerting | Uvicorn's access log on stderr (6.4.3.6) |

The trust model that results is a single flat zone: anything that can open a TCP connection to port 8000 is inside every boundary the system has, because the only remaining distinction — whether a caller knows a password — is never consulted after `POST /login` returns.


### 6.4.5 Security Control Matrix

This matrix records every control the section brief names, plus the deployment controls that carry the same risk, and states for each whether the repository implements it. Status is decided from code, configuration and runtime behaviour, never from intent; where a control is absent the evidence column names the search or probe that established the absence.

#### 6.4.5.1 Coverage Summary

| Domain | Implemented | Partial | Absent |
|---|---|---|---|
| Authentication (AC-01 to AC-18) | 6 | 0 | 12 |
| Authorization (AZ-01 to AZ-12) | 0 | 1 | 11 |
| Data protection (DP-01 to DP-14) | 3 | 1 | 10 |
| Operational and deployment (OP-01 to OP-12) | 3 | 0 | 9 |
| **Total (56 controls)** | **12** | **2** | **42** |

Every implemented control sits in one of two places: the credential module in `security.py` and the Pydantic contracts in `schemas.py`. No control is implemented in a middleware, a dependency, a database grant or a deployment manifest, because none of those layers is populated.

#### 6.4.5.2 Authentication Controls

| ID | Control | Status | Evidence |
|---|---|---|---|
| AC-01 | Credential stored as a salted, slow hash | Implemented | PBKDF2-HMAC-SHA256 (`security.py:5`) |
| AC-02 | Constant-time verifier comparison | Implemented | `hmac.compare_digest` (`security.py:12`) |
| AC-03 | Salt at least 32 bits, unique per password | Implemented | `os.urandom(16)` — 128 bits (`security.py:4`) |
| AC-04 | Hash cost meets current guidance (600,000 for PBKDF2-HMAC-SHA256 per OWASP) | Absent | `120_000` hard-coded in both functions (`security.py:5`, `11`) |
| AC-05 | Stored verifier identifies algorithm and cost, enabling rehash | Absent | Format is `salt_hex$digest_hex` only; no prefix (`security.py:6`) |
| AC-06 | Single-factor password minimum of 15 characters (NIST SP 800-63B-4) | Absent | `min_length=8` (`schemas.py:6`); no second factor exists |
| AC-07 | Maximum length permits at least 64 characters | Implemented | `max_length=128` (`schemas.py:6`) |
| AC-08 | Screening against known-breached passwords | Absent | No blocklist, wordlist or breach API in the tree |
| AC-09 | No composition or periodic-rotation requirement | Implemented | Only length is constrained (`schemas.py:6`) |
| AC-10 | Identical response for unknown account and wrong password | Implemented | One `401 "Invalid credentials"` for both (`app.py:35-36`) |
| AC-11 | Response time independent of account existence | Absent | Measured 21.5 ms vs 1.76 ms — a 12.2× oracle |
| AC-12 | Failed-attempt throttling, lockout or backoff | Absent | No counter, delay or limit; cost per attempt ~20 ms, unlimited |
| AC-13 | Second factor (TOTP, WebAuthn, push) | Absent | No code, column or dependency |
| AC-14 | Session created and bound to the caller | Absent | Login returns `message` and `user_id` only (`app.py:37`) |
| AC-15 | Token issued and validated on later requests | Absent | No JWT, API key or opaque token; OpenAPI declares no scheme |
| AC-16 | Address ownership verified before the account is usable | Absent | `EmailStr` validates syntax only (`schemas.py:5`) |
| AC-17 | Account disablement and credential rotation | Absent | No route updates or deletes a user (section 6.2.7) |
| AC-18 | Authentication contract distinct from registration contract | Absent | `POST /login` typed as `UserCreate`, so `name` is mandatory and short passwords are `422` (`app.py:33`) |

#### 6.4.5.3 Authorization Controls

| ID | Control | Status | Evidence |
|---|---|---|---|
| AZ-01 | Route-level authentication dependency | Absent | Live route table reports an empty dependency list for all eight application routes |
| AZ-02 | Role or group model | Absent | No role, admin or scope column (`models.py:4-9`) |
| AZ-03 | Permission or scope model with grant and revoke | Absent | No permission table, policy file or administrative endpoint |
| AZ-04 | Object-level ownership check on reads | Absent | `Order.id` lookup with no owner predicate (`app.py:62`); cross-user read returned `200` |
| AZ-05 | Attribution taken from an authenticated principal | Absent | `user_id` read from the request body (`schemas.py:14`, `app.py:50-57`) |
| AZ-06 | Catalogue mutation restricted to a privileged actor | Absent | Anonymous `POST /products` returned `201` |
| AZ-07 | Deny-by-default policy | Absent | Allow-all: every route serves anonymous callers |
| AZ-08 | Error messages avoid disclosing protected state | Partial | `401` is uniform, but `409 "Email already registered"` confirms any address (`app.py:27`) |
| AZ-09 | Interactive API documentation restricted outside development | Absent | `/docs`, `/redoc` and `/openapi.json` all returned `200` |
| AZ-10 | Security-event audit log | Absent | No `logging` import, logger or audit table (section 5.4.2) |
| AZ-11 | Tamper-evident log retention independent of the process | Absent | Uvicorn writes unstructured text to the container's streams (`Dockerfile:7`) |
| AZ-12 | `WWW-Authenticate` challenge on `401` | Absent | Verified absent from the `401` response headers (RFC 9110 §15.5.2) |

#### 6.4.5.4 Data-Protection Controls

| ID | Control | Status | Evidence |
|---|---|---|---|
| DP-01 | Encryption in transit | Absent | Plain HTTP; TLS handshake on port 8000 fails with `WRONG_VERSION_NUMBER` |
| DP-02 | HSTS or forced HTTPS redirect | Absent | No such header or middleware on any response |
| DP-03 | Encryption at rest | Absent | `sqlite:///./shop.db`, no cipher layer (`database.py:4`) |
| DP-04 | Key management with rotation | Absent | No key material exists anywhere in the tree |
| DP-05 | Secrets loaded from the environment or a secret store | Absent | `os.environ`, `getenv` and `dotenv` return zero matches |
| DP-06 | Response allow-list or field masking | Absent | ORM rows serialised directly, no `response_model` (`app.py:41`, `47`, `58`, `64`) |
| DP-07 | Boundary validation of type, length and range | Implemented | `schemas.py:3-16`; `422` before the handler (`app.py:10-11`) |
| DP-08 | Injection-safe data access | Implemented | ORM `Query` only; no raw SQL in the tree (section 6.2.5) |
| DP-09 | Browser security headers (CSP, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`) | Absent | Response headers are `date`, `server`, `content-length`, `content-type` only |
| DP-10 | Explicit cross-origin policy | Partial | No CORS middleware gives an implicit same-origin deny for browsers only |
| DP-11 | Client renders server data without HTML injection | Implemented | `textContent` only in `static/app.js:3-8`; no `innerHTML` or `eval` |
| DP-12 | Erasure path for personal data | Absent | No delete route or statement (section 6.2.7) |
| DP-13 | Defined retention limit | Absent | No timestamp column on any table, so age cannot be computed |
| DP-14 | Certificate provisioning and lifecycle | Absent | No certificate, terminator or ACME configuration in the repository |

#### 6.4.5.5 Operational and Deployment Controls

| ID | Control | Status | Evidence |
|---|---|---|---|
| OP-01 | Container runs as a non-root user | Absent | No `USER` instruction in `Dockerfile:1-7` |
| OP-02 | Build context minimised and secrets excluded | Absent | No `.dockerignore`; `COPY . .` (`Dockerfile:5`) would bake in a local `.env` or `shop.db` |
| OP-03 | Base image pinned by digest | Absent | `python:3.12-slim` floating tag (`Dockerfile:1`) |
| OP-04 | Dependency versions pinned exactly | Implemented | Seven exact pins (`requirements.txt:1-7`) |
| OP-05 | Dependency hash pinning or vulnerability scanning | Absent | No `--require-hashes`, lock file, scanner, CI pipeline or Dependabot configuration |
| OP-06 | Liveness endpoint for monitoring | Implemented | `GET /health` returns a constant body (`app.py:20-22`) |
| OP-07 | Least-privilege database access | Absent | The process owns the file as root; SQLite offers no grants |
| OP-08 | Backup and tested restore of protected data | Absent | No dump, snapshot or restore procedure (section 6.2.9) |
| OP-09 | Persistent, access-controlled storage for the database | Absent | No `VOLUME`; `shop.db` sits in the writable layer |
| OP-10 | Security regression tests in the suite | Absent | Only `login.status_code == 200` is asserted (`tests/test_e2e.py:12-13`); no `401`, `403` or bypass test |
| OP-11 | Documented security boundary | Implemented | `README.md:36` forbids real customer data |
| OP-12 | Repository content integrity | Absent | Unresolved merge-conflict markers at `README.md:1`, `37`, `39` contradict the commit that claims to resolve them |


### 6.4.6 Compliance Requirements and Controls

The repository implements **no compliance programme**: there is no control catalogue, no risk assessment, no data-protection impact assessment, no processing record, no certification or attestation, and no policy document of any kind. What follows maps the code's observed behaviour against the external baselines that bear on it, so a reviewer can see which requirements are met, which are not, and what each would cost to close. It is a gap analysis of this code base, not a claim of conformity for any deployment built on it.

`README.md:36` supplies the only governance statement in the repository — "Authentication is simplified for test-fixture purposes; do not use this demo for real customer data" — which places every unmet requirement below inside the project's declared scope rather than outside its awareness.

#### 6.4.6.1 Applicable Frameworks and Their Status

| Framework or standard | Why it bears on this code | Status against this repository |
|---|---|---|
| NIST SP 800-63B-4 (July 2025) | Governs password and authenticator requirements for the one authenticator the system has | 4 of 9 examined requirements met |
| OWASP Password Storage Cheat Sheet | Sets the PBKDF2-HMAC-SHA256 cost floor at 600,000 iterations | Not met — 120,000 iterations |
| OWASP ASVS | Verifiable web-security requirements across authentication, session, access control, validation, logging and communications | Authentication partially met; session, access control, logging and communications unmet |
| RFC 9110 | Requires a `WWW-Authenticate` challenge on a `401` response | Not met — header absent |
| PCI DSS | Would attach only if cardholder data were processed | Core requirements do not attach — no payment field exists in the schema; the environmental requirements (segmentation, encryption in transit, logging) would fail |
| GDPR-style data-protection regimes | Personal identifiers and behavioural records are stored | Unmet on storage limitation, erasure, access and breach detection |
| SOC 2 / ISO/IEC 27001 | Would require auditable access control, logging, change management and vulnerability management | No evidence exists for any of them |

#### 6.4.6.2 Authentication and Credential Requirements

| Requirement | Source | Status | Gap to close |
|---|---|---|---|
| PBKDF2-HMAC-SHA256 with at least 600,000 iterations | OWASP | Not met | 120,000 hard-coded; raising it invalidates every stored verifier because cost is not recorded (6.4.2.2) |
| Minimum 15 characters for a single-factor password | NIST SP 800-63B-4 | Not met | 8 characters (`schemas.py:6`), and no second factor exists |
| Permit at least 64 characters | NIST SP 800-63B-4 | Met | 128 permitted (`schemas.py:6`); PBKDF2 has no truncation limit |
| Impose no composition or rotation rules | NIST SP 800-63B-4 | Met | Only length is constrained; no expiry or complexity rule exists |
| Screen new passwords against a breach blocklist | NIST SP 800-63B-4 | Not met | No blocklist, dictionary or breach service is consulted |
| Salt of at least 32 bits | NIST SP 800-63B-4 | Met | 128-bit `os.urandom(16)` per password (`security.py:4`) |
| Store the scheme and cost factor with each verifier | NIST SP 800-63B-4 | Not met | The stored value is `salt_hex$digest_hex` and carries neither (`security.py:6`) |
| Limit consecutive failed attempts to at most 100 per account | NIST SP 800-63B-4 | Not met | No counter, no delay, no lockout; attempts are unlimited at ~20 ms each |
| Return a `WWW-Authenticate` challenge with `401` | RFC 9110 §15.5.2 | Not met | Headers are `content-length` and `content-type` only |

#### 6.4.6.3 Access-Control, Logging and Assurance Requirements

| Requirement | Source | Status | Gap to close |
|---|---|---|---|
| Deny by default; authenticate every protected operation | ASVS, SOC 2 | Not met | Allow-all: no route declares a security dependency (6.4.3.1) |
| Enforce authorization at the object level | ASVS | Not met | `GET /orders/{id}` returns any order; cross-user read verified `200` |
| Record security-relevant events with actor and time | SOC 2, ISO/IEC 27001 | Not met | No logging code, no audit table, no timestamp column |
| Protect log integrity beyond the process lifetime | SOC 2 | Not met | Uvicorn writes unstructured text to the container's streams |
| Evidence change management and review | SOC 2, ISO/IEC 27001 | Not met | No CI, no review artifact; `README.md:1`, `37`, `39` still hold conflict markers |
| Manage vulnerabilities in dependencies | ISO/IEC 27001, SOC 2 | Not met | Exact pins only; no hash pinning, scanner or Dependabot configuration |
| Test security behaviour in the delivered suite | ASVS, SOC 2 | Not met | One assertion that login succeeds (`tests/test_e2e.py:12-13`); no `401`/`403`/bypass test |

#### 6.4.6.4 Data-Protection and Privacy Requirements

| Requirement | Source | Status | Gap to close |
|---|---|---|---|
| Encrypt personal data in transit | GDPR Art. 32, PCI DSS, ASVS | Not met | Plain HTTP; TLS handshake on the service port fails |
| Encrypt personal data at rest | GDPR Art. 32 | Not met | Plaintext `shop.db`; only the password verifier resists disclosure (6.4.4.2) |
| Minimise the data collected | GDPR Art. 5(1)(c) | Partly met | Name, email and purchase lines only; no address, phone or payment data |
| Bound storage duration | GDPR Art. 5(1)(e) | Not met | No timestamp column anywhere, so age cannot be computed (section 6.2.7) |
| Honour a right of access or export | GDPR Art. 15 | Not met | No route lists a user's account or orders; orders are readable only by identifier, by anyone |
| Honour erasure | GDPR Art. 17 | Not met | No delete path; a manual delete leaves orphaned orders because foreign keys are unenforced |
| Detect and report a breach | GDPR Art. 33, SOC 2 | Not met | No logging, monitoring, metrics or alerting exists to detect one |
| Keep cardholder data out of scope | PCI DSS | Met | No PAN, CVV, expiry or payment instrument field exists in the schema or the API |

#### 6.4.6.5 Controls That Must Change First

The ordering below is by the risk each removes per unit of change. Only the hash-format item requires a data migration; every other item is additive.

| Priority | Change | Controls it closes | Scale of change |
|---|---|---|---|
| 1 | Add an authentication dependency to the state-changing routes and an owner predicate to the order read | AZ-01, AZ-04, AZ-05 | Requires a session or token first — one dependency plus one `filter` clause |
| 1 | Terminate TLS in front of the service and add the security-header set | DP-01, DP-02, DP-09 | Deployment configuration; no application change |
| 1 | Constant-cost verification for unknown accounts and per-address attempt throttling | AC-11, AC-12 | Hashing a dummy verifier on the miss path plus a counter |
| 2 | Prefix the stored verifier with algorithm and cost, then raise iterations to 600,000 with rehash-on-login | AC-04, AC-05 | Storage-compatible (`VARCHAR(256)` holds a prefix); progressive rehash avoids lockout |
| 2 | Raise the minimum length to 15, or add a second factor | AC-06, AC-13 | `schemas.py:6` for the length; MFA needs a column, an endpoint and a dependency |
| 2 | Emit structured security events with actor, object and timestamp | AZ-10, AZ-11 | Adds a logging module and, for actor attribution, depends on priority 1 |
| 3 | Non-root image user, `.dockerignore`, digest-pinned base, dependency scanning | OP-01, OP-02, OP-03, OP-05 | Container and pipeline configuration only |
| 3 | Load configuration and any key material from the environment; add retention and erasure paths | DP-04, DP-05, DP-12, DP-13 | Needs a timestamp column, which the schema does not have today |


### 6.4.7 Required Diagrams

All three diagram classes the section requires are Mermaid.js sources embedded in the sub-sections above, each captioned with an identifier.

| Diagram | Required class | Location | What it establishes |
|---|---|---|---|
| 6.4-1 | Authentication flow | 6.4.2.7 | The single credential decision: contract check, indexed lookup, PBKDF2 verification, and the two failure branches whose response times differ by 12.2× |
| 6.4-2 | Authorization flow | 6.4.3.4 | That no authorization decision is ever made — the router declares no security dependency, the handler executes with full authority, and the only refusal is shape-based `422` |
| 6.4-3 | Security zone diagram | 6.4.4.6 | Two real zones (untrusted client, application process with its container filesystem, and the unencrypted data file) separated by two boundaries that carry no control, plus the key and operations zones that do not exist |

**Views deliberately omitted.** No session-lifecycle diagram is drawn because no session exists (6.4.2.5), and no token-issuance sequence is drawn because no token is issued (6.4.2.6); drawing either would document a mechanism the repository does not contain. A key-rotation diagram is omitted for the same reason: there is no key material to rotate (6.4.4.3).

**Related views in adjacent sections, not repeated here:** the request-interaction sequence and component boundaries in sections 6.1.2 and 6.1.3, the session-to-file sequence in section 3.5.3, the persistence and index topology in diagrams 6.2-1 and 6.2-2, and the error-handling flow in section 5.4.7, which shows where a `401` becomes the only credential-related outcome on the wire.


### 6.4.8 Security Findings Register

Severity below is rated for the code as shipped and assumes the service is reachable over a network. `README.md:36` declares the fixture boundary, which caps real-world impact only while that boundary is honoured; nothing in the code enforces it.

| ID | Finding | Evidence | Severity |
|---|---|---|---|
| SF-01 | Every application route is served anonymously; no route declares a security dependency | Live route table reports empty dependencies for all eight routes (`app.py:16-64`) | Critical |
| SF-02 | Cross-user order disclosure by sequential identifier | `GET /orders/{id}` primary-key lookup with no owner predicate (`app.py:60-64`); unrelated caller received `200` with the full row | Critical |
| SF-03 | Order attribution is asserted by the caller | `user_id` taken from `OrderCreate` (`schemas.py:14`, `app.py:50-57`); anonymous order for another user returned `201` | High |
| SF-04 | Catalogue mutation is anonymous | `POST /products` returns `201` to an unauthenticated caller (`app.py:43-47`); no price, name or stock review exists | High |
| SF-05 | No transport encryption | Plain HTTP on `0.0.0.0:8000` (`Dockerfile:7`); TLS handshake fails with `WRONG_VERSION_NUMBER` | High |
| SF-06 | Personal and behavioural data stored in plaintext | `sqlite:///./shop.db` with no cipher layer (`database.py:4`); names, addresses and purchase history readable from the file | High |
| SF-07 | No audit trail of any security event | No `logging` import, logger or audit table; only uvicorn access lines exist (section 5.4.2) | High |
| SF-08 | Unlimited credential guessing at ~20 ms per attempt | No throttle, lockout or delay (`app.py:33-37`); each attempt costs one PBKDF2 evaluation (`security.py:5`) | High |
| SF-09 | Account enumeration by both response time and status code | Login measured 21.5 ms for a known address versus 1.76 ms for an unknown one; `POST /users` returns `409 "Email already registered"` (`app.py:27`) | Medium |
| SF-10 | Hashing cost below guidance and not upgradable | 120,000 iterations versus OWASP's 600,000; cost and algorithm absent from the stored `salt_hex$digest_hex` value (`security.py:5-6`) | Medium |
| SF-11 | Password policy permits trivially guessable secrets | 8-character minimum only (`schemas.py:6`); `password` and `aaaaaaaa` both accepted; no breach screening | Medium |
| SF-12 | One mailbox can own multiple unrelated accounts | Case-sensitive `UNIQUE` index (`models.py:8`) with no normalisation; `ALICE@example.com` registered beside `alice@example.com` | Medium |
| SF-13 | No browser-hardening headers and full API disclosure | Response headers limited to `date`, `server`, `content-length`, `content-type`; `/docs`, `/redoc`, `/openapi.json` all return `200` | Medium |
| SF-14 | Container runs as root with an unfiltered build context | No `USER` instruction and `COPY . .` with no `.dockerignore` (`Dockerfile:1-7`); a local `.env` or `shop.db` would be baked into the image | Medium |
| SF-15 | No credential rotation or account disablement | No route updates or deletes a user; a compromised password cannot be changed through the API | Medium |
| SF-16 | No limit on catalogue response size | `GET /products` returns the whole table with no `LIMIT` (`app.py:41`); payload grows with the catalogue | Low |
| SF-17 | Login reuses the registration contract | `POST /login` typed as `UserCreate` (`app.py:33`): `name` is mandatory and ignored, and passwords under 8 characters return `422` before the credential check | Low |
| SF-18 | `401` responses carry no authentication challenge | `WWW-Authenticate` absent from verified `401` headers (RFC 9110 §15.5.2) | Low |
| SF-19 | `verify_password` raises instead of failing closed on a non-string stored value | `AttributeError` on `None` because only `ValueError` and `TypeError` are caught (`security.py:9-14`); unreachable over HTTP, reachable from internal callers | Low |
| SF-20 | Repository content is not clean | Unresolved merge-conflict markers at `README.md:1`, `37`, `39`, despite commit `5b2157e` "Resolve README merge conflict" | Low |

**Findings that are absences rather than defects.** No CSRF, session-fixation, token-forgery, key-compromise, cache-poisoning or cookie-theft finding appears on the list, and their absence is a direct consequence of the missing controls: with no cookie, no token, no key and no session there is nothing for those attack classes to act on. Each would become live the moment authentication is added, which is why the priority-1 items in 6.4.6.5 bundle the session or token decision with the authorization checks that must accompany it.


### 6.4.9 References

- `security.py` — the whole credential control: `os.urandom(16)` salt and PBKDF2-HMAC-SHA256 at 120,000 iterations (line 4-5), the 97-character `salt_hex$digest_hex` format with no algorithm or cost identifier (line 6), constant-time `hmac.compare_digest` (line 12), and the `except (ValueError, TypeError)` guard that omits `AttributeError` (lines 9-14).
- `app.py` — every route and the absence of any security dependency: the app object and static mount (lines 12-14), the login handler that reuses `UserCreate`, returns only `message` and `user_id`, and emits a uniform `401` (lines 32-37), the `409` duplicate-registration disclosure (line 27), the anonymous catalogue write (lines 43-47), order creation that trusts the body's `user_id` (lines 49-58), and the order read with no owner predicate (lines 60-64).
- `schemas.py` — the only policy enforcement point: password `min_length=8, max_length=128` (line 6), `EmailStr` syntax-only validation (line 5), name bounds (line 4), product and quantity ranges (lines 10-11, 16), and the `user_id` field that becomes the asserted attribution (line 14).
- `models.py` — the identity record with no role, status, MFA or timestamp column (lines 4-9), the case-sensitive `UNIQUE` email index (line 8), the 256-character verifier column with unused headroom (line 9), and the `orders.user_id` ownership column that no check consults (line 21).
- `database.py` — the plaintext `sqlite:///./shop.db` engine URL with `check_same_thread=False` (line 4), showing there is no cipher layer and no separate database credential.
- `requirements.txt` — the seven exact pins (lines 1-7) that establish both the supply-chain posture and the absence of any authentication, token, encryption, migration or scanning library; `pytest` and `httpx` appear despite being development-only.
- `Dockerfile` — the floating `python:3.12-slim` base (line 1), `COPY . .` into an image with no `.dockerignore` (line 5), no `USER` instruction, and the plain-HTTP single-worker `CMD` with no TLS flags (line 7).
- `README.md` — the demo-fixture purpose (line 4) and the "do not use this demo for real customer data" boundary (line 36) that contains every finding in this section; also the unresolved merge-conflict markers at lines 1, 37 and 39.
- `.gitignore` — excludes `shop.db` (line 5) and `.env` (line 6), establishing that neither a data artefact nor a secret file is intended for version control, and that no `.dockerignore` extends the same rule to the image build.
- `static/app.js` — the only in-repository client; a same-origin `fetch("/products")` rendered with `textContent` (lines 3-8), which is why no DOM-based cross-site scripting path exists.
- `templates/index.html` — the page served by `GET /`; it holds no server-rendered variable, so no reflected output path exists in the HTML layer.
- `tests/test_api.py` — asserts only `/health` and a `422` product-validation rejection (lines 6-11); no authentication or authorization assertion appears.
- `tests/test_e2e.py` — the register → login → product → order → retrieve flow showing that login is asserted only for `200` (lines 12-13) and that every later call succeeds without a credential (lines 14-19).
- `tests/` — the folder holding both modules; it contains no security-negative test, no fixture override and no authorization test.
- `static/` and `templates/` — the asset folders mounted and rendered by `app.py:13-18`; both are served from the same container filesystem as the database.
- [web] OWASP Foundation, *Password Storage Cheat Sheet* (https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — the 600,000-iteration recommendation for PBKDF2-HMAC-SHA256 (calibrated December 2022, page revised 30 October 2026) used as the cost baseline in 6.4.2.2 and 6.4.6.2.
- [web] NIST, *SP 800-63B-4, Digital Identity Guidelines: Authentication and Authenticator Management*, July 2025 (https://pages.nist.gov/800-63-4/sp800-63b.html; publication record https://csrc.nist.gov/pubs/sp/800/63/b/4/final) — the 15-character minimum for single-factor passwords, the prohibition on composition rules, mandatory breach-blocklist screening, the 100-attempt cap on consecutive failures, the 32-bit salt minimum, and the expectation that scheme and cost factor be stored per password.
- [web] IETF, *RFC 9110 — HTTP Semantics*, §15.5.2 (https://www.rfc-editor.org/rfc/rfc9110.html) — the requirement that a `401` response carry a `WWW-Authenticate` challenge, which the login handler does not send.


## 6.5 Monitoring and Observability

### 6.5.1 Applicability Determination

**Detailed Monitoring Architecture is not applicable for this system.**

The repository contains one observability artefact — `GET /health` returning a constant body (`app.py:20-22`) — and nothing else. A case-insensitive search of all 13 tracked files for 52 observability terms (`logging`, `logger`, `print(`, `asctime`, `request_id`, `correlation`, `trace`, `span`, `metric`, `counter`, `histogram`, `gauge`, `latency`, `uptime`, `sla`, `slo`, `prometheus`, `opentelemetry`, `sentry`, `statsd`, `grafana`, `datadog`, `splunk`, `cloudwatch`, `loki`, `kibana`, `elastic`, `middleware`, `add_middleware`, `exception_handler`, `alert`, `pagerduty`, `oncall`, `dashboard`, `runbook`, `postmortem`, `incident`, `escalat`, `HEALTHCHECK`, `restart`, `backup`, `retention`, `instrument`, `perf_counter`, `time.time`, `BackgroundTasks`, `created_at`, `timestamp` and others) returns **no match anywhere**. The pinned dependency set (`requirements.txt:1-7`) carries no metrics, tracing, logging or APM library, and the repository holds no alert rule, dashboard definition, runbook or incident record. There is no monitoring architecture to document because none was built, and the shape of the system explains why: one process, one container, one embedded database file, no configuration surface and no delivery pipeline in which a collector, exporter or prober could be declared.

| Capability | Status | What exists instead | Evidence |
|---|---|---|---|
| Liveness probing | Partial | One route returning the literal `{"status": "ok"}`, with no dependency access | `app.py:20-22`, `tests/test_api.py:6-7` |
| Application metrics | Absent | Nothing: no counter, timer, gauge or histogram, and no `/metrics` route | 52-term search; `app.py:16-64` |
| Log aggregation | Absent | Only uvicorn's default access and error streams on stdout/stderr, uncollected | `Dockerfile:7`; no log driver or collector config |
| Distributed tracing | Not applicable | One process with no post-ingress network hop; no request id, span or context propagation | `Dockerfile:7`, `app.py:12-14` |
| Alert management | Absent | No rule, threshold, notification channel or on-call definition | 52-term search |
| Dashboards | Absent | No dashboard file, query or panel of any kind | 52-term search |
| Dependency health | Absent | The health handler opens no session, so database state is invisible to it | `app.py:20-22`, `database.py:8-13` |
| Business metrics | Absent | No counter and no timestamp column; only `SELECT COUNT(*)`/`SUM()` snapshots are derivable | `models.py:4-24` |

**Four structural facts make a monitoring architecture inapplicable rather than merely missing.**

- **There is one component and one failure domain.** `Dockerfile:7` starts a single uvicorn process; `database.py:4` links SQLite into that process rather than reaching a server. There is no second service to trace a request across, no queue lag to measure and no replica fleet to compare, which removes the subject matter of distributed tracing and fleet-wide dashboards (sections 6.1.1 and 6.1.2).
- **There is no configuration surface.** No module reads an environment variable — `os.environ`, `getenv` and `dotenv` return zero matches — so an exporter, probe path or log level cannot be introduced by deployment configuration; every operational value is a source literal (`database.py:4`, `security.py:5`, `Dockerfile:7`, as recorded in section 3.6.6).
- **There is no delivery or hosting layer to carry instrumentation.** No CI pipeline, manifest, compose file, Helm chart or Terraform module exists (sections 3.6.4 and 3.6.5), so nothing in the repository could define a log driver, sidecar, scrape target or healthcheck directive.
- **The project declares itself a fixture.** `README.md:4` calls it "a demo fixture, not production-ready commerce software" and `README.md:36` forbids the use of real customer data. Operational telemetry beyond liveness has no consumer, because no production deployment is contemplated by the repository.

#### Basic Monitoring Practices To Be Followed Instead

Operational visibility for this system is therefore a set of manual and framework-supplied practices, all of which already exist and none of which requires new code.

| Practice | How it is performed | Signal source | Cadence |
|---|---|---|---|
| Liveness check | External HTTP `GET /health`; assert status `200` and body `{"status": "ok"}` | `app.py:20-22`; payload pinned by `tests/test_api.py:6-7` | Per probe interval chosen by the operator |
| Access-line review | Read the container's **stdout**; each line is `<level> <client_addr> - "<request_line>" <status_code>` | uvicorn `uvicorn.access` logger, INFO, default format | Continuous stream, read on demand |
| Error-stream review | Read the container's **stderr** for tracebacks plus uvicorn's startup and shutdown lines | uvicorn `uvicorn.error` and `uvicorn` loggers, INFO, default format | After every restart or reported failure |
| State snapshot | Run `SELECT COUNT(*)` on `users`, `products`, `orders` and `SELECT SUM(total) FROM orders` with any SQLite client opened against `shop.db` | `models.py:4-24`, file from `database.py:4` | Manual, on demand |
| Contract regression gate | `pytest -v` before shipping: asserts the health payload and the `422` validation path | `tests/test_api.py:6-11` | Per change |
| End-to-end smoke test | `pytest -v`: register → login → create product → create order → retrieve order | `tests/test_e2e.py:7-19` | Per change |

**What these practices cannot do, stated plainly.** The health probe cannot detect a database fault, because its handler touches nothing (`app.py:20-22`); an access line carries neither a duration nor a timestamp, so latency percentiles and rate-over-time cannot be computed from it (see 6.5.2); nothing is retained once the container is replaced, because no log driver or volume is declared (`Dockerfile:1-7`); and no rate can be derived from the database at all, since none of the three tables has a time column (`models.py:4-24`).

#### Scope of the Remainder of This Section

Sections 6.5.2 through 6.5.5 record each required monitoring area as an **as-is finding plus the minimum practice that stands in its place**, and draw the three required diagrams as views of the signals that actually exist. They do not propose a monitoring stack for a system that has none. Section 5.4.1 summarises these gaps as a cross-cutting concern and section 6.4.3.6 treats the same absence from the audit and non-repudiation angle; this section is the full treatment of the operational view.


### 6.5.2 Monitoring Infrastructure

No metrics pipeline, log pipeline, tracing backend, alerting engine or dashboard exists in the repository, and the deployment declares nothing that would create one: `Dockerfile:7` passes only `--host` and `--port` to uvicorn, with no `--log-config`, no log driver, no sidecar and no volume (`Dockerfile:1-7`). What actually carries operational information out of the process is the pair of streams that uvicorn opens by default, plus the database file. Diagram 6.5-1 shows that flow and marks every layer the repository does not have.

**Diagram 6.5-1 — Monitoring architecture as built: two streams, one probe, and the absent pipeline** (indexed in 6.5.5):

```mermaid
flowchart TB
    subgraph Callers["Callers - outside the container"]
        Browser["Browser page<br/>static/app.js fetch of /products"]
        Scripted["Scripted client<br/>curl, httpx, Swagger UI"]
        Prober["Operator or external prober<br/>GET /health on an interval"]
    end

    subgraph Process["One uvicorn process - Dockerfile line 7"]
        Router["FastAPI router<br/>eight routes, app.py 16-64"]
        HealthRoute["GET /health<br/>constant ok, touches no dependency"]
        AccessLogger["uvicorn.access at INFO<br/>one access line per request"]
        ErrorLogger["uvicorn.error at INFO<br/>startup, shutdown, tracebacks"]
        DbFile[("shop.db<br/>journal_mode delete")]
    end

    subgraph Streams["Container streams - nothing attached to read them"]
        StdOut["stdout"]
        StdErr["stderr"]
    end

    subgraph Manual["Practices available today"]
        ReadOut["Read access lines by hand"]
        ReadErr["Read tracebacks by hand"]
        Snapshot["SQL snapshot:<br/>COUNT rows, SUM order totals"]
    end

    subgraph Absent["Not present anywhere in the repository"]
        Collector["Log collector or agent"]
        Store["Metrics store or time series"]
        Apm["APM or tracing backend"]
        Rules["Alert rules and routing"]
        Boards["Dashboards"]
    end

    Browser -->|"HTTP"| Router
    Scripted -->|"HTTP"| Router
    Prober -->|"HTTP"| HealthRoute
    Router --> DbFile
    Router --> AccessLogger
    Router --> ErrorLogger
    HealthRoute --> AccessLogger
    AccessLogger --> StdOut
    ErrorLogger --> StdErr
    StdOut --> ReadOut
    StdErr --> ReadErr
    DbFile --> Snapshot
    StdOut -.->|"no driver declared"| Collector
    StdErr -.->|"no driver declared"| Collector
    Collector -.-> Store
    Store -.-> Rules
    Store -.-> Boards
    Apm -.->|"never deployed"| Router
```

Every solid arrow exists in the shipped system; every dashed arrow is a layer that would have to be added outside the repository.

#### Metrics Collection

**As-is: there is no metric.** No counter, timer, gauge or histogram is created or emitted; there is no `/metrics` route among the eight application paths (`app.py:16-64`), no middleware registered on the app object (`app.py:12-14`), and no metrics library in `requirements.txt:1-7`. The unit of work is a request, and the only per-request record of it is the framework's access line.

The access line's fields are fixed by uvicorn's built-in logging configuration, which the image does not override:

```text
%(levelprefix)s %(client_addr)s - "%(request_line)s" %(status_code)s
```

That yields method, path, protocol, status and client address — and nothing else. It carries **no duration and no timestamp**, which decides what can and cannot be computed from logs at all.

| Signal | Derivable from the access line | Why | Evidence |
|---|---|---|---|
| Request count by path and status | Yes | `request_line` holds method and path; `status_code` follows | uvicorn access format |
| Error and refusal ratios | Yes | 4xx and 5xx counts per path are visible as status values | `app.py:24-64` |
| Caller distribution | Yes, per address | `client_addr` is logged | uvicorn access format |
| Response latency | No | The format has no duration field and the app times nothing | format above; 52-term search |
| Per-request identity | No | No user, session or request id exists to log (sections 6.4.2.5, 5.4.2) | `app.py:32-37` |
| Event time | No, not from the line | The format has no `asctime`; ordering depends on the collector that reads the stream | uvicorn access format |

**Practice instead.** Count access lines by path and status, and rely on the container runtime or log collector to tag each line with the time it was read. That is sufficient for volume and error-ratio questions and insufficient for latency; measuring latency requires either a code change (timing middleware) or a reverse proxy in front of the service, neither of which exists.

#### Log Aggregation

**As-is: two unstructured streams, no aggregation.** Uvicorn's default configuration sends the access logger to `stdout` and the error logger to `stderr`, both at `INFO`, in the single-line text formats shown above. The application itself writes nothing: `logging`, `logger`, `print(` and `asctime` return zero matches across the tree, so a `409`, a `401` or a `404` leaves only a status code in the access stream (section 5.4.2).

| Stream | Producer | Format | Destination |
|---|---|---|---|
| Access | `uvicorn.access` logger, one line per request including `/health` and `/static/*` | `INFO <client_addr> - "<method> <path> HTTP/1.1" <status>` | `stdout` |
| Error | `uvicorn` / `uvicorn.error` loggers: startup banner, shutdown lines, unhandled-exception tracebacks | `INFO <message>` or a full traceback | `stderr` |

There is no collector, no forwarder, no rotation policy, no retention period and no index — `requirements.txt:1-7` contains no logging handler for files or networks, and no compose, Kubernetes or host definition exists in which a log driver could be set (section 3.6.5). Logs therefore exist for exactly as long as the container's streams exist and are readable only through the container runtime.

**Practice instead.** Attach a log driver to the container so both streams leave the host, and keep a fixed retention window on the sink. Because the format is uvicorn's default and no `--log-config` overrides it (`Dockerfile:7`), a fixed parse pattern on `<level> <addr> - "<request>" <status>` remains valid; switching to structured JSON output is a deployment-flag change (`--log-config`), not a code change. Recording domain outcomes inside the log — who registered, which order was created, which handler refused — cannot be done without adding logging calls to the handlers, and is recorded as an open gap in section 6.4.6.5.

#### Distributed Tracing

**As-is: inapplicable, and its single-process substitute is also absent.** A request crosses exactly one network boundary — the client's HTTP call — and every step after it is a synchronous Python call inside one interpreter (`app.py:16-64`, `database.py:8-13`; section 6.1.3). There is no second service, no message broker and no outbound HTTP client in the application code, so there is no distributed trace to reconstruct.

What is missing even locally is request scoping. No request id is generated, no correlation header is read or propagated, and no span exists, so two concurrent requests are distinguishable only by their client address and their order in the stream. A traceback on `stderr` from an unhandled exception — for example the `IntegrityError` a concurrent duplicate registration produces, or a `database is locked` `OperationalError` — cannot be tied to the specific access line or the specific caller that caused it when more than one client is active.

**Practice instead.** Correlate an error line to a request by client address plus the collector's timestamp, over the narrow window in which the two lines appear. This is workable because there is one hop and typically one caller; it degrades where several clients share one address behind NAT, at which point only a request-id change in code would restore correlation.

#### Alert Management

**As-is: no alert exists, and the first detector is usually the client.** There is no rule, no threshold, no notification channel, no paging integration and no severity taxonomy anywhere in the tree. The only place a failure is reported is the browser: on a non-OK status or a network error the page replaces its output with `Unable to load products: <message>` (`static/app.js:6-8`). Server-side, an unhandled exception produces a traceback on `stderr` and a `500` in the access line, and a saturated database produces `database is locked` after the SQLite busy wait expires — a measured 5.00 s with the engine configured as in `database.py:4`.

**Practice instead.** Two alerts are all the shipped signals can support, and both are operated outside the repository:

| Alert | Condition | Notification route | What it can and cannot mean |
|---|---|---|---|
| Process unavailable | Consecutive external probes of `GET /health` fail or return a non-`200` status | Whatever channel the operator watches; no integration exists in the repository | Means the process is not answering HTTP. A `200` does not mean the system works |
| Unhandled exception observed | A traceback appears on the container's `stderr` | Manual review of the error stream, or a sink rule on the collector | Means one request failed in a way the code did not anticipate; rate and cause need the access stream |

Because `GET /health` returns a constant and never touches the database (`app.py:20-22`), no alert based on it can detect a data-tier failure; the closest available substitute is a human or scripted `GET /products`, which does open a session (`app.py:39-41`).

#### Dashboard Design

**As-is: no dashboard exists** — no dashboard definition, query file or panel configuration is present in any of the 13 tracked files. The nearest equivalent is `GET /docs`, the framework-generated OpenAPI page (`app.py:12` creates the app with default documentation routes), which describes the API but reports nothing about its operation.

**Practice instead.** A single static panel built from the two streams and one database snapshot. Diagram 6.5-3 lays it out; it is deliberately minimal because four of its five inputs do not exist today.

**Diagram 6.5-3 — Dashboard layout for the signals that exist** (indexed in 6.5.5):

```mermaid
flowchart TB
    subgraph Panel["Single operations panel - no dashboard product present"]
        direction TB
        Row1["Availability strip<br/>GET /health result per probe interval<br/>up or down, last interval and 24 hours"]
        Row2["Traffic and error counters<br/>access lines grouped by path and status<br/>total, 4xx count, 5xx count"]
        Row3["Exception feed<br/>tracebacks read from stderr<br/>count and latest message"]
        Row4["State snapshot<br/>users, products, orders row counts<br/>SUM orders.total as gross value"]
        Row5["Capacity note, static text<br/>one worker, 40 threads, 15 connections<br/>5 s SQLite busy wait"]
    end

    AccessSrc["stdout access stream"] --> Row2
    ErrorSrc["stderr error stream"] --> Row3
    ProbeSrc["external /health probe"] --> Row1
    DbSrc[("shop.db snapshot query")] --> Row4
    CodeSrc["Dockerfile and database.py constants"] --> Row5
```

| Panel | Data source | Refresh | Failure it would reveal |
|---|---|---|---|
| Availability strip | External probe of `GET /health` | Per probe interval | Process down, hung or not listening |
| Traffic and error counters | Parsed access lines, grouped by path and status | Batch or rolling window | Rising 5xx rate, unexpected 4xx bursts, endpoint no longer called |
| Exception feed | `stderr` tracebacks | Continuous | The unhandled-failure classes in section 5.4.3 |
| State snapshot | `SELECT COUNT(*)`, `SELECT SUM(total) FROM orders` on `shop.db` | Manual or periodic job | The database is missing, empty or reverting — the failure no health probe can see |
| Capacity note | Static values from `Dockerfile:7`, `database.py:4` | Never changes | Nothing; it tells the reader where the hard limits are (6.5.3) |

Two properties of this layout follow from 6.5.2's earlier findings and should not be worked around on the panel: there is no latency series to chart, because the access line has no duration, and there is no time series for domain volume, because no table carries a timestamp.


### 6.5.3 Observability Patterns

The system exposes one health signal, no performance counters, no business counters, no declared service level and no capacity metric. Each pattern below is recorded as it stands, followed by the smallest practice the existing signals can support.

#### Health Checks

**As-is.** One route, one constant body, no dependency access:

```python
@app.get("/health")
def health():
    return {"status": "ok"}          # app.py:20-22
```

`tests/test_api.py:6-7` pins the contract by asserting the decoded body equals exactly `{"status": "ok"}`, so the payload shape is executable specification. The response is `200` with `content-type: application/json` for as long as the process can dispatch a request.

| Probe class | Endpoint | What it actually proves | What it cannot detect |
|---|---|---|---|
| Liveness | `GET /health` (`app.py:20-22`) | The interpreter is running, the router accepts connections and a JSON response can be built | An unusable `shop.db`, missing tables, a saturated writer, an unwritable filesystem, or a template that fails to render |
| Readiness | None | — | Whether the instance can serve a database-backed request at all |
| Dependency | None (no query is issued) | — | Any data-tier fault; the handler opens no session (`database.py:8-13` is never invoked here) |
| Startup | None declared | — | A failure after bind, such as `Base.metadata.create_all` failing at import (`app.py:11`) |

**The image declares no healthcheck**, so the container runtime has no health state to show (`Dockerfile:1-7` contains no `HEALTHCHECK`); a probe must be configured by whoever runs the container. Two startup facts bound what a probe can ever observe: the schema is created at import (`app.py:11`), and `StaticFiles(directory="static")` resolves the asset directory at import (`app.py:13`), so a missing `static/` directory or an unwritable working directory prevents the process from binding at all — visible only as a traceback on `stderr` and a refused connection. A process that binds has therefore already passed those two checks; everything that can still go wrong afterwards is invisible to `/health`.

**Practice instead.** Probe `GET /health` from outside on a fixed interval and assert both the `200` and the body, exactly as `tests/test_api.py:6-7` does. Treat `GET /products` as a manual dependency probe — it opens a session and performs a query (`app.py:39-41`), so it is the only endpoint whose success implies the database is readable — and treat a `200` from `/health` as proof of nothing beyond liveness.

#### Performance Metrics

**As-is: no latency, throughput or saturation metric is produced.** No handler is timed, no middleware is registered, and the access line has no duration field, so response time is unmeasured by the system itself. The quantitative facts that do exist come from measurement of the code outside production and from fixed structural constants:

| Metric | Definition and available derivation | Operating threshold | Source |
|---|---|---|---|
| Request volume | Count of access lines per path; `request_line` carries method and path | No threshold declared; baseline is the operator's | uvicorn access format |
| Server-error ratio | Access lines with status `5xx` divided by all lines, per path and window | 5 % of requests over a 5-minute window | `app.py:24-64`; unhandled classes in 5.4.3 |
| Client-error ratio | Access lines with status `4xx`, by status value | Investigate a sustained rise; `401` and `409` are expected traffic | `app.py:27`, `36`, `53`, `63` |
| Credential operation rate | `1000 ms ÷ 19.56 ms` per core → about **51 per second per core** | Sustained rate near the ceiling means CPU saturation | measured on `security.py:5` |
| SQLite write availability | No metric; a contended writer waits **5.00 s** and then raises `database is locked`, surfacing as a `500` | Any occurrence is an incident, not a threshold | measured on `database.py:4` |
| Concurrent in-flight requests | Not observable; bounded structurally at 40 threads and 15 pooled connections | 15 concurrent database requests | 6.1.4; `database.py:4` |
| Response latency | **Not derivable** — no duration in the code or the log format | Cannot be set without instrumenting a timing layer | uvicorn access format; 52-term search |

**Alert threshold matrix.** No threshold, severity or rule exists in the repository; the matrix below states the only conditions the shipped signals can raise, with values chosen so that a single ordinary failure does not page, and each anchored to a measured or structural fact above.

| Signal | Trigger | Severity | First response |
|---|---|---|---|
| `GET /health` | Three consecutive probe failures, probe interval 1 minute | Critical | Confirm the container is running, then read `stderr` for the startup or shutdown reason |
| `GET /health` up, `GET /products` `500` | Any single occurrence | Critical | The data tier is unreachable or locked; check `shop.db` writability and lock waiters |
| `5xx` ratio | Above 5 % of requests over 5 minutes | High | Read tracebacks on `stderr`; look for `IntegrityError` and `database is locked` |
| `401` volume from one address | Sustained above roughly 60 per minute (near the ~51/s/core credential ceiling with headroom) | Medium | Treat as credential guessing: no throttle exists (6.4.2.2, 6.4.5 AC-12) |
| `409` volume from one address | Sustained rise on `POST /users` | Medium | Treat as address enumeration (6.4.2.1) |
| Traceback observed | Any unhandled exception line on `stderr` | High when it repeats, Low when isolated | Classify against the error table in 5.4.3 |

#### Business Metrics

**As-is: no business event is counted, recorded with a time, or attributed.** No handler increments anything, no audit record is written (6.4.3.6), and — decisively — **no table carries a timestamp column**: `users`, `products` and `orders` hold only the columns declared in `models.py:4-24`. Every business figure is therefore a snapshot, never a rate.

| Metric | Derivation available today | Structural limitation | Evidence |
|---|---|---|---|
| Registered users | `SELECT COUNT(*) FROM users` | No creation time, so no signup rate; the `UNIQUE` index is case-sensitive, so one mailbox can occupy several rows | `models.py:4-9`; 6.4.2.1 |
| Catalogue size | `SELECT COUNT(*) FROM products` | Retries duplicate rows (no unique name), so the count mixes inventory with duplicates | `models.py:11-16`; 6.1.3 |
| Orders placed | `SELECT COUNT(*) FROM orders` | No timestamp and no status column: every order is permanently "open", and none can be aged or cancelled | `models.py:18-24` |
| Gross order value | `SELECT SUM(total) FROM orders` | `total` is computed once at creation as `round(price × quantity, 2)` with no currency column, and has no relation to stock, which is never decremented | `app.py:50-57`, `models.py:12-24` |
| Inventory level | `SELECT SUM(stock) FROM products` | `stock` is written only at product creation; no code path decrements it, so it is not a current availability figure | `app.py:43-47` |
| Conversion or funnel | Not derivable | No session, no identity on any later request and no event record, so no sequence can be reconstructed | 6.4.2.5; `app.py:32-37` |

**Practice instead.** Snapshot the four counts and the gross value on a schedule the operator chooses, and diff consecutive snapshots to obtain deltas. Deltas are the only substitute for rates, they cannot be attributed to a time window shorter than the snapshot interval, and they cannot be split by user, because no request carries an identity after login.

#### SLA Monitoring

**As-is: no service level is declared.** No availability target, latency objective, error budget, throughput commitment or support window appears in the README, the Dockerfile or the code (section 5.4.5), and the recovery objectives are undefined because no backup or restore artefact is produced (sections 5.4.6 and 6.1.5). Nothing measures compliance, and no mechanism could report a breach.

| Objective | Proposed target | Signal that would measure it | Measurable today |
|---|---|---|---|
| Availability | 99.5 % of one-minute `GET /health` probes return `200` with the expected body | External prober or access-line status counts for `/health` | Yes |
| Successful-request ratio | 99 % of application requests return a status below `500` | Access-line status counts per path | Yes |
| Latency | Not stated — a placeholder target would be unverifiable | None: no duration is recorded anywhere | No |
| Dependency availability | 99.5 % of `GET /products` calls succeed | Access lines for `/products` | Yes, as a proxy |
| Recovery point and time | Undefined; the only recovery is restarting into an empty database | None | No |

Any target in the table is an operator decision, not a repository fact; the rows marked "No" are the objectives this system cannot hold itself to without code or deployment changes, and stating them would misrepresent what can be observed.

#### Capacity Tracking

Capacity is fixed by constants rather than by configuration, so it can be tracked as a static ceiling and compared with observed volume. Each bound is a property of the shipped files:

| Dimension | Hard bound | Where it is fixed | Observable today |
|---|---|---|---|
| Worker processes | 1 per container | `Dockerfile:7` starts uvicorn with no `--workers` | Container process count |
| Concurrent requests | 40 threads (anyio worker-thread limiter used by the eight synchronous handlers) | `app.py:16-64`; 6.1.4 | No metric; inferred from volume and latency complaints |
| Concurrent database requests | 15 pooled connections, 30 s checkout timeout, then a `500` | `database.py:4`; SQLAlchemy file-SQLite default pool | No metric; visible only as `5xx` |
| Write concurrency | 1 writer; a competitor waits 5.00 s then fails | `database.py:4`, measured | `database is locked` traceback |
| Credential throughput | About 51 operations per second per core at 19.56 ms each | `security.py:5`, measured | `401`/`201` rates on `/users` and `/login` |
| Response size of `GET /products` | Full table, no `LIMIT` or pagination | `app.py:41` | Access-line count only; no byte count exists |
| Durable storage | `shop.db` in the container's writable layer, no volume, no retention policy | `Dockerfile:1-7`, `.gitignore:5` | Filesystem inspection of the container |

**Practice instead.** Track two numbers against the table: in-flight requests against the 15-connection ceiling, and observed credential operations per second against the per-core hashing ceiling. Beyond those, capacity review is a static exercise — reread `Dockerfile:7` and `database.py:4` whenever either changes, because both ceilings live in those two lines and nowhere else.


### 6.5.4 Incident Response

The repository contains no incident-response artefact of any kind: no alert route, no escalation policy, no runbook, no post-mortem template and no improvement log (zero matches for `runbook`, `postmortem`, `incident`, `escalat`, `oncall` and `pagerduty` across all 13 tracked files). Response therefore proceeds entirely through the two streams and the operator's judgement. Diagram 6.5-2 traces that path as it exists and marks the two additions that would shorten it.

**Diagram 6.5-2 — Alert flow as built: failure to detection to human action** (indexed in 6.5.5):

```mermaid
flowchart TD
    Failure["Failure occurs in the one process<br/>unhandled exception, lock timeout, or process stop"] --> Detect{"How is it noticed?"}
    Detect -->|"caller sees an error"| BrowserMsg["Page shows Unable to load products<br/>static/app.js line 8"]
    Detect -->|"handler raised"| Trace["Traceback written to stderr<br/>no application log entry"]
    Detect -->|"process gone"| Refused["Connection refused on port 8000"]
    BrowserMsg --> Human["A person reports or investigates"]
    Trace --> Human
    Refused --> Human
    Human --> Triage{"Which failure class?"}
    Triage -->|"nothing listening"| Restart["Read stderr, then restart the container<br/>app.py line 11 recreates a missing schema"]
    Triage -->|"listener up, 5xx returned"| DbCheck["Check shop.db writability and lock waiters<br/>5 s busy wait already exhausted"]
    Triage -->|"4xx burst from one address"| Abuse["Treat as credential guessing or enumeration<br/>block at the network layer; no throttle exists"]
    Resolve["Restored service<br/>no incident record, timeline or follow-up is written"] --> Nothing[" "]
    Restart --> Resolve
    DbCheck --> Resolve
    Abuse --> Resolve
    Probe["Proposed external /health probe<br/>not in the repository"] -.->|"three consecutive failures"| Human
    Rules["Proposed collector rule on stderr<br/>not in the repository"] -.-> Trace
    AccessLine["Access line on stdout<br/>status code only"] -.-> Human
```

#### Alert Routing

**As-is: there is no router.** Nothing converts a condition into a notification: no rule engine, no webhook, no chat or paging integration, no ticket creation and no severity label exists in the tree. The three ways a failure reaches a human are all incidental.

| Detection path | Who notices | Delay to notice | Evidence |
|---|---|---|---|
| Caller-visible error | The user or client; the page renders `Unable to load products: <message>` | Immediate for that caller, indefinite for anyone else | `static/app.js:6-8` |
| Unhandled exception | Whoever reads the container's `stderr` | Until someone reads it | uvicorn error logger; section 5.4.2 |
| Process down | Whoever attempts a connection, or an external prober if one exists | Until someone probes or a caller complains | `Dockerfile:7` (no `HEALTHCHECK`) |

**Practice instead.** One route only, defined outside the repository: external probe → notification channel → the person who operates the container. Because there is a single process and no queue, the same person is both the first responder and the resolver, so a routing tree would add latency without adding information.

#### Escalation Procedures

**As-is: none.** There is no severity taxonomy, no tiered support model, no on-call rotation, no response-time commitment and no ownership file — the repository has 13 tracked files and none of them is a `CODEOWNERS`, `MAINTAINERS` or policy document, and no issue template or process record exists.

| Escalation element | Present | Nearest thing that exists |
|---|---|---|
| Severity definitions | No | The severity column proposed in 6.5.3's threshold matrix |
| Tier 1 to Tier 2 hand-off | No | One operator who owns the container and the `shop.db` file |
| On-call rotation | No | None; no scheduling artefact in the repository |
| Response and resolution targets | No | No SLA is declared anywhere (5.4.5) |
| Ownership assignment | No | No `CODEOWNERS`; history is three commits on one branch |

**Practice instead.** Escalate in one step: the operator of the container, then whoever owns the host, then whoever owns the image build. The severity mapping is the threshold matrix from 6.5.3 — `Critical` for anything that stops `/health` or breaks `/products`, `High` for repeated `5xx`, `Medium` for `4xx` bursts — and it is applied by reading access lines rather than by an automated classifier.

#### Runbooks

**As-is: no runbook exists** in the repository; nothing describes what to do when a symptom appears. The procedures below are derived directly from the code paths that produce each symptom and are the minimum an operator needs.

| Symptom | First check | Command or endpoint | What it means |
|---|---|---|---|
| Connection refused, container running | `stderr` for an import-time traceback | Container logs; `app.py:11-13` | Schema creation or the `static/` directory failed at import, so the process never bound |
| `/health` returns `200` but `/products` fails | `shop.db` existence, writability and lock waiters | `GET /products`; SQLite client on the file | The data tier is locked or missing; `/health` cannot report this (`app.py:20-22`, `39-41`) |
| Repeated `500` on `POST /users` | `stderr` for `IntegrityError` | Traceback; `models.py:8` | Concurrent duplicate registration lost the unique constraint race; a retry returns `409` instead |
| Repeated `500` on any write | `stderr` for `database is locked` | Traceback; `database.py:4` | A second writer held the file for the full 5.00 s busy wait; find and stop the competing writer |
| Rising `401` volume on `/login` | Source addresses in access lines | Access stream; `app.py:32-37` | Credential guessing, which nothing throttles (6.4.5 AC-12); block at the network layer, since the app has no rate limit |
| Slow responses across all routes | Catalogue size, then CPU saturation | `SELECT COUNT(*) FROM products`; access-line volume | `GET /products` returns the whole table and hashing costs 19.56 ms per credential operation on the single worker |
| Data missing after a restart | Whether the container was replaced | Filesystem check for `shop.db` | The file lives in the writable layer with no volume (5.4.6); recovery means restoring a copy of the file |
| New image deployed with a schema change | Whether the tables already existed | `Base.metadata.create_all` behaviour at `app.py:11` | `create_all` only creates missing tables; no migration path exists, so an altered column is never applied |

#### Post-Mortem Processes

**As-is: no post-mortem is produced** — no template, no incident log and no review step. The material a post-mortem would use is also partly unavailable, which is the finding worth recording: the access line has no timestamp, the tables have no time column, and no request carries an identity after login.

| Post-mortem question | Answerable today | Evidence available |
|---|---|---|
| What failed | Yes, by class | Status code and path on the access line; traceback on `stderr` |
| When it started and ended | Only with the collector's timestamps | Access and error lines, if the sink stamps arrival time |
| How many requests were affected | Approximately, by counting matching lines | Access stream, per path and status |
| Which users were affected | No | No identity, session or user id is recorded on any request (`app.py:32-37`) |
| How slow it was | No | No duration exists in the code or the log format |
| Whether data was lost | Only by comparing row counts | `shop.db` snapshots (no timestamps, no audit trail) |

**Practice instead.** Write a short record per incident using only the four answerable rows above, and state explicitly which of the remaining rows could not be answered. The record belongs outside the repository, because the repository has no document store for it.

#### Improvement Tracking

**As-is: nothing tracks follow-up work.** There is no issue template, no backlog artefact, no defect register and no CI pipeline that would fail a change with an open follow-up (section 3.6.4). The only tracked inventory of gaps in this project is the specification itself: the implementation findings identified in section 2.4 (for example F-011 on the absent configuration layer and F-012 on the container's missing operational controls), the control matrix and findings register in sections 6.4.5 and 6.4.8, and the prioritised change list in 6.4.6.5.

**Practice instead.** Carry each observability improvement as an identifier from those registers so that closing it can be checked against the code: structured event logging and a request id (closes 6.4.5 AZ-10 and AZ-11), a non-root image user and `.dockerignore` (OP-01, OP-02), and a declared `HEALTHCHECK` or external probe definition (OP-06 today covers only the endpoint's existence, not the fact that nothing probes it). Until one of those lands, every mechanism described in 6.5.2 and 6.5.3 remains a manual practice.


### 6.5.5 Required Diagrams

All three diagram classes the section requires are Mermaid.js sources embedded in the sub-sections above, each captioned with its identifier. Because the shipped system has two streams, one probe and no pipeline, each diagram shows the existing signal path as a solid edge and every absent layer as a dashed one.

| Diagram | Required class | Location | What it establishes |
|---|---|---|---|
| 6.5-1 | Monitoring architecture | 6.5.2 | The only information leaving the process: access lines on `stdout`, error lines on `stderr`, the constant `/health` body, and the `shop.db` snapshot; the collector, metrics store, APM backend, alert rules and dashboards the repository does not contain |
| 6.5-2 | Alert flow | 6.5.4 | How a failure reaches a human today — caller-visible error, traceback or refused connection — with no router, no severity classifier and no incident record on the path |
| 6.5-3 | Dashboard layout | 6.5.2 | The five panels the available signals can fill, their sources, and the two figures — latency and time-series domain volume — that no panel can show |

**Views deliberately omitted.** No distributed-tracing diagram is drawn, because a single process with one ingress hop has no trace to span (6.5.2); no metrics-pipeline diagram is drawn beyond 6.5-1, because no pipeline exists to depict; no escalation-flow diagram is drawn, because there is no tiering to draw and the routing that does exist is 6.5-2; and no rendered dashboard is shown, because the repository contains no dashboard definition — 6.5-3 is a layout for panels that would have to be built, not a screenshot of one.

**Related views in adjacent sections, not repeated here:** the component and request-path view in 6.1.2 and the per-request sequence in 6.1.3, the error-classification flow in 5.4.7, the authentication flow whose timing difference is the only performance signal of note in 6.4.2.7, and the security-zone diagram in 6.4.4.6, which marks the operations zone as absent.


### 6.5.6 References

- `app.py` — the whole signal surface: the app object and static/Jinja2 setup that enable the framework's `/docs` routes (lines 12-14), the import-time `Base.metadata.create_all` whose failure prevents binding (line 11), the constant-body `GET /health` with no dependency access (lines 20-22), the eight routes whose status codes are the only outcome record (lines 16-64), the four literal `HTTPException` refusals (lines 27, 36, 53-54, 63), the order total computed once at creation (line 56), and the unpaginated `GET /products` (line 41).
- `Dockerfile` — the single-stage image with no `HEALTHCHECK`, no `USER`, no `VOLUME` and no `.dockerignore` (lines 1-6), and the `CMD` on line 7 that passes only `--host` and `--port`, so uvicorn's default logging configuration is used unchanged, no log driver or sidecar is declared, and exactly one worker runs.
- `requirements.txt` — the seven exact pins (lines 1-7) that establish both the framework versions whose defaults govern logging and the absence of any metrics, tracing, APM or logging library.
- `database.py` — the `sqlite:///./shop.db` engine with `check_same_thread=False` (line 4), which fixes the 5-second busy wait, the file-backed pool ceiling and the absence of any server-side telemetry; the `sessionmaker` settings (line 5) and the `get_db` generator (lines 8-13) that the health handler never invokes.
- `models.py` — the three tables and every column (lines 4-24), establishing that no timestamp, status or audit column exists and that `products.stock` is written only at creation, which is why only snapshot business metrics are derivable.
- `schemas.py` — the Pydantic request contracts (lines 3-16) that reject invalid bodies with `422` before any handler, which is the source of the client-error ratio signal.
- `security.py` — PBKDF2-HMAC-SHA256 with a 16-byte salt and 120,000 iterations (lines 3-6) and the verification path (lines 8-14); the basis for the measured 19.56 ms cost and the ~51 operations-per-second-per-core capacity figure.
- `static/app.js` — the only client-side failure surface: the same-origin `fetch("/products")` (line 5) and the `Unable to load products: <message>` fallback (line 8) that makes the caller the first detector of an incident.
- `templates/index.html` — the four-line shell page with the `load` and `output` element ids that `static/app.js` drives.
- `tests/test_api.py` — the executable health contract, asserting the body equals exactly `{"status": "ok"}` (lines 6-7), and the `422` validation assertion (lines 9-11) that is the only automated behavioural check in the project.
- `tests/test_e2e.py` — the register → login → product → order → retrieve smoke test (lines 7-19) used here as the pre-release gate.
- `README.md` — the demo-fixture purpose (line 4), the "do not use this demo for real customer data" boundary (line 36) and the documented run and test commands (lines 14-28); note the unresolved merge-conflict markers at lines 1, 37 and 39, so only the text between them is authoritative.
- `.gitignore` — `shop.db` (line 5) and `.env` (line 6) exclusions, confirming no data artefact is versioned and that no `.dockerignore` extends the same rule to the image build.
- `static/` — the mounted asset directory (`app.py:13`) containing `static/app.js`; its existence is required at import, so its absence prevents the process from binding.
- `templates/` — the Jinja2 template directory (`app.py:14`) holding the single shell page.
- `tests/` — the pytest suite folder; two modules, no fixtures, no `conftest.py`, and no assertion covering a failure path beyond the `422` case.
- [web] Uvicorn 0.34.0 `uvicorn/config.py` and `uvicorn/main.py` (https://raw.githubusercontent.com/encode/uvicorn/0.34.0/uvicorn/config.py, https://raw.githubusercontent.com/encode/uvicorn/0.34.0/uvicorn/main.py) — confirmed the pinned release's default `LOGGING_CONFIG`: access formatter `%(levelprefix)s %(client_addr)s - "%(request_line)s" %(status_code)s` on `ext://sys.stdout`, default formatter `%(levelprefix)s %(message)s` on `ext://sys.stderr`, all loggers at `INFO`, and `access_log=True` unless disabled.
- [web] Uvicorn documentation, "Logging" and "Settings" (https://uvicorn.dev/concepts/logging, https://uvicorn.dev/settings) — confirmed that `--log-config` is the only way the default configuration is replaced and that `--no-access-log` is the only default-level toggle, neither of which the image uses.
- [web] Python documentation, `sqlite3` module (https://docs.python.org/3/library/sqlite3.html) and SQLite, "Set A Busy Timeout" (https://www.sqlite.org/c3ref/busy_timeout.html) — confirmed the 5.0-second default connection `timeout`, the busy handler it installs and that exhausting it raises `OperationalError: database is locked`, which is the lock-wait figure measured in 6.5.3 and used in 6.5.4's runbook.
- [web] SQLAlchemy 2.0 documentation, SQLite dialect and connection pooling — the `QueuePool` defaults of `pool_size=5`, `max_overflow=10` and `pool_timeout=30` behind the 15-connection ceiling recorded in 6.5.3's capacity table.


## 6.6 Testing Strategy

### 6.6.1 Applicability Determination and As-Built Baseline

**Determination.** A Testing Strategy is applicable to this system, and a small executable one already ships: three pytest tests in two modules that drive the eight HTTP routes in-process against a real SQLite file. The system is a single uvicorn process, one embedded database, no outbound service call and no build step, so the strategy needs none of the multi-tier apparatus a distributed system would require. What it does need is stated plainly, because two facts bound this section: the suite is green only under the pinned interpreter (`requirements.txt:1-7`), and the repository contains no CI pipeline, no coverage tool and no browser, performance or security test of any kind (`section 3.6.4`).

| Suite fact | Observed value | Evidence |
|---|---|---|
| Test modules | 2 — `tests/test_api.py` (11 lines), `tests/test_e2e.py` (19 lines) | `tests/` |
| Test functions | 3 — `test_health`, `test_product_validation`, `test_customer_purchase_workflow` | `tests/test_api.py:6-11`, `tests/test_e2e.py:7-19` |
| Assertions | 9 — two on one status code, one on a JSON body, six on status codes across the workflow | `tests/test_api.py:7-11`, `tests/test_e2e.py:10-19` |
| Runner and HTTP client | pytest 8.3.4; `fastapi.testclient.TestClient` over httpx 0.28.1 | `requirements.txt:6-7`, `tests/test_api.py:1-4` |
| Result under the pinned set | **3 passed**, 1 warning, 0.37-0.41 s wall time | measured in a venv built from `requirements.txt` |
| Result under a bare system interpreter | **2 collection errors**, 0 tests run — no FastAPI installed | measured with the host interpreter |

**What the tests assert.** The suite is a contract test for two shapes and one workflow, not a behavioural specification of the service. `test_health` pins the health payload to exactly `{"status": "ok"}` (`tests/test_api.py:6-7`), which makes that body executable specification — the same contract section 6.5 relies on for liveness probing. `test_product_validation` posts `{"name": "Bad", "price": -1, "stock": 2}` and asserts `422` (`tests/test_api.py:9-11`), which proves only that the `gt=0` rule in `schemas.py:10` rejects a negative price before the handler runs. `test_customer_purchase_workflow` walks register → login → create product → place order → retrieve order, asserting `201`, `200`, `201`, `201` and `200` plus a computed `total` of `99.98` for two units of a `49.99` product (`tests/test_e2e.py:7-19`).

| Route | Handler | What the suite asserts | State |
|---|---|---|---|
| `GET /` | `app.py:16-18` | nothing | Untested — Jinja2 render path never executed |
| `GET /health` | `app.py:20-22` | `200` and the exact JSON body | Covered |
| `POST /users` | `app.py:24-30` | `201` in the workflow only; `409` duplicate never exercised | Partially covered |
| `POST /login` | `app.py:32-37` | `200` success only; `401` never exercised | Partially covered |
| `GET /products` | `app.py:39-41` | nothing | Untested — the only read path in the service |
| `POST /products` | `app.py:43-47` | `201` valid, `422` unsat price | Covered |
| `POST /orders` | `app.py:49-58` | `201` happy path and the `total` value; `404` branches never exercised | Partially covered |
| `GET /orders/{order_id}` | `app.py:60-64` | `200` for the order just created; `404` never exercised | Partially covered |

**Measured baseline.** Coverage was measured by running the suite under `coverage.py`, which is **not** in the manifest — the figure below is therefore a property of the current tests, not a gate the repository enforces.

| Module | Statements | Missed | Coverage |
|---|---|---|---|
| `app.py` | 54 | 4 | 93 % |
| `database.py` | 10 | 0 | 100 % |
| `models.py` | 21 | 0 | 100 % |
| `schemas.py` | 13 | 0 | 100 % |
| `security.py` | 12 | 2 | 83 % |
| `tests/` (both modules) | 25 | 0 | 100 % |
| **Total reported** | **135** | **6** | **96 %** |

Stripping the two test modules from the denominator gives the figure that matters for the product code: **104 of 110 statements, 94.5 %**. The six unexecuted statements are concentrated in exactly the behaviours a reviewer would want: `app.py:18` (the home page render), `app.py:27` (`409 "Email already registered"`), `app.py:36` (`401 "Invalid credentials"`), `app.py:41` (`GET /products`) and `security.py:13-14` (the `except (ValueError, TypeError): return False` guard). Every one of those paths was confirmed working by direct probe — `GET /` returns `200`, a duplicate registration returns `409`, a wrong password with a well-formed body returns `401`, and `GET /orders/999999` returns `404` — so the gap is in the suite, not in the code. The `security.py:13-14` guard is the only uncovered branch reachable only by a malformed stored verifier, which is discussed in section 6.4.2.2.

**Diagram 6.6-1 — Test execution flow as built, from invocation to terminal result** (indexed in 6.6.6):

```mermaid
flowchart TD
    Dev["Developer or container shell<br/>repository root"] --> Invoke{"Invocation form?"}
    Invoke -->|"pytest -v<br/>README.md line 27"| Console["Console script<br/>repo root not on sys.path"]
    Invoke -->|"python -m pytest"| ModuleRun["Module invocation<br/>cwd prepended to sys.path"]
    Console -->|"ModuleNotFoundError:<br/>No module named app"| Fail["Collection error<br/>0 tests run, exit code 2"]
    ModuleRun --> Collect["Collect tests/<br/>test_api.py and test_e2e.py"]
    Collect --> Import["Import app at module scope<br/>tests/test_api.py line 2"]
    Import --> CreateAll["Base.metadata.create_all<br/>app.py line 11"]
    CreateAll --> Db[("shop.db in the working directory<br/>schema created on first import")]
    Import --> Client["Module-level TestClient(app)<br/>test_api.py line 4, test_e2e.py line 5"]
    Client --> Dispatch["In-process ASGI dispatch<br/>no socket, no live server"]
    Dispatch --> Handlers["Route handlers<br/>app.py lines 16-64"]
    Handlers --> Session["get_db session per request<br/>database.py lines 8-13"]
    Session --> Db
    Handlers --> Assert["Assert status_code or JSON body<br/>9 assertions across 3 tests"]
    Assert -->|"every assertion holds"| Exit0["Exit code 0<br/>3 passed in about 0.4 s"]
    Assert -->|"any assertion fails"| Exit1["Exit code 1<br/>failure text on the terminal only"]
    Exit0 --> NoArtefact["No artefact produced:<br/>no coverage file, no junit XML,<br/>no pipeline to consume either"]
    Exit1 --> NoArtefact
    Fail --> NoArtefact
```

Two properties of this flow matter for everything that follows. First, the schema is created by importing `app.py`, so a test run mutates the working directory's `shop.db` before a single test executes. Second, the result leaves the process only as terminal text and an exit code; nothing reads that exit code automatically, because no pipeline exists (section 6.6.3).


### 6.6.2 Testing Approach

The approach is stated at three levels because the repository supplies evidence at three different strengths: unit-level behaviour is tested only incidentally through the HTTP surface, integration behaviour is tested for real against a physical SQLite file, and end-to-end behaviour is covered by a single workflow test with no browser involved.

| Level | As-built state | Evidence | Principal gap |
|---|---|---|---|
| Unit | No module is imported and exercised in isolation; the two API tests are the nearest substitute | `tests/test_api.py:1-11` | `security.py` and `schemas.py` have no direct tests |
| Integration | Real handlers, real SQLAlchemy session, real file database, in-process ASGI transport | `tests/test_e2e.py:1-19` | No database isolation, no error-path assertions |
| End-to-end | One HTTP workflow from registration to order retrieval | `tests/test_e2e.py:7-19` | No UI, no failure branches, no repeated or concurrent run |
| Security, performance, accessibility | Absent | searched: no browser, load or scanning tool anywhere | Everything in 6.6.2.4 |

#### 6.6.2.1 Unit Testing

**No unit test in the strict sense exists.** Both test modules import the assembled FastAPI application (`from app import app`, `tests/test_api.py:2`, `tests/test_e2e.py:2`) and reach the code through `TestClient`, so every "unit" assertion also constructs a router, a session and a database file. The two tests that behave most like unit tests are `test_health` (`tests/test_api.py:6-7`), which pins a pure function's payload, and `test_product_validation` (`tests/test_api.py:9-11`), which exercises the Pydantic contract in `schemas.py:8-11` through the router's validation layer.

##### 6.6.2.1.1 Frameworks and Tools

| Tool | Version | Role in the suite |
|---|---|---|
| `pytest` | 8.3.4 (`requirements.txt:6`) | Runner, discovery of `test_*.py` / `test_*`, assertion rewriting |
| `fastapi.testclient.TestClient` | ships with FastAPI 0.115.12 | In-process ASGI client; one instance per module (`tests/test_api.py:4`, `tests/test_e2e.py:5`) |
| `httpx` | 0.28.1 (`requirements.txt:7`) | The transport `TestClient` drives; it is in the manifest for this reason |
| `uuid` | standard library | Unique test data (`tests/test_e2e.py:3`) |

Nothing else is available to the suite. The manifest holds no coverage tool, no mocking library, no async plugin and no fixture factory, and the search for `pytest-cov`, `coverage`, `pytest-asyncio`, `pytest-mock`, `hypothesis`, `freezegun`, `factory` and `faker` across the repository returns no match. No async plugin is needed at the level the suite tests: all eight handlers in `app.py:16-64` are plain `def`, so they execute in the anyio worker thread and `TestClient` awaits nothing on the test's behalf.

##### 6.6.2.1.2 Test Organization Structure

| Structural fact | Observed | Consequence |
|---|---|---|
| Layout | One flat `tests/` directory, two modules, no packages | Module paths are `tests/test_api.py` and `tests/test_e2e.py`; no import hierarchy |
| `tests/__init__.py` | Absent | pytest imports each module by rootdir insertion, appending `tests/` to `sys.path` |
| `tests/conftest.py` | Absent | No shared fixtures, no client factory, no database override of any kind |
| Root `conftest.py` / `pytest.ini` / `pyproject.toml` | Absent | No `pythonpath` setting, which is the cause of the documented-command failure in 6.6.2.2.5 |
| Markers, classes, parametrization | None used | No way to select a subset (`-m unit`), and no data-driven repetition of the validation matrix |
| Fixtures | None defined or requested | Each module constructs its `TestClient` at import time and shares it across its tests |

The recommended layout keeps the flat start but adds the four files a suite of this shape needs: `tests/conftest.py` holding a session-scoped temporary database and a client factory, `tests/unit/test_security.py` for the hashing functions, `tests/integration/test_api.py` for the routes, and `tests/e2e/test_workflow.py` for the purchase flow.

##### 6.6.2.1.3 Mocking Strategy

**As-is: no mocking of any kind.** There is no `unittest.mock` import, no `monkeypatch` fixture, no `mocker`, and no use of `app.dependency_overrides`; a search for `mock`, `monkeypatch` and `patch(` across the repository returns no match. Everything the handlers touch is real.

| Target | As-is | Recommended | Why |
|---|---|---|---|
| PBKDF2 hashing | Executed for real, 120,000 iterations per call, median 19.85 ms | Never stub it in tests that assert credential behaviour; stub only in unrelated tests that merely need a user row | Stubbing the hasher in a security test would hide the very behaviour under test (section 6.4.2.2) |
| Database session | Real `get_db` generator against `sqlite:///./shop.db` | Override with `app.dependency_overrides[get_db]` pointing at a temporary file engine | Isolation; also removes the 5-second busy-wait contention risk |
| Clock and time | Nothing to freeze — no handler reads time and no table has a timestamp column (`models.py:4-24`) | No clock seam needed | Freezing time would test nothing |
| Outbound HTTP | None exists in application code | Nothing to mock | The only external call is the browser's CDN fetch, which tests never perform |

The consequence of executing the hasher for real is measurable: `test_customer_purchase_workflow` performs one registration and one login, so it spends roughly 40 ms of its budget inside PBKDF2, which is the dominant share of the suite's 0.4 s wall time.

##### 6.6.2.1.4 Code Coverage Requirements

**As-is: no coverage requirement is enforced and no coverage tool is installed.** There is no `--cov` flag, no `.coveragerc`, no threshold and no CI step that could fail a change on coverage (section 3.6.4). The measured baseline in 6.6.1 — 104 of 110 product-code statements, 94.5 % — was obtained by installing `coverage.py` ad hoc.

| Module | Baseline | Target | Reason |
|---|---|---|---|
| `app.py` | 93 % | 100 % | The four uncovered lines are four single-assertion behaviours: home render, `409`, `401`, product listing |
| `security.py` | 83 % | 100 % | The uncovered guard (`security.py:13-14`) is one call with a malformed stored value |
| `database.py`, `models.py`, `schemas.py` | 100 % | Hold at 100 % | Already exercised through the handlers |
| Product code overall | 94.5 % | 90 % floor, no regressions | A floor below the current figure leaves headroom for the new error-path tests without allowing retreat |

##### 6.6.2.1.5 Test Naming Conventions

| Element | Convention observed | Example |
|---|---|---|
| Module file | `test_<area>.py` inside `tests/` | `tests/test_api.py`, `tests/test_e2e.py` |
| Test function | `test_<subject>` in snake_case, no class, no docstring | `test_health`, `test_product_validation` |
| Workflow test | `test_<actor>_<action>_<object>` | `test_customer_purchase_workflow` |
| Test data | Literal strings prefixed `Test`, unique values from a UUID | `"Test Keyboard"`, `buyer-<8 hex>@example.com` |

The naming is behavioural rather than structural, which is the right instinct: no test name mentions a function, a class or a file. The recommended extension keeps that property and adds the condition and the expectation — `test_hash_password_verify_roundtrip_accepts_correct_password`, `test_create_user_duplicate_email_returns_409` — so that a failure line in the terminal summary states what broke without the reader opening the file.

##### 6.6.2.1.6 Test Data Management

**As-is: data is created inline, is never removed, and lands in the working directory's database.** Each run registers a user with a random address, creates one product priced `49.99`, and places an order for two units; the assertions then read back only the rows that run created.

| Data concern | As-is | Evidence |
|---|---|---|
| Uniqueness | `f"buyer-{uuid.uuid4().hex[:8]}@example.com"`, so re-runs never collide on the `UNIQUE` email index | `tests/test_e2e.py:8`, `models.py:8` |
| Fixed values | `"Test Buyer"`, `"StrongPass123"` (11 characters, above the 8-character floor), `"Test Keyboard"`, price `49.99`, quantity `2`, expected total `99.98` | `tests/test_e2e.py:9-18` |
| Storage location | `shop.db` in the process's working directory, created by `Base.metadata.create_all` at import time | `app.py:11`, `database.py:4` |
| Setup | Inline in the test body; no fixture, no factory | `tests/test_e2e.py:7-17` |
| Teardown | **None** — no `delete`, no truncate, no file removal, no transaction rollback | searched: no cleanup in either module |
| Growth | Verified: a fresh database holds 1 user / 1 product / 1 order after one run, 2 / 2 / 2 after a second, and 4 / 4 / 4 after three parallel runs; the file is 32 KB at that size | measured |

The suite survives this today for two reasons: every assertion targets identifiers created in the same test, and the random email defeats the unique index. It is still a defect waiting to surface — a developer's accumulated `shop.db` is fed to the suite because `.gitignore:5` keeps the file out of git but not out of the working tree; `products` accumulates a duplicate `"Test Keyboard"` per run although nothing asserts on the catalogue; and the untested `GET /products` route would return the entire accumulated table.

**Diagram 6.6-3 — Test data flow as built, including the persistence that no teardown removes** (indexed in 6.6.6):

```mermaid
flowchart LR
    Seed["Inline literals in the test body<br/>Test Buyer, StrongPass123,<br/>Test Keyboard, 49.99, quantity 2"] --> Post["POST /users, /login,<br/>/products, /orders"]
    Uuid["uuid4 hex prefix, 8 characters<br/>test_e2e.py line 8"] --> Post
    Post --> Session["get_db session<br/>database.py lines 8-13"]
    Session --> File[("shop.db in the working directory")]
    File --> Resp["Response ids and bodies<br/>asserted 201, 200, 99.98"]
    File --> Residue["Rows persist after the run<br/>measured 1 then 2 then 4 per table"]
    Residue --> NextRun["Next run starts on top of the residue<br/>no reset between runs"]
    NextRun --> Post
    Residue --> Catalogue["GET /products would return the whole<br/>accumulated table to any caller"]
    Proposed["Proposed: tmp_path SQLite plus<br/>app.dependency_overrides[get_db]"] -.->|"replaces the shared file"| Session
    Cleanup["Proposed: file removal in fixture teardown"] -.->|"removes the residue"| Residue
```

The recommended management is a session-scoped temporary database created with `tmp_path`, injected by overriding the `get_db` dependency, seeded through factory functions that take overrides (name, price, stock) and torn down by deleting the engine and the file; the fixed literals above then become factory defaults rather than magic values embedded in assertions.

#### 6.6.2.2 Integration Testing

##### 6.6.2.2.1 Service Integration Test Approach

Integration is exercised in-process: `TestClient(app)` builds the router from the imported application object and dispatches requests through an ASGI transport (`tests/test_api.py:1-4`, `tests/test_e2e.py:1-5`). No uvicorn process is started, no port is opened, and no network call is made.

| Property | Consequence for the tests |
|---|---|
| Real router, real dependencies, real handlers | Route declaration, Pydantic validation, dependency injection and ORM access are all covered |
| Real SQLAlchemy engine against a file | Persistence is genuinely tested, including commit and refresh semantics (`app.py:29`, `46`, `57`) |
| No server process | Nothing verifies startup, static mounting, TLS, worker count or uvicorn's own behaviour; a failure in `StaticFiles(directory="static")` at import (`app.py:13`) surfaces as an import error, not a test failure |
| Unhandled exceptions re-raise | Verified: `TestClient` propagates a handler exception into the test unless constructed with `raise_server_exceptions=False`, so a `500`-producing defect fails the test loudly rather than being observed as a status code — a good default that the suite keeps implicitly |

**Diagram 6.6-2 — Test environment architecture: the in-process runtime and the layers the repository does not contain** (indexed in 6.6.6):

```mermaid
flowchart TB
    subgraph Workstation["Developer machine or container shell"]
        VEnv["Virtualenv built from requirements.txt<br/>Python 3.12, pytest 8.3.4, FastAPI 0.115.12"]
        PyTest["pytest process<br/>rootdir = repository root"]
        Src["Source tree<br/>app.py, database.py, models.py,<br/>schemas.py, security.py"]
        TestMods["tests/test_api.py and tests/test_e2e.py"]
        Cwd[("Working directory<br/>shop.db created here")]
    end

    subgraph InProcess["In-process test runtime"]
        TestClient["TestClient<br/>ASGI transport over httpx 0.28.1"]
        AppObj["FastAPI app object<br/>app.py line 12"]
        Engine["SQLAlchemy engine<br/>QueuePool 5 plus 10 overflow"]
    end

    subgraph Absent["Not present in the repository"]
        CI["CI runner and workflow YAML"]
        LiveServer["Live uvicorn server on port 8000"]
        BrowserDriver["Browser driver or headless Chrome"]
        TempDb["Isolated test database fixture"]
        CovTool["Coverage or report tooling"]
    end

    VEnv --> PyTest
    PyTest --> TestMods
    PyTest --> Src
    TestMods --> TestClient
    TestClient --> AppObj
    AppObj --> Engine
    Engine --> Cwd
    CI -.->|"no workflow file exists"| PyTest
    LiveServer -.->|"never started by the suite"| TestClient
    BrowserDriver -.->|"no driver in the manifest"| AppObj
    TempDb -.->|"no fixture or override"| Engine
    CovTool -.->|"tool absent from requirements"| PyTest
```

##### 6.6.2.2.2 API Testing Strategy

The strategy is status-code-first with two body assertions, one of them exact-match (`tests/test_api.py:7`) and one numeric (`tests/test_e2e.py:18`). No test validates a response against the OpenAPI document, and no test asserts a response schema, a header or a refusal message, so the wire contract is pinned only where a test happens to look.

| Route | Positive assertion | Negative assertion | Missing case of record |
|---|---|---|---|
| `POST /users` | `201` in the workflow | none | `409` duplicate, `422` short password, `422` malformed email |
| `POST /login` | `200` in the workflow | none | `401` wrong password, `422` short password, unknown address |
| `POST /products` | `201` valid payload | `422` negative price | `422` zero price, empty name, negative stock |
| `POST /orders` | `201` with computed total | none | `404` unknown user, `404` unknown product, `422` quantity `0` |
| `GET /orders/{id}` | `200` for the created order | none | `404` unknown id, non-integer id (`422`) |
| `GET /products` | none | none | Entire route untested (`app.py:41` uncovered) |
| `GET /health` | `200` and exact body | not applicable | — |
| `GET /` | none | none | Entire route untested (`app.py:18` uncovered) |

The recommended API strategy adds three things the current tests lack: a parametrized validation matrix over the three Pydantic contracts (`schemas.py:3-16`), which is cheap because each case is a one-line dictionary; an error-code matrix asserting the four literal `HTTPException` bodies in `app.py:27`, `36`, `53`, `54` and `63`; and a contract check that compares each response's keys against the route's OpenAPI schema, since no `response_model` narrows any route (`app.py:41`, `47`, `58`, `64`) and the ORM column list is therefore the wire contract.

##### 6.6.2.2.3 Database Integration Testing

The database under test is the production configuration: `create_engine("sqlite:///./shop.db", connect_args={"check_same_thread": False})` (`database.py:4`), a `QueuePool` of 5 with 10 overflow and a 30-second checkout timeout, a 5-second SQLite busy timeout, and `PRAGMA foreign_keys = 0` — all verified against the running engine.

| Database concern | Behaviour under test | Testing consequence |
|---|---|---|
| Schema creation | `Base.metadata.create_all` runs at import (`app.py:11`), before collection completes | Tables exist for every test, and no migration path is exercised because none exists |
| Isolation | None: one file, shared by every test in the run | Tests are order-independent today only by accident of their assertions |
| Foreign keys | `PRAGMA foreign_keys = 0` on every pooled connection | An orphaned order could be created and no test would notice; the schema's `ForeignKey` declarations (`models.py:21-22`) are decorative at runtime (section 6.2.4) |
| Concurrency | Single writer; a competing writer waits 5.00 s and then raises `OperationalError: database is locked` | A parallel or concurrent suite can fail on contention rather than on logic (section 6.6.3.2) |
| Transactions | Each handler commits immediately (`app.py:29`, `46`, `57`) | No rollback seam exists, so a test cannot undo what a handler wrote |
| Uniqueness | `ix_users_email` unique index (`models.py:8`) | The one constraint the suite depends on, and the one its random email is designed to avoid triggering |

##### 6.6.2.2.4 External Service Mocking

**Not applicable, and demonstrably so.** Application code makes no outbound call: no module imports `httpx`, `requests`, `aiohttp` or a client library, and the only occurrence of `httpx` in the tree is the manifest pin that `TestClient` needs. There is no queue, cache, mailer, payment gateway, identity provider or third-party API in the request path. The single external network dependency in the whole system is the browser fetching Swagger UI assets from a CDN when a human opens `/docs` (section 3.4.2), which no test performs and which no server-side test could observe.

The practical implication is that the vocabulary of this requirement — record/replay, stub servers, contract tests against a provider — has no subject here. What replaces it is the database, which is the system's only collaborator, and that is the target the dependency-override recommendation in 6.6.2.1.3 addresses.

##### 6.6.2.2.5 Test Environment Management

The environment contract is the flat manifest: seven exact pins (`requirements.txt:1-7`) installed into a virtualenv created by hand from the README (`README.md:17-22`). There is no lock file for transitive dependencies, no containerised test stage, no compose file and no pipeline.

| Invocation | Verified result | Note |
|---|---|---|
| `pytest -v` (the command `README.md:27` documents) | **Fails** — `ModuleNotFoundError: No module named 'app'` in both modules, collection interrupted, 0 tests run | pytest's prepend import mode puts `tests/` on `sys.path`, not the repository root, and `tests/` has no `__init__.py` to anchor it |
| `python -m pytest -v` | **3 passed**, 0.37-0.41 s | The module invocation prepends the current directory, which is why it works |
| `pytest` with an empty `conftest.py` at the repository root | **3 passed** | Verified on a copy: the root conftest makes the rootdir the insertion point |
| `pytest` with `pytest.ini` containing `pythonpath = .` | **3 passed** | Verified on a copy; requires pytest 7 or later, satisfied by the 8.3.4 pin |
| Test run inside the shipped image | Possible but unused — `COPY . .` includes `tests/`, and `pytest` plus `httpx` are installed at image build (`Dockerfile:4-5`) | No command or stage runs them (section 6.4.4.3) |
| Test run on the host interpreter without the venv | **Fails** — no FastAPI installed, both modules error at collection | The green state is a property of the pinned environment, not of the code alone |

Two remedies are therefore required before the strategy can rely on automation: fix the import path (root `conftest.py` or `pythonpath = .`, both verified) and correct `README.md:27` to whichever form is standardised. The environment also needs a database decision — the current environment *is* the working directory, which is why the suite writes `shop.db` beside the source.

#### 6.6.2.3 End-to-End Testing

##### 6.6.2.3.1 E2E Scenarios

One scenario exists and it is the repository's own definition of the critical path (`README.md:33`): register → login → create product → place an order → retrieve the order.

| Scenario | Status | Assertion detail |
|---|---|---|
| Register a new customer | Covered | `201`, then reads `id` from the body (`tests/test_e2e.py:9-11`) |
| Log in with the new credentials | Covered | `200` only; the response body and `user_id` are not asserted (`tests/test_e2e.py:12-13`) |
| Create a product | Covered | `201`, then reads the new `id` (`tests/test_e2e.py:14-15`) |
| Place an order for two units | Covered | `201` and `total == 99.98` (`tests/test_e2e.py:16-18`) |
| Retrieve the order | Covered | `200` only; the retrieved fields are not compared with what was ordered (`tests/test_e2e.py:19`) |
| Register a duplicate address | Absent | `409` path uncovered (`app.py:27`) |
| Log in with a wrong password | Absent | `401` path uncovered (`app.py:36`) |
| Place an order for a missing user or product | Absent | Both `404` branches uncovered (`app.py:53-54`) |
| Browse the catalogue before buying | Absent | `GET /products` uncovered (`app.py:41`) |
| Retrieve an order that does not exist | Absent | `404` branch uncovered (`app.py:63`) |
| Repeat the retrieval as a different customer | Absent | Would document the object-level gap in section 6.4.3.4 |

The scenario's strongest property is its use of identifiers returned by the API rather than hard-coded ones, so it remains valid as the database accumulates rows. Its weakness is that it asserts almost nothing about the data that comes back: `GET /orders/{id}` returning `200` with the wrong order, the wrong total or null fields would pass.

##### 6.6.2.3.2 UI Automation Approach

**None exists, and the UI is small enough to say so precisely.** The browser surface is `templates/index.html` — a heading, a `<button id="load">` and a `<pre id="output">` — plus `static/app.js`, which binds a click handler, fetches `/products` from the same origin and writes the JSON into the output element using `textContent` (`static/app.js:1-8`). There is no framework, no bundler and no `package.json`; the search for `playwright`, `selenium`, `cypress`, `puppeteer` and `webdriver` returns no match.

| UI concern | As-built | Recommended |
|---|---|---|
| Driver | None | Playwright with Chromium, run against a live `uvicorn` on an ephemeral port with a temporary database |
| Scope | Zero tests; `GET /` is the only handler with no coverage (`app.py:18`) | One smoke test: load `/`, click `#load`, assert `#output` contains a JSON array; one error test: intercept the fetch and assert the `Unable to load products:` text (`static/app.js:8`) |
| Value | — | Low but non-zero: the render path and the static mount are untested, and the fallback message is the caller-visible first symptom in section 6.5.4's incident path |
| Cost | — | A browser and a live server per run, which is the heaviest addition this strategy proposes and the last one to justify |

##### 6.6.2.3.3 Test Data Setup and Teardown

Setup is inline and teardown is absent, as recorded in 6.6.2.1.6 and drawn in diagram 6.6-3. For the end-to-end level specifically, three properties follow. The workflow creates its own user, product and order, so it needs no seeding and is re-runnable. It leaves all three rows behind, so the next run's data set is a superset of this run's. And because the identifiers are discovered from responses rather than assumed, the residue never collides — the suite is dirty but not flaky.

| Requirement | As-built | Recommended |
|---|---|---|
| Setup | Inline literals plus a UUID email | A `seeded_catalogue` fixture creating a product and a customer through the API |
| Isolation | Shared `shop.db` | `tmp_path` database per session, injected via `app.dependency_overrides[get_db]` |
| Teardown | None | Engine disposal and file removal; or one transaction rolled back per test |
| Determinism | Random email keeps uniqueness stable | Fixed seed data with factory overrides, so a failure reproduces exactly |

##### 6.6.2.3.4 Performance Testing Requirements

**No performance, load, concurrency or soak test exists**; `locust`, `k6`, `jmeter` and `pytest-benchmark` are all absent. The thresholds below are therefore proposed against measured baselines taken in-process through `TestClient`, which exclude network and server overhead and should be re-measured against a live uvicorn for any gate that matters.

| Measurement | Observed baseline | Proposed threshold |
|---|---|---|
| Suite wall time | 0.37-0.41 s for 3 tests | Under 60 s for the full suite, so a change can run it locally on every save |
| `GET /health` | 0.99 ms median, 15 samples | p95 under 50 ms |
| `GET /products` | 1.67 ms median, 15 samples | p95 under 200 ms with 1,000 catalogue rows |
| `POST /users` | 26.25 ms median, 10 samples | p95 under 500 ms |
| `POST /login` | 21.52 ms median, 10 samples | p95 under 500 ms |
| `hash_password` | 19.85 ms median, 25 samples | Report, do not assert: about 50 operations per second per core (`section 6.5.3`) |
| Concurrent database requests | 15 pooled connections, 30 s checkout | A concurrency test must stay below the pool ceiling or accept `503`-class behaviour |
| SQLite writer contention | 5.00 s busy wait, then `database is locked` | Any occurrence in a test is a failure, not a warning |

Two of these deserve emphasis because they set the shape of any load test. Credential endpoints are CPU-bound at ~20 ms per request on a single worker, so throughput testing of `/users` and `/login` measures the hasher rather than the application. And the file-backed database serialises writers, so a concurrency test must expect the 5-second busy window before it observes a lock error.

##### 6.6.2.3.5 Cross-Browser Testing Strategy

**Not applicable for this system, and stated rather than implied.** The client is one HTML page with a button handler and a `fetch` call using `textContent` (`templates/index.html:1-4`, `static/app.js:1-8`); there is no CSS framework, no client-side router, no polyfill and no dependency graph to reconcile across engines. Any modern browser executes the same four API calls with the same result, and no test observes a browser at all.

| Concern | Position |
|---|---|
| Browser matrix | Not required; the UI uses only `fetch`, `addEventListener` and `textContent`, which are universally supported |
| Automation | Absent by design; the only browser-level assertion worth having is the single smoke test in 6.6.2.3.2 |
| Accessibility and viewport checks | Not present and not automated; the page declares a viewport meta tag (`templates/index.html:2`) and nothing else |
| Re-evaluation trigger | If a client framework, a build step or a `package.json` is introduced, a real cross-browser matrix becomes applicable and this position must be revisited |

#### 6.6.2.4 Security Testing Requirements

**No security test exists.** Section 6.4.5's control OP-10 records the same finding from the control side, and it is visible in the coverage baseline: `app.py:27` (`409`), `app.py:36` (`401`) and `app.py:63` (`404`) are unexecuted, so not one refusal is asserted anywhere in the suite. `README.md:34` lists "invalid-input handling, dependency/security scanning" as suggested scope; nothing implements it.

| Test to add | Route or module | Expected result today | Defect it would guard |
|---|---|---|---|
| Duplicate registration | `POST /users` with an existing email | `409 "Email already registered"` | Address enumeration (SF-09) |
| Wrong password | `POST /login` with a valid name and wrong 8+ character password | `401 "Invalid credentials"` | Credential verification regression (section 6.4.2.2) |
| Short password at login | `POST /login` with a 7-character password | `422`, before any hashing | Contract leakage: login reuses `UserCreate` (SF-17) |
| Password length bounds | `POST /users` at 7, 8, 128 and 129 characters | `422`, `201`, `201`, `422` | Policy drift from 8-char floor (SF-11) |
| Unknown order | `GET /orders/{unknown}` | `404 "Order not found"` | Error contract |
| Cross-user order read | `GET /orders/{id}` as a different caller | `200` today — the test must be written as an expected failure with `xfail(strict=True)` | Object-level authorization (SF-02); flips to a pass when section 6.4.6.5 priority 1 lands |
| Malformed stored verifier | `verify_password("x", "not-a-valid-hash")` | `False`, no exception | The uncovered guard at `security.py:13-14` (SF-19 covers the adjacent `None` gap) |
| Anonymous catalogue write | `POST /products` with no credential | `201` today — also an `xfail` case until authorization exists | Anonymous mutation (SF-04) |
| Dependency audit | `requirements.txt` | No known advisories | Supply chain; no scanner is configured (OP-05) |

The recommended pattern for the two expected failures is a strict marker so the test cannot silently start passing after a fix changes the surface:

```python
@pytest.mark.xfail(strict=True, reason="no authorization model: see 6.4.6.5 priority 1")
def test_order_read_by_another_caller_is_forbidden(client, two_users_one_order):
    assert client.get(f"/orders/{two_users_one_order}").status_code == 403
```

Security testing also needs one non-test control the suite cannot supply: a scanning step in a pipeline, because `pip-audit`-class checks need a place to run and no pipeline exists (section 3.6.4).


### 6.6.3 Test Automation

Automation stops at the runner. `pytest` discovers and executes the three tests on demand, and every other property this part of the brief asks about — a pipeline that runs them, a trigger that starts them, a report that records them, a mechanism that reacts when one fails — is absent. The table states each capability, what exists, and the smallest addition that would satisfy it.

| Automation capability | As-built | Smallest addition that closes it |
|---|---|---|
| Pipeline execution | None: no `.github/`, no workflow YAML, no `Jenkinsfile`, `.gitlab-ci.yml`, `azure-pipelines.yml` or `.circleci/` (section 3.6.4) | One job: install `requirements.txt`, run the suite |
| Trigger on change | None: tests run only when a human types the command | Run the job on every push and pull request |
| Parallelism | Serial; `pytest-xdist` is not in the manifest | Only after database isolation (6.6.3.3) |
| Machine-readable report | None: terminal text and an exit code | JUnit XML plus a coverage report as job artefacts |
| Gate on failure | None: nothing reads the exit code | Fail the job on a non-zero exit and on coverage regression |

#### 6.6.3.1 CI/CD Integration

**No CI/CD integration exists, and nothing in the repository is shaped for one.** There is no pipeline configuration file of any kind, no build artefact, no release tag and no deployment trigger; the version history is three commits on branch `0112_01`, including a merge commit (`5b2157e`) whose message claims a resolution the working tree contradicts (`README.md:1`, `37-39` still carry conflict markers). Section 3.6.4 records the same absence from the delivery angle.

| Pipeline stage | Present | What a minimal pipeline needs |
|---|---|---|
| Checkout and Python setup | No | A 3.12 interpreter matching `Dockerfile:1`; the README's "3.10+" (`README.md:15`) is looser than what the image actually runs |
| Dependency install | No | `pip install -r requirements.txt` — exact pins make this deterministic for direct dependencies |
| Test execution | No | `python -m pytest -v`, not the documented `pytest -v` (6.6.2.2.5) |
| Artefact capture | No | JUnit XML and a coverage report; neither tool is in the manifest today |
| Publish or deploy | No | Image build is manual by design (section 3.6.3) |

The whole job is four lines, and that is the argument for adding it: the cost is one file and the return is that the suite's green state stops depending on someone remembering to run it.

```yaml
# minimum viable verification job

python -m pip install -r requirements.txt
python -m pytest -v --junitxml=report.xml
```

#### 6.6.3.2 Automated Test Triggers

**As-built: no trigger of any kind.** There is no pre-commit hook, no git hook, no file watcher and no queue. `uvicorn app:app --reload` (`README.md:21`) watches source files and restarts the server; it does not run tests, so the reload loop gives the appearance of a fast feedback cycle while asserting nothing.

| Trigger | As-built | Recommended |
|---|---|---|
| Push to any branch | Nothing runs | Full suite, required to pass |
| Pull or merge request | Nothing runs | Full suite plus coverage comparison against the base branch |
| Pre-commit (local) | No hook configured | Fast subset: the two `test_api` tests, under a second |
| Scheduled run | Nothing | Nightly run including the dependency audit, which no other trigger would cover |
| Manual | `python -m pytest` by hand | Keep; it is the only trigger that exists |

#### 6.6.3.3 Parallel Test Execution

**As-built: serial, single process, single database file.** `pytest-xdist` is not in `requirements.txt:1-7`, and no `-n` option or `addopts` is configured anywhere, so the three tests run in one process in collection order.

Measured behaviour with the plugin installed ad hoc: `pytest -q -n 2` completed with **3 passed in 0.58-0.59 s**, against 0.37-0.41 s serially — slower, because worker start-up exceeds the work being distributed. The suite passed, but the arrangement is fragile for a structural reason rather than a timing one: every worker opens the same `shop.db` (`database.py:4`), so parallel writers contend on a single SQLite write lock with a 5.00 s busy wait before failing with `database is locked` (section 6.5.3).

| Parallelism concern | As-built | Requirement before enabling it |
|---|---|---|
| Isolation | One shared file for all workers | A temporary database per worker, injected through `app.dependency_overrides[get_db]` |
| Ordering independence | Holds by accident: no test reads another's rows | Make it explicit with fixtures, not with unique random data alone |
| Write contention | Single writer, 5 s busy wait, then `OperationalError` | Serialise writes, or use a database that supports concurrent writers |
| Benefit at current size | Negative: 0.58 s parallel against 0.41 s serial | Revisit above roughly 100 tests or 30 s of serial wall time |

The recommendation is therefore to defer parallelism. It buys nothing at three tests, and enabling it before isolation converts a deterministic suite into one that can fail on lock timing — the classic route to the flakiness discussed in 6.6.3.6.

#### 6.6.3.4 Test Reporting Requirements

**As-built: the report is the terminal.** pytest prints a header, one line per test with `-v`, a warnings summary and a final count, then returns an exit code. No JUnit XML, no HTML report, no coverage summary and no artefact is written anywhere.

| Report form | As-built | Note |
|---|---|---|
| Terminal summary | Yes — `3 passed, 1 warning in 0.41s` | The only output any human sees |
| Exit code | Yes — `0` on success, `1` on assertion failure, `2` on collection error | Nothing consumes it automatically |
| JUnit XML or HTML | No | Required for any pipeline that shows per-test history |
| Coverage report | No — measured only by installing `coverage.py` ad hoc | The 96 % figure in 6.6.1 is not reproducible from the manifest |
| Rerun cache | Yes — `.pytest_cache/`, git-ignored (`.gitignore:3`) | A cache for `--lf`/`--ff`, not a report: it holds `lastfailed` and `nodeids` only |

One piece of history is worth reading from that cache rather than guessing at: the working tree's `.pytest_cache/v/cache/lastfailed` held both module paths mapped to `true` with an empty `nodeids` list, which is the signature of a **collection-time** failure — the same class of failure the documented `pytest -v` invocation produces today. The cache is git-ignored, so this record never leaves the machine it was produced on, which is precisely what a report artefact is supposed to fix.

#### 6.6.3.5 Failed Test Handling

**As-built: a failure is a message in the shell and a non-zero exit code.** There is no pipeline to stop, no notification, no triage step, no owner and no defect register; the only follow-up mechanism in the project is the specification's own findings registers (section 6.4.8, and the change list in 6.4.6.5). Because the documented invocation fails at collection, the first failure a new contributor meets is almost certainly not a test failure at all.

| Symptom | Exit code | Cause | First action |
|---|---|---|---|
| `ModuleNotFoundError: No module named 'app'` for both modules | 2 | Console-script invocation from a repo root that is not on `sys.path` (6.6.2.2.5) | Run `python -m pytest`, or add the root `conftest.py` / `pythonpath = .` |
| `ModuleNotFoundError: No module named 'fastapi'` | 2 | Tests run outside the pinned virtualenv | Create and activate the venv from `requirements.txt` |
| Assertion failure with a status-code diff | 1 | Behaviour change in the handler or contract | Read the diff; the assertion is the specification |
| `OperationalError: database is locked` | 1 | A second writer held `shop.db` through the 5 s busy wait | Stop the competing process; treat a recurrence as the isolation defect in 6.6.2.1.6 |
| `IntegrityError` on `UNIQUE constraint failed: users.email` | 1 | Duplicate registration from a non-random address | Check the test's email generation (`tests/test_e2e.py:8`) |

Two handling rules follow from the table. A collection error must be distinguished from a failure, because the remedies are environmental rather than behavioural. And a green run must be re-established before any assertion failure is interpreted, since the suite's failure mode in this checkout has historically been collection, not logic.

#### 6.6.3.6 Flaky Test Management

**As-built: no retry, no quarantine, no marker, no seed control.** There is no `pytest-rerunfailures`, no `--maxfail` policy, no `@pytest.mark.flaky` and no record of any intermittent failure. None of the three tests is flaky today, and the inventory below explains why, so that a future change does not erode the property unnoticed.

| Potential flakiness source | Present | Why it does not bite today | Control to add |
|---|---|---|---|
| Shared database state between tests and runs | **Yes** | No test asserts a global count or reads a row it did not create; email uniqueness is guaranteed by a UUID | Fixture-scoped temporary database (6.6.2.1.6) |
| Write contention or lock timeout | Latent | The suite is serial and short; only parallelism would expose it | Keep serial until isolation exists (6.6.3.3) |
| Wall-clock or sleep dependence | No | No test sleeps, times a request or freezes a clock | None needed; add no timing assertions to the functional suite |
| Random data collision | No | `uuid4` hex prefix, 32 bits, one call per run | Keep, or replace with a deterministic counter once the database is per-test |
| Float equality in the total assertion | Low risk | `total == 99.98` (`tests/test_e2e.py:18`) is deterministic for these literals because `round(price * quantity, 2)` runs before storage (`app.py:56`) | Compare with a tolerance if the test is ever parametrized over prices |
| Network or external service dependence | No | The transport is in-process (`TestClient`), and no outbound call exists (6.6.2.2.4) | None needed |

The management policy the repository should adopt is therefore short: forbid timing assertions in functional tests, require every new test to own its data through a fixture, and quarantine rather than retry — a test that fails intermittently indicates a shared-state or ordering defect that a retry would hide.


### 6.6.4 Quality Metrics

**No quality metric is defined, measured or enforced by the repository.** There is no coverage threshold, no success-rate target, no latency budget, no gate and no test documentation beyond one README block. What follows states each metric's as-built position against the measured facts already established, and the value that would make it a gate rather than an aspiration.

| Metric | As-built position | Measured value | Gate-ready target |
|---|---|---|---|
| Statement coverage | Not measured; tool not installed | 96 % total, 94.5 % of product code | 90 % floor, no regression |
| Test success rate | Not tracked; no pipeline reads the result | Green on every valid invocation (5 serial in-repo, 2 on an isolated copy, 3 parallel) | 100 % on the pinned environment |
| Suite wall time | Not tracked | 0.37-0.41 s serial | Under 60 s |
| Security negative tests | None exist | 0 of 4 refusal paths asserted | One per refusal path plus 2 strict-xfail cases |
| Documentation currency | Command in `README.md:27` does not work | 1 of 1 documented commands fails | Every documented command verified in CI |

#### 6.6.4.1 Code Coverage Targets

The baseline in 6.6.1 is **statement** coverage from `coverage.py`'s default mode. Branch coverage was not measured, and the one branch already known to be unexecuted is the `except (ValueError, TypeError)` guard at `security.py:13-14`; measuring branch coverage should therefore be part of adopting the metric, not a later refinement.

| Scope | Baseline | Target | Enforcement |
|---|---|---|---|
| Product code (`app.py`, `database.py`, `models.py`, `schemas.py`, `security.py`) | 94.5 % (104/110 statements) | 90 % floor, ratcheted upward | Fail the job below the floor |
| `app.py` route handlers | 93 % (4 lines missed) | 100 % | Require every handler line to be exercised |
| `security.py` | 83 % | 100 %, with branch coverage on | The guard is one test |
| Test code itself | 100 % | Not a target | Test bodies are executed by definition; exclude them from the denominator |

The ratchet matters more than the floor: with 94.5 % already achieved, a 90 % gate leaves room for new uncovered error paths to enter unnoticed. The recommendation is to record the measured value as the baseline and fail on any decrease.

#### 6.6.4.2 Test Success Rate Requirements

**Requirement: 100 % of the suite passes before a change is considered complete, on the pinned environment.** The observed record supports that bar, and also shows the bar is currently meaningless because nothing enforces it.

| Measurement | Result |
|---|---|
| Serial runs in the repository | 5 invocations, 3 passed each, 0.37-0.41 s |
| Serial runs on an isolated copy | 2 invocations, 3 passed each |
| Parallel runs (`-n 2`, plugin installed ad hoc) | 3 invocations, 3 passed each, 0.58-0.59 s |
| Failure observed | Only collection errors: the documented `pytest -v` form and a bare system interpreter lacking FastAPI |
| Assertion failures observed | None |

The suite's stability record is a genuine strength of this repository: three tests, no sleeps, no shared assertions and no network, executed repeatedly with identical results. A success-rate target should preserve that by treating any intermittent failure as a defect (6.6.3.6) rather than as noise to be retried.

#### 6.6.4.3 Performance Test Thresholds

No performance threshold exists, and no test measures time. The measured baselines and the reasoning behind each proposed threshold are set out in 6.6.2.3.4; the table below restates only what a gate would consume, with the measurement method each requires.

| Signal | Threshold | How it is measured | Status |
|---|---|---|---|
| Endpoint latency (health, products, users, login) | p95 under 500 ms for credential endpoints, under 200 ms for reads | A live-server load run; the in-process figures are baselines only | None exists |
| Credential throughput | Report only, about 50 operations per second per core | Derived from the 19.85 ms `hash_password` median | Not measured in any test |
| Database write availability | Zero `database is locked` events during a test run | Failure, not threshold — a busy timeout of 5.00 s precedes it | Would surface as a test error |
| Suite wall time | Under 60 s | Runner's own summary line | Not gated |

#### 6.6.4.4 Quality Gates

No gate exists, because no pipeline exists to host one. The proposed gates are ordered by the risk each removes, and all but the last two are satisfiable with the tools already pinned.

| Gate | Condition | Tool needed | Satisfies which gap |
|---|---|---|---|
| Import path works as documented | `pytest` from the repository root collects 3 tests | Root `conftest.py` or `pythonpath = .` | 6.6.2.2.5 |
| Suite green | Exit code 0 with 3 or more tests passed | pytest 8.3.4, already pinned | 6.6.3.1 |
| Coverage floor | Product-code coverage at or above the recorded baseline | `coverage.py` or `pytest-cov`, not pinned | 6.6.4.1 |
| Refusal paths asserted | `409`, `401`, `404` order, `404` user/product each covered | Existing pytest | OP-10 in section 6.4.5.5 |
| Contract stability | `GET /health` body exactly `{"status": "ok"}` | Existing `test_health` | Section 6.5 liveness contract |
| Dependency audit | No known advisory in the seven pins | `pip-audit`-class scanner, not pinned | OP-05 |
| Repository hygiene | No unresolved merge-conflict markers | `git grep` on `^<<<<<<<` | `README.md:1`, `37-39` |

The hygiene gate deserves a place on the list because it is currently failing: `README.md` carries `<<<<<<< HEAD` at line 1 and the closing marker at line 39, and `3.6` and `6.4.5` record the same contradiction between commit `5b2157e` and the file it claims to have resolved.

#### 6.6.4.5 Documentation Requirements

| Document | As-built | Requirement |
|---|---|---|
| Test invocation | `README.md:25-28` documents `pytest -v`, which fails (6.6.2.2.5) | Document the command that works, and assert it in CI so the document cannot drift again |
| Scope of the suite | `README.md:30-34` lists a "Suggested scan scope" — unit, integration, E2E and non-functional — as intent, not status | Separate what the suite covers today (6.6.1) from what it should cover |
| Test docstrings and comments | None in either module | Not required while names carry the expectation; required once a test encodes a defect reference or an `xfail` reason |
| Environment requirements | `README.md:15` says "Python 3.10+"; the image runs 3.12 (`Dockerfile:1`) | State the tested interpreter version and the exact install command |
| Known-defect tests | None | Every `xfail` must carry its finding identifier (SF-02, SF-04) so the marker is removed with the fix |
| Coverage and results | Never published | Publish the coverage summary and the JUnit result as job artefacts (6.6.3.4) |

Documentation is the one metric in this section that costs nothing to satisfy and is currently inaccurate in the most consequential place: the single command the README gives for running the tests does not work, so the first automated step any new contributor takes fails for an environmental reason.


### 6.6.5 Test Strategy Matrix

Three matrices summarise the strategy: what each component is tested by at each level, which requirement each test would prove, and the order in which the missing tests are worth adding.

#### 6.6.5.1 Component-by-Level Strategy Matrix

| Component | Unit-level coverage | Integration-level coverage | E2E-level coverage |
|---|---|---|---|
| `security.py` (`hash_password`, `verify_password`) | Absent — no direct test of either function | Indirect only: executed by registration and login | Partial: successful login asserted; failure and malformed-verifier paths unasserted |
| `schemas.py` (three request contracts) | Absent | Partial: one rule (`price > 0`) asserted through `POST /products` | Not exercised beyond the valid payloads used in the workflow |
| `database.py` (`engine`, `SessionLocal`, `get_db`) | Not applicable — module-level wiring | Covered for real: every request uses the actual engine and file | Covered indirectly by the workflow's five requests |
| `models.py` (three tables, constraints) | Absent | Indirect: rows created through handlers; the `UNIQUE` constraint is avoided rather than tested | Indirect: one user, product and order created per run |
| `app.py` route handlers | Not applicable — handlers are the integration surface | Partial: 4 of 8 routes exercised, 3 refusal branches untouched | Partial: one happy-path workflow from registration to order retrieval |
| `app.py` home render, `templates/index.html`, `static/app.js` | Not applicable | Absent — `GET /` never requested by a test | Absent — no browser, no DOM assertion |
| Container and runtime (`Dockerfile`, uvicorn startup, static mount) | Not applicable | Absent — the suite never starts a server or builds an image | Absent |
| Configuration and secrets surface | Not applicable — no configuration exists (section 3.6.6) | Not applicable | Not applicable |

#### 6.6.5.2 Requirement-to-Test Traceability Matrix

| Requirement or risk | Test that proves it | Current test | Status |
|---|---|---|---|
| Request contracts reject malformed input (`schemas.py:3-16`) | Parametrized matrix over all ten field rules | `test_product_validation` — one rule | One of ten |
| Passwords hash and verify round-trip (`security.py:3-14`) | Unit test on both functions plus a malformed-verifier case | None | Absent |
| Duplicate registration is refused (`app.py:26-27`) | Integration test asserting `409` | None | Absent |
| Bad credentials are refused uniformly (`app.py:35-36`) | Integration test asserting `401` and the message | None | Absent |
| Order total is computed from price and quantity (`app.py:55-56`) | Integration assertion on a non-trivial quantity | `total == 99.98` | Covered |
| Missing resources return `404` (`app.py:53-54`, `63`) | Three integration tests | None | Absent |
| Catalogue is readable (`app.py:39-41`) | Integration test on `GET /products` | None | Absent |
| Liveness contract is stable (`app.py:20-22`) | Exact JSON body assertion | `test_health` | Covered |
| Writes persist and are readable afterwards (`app.py:46`, `57`) | Create-then-read through separate requests | Workflow step five | Covered |
| Home page renders (`app.py:16-18`) | Integration test on `GET /` | None | Absent |
| Only a caller with authority reads an order (SF-02) | Strict `xfail` until authorization exists | None | Absent |
| Anonymous catalogue writes are refused (SF-04) | Strict `xfail` until authorization exists | None | Absent |
| Concurrent writers do not corrupt or hang (5 s busy wait) | Concurrency test against a live server | None | Absent |
| Dependencies carry no known advisory (OP-05) | Scanner in a pipeline | None | Absent |
| Concurrent duplicate registration does not 500 (`IntegrityError`) | Two racing registrations of one address | None | Absent |

#### 6.6.5.3 Prioritised Investment Matrix

| Priority | Test investment | Effort | Risk removed |
|---|---|---|---|
| 1 | Root `conftest.py` with a temporary-database fixture and `app.dependency_overrides[get_db]`, plus the corrected README command | Small | Unblocks every later test; removes the collection failure and the shared-file residue |
| 1 | Refusal-path tests: `409`, `401`, both `404`s, unknown order, home render, catalogue listing | Small | Raises `app.py` from 93 % to 100 % and closes OP-10 |
| 2 | Unit tests for `security.py`, including the malformed-verifier guard | Small | Raises `security.py` to 100 % and protects the only security control (section 6.4.2.2) |
| 2 | One CI job running the suite on push with a coverage floor and JUnit output | Small | Converts every gate in 6.6.4 from aspiration to enforcement |
| 3 | Parametrized validation matrix over the three contracts | Small | Pins the input contract that the whole write surface relies on |
| 3 | Strict-`xfail` tests for cross-user order reads and anonymous catalogue writes | Small | Makes the two critical findings in 6.4.8 executable and unfixes them only deliberately |
| 4 | Concurrency and lock-behaviour test against a live server | Medium | Covers the `database is locked` failure mode that no in-process test can reach |
| 5 | Browser smoke test for `GET /` and the `/products` fetch | Medium | Covers the last untested handler and the caller-visible error path |

The ordering rests on one observation: the first two items are small, and every other item is cheaper once they are done, because the temporary-database fixture removes the reason most new tests would otherwise interfere with each other.


### 6.6.6 Required Diagrams

All three diagram classes the section requires are Mermaid.js sources embedded in the sub-sections above, each captioned with its identifier.

| Diagram | Required class | Location | What it establishes |
|---|---|---|---|
| 6.6-1 | Test execution flow | 6.6.1 | The path from invocation to exit code: the failing console-script form, the working module form, the import-time `create_all` that creates `shop.db`, in-process dispatch through `TestClient`, and the terminal-only result that no pipeline consumes |
| 6.6-2 | Test environment architecture | 6.6.2.2.1 | The real runtime — virtualenv, pytest process, in-process ASGI client, real engine over a working-directory file — beside the five absent layers: CI runner, live server, browser driver, isolated database fixture and coverage tooling |
| 6.6-3 | Test data flow | 6.6.2.1.6 | Where test data comes from (inline literals plus a UUID email), where it lands (`shop.db` in the working directory), why it survives the run, and how it reaches the next run; the two dashed edges show the fixture-based replacement |

**Views deliberately omitted.** No CI/CD pipeline diagram is drawn, because no pipeline exists (6.6.3.1); its absence appears instead as the dashed edge in 6.6-1. No coverage-trend or quality-dashboard view is drawn, because no run history, report artefact or metric store exists (6.6.4). No load-test topology is drawn, because no harness starts a live server (6.6.2.3.4). No cross-browser matrix graphic is drawn, because the strategy is not applicable to a single `fetch` call (6.6.2.3.5).

**Related views in adjacent sections, not repeated here:** the component decomposition and dependency wiring in 6.1.2, the per-request sequence in 6.1.3, the session-to-file sequence in 3.5.3, the persistence topology in 6.2-1, the monitoring architecture in 6.5-1 with its probe and stream detail, the error-classification flow in 5.4.7, and the security-zone diagram in 6.4.4.6 that marks the absent operational zone.


### 6.6.7 References

- `tests/test_api.py` — the two contract tests: the module-level `TestClient(app)` (lines 1-4), the exact-body health assertion (lines 6-7) and the single `422` product-validation case (lines 9-11); also the module that fails to import under the documented console-script invocation.
- `tests/test_e2e.py` — the only workflow test (lines 7-19): UUID email generation (line 8), registration `201` (line 10), login `200` (line 13), product creation `201` (line 15), order `201` with `total == 99.98` (lines 17-18) and order retrieval `200` (line 19); nothing is torn down afterwards.
- `tests/` — the entire suite folder: two modules, no `__init__.py`, no `conftest.py`, no fixtures, no markers, no mocks and no parametrization.
- `app.py` — the surface under test and the reason the suite has side effects: import-time `Base.metadata.create_all` (line 11), the app object and static/template mounts (lines 12-14), the eight handlers (lines 16-64), the four refusal points (lines 27, 36, 53-54, 63), the order total computation (line 56) and the routes that return ORM objects with no `response_model` (lines 41, 47, 58, 64).
- `database.py` — `create_engine("sqlite:///./shop.db", …)` (line 4) and the `get_db` generator (lines 8-13), which establish the shared working-directory database, the `QueuePool` of 5 plus 10 overflow with a 30 s checkout, the 5 s SQLite busy timeout and the `PRAGMA foreign_keys = 0` that makes the schema's `ForeignKey` declarations decorative at runtime.
- `models.py` — the three tables and every column (lines 4-24): the unique `users.email` index the suite avoids triggering (line 8), the `ForeignKey` columns (lines 21-22) and the absence of any timestamp column, which is why no test can assert on time.
- `schemas.py` — the three request contracts (lines 3-16) that produce every `422` and whose ten field rules the suite exercises only once (`price > 0`, line 10).
- `security.py` — PBKDF2-HMAC-SHA256 with a 16-byte salt at 120,000 iterations (lines 3-6) and the verification path (lines 8-14), including the `except (ValueError, TypeError)` guard that no test executes and the 19.85 ms median cost that dominates suite runtime.
- `requirements.txt` — the seven exact pins (lines 1-7): FastAPI 0.115.12, uvicorn[standard] 0.34.0, SQLAlchemy 2.0.38, pydantic[email] 2.10.6, Jinja2 3.1.5, pytest 8.3.4 and httpx 0.28.1 — the whole test toolchain, and the evidence that coverage, mocking, async, retry, parallel and browser tooling are all absent.
- `Dockerfile` — the single-stage `python:3.12-slim` image (line 1), `pip install` of the full manifest including pytest and httpx (line 4), and `COPY . .` (line 5) which puts `tests/` inside the runtime image without any stage ever running it.
- `README.md` — the documented environment and test commands (lines 14-28), the `pytest -v` form at line 27 that fails, the "Suggested scan scope" list (lines 30-34) that states intended coverage rather than actual, the demo-fixture boundary (lines 4, 36), and the unresolved merge-conflict markers at lines 1, 37 and 39.
- `.gitignore` — `.pytest_cache/` (line 3), `shop.db` (line 5) and `.env` (line 6), which keep the database and the run cache out of version control without keeping them out of the working tree the suite reads.
- `.pytest_cache/` — the working tree's run cache: `lastfailed` holding both module paths with an empty `nodeids` list, the signature of a collection-time failure, and no report content of any kind.
- `static/app.js` — the only client-side code: the click handler, the same-origin `fetch("/products")` and the `Unable to load products: <message>` fallback (lines 1-8), which no test exercises.
- `templates/index.html` — the single page served by `GET /` (lines 1-4): the `#load` button, the `#output` element and the viewport meta tag, which define the entire browser surface the strategy declines to automate.
- `static/` and `templates/` — the asset and template directories mounted at `app.py:13-14`; both must exist for the application to import, which is why a missing directory surfaces as a collection error rather than a test failure.
- [web] pytest, *Import mechanisms and `sys.path`/`PYTHONPATH`* (https://docs.pytest.org/en/stable/explanation/pythonpath.html), *Good Integration Practices* (https://docs.pytest.org/en/stable/explanation/goodpractices.html), *API Reference — `pythonpath`* (https://docs.pytest.org/en/stable/reference/reference.html) and *Configuration — rootdir* (https://docs.pytest.org/en/stable/reference/customize.html) — confirmed that the default `prepend` import mode inserts each test module's basedir (the first directory above the file without `__init__.py`) at the front of `sys.path` rather than the invocation directory, that `rootdir` does not affect `sys.path`, that `python -m pytest` differs from the console script by adding the current directory, and that the `pythonpath` ini option prepends directories relative to rootdir. This is the mechanism behind the verified failure in 6.6.2.2.5, and the reason a root `conftest.py` restores the import path.
- [web] Starlette, *TestClient* (https://www.starlette.io/testclient; behaviour confirmed in `starlette/testclient.py`) — the `raise_server_exceptions: bool = True` default, which is why an unhandled handler exception fails a test instead of appearing as a `500`, and why `raise_server_exceptions=False` is needed to assert on error responses.
- [web] coverage.py, *Branch coverage* (https://coverage.readthedocs.io/en/latest/branch.html) and *coverage run* (https://coverage.readthedocs.io/en/latest/commands/cmd_run.html) — confirmed that the default measurement is statement coverage and that `--branch` is required for branch coverage, which bounds what the 94.5 % baseline in 6.6.1 and 6.6.4.1 actually claims.
- [web] SQLite, *Set A Busy Timeout* (https://www.sqlite.org/c3ref/busy_timeout.html) — the busy-handler behaviour behind the measured 5.00 s wait that precedes `database is locked`, the contention limit that makes parallel test execution unsafe before database isolation (6.6.3.3).


# 7. User Interface Design

## 7.1 Core UI Technologies

The repository ships a browser interface, and it is deliberately minimal: one HTML document (`templates/index.html`, 5 lines) and one JavaScript file (`static/app.js`, 9 lines), both served by the same FastAPI process that serves the JSON API. There is no separate front-end application, no build pipeline, no client-side framework and no stylesheet. Every browser-facing asset in the tracked tree is accounted for by those two files; a repository-wide search for `.html`, `.js`, `.css`, `.svg`, `.png`, `.ico` and web-font files returns nothing else, and no `package.json`, lockfile, `vite.config.*`, `webpack.config.*` or `tsconfig.json` exists.

**Technology stack.** The table lists every technology on the path from a browser request to a rendered product list, with the file that declares it. Server-side versions are exactly pinned in `requirements.txt`; the Starlette version is not pinned directly but resolves transitively from `fastapi==0.115.12`, which installs Starlette 0.46.2.

| Layer | Technology | Version | Declared in | Role in the UI |
|---|---|---|---|---|
| ASGI server | `uvicorn[standard]` | 0.34.0 | `requirements.txt`, line 2; `Dockerfile`, line 7 | Serves HTTP on port 8000; no UI-specific configuration |
| Web framework | FastAPI | 0.115.12 | `requirements.txt`, line 1; `app.py`, line 12 | Defines the HTML route and hosts the static mount |
| Template engine | Jinja2 via Starlette `Jinja2Templates` | 3.1.5 (Starlette 0.46.2) | `requirements.txt`, line 5; `app.py`, lines 4, 14 | Configured against `templates/`, but the template contains no Jinja2 syntax |
| Static file serving | Starlette `StaticFiles` | 0.46.2 (transitive) | `app.py`, lines 3, 13 | Mounts `./static` at `/static` to deliver `app.js` |
| Page markup | HTML5 | — | `templates/index.html` | The entire document shell: heading, paragraph, button, `<pre>` output area |
| Client script | Vanilla JavaScript (ES2017+: `async`/`await`, arrow functions, `const`, template literals) | — | `static/app.js` | Single click handler that fetches and prints JSON |
| Data format | JSON (`application/json`) | — | `app.py`, lines 39–41 | The only payload the page consumes |
| Styling | None | — | — | No CSS file, no `<style>` element, no inline `style` attribute anywhere in the tree |
| API console | Swagger UI at `/docs`, ReDoc at `/redoc` | FastAPI defaults | Auto-generated by FastAPI | Developer-facing documentation UI, not part of the shop page |

**Server-side rendering path.** `app.py` wires three objects at import time and then registers the HTML route:

```python
app.mount("/static", StaticFiles(directory="static"), name="static")
templates = Jinja2Templates(directory="templates")
```

The route `@app.get("/", response_class=HTMLResponse)` (`app.py`, lines 16–18) returns `templates.TemplateResponse("index.html", {"request": request})`. The `request` key is required by Starlette's `TemplateResponse` signature and is the only context value supplied. Because `templates/index.html` contains no expressions, loops, conditionals, includes or inheritance, the template engine performs no substitution: a live `GET /` returns a 390-byte body byte-identical to the file on disk. The templating layer is therefore an HTML file reader with a context it does not use, and the page carries no server-injected data of any kind.

**Client-side scripting.** `static/app.js` is a classic script — loaded by `<script src="/static/app.js"></script>` with no `type="module"`, no `import`/`export`, no bundler and no transpilation — so it executes once in global scope at parse time. Its entire body is one top-level statement that resolves `#load` and registers an async click listener; nothing else happens until the user clicks. The browser APIs it uses are limited to five:

| API | Used for | Evidence |
|---|---|---|
| `document.getElementById` | Resolving the `load` button and `output` element | `static/app.js`, lines 1–2 |
| `EventTarget.addEventListener("click", …)` | The only event binding in the UI | `static/app.js`, line 1 |
| `Element.textContent` | Writing "Loading…", the JSON dump, and error text | `static/app.js`, lines 3, 7, 8 |
| `fetch` + `Response.ok` / `Response.status` / `Response.json()` | Requesting `/products` and gating on the HTTP status | `static/app.js`, lines 5–7 |
| `JSON.stringify(value, null, 2)` | Pretty-printing the response body with two-space indentation | `static/app.js`, line 7 |

The script uses no storage (`localStorage`, `sessionStorage`), no WebSocket or `EventSource`, no `XMLHttpRequest`, no timers, no framework runtime and no third-party library: a search for those identifiers in the file returns zero matches. Rendering goes exclusively through `textContent`, never `innerHTML`, so response text is displayed literally and can never be parsed as markup.

**Framework integration note.** The static mount is Starlette's `StaticFiles`, and the template environment is FastAPI's re-export of Starlette's `Jinja2Templates`; both are exercised through `app.py` rather than through any application-specific wrapper. FastAPI additionally publishes an OpenAPI 3.1.0 document at `/openapi.json` and renders it as Swagger UI at `/docs` and ReDoc at `/redoc` (all three verified returning 200). Those pages are generated by the framework and load their own assets from public CDNs — `cdn.jsdelivr.net` for `swagger-ui-dist@5` and `redoc@next`, plus a favicon from `fastapi.tiangolo.com` — so they are the only part of the UI with an external network dependency at render time. The shop page itself makes exactly one same-origin request and needs no third-party asset.


## 7.2 UI Use Cases

The browser layer implements exactly one use case end to end: displaying the product catalogue as a raw JSON document. Everything else the backend can do is reachable only over HTTP, because the page contains no form, no input element, no link and no second fetch target. A search of `templates/index.html` finds one `<h1>`, one `<p>`, one `<button>`, one `<pre>` and one `<script>` — and no `<form>`, `<input>`, `<a>`, `<nav>` or `<main>`.

**Actor.** The page addresses a developer or reviewer validating the fixture, not a shopper: its own copy reads "Sample application for Proactive Insights Testing validation" (`templates/index.html`, line 3), and `README.md` line 4 describes the project as a "demo fixture, not production-ready commerce software". The only prose description of the front end in the repository is the README feature bullet "SQLite persistence and lightweight HTML/JavaScript UI" (`README.md`, line 11). No role, permission or persona concept exists on the client side.

**Implemented use case.**

| ID | Use case | Actor | Trigger | Preconditions | Success outcome | Evidence |
|---|---|---|---|---|---|---|
| UC-UI-1 | View the product catalogue on the demo page | Developer / reviewer in a browser | Page loaded from `GET /`, then the "Load products" button pressed | Application reachable; `static/app.js` retrievable | The `<pre id="output">` area shows the `/products` array pretty-printed with two-space indentation, or an explanatory error message | `templates/index.html`, line 4; `static/app.js`, lines 1–9; `app.py`, lines 39–41 |

UC-UI-1 decomposes into the three observable states the page can be in, all confined to `#output`:

| State | Displayed text | Reached when |
|---|---|---|
| Initial / idle | `Click to load products.` (the `<pre>` fallback content) | The page has loaded and nothing has been fetched |
| Loading | `Loading...` | The click listener has started and the request is in flight (`static/app.js`, line 3) |
| Loaded | The JSON array, indented two spaces per level, e.g. `[` … `"name": "Test Keyboard"` … `]` | `fetch("/products")` returned a 2xx response with a JSON body (`static/app.js`, line 7) |
| Failed | `Unable to load products: HTTP <status>` or `Unable to load products: <message>` | A non-2xx status, a network failure, or a JSON parse error (`static/app.js`, lines 6, 8) |

**Capabilities with no UI.** The backend exposes eight routes (`app.py`), of which the browser uses one. The remaining seven are consumable only by an HTTP client such as `curl` or the pytest suite, so every write path in the system is invisible to the page:

| Backend capability | Route | Available in the UI? | Why not |
|---|---|---|---|
| User registration | `POST /users` | No | No registration form exists; `UserCreate` is never constructed client-side |
| Login | `POST /login` | No | No login form, and no token, cookie or session is ever stored by the page |
| Product creation | `POST /products` | No | No create-product form; the page has no write calls at all |
| Order creation | `POST /orders` | No | No cart, quantity control or checkout surface |
| Order retrieval | `GET /orders/{order_id}` | No | No order lookup field or history view |
| Liveness probe | `GET /health` | No | Consumed by operators and `tests/test_api.py`, not by the page |
| Generated API console | `/docs`, `/redoc`, `/openapi.json` | Yes, but developer-facing | Framework-generated documentation pages that exercise every API route from the browser, independent of the shop page |

**Consequences worth noting for readers of this design.** Because products can only be created through `POST /products`, a fresh installation shows the page with an empty catalogue: `GET /products` returns `[]` and the page prints `[]`. Populating the view requires an out-of-band API call, after which a second click on the same button shows the rows. There is likewise no way to identify a user, hold a basket or place an order in the browser, so the register → login → create product → place order → retrieve order workflow asserted by `tests/test_e2e.py` (lines 7–19) has no browser equivalent anywhere in the repository.


## 7.3 UI / Backend Interaction Boundaries

The UI crosses the network boundary in exactly three places, all of them same-origin reads of the FastAPI process that also serves the API. Nothing the page does creates, updates or deletes data.

```mermaid
flowchart LR
  subgraph BrowserSide["Browser (same origin as the API)"]
    PageDoc["index.html<br/>h1 / button#load / pre#output"]
    ClientScript["app.js<br/>single click listener"]
  end
  subgraph ServerSide["FastAPI process (uvicorn)"]
    HomeRoute["GET /<br/>HTMLResponse via Jinja2Templates"]
    StaticMount["/static mount<br/>Starlette StaticFiles"]
    ProductRoute["GET /products<br/>list_products(db)"]
    UnusedRoutes["/users, /login, /products (POST),<br/>/orders, /orders/{id}, /health<br/>(no UI caller)"]
  end
  subgraph Store["Persistence"]
    SqliteFile[("SQLite file ./shop.db")]
  end
  PageDoc -->|"document request"| HomeRoute
  PageDoc -->|"script element src"| StaticMount
  StaticMount --> ClientScript
  ClientScript -->|"only runtime data call: JSON array"| ProductRoute
  ProductRoute --> SqliteFile
```

**Boundary inventory.**

| # | Boundary | Initiator | Request | Response contract | Auth / identity | Evidence |
|---|---|---|---|---|---|---|
| B1 | Document delivery | Browser navigation to `/` | `GET /`, no parameters, no body | `200` with `text/html; charset=utf-8`, 390 bytes, taken from `templates/index.html` | None | `app.py`, lines 16–18; verified live |
| B2 | Asset delivery | The `<script src="/static/app.js">` tag during document parsing | `GET /static/app.js` | `200` with `text/javascript; charset=utf-8`, `ETag` and `Last-Modified` headers served | None | `app.py`, line 13; `templates/index.html`, line 4; verified live |
| B3 | Data retrieval | The click listener's `fetch("/products")` | `GET /products`, no query string, no request body, no custom headers | `200` with `application/json` and a JSON array of product objects; `[]` when the table is empty | None | `static/app.js`, line 5; `app.py`, lines 39–41; verified live |

**How the client calls the API.** The script passes no options object to `fetch`, so every request characteristic is the platform default: the method is `GET`, the path is the literal `/products`, there is no query string, no pagination cursor, no `Accept` override, no custom header, no timeout and no abort signal. Because the page is served from the same origin as the API, the call is same-origin and no preflight occurs. The application registers no `CORSMiddleware` and no other middleware (verified by search across all Python modules), so no `Access-Control-*` header is emitted and a cross-origin browser request to any route would be blocked by the browser.

**How the client interprets the response.** The listener gates on `response.ok` before parsing. A non-2xx status throws `new Error(\`HTTP ${response.status}\`)` without reading the body, so the server's JSON error payload — for example FastAPI's `{"detail": "Not Found"}` for an unknown path — is never surfaced to the user. Only a 2xx body is parsed with `response.json()` and written to `#output` via `textContent`. There is no response validation, no schema check, and no handling for a 2xx body that is not JSON beyond the generic `catch`.

**Failure modes as the user experiences them.** Each row was exercised against the unmodified script with a stubbed `fetch`.

| Condition | What the page shows | Mechanism |
|---|---|---|
| Empty product table | `[]` | `GET /products` returns an empty JSON array |
| Non-2xx response (e.g. `500`) | `Unable to load products: HTTP 500` | Status-only `Error` thrown on the `response.ok` gate |
| Network failure / server down | `Unable to load products: Failed to fetch` | The platform `TypeError` message is interpolated into the catch branch |
| Malformed JSON body | `Unable to load products: <parse error message>` | `response.json()` rejects and the catch branch reports it |
| Slow response | `Loading...` remains visible until the promise settles | `textContent` is set before the `await` |

**Boundaries that do not exist.** The page issues no write request (`fetch` appears once in `static/app.js`, line 5, always as `GET`), sends no credentials, receives none, stores nothing in cookies, `localStorage` or `sessionStorage`, opens no WebSocket or `EventSource`, and polls nothing. The server in turn does no content negotiation, reads no identity from the request, branches on no user agent, sets no UI-specific cookies, and holds no server-side view state beyond the shared SQLite file. The HTML route is registered for `GET` only, so a `POST /` is answered with `405 Method Not Allowed`.

**Trust boundary.** Data flows one way, from the API into the DOM, and lands only in `Element.textContent`, so a product name containing markup is displayed literally and cannot execute. With no cookie, token or session in the browser there is no credential for a cross-site request forgery to ride on, and with no write call from the UI there is no state-changing endpoint exposed to it. The flip side is that the UI cannot express identity at all: the user who views products is never the user who created them, because no browser-side identity exists.


## 7.4 UI Schemas

The UI has no form and no client-side model, so its schemas fall into three groups: the DOM contract the script binds to, the read payload the API returns, and the request schemas a write-capable UI would have to satisfy. Only the first two are exercised by the shipped page.

**DOM contract.** Two identifiers are the entire link between markup and behaviour. Renaming either silently breaks the page, because `static/app.js` resolves them by id at load time and neither the template nor the script carries a fallback.

| Selector | Element | Declared in | Read by | Contract |
|---|---|---|---|---|
| `#load` | `<button id="load">Load products</button>` | `templates/index.html`, line 4 | `document.getElementById("load")` | Must exist before the script runs, or `addEventListener` throws at load; must be a clickable element |
| `#output` | `<pre id="output">Click to load products.</pre>` | `templates/index.html`, line 4 | `document.getElementById("output")` | Supplies the initial instruction text and receives every subsequent state as text |

**Read schema consumed by the page.** `GET /products` returns a bare JSON array — no envelope, no pagination metadata, no count — ordered by `id` ascending and unpaginated (`app.py`, lines 39–41). Each element is a SQLAlchemy `Product` instance serialized by FastAPI's encoder, so the fields are exactly the table columns in `models.py` (lines 11–16). Because the route declares no `response_model`, this shape is a consequence of the ORM class rather than a declared contract.

| Field | JSON type | Source column | Notes |
|---|---|---|---|
| `id` | integer | `Product.id`, `Integer` primary key | Ordering key for the array |
| `name` | string | `Product.name`, `String(120)` | Not truncated or escaped by the server |
| `price` | number | `Product.price`, `Float` | Unformatted float: `12.5` stays `12.5`, no currency symbol, no fixed decimals |
| `stock` | integer | `Product.stock`, `Integer`, default `0` | Displayed verbatim; no threshold or "out of stock" semantics |

Two products created through the API and then read back over `GET /products` produced exactly this body:

```json
[{"name":"Test Keyboard","price":49.99,"id":1,"stock":10},{"name":"Desk Lamp","price":12.5,"id":2,"stock":0}]
```

The page does not map these fields onto any presentation model. It applies `JSON.stringify(body, null, 2)` and assigns the resulting string to `#output`, so the rendered schema is a plain text block — indentation and line breaks are the only formatting, and JSON key order in the display follows the order the server emitted (`name`, `price`, `id`, `stock` in the captured response) rather than the column order in `models.py`.

**Empty payload.** With no rows in `products`, the endpoint returns `[]` (2 bytes, `application/json`) and the page displays `[]` — the schema has no distinct empty-state representation and the UI has no empty-state message.

**Request schemas not used by the UI.** The three Pydantic v2 models in `schemas.py` define the write contracts. They are constraints a future UI would have to honour, and they explain the `422` responses that only non-browser clients currently trigger.

| Model | Fields and constraints | Endpoint | UI usage |
|---|---|---|---|
| `UserCreate` | `name` 2–80 chars; `email` as `EmailStr`; `password` 8–128 chars | `POST /users`, and reused by `POST /login` | None — no registration or login form exists |
| `ProductCreate` | `name` 2–120 chars; `price` `> 0`; `stock` `>= 0` | `POST /products` | None — the page never posts |
| `OrderCreate` | `user_id` int; `product_id` int; `quantity` `>= 1` | `POST /orders` | None — no cart or checkout surface |

Violations are rejected by FastAPI before the handler runs; `tests/test_api.py` (lines 9–11) fixes this as a contract by asserting that `POST /products` with `price: -1` returns `422`. No equivalent validation exists in the browser, which is consistent with the page sending no request bodies.

**Machine-readable schema surface.** `/openapi.json` serves an OpenAPI 3.1.0 document titled `Shop Demo API` version `1.0.0` listing all eight paths. Its `components.schemas` contains only request-side types — `UserCreate`, `ProductCreate`, `OrderCreate`, `HTTPValidationError`, `ValidationError` — and every `200`/`201` response is declared with an empty schema (`{}`), including `GET /`. The document therefore describes what the API accepts but not what it returns, so a client generated from it (Swift, TypeScript, or the Swagger UI console at `/docs`) learns the product shape only by observing a live response.


## 7.5 Screens Required

The application requires exactly one screen. There is no navigation, no second page, no modal, no dialog and no route that renders a distinct view; the remaining browser-visible surfaces are framework-generated documentation and the server's default JSON error response.

**Screen inventory.**

| Screen | Route | Source | Purpose | Data shown | States |
|---|---|---|---|---|---|
| Home / demo page | `GET /` | `templates/index.html` rendered by `app.py`, lines 16–18 | Confirm the application is running and display the product catalogue | None on load; the `/products` array after the button is pressed | Idle, Loading, Loaded, Failed (see 7.2) |
| Swagger UI console | `GET /docs` | Generated by FastAPI | Interactive documentation with try-it-out for all eight API routes | OpenAPI 3.1.0 document from `/openapi.json` | Framework-managed |
| ReDoc reference | `GET /redoc` | Generated by FastAPI | Read-only API reference | Same OpenAPI document | Framework-managed |
| Raw OpenAPI document | `GET /openapi.json` | Generated by FastAPI | Machine-readable schema for tooling | Paths and request-body schemas | Static |
| Not-found response | Any unmatched path | FastAPI default handler | Report a missing resource | `{"detail":"Not Found"}` as `application/json` (22 bytes) | Single |

**Anatomy of the home screen.** The document is five lines and renders top to bottom in this order, with no wrapper elements, header, footer, sidebar or navigation:

```html
<!doctype html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Shop Demo</title></head>
<body><h1>Shop Demo</h1><p>Sample application for Proactive Insights Testing validation.</p>
<button id="load">Load products</button><pre id="output">Click to load products.</pre><script src="/static/app.js"></script></body></html>
```

| Order | Element | Content | Function |
|---|---|---|---|
| 1 | `<title>` in `<head>` | `Shop Demo` | Browser tab label |
| 2 | `<h1>` | `Shop Demo` | The screen's only heading; matches the document title |
| 3 | `<p>` | `Sample application for Proactive Insights Testing validation.` | States the fixture's purpose to the reader |
| 4 | `<button id="load">` | `Load products` | The only control on the screen; the sole entry point to data |
| 5 | `<pre id="output">` | `Click to load products.` | Instruction on load, then the JSON dump or error text |
| 6 | `<script src="/static/app.js">` | — | Binds the click handler; the document's only external resource |

Rendered with default browser styling and no stylesheet, the screen appears as a single left-aligned column:

```text
+----------------------------------------------------------+
|  Shop Demo                          <- h1, large bold     |
|                                                          |
|  Sample application for Proactive Insights               |
|  Testing validation.                <- p                 |
|                                                          |
|  [ Load products ]                  <- button #load      |
|                                                          |
|  Click to load products.            <- pre #output, mono |
|                                                          |
+----------------------------------------------------------+
```

**Screens that do not exist.** Every write path in the API has no corresponding screen, so the following conventional views are absent by construction rather than by omission from a design document:

| Missing screen | Backing route that exists | Why it is absent |
|---|---|---|
| Registration form | `POST /users` | No form, input or submit handler anywhere in the tree |
| Login form | `POST /login` | No authentication surface; the page holds no identity |
| Product list as a table or cards | `GET /products` | The single screen prints the raw array into a `<pre>` instead |
| Product creation / admin | `POST /products` | No admin area or write call |
| Cart and checkout | `POST /orders` | No cart state, quantity control or checkout surface |
| Order confirmation / lookup | `GET /orders/{order_id}` | No order reference field or history view |
| HTML error page | — | An unmatched path returns FastAPI's JSON `{"detail":"Not Found"}`, so a mistyped URL shows raw JSON rather than a designed page |

**Navigation model.** There are no links, no redirects and no client-side routing: the page is the terminal node of the user's journey. The only way to reach another surface is to type a URL (`/docs`, `/redoc`, `/openapi.json`) or to change the address manually. Because the home route answers `GET` only, a form-style `POST /` returns `405 Method Not Allowed`.


## 7.6 User Interactions

The page supports exactly one user interaction: pressing the "Load products" button. Everything else that could be called an interaction — typing, choosing, submitting, navigating — has no control on the screen to trigger it.

**Interaction inventory.**

| ID | Interaction | Trigger | Handler | Result | Repeatable | Evidence |
|---|---|---|---|---|---|---|
| I-1 | Load the product catalogue | Click on `#load` | Anonymous async arrow function registered with `addEventListener("click", …)` at script load | `#output` becomes `Loading...`, then the JSON array or an error message | Yes, unlimited; each press issues a new request | `static/app.js`, lines 1–9 |
| I-2 | Activate the button from the keyboard | Focus `#load` with Tab, then Enter or Space | Same handler | Identical to I-1 | Yes | Native `<button>` semantics, `templates/index.html`, line 4 |
| I-3 | Read the initial instruction | Page load | None | `#output` shows `Click to load products.` from the template | — | `templates/index.html`, line 4 |
| I-4 | Open the API console | Typing `/docs` or `/redoc` in the address bar | None in application code | Framework-generated documentation page | — | Verified live, both `200` |

**Interaction sequence.** The diagram traces one press of the button through the browser, the API and the database, including both terminal branches.

```mermaid
sequenceDiagram
  actor User
  participant Page as "Home page (index.html + app.js)"
  participant API as "FastAPI GET /products"
  participant DB as "SQLite ./shop.db"

  User->>Page: Click "Load products"
  Page->>Page: output.textContent = "Loading..."
  Page->>API: fetch("/products")
  API->>DB: SELECT products ORDER BY id
  DB-->>API: rows
  alt 2xx response
    API-->>Page: 200 application/json [ {...}, {...} ]
    Page->>Page: output.textContent = JSON.stringify(body, null, 2)
    Page-->>User: Pretty-printed JSON array
  else non-2xx status
    API-->>Page: 4xx / 5xx
    Page->>Page: output.textContent = "Unable to load products: HTTP <status>"
    Page-->>User: Status-only error text
  else network failure or unparseable body
    Page->>Page: output.textContent = "Unable to load products: <message>"
    Page-->>User: Error text
  end
```

**Behavioural characteristics of the single interaction.**

- **No in-flight guard.** The handler registers once at load, never removes itself, and never disables `#load`. Rapid or repeated presses start independent concurrent requests, each of which writes to the same `#output` element when it settles, so the last response to arrive determines what the user sees.
- **No cancellation or timeout.** The script creates no `AbortController` and sets no timer; a hung request leaves `Loading...` on screen until the browser gives up, and navigating away simply abandons it.
- **No caching or staleness marker.** Every press re-fetches from the API; no result is stored, dated or re-used, and no "last updated" indicator exists.
- **Retry is implicit.** Because the handler survives failure, pressing the button again after an error is the only recovery path the UI offers — there is no retry button, banner or automatic backoff.
- **No input handling of any kind.** The screen has no text field, select, checkbox, file input or drag target, so no validation, formatting, masking or sanitisation logic exists on the client.
- **Accessibility of the interaction.** `<button>` is natively focusable and Enter/Space-activated, so I-2 works without extra code. However, `#output` carries no `role="status"`, `aria-live` attribute or focus shift, so the transition from `Loading...` to results is not announced to assistive technology, and success versus failure is conveyed by wording alone.


## 7.7 Visual Design Considerations

The interface has no designed visual system. There is no stylesheet, no `<style>` element, no inline `style` attribute, no design token file, no logo, no icon set and no web font anywhere in the tracked tree; the only styling the screen receives is the browser's own default stylesheet. The design considerations below therefore record what the defaults produce, what the markup does and does not declare, and where the presentation falls short of a designed interface.

**Declared vs inherited presentation.**

| Property | Declared in the repository? | What the user actually sees |
|---|---|---|
| Colour palette | No | Browser defaults — typically black text on white in light mode, inverted under an OS-level dark mode that the page neither opts into nor styles for |
| Typography | No fonts loaded; no `font-family` set | Default serif for the `<h1>` and `<p>`, monospace for `<pre>`, system UI font for `<button>` |
| Layout and spacing | No | Single block-flow column, top to bottom, left-aligned, with default element margins |
| Responsive behaviour | Only `<meta name="viewport" content="width=device-width,initial-scale=1">` (`templates/index.html`, line 2) | The page scales to the device width, but no layout rules adapt: the `<pre>` block does not wrap, so a long JSON line forces horizontal page scrolling on narrow screens |
| Branding | `<title>Shop Demo</title>` and the matching `<h1>` | The browser tab and the page heading carry the same two words |
| Icons, imagery, favicon | No | No images at all; the page declares no icon link and an implicit `GET /favicon.ico` returns `404` |
| Language and semantics | `<html lang="en">` | Correct language declaration; no `<main>`, `<nav>` or `<header>` landmark elements |
| Heading hierarchy | One `<h1>`, no other headings | A single valid top-level heading with no skipped levels |
| Focus and hover styling | No CSS | The browser's default focus ring on the button is the only affordance that the control is interactive |

**Content presentation.** Products are shown as a two-space-indented JSON dump inside `<pre>`, not as a table, card grid or list. Consequences of that choice, all observable in the rendered output:

- Numbers are unformatted — a price of `12.5` renders as `12.5`, never `12.50`, and no currency symbol or locale format is applied, consistent with the absence of a currency field in `models.py`.
- Field labels are the raw JSON keys (`id`, `name`, `price`, `stock`); there are no human-readable column headers, units or tooltips.
- `stock` appears as a bare integer with no out-of-stock or low-stock treatment, matching the fact that no handler reads the column when an order is placed (`app.py`, lines 49–58).
- Key order follows the server's serialization order rather than the schema order, so the visual order of fields is not a deliberate layout decision.
- The monospace block is legible for a developer inspecting payloads, which is consistent with the page's stated validation purpose (`templates/index.html`, line 3), but it is not a shopper-facing catalogue.

**State and feedback styling.** All four states of the screen are expressed purely as text substitutions in one element: `Click to load products.`, `Loading...`, the JSON block, or `Unable to load products: …`. No colour change, icon, spinner, progress indicator, border, banner or repositioning distinguishes success from failure, and the loading state is a static word rather than an animated indicator. Because the same element and the same styling are used throughout, a user scanning the page cannot tell at a glance whether the last action succeeded.

**Visual consistency across browser-visible surfaces.** The home page's bare, unstyled presentation contrasts sharply with the framework-generated pages: `/docs` (Swagger UI) and `/redoc` each load a full stylesheet from a public CDN and present their own typography, colours and layout. A reader moving from the page to the API console therefore crosses between two unrelated visual languages, and the console's styling exists only while the CDN is reachable.

**Gaps relative to a designed interface.** Recorded so that any future styling has an explicit starting point, without asserting a requirement the repository does not state:

| Area | Current state | Consequence |
|---|---|---|
| Empty catalogue | `[]` printed verbatim | No guidance that products must first be created through `POST /products` |
| Error semantics | Status code only (`Unable to load products: HTTP 500`) | No distinction between retryable and terminal failures; server error details are discarded |
| Long values | `<pre>` does not wrap | Horizontal scrolling on narrow viewports and for long product names |
| Assistive technology | No `aria-live`, `role="status"` or focus management on `#output` | State changes are silent to screen-reader users |
| Data density | One JSON blob per load | No sorting, filtering, grouping or pagination controls, matching the unpaginated `GET /products` |


## 7.8 References

- `app.py` — FastAPI application object, `/static` mount, `Jinja2Templates` binding, the `GET /` HTML route that renders the page, and the eight routes that establish which capabilities have no UI caller
- `templates/index.html` — the entire markup of the only screen: title, heading, purpose paragraph, `#load` button, `#output` block and the `/static/app.js` script reference
- `static/app.js` — the only client script: click listener, `fetch("/products")`, status gate, `JSON.stringify` rendering and the error path
- `models.py` — `Product` columns (`id`, `name`, `price`, `stock`) that determine the read schema the page displays
- `schemas.py` — `UserCreate`, `ProductCreate` and `OrderCreate` request contracts that no UI form exercises
- `requirements.txt` — the exact versions behind the UI stack: `fastapi==0.115.12`, `uvicorn[standard]==0.34.0`, `jinja2==3.1.5`
- `Dockerfile` — the single-process serve command on port 8000, with no UI build step
- `tests/test_api.py` — the `422` validation contract for `POST /products`, and the absence of any test of `GET /`
- `tests/test_e2e.py` — the register → login → product → order → retrieve workflow that has no browser equivalent
- `README.md` — the "lightweight HTML/JavaScript UI" feature line, the fixture disclaimer, and the run instructions that expose the page at `127.0.0.1:8000` and the API console at `/docs`
- `.gitignore` — confirms `shop.db` is untracked, which is why runtime verification was performed on a copy of the tree
- `templates/` — the presentation folder; contains `index.html` and no stylesheets, fonts or images
- `static/` — the asset folder; contains `app.js` and no other file
- `tests/` — the pytest suite used to establish which HTTP behaviours are pinned as contracts

No external web sources were consulted. Every statement derives from the repository files above and from executing the application on a copy of the tree with the pinned dependency versions installed (`fastapi` 0.115.12, `starlette` 0.46.2, `jinja2` 3.1.5, `pydantic` 2.10.6, `sqlalchemy` 2.0.38), where `GET /`, `GET /static/app.js`, `GET /products`, `GET /docs`, `GET /redoc`, `GET /openapi.json`, an unknown static path, an unknown route, `POST /` and `GET /favicon.ico` were observed, and the unmodified `static/app.js` was driven against stubbed `document` and `fetch` objects to capture its exact success and error output strings.


# 8. Infrastructure

## 8.1 Deployment Environment

The repository ships exactly one deployment artefact — a seven-line single-stage `Dockerfile` — and no environment, host, network or cloud definition of any kind. Everything below therefore records the deployment environment the code actually runs in, the resource envelope measured for it, and the management capabilities that are absent from the tree.

### 8.1.1 Target Environment Assessment

#### Environment Type and Topology

The system is a **single-host, single-process container deployment with an embedded file database**. It is not cloud-hosted, not multi-tiered and not distributed. Three properties of the code fix that conclusion rather than a configuration choice:

- `Dockerfile:7` starts one uvicorn process serving ASGI directly, with no reverse proxy, no worker supervisor and no sidecar: `uvicorn app:app --host 0.0.0.0 --port 8000`.
- `database.py:4` links persistence into that same process as a local file (`sqlite:///./shop.db`), so there is no database server, connection string, credential or network hop to place on another host.
- No file in the tree reads an environment variable — `os.environ`, `getenv`, `dotenv` and `BaseSettings` all return zero matches — so a deployment cannot inject a host, port, URL or database location. Every operational value is a source literal.

A second, non-container path exists and is documented: `README.md:14-23` instructs creating a virtual environment with `pip install -r requirements.txt` and running `uvicorn app:app --reload` on Python 3.10+, serving the UI at `127.0.0.1:8000` and API docs at `/docs`. Both paths execute the same module graph, and both write `shop.db` into the process working directory.

| Deployment path | Entry command | State location | Defined in |
|---|---|---|---|
| Container (primary) | `uvicorn app:app --host 0.0.0.0 --port 8000` | `/app/shop.db`, container writable layer | `Dockerfile:1-7` |
| Local developer process | `uvicorn app:app --reload` | `./shop.db`, repository working tree | `README.md:14-23` |
| In-process test client | `TestClient(app)` under pytest | `./shop.db`, pytest working directory | `tests/test_api.py:1-4`, `tests/test_e2e.py:1-5` |

`README.md:4` states the intent plainly — the project is "a demo fixture, not production-ready commerce software" — and `README.md:36` states the boundary: "do not use this demo for real customer data." The deployment environment should be read against those two statements: it is a validation fixture, not a commerce environment.

#### Geographic Distribution Requirements

There are none, and the data model forbids them. A single SQLite file (`.gitignore:5` excludes `shop.db` from version control) can be opened by exactly one host at a time, so multi-region or active-active placement would require replacing the persistence tier first (section 6.2). The only geographic consideration in the shipped system is image-pull locality: `python:3.12-slim` is a multi-arch OCI index published for `amd64`, `arm64`, `arm`, `386`, `ppc64le`, `s390x` and `riscv64`, so the image builds and runs on either x86 or Graviton-class ARM hosts without a Dockerfile change.

#### Resource Requirements

The values below are measured on this repository's build, not estimated. The runtime used the pinned dependency set (the five runtime pins from `requirements.txt:1-5`) on CPython 3.12.3.

| Resource | Measured value | How measured | Evidence |
|---|---|---|---|
| Process memory, idle | 75.3 MB RSS, 183 MB virtual, 5 threads | `ps` on a started uvicorn process before traffic | `Dockerfile:7` |
| Process memory, loaded | 76.9 MB RSS, 6 threads | After 120 mixed `GET /health`, `POST /products`, `GET /products` requests | `app.py:16-64` |
| Installed Python payload | 89 MB `site-packages`, 31 distributions (83 MB for the five runtime pins alone) | `pip install -r requirements.txt` into a fresh virtual environment | `requirements.txt:1-7` |
| Build download volume | 15 MB across 30 wheels, zero source distributions | `pip download -r requirements.txt` | `requirements.txt:1-7` |
| Base image (compressed) | 41.3 MB for `linux/amd64` | Docker Hub tag metadata for `python:3.12-slim` | `Dockerfile:1` |
| Application source | 12 tracked files, ~184 lines of Python/config; 404 KB including `.git` | `du`, `git ls-files` | repository root |
| Durable state | 32,768 bytes after a short run growing three tables | `shop.db` file size after the suite | `database.py:4` |
| CPU per credential operation | ~20 ms per hash or verify, single-threaded per core (≈51 operations/second/core) | Repeated `hash_password` timing | `security.py:5` |

Two consequences follow directly. Memory is dominated by the interpreter and library imports, not by workload, so additional concurrency adds little RSS while it adds a great deal of blocked time — the eight handlers are synchronous (`app.py:16-64`) and run on a bounded worker-thread pool, and every login or registration occupies one thread for ~20 ms of pure CPU inside `security.py:5`. Disk is dominated by the Python payload: the image is roughly 41 MB of compressed base plus ~89 MB of installed packages plus ~90 KB of application code.

**Resource sizing guidelines.** No sizing statement appears in the repository; the figures below are the smallest envelope that satisfies the measurements with headroom, and the basis column names the binding constraint.

| Sizing tier | vCPU / memory | Disk | Binding constraint |
|---|---|---|---|
| Minimum viable | 0.25 vCPU / 512 MiB | 1 GB writable layer | 77 MB RSS leaves ~6× headroom; hashing at 0.25 vCPU caps at ~12 credential operations/second |
| Recommended single instance | 0.5 vCPU / 1 GiB | 2 GB writable layer | Absorbs the 40-thread request pool and SQLite page cache without swap |
| Upper bound worth running | 1 vCPU / 2 GiB | 5 GB writable layer | Beyond this, the single writer in `database.py:4` and the one-worker `CMD` are the bottleneck, not CPU or memory |

Ephemeral disk must accommodate the image layers plus a growing `shop.db`. Because no volume is declared (`Dockerfile:1-7` contains no `VOLUME`) and no retention or pruning exists anywhere, `shop.db` grows with every registration, product and order and is destroyed whenever the container is replaced.

**Hosting cost estimates.** These are estimates, priced at published list rates read on 2026-12-01, for running the container continuously for 730 hours a month. They are options, not current spend: nothing in the repository provisions or bills anything.

| Hosting option | Configuration | Estimated monthly cost | Basis |
|---|---|---|---|
| Amazon ECS Fargate (x86) | 0.25 vCPU / 512 MiB task | ~$9.01 | $0.04048/vCPU-hour + $0.004445/GB-hour |
| Amazon Lightsail container | Nano node, 0.25 vCPU / 512 MB | $7.00 per node | Flat plan price |
| Amazon Lightsail instance | Nano, 512 MB, 20 GB SSD | $5.00 | Flat plan price, includes 1 TB transfer |
| Amazon EC2 `t4g.micro` | 2 vCPU / 1 GiB, arm64 | ~$6.13 plus EBS, IPv4 and egress | $0.0084/hour on-demand |

A single small node therefore costs roughly $5–$9 per month at list price. The dominant avoided cost is operational, not compute: the repository provides no backup, no second replica and no log retention, so all of the durability and observability work that would normally be paid for in managed services is simply absent (8.1.2 and 8.6).

#### Compliance and Regulatory Requirements

No compliance obligation is declared, documented or technically supported. The repository contains no licence file, no data-classification statement, no retention policy, no audit record, no encryption configuration and no privacy control.

| Requirement area | Status in the shipped system | Evidence | Consequence |
|---|---|---|---|
| Declared regulatory scope | None | No policy, licence or compliance document among the 13 tracked files | No framework (GDPR, PCI DSS, HIPAA, SOC 2) is claimed or can be evidenced |
| Permitted data | Demo data only, explicitly | `README.md:4`, `README.md:36` forbid real customer data | Deploying with real personal data breaches the project's own stated boundary |
| Transport protection | None | `Dockerfile:7` starts uvicorn with no `--ssl-*` flags; responses are plain HTTP on port 8000 | No PCI-DSS or GDPR-grade transport control exists |
| Data at rest | Plaintext SQLite file | `database.py:4`; no encryption, no key, no secret store anywhere | The credential store and order records sit unencrypted in the container filesystem |
| Credential handling | PBKDF2-HMAC-SHA256, 16-byte salt, 120,000 iterations | `security.py:3-6` | Meets a baseline hashing control but below current OWASP guidance of 600,000 iterations (section 6.4.3) |
| Audit trail | Absent | No log call, no audit table, no timestamp column in `models.py:4-24` | No access or change record can be produced for an auditor |
| Retention and erasure | Absent | No delete route among the eight in `app.py:16-64`; no retention job | Erasure requests cannot be fulfilled through the application |

The accurate statement for this section is that **the system carries no compliance obligations because it is a fixture, and it therefore must not be placed in a regulated data path.** Any deployment that would create such an obligation falls outside what the code supports.

### 8.1.2 Environment Management

#### Infrastructure as Code

There is no IaC layer. The `Dockerfile` is the only declarative artefact, and it declares a build, not an environment: no host, network, volume, secret, load balancer, DNS record, firewall rule or scaling policy is expressed anywhere.

| Capability | Present | Nearest artefact | Gap |
|---|---|---|---|
| Image definition | Yes | `Dockerfile:1-7` | Untagged, unpinned base, no build metadata or labels |
| Host/network provisioning | No | None | No Terraform, CloudFormation, Pulumi, Ansible, compose or Kubernetes manifest in the tree |
| Runtime configuration | No | None | No environment variable is read by any module |
| Secret provisioning | No | None | No `.env` in the tree; `.gitignore:6` excludes one, but nothing loads it |
| State and volume declaration | No | None | No `VOLUME`, so `shop.db` lives in the ephemeral writable layer |

The absence was confirmed by enumerating every tracked file (`git ls-files`, 13 entries) and by searching every one of them for `terraform`, `pulumi`, `cloudformation`, `ansible`, `kubectl`, `helm`, `kustomize`, `docker-compose` and `vagrant`: zero matches. No `.yml`, `.yaml`, `.toml`, `.ini`, `.cfg`, `Makefile` or shell script exists either.

#### Configuration Management

Configuration management is, in practice, **source editing**. Every runtime value is a literal, so changing an environment means changing code and rebuilding the image.

| Setting | Current value | Where fixed | Overridable at deploy time |
|---|---|---|---|
| Database location | `sqlite:///./shop.db` (working-directory relative) | `database.py:4` | No |
| Bind address and port | `0.0.0.0`, `8000` | `Dockerfile:7`, `Dockerfile:6` | No — fixed in `CMD` |
| Worker count | 1 (uvicorn default, no `--workers`) | `Dockerfile:7` | No |
| Password hash cost | PBKDF2-HMAC-SHA256, 120,000 iterations, 16-byte salt | `security.py:5` | No |
| Template and static roots | `templates`, `static` (relative) | `app.py:13-14` | No |
| Base image | `python:3.12-slim`, moving tag | `Dockerfile:1` | Only by editing the Dockerfile |

Three operational risks follow. The database path is resolved against the process working directory, so starting the process from a different directory silently creates a new, empty `shop.db` — a failure mode the test suite exercises incidentally, because `tests/test_api.py:2` and `tests/test_e2e.py:2` import the app and therefore create the schema relative to wherever pytest is run. The base image tag is mutable (the `3.12-slim` tag was last republished on 2026-11-28), so two builds of the same commit can contain different interpreters. And because no setting can be overridden without a rebuild, there is no way to run two differently configured instances from one artefact.

The minimum management practice this system supports is: treat the `Dockerfile` and `requirements.txt` as the complete configuration record, pin the base image by digest when reproducibility matters (`sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016` for the multi-arch index, `sha256:4a68d3169325c47e1bafbb86425220f03fbdff6f079a419e8d39407183288217` for `linux/amd64`), and start the process with a fixed working directory so `shop.db` resolves predictably.

#### Environment Promotion Strategy

There is no promotion strategy and no environment separation. The repository defines one implicit environment, named by nothing, with the same code, the same database path and the same single worker whether it runs on a laptop or in a container.

| Proposed stage | Exists | How it is realised today | Gate between stages |
|---|---|---|---|
| Development | Effectively yes | Local `uvicorn app:app --reload` (`README.md:21`) | None |
| Integration / test | No | `python -m pytest` against the same `./shop.db`; no separate database or configuration | None |
| Staging | No | None | None |
| Production | No | None | None |

Version control state does not substitute for this. The clone inspected here carries branches `0112_01`, `main` and remote branches `origin/0112_01`, `origin/2411_01`, `origin/main`, with three commits in total, and the merge commit `5b2157e` titled "Resolve README merge conflict" left unresolved conflict markers in `README.md` at lines 1, 37 and 39 — verified present at `HEAD`. A branch-to-environment mapping is impossible where no environment exists, and with no automated check on merge the only barrier between a broken commit and a running instance is a human reading the diff.

The smallest defensible promotion model for the code as it stands is a linear one with a single artefact: build the image once from a commit, run the test suite against that commit (`python -m pytest -v`), then start the same image wherever it is meant to run. Because the artefact is bit-identical between stages, the only variable that changes is where `shop.db` lives, which is exactly the value that cannot be configured today.

#### Backup and Disaster Recovery

No backup, snapshot, export, replication or restore mechanism exists. The entire durable state is one SQLite file, `shop.db`, created at import by `Base.metadata.create_all(bind=engine)` (`app.py:11`) at the relative path fixed in `database.py:4`, living in the container's writable layer because `Dockerfile:1-7` declares no `VOLUME`. `.gitignore:5` excludes the file from version control, so it is not preserved there either.

| Objective | Current state | Practical meaning |
|---|---|---|
| Recovery point objective | Undefined; effectively the last container that still existed | Any state written to a destroyed container is unrecoverable |
| Recovery time objective | Undefined; a restart is fast, a data restore is impossible | Service returns in seconds, with an empty database |
| Backup mechanism | None | No dump, snapshot, copy or export step anywhere in the tree |
| Restore procedure | None documented | No procedure, script or test covers restoring a file |
| Replication / redundancy | None | One file, one host, `journal_mode=delete`, no `synchronous` override |
| Versioned schema recovery | None | `create_all` only creates missing tables and never alters an existing one, so no schema rollback exists |

Because the schema is recreated automatically on startup, a replacement container always comes up working and always comes up empty. That makes the failure mode deceptive: the application looks healthy immediately after data loss, and `GET /health` returns `{"status":"ok"}` from a constant body that never touches the database (`app.py:20-22`), so nothing surfaces the loss.

The minimum DR practice available without code changes is file-level: stop the container (or accept a torn copy), copy `shop.db` off the host on a fixed interval, verify the copy opens and that `users`, `products` and `orders` are readable, and keep the last *n* copies with their creation times recorded externally, since nothing inside the database carries a timestamp. Recovery is then: start a container from the same image, stop it, replace `/app/shop.db` with the chosen copy, and start it again — `Base.metadata.create_all` at `app.py:11` tolerates an existing schema and the application resumes with the restored rows. Anything stronger requires a volume declaration, a backup sidecar or a move off SQLite, none of which exists.


## 8.2 Cloud Services

**No cloud services are used by this system, and none can be.** The application has no cloud provider dependency, no managed-service binding, no cloud SDK, no cloud credential and no cloud-specific configuration. This is not a gap to be filled in later; it follows from the shape of the code.

Three findings establish it:

- **No cloud SDK or client is installed or imported.** `requirements.txt:1-7` pins seven distributions — `fastapi`, `uvicorn[standard]`, `sqlalchemy`, `pydantic[email]`, `jinja2`, `pytest`, `httpx` — and a search across the dependency closure returns no `boto3`, `botocore`, `google-cloud-*`, `azure-*`, `googleapiclient`, `aws` or `gcp` package. A search of all application Python code for `boto3`, `requests`, `httpx`, `urllib`, `aiohttp` and `socket` returns zero matches, so the process opens no outbound connection at all: `httpx` is present only because Starlette's `TestClient` requires it (`tests/test_api.py:1`).
- **No managed service is bound.** Persistence is a local file (`database.py:4`), password hashing is in-process with the standard library (`security.py:1-14`), templating is local Jinja2 (`app.py:14`), and static assets are served from the container filesystem (`app.py:13`). There is no object store, no managed SQL instance, no cache, no queue, no secret manager, no identity provider and no APM endpoint — which is also why section 6.3 records no external integration points and section 6.5 records no telemetry export.
- **No cloud value can be injected.** No module reads an environment variable, and `Dockerfile:7` fixes host, port and worker count. A deployment cannot point the process at a managed database or a cloud endpoint without editing source.

Cloud provider selection, high-availability design, cost-optimisation strategy and cloud-side security posture are therefore not applicable and are not documented here. The hosting-option cost table in 8.1.1 lists what running the container on a provider *would* cost, and 8.1.2 records that no provider resource is provisioned by the repository.

#### External Dependencies

The system does depend on five external services — four at build time or in a browser, one only as a hosting platform — and none at request time. The distinction matters for network-restricted deployment.

| Dependency | Role | When it is contacted | Failure impact if unreachable |
|---|---|---|---|
| Docker Hub (`library/python`) | Supplies the `python:3.12-slim` base image (41.3 MB compressed, `amd64`) | `docker build`, `Dockerfile:1` | Build cannot start; no cached image means no artefact |
| PyPI | Supplies all 30 distributions resolved from `requirements.txt:1-7` (15 MB of wheels) | `docker build` layer at `Dockerfile:4`; local `pip install` per `README.md:20` | Build or local setup fails; the layered cache in `Dockerfile:3-4` keeps the install cached until `requirements.txt` changes |
| GitHub | Hosts the source and the three-commit history; no CI, no packages, no releases | Developer `git` operations only | No effect on a running instance; blocks new builds from source |
| jsDelivr CDN | Serves the Swagger UI and ReDoc bundles that `/docs` and `/redoc` load — `swagger-ui-dist@5` CSS and JS, `redoc@next` standalone bundle | The **browser** rendering those doc pages, not the server | `/docs` and `/redoc` render blank; every API route, the demo page and `GET /openapi.json` continue to work |
| Google Fonts | Serves the Montserrat and Roboto stylesheets referenced by the ReDoc page | The browser rendering `/redoc` | ReDoc falls back to system fonts; no functional impact |

One dependency deserves emphasis because it is easy to misread as a server dependency. `/docs`, `/redoc` and `/docs/oauth2-redirect` are framework-generated routes (`app.py:12` creates `FastAPI(...)` with default documentation settings), and the three URLs above were read from the HTML the running process returns. Because the assets are fetched by the client, an air-gapped deployment loses only the interactive documentation pages, and `GET /openapi.json` — which is generated in-process — remains the machine-readable contract. The favicon reference (`https://fastapi.tiangolo.com/img/favicon.png`) is cosmetic.

Two further supply-chain facts belong in this inventory because they are the only ones that could change a build silently: the base image tag `python:3.12-slim` is mutable, last republished 2026-11-28, and would change the interpreter under an unchanged `Dockerfile`; and `requirements.txt` uses `==` version pins without hashes, so a republished or compromised artefact at the same version would be installed without detection. Anonymous Docker Hub pulls are also rate-limited to 100 per 6 hours per IP, which is the practical constraint on build reliability in a shared CI egress.


## 8.3 Containerization

Containerization **is** used: the repository ships a Dockerfile and the container is the project's primary run path. It is deliberately minimal — one stage, seven instructions, one process.

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

#### Container Platform Selection

The target is an OCI-compatible image runnable by any Docker- or containerd-based runtime. No platform is named in the repository, no image is pushed to a registry, and no runtime flag beyond `--host` and `--port` is set. The container hosts exactly one process: `uvicorn` in its default single-worker configuration, so there is no supervisor, no init process and no signal-forwarding wrapper. Uvicorn handles `SIGTERM` directly and logs its shutdown on `stderr`, which the container runtime observes as the process exit.

`EXPOSE 8000` (`Dockerfile:6`) documents the port but publishes nothing; the listening socket is bound to `0.0.0.0` by `Dockerfile:7`, so reachability is decided entirely by the runtime's port mapping.

#### Base Image Strategy

`python:3.12-slim` is an official Python image on a slim Debian base, chosen implicitly for small size and for a CPython that matches nothing else in the repository — note that `README.md:15` documents a different floor, "Python 3.10+", so the image is the only authoritative interpreter version.

| Attribute | Value | Consequence |
|---|---|---|
| Tag | `3.12-slim` (mutable) | Same commit can build against a different interpreter; tag was last republished 2026-11-28 |
| Compressed size | 41.3 MB (`linux/amd64`) | Smallest envelope the project can occupy before dependencies |
| Multi-arch index digest | `sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016` | Pin this to make builds reproducible |
| `linux/amd64` digest | `sha256:4a68d3169325c47e1bafbb86425220f03fbdff6f079a419e8d39407183288217` | Architecture-specific alternative |
| `linux/arm64` digest | `sha256:d85015f061f0c189e6cc615135bf107d344b9eedcfaaf9d13c45aca0377c6a35` | Graviton and Apple-silicon hosts build natively |
| Platforms published | `amd64`, `arm64`, `arm`, `386`, `ppc64le`, `s390x`, `riscv64` | Host architecture is not a constraint |

The `slim` variant carries no compiler toolchain, which is safe here only because every dependency resolves to a pre-built binary wheel: `pip download -r requirements.txt` on CPython 3.12 fetched **30 wheels, 15 MB, zero source distributions**, including native wheels for `uvloop`, `httptools`, `watchfiles`, `pydantic_core` and `SQLAlchemy`. No `apt-get`, no `build-essential` and no `gcc` line exists in the Dockerfile, and none would succeed. The corollary is fragility: any dependency added without a `cp312-manylinux` wheel would break the build at `Dockerfile:4` with a missing-compiler error rather than a clear dependency error.

#### Image Versioning Approach

There is none. No image name, tag, label, OCI annotation, registry, digest reference or release identifier exists in the repository, and the version string `FastAPI(title="Shop Demo API", version="1.0.0")` at `app.py:12` is OpenAPI document metadata, not an artefact version — it never appears in a tag, a label or a filename. An image built from this tree is identifiable only by the git commit it was built from, and only if the builder records that fact somewhere outside the repository.

| Versioning control | Present | Nearest thing that exists |
|---|---|---|
| Image tag scheme | No | None; `docker build` without `-t` produces an untagged image |
| Registry and digest pinning | No | None; no push step, no registry host referenced |
| OCI labels or annotations | No | No `LABEL` instruction in `Dockerfile:1-7` |
| Git tag or release marker | No | Three commits, no tags, no `CHANGELOG` |
| Application version | Partial | `version="1.0.0"` in `app.py:12`, surfaced only at `/openapi.json` |

The minimum practice available today is to tag images with the full commit SHA and to carry the same value as a `LABEL`, so an image in a registry can be traced back to the tree that produced it — and to tag by base-image digest rather than by the moving `3.12-slim` tag.

#### Build Optimisation Techniques

The Dockerfile already applies the two techniques that matter most, and omits the rest.

| Technique | Applied | Effect or gap |
|---|---|---|
| Dependency layer before source | Yes — `COPY requirements.txt .` then `RUN pip install` at `Dockerfile:3-4` | A source-only change reuses the 15 MB install layer |
| No pip cache in the image | Yes — `--no-cache-dir` at `Dockerfile:4` | Avoids a duplicated wheel cache layer |
| `.dockerignore` | **No** | Build context includes `.git` (264 KB of a 404 KB tree) plus `__pycache__` and `.pytest_cache`; `Dockerfile:5` bakes them into the image |
| Multi-stage build | **No** | Test dependencies ship in the runtime image; measured cost is ~6 MB (89 MB full set versus 83 MB for the five runtime pins) |
| Non-root runtime user | **No** | No `USER` instruction; the process runs as `root` inside the container |
| Health directive | **No** | No `HEALTHCHECK`; `Dockerfile:1-7` declares none |
| Volume declaration | **No** | No `VOLUME`; `shop.db` lands in the writable layer |
| Bytecode precompilation | **No** | Default pip behaviour compiles `.pyc` at install; no optimisation flag is set |

Absent `.dockerignore` is the most consequential omission, because `.gitignore` is not consulted by the build. `.gitignore:5-6` excludes `shop.db` and `.env`, but `COPY . .` (`Dockerfile:5`) ships both if they exist in the checkout at build time — a local database of real rows and any local secrets file would be baked into a layer, and a `shop.db` baked at `Dockerfile:5` would be shadowed by the write path at runtime but remains readable in the image history. The same instruction also ships `tests/`, which is harmless here and would matter for a smaller or hardened image.

#### Security Scanning Requirements

No scanning, signing, provenance or SBOM step exists in the repository, and no security control is applied at build time. The container-related findings are recorded in full in section 6.4; from an infrastructure standpoint the actionable set is:

| Finding | Location | Infrastructure consequence |
|---|---|---|
| Process runs as `root` | `Dockerfile:1-7` (no `USER`) | A container escape or an application file-write flaw starts from full image-level privilege |
| Base image unpinned | `Dockerfile:1` | A silent interpreter change between builds, with no digest to diff |
| Test tooling in the runtime image | `requirements.txt:1-7` | `pytest` and `httpx` widen the attack surface of the shipped artefact |
| No vulnerability scan | Build process | A known-vulnerable base or wheel layer would reach a runtime undetected |
| No image signing or SBOM | Build process | No way to verify an image came from this tree |
| Secrets not excluded from context | `Dockerfile:5` with no `.dockerignore` | A local `.env` or `shop.db` can be baked into an image layer |

The minimum scanning practice this artefact supports is a pre-push pipeline step that fails on any `CRITICAL` or `HIGH` finding in the base image and the Python distribution set, plus the `.dockerignore`, `USER` and digest-pin changes above; all four are configuration edits to files that already exist, and none requires touching application code.


## 8.4 Orchestration

**Orchestration is not applicable to this system.** The repository defines no orchestration platform, no cluster, no scheduler, no service-discovery mechanism, no load balancer, no autoscaling policy and no resource allocation manifest. Enumerating all 13 tracked files returns no Compose file, no Kubernetes manifest, no Helm chart, no Kustomize overlay, no Nomad job and no Swarm definition, and no `.yml`, `.yaml`, `.toml` or `.ini` file of any kind exists — so there is nothing for an orchestrator to consume.

The reason is architectural, not an omission. A single container (`Dockerfile:1-7`) runs a single uvicorn process (`Dockerfile:7`, no `--workers`) that owns a single SQLite file (`database.py:4`). There is no second component to place, schedule, discover or load-balance, and the state tier actively resists replication.

| Orchestration capability | Present | Nearest artefact | Why it cannot apply here |
|---|---|---|---|
| Cluster and node scheduling | No | None | One container on one host; no node pool exists |
| Service discovery and load balancing | No | None | One replica on one port; nothing to route between |
| Deployment strategy (rolling, blue-green) | No | None | Two replicas would each open their own `shop.db` |
| Auto-scaling | No | None | No metric source exists to trigger a scale event |
| Resource requests and limits | No | None | No manifest in which to declare them |
| Self-healing and restart policy | No | None | A runtime flag, not a repository artefact |

Three concrete constraints explain each row, and they are worth stating because they define the ceiling of any attempt to add orchestration:

- **Horizontal scaling splits the data.** Each replica would resolve `./shop.db` against its own writable layer and create its own file at import (`app.py:11`), so two replicas serve two disjoint shops. The failure is silent: both answer `GET /products` successfully with different catalogues.
- **Sharing the file does not fix it.** Pointing replicas at one mounted `shop.db` moves the system into SQLite's single-writer regime with `journal_mode=delete` and no `synchronous` override; a contending writer waits the 5-second busy timeout and then raises `database is locked`, surfacing as an unhandled `500`. The engine's file-backed pool (5 connections plus 10 overflow, 30-second checkout) multiplies that contention per replica.
- **There is no scaling signal.** `GET /health` returns a constant and touches no dependency (`app.py:20-22`), no metric is emitted, and the access log carries no duration. An autoscaler would have nothing to scale on, and a readiness probe would have nothing to report.

#### Resource Allocation Policies

No request, limit, quota or priority is declared anywhere. The effective bounds are structural constants inside the code and the runtime, and they are what an operator must reason about instead of a manifest:

| Bound | Value | Where it is fixed |
|---|---|---|
| Worker processes per container | 1 | `Dockerfile:7` — no `--workers` flag |
| Concurrent in-flight requests | ~40 (anyio worker-thread limiter, used by the eight synchronous handlers) | `app.py:16-64` |
| Concurrent database connections | 15 (pool 5 + overflow 10), 30-second checkout timeout | `database.py:4` |
| Write concurrency | 1 writer; a contender waits 5 seconds then fails | `database.py:4`, SQLite default busy timeout |
| Credential throughput | ~51 operations per second per core at ~20 ms each | `security.py:5` |

The practical minimum is therefore an explicit container memory limit sized to the measured 77 MB resident footprint with headroom — 512 MiB is comfortable — and a restart-on-failure policy supplied by the container runtime. Both are runtime flags; neither can be expressed in the repository as it stands, and neither makes the system orchestratable. Any orchestration adoption would have to begin with replacing the persistence tier, which is a design change recorded in section 5.3 and not an infrastructure setting.


## 8.5 CI/CD Pipeline

**No CI/CD pipeline exists.** The repository contains no pipeline definition, no build script, no automation of any kind: a search of all 13 tracked files for `github/workflows`, `gitlab-ci`, `jenkins`, `circleci`, `azure-pipelines`, `pipeline`, `artifact` and `registry` returns only two incidental hits — the word "workflow" in a README feature bullet (`README.md:12`) and in a test name (`tests/test_e2e.py:7`). There is no `.github/` directory, no YAML file, no `Makefile` and no shell script, and `.git/hooks` contains only the untracked sample hooks.

Everything a pipeline would do is done by hand, following `README.md:14-28`: create a virtual environment, `pip install -r requirements.txt`, run `pytest -v`, and start `uvicorn app:app --reload` or build the image from `Dockerfile`. The three commits in the repository history were delivered that way, and the head commit — `5b2157e`, titled "Resolve README merge conflict" — left conflict markers in `README.md` at lines 1, 37 and 39, which is direct evidence that no automated check runs on a merge.

### 8.5.1 Build Pipeline

#### Source Control Triggers

There are no triggers. No event — push, pull request, tag, schedule or manual dispatch — starts any automated job, because no job is defined.

| Trigger type | Configured | What actually happens |
|---|---|---|
| Push to any branch | No | Nothing; the commit is stored and that is the end of the process |
| Pull request / merge gate | No | Nothing; `HEAD` carries unresolved conflict markers |
| Tag or release | No | No tag exists; no release is cut |
| Scheduled build | No | No schedule definition and no build to schedule |
| Manual dispatch | No | Equivalent action is a developer running `pip install`, `pytest` and `docker build` locally |

Version control itself is present and functional: 13 tracked files, three commits, branches `0112_01`, `main`, `origin/0112_01`, `origin/2411_01` and `origin/main`, with a clean working tree at `0112_01`. The gap is that nothing watches it.

#### Build Environment Requirements

| Requirement | Value | Source |
|---|---|---|
| Interpreter | CPython 3.12 in the image; `README.md:15` states "Python 3.10+" for local runs | `Dockerfile:1`, `README.md:15` |
| Package installer | `pip`, resolving 30 distributions (15 MB of wheels) | `requirements.txt:1-7` |
| Native toolchain | Not required — zero source distributions in the resolved set | `Dockerfile:4`, measured download |
| Container builder | Any OCI-compatible builder; no platform is named | `Dockerfile:1` |
| Network egress | Docker Hub for the base image, PyPI for wheels | `Dockerfile:1-4` |
| Test runner dependencies | `pytest` and `httpx`, present in the same file as runtime pins | `requirements.txt:6-7` |

The version discrepancy is worth flagging for any pipeline: a job pinned to Python 3.10 or 3.11 would install and run, but the only environment the project actually verifies is the 3.12 interpreter inside the image, so the pipeline interpreter should be 3.12 to match the artefact rather than the README's floor.

#### Dependency Management

Dependencies are managed by one flat, fully pinned requirements file with no separation between runtime and development sets.

| Property | State | Consequence |
|---|---|---|
| Direct pins | 7 entries, all `==` exact | Direct versions are reproducible |
| Transitive pins | Absent; `uvicorn[standard]` and `pydantic[email]` resolve extras at install time into 23 further distributions | Two builds of one commit can differ in `uvloop`, `httptools`, `starlette`, `anyio`, `email-validator` and others |
| Integrity verification | No hashes, no `--require-hashes` | A re-published or tampered artefact at the same version installs undetected |
| Runtime / dev split | None — `pytest==8.3.4` and `httpx==0.28.1` ship in the runtime image | Runtime image carries test tooling; measured cost ~6 MB |
| Lockfile or resolver output | None | No frozen set exists to diff between builds |

#### Artifact Generation and Storage

No artefact is produced by automation and none is stored. The only build output is an image produced locally by `docker build`, and the repository names no registry, tag or push target, so the artefact's lifetime is the builder's local image store.

| Artefact | Produced | Stored | Identifiable |
|---|---|---|---|
| Container image | Only by a manual `docker build` | Local image store only | By git commit, if the builder records it |
| Python distribution (wheel or sdist) | No | — | No packaging metadata exists (`pyproject.toml`, `setup.py`) |
| SBOM / provenance attestation | No | — | — |
| Release archive | No | — | — |

#### Quality Gates

No gate is enforced. The table records each gate a pipeline for this project would normally carry, what the repository offers to satisfy it, and the result of exercising it here.

| Candidate gate | What exists | Observed result | Verdict |
|---|---|---|---|
| Automated test suite | `tests/test_api.py` (2 tests), `tests/test_e2e.py` (1 test) | `python -m pytest -v` → **3 passed in 0.41 s**; the README-documented `pytest -v` → **2 collection errors** (`ModuleNotFoundError: No module named 'app'`) | Green only with `python -m pytest`; red as documented |
| Merge-conflict marker check | Nothing | `README.md` carries `<<<<<<< HEAD`, `=======`, `>>>>>>> origin/main` at lines 1, 37, 39 at `HEAD` | Would fail on the current commit |
| Lint / format / type check | Nothing pinned — no `ruff`, `flake8`, `black`, `isort` or `mypy` | Not runnable without adding tooling | Absent |
| Coverage threshold | No coverage tool; section 6.6 measured 96 % overall (94.5 % of application code) as a one-off | Not enforced by anything in the tree | Absent |
| Dependency vulnerability scan | Nothing | No scanner pinned, no `pip-audit`, no Dependabot config | Absent |
| Container image scan / signing | Nothing | No scan step, no signer, no SBOM | Absent |
| Secret scanning | Nothing | `.gitignore:6` excludes `.env`, but no scanner and no `.dockerignore` | Absent |

Two of those results deserve a pipeline designer's attention. First, the documented command is the broken one: the console-script `pytest` puts `tests/` on `sys.path` rather than the repository root, so both modules fail to import `app`, while `python -m pytest` prepends the working directory and passes. A pipeline must therefore use `python -m pytest`, or add a root `conftest.py` or a `pythonpath` setting, before the test gate can be trusted. Second, the test suite writes to the real `./shop.db` — running it three times leaves 1, 2 and then 3 rows in `users`, `products` and `orders` — so a repeatable gate needs either a fresh working directory per run or a database override the application cannot currently accept.

### 8.5.2 Deployment Pipeline

#### Deployment Strategy

There is no strategy and no automation: a deployment is a manual `docker build` followed by stopping the old container and starting a new one. In the standard vocabulary this is a **recreate** deployment, and for this system it is unavoidably destructive, because the state lives in the container being replaced.

| Strategy | Supported | Reason |
|---|---|---|
| Recreate (stop then start) | Implicitly, by hand | The only option; `shop.db` in the writable layer is lost with the container |
| Rolling update | No | Two containers would each create and own a separate `shop.db` (`database.py:4`, `app.py:11`) |
| Blue-green | No | No second environment, no router and no shared state tier to switch over |
| Canary | No | No traffic split, no metric to compare against and no config surface to differ between variants |

#### Environment Promotion Workflow

There is nothing to promote through. One implicit environment exists (8.1.2), the same code and database path are used everywhere, and the only stage distinction available is a developer's working tree versus a container.

| Stage transition | Mechanism today | Automated gate | Approval |
|---|---|---|---|
| Commit → test | `python -m pytest` on the developer's machine | None | None |
| Test → image | `docker build` by hand | None | None |
| Image → running instance | `docker run` or `docker stop`/`docker start` | None | None |
| Running → previous version | Rebuild from an earlier commit | None | None |

#### Rollback Procedures

Rollback is limited to the code path. Because no image is tagged or stored, returning to a previous release means rebuilding from an earlier commit; because no migration mechanism exists, the data path cannot be rolled back at all.

| Rollback target | Feasible | Procedure | Limitation |
|---|---|---|---|
| Application code | Yes | Check out the prior commit and `docker build` again | Requires the commit to be identifiable and the build reproducible; base image tag is mutable |
| Container image | No | — | No registry, no tag, no prior image retained |
| Database schema | No | — | No migration tool; `Base.metadata.create_all` at `app.py:11` creates missing tables and never alters existing ones |
| Data | Only from an external copy | Replace `/app/shop.db` with a backup taken outside the repository | No backup mechanism exists (8.1.2), and `shop.db` is gitignored (`.gitignore:5`) |

The practical consequence: a bad deploy that changes the schema cannot be undone by redeploying the previous image, because the previous code will run against the new table shape and `create_all` will not repair it. Schema-compatible changes are the only safely revertible ones.

#### Post-Deployment Validation

No validation step exists. The checks available to a human doing it by hand are these, and they differ sharply in strength:

| Check | Command | What it proves |
|---|---|---|
| Liveness | `GET /health`, expecting `200` with body `{"status":"ok"}` | The process bound and can dispatch; the contract is pinned by `tests/test_api.py:6-7` |
| Dependency reachability | `GET /products`, expecting `200` and a JSON array | The session opened and a query ran — the only endpoint whose success implies the database is usable |
| Contract surface | `GET /openapi.json`, expecting the eight documented paths | Routing registered as expected |
| Behavioural smoke test | `python -m pytest -v` against the deployed commit | Registration, login, product creation, order creation and retrieval all work |

Two operational details decide whether a probe works at all. The probe must use `GET`, not `HEAD`: `HEAD /health` returns `405 Method Not Allowed` with an `allow: GET` header, so a naive `curl -I` healthcheck reports failure on a healthy process. And a `200` from `/health` means only that the interpreter is answering — the handler touches neither the database nor a template (`app.py:20-22`) — which is why `GET /products` is the check that catches a data-tier fault.

#### Release Management Process

No release process exists: no version tags, no changelog, no release notes, no packaged artefact and no branch or approval policy. `app.py:12` carries `version="1.0.0"`, which is published only as OpenAPI metadata at `/openapi.json` and is never incremented by anything; it is a documentation string, not a release marker.

| Release control | Present | Nearest equivalent |
|---|---|---|
| Semantic version tag | No | `version="1.0.0"` in `app.py:12`, surfaced at `/openapi.json` only |
| Changelog or release notes | No | Commit messages on three commits |
| Artefact publication | No | A local image, if one was built |
| Branch policy or code owners | No | No `CODEOWNERS`, no protection evidence; a conflict-marked merge reached `HEAD` |
| Deployment record | No | Container logs on `stdout`/`stderr`, uncollected (8.6) |

The smallest release process the repository can support without code changes is: tag the commit, build the image with the commit SHA as both tag and label, run `python -m pytest -v` in a clean working directory, capture `GET /openapi.json` alongside the image reference as the API contract for that release, copy `shop.db` aside before replacing a running container, and record the whole sequence outside the repository — because nothing inside it records a release.


## 8.6 Infrastructure Monitoring

The repository contains **no infrastructure monitoring** of any kind: no metrics agent, no log collector, no `HEALTHCHECK` directive, no resource probe, no cost attribution and no audit trail. What exists is the pair of streams uvicorn opens by default and one constant-body liveness route — the same surface analysed in detail in section 6.5, which owns the application-observability view. This sub-section covers the infrastructure layer only: what an operator running the container can see, and what is missing around it.

The deployable facts that constrain everything below:

- `Dockerfile:1-7` declares no `HEALTHCHECK`, no log driver and no volume, so the container runtime knows only whether PID 1 is alive.
- uvicorn's default logging configuration is used unchanged, because `Dockerfile:7` passes only `--host` and `--port`. Access lines go to `stdout` as `<level> <client_addr> - "<request_line>" <status_code>` — no timestamp and no duration — and startup, shutdown and tracebacks go to `stderr`, all at `INFO`.
- No metric, trace or APM library appears in `requirements.txt:1-7`, and no application code initialises a logger: `logging`, `logger` and `print(` return zero matches across the tree.
- No environment variable is read by any module, so a collector, exporter or log-level change cannot be injected at deploy time.

| Capability | Present in repository | Nearest visible signal | Where the gap is recorded |
|---|---|---|---|
| Process liveness | Endpoint only | `GET /health` → constant `{"status":"ok"}` | `app.py:20-22`; no `HEALTHCHECK` in `Dockerfile` |
| Resource consumption | No | Host tooling only (`docker stats`, `ps`) | Nothing in the tree |
| Request metrics | Partial | uvicorn access lines on `stdout` | No duration, no timestamp |
| Error visibility | Partial | Tracebacks on `stderr` | Uncollected, unrotated, unstamped |
| Cost attribution | No | None | Single unattributed container |
| Security telemetry | No | `401` / `409` counts derivable from access lines | No audit log; section 6.4 |
| Audit records | No | None | No timestamp column, no log call |

#### Resource Monitoring Approach

**As-is: nothing collects CPU, memory, disk or network data for this container.** The only reliable figures are the measured footprints recorded in 8.1.1 — 75.3 MB resident at idle, 76.9 MB after 120 requests, 5–6 threads, a 32 KB growing `shop.db` — and they are point-in-time measurements, not a series.

**Practice available today.** Poll the container with host tooling on a fixed interval and watch four numbers:

| Resource | What to watch | Threshold worth alerting on | Why that threshold |
|---|---|---|---|
| Memory (RSS) | Container working set | Above ~400 MB against a 512 MiB limit | Baseline is 77 MB; sustained growth means leaked sessions or unbounded result sets |
| Disk | Writable-layer size and `shop.db` file size | Above ~70 % of the layer allowance | `shop.db` grows forever and is the only unbounded writer |
| CPU | Container CPU share | Sustained above ~80 % of the allotted vCPU | Hashing costs ~20 ms per credential operation on the single worker; saturation appears as latency, not errors |
| Threads / connections | Process thread count | Not directly visible; infer from latency and `5xx` | The structural ceilings are 40 worker threads and 15 pooled connections |

None of these can be derived from inside the application. They must come from the container runtime or the host — which is also why the absence of a `HEALTHCHECK` matters: without it the runtime has no health state to display next to the resource figures.

#### Performance Metrics Collection

**As-is: the system produces no latency or throughput metric.** No handler is timed, no middleware is registered on the app object (`app.py:12-14`), and the access line carries no duration field, so response time is unmeasurable from the artefact as shipped. Throughput is derivable only by counting access lines, which requires an external collector to add the timestamps the format omits.

| Metric | Derivable today | Basis |
|---|---|---|
| Request volume by path and status | Yes, by counting access lines | uvicorn access format |
| Server-error ratio | Yes, counting `5xx` lines | `app.py:24-64` unhandled error paths |
| Response latency, percentiles | No | No duration exists in the format or the code |
| Concurrent requests | No | Bounded structurally at ~40 threads; not observable |
| Credential throughput ceiling | Yes, as a constant | ~51 operations/second/core at ~20 ms per hash (`security.py:5`) |
| Database lock waits | Indirectly, as `500`s | 5-second busy timeout then `database is locked` (`database.py:4`) |

The measured constants are the only quantitative capacity facts available, and they belong in any capacity discussion: 77 MB resident, ~20 ms per credential operation, 15 pooled connections, one writer, one worker.

#### Cost Monitoring and Optimisation

**As-is: no cost monitoring exists**, because no resource is provisioned by the repository — there is no cloud account reference, no tagging, no budget, no billing export and no quota. At one container per deployment the total is a single line item: the estimates in 8.1.1 put hosting at roughly $5–$9 per month at list price.

**Practice available today.** Attribute cost by tagging the single resource with the commit SHA the image was built from, and hold one budget alert on the whole account. There is nothing finer to attribute, because the deployment has no second resource, no autoscaling and no per-tenant separation.

The three optimisation levers that would matter, in order of size, are all configuration edits to existing files:

| Lever | Change | Estimated effect |
|---|---|---|
| Exclude the test toolset from the runtime image | Split `requirements.txt` or add a build stage | ~6 MB of ~89 MB installed payload (measured) |
| Add `.dockerignore` | Exclude `.git`, `__pycache__`, `.pytest_cache`, `tests/` from `COPY . .` | ~264 KB of a 404 KB context plus cache directories; negligible cost, real hygiene benefit |
| Pin the base image by digest | Replace the moving `3.12-slim` tag | No cost change; removes silent interpreter drift between builds |

Compute optimisation beyond these is not available: the process spends its CPU in PBKDF2 (`security.py:5`), whose cost is a deliberate security parameter, and memory is dominated by interpreter and library footprint rather than by workload.

#### Security Monitoring

**As-is: no security telemetry, no audit log and no scan result.** The container runs as `root` (`Dockerfile:1-7` has no `USER`), no image or dependency scan runs at build time, no authentication event is recorded anywhere, and the only trace of a refused request is a status code on an access line. Section 6.4 owns the security analysis; the infrastructure-side signals an operator can actually watch are narrow:

| Signal | Source | What it can indicate | Blind spot |
|---|---|---|---|
| `401` volume on `/login` | Access lines, per client address | Credential guessing; nothing throttles it | No account lockout, no per-user view |
| `409` volume on `/users` | Access lines | Email enumeration via the duplicate-registration path | Address-level only |
| `5xx` bursts | Access lines plus `stderr` tracebacks | Lock contention or the duplicate-insert race | Not attributable to a user |
| Unexpected container restart | Runtime event log, outside the repository | Crash loop, OOM kill | No `HEALTHCHECK`, so no health-state history |
| Writable-layer change | Host filesystem inspection | Tampering with `/app` — the process runs as root and can overwrite its own code | No file-integrity monitoring exists |

#### Compliance Auditing

**As-is: no audit trail exists and none can be produced.** The application writes no log line of its own, no table carries a timestamp (`models.py:4-24`), no request carries an identity after login (`app.py:32-37` returns no token), and no log retention, rotation or archival policy exists — the streams live only as long as the container does. An auditor asking who changed which record, and when, cannot be answered from the system at all.

| Audit question | Answerable | Why not |
|---|---|---|
| Which record changed, and when | No | No audit table, no timestamp column, no change log |
| Who made the change | No | No authenticated session or token survives a login |
| Who accessed which data | No | Access lines carry a client address and a status code only |
| Were logs retained for a defined period | No | No sink, no rotation, no retention setting |
| Was the image built from reviewed code | No | No signing, no provenance, no SBOM, no tag |

Any deployment that would need to answer those questions requires a logging and retention layer that the repository does not contain, and section 6.4 records the same conclusion from the control side.

#### Minimum Monitoring Checklist

The complete practice an operator can carry out with what exists, with no code change:

| Check | Method | Suggested cadence | What it cannot reveal |
|---|---|---|---|
| Container up and serving | External `GET /health`, assert `200` and `{"status":"ok"}` (must be `GET`; `HEAD` returns `405`) | Every 1 minute | Any database fault |
| Data tier usable | External `GET /products`, assert `200` and a JSON array | Every 5 minutes or before use | Whether writes succeed |
| Request volume and error ratio | Read `stdout` access lines; count by path and status | Daily, or continuously if a collector is attached | Latency, per-user behaviour |
| Failures with cause | Read `stderr` for tracebacks and startup or shutdown lines | After every restart and on any `5xx` rise | Which caller triggered it |
| Resource footprint | `docker stats` or host `ps` on the container | Daily | Historical trend (nothing is stored) |
| State durability | Confirm a copy of `shop.db` exists outside the container | Before every replacement | Row-level integrity |
| Image provenance | Confirm the running image corresponds to a known commit | Every deployment | Whether the build was reproducible |


## 8.7 Required Diagrams

The four required diagram classes are drawn below from the artefacts that exist. Each marks what is present with a solid edge and what the repository does not contain with a dashed edge or an explicitly labelled absence, so the diagrams double as the gap inventory for sections 8.1 to 8.6.

#### Diagram 8-1 — Infrastructure Architecture (as built)

```mermaid
flowchart TB
    subgraph Manual["Build time - performed by hand, no pipeline"]
        GitSrc["Git checkout<br/>13 tracked files"]
        BaseImage["python:3.12-slim from Docker Hub<br/>41.3 MB compressed"]
        Wheels["PyPI wheels<br/>30 distributions, 15 MB"]
        Image["Single-stage OCI image<br/>1 process, port 8000"]
    end

    subgraph Runtime["Single host - container runtime"]
        subgraph Container["One container - no volume, no healthcheck, no log driver"]
            Proc["uvicorn, 1 worker<br/>bound to 0.0.0.0:8000"]
            Router["FastAPI router<br/>8 routes, app.py 16-64"]
            DbFile[("shop.db<br/>container writable layer")]
            Out["stdout access lines<br/>no timestamp, no duration"]
            Err["stderr tracebacks<br/>startup and shutdown"]
        end
        HostTools["Host tooling<br/>ps, docker stats"]
    end

    subgraph External["Outside the container"]
        Clients["Clients<br/>browser page, curl, HTTP clients"]
        Cdn["Doc-page assets<br/>jsDelivr and Google Fonts"]
        Ops["Operator<br/>manual log and file checks"]
    end

    GitSrc --> Image
    BaseImage --> Image
    Wheels --> Image
    Image -->|"docker run"| Proc
    Clients -->|"HTTP GET and POST"| Proc
    Proc --> Router
    Router --> DbFile
    Router --> Out
    Router --> Err
    Clients -.->|"browser fetches the assets"| Cdn
    Out --> Ops
    Err --> Ops
    DbFile -->|"manual copy, no backup job"| Ops
    HostTools --> Ops
```

Everything inside `Container` is declared by `Dockerfile:1-7`, `app.py:12-14` and `database.py:4`. There is no second tier: no database server, no cache, no proxy and no collector.

#### Diagram 8-2 — Deployment Workflow (manual, as built)

```mermaid
flowchart TD
    Dev["Developer edits source"] --> Local["python -m venv and pip install<br/>README lines 14-22"]
    Local --> Tests{"python -m pytest -v"}
    Tests -->|"3 passed in 0.41 s"| Build["docker build<br/>no tag, no registry push"]
    Tests -->|"2 collection errors<br/>documented pytest -v"| Fix["Run python -m pytest<br/>or add root conftest.py"]
    Fix --> Tests
    Build --> Stop["docker stop the previous container<br/>shop.db is destroyed with it"]
    Stop --> Run["docker run -p 8000:8000"]
    Run --> Liveness{"GET /health returns 200<br/>and the expected body?"}
    Liveness -->|"no"| Diag["Read stderr traceback<br/>import-time create_all or missing static dir"]
    Liveness -->|"yes"| Dependency{"GET /products returns 200<br/>and a JSON array?"}
    Dependency -->|"yes"| Served["Serving traffic"]
    Dependency -->|"no"| DiagDb["Inspect shop.db existence,<br/>writability and lock waiters"]
    Diag --> Rollback["Rebuild the previous commit<br/>schema changes cannot be reverted"]
    DiagDb --> Rollback
```

The two probe steps are the only validation the system supports, and their order matters: `/health` proves the process bound, `/products` proves the database is usable (8.5.2).

#### Diagram 8-3 — Environment Promotion Flow (single environment, absent stages)

```mermaid
flowchart LR
    subgraph Realised["What exists today"]
        Wt["Developer working tree<br/>uvicorn app:app --reload"]
        Suite["Test run against the same shop.db<br/>python -m pytest -v"]
        Img["Manual docker build<br/>untagged image"]
        Rt["Running container<br/>the one implicit environment"]
    end

    subgraph Absent["Not present anywhere in the repository"]
        Gate["CI gate and artefact store"]
        Staging["Staging environment"]
        Prod["Production environment"]
        Record["Approval and release record"]
    end

    Wt --> Suite
    Suite --> Img
    Img --> Rt
    Suite -.-> Gate
    Gate -.-> Staging
    Staging -.-> Prod
    Prod -.-> Record
```

The solid path is the whole of the promotion workflow: three manual steps with no gate and no artefact identity (8.1.2, 8.5.2).

#### Diagram 8-4 — Network Architecture

```mermaid
flowchart LR
    subgraph Ingress["Ingress path - plain HTTP, no proxy, no TLS, no authentication"]
        Client["Client<br/>browser, curl, Swagger UI"]
        Mapping["Host port mapping<br/>8000/tcp"]
    end

    subgraph ProcessNet["One container, its own network namespace"]
        Bind["uvicorn bound to 0.0.0.0:8000<br/>Dockerfile line 7"]
        Routes["Eight application routes<br/>app.py 16-64"]
        Assets["/static mount<br/>static/app.js"]
        DocRoutes["/docs, /redoc, /openapi.json<br/>framework-generated routes"]
        DbFile[("shop.db<br/>local file, no listener")]
    end

    subgraph BrowserFetches["Browser-side fetches, not server egress"]
        Cdn["jsDelivr and Google Fonts<br/>only for the doc pages"]
    end

    subgraph BuildNet["Build-time egress only"]
        ImageBuild["Image build<br/>no runtime egress at all"]
        Hub["Docker Hub<br/>base image pull"]
        Pypi["PyPI<br/>wheel download"]
    end

    Client -->|"HTTP GET and POST"| Mapping
    Mapping -->|"TCP 8000"| Bind
    Bind --> Routes
    Bind --> Assets
    Bind --> DocRoutes
    Routes --> DbFile
    Client -.->|"direct CDN fetch"| Cdn
    Hub --> ImageBuild
    Pypi --> ImageBuild
```

One listening socket on one port. The application makes no outbound connection — a search of all application Python code for `requests`, `httpx`, `urllib`, `aiohttp` and `socket` returns zero matches — so the container needs no egress at runtime, only at build time for the base image and wheels. The CDN dependency lives in the client's network path, not the container's.

#### Diagram Coverage

| Diagram | Required class | What it establishes |
|---|---|---|
| 8-1 | Infrastructure architecture | The complete deployment: one manually built image, one container, one file database, two output streams, and no second tier |
| 8-2 | Deployment workflow | The five manual steps from edit to serving traffic, both probe points, and the fact that replacement destroys `shop.db` |
| 8-3 | Environment promotion flow | The single implicit environment and the four absent stages — CI gate, staging, production, release record |
| 8-4 | Network architecture | A single inbound port with no proxy, TLS or authentication; no runtime egress; CDN fetches made by the browser |

No cluster-topology diagram is drawn, because no cluster exists (8.4); no pipeline-stage diagram is drawn, because no pipeline exists (8.5); and no load-balancer or autoscaling view is drawn, because a second replica would own a second `shop.db` (8.4).


## 8.8 References

- `Dockerfile` — the single deployment artefact: `python:3.12-slim` base (line 1), `WORKDIR /app` (line 2), requirements-first install with `--no-cache-dir` (lines 3-4), `COPY . .` with no `.dockerignore` (line 5), `EXPOSE 8000` (line 6), and the one-process `CMD` that fixes host, port and worker count (line 7). Establishes the absent `USER`, `HEALTHCHECK`, `VOLUME`, `LABEL` and multi-stage build.
- `requirements.txt` — the seven exact pins (lines 1-7) that define the runtime payload, the `uvicorn[standard]` and `pydantic[email]` extras whose transitives are unpinned, the absence of any metrics, logging or cloud SDK, and the fact that `pytest` and `httpx` ship in the runtime image.
- `app.py` — the entry point: import-time `Base.metadata.create_all` that recreates the schema on every start (line 11), the app object whose `version="1.0.0"` is documentation metadata only (line 12), the `/static` mount and Jinja2 template directory that must resolve at import (lines 13-14), the constant-body `GET /health` (lines 20-22), and the eight routes whose behaviour the post-deployment probes exercise (lines 16-64).
- `database.py` — the `sqlite:///./shop.db` engine with `check_same_thread=False` (line 4), which fixes the state location inside the container writable layer, the single-writer regime, the 5-second busy timeout and the 15-connection pool ceiling; the session factory (line 5) and `get_db` generator (lines 8-13).
- `models.py` — the three tables and every column (lines 4-24), establishing that no timestamp, status or audit column exists and that `shop.db` grows without bound as rows are added.
- `security.py` — PBKDF2-HMAC-SHA256 with a 16-byte salt and 120,000 iterations (lines 3-6), the basis for the ~20 ms per credential operation and the ~51 operations/second/core capacity figure used in sizing and cost reasoning.
- `README.md` — the demo-fixture purpose and "not production-ready commerce software" boundary (line 4), the documented local run path and Python 3.10+ floor (lines 14-23), the `pytest -v` test command (lines 25-28) that fails collection, the prohibition on real customer data (line 36), and the unresolved merge-conflict markers at lines 1, 37 and 39 that prove no merge gate runs.
- `.gitignore` — exclusions for `__pycache__/`, `*.py[cod]`, `.pytest_cache/`, `.venv/`, `shop.db` (line 5) and `.env` (line 6); establishes that state and secrets are unversioned but that no `.dockerignore` extends the same rule to the image build.
- `tests/test_api.py` — the two contract tests: the health payload assertion that pins `{"status": "ok"}` (lines 6-7) and the `422` validation assertion (lines 9-11); together they define the only automated quality gate available.
- `tests/test_e2e.py` — the single end-to-end workflow test (lines 7-19) used as the pre-release behavioural gate, and the reason a test run writes rows into the production `./shop.db`.
- `static/` — the mounted asset directory (`app.py:13`) containing `static/app.js`, the browser-side file the network diagram treats as a static route.
- `templates/` — the Jinja2 template directory (`app.py:14`) whose resolution failure at import prevents the process from binding.
- `tests/` — the pytest folder: two modules, no `conftest.py`, no fixtures, no database isolation, which is why the documented test command and the per-run state growth matter to a pipeline.
- [web] Docker Hub registry metadata for the `library/python:3.12-slim` tag (https://hub.docker.com/v2/repositories/library/python/tags/3.12-slim) — confirmed the 41.3 MB `linux/amd64` compressed size, the multi-arch OCI index digest `sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016`, the `amd64` digest `sha256:4a68d3169325c47e1bafbb86425220f03fbdff6f079a419e8d39407183288217`, the `arm64` digest `sha256:d85015f061f0c189e6cc615135bf107d344b9eedcfaaf9d13c45aca0377c6a35`, the published platform list, and the tag's last republication on 2026-11-28.
- [web] AWS Fargate pricing (https://aws.amazon.com/fargate/pricing) and Amazon ECS task CPU and memory reference (https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-cpu-memory-error.html) — the $0.04048/vCPU-hour and $0.004445/GB-hour x86 rates and the smallest valid task size of 0.25 vCPU with 512 MiB used in the 8.1.1 cost estimate.
- [web] Amazon EC2 On-Demand pricing for US East (N. Virginia) Linux (https://aws.amazon.com/ec2/pricing/on-demand) — the `t4g.micro` and `t4g.small` hourly rates behind the EC2 row of the cost table.
- [web] Amazon Lightsail pricing (https://aws.amazon.com/lightsail/pricing) and Lightsail container services documentation (https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-container-services.html) — the $5.00 Nano instance bundle and the $7.00 per-node container plan.
- [web] GitHub Actions billing and usage (https://docs.github.com/en/billing/concepts/product-billing/github-actions) and Actions minute multipliers (https://docs.github.com/en/billing/reference/actions-minute-multipliers) — the $0.006 per-minute Linux rate and the included allowance structure that a pipeline for this repository would consume.
- [web] Docker Hub usage and pull limits (https://docs.docker.com/docker-hub/usage, https://docs.docker.com/docker-hub/usage/pulls) — the 100 pulls per 6 hours unauthenticated limit that constrains build reliability from a shared egress.


# 9. Appendices

## 9.1 Additional Technical Information

This appendix gathers the reference material that belongs to no single earlier section: the file-level inventory of the repository, the register of every literal the code hard-codes, the complete catalogue of strings the system emits, the derived and measured values that sections 6 and 7 cite in passing, and the documentation defects that qualify the README. Each row names the file and line it comes from, so no entry has to be taken on trust.

### 9.1.1 File and Artifact Manifest

Thirteen tracked files, 8,925 bytes and 233 lines in total. The repository is small enough to read end to end, which is why no earlier section relies on a generated index.

| File | Bytes | Lines | Responsibility |
|---|---|---|---|
| `.gitignore` | 58 | 6 | Ignore rules for bytecode, pytest cache, virtualenv, the database file and `.env` |
| `Dockerfile` | 197 | 7 | Single-stage image: `python:3.12-slim`, manifest install, `EXPOSE 8000`, one-worker uvicorn `CMD` |
| `README.md` | 1,272 | 39 | Purpose, feature list, run and test commands, suggested scan scope; carries merge-conflict markers at lines 1, 37 and 39 |
| `app.py` | 2,856 | 64 | App object, `/static` mount, Jinja2 binding, import-time `create_all`, all eight handlers |
| `database.py` | 384 | 13 | Engine on `sqlite:///./shop.db`, session factory, `Base`, `get_db` dependency |
| `models.py` | 960 | 24 | Three declarative tables with keys, indexes and declared foreign keys |
| `requirements.txt` | 129 | 7 | Seven packages, each pinned with `==` |
| `schemas.py` | 450 | 16 | The three Pydantic request models and every domain rule |
| `security.py` | 538 | 14 | PBKDF2 hashing and constant-time verification, standard library only |
| `static/app.js` | 447 | 9 | Click handler that fetches `/products` and prints the JSON |
| `templates/index.html` | 391 | 4 | The only HTML page: heading, button `#load`, output `#output` |
| `tests/test_api.py` | 326 | 11 | `GET /health` body assertion and the `422` validation assertion |
| `tests/test_e2e.py` | 917 | 19 | Register → login → product → order → retrieve, asserting a total of 99.98 |

The application's own imports are `fastapi`, `sqlalchemy`, `pydantic` and standard-library modules; `jinja2` is required by `fastapi.templating`, `httpx` by the in-process `TestClient`, and `uvicorn` and `pytest` by the server and the runner. All seven pins are exact, but two carry extras — `uvicorn[standard]` and `pydantic[email]` — whose transitive dependencies resolve at install time, so the pinned set is not the full resolved closure (section 3.3.4).

**Untracked artifacts.** Nothing below is versioned; each appears the moment the code runs.

| Artifact | Produced by | Content observed | Disposition |
|---|---|---|---|
| `.pytest_cache/` | pytest's cache provider | Six files, including `v/cache/nodeids` and `v/cache/lastfailed` | Ignored by rule 3 below |
| `__pycache__/` | CPython 3.12 bytecode compilation on import | Five `.pyc` files, one per root module | Ignored by rules 1 and 2 |
| `tests/__pycache__/` | pytest collection | Compiled test modules recorded under both `pytest-8.3.4` and `pytest-9.2.0` tags | Ignored by rules 1 and 2 |
| `shop.db` | `Base.metadata.create_all` at import of `app.py` (line 11) | Absent in a clean checkout; created on first import, including during test collection | Ignored by rule 5 |

| # | Pattern in `.gitignore` | Excludes |
|---|---|---|
| 1 | `__pycache__/` | Bytecode directories at any depth |
| 2 | `*.py[cod]` | Compiled module files |
| 3 | `.pytest_cache/` | pytest's cache directory |
| 4 | `.venv/` | The virtualenv created by the documented setup |
| 5 | `shop.db` | The SQLite file — the only state the system produces |
| 6 | `.env` | An environment file that no code reads (section 3.6.6) |

There is no `.dockerignore`, so the image's `COPY . .` (`Dockerfile`, line 5) can carry every artifact above into the build (section 3.6.3).

### 9.1.2 Hard-Coded Literal Register

Every operational value in the system is a literal in source; the tree contains no settings module, configuration file, `os.environ` or `getenv` call. The register below is the complete set of values that a redeployment, a test harness or a schema migration would have to change.

| Literal | Value | Location | Consumer |
|---|---|---|---|
| Engine URL | `sqlite:///./shop.db`, relative path | `database.py`, line 4 | Fixes the database beside the process working directory |
| Thread check | `connect_args={"check_same_thread": False}` | `database.py`, line 4 | Lets any uvicorn worker thread reuse a pooled connection |
| Session flags | `autocommit=False`, `autoflush=False` | `database.py`, line 5 | Forces explicit `db.commit()`; nothing flushes implicitly |
| Salt length | `os.urandom(16)` — 16 bytes | `security.py`, line 4 | Fresh salt per password, stored inline in the hash |
| KDF algorithm | `"sha256"` | `security.py`, lines 5, 11 | Digest derivation and re-derivation during verification |
| KDF iterations | `120_000` | `security.py`, lines 5, 11 | Cost of every registration and login (section 6.1.4) |
| Hash separator | `"$"` | `security.py`, lines 6, 10 | Defines `salt_hex$digest_hex` and the split point on verify |
| Title and version | `"Shop Demo API"`, `"1.0.0"` | `app.py`, line 12 | The OpenAPI document and `/docs` |
| Static mount | `directory="static"`, `/static`, name `"static"` | `app.py`, line 13 | Serves `static/app.js` to the page |
| Template binding | `directory="templates"`, file `"index.html"` | `app.py`, lines 14, 18 | Resolves the single page for `GET /` |
| Order total | `round(product.price * payload.quantity, 2)` | `app.py`, line 56 | The only arithmetic in the system |
| Table names | `users`, `products`, `orders` | `models.py`, lines 5, 12, 19 | Physical schema inside `shop.db` |
| Foreign-key targets | `users.id`, `products.id` | `models.py`, lines 21-22 | Declared but unenforced (section 6.2.4) |
| Declared widths | `String(80)`, `String(160)`, `String(256)`, `String(120)` | `models.py`, lines 7-9, 14 | Documentation only — SQLite enforces no width |
| User rules | name 2-80, `EmailStr`, password 8-128 | `schemas.py`, lines 4-6 | `UserCreate`, reused unchanged by `POST /login` |
| Product rules | name 2-120, `price > 0`, `stock >= 0` | `schemas.py`, lines 9-11 | `ProductCreate` |
| Order rules | ids typed `int` only, `quantity >= 1` | `schemas.py`, lines 14-16 | `OrderCreate`; no price, total or idempotency field |
| Base image | `python:3.12-slim` | `Dockerfile`, line 1 | Interpreter version in delivery |
| Bind address and port | `0.0.0.0`, `8000` | `Dockerfile`, lines 6-7 | `EXPOSE 8000` and the `CMD` |
| Fixture values | `Test Buyer`, `StrongPass123`, `Test Keyboard`, `49.99`, quantity `2` | `tests/test_e2e.py`, lines 9-18 | Literal credentials and expectations of the workflow test |

Because these are literals, changing any of them is a source edit plus a rebuild; no value in the table can be overridden at run time (section 3.6.6).

### 9.1.3 Emitted String Catalogue

The complete set of strings the running system produces, extracted by walking the constant pool of all seven Python modules and read from the two static assets. Every domain message is a bare string in an `HTTPException` or a response body — there is no error code, enum or message key — so clients and tests must match the text itself.

| String | Emitted at | Condition |
|---|---|---|
| `{"status": "ok"}` | `app.py`, line 22 | Every `GET /health`, with no dependency consulted |
| `Email already registered` | `app.py`, line 27 | 409 when a user with that email already exists |
| `Invalid credentials` | `app.py`, line 36 | 401 for an unknown email or a failed verification |
| `Login successful` with `user_id` | `app.py`, line 37 | 200 on successful verification |
| `User not found` | `app.py`, line 53 | 404 when `POST /orders` names a missing user |
| `Product not found` | `app.py`, line 54 | 404 when `POST /orders` names a missing product |
| `Order not found` | `app.py`, line 63 | 404 when `GET /orders/{order_id}` finds no row |
| `detail` array | framework, before the handler | 422 for any body violating `schemas.py` |
| `Internal Server Error` | framework | 500 for an unhandled `IntegrityError`, `OperationalError` or pool timeout (section 6.1.5) |
| `Loading...` | `static/app.js`, line 3 | Immediately on click, before the fetch |
| `HTTP <status>` | `static/app.js`, line 6 | Thrown internally when the response is not OK |
| Two-space-indented JSON dump | `static/app.js`, line 7 | Successful `GET /products` |
| `Unable to load products: <message>` | `static/app.js`, line 8 | Any fetch, status or parse failure |
| `Shop Demo`, `Load products`, `Click to load products.`, `Sample application for Proactive Insights Testing validation.` | `templates/index.html`, lines 2-4 | The static page shell and its initial output text |

The same inventory at the level of JSON keys: three of the five response shapes are hand-built dictionaries, two are ORM rows encoded by FastAPI because no handler declares a `response_model` (section 6.1.3).

| Response | Keys | Source of the shape |
|---|---|---|
| `GET /health` | `status` | Literal dict, `app.py`, line 22 |
| `POST /users` | `id`, `name`, `email` | Hand-built dict, `app.py`, line 30 |
| `POST /login` | `message`, `user_id` | Hand-built dict, `app.py`, line 37 |
| `GET /products`, `POST /products` | `id`, `name`, `price`, `stock` | `Product` ORM row, `app.py`, lines 41 and 47 |
| `POST /orders`, `GET /orders/{order_id}` | `id`, `user_id`, `product_id`, `quantity`, `total` | `Order` ORM row, `app.py`, lines 58 and 64 |

### 9.1.4 Derived and Measured Values

Values that no single line contains: arithmetic over the literals above, and probes recorded in sections 6.1, 6.2 and 7. Where two sections recorded different probe results for the same operation, both are given.

| Quantity | Value | Established in |
|---|---|---|
| Stored password hash | 97 characters: 32 hex salt + `$` + 64 hex digest | Derived from `security.py`, lines 3-6; recorded in section 6.2.2 |
| Salt and digest sizes | 16-byte salt, 32-byte SHA-256 digest | `security.py`, lines 4-5 |
| Physical schema | 3 tables, 14 columns, 4 indexes (3 redundant), 0 views, 0 triggers | Sections 6.2.2, 6.2.4 |
| Empty database file | 32,768 bytes | Section 6.2.3 |
| SQLite settings | page size 4,096 B, `journal_mode=delete`, `synchronous=2`, page cache 2 MiB, `auto_vacuum=0`, `PRAGMA foreign_keys=0`, `user_version=0` | Section 6.2.3, 6.2.4 |
| Route surface | 8 routes, 6 database-backed; 5 statuses set by code (200, 201, 401, 404, 409) plus framework 422 and 500 | `app.py`, lines 16-64 |
| Statements per order | 4: two reads, one insert, one post-commit re-read | Section 6.2.5 |
| PBKDF2 cost | ~19.95 ms per hash, ~19.93 ms per verification | Section 6.1.4 |
| Concurrency ceilings | 40 anyio worker threads, 15 pooled connections, 30 s checkout timeout, one writer | Section 6.1.4 |
| SQLite busy timeout | 5 s — driver default, since `database.py` passes no `timeout` | Sections 6.1.3, 6.1.5 |
| Single-row write cost | 4.05 ms median (~247 rows/s) in section 6.2.10; ~3.7 ms (~269 rows/s) in section 6.1.4 — separate probes, so both are order-of-magnitude figures | Sections 6.1.4, 6.2.10 |
| Bulk write cost | 2,000 rows in one commit, 45.7 ms (~43,768 rows/s) | Section 6.2.10 |
| Workers per container | 1 — uvicorn default, no `--workers` flag | `Dockerfile`, line 7; section 6.1.4 |
| Repository size | 13 tracked files, 8,925 bytes, 233 lines | This checkout |

None of these is a target. The repository states no latency, throughput or availability objective anywhere (section 1.2.3), so every figure describes the code as written rather than a commitment.

### 9.1.5 Documentation Defects and Known Inconsistencies

The README is the only prose source in the tree, and it does not describe the code exactly. It still carries the markers of an unresolved merge between two initial setups, so only lines 2-36 are documentation at all.

```text
line 1   <<<<<<< HEAD
line 37  =======
line 38  # proactive_insight_testing_2411
line 39  >>>>>>> origin/main
```

| Claim in documentation | Behaviour in the code | Consequence |
|---|---|---|
| Two names: `Proactive Insights Testing – 101` (line 2) and `proactive_insight_testing_2411` (line 38) | No name appears in code; the app identifies itself as `Shop Demo API` 1.0.0 (`app.py`, line 12) | The repository title is ambiguous; the API's own identity is stable |
| "Requires Python 3.10+" (line 15) vs `python:3.12-slim` (`Dockerfile`, line 1) | Nothing checks the interpreter version | Local and container runs may differ in interpreter minor version (section 3.6.6) |
| "User registration and login" (line 7) | Login issues no token, cookie or session (`app.py`, lines 32-37) | "Login" here means credential verification only (section 1.3.2) |
| "lightweight HTML/JavaScript UI" (line 11) | The page renders one button and prints JSON text; no form, no create or login surface (`templates/index.html`, `static/app.js`) | The UI exercises 1 of the 8 routes (section 7.4) |
| "SQLite persistence" (line 11) | True, but `shop.db` is git-ignored and created as an import-time side effect (`app.py`, line 11; `.gitignore`, line 5) | Tests and local runs share one accumulating file (section 6.2.7) |
| `.env` listed in `.gitignore` (line 6) | No code reads `.env`; `python-dotenv` arrives only via `uvicorn[standard]` and is imported nowhere | The rule guards a file the system never uses (section 3.6.6) |
| "Unit: input validation and password hashing/verification" (line 31) | No unit tests exist; both modules drive the app over HTTP through `TestClient` (`tests/`) | The unit-level track of the scan scope has no counterpart in the suite |
| "`shop.db` is created automatically at runtime" (line 36) | Created at import of `app.py`, including during pytest collection | Running the suite mutates the developer's database (section 6.2.7) |

Read together, these defects make the README authoritative only for lines 2-36, and only where the table above does not qualify it. Section 2.4.6 records the same position as a cross-cutting constraint.

## 9.2 Glossary

The terms below carry a specific meaning in this specification. Each is defined against the code rather than against general usage, and the citation is the place a reader should check. Where a definition records something the system does not do, the cited lines are the place the capability would have to appear.

| Term | Definition | Grounded in |
|---|---|---|
| Application object | The single `FastAPI` instance titled `Shop Demo API` version `1.0.0` that owns all eight routes | `app.py`, line 12 |
| Boundary validation | Rejection of a request body by a Pydantic model before the handler body or any database work runs, answered with 422 | `schemas.py`, lines 3-16 |
| Catalogue | The `products` table together with its two routes: create with `price > 0` and `stock >= 0`, list every row ordered by `id` | `app.py`, lines 39-47 |
| Credential verification | Re-deriving the PBKDF2 digest from a submitted password and comparing it in constant time; the whole of `POST /login` | `security.py`, lines 8-14 |
| Declarative base | `Base`, the SQLAlchemy metadata registry whose `create_all` call becomes the database DDL at import | `database.py`, line 6; `app.py`, line 11 |
| Demo fixture | The README's own label for the repository: a scanning and test-generation target, explicitly not commerce software | `README.md`, line 4 |
| Derived attribute | A stored value computed from other data instead of supplied by the caller; in this system only `orders.total` | `app.py`, line 56 |
| Duplicate-email guard | The `SELECT` before the insert that turns a second registration for one email into 409 | `app.py`, lines 26-27 |
| Finding identifier | The stable labels `F-001` to `F-013` that section 2.4.1 assigns to the eight API behaviours plus the persistence, health, UI, engine and suite constraints | Section 2.4.1 |
| Foreign key, declared but unenforced | A `REFERENCES` relationship recorded in the schema that SQLite never checks, because `PRAGMA foreign_keys` stays `0` | `models.py`, lines 21-22 |
| Identity map | The per-session cache of loaded ORM instances, expired on commit — which is why every write is followed by a re-read | `database.py`, line 5 |
| Idempotency | A property the system lacks: no key or constraint makes a repeated `POST /products` or `POST /orders` a no-op, so a retry creates a second row | `schemas.py`, lines 8-16 |
| Inventory | The `products.stock` counter, validated and stored but never read or decremented when an order is placed | `models.py`, line 16; `app.py`, lines 49-58 |
| Liveness endpoint | `GET /health`, a constant body that touches no database, template or file | `app.py`, lines 20-22 |
| Migration | A versioned schema change; none exists, because `create_all` only creates objects that are missing and never alters one | `app.py`, line 11 |
| Money as float | `price` and `total` held as SQLite REAL with a single two-decimal `round()` at write time; no currency or minor-unit representation | `models.py`, lines 15, 24 |
| Order line | The grain of an `orders` row: exactly one product bought by one user at one quantity, so a multi-line order cannot be represented | `models.py`, lines 18-24 |
| Password hash string | The stored `salt_hex$digest_hex` value, 97 characters, carrying its own salt so no salt column exists | `security.py`, lines 3-6 |
| Request-scoped session | One SQLAlchemy `Session` per HTTP request, yielded by `get_db` and closed in a `finally` block | `database.py`, lines 8-13 |
| Response contract | What a route returns; here the ORM row itself, because no handler declares a `response_model` | `app.py`, lines 41-64 |
| Rowid alias | SQLite's treatment of `INTEGER PRIMARY KEY` as the internal `rowid`, which yields implicit monotonic identifiers | `models.py`, lines 6, 13, 20 |
| Scan scope | The README's four validation tracks — unit, integration, end-to-end, non-functional — stating what the fixture is meant to support | `README.md`, lines 30-34 |
| Static mount | `StaticFiles` serving the `static/` directory at `/static`, the path the page loads `app.js` from | `app.py`, line 13 |
| Template response | `TemplateResponse("index.html", {"request": request})`, a render in which the template has no variables to interpolate | `app.py`, lines 14, 18 |
| Test data accumulation | The suite's use of the real `shop.db` with no fixtures, dependency overrides or cleanup, offset only by a unique buyer email per run | `tests/test_e2e.py`, line 8 |
| Working-directory dependence | Every path is relative — `sqlite:///./shop.db`, `static`, `templates` — so the process must start in the repository root | `database.py`, line 4; `app.py`, lines 13-14 |

## 9.3 Acronyms

Every acronym used in this specification, with its expansion and the role it plays in this system. An entry marked "absent" names a mechanism the document records as missing; the acronym appears because the analysis searched for it.

| Acronym | Expansion | Use in this specification |
|---|---|---|
| API | Application Programming Interface | The eight HTTP routes and the payloads they accept and return |
| ASGI | Asynchronous Server Gateway Interface | The interface uvicorn calls into; `app.py` supplies the application object |
| AWS | Amazon Web Services | Absent: no AWS, GCP or Azure SDK appears in the manifest (section 3.6.5) |
| CDC | Change Data Capture | Absent: no log-shipping or change-feed mechanism exists (section 6.2.9) |
| CDN | Content Delivery Network | The source of the Swagger UI assets the `/docs` page loads (section 3.6.7) |
| CI/CD | Continuous Integration / Continuous Delivery | Absent: no workflow, pipeline or release automation exists (section 3.6.4) |
| CORS | Cross-Origin Resource Sharing | Absent: no middleware is configured, and the bundled page is same-origin (section 6.1.2) |
| CPU | Central Processing Unit | The cost basis for the PBKDF2 capacity estimates (section 6.1.4) |
| CSRF | Cross-Site Request Forgery | No surface: no cookie-based session exists to forge (section 2.4.4) |
| DDL | Data Definition Language | The `CREATE TABLE` statements `create_all` emits at import (sections 6.1.2, 6.2.3) |
| DOM | Document Object Model | The two element ids that form the page's entire contract with `app.js` (section 7.4) |
| E2E | End-to-End | The single register → login → product → order → retrieve test (`tests/test_e2e.py`) |
| ERD | Entity-Relationship Diagram | Diagram 6.2-1, the three-entity view of the schema |
| ETag | Entity Tag | The HTTP validator `StaticFiles` sends for static assets (section 6.2.8) |
| FK | Foreign Key | The `orders.user_id` and `orders.product_id` columns (`models.py`, lines 21-22) |
| GCP | Google Cloud Platform | Absent: named alongside AWS and Azure as an SDK the manifest omits (section 3.6.5) |
| HMAC | Hash-based Message Authentication Code | The PRF inside PBKDF2, and the primitive behind `compare_digest` (`security.py`) |
| HTML | HyperText Markup Language | The single page returned by `GET /` (`templates/index.html`) |
| HTTP | HyperText Transfer Protocol | The only external protocol: HTTP/1.1 on port 8000 (section 6.1.2) |
| IEEE-754 | Institute of Electrical and Electronics Engineers Standard 754 | The binary floating-point format behind every `Float` column (section 6.2.3) |
| JSON | JavaScript Object Notation | Every API payload other than the HTML page (section 7.4) |
| JWT | JSON Web Token | Absent: no token, cookie or session mechanism exists (section 1.3.2) |
| KPI | Key Performance Indicator | Not defined: the repository states no performance or adoption objective (section 1.2.3) |
| LRU | Least Recently Used | The eviction policy of SQLite's page cache (section 6.2.8) |
| OpenAPI | OpenAPI Specification | The 3.1.0 document served at `/openapi.json` and rendered by `/docs` (section 7.4) |
| ORM | Object-Relational Mapper | SQLAlchemy's mapped classes and query API (`models.py`, `app.py`) |
| OS | Operating System | The layer that owns the page cache and the file locks on `shop.db` (sections 6.1.2, 6.2.8) |
| PBKDF2 | Password-Based Key Derivation Function 2 | The hashing scheme in `security.py`, at 120,000 iterations |
| PII | Personally Identifiable Information | `users.name` and `users.email`, stored in clear text (section 1.3.2) |
| PK | Primary Key | The `id` column of each of the three tables (`models.py`) |
| PyPI | Python Package Index | The install source for all seven pins (section 3.6.3) |
| RPC | Remote Procedure Call | Absent: components call each other as Python functions in one process (section 6.1.2) |
| SDK | Software Development Kit | Absent: no cloud or vendor SDK appears in the manifest (section 3.6.5) |
| SHA-256 | Secure Hash Algorithm, 256-bit | The digest function inside PBKDF2-HMAC (`security.py`, lines 5 and 11) |
| SLA | Service Level Agreement | None stated or implied by the code (section 1.2.3) |
| SQL | Structured Query Language | Emitted only through the ORM; no literal statement exists in the tree (section 6.2.5) |
| TCP | Transmission Control Protocol | The transport under the system's single network hop (section 6.1.2) |
| TLS | Transport Layer Security | Absent: plain HTTP on port 8000, with no terminator (section 3.6.3) |
| TTL | Time To Live | Absent: no timestamp column and no expiry rule exists (section 6.2.1) |
| UI | User Interface | The one-page browser front end (`templates/index.html`, `static/app.js`) |
| URL | Uniform Resource Locator | The single datastore URL, `sqlite:///./shop.db` (`database.py`, line 4) |
| UTF-8 | Unicode Transformation Format, 8-bit | The database text encoding (section 6.2.3) |
| UUID | Universally Unique Identifier | Used only to make each test buyer's email unique (`tests/test_e2e.py`, line 8) |
| WAL | Write-Ahead Log | Not enabled: `journal_mode` is `delete` (section 6.2.3) |
| YAML | YAML Ain't Markup Language | Absent: no workflow or pipeline YAML exists (section 3.6.4) |

Product and library names — FastAPI, Starlette, uvicorn, anyio, SQLAlchemy, Pydantic, Jinja2, pytest, httpx and Swagger UI — are proper nouns rather than acronyms; their versions and roles are recorded in sections 3.2 and 3.3.

## 9.4 References

- `app.py` — the eight route decorators and their exact status codes (lines 16, 20, 24, 32, 39, 43, 49, 60); every `HTTPException` message string (lines 27, 36, 53, 54, 63); the login and user payload keys (lines 30, 37); the order total expression (line 56); the app title and version (line 12); the static mount and template binding (lines 13-14); the import-time `create_all` (line 11).
- `database.py` — the engine URL and `check_same_thread` flag (line 4); the session flags (line 5); the `Base` registry (line 6); the request-scoped `get_db` generator (lines 8-13).
- `models.py` — table names and column definitions (lines 4-24); declared widths (lines 7-9, 14); primary keys and indexes (lines 6, 8, 13, 20); the two declared foreign keys (lines 21-22).
- `schemas.py` — every domain constraint literal: name and password lengths, `EmailStr`, `price > 0`, `stock >= 0`, `quantity >= 1` (lines 3-16); absence of any total, idempotency or cross-field rule.
- `security.py` — the 16-byte random salt, `"sha256"`, `120_000` iterations, the `"$"` separator and the `salt_hex$digest_hex` format (lines 3-6); constant-time comparison and the fail-closed `except` clause (lines 8-14).
- `requirements.txt` — the seven exact pins, including the `[standard]` and `[email]` extras that resolve transitively.
- `Dockerfile` — base image (line 1), manifest install (line 4), `COPY . .` (line 5), `EXPOSE 8000` (line 6) and the single-process `CMD` (line 7).
- `README.md` — the demo-fixture statement (line 4), the Python 3.10+ requirement (line 15), the run and test commands (lines 17-28), the suggested scan scope (lines 30-34), the `shop.db` and "no real customer data" note (line 36), and the unresolved conflict markers at lines 1, 37-39.
- `.gitignore` — the six ignore rules, including `shop.db` (line 5) and `.env` (line 6).
- `static/app.js` — the click handler, the `Loading...` state, the `HTTP ${response.status}` error, the two-space JSON dump and the `Unable to load products` fallback (lines 1-9).
- `templates/index.html` — the four-line page shell, the `load` and `output` element ids, the initial `Click to load products.` text and the `/static/app.js` reference (lines 1-4).
- `tests/test_api.py` — the exact `/health` body assertion and the `422` validation assertion (lines 6-11).
- `tests/test_e2e.py` — the fixture values (`Test Buyer`, `StrongPass123`, `Test Keyboard`, 49.99, quantity 2), the unique buyer email, and the asserted total of 99.98 (lines 7-19).
- `static/` — contains only `static/app.js`; establishes that the front end has no framework, package manifest, style sheet or other asset.
- `templates/` — contains only `index.html`; establishes that the server-side rendering surface is a single variable-free template.
- `tests/` — contains the two test modules and no `conftest.py`, fixture, helper or test data; establishes the absence of isolation and the accumulation of rows in `shop.db`.
- `.git/` — the repository index, used to fix the tracked-file set at exactly 13 files and to distinguish tracked files from the generated artifacts the working tree carries.
- No external web source is cited in this appendix. The measured figures quoted in 9.1.4 are taken from sections 6.1.4, 6.2.3, 6.2.4, 6.2.5 and 6.2.10, where each was recorded against the pinned dependency set; the two single-row write-cost probes disagree (4.05 ms and ~3.7 ms) and both are reported there.

