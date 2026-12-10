---
plan_id: 001-persistent-tasks-in-postgres-with-a-web
spec: 001-persistent-tasks-in-postgres-with-a-web
feature: Persistent tasks in Postgres with a web UI to list and create tasks
gitops_app: ika100-demo/taskboard40-gitops
status: draft
repos:
  - id: taskboard40-gitops
    shape: gitops-app
    summary: Declare the postgres database for the Task API and wire the website to the Task API in dev
    acs: [AC-001.1, AC-001.4, AC-001.5]
    order: before-merge
    gitops:
      - {resource: postgres}
      - {uses: postgres, component: taskboard40-api}
      - {env: {TASK_API_URL: 'http://taskboard40-api'}, component: taskboard40-web}
    depends_on: []
    done: false
  - id: taskboard40-api
    shape: service-python
    summary: Keep tasks in Postgres instead of memory
    acs: [AC-001.1, AC-001.2, AC-001.3]
    criteria:
      - "Given tasks \"A\" and \"B\" were created through `POST /tasks` against the database named by `DATABASE_URL`, when the service process is restarted against the same database, then `GET /tasks` returns 200 with both tasks with the same `id`, `title` and `due_date` their create responses returned, in creation order (system AC-001.1) (replaces AC-001.7)"
      - "Given the service stores tasks in the database, when a client sends `POST /tasks` and `GET /tasks`, then the existing contract holds unchanged: 201 with `id`, `title`, `due_date` on create, 200 with a bare JSON array in creation order on list, and 422 in FastAPI's standard body (`detail[].loc` ending in `title` or `due_date`) for a title that is missing, not a string, empty, whitespace-only or longer than 200 characters, or a due date that is not `YYYY-MM-DD` or null, and no task is stored for a 422 (system AC-001.2)"
      - "Given the database is unreachable, when a client sends `POST /tasks` with a valid body, then the response is 503 with the JSON body `{\"detail\": \"storage unavailable\"}` within 5 seconds, and once the database is reachable again `GET /tasks` contains no task from that request (system AC-001.3)"
      - "Given the database is unreachable, when a client sends `GET /tasks`, then the response is 503 with the JSON body `{\"detail\": \"storage unavailable\"}` within 5 seconds (system AC-001.3)"
      - "Given the database is unreachable, including when the service started while it was unreachable, when `GET /ready` and `GET /health` are called, then `/ready` answers 503 and `/health` answers 200; when the database becomes reachable again, `/ready` answers 200 and `POST /tasks` and `GET /tasks` work again without a restart of the service (system AC-001.3)"
    arguments: |
      Connection from `DATABASE_URL` (set by `uses: postgres` in the gitops repo). The table is created by the service at
      startup (idempotent migration); creation order needs a stored sequence or timestamp, since ids are UUIDs. Tests run
      against a real Postgres (testcontainers or the devbox service), not a mock. With storage in the database the
      in-memory notes on a single replica no longer apply. Keep a read-only smoke check of `GET /tasks`.
    depends_on: []
    done: false
  - id: taskboard40-web
    shape: web-nextjs
    summary: Start page that lists tasks and creates a task through the Task API
    acs: [AC-001.4, AC-001.5, AC-001.6, AC-001.7]
    criteria:
      - "Given the Task API at `TASK_API_URL` answers `GET /tasks` with tasks, when a person opens the start page `/`, then the page lists every task in the order the API returned it (creation order), each with its `title` and its `due_date` as `YYYY-MM-DD`, and no date for a task whose `due_date` is null (system AC-001.4)"
      - "Given the Task API answers `GET /tasks` with `[]`, when a person opens `/`, then the page shows the text \"No tasks yet\" (system AC-001.4)"
      - "Given a person is on `/`, when they enter the title \"Buy milk\" and the due date 2027-01-15 in the form's date input and submit, then the website's server (never the browser) sends `POST /tasks` with `{\"title\": \"Buy milk\", \"due_date\": \"2027-01-15\"}` to the Task API, the returned task appears in the page's list without a page reload, and the form is cleared; with the date input left empty it sends `due_date` null (system AC-001.5)"
      - "Given a person is on `/`, when they submit the form with an empty or whitespace-only title or a title longer than 200 characters, then a message is shown at the title field, the typed values stay in the form, and no `POST /tasks` is sent (system AC-001.6)"
      - "Given the Task API answers `POST /tasks` with 422 and a `detail` entry whose `loc` ends in `title` (or `due_date`), when the person submitted the form, then that entry's `msg` is shown at the title (or due date) field and the typed values stay in the form (system AC-001.6)"
      - "Given the Task API is unreachable, does not answer within 5 seconds, or answers `GET /tasks` with anything but 200 and a JSON array, when a person opens `/`, then the page shows \"Tasks could not be loaded. Please try again later.\" in place of the list (system AC-001.7)"
      - "Given the Task API is unreachable, does not answer within 5 seconds, or answers `POST /tasks` with anything but 201 or a 422 naming `title` or `due_date` (such as 503), when a person submits the form, then the form shows \"The task could not be saved. Please try again.\" and keeps the typed values (system AC-001.7)"
    arguments: |
      The start page replaces the template's landing content. The page reads tasks on the server and creates through a
      Server Action or route handler of the website (spec A2: the browser talks only to the website). `TASK_API_URL` is
      read on the server only (never `NEXT_PUBLIC_*`); document it in docs/env-vars.md. Smoke: a read-only check that `/`
      loads, and a `@writes` check that creates a `smoke-<uuid>` task (dev only).
    depends_on: []
    done: false
