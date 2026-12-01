# 1. Executive Summary

## 1.1 Project Overview

Proactive Insights Testing – 101 is a compact FastAPI 0.115.12 + SQLite (SQLAlchemy 2.0.38) sample shop used as a fixture for repository scanning and test-generation validation. It serves one Jinja2 page, a JSON API for users, login, products and orders, PBKDF2-hashed passwords, a first-run SQLite database, three tests and a container definition. The delivery refreshed the repository's only documentation surface: `README.md` became a fourteen-line install-and-run quickstart whose commands all resolve to the code, alongside a one-line handler summary the request named for a file this repository does not contain.

## 1.2 Completion Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Completion — 52% Complete
    "Completed Work (7.5h)" : 7.5
    "Remaining Work (7h)" : 7
```

| Metric | Value |
|---|---|
| Total Hours | 14.5h |
| Completed Hours (Baseline: Human with agentic-assist) | 7.5h |
| Remaining Hours | 7h |
| Percent Complete | 52% |

Completion = Completed Hours ÷ (Completed Hours + Remaining Hours) = 7.5h ÷ (7.5h + 7h) = 51.7%, reported as **52%**. The percentage measures only the documentation scope the request defined and the path-to-production work that scope implies.

## 1.3 Key Accomplishments

- ✅ `README.md` rebuilt as a fourteen-line install-and-run quickstart; the merge-conflicted forty-line predecessor and its nine stale elements are gone.
- ✅ All twelve specified elements present verbatim, including the en-dash title and both documented URLs.
- ✅ The documented install ran end to end — seven pins at their exact versions, `pip check` clean — and the documented boot serves `127.0.0.1:8000` with zero tracebacks.
- ✅ `/` and `/docs` both answer 200 in a real browser, `/docs` rendering 8 operations and 5 schemas, and `shop.db` appears on first boot with its three tables.
- ✅ Three of three tests pass on a clean Python 3.12.16 environment, and the change touches one tracked file with no dependency or code change.

## 1.4 Critical Unresolved Issues

Seven items are open: 1 of the 2 documentation surfaces the request named — the one-line request-handler summary — and 6 gaps in the README deliverable and its path to production. The README surface itself is delivered, with three of those six gaps attached to it.

| Issue | Impact | Owner | ETA |
|---|---|---|---|
| Handler summary undelivered: the eight routes in `app.py` carry no summary comment, and nothing in the tree records the intent | The request's first named surface has no artefact; undocumented handlers stay undocumented | Backend maintainer (decision required) | 0.5 day |
| Working directory unstated: the quickstart is only correct from the repository root, and running it elsewhere fails with `Could not import module "app"` | First-run failure for a reader who starts from another directory | Documentation owner | 0.5 day |
| Test invocation undocumented although `tests/` and `pytest==8.3.4` remain in the tree | A maintainer cannot discover how to run the suite from the repository's only documentation | Documentation owner | 0.5 day |
| Explicit "no real customer data" warning gone; only line 3's non-production note remains | Weaker data-handling signal on a demo app with session-less login | Documentation owner | 0.5 day |
| No automated gate: no CI, no coverage tool, no Markdown or Python linter | Regressions in code, Markdown style or pins are caught only by hand | Release engineer | 1 day |
| Container path never exercised: the `Dockerfile` has not been built or run | The `EXPOSE 8000` / `uvicorn app:app` container route is unproven | Release engineer | 0.5 day |
| Four untracked screenshot artefacts sit in the working tree | A blanket `git add -A` would commit binaries into a documentation change | Repository owner | 0.5 day |

## 1.5 Access Issues

No access issues identified. The application needs no credential, database server, secret or external account, and the delivered text carries only loopback URLs. The Swagger UI assets `/docs` loads from `cdn.jsdelivr.net` are a deployment consideration (Section 6), not an access blocker.

## 1.6 Recommended Next Steps

1. **[High]** Decide whether to document the eight routes in `app.py` with one-line summaries (2h).
2. **[High]** State that the commands run from the repository root (0.5h).
3. **[Medium]** Document the test invocation and restore a no-real-data warning (1h).
4. **[Medium]** Add a CI gate covering the suite, a coverage baseline and a Markdown lint (2h).
5. **[Low]** Build the container once; add an ignore rule for browser artefacts (1.5h).

# 2. Project Hours Breakdown

## 2.1 Completed Work Detail

| Component | Hours | Description |
|---|---|---|
| Quickstart authored to the specified text | 2.5 | Whole-file replacement of `README.md` with the fourteen-line quickstart: title with en dash, one-line description, `## Install and run`, the Python floor, a single `bash` block with the three commands, and the closing note carrying both URLs and the `shop.db` clause. Nine inherited elements removed, including the three merge-conflict markers, the duplicate title, and the stale Features, Run tests and scan-scope blocks. |
| Install and run claims verified against the codebase | 1.5 | Each documented command and statement traced to a real artefact before shipping: the seven pins in `requirements.txt`, the ASGI object at `app.py:12`, `Base.metadata.create_all(bind=engine)` at `app.py:11`, the sqlite URL at `database.py:4`, uvicorn's default host and port, and FastAPI's default `/docs` route (no override in `app.py`). |
| Handler-comment disposition established | 0.5 | Established that the file the request names does not exist, that the repository's only JavaScript is the browser script `static/app.js`, and that the containment rule forbids a stand-in. Confirmed no `/** … */` block exists anywhere in the tree and left `app.py` and `static/app.js` untouched. |
| Diff containment and tooling discipline | 0.5 | One tracked file changed, 4 insertions and 30 deletions, nothing created, deleted or renamed, no dependency, manifest, lockfile or configuration file touched, and no documentation toolchain introduced. |
| Markdown structure and typography validation | 1.0 | Line count (14), en dash bytes on line 1, exactly one paired `bash` fence at lines 9–13, two heading levels, single trailing newline, no conflict markers, and byte comparison of the retained title, commands and `shop.db` note against the predecessor. |
| Runtime validation of the delivered quickstart | 1.5 | Clean Python 3.12.16 virtual environment, exact pinned install, documented boot on `127.0.0.1:8000`, both documented URLs over `curl` and in headless Chrome, first-run database creation and restart behaviour, and the existing three-test suite run green. |
| **Total** | **7.5** | Sum of completed AAP-scoped work; matches Completed Hours in Section 1.2. |

## 2.2 Remaining Work Detail

| Category | Hours | Priority |
|---|---|---|
| Document the request handlers the undelivered one-line summary was meant for — one-line summaries above the eight routes in `app.py` (`/`, `/health`, `POST /users`, `POST /login`, `GET /products`, `POST /products`, `POST /orders`, `GET /orders/{order_id}`) | 2.0 | High |
| State in `README.md` that the documented commands run from the repository root (`static/`, `templates/` and `sqlite:///./shop.db` are working-directory-relative) | 0.5 | High |
| Document how to run the suite — activate the virtual environment and run `python -m pytest tests/ -v` | 0.5 | Medium |
| Restore an explicit warning that the application is a demo fixture and must not hold real customer data | 0.5 | Medium |
| Add a CI gate: run the three tests on every push, record a coverage baseline with `pytest-cov`, and lint Markdown (markdownlint MD031 flags the fence/paragraph adjacency at `README.md:13-14`) | 2.0 | Medium |
| Build and run the container the `Dockerfile` defines, confirming the image serves `/` and `/docs` on port 8000 under the `uvicorn app:app` command | 1.0 | Low |
| Encode working-tree hygiene for the untracked screenshot artefacts — an ignore rule or removal | 0.5 | Low |
| **Total** | **7.0** | Remaining hours; matches Section 1.2 and the Section 7 pie chart. |

# 3. Test Results

The deliverable is documentation, so the primary way it is exercised is by executing every claim it makes. Both the delivered quickstart and the application's own suite were run on a clean Python 3.12.16 virtual environment. No coverage tool is configured in this repository, so no coverage figure exists for any module and none is claimed below.

| Area / Category | Framework | Tests | Passed | Failed | Coverage | What This Proves |
|---|---|---|---|---|---|---|
| Documented install and run — environment and dependencies | Commands as written in `README.md:10-11` | 3 | 3 | 0 | Not applicable (command checks) | The documented venv and `pip install -r requirements.txt` produce a working environment with all seven pins at exactly the pinned versions and a clean `pip check`. |
| Documented install and run — boot and both documented URLs | Documented command `uvicorn app:app --reload`, then `curl` | 4 | 4 | 0 | Not applicable (command checks) | The documented command boots the ASGI object at `app.py:12` on `127.0.0.1:8000` with zero tracebacks, and `/` and `/docs` both answer 200 alongside a 7-path `/openapi.json`. |
| Documented install and run — first-run database | Documented boot, then SQLite inspection | 3 | 3 | 0 | Not applicable (command checks) | `shop.db` is created on first boot at 32768 bytes with `users`, `products` and `orders`, and a second boot leaves it unchanged. |
| Documented install and run — both pages in a real browser | Headless Chrome | 5 | 5 | 0 | Not applicable (browser checks) | The root page renders with its heading, button and placeholder, its **Load products** control fetches `/products` into the page as JSON, and `/docs` renders a usable Swagger UI (8 operations, 5 schemas) with no application-level console error. |
| Application test suite | pytest 8.3.4 with Starlette `TestClient` | 3 | 3 | 0 | Not measured — no coverage tool configured | Health reporting, product input validation and the register → login → create product → place order → retrieve order journey behave as specified, including the computed order total of 99.98. |
| API surface behind the documented URLs | `curl` against the running application | 16 | 16 | 0 | Not applicable (request checks) | Registration, login, product and order endpoints return their specified success and error outcomes — 201, 200, 409 for a duplicate email, 401 for a bad password, 422 for invalid payloads, 404 for unknown paths, 405 for `HEAD /`, and 200 for the static script. |
| **Total** | — | **34** | **34** | **0** | — | Every check executed for this delivery passed; nothing failed and nothing was reported as skipped. |

**Not Covered**