gitops_pin:
  - service: taskboard40-api
    overlay: dev
    apply_after: taskboard40-api
    note: the gitops entry (postgres, uses) is applied before the merge, so the new image finds DATABASE_URL when it is pinned
  - service: taskboard40-web
    overlay: dev
    apply_after: taskboard40-web
    note: the Task API contract is unchanged, so the website works against the in-memory or the Postgres-backed API
---

## Decomposition

Two component repos change and the gitops repo carries the wiring. The Task API owns persistence, the unchanged API
contract and the outage behaviour (AC-001.1 to AC-001.3). The website owns everything a person sees (AC-001.4 to
AC-001.7). The gitops entry declares the database and wires the website to the API (spec A2, A3). No shared library:
the two repos share one small HTTP contract and no code. There is no `depends_on`: the contract below is the existing
Task API contract plus the 503, so both repos build in parallel. No repo has to be created.

## taskboard40-gitops — Declare the postgres database for the Task API and wire the website to the Task API in dev

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.4, AC-001.5 · **Depends on:** []

AC-001.1 needs a database that outlives Task API restarts: `resource: postgres` declares it (CloudNativePG) and
`uses: postgres` gives taskboard40-api the connection variables, among them `DATABASE_URL`. AC-001.4 and AC-001.5 need
the website to reach the Task API inside the environment (spec A2): `TASK_API_URL: http://taskboard40-api` on
taskboard40-web. The API's replica count stays at its default; the spec allows more replicas but no criterion asks for
them.

## taskboard40-api — Keep tasks in Postgres instead of memory

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3 · **Depends on:** []

Replaces the in-memory store with a Postgres-backed one, read from `DATABASE_URL`. Its own spec 001 AC-001.7 (tasks
lost on restart) is superseded by the persistence criterion. AC-001.2 is a guard: the existing tests of spec 001 keep
passing against the database. AC-001.3 adds the 503 `storage unavailable` answer and a readiness check that follows
the database, with liveness staying healthy (spec A5). Tasks held in memory at the switch are not carried over (A4).

## taskboard40-web — Start page that lists tasks and creates a task through the Task API

**Shape:** `web-nextjs` · **Criteria:** AC-001.4, AC-001.5, AC-001.6, AC-001.7 · **Depends on:** []

The fresh template gets its task page at `/` (A1): a list rendered on the server from `GET /tasks`, and a create form
whose submit goes to the website's server, which calls `POST /tasks` (A2). It checks the title before sending with the
same rules as the API (A6), shows the API's 422 `msg` at the field when one comes back, and uses the fixed texts of A9
for the empty list and for failures. Dates come from a date input and are shown as `YYYY-MM-DD` (A7). No login (A8).

## Contract