- **Python 3.10 and 3.11.** The documented `Requires Python 3.10+.` floor was exercised only at 3.12.16 here; a human should run the suite on the oldest supported interpreter before treating the floor as proven.
- **`/docs` without outbound internet.** The Swagger UI loads its CSS and JavaScript from `cdn.jsdelivr.net`; a CDN-restricted or offline host would receive a 200 page with no usable UI. Test this if the application will run on an isolated network.
- **The container image.** `Dockerfile` was never built or run, so the `EXPOSE 8000` / `uvicorn app:app --host 0.0.0.0` route is unverified.
- **Reload behaviour on a real source edit.** `--reload` was confirmed from the startup log and the WatchFiles reloader process, but no source file was edited to force a reload cycle.
- **Load and concurrency.** Requests were issued sequentially, one at a time; no throughput, latency or concurrent-write behaviour was measured.
- **Line coverage of any module.** No coverage tool is configured, so there is no measured percentage for `app.py`, `models.py`, `schemas.py`, `security.py` or `database.py`.
- **Rendering beyond one headless Chrome viewport.** No cross-browser, responsive-layout or accessibility audit of the single page or of `/docs` was performed.
- **The undelivered handler summary.** The one-line request-handler comment has no artefact in this repository, so nothing exercises it and nothing can.

# 4. Runtime Validation & UI Verification

Every flow below was driven against a live instance booted with the documented command from the repository root.

- ✅ **Startup** — `uvicorn app:app --reload` logged `Uvicorn running on http://127.0.0.1:8000`, the WatchFiles reloader and server processes, and `Application startup complete.` with zero tracebacks.
- ✅ **Root page** — `GET http://127.0.0.1:8000/` returned 200 `text/html` (390 bytes, no redirects); headless Chrome rendered `<h1>Shop Demo</h1>`, the **Load products** button and the `pre#output` placeholder.
- ✅ **API docs** — `GET http://127.0.0.1:8000/docs` returned 200 (937 bytes) and rendered a real Swagger UI headed "Shop Demo API 1.0.0", listing 8 operations and 5 schema rows; `/openapi.json` returned 200 with 7 paths.
- ✅ **Health** — `GET /health` returned 200 `{"status":"ok"}`.
- ✅ **First-run database** — the first documented boot created `shop.db` (32768 bytes) with `users`, `products` and `orders` tables before serving traffic; a restart left it byte-identical.
- ✅ **Browser journey** — clicking **Load products** issued `GET /products` (200) and replaced the placeholder with JSON listing the product *Test Keyboard* at 49.99; no other control was touched.
- ✅ **API session** — registration 201, duplicate email 409, login 200 with a `user_id`, wrong password 401, product creation 201, order creation 201 (total 99.98), order retrieval 200, product listing 200.
- ✅ **Error surface** — unknown path 404, invalid product payload 422, short password 422, `HEAD /` 405, `/static/app.js` 200 as `text/javascript`.
- ⚠ **Partial — API docs assets** — `/docs` pulls its CSS and JavaScript from `cdn.jsdelivr.net` and an icon from `fastapi.tiangolo.com`; all returned 200 here, but an offline host would render a 200 page with no usable UI.
- ⚠ **Partial — root page console** — the page declares no favicon, so every first browser load logs one `GET /favicon.ico` 404 and one generic console error; it repeats once per session and breaks no rendering.

**Never exercised at runtime:** the container defined by `Dockerfile` was not built or run; no reload was forced by editing a source file; no interpreter below 3.12.16 was used; `/docs` was not loaded with outbound internet blocked; no concurrent or sustained load was applied; and no browser other than headless Chrome was used. The undelivered one-line handler summary has no runtime surface at all.

# 5. Compliance & Quality Review

## 5.1 Compliance Matrix

| Deliverable / Benchmark | Status | Progress | Verified Evidence |
|---|---|---|---|
| Content completeness — the twelve specified quickstart elements | ✅ Pass | 100% | All twelve present verbatim at `README.md:1-14`, including the U+2013 en dash and both `127.0.0.1:8000` URLs |
| Length budget — under fifteen lines | ✅ Pass | 100% | `wc -l README.md` = 14 |
| Section exclusions — no contributing, license, testing, deployment, architecture or table-of-contents section | ✅ Pass | 100% | No such heading or anchor markup exists; no badge, no TOC |
| Stale-content removal — nine inherited elements dropped | ✅ Pass | 100% | Three conflict markers, duplicate title, Features, Run tests, scan scope, runtime-wording sentence and data caution all absent; all present in the predecessor |
| Diff containment — one file changed, nothing created, deleted or renamed | ✅ Pass | 100% | `M README.md` only; 13 tracked paths before and after; 4 insertions, 30 deletions |
| Dependency integrity — no dependency or lockfile added | ✅ Pass | 100% | No manifest or lockfile in the diff; the seven pins install exactly and `pip check` is clean |
| Claim accuracy — every documented command, URL and artefact resolves | ✅ Pass | 100% | Each command executed as written; `/`, `/docs`, `/openapi.json` and `shop.db` verified live |
| Document structure and typography | ✅ Pass | 100% | CommonMark renders `h1 → p → h2 → p → fence(bash) → p`; one paired fence; single trailing newline |
| Security posture of the delivered text | ✅ Pass | 100% | No secret, credential, token or external host; loopback URLs only; no command substitution |
| Handler documentation the request asked for | ❌ Not delivered | 0% | No artefact exists: the named file is absent and no summary comment was added anywhere |
| Operational documentation — how to run the suite, where to run the commands | ❌ Fail | 40% | Neither the working directory nor the test command is stated anywhere in the tree |
| Automation gate — CI, coverage, lint | ❌ Fail | 0% | No CI configuration, no `pytest.ini`/`pyproject.toml`/`conftest.py`, no coverage or lint tool |

## 5.2 AAP & Rule Divergences and Gaps

| # | What the AAP/Rule Required | What Was Delivered Instead | Why It Diverged | Impact | Remediation |
|---|---|---|---|---|---|
| D1 | Exactly one `/** … */` summary line directly above the request handler in `server.js`, with no `@param`, `@returns`, multi-paragraph description or usage example | No comment anywhere. `server.js` does not exist in this repository; no JSDoc block was written in any `.py`, `.js` or `.html` file and no stand-in file was created. The eight routes in `app.py` remain undocumented | **Sanctioned.** The named file is absent and the containment rule forbids creating a file or editing `app.py`/`static/app.js`; the requirement was therefore resolved to no edit | The request's first named documentation surface has no artefact; nothing in the tree records the intent | Document the real handlers in `app.py` (2h) — requires a decision to permit editing application code |
| D2 | The quickstart exactly as the specification's fixed block, blank separator line included (15 physical lines) | 14 physical lines: the closing fence at `README.md:13` abuts the paragraph at `README.md:14` with no blank line between them | **Sanctioned.** The request's "under 15 lines total" and the specification's own "fourteen lines total" and 14-line acceptance criterion outrank the literal layout; the predecessor had the same fence-to-paragraph adjacency | None on rendering — CommonMark closes the fence at the ``` line and the sentence renders as its own paragraph. A strict markdownlint MD031 rule would flag it, and a character-for-character comparison shows one line | None required; add the blank line only if the length budget is relaxed |
| D3 | The pre-change `README.md` described as 39 lines with conflict markers at lines 1, 37 and 39 and the duplicate title at line 38 | The pre-change file is 40 lines, with markers at 1, 38 and 40 and the duplicate title at 39 | The specification's line count of the predecessor was one low; the predecessor exists only as git history | None on any delivered artefact; only navigation of the pre-change file is affected | None required |
| D4 | Install-and-run content only: no testing section, and the sentence "Authentication is simplified for test-fixture purposes; do not use this demo for real customer data." removed | No test command is documented although `tests/` holds three tests and `pytest==8.3.4` is pinned; the explicit data caution is gone, leaving only line 3's "Demo fixture, not production-ready commerce software." | The exclusions were mandated by the request and by the specification's removal list | A maintainer cannot discover how to run the suite from the repository's only documentation, and the data-handling warning is weaker | 1h: document `python -m pytest tests/ -v` and restore an explicit warning, subject to the length-budget decision |
| D5 | Instructions that work as written for a reader following them | The three commands are correct only from the repository root, and the file does not say so; from `static/` the documented command fails with `ERROR: Error loading ASGI app. Could not import module "app"` | `static/`, `templates/` and `sqlite:///./shop.db` are working-directory-relative, and the fixed fourteen-line text left no room for the sentence | A reader who opens a shell elsewhere hits an import failure instead of guidance on their first run | 0.5h: one sentence stating the commands run from the repository root |
| D6 | No configuration file, CI, coverage or lint tooling added (the change is one Markdown file) | The repository still has no CI configuration, no coverage tool and no Markdown or Python linter; the only executable gate is the three-test suite, run by hand | The specification put every added file and all tooling out of scope for a documentation-only change | Regressions in code, Markdown style or dependency pins are caught only by manual review; no coverage figure exists for any module | 2h: a CI job running the suite, a coverage baseline and a Markdown lint |
| D7 | Containment — the change confined to the tracked diff | Four untracked PNG artefacts remain in the working tree under the evidence directory used for browser captures | Containment confined the commit to `README.md`; the directory predates the change and was deliberately left in place | A blanket `git add -A` would commit binary files into a documentation change | 0.5h: add an ignore rule or remove the artefacts |
| D8 | — (no requirement covers the container path, which pre-exists) | The `Dockerfile` (`python:3.12-slim`, `EXPOSE 8000`, `uvicorn app:app --host 0.0.0.0 --port 8000`) has never been built or run | The change is documentation-only and touches no container file | The container route to production is unproven, and its bind address differs from the documented `127.0.0.1:8000` | 1h: build and run the image once and confirm `/` and `/docs` |

**D1 — the handler summary has no artefact.** The request named two documentation surfaces. The second, the README, shipped; the first named a file, `server.js`, that this repository does not contain — its only JavaScript is `static/app.js`, a nine-line browser script that fetches `/products` on a button click. Containment permitted a comment-only edit to the named file and forbade creating anything, so no summary was written and no stand-in was invented: a tree-wide search for `/**` across `app.py`, `static/app.js` and `templates/index.html` returns nothing, and `app.py` is byte-identical to its base revision. The consequence is file-visible: `app.py` exposes eight routes with no summary above any of them. Closing it means documenting those eight routes and accepting a change to application code.

**D2 — fourteen lines rather than the literal fifteen.** The fixed text in the specification renders as fifteen physical lines because it puts a blank line between the closing fence and the sentence that follows. The delivered file omits that one blank line. Three sources agree on fourteen: the request's "Keep README.md under 15 lines total", the specification's own count that includes blank lines and code fences, and the acceptance criterion that names "the 14-line text". Inserting the line would print fifteen and breach the budget outright, so the file ships at fourteen. It renders identically — CommonMark closes a fence at the ``` line, so `Open http://127.0.0.1:8000 …` is still its own paragraph — and the pre-change file at lines 23-24 had exactly the same adjacency. A markdownlint MD031 rule would flag it as style.