Base URL inside the environment: `http://taskboard40-api` (the website reads it from `TASK_API_URL`). No
authentication. All bodies are JSON (`Content-Type: application/json`).

**`POST /tasks`** (provider taskboard40-api, consumer taskboard40-web)

- Request: `{"title": string, "due_date": "YYYY-MM-DD" | null}`; `due_date` may be omitted (means null); unknown extra
  fields are ignored.
- `201`: `{"id": string (UUID, server-generated), "title": string (as sent), "due_date": "YYYY-MM-DD" | null}`.
- `422`: validation failure, FastAPI's standard body (see Errors); no task is stored.
- `503`: `{"detail": "storage unavailable"}` when the database is unreachable; no task is stored.

**`GET /tasks`**

- `200`: a bare JSON array of task objects (same fields as the 201 body) in creation order, no paging, `[]` when empty.
- `503`: `{"detail": "storage unavailable"}` when the database is unreachable.

**Probes of taskboard40-api:** `GET /health` 200 while the process runs, regardless of the database; `GET /ready` 200
when the database answers, else 503.

No events.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    code: missing
    provider: taskboard40-api
    consumers: [taskboard40-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    code: string_too_short
    provider: taskboard40-api
    consumers: [taskboard40-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    code: string_too_long
    provider: taskboard40-api
    consumers: [taskboard40-web]
```

Rules no tool checks:

- `title` must contain at least one non-whitespace character; a whitespace-only title answers 422 with `loc` ending in
  `title` (`type: value_error`). The title is stored as sent, without trimming.
- `due_date` is a calendar date `YYYY-MM-DD` or null; any other value (such as "15.01.2027" or "2027-02-30") answers 422
  with `loc` ending in `due_date`. Past dates are accepted. The website sends the date input's value (`YYYY-MM-DD`) or
  null for an empty input.

### Errors

`service-python` provider:

```yaml
errors:
  status: 422
  body: {list: detail, field: loc, rule: type, message: msg}
  unlisted: {message: "The task could not be saved. Please try again."}
  shown: {taskboard40-web: provider}
```

- `422` from `POST /tasks`: the website shows the `msg` of each `detail` entry at the field its `loc` ends in (`title`
  or `due_date`) and keeps the typed values. A 422 naming no known field is treated as unlisted.
- `503 {"detail": "storage unavailable"}` is listed for both endpoints; the website treats it like an unlisted
  response.
- Unlisted responses (any other status, a body that is not the documented JSON, a connection error, a timeout): on
  `POST /tasks` the form shows "The task could not be saved. Please try again." and keeps the typed values; on
  `GET /tasks` the start page shows "Tasks could not be loaded. Please try again later." in place of the list. The
  website logs status and duration, never the request body.

### Timeouts

- website -> `GET /tasks`: 5 s per request, no retry; on timeout or connection error the page shows the load-failure
  text.
- website -> `POST /tasks`: 5 s per request, never retried (a retry could create the task twice); on timeout or
  connection error the form shows the save-failure text and keeps the values.
- Task API -> Postgres: connect timeout 2 s, statement timeout 3 s, so that the API answers 503 `storage unavailable`
  within 5 s and before the website gives up. A pool connection that fails is discarded; the next request reconnects,
  so no restart is needed after an outage.
- Task API `/ready`: checks the database with a 1 s timeout; 503 when the check fails. `/health` never touches the
  database (spec A5: no restart loop during an outage).

## gitops-app PR

The entry PR (before any component merges) adds the `postgres` resource, `uses: [postgres]` on taskboard40-api and
`TASK_API_URL` on taskboard40-web, rendered for dev. After Argo reconciles: the CloudNativePG cluster
`taskboard40-postgres` is healthy, the API pod has `DATABASE_URL`, and the website pod has `TASK_API_URL`. The current
in-memory API ignores the new variables, so the entry is safe to apply first.

Pins, dev only (promotion is a non-goal): taskboard40-api after its PR merges, then verify `/ready` is 200, create a
task, restart the API pod and see it still listed (AC-001.1). taskboard40-web after its PR merges, then verify the start
page at `taskboard40-web.taskboard40-dev.localhost` lists tasks and creates one (AC-001.4, AC-001.5).