**D5 — the working directory is implicit.** Every documented path is relative: `app.py:13` mounts `static`, `app.py:14` points Jinja at `templates`, and `database.py:4` opens `sqlite:///./shop.db`. Running the delivered block from the repository root works; running the same command from `static/` fails immediately with `ERROR: Error loading ASGI app. Could not import module "app"` and exit code 1. The file gives no warning, because the fixed fourteen-line text had no room for one and the budget forbids a fifteenth line. The relative `source .venv/bin/activate` and the bare module name make the intent inferable, but a reader who starts elsewhere meets an error rather than a sentence. One added line fixes it.

**D4 — documentation the exclusions removed.** Removing the `## Run tests` block and the data caution was required: the request excluded testing sections and the specification listed both for deletion. The effect is that the repository's only documentation surface now says nothing about the three tests in `tests/test_api.py` and `tests/test_e2e.py`, even though `pytest==8.3.4` is pinned in `requirements.txt:6`, and nothing states the "do not use this demo for real customer data" warning that the predecessor carried. The non-production signal survives only as line 3's "Demo fixture, not production-ready commerce software." Restoring the test command is the higher-value half; the warning matters because `POST /login` returns only a `user_id` with no token or session.

**D6 — no automated gate exists.** The repository's only executable check is the three-test suite, and it runs when someone remembers to run it: there is no CI configuration, no `pytest.ini`, `pyproject.toml` or `conftest.py`, no `Makefile`, and neither `coverage` nor `pytest-cov` is installed or pinned. The specification excluded every added file and all tooling, so this delivery added none. The practical gaps are a Markdown style rule the delivered quickstart would trip (MD031), an unmeasured code base, and dependency pins that nothing re-verifies. One CI job covering `python -m pytest tests/`, a coverage baseline and a Markdown lint closes all three.

**D7 — untracked artefacts in the working tree.** Browser captures from validating the documented pages landed as four PNG files in an evidence directory that sits inside the checkout and outside version control. They are not part of the change — the commit holds one path — but they are visible to `git status`, so a blanket `git add -A` would sweep binaries into a documentation commit. The containment rule that kept the diff to `README.md` also kept them out of it. Either an entry in `.gitignore` or their removal settles it; the ignore rule is preferable because future browser validation will produce the same files.

**D8 — the container route is unproven.** `Dockerfile` pins `python:3.12-slim`, installs `requirements.txt`, exposes port 8000 and starts `uvicorn app:app --host 0.0.0.0 --port 8000`, which differs from the documented `127.0.0.1:8000` only in bind address. No image was ever built or run, so nothing in the delivery exercises it, and the specification excluded container work as out of scope for a documentation change. Building the image once and requesting `/` and `/docs` from the published port settles it, and would also confirm that the `static/`, `templates/` and `./shop.db` relative paths resolve under `/app` as the image's working directory.

# 6. Risk Assessment

| Risk | Category | Severity | Probability | Mitigation | Status |
|---|---|---|---|---|---|
| A reader runs the documented block outside the repository root and meets `Could not import module "app"` instead of guidance | Technical | Medium | High | Add one sentence stating the commands run from the repository root (0.5h) | Open |
| No CI, coverage or lint gate exists, so a regression in code, Markdown style or a dependency pin is caught only by hand | Technical | Medium | High | One CI job running the suite, a coverage baseline and a Markdown lint (2h) | Open |
| Authentication is demo-level: `POST /login` returns only a `user_id` with no token or session, and no route enforces authorization | Security | High | Low | Keep the application off public networks; restore the explicit no-real-data warning; treat a session layer as out of scope until the fixture becomes a real service | Open |
| The tracked documentation no longer carries an explicit warning against real customer data | Security | Medium | Medium | Restore the caution in `README.md` (0.5h) | Open |
| `/docs` renders its UI from `cdn.jsdelivr.net` and `fastapi.tiangolo.com`, so a CDN-restricted or offline host serves a 200 page with no usable UI | Operational | Medium | Medium | Vendor the Swagger assets or document the outbound-network requirement | Open |
| Every first browser load of `/` logs one `GET /favicon.ico` 404 and one generic console error | Operational | Low | High | Add an icon route or a `<link rel="icon">`; both edit files outside this change | Open |
| The container route is unbuilt, and its `0.0.0.0:8000` bind differs from the documented `127.0.0.1:8000` | Operational | Low | Low | Build and run the image once, requesting `/` and `/docs` from the published port (1h) | Open |
| The documented `Requires Python 3.10+.` floor is unproven below 3.12.16 | Integration | Medium | Low | Run the suite on the oldest supported interpreter before relying on the floor | Open |

No risk in this table is a defect in the delivered change: each is a forward-looking gap between a worked documentation surface and an operated service.

# 7. Visual Project Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Hours Breakdown — 52% Complete
    "Completed Work (7.5h)" : 7.5
    "Remaining Work (7h)" : 7
```

| Remaining Work by Priority | Hours | Share of Remaining |
|---|---|---|
| High — handler documentation (2.0h) and the working-directory note (0.5h) | 2.5 | 36% |
| Medium — test invocation (0.5h), data-handling warning (0.5h) and CI gate (2.0h) | 3.0 | 43% |
| Low — container verification (1.0h) and working-tree hygiene (0.5h) | 1.5 | 21% |
| **Total** | **7.0** | **100%** |

| Completion Snapshot | Value |
|---|---|
| Documentation surfaces the request named | 2 |
| Surfaces with a delivered artefact | 1 |
| Quickstart line budget used | 14 of 15 |
| Specified elements delivered | 12 of 12 |
| Inherited elements removed | 9 of 9 |
| Tracked files changed | 1 of 13 |
| Checks executed and passed | 34 of 34 |

# 8. Summary & Recommendations

**What was delivered.** The repository's only documentation surface was rebuilt from a forty-line file carrying three unresolved merge-conflict markers into a fourteen-line install-and-run quickstart. Every element the specification fixed is present verbatim, nine inherited elements are gone, and the diff is one tracked file with four insertions and thirty deletions. The delivered text is not merely plausible: its three commands were executed as written on a clean Python 3.12.16 environment, its install produced all seven pins at exactly their pinned versions with a clean `pip check`, its boot command brought the ASGI object at `app.py:12` up on the documented address, and both documented URLs answered 200 over HTTP and rendered in a real browser. The first-run database claim holds at 32768 bytes with the three expected tables.

**Where it stands.** Measured against the documentation scope the request defined and the path-to-production work that scope implies, the project is **52% complete**: 7.5 hours delivered of a 14.5-hour total, with 7 hours remaining. The README surface is finished. The handler-summary surface is not, and cannot be, because the file it names — `server.js` — does not exist here: the repository's only JavaScript is a nine-line browser script, and the containment rule forbade creating a stand-in or editing `app.py`. That single undelivered intent is the largest remaining item at 2 hours; the rest is documentation the request's own exclusions removed (test invocation, data-handling warning, working directory) plus the automation and container proof the repository has never had.

**Critical path to production.** Three steps in order: decide the handler-documentation question so `app.py`'s eight routes gain the summaries the request asked for; add the run-from-root sentence, the test command and the data warning to the quickstart, which needs a decision on the fourteen-line budget because each addition makes the file fifteen lines; then put a CI job behind the three tests with a coverage baseline and a Markdown lint. The container build and the artefact ignore rule are housekeeping that can follow.

**Success metrics.** The quickstart must stay under fifteen lines and keep all twelve fixed elements (12 of 12 today). Every documented command must keep resolving to a real artefact — today 7 of 7 pins install exactly, the documented boot serves both URLs, and `shop.db` appears on first run. The suite must stay green at 3 of 3 tests, and the tracked diff must stay confined to the documentation file (1 of 13 files changed today).

| Assessment | Value |
|---|---|
| AAP-scoped completion | **52%** (7.5h of 14.5h) |
| Checks executed and passed | 34 of 34 |
| Documentation surface delivered | `README.md`, 14 lines, 12 of 12 specified elements |
| Undelivered surface | The one-line request-handler summary (no such file in the repository) |
| Open items | 7, totalling 7h |
| Production readiness | **Conditional** — the quickstart is accurate and verified; handler documentation, an automated gate and the container proof are outstanding |

**Assessment.** The documentation change is accurate, contained and verified end to end; it can be handed to a reader today, provided they start from the repository root. It is not a production-ready state for the repository as a whole, and it was never scoped to be: the largest remaining decision is the human's — whether the handler documentation the request wanted should be delivered against `app.py`, the file that actually holds the handlers.

# 9. Development Guide

**System prerequisites**

- Python 3.10 or newer — the documented floor; every command below was executed on Python 3.12.16.
- `pip` inside the virtual environment, and `git` to work with the repository.
- No database server, message broker, Node toolchain, environment variable or secret is required. `shop.db` is a SQLite file created on first run.
- Outbound internet is needed only for the Swagger UI assets that `/docs` loads from `cdn.jsdelivr.net`; the API itself has no network dependency.

**Repository layout**

| Path | Purpose |
|---|---|
| `app.py` | The whole HTTP surface: 8 routes behind a module-level `app = FastAPI(...)` at line 12 |
| `database.py` | Engine and session for `sqlite:///./shop.db`, plus the `get_db` dependency |
| `models.py`, `schemas.py` | SQLAlchemy models (`users`, `products`, `orders`) and the pydantic request contracts |
| `security.py` | PBKDF2-HMAC-SHA256 password hashing (120,000 iterations, per-password salt) and verification |
| `templates/index.html`, `static/app.js` | The single page and its **Load products** control |
| `tests/` | `test_api.py` (health, product validation) and `test_e2e.py` (purchase journey) |
| `requirements.txt`, `Dockerfile` | The seven pinned dependencies and the container definition |

**Environment setup and dependency installation**

Every command runs from the repository root; `static/`, `templates/` and `./shop.db` are resolved relative to it.

```bash
cd <repository root>
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m pip check
```

Expected: activation puts `python` at `.venv/bin/python`; the install resolves the seven pins — `fastapi==0.115.12`, `uvicorn[standard]==0.34.0`, `sqlalchemy==2.0.38`, `pydantic[email]==2.10.6`, `jinja2==3.1.5`, `pytest==8.3.4`, `httpx==0.28.1` — and `pip check` prints `No broken requirements found.` Never install into the system interpreter: it refuses a plain `pip install` as externally managed (PEP 668), which is why the virtual environment comes first.

**Starting the application**

```bash
uvicorn app:app --reload
```

Expected startup log:

```
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [...] using WatchFiles
INFO:     Started server process [...]
INFO:     Application startup complete.
```

To use another address or port — for example when 8000 is occupied — pass them explicitly: `uvicorn app:app --host 127.0.0.1 --port 8100`. The default is `127.0.0.1:8000`, which is what the README documents.

**Verifying the running system**

```bash
curl -s http://127.0.0.1:8000/health                  # {"status":"ok"}
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8000/       # 200
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8000/docs   # 200
curl -s http://127.0.0.1:8000/openapi.json | python -c "import json,sys; d=json.load(sys.stdin); print(d['info']['title'], d['info']['version'], len(d['paths']))"
ls -l shop.db                                          # 32768 bytes on first run
```

Expected: the health payload above, 200 for both documented URLs, `Shop Demo API 1.0.0 7` from the OpenAPI document, and a 32768-byte `shop.db` holding the `users`, `products` and `orders` tables. Open `http://127.0.0.1:8000/` in a browser to see the page and its **Load products** control, and `http://127.0.0.1:8000/docs` for the interactive API documentation.

**Running the tests**

```bash
python -m pytest tests/ -v
```

Expected: `3 passed` — `tests/test_api.py::test_health`, `tests/test_api.py::test_product_validation` and `tests/test_e2e.py::test_customer_purchase_workflow` — in about 0.3 s, with one third-party `DeprecationWarning` from Starlette's test client. Use the `python -m pytest` form: the bare `pytest` console script fails collection with `ModuleNotFoundError: No module named 'app'` because `tests/` is not a package and the script does not put the repository root on `sys.path`. If you must call the script directly, prefix it: `PYTHONPATH=. pytest tests/ -v`.

**Example session**

```bash
B=http://127.0.0.1:8000
curl -s -X POST $B/users -H 'content-type: application/json' \
  -d '{"name":"Ada Lovelace","email":"ada@example.com","password":"StrongPass123"}'
# {"id":1,"name":"Ada Lovelace","email":"ada@example.com"}   (201)

curl -s -X POST $B/login -H 'content-type: application/json' \
  -d '{"name":"Ada Lovelace","email":"ada@example.com","password":"StrongPass123"}'
# {"message":"Login successful","user_id":1}   (200)

curl -s -X POST $B/products -H 'content-type: application/json' \
  -d '{"name":"Test Keyboard","price":49.99,"stock":10}'
# {"id":1,"name":"Test Keyboard","price":49.99,"stock":10}   (201)

curl -s -X POST $B/orders -H 'content-type: application/json' \
  -d '{"user_id":1,"product_id":1,"quantity":2}'
# {"user_id":1,"product_id":1,"total":99.98,"quantity":2,"id":1}   (201)

curl -s $B/orders/1
# the order above, total computed as price × quantity   (200)
```

Payload rules enforced by `schemas.py`: `name` at least 2 characters, `password` at least 8, `price` greater than 0, `stock` at least 0, `quantity` at least 1. Violations return 422 with a field-level explanation; a duplicate email returns 409 and a wrong password 401.

**Troubleshooting**

| Symptom | Cause | Resolution |
|---|---|---|
| `ERROR: Error loading ASGI app. Could not import module "app".` | The command was run outside the repository root, or the virtual environment is not active | `cd` to the repository root and activate `.venv` first |
| `ModuleNotFoundError: No module named 'app'` from `pytest` | The bare console script does not add the repository root to `sys.path` | Use `python -m pytest tests/ -v`, or `PYTHONPATH=. pytest tests/ -v` |
| `error: externally-managed-environment` on `pip install` | Installing into the system interpreter (PEP 668) | Create and activate the virtual environment, then install |
| `ERROR: [Errno 98] Address already in use` | Port 8000 is taken by another process | Pass `--port <free port>` and request that port instead |
| `RuntimeError: Directory 'static' does not exist` or a template-not-found error | Same working-directory problem as the import error | Run from the repository root |
| `/docs` loads a blank or unstyled page while returning 200 | The Swagger UI assets could not be fetched from the CDN | Allow `cdn.jsdelivr.net` (and `fastapi.tiangolo.com` for the icon), or vendor the assets |
| One console error on first page load | The page declares no favicon, so the browser's `/favicon.ico` request returns 404 | Harmless; it repeats once per browser session and affects no rendering |
| `sqlite3` CLI missing when inspecting the database | The CLI is not part of this project's toolchain | `python -c "import sqlite3;print([r[0] for r in sqlite3.connect('shop.db').execute(\"select name from sqlite_master where type='table'\")])"` |

# 10. Appendices

### A. Command Reference

| Purpose | Command |
|---|---|
| Create the virtual environment | `python3.12 -m venv .venv` |
| Activate it | `source .venv/bin/activate` |
| Install the pinned dependencies | `pip install -r requirements.txt` |
| Check dependency consistency | `python -m pip check` |
| Start the application (documented form) | `uvicorn app:app --reload` |
| Start on an explicit address/port | `uvicorn app:app --host 127.0.0.1 --port 8100` |
| Explain which uvicorn is in use | `python -m uvicorn --version` |
| Run the suite | `python -m pytest tests/ -v` |
| Run the suite through the console script | `PYTHONPATH=. pytest tests/ -v` |
| Health check | `curl -s http://127.0.0.1:8000/health` |
| Status code for a documented URL | `curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8000/docs` |
| Inspect the OpenAPI document | `curl -s http://127.0.0.1:8000/openapi.json` |
| List the database tables | `python -c "import sqlite3;print([r[0] for r in sqlite3.connect('shop.db').execute(\"select name from sqlite_master where type='table'\")])"` |
| Reset local data | `rm -f shop.db` |
| Review what the change touched | `git diff --stat origin/0112_01...HEAD` |

### B. Port Reference

| Port | Use | Notes |
|---|---|---|
| 8000 | The application's documented port | uvicorn's default; `Dockerfile` exposes the same port; both documented URLs use it |
| 8100 and above | Alternate local ports | Pass `--port` and request the same port; required when 8000 is occupied |
| — | No other service listens | No database server, cache or queue is used; SQLite is a file, not a socket |

### C. Key File Locations

| File | Role |
|---|---|
| `README.md` | The delivered fourteen-line quickstart — the repository's only documentation surface |
| `app.py` | FastAPI application object (line 12), database bootstrap (line 11), all 8 routes, static and template mounts (lines 13–14) |
| `database.py` | `sqlite:///./shop.db` engine (line 4) and the `get_db` session dependency |
| `models.py` | `User`, `Product`, `Order` tables and their columns, indexes and foreign keys |
| `schemas.py` | `UserCreate`, `ProductCreate`, `OrderCreate` validation contracts |
| `security.py` | `hash_password` / `verify_password` — PBKDF2-HMAC-SHA256, 120,000 iterations, `hmac.compare_digest` |
| `templates/index.html` | The single served page |
| `static/app.js` | The **Load products** fetch-and-render behaviour |
| `tests/test_api.py` | Health and product-validation tests |
| `tests/test_e2e.py` | The register → login → product → order → retrieve journey |
| `requirements.txt` | The seven pinned dependencies |
| `Dockerfile` | `python:3.12-slim` image, port 8000, `uvicorn app:app` command |
| `.gitignore` | Ignores `.venv/`, `__pycache__/`, `.pytest_cache/`, `shop.db`, `.env` |

### D. Technology Versions

| Component | Version | Verified |
|---|---|---|
| Python | 3.12.16 exercised; documented floor 3.10+ | `python -V` |
| FastAPI | 0.115.12 | installed at the pin, `pip check` clean |
| Uvicorn | 0.34.0 with `[standard]` (WatchFiles reloader) | `python -m uvicorn --version` |
| SQLAlchemy | 2.0.38 | installed at the pin |
| Pydantic | 2.10.6 with `[email]` | installed at the pin |
| Jinja2 | 3.1.5 | installed at the pin |
| pytest | 8.3.4 | suite run: 3 passed |
| HTTPX | 0.28.1 | installed at the pin (backs the Starlette test client) |
| SQLite | file-based engine via SQLAlchemy; `shop.db` 32768 bytes on first run | first-boot observation |
| Container base | `python:3.12-slim` | declared in `Dockerfile`; image never built |

### E. Environment Variable Reference

No environment variable, secret or `.env` file is required or read by the application: a search for `os.environ` and `os.getenv` across every module returns nothing, and no `.env` file exists in the tree. The delivered quickstart therefore needs none, and the application boots and serves both documented URLs from an empty environment. `.gitignore` already excludes `.env` should one ever be introduced, and `VIRTUAL_ENV` is set by the virtual environment's activation for the shell only.

### F. Developer Tools Guide

| Tool | Use in this repository |
|---|---|
| `python -m pytest tests/ -v` | The only executable gate; run it before every change to the documentation or the code |
| `python -m pip check` | Confirms the seven pins resolve together; the repository has no other dependency auditor |
| `curl` | Exercises the documented URLs and the API without a browser |
| `python -m uvicorn --version` | Confirms the activated environment resolves the pinned uvicorn rather than a host-global one |
| Browser devtools | Shows the one expected console error (`/favicon.ico` 404) and the `GET /products` request the **Load products** control issues |
| `git diff --stat origin/0112_01...HEAD` | Confirms the change stays confined to `README.md` |
| Swagger UI at `/docs` | Lists the 8 operations and 5 schemas; useful for exploring the API before writing a client |

No Markdown linter, formatter, type checker or coverage tool is configured in this repository; adding one is the remaining automation item recorded in Section 2.2.

### G. Glossary

| Term | Meaning |
|---|---|
| ASGI application object | The module-level `app = FastAPI(...)` at `app.py:12` that `uvicorn app:app` imports and serves |
| Quickstart | The fourteen-line install-and-run text in `README.md` |
| Fixed elements | The twelve content elements the quickstart was required to carry verbatim: title, description, heading, Python floor, `bash` fence, three commands, closing fence, both URLs and the `shop.db` clause |
| Containment | The rule that the change touches only the named documentation file and creates nothing |
| PBKDF2 | The password-hashing scheme in `security.py` (HMAC-SHA256, 120,000 iterations, 16-byte random salt) |
| First-run database | `shop.db`, created by `Base.metadata.create_all(bind=engine)` when `app.py` is imported |
| OpenAPI document | `/openapi.json`, the 7-path schema FastAPI generates, which `/docs` renders |
| Path to production | The work needed before the delivered surface can be depended on in an operated deployment |
