# SimulTrain

A project-management business game modelled on the flow described in [behavior.md](behavior.md):
landing page → dedicated sign-in with Yandex, VK, Odnoklassniki, Mail.ru or Google → simulation dashboard → simulation control → a running project clock,
mail, phone calls, decisions, resource management, managed risks, and live Cost / Schedule / Quality / Motivation indexes.
The original "Webshop Launch" scenario has a one-week demo and a full nine-week game with 40 activities,
20 core decisions, and 12 optional managed risks. Scenario content and scoring rules are original.

Stack: Vue 3 + Pinia + Tailwind CSS v4 (Vite), FastAPI + SQLAlchemy 2, PostgreSQL 16, nginx.
UI and scenario in English and Russian. Sign-in with Yandex ID, VK ID (VK, Odnoklassniki, Mail.ru) or Google.

## Quick start

```sh
cp .env.example .env   # fill in the Yandex ID, VK ID and Google apps and SESSION_SECRET
docker compose up --build
```

Open http://localhost:8080, sign in and press **New simulation**. Choose **Demo** for week 1 or **Full**
for the complete 45-working-day project. The dashboard keeps any number of independent runs and can permanently
delete a run after confirmation. A project day takes 2 min at **Test**, 5 min at **Fast**, or 7 min
at **Normal** speed. Demo therefore takes 10/25/35 min and Full takes 90/225/315 min, excluding pauses.

## Configuration

All settings come from environment variables; `docker compose` reads them from `.env`.

| Variable | Default | Purpose |
| --- | --- | --- |
| `YANDEX_CLIENT_ID`, `YANDEX_CLIENT_SECRET` | — (required) | App credentials from https://oauth.yandex.ru |
| `YANDEX_REDIRECT_URI` | `http://localhost:8080/auth/login-yandex` | Must equal a Redirect URI registered in the Yandex app |
| `VK_CLIENT_ID` | — (required in production) | VK ID app id from https://id.vk.com/about/business (VK, Odnoklassniki, Mail.ru sign-in). The app's secret and service keys are not used |
| `VK_REDIRECT_URI` | `http://localhost:8080/auth/login-vk` | Must equal a trusted Redirect URL of the VK ID app |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | — (required in production) | OAuth client ("Web application") from https://console.cloud.google.com/apis/credentials. The id ends in `.apps.googleusercontent.com` |
| `GOOGLE_REDIRECT_URI` | `http://localhost:8080/auth/login-google` | Must equal an Authorized redirect URI of the Google OAuth client |
| `SESSION_SECRET` | — (required) | Signs the login cookie; keep it stable or everybody is signed out on restart |
| `COOKIE_SECURE` | `false` | `true` when served over https; must be `false` on plain-http localhost |
| `DATABASE_URL` | `sqlite:///./simultrain.db` | SQLAlchemy URL; compose points it at the `db` service |
| `POSTGRES_USER` / `_PASSWORD` / `_DB` | `simultrain` | Postgres container credentials |
| `WEB_PORT` | `8080` | Host port of the web container (local `docker-compose.yml`) |
| `VIRTUAL_HOST` | `pmsim.pmi.moscow` | Production only: hostname nginx-proxy routes to the web container |
| `WEB_HOST_PORT` | `8086` | Production only: loopback port of the web container, for debugging on the host |

Redirect URIs to register in the Yandex app, the VK ID app and the Google OAuth client:

| Environment | Yandex redirect URI | VK ID redirect URL | Google redirect URI |
| --- | --- | --- | --- |
| Production | `https://pmsim.pmi.moscow/auth/login-yandex` | `https://pmsim.pmi.moscow/auth/login-vk` | `https://pmsim.pmi.moscow/auth/login-google` |
| `docker compose` on localhost | `http://localhost:8080/auth/login-yandex` | `http://localhost:8080/auth/login-vk` | `http://localhost:8080/auth/login-google` |
| Vite dev server | `http://localhost:5173/auth/login-yandex` | `http://localhost:5173/auth/login-vk` | `http://localhost:5173/auth/login-google` |

Use the same host in the browser as in the redirect URI (`localhost` and `127.0.0.1` have separate cookies).

## Local development

Requires Node 22+ (CI uses 22, the web image is built on `node:22-alpine`) and Python 3.11+ (CI and the API image use 3.12).

```sh
docker compose up -d db                      # or any Postgres
cd backend && pip install -r requirements.txt
export DATABASE_URL=postgresql+psycopg://simultrain:simultrain@localhost:5432/simultrain
export YANDEX_CLIENT_ID=... YANDEX_CLIENT_SECRET=... SESSION_SECRET=dev-secret COOKIE_SECURE=false
export YANDEX_REDIRECT_URI=http://localhost:5173/auth/login-yandex
export VK_REDIRECT_URI=http://localhost:5173/auth/login-vk
export GOOGLE_REDIRECT_URI=http://localhost:5173/auth/login-google
uvicorn app.main:app --reload
cd frontend && npm install && npm run dev    # http://localhost:5173, proxies /api and /auth to :8000
```

To reach the database from the host, add `ports: ["5432:5432"]` to the `db` service.
Without `DATABASE_URL` the backend uses a local SQLite file.

## Tests

```sh
cd backend && pytest -q          # or: docker compose exec api pytest -q
cd frontend && npm test          # Vitest + jsdom
```

- **Backend** ([backend/tests](backend/tests)) runs against a throwaway SQLite database. Yandex, VK ID and Google are replaced
  by `FakeYandex` / `FakeVk` / `FakeGoogle` in [conftest.py](backend/tests/conftest.py); the `login()` helper walks the real redirect
  flow, and the `auth_client` fixture is a signed-in client. Covers clock maths, rules, demo and 45-day full-game flows,
  scenario integrity, deterministic risk outcomes, response effects, a successful managed playthrough,
  sign-in (state check, open-redirect guard, errors), per-user access, multi-session summaries, running-session deletion and the schema upgrade.
- **Frontend** ([frontend/src/\_\_tests\_\_](frontend/src/__tests__)) stubs `fetch`. Covers the API client,
  auth and sim stores, router guard, bilingual landing and dedicated login pages, the multi-simulation dashboard,
  confirmed deletion, mode/risk controls, risk register and final score.

## Production deployment

Production runs at https://pmsim.pmi.moscow behind the shared nginx-proxy on `pmi_network`, deployed with the
manual **Manual deploy production** workflow. See **[deployment.md](deployment.md)** for the architecture,
one-time server setup, GitHub secrets, deploying, rollback, backups and troubleshooting.

## Architecture

### Deployment

```mermaid
flowchart LR
  B[Browser] -->|"/  (static SPA)"| W[web: nginx]
  W -->|"/api/*, /auth/*"| A[api: FastAPI / uvicorn]
  A --> D[(db: PostgreSQL)]
  B <-->|OAuth redirects| Y[Yandex ID]
  A -->|token + user info| Y
  B <-->|OAuth redirects| V[VK ID: VK, OK, Mail.ru]
  A -->|token + user info| V
  B <-->|OAuth redirects| G[Google]
  A -->|token + user info| G
```

Three containers from [docker-compose.yml](docker-compose.yml):

- **web** — multi-stage [frontend/Dockerfile](frontend/Dockerfile): Vite builds the SPA, nginx serves it.
  [nginx.conf](frontend/nginx.conf) proxies `/api/` (with buffering off for server-sent events) and `/auth/`
  (the Yandex, VK ID and Google redirect URIs) to the API, and falls back to `index.html` for client-side routes.
- **api** — FastAPI on uvicorn ([backend/Dockerfile](backend/Dockerfile)). Stateless apart from the
  database, so it can be restarted at any time; the clock catches up on the next request.
- **db** — PostgreSQL 16 with a named volume. JSON columns use `JSONB` on Postgres and plain `JSON` on SQLite.

The browser only ever talks to one origin, so the session cookie is first-party and there is no CORS setup.

### Backend layout

```
backend/app/
  main.py            app, middleware, error mapping, DB init + seed on startup
  db.py              engine and session factory from DATABASE_URL
  models.py          SQLAlchemy tables
  schemas.py         request bodies (pydantic)
  auth.py            Yandex, VK ID and Google clients, cookie settings, current_user dependency
  routers/           thin HTTP layer: auth, scenarios, sessions
  engine/            the game, no HTTP
    clock.py         project time <-> real time
    schedule.py      critical path method over the baseline plan
    scenario.py      cached in-memory view of a scenario
    rules.py         pure functions: work, cost, EV/PV, indexes, effects
    leveling.py      resource-leveling proposal
    risks.py         deterministic risk probabilities, responses and impacts
    sim.py           session lifecycle, score and the JSON view
  seed/              built-in scenario content
```

Routers parse input, resolve the user, lock the session row and call `engine.sim`. The engine raises
`SimError(status, message)`, which [main.py](backend/app/main.py) turns into `{"detail": ...}` responses.
[rules.py](backend/app/engine/rules.py), [schedule.py](backend/app/engine/schedule.py),
[clock.py](backend/app/engine/clock.py), [leveling.py](backend/app/engine/leveling.py) and
[risks.py](backend/app/engine/risks.py) contain the core game calculations and are unit-tested.

### The clock

The server owns time. A session stores `minutes` (project minutes since Monday 8:00 of week 1),
`status` (`ready | running | paused | ended`) and `last_tick_at`.

- Days run 8:00–19:00 on the clock (660 project minutes), people work 9:00–17:00, weekends are skipped.
- Speed is real seconds per project day: `test` 120, `fast` 300, `demo` 420. A five-day week therefore takes 600, 1500, or 2100 seconds.
- Frozen `config.mode` selects the endpoint: week 1 for `demo` or the scenario's day 45 for `full`.
- Nothing runs in the background. Every request for a running session calls `sim.advance`, which moves
  the clock by `elapsed real seconds × speed factor` and replays each completed project hour in order:

```
for each hour boundary passed:
    if work hour: rules.work_hour()     # progress, cost, overload penalties
    deliver due events                  # mail / phone / meetings, effects, decisions, risk triggers
    auto-resolve decisions past deadline with their default option
    write a snapshot                    # indexes, AC/EV/PV, hours
at the selected endpoint: force-resolve open decisions, status = ended
```

Because every hour is replayed, the result does not depend on how often the client polls.
The session row is read with `SELECT … FOR UPDATE`, so concurrent requests can't double-count time.

### Session state

Fast-changing numbers (progress per activity, quality, motivation, overrides, delivered events) live in
one JSON column, `sessions.state`, so a tick is a single-row update. Everything that is a list the player
interacts with has its own table.

| Table | Holds |
| --- | --- |
| `users` | Yandex ID, VK ID or Google id, login, email, display name, avatar |
| `sessions` | owner, frozen settings (`config`), clock, `state` JSON |
| `assignments` | who works on what, at what percent |
| `messages` | delivered mail and phone calls, read flag |
| `session_decisions` | opened decisions, deadline, chosen option, `team` or `auto` |
| `snapshots` | hourly index time series for reports |
| `action_log` | every player action; unique `client_action_id` makes writes idempotent |

Settings are frozen at creation: `config` is never changed afterwards.

### Scenario content

Scenario tables (`scenarios`, `activities`, `dependencies`, `resources`, `resource_weeks`,
`default_assignments`, `scenario_events`, `decisions`, `decision_options`, `scenario_risks`) hold authored
content with texts as `{"en": ..., "ru": ...}`.

- The built-in "Webshop Launch" scenario lives in Python in [seed/webshop.py](backend/app/seed/webshop.py).
  [seed/\_\_init\_\_.py](backend/app/seed/__init__.py) rewrites it on every start, so content edits reach
  existing databases. Sessions refer to activities and people by number, so replacing rows is safe.
- [scenario.py](backend/app/engine/scenario.py) loads a scenario once into dataclasses, runs CPM to get
  early/late dates, slack and the critical path, and caches it per process. Its full critical path ends on day 45.
- An event has a time, a channel (`mail`, `phone`, `meeting`), optional effects and an optional decision.
  A decision has options with effects, feedback, a learning point, a default and a deadline in project hours.
- Risk definitions link an identification event, a response decision, and a later trigger-review event.
  Response options can spend money and specify probability/impact multipliers. Outcomes use a stable SHA-256
  draw from session id and risk key, so reloading or changing poll frequency cannot reroll a risk.
  Risks are available only in full sessions with `risk: true`; demo configs always disable them.

### Rules and scoring

Formulas are documented at the top of [rules.py](backend/app/engine/rules.py). In short:

- Each work hour, everyone assigned to a ready activity (all predecessors done) adds
  `share × pace` hours of progress and is paid `share × rate`. Load above 100% is scaled down.
- `pace = (0.7 + 0.3 × motivation/100) × difficulty pace`.
- Over-allocated people cost motivation and quality every work hour.
- Schedule index = SPI = EV / PV. Cost index = budget at completion / estimate at completion.
- Harmful decision effects are multiplied by the matching difficulty (easy 0.7, standard 1.0, hard 1.3).
  Risk difficulty additionally scales occurrence probability; the selected response scales probability and impact.
- The final 0–100 score is the mean of the four indexes capped at 100. Gold starts at 90, Silver at 75,
  and Bronze at 60. Badges recognise budget, schedule, quality, motivation, and timely risk management.

### Authentication

Players sign in with Yandex ID, with VK ID, which also covers Odnoklassniki and Mail.ru accounts, or with
Google. The dedicated `/login` page lists the five options and returns the player to their requested page.

Yandex ID uses the OAuth 2.0 authorization code flow ([auth.py](backend/app/auth.py),
[routers/auth.py](backend/app/routers/auth.py)):

```
Browser            API                                  Yandex
  | GET /api/auth/yandex/login?next=/control
  |------------------>| store random state + next in cookie
  |<---- 302 ---------| to oauth.yandex.ru/authorize?client_id&redirect_uri&state
  |------------------------------------------------------->| user consents
  |<------------------------------------------------------ 302 /auth/login-yandex?code&state
  |------------------>| check state (single use)
  |                   |--- POST /token (code, client secret) -->|
  |                   |--- GET login.yandex.ru/info ----------->|
  |                   | upsert users row, cookie uid = user.id
  |<---- 302 next ----|
```

VK ID uses OAuth 2.1 with PKCE, as a public client (no client secret):

```
Browser            API                                  VK ID
  | GET /api/auth/vk/login?provider=vk|ok|mail&next=/control
  |------------------>| store state, next, PKCE code_verifier in cookie
  |<---- 302 ---------| to id.vk.com/authorize?client_id&redirect_uri&state&code_challenge(S256)
  |                   |   &scope=email&provider=vkid|ok_ru|mail_ru
  |------------------------------------------------------->| user consents
  |<------------------------------------------------------ 302 /auth/login-vk?code&state&device_id
  |------------------>| check state (single use)
  |                   |--- POST /oauth2/auth (code, code_verifier, device_id) -->|
  |                   |--- POST /oauth2/user_info ------------------------------>|
  |                   | upsert users row by vk_id, cookie uid = user.id
  |<---- 302 next ----|
```

Google uses the OpenID Connect authorization code flow as a confidential client: the client secret plus PKCE.

```
Browser            API                                  Google
  | GET /api/auth/google/login?next=/control
  |------------------>| store state, next, PKCE code_verifier in cookie
  |<---- 302 ---------| to accounts.google.com/o/oauth2/v2/auth?client_id&redirect_uri&state
  |                   |   &code_challenge(S256)&scope=openid email profile
  |------------------------------------------------------->| user consents
  |<------------------------------------------------------ 302 /auth/login-google?code&state
  |------------------>| check state (single use)
  |                   |--- POST oauth2.googleapis.com/token (code, client secret, code_verifier) -->|
  |                   |--- GET openidconnect.googleapis.com/v1/userinfo ------------------------->|
  |                   | upsert users row by google_id (the "sub" claim), cookie uid = user.id
  |<---- 302 next ----|
```

- A user row has exactly one of `yandex_id`, `vk_id` or `google_id`. Signing in with different providers
  gives separate accounts; they are never merged by e-mail. A Google e-mail is stored only when Google marks
  it verified.

- The login cookie is Starlette's signed `SessionMiddleware` cookie (`simultrain_session`, HttpOnly,
  SameSite=Lax, 30 days, Secure when `COOKIE_SECURE=true`). No tokens are stored; the provider is only asked
  during sign-in.
- `next` must be a same-site path; anything else becomes `/`.
- `current_user` guards every `/api/sessions` route. A session belongs to the user who created it;
  someone else's session returns 404, as if it did not exist.
- On startup `upgrade_schema()` adds `sessions.user_id` to databases created before sign-in existed
  (`create_all` never alters tables). Sessions from that time have no owner and are no longer reachable.
  It also adds `users.vk_id` and `users.google_id`, and makes `users.yandex_id` optional (on SQLite by rebuilding the table).

### Frontend

```
frontend/src/
  main.js, App.vue   app bootstrap
  router.js          routes and the sign-in guard
  api.js             fetch wrapper; errors carry .status and the server detail
  stores/auth.js     signed-in user, login redirect, logout
  stores/sim.js      current session state, SSE connection, actions
  pages/             Landing, Login, Simulations (dashboard), Control (settings), Sim (game shell)
  views/             Office, Budget, Gantt, Team, Network, Reports, Calendar, Control, Help
  components/        clock button, mail drawer, decision / task / end modals, charts, form controls
  i18n/              en / ru strings and the in-game guide
```

- Routes: `/` and `/login` (public), `/simulations`, `/control` and `/sim/:id/:view` (need sign-in). The guard asks `/api/auth/me`
  once and otherwise sends the browser to `/login?next=<full path>`; OAuth errors return to the same dedicated page.
- The server is the source of truth. Every action returns the full session state, which replaces the
  store's copy. The dashboard loads compact summaries for all owned runs; only the opened simulation
  keeps live state. While its clock runs, the store opens `GET /api/sessions/{id}/stream` (server-sent
  events, one state per second) and closes it when the clock stops or the run is deleted.
- Each write sends a fresh `client_action_id`, so a retried request is not applied twice.
- A 401 during play (cookie expired, signed out elsewhere) sends the player to sign in and back.
- The last session id is kept in `localStorage` for "Continue last simulation"; the UI language too.

## API

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Liveness |
| GET | `/api/auth/yandex/login?next=/path` | Redirect to Yandex ID |
| GET | `/auth/login-yandex` | Yandex redirect URI: sign in, back to `next` |
| GET | `/api/auth/vk/login?provider=vk\|ok\|mail&next=/path` | Redirect to VK ID (VK, Odnoklassniki, Mail.ru) |
| GET | `/auth/login-vk` | VK ID redirect URL: sign in, back to `next` |
| GET | `/api/auth/google/login?next=/path` | Redirect to Google |
| GET | `/auth/login-google` | Google redirect URI: sign in, back to `next` |
| GET | `/api/auth/me` | Signed-in user, or 401 |
| POST | `/api/auth/logout` | Sign out |
| GET | `/api/scenarios` | Scenario list |
| GET | `/api/sessions` | Current user's session summaries, newest first |
| POST | `/api/sessions` | Create an independent session with frozen settings |
| GET | `/api/sessions/{id}` | Full state |
| DELETE | `/api/sessions/{id}` | Permanently delete a session and all its progress, including while running |
| GET | `/api/sessions/{id}/stream` | SSE state stream |
| GET | `/api/sessions/{id}/snapshots` | Index time series for reports |
| POST | `/api/sessions/{id}/clock/start` · `/pause` | Clock control |
| PUT | `/api/sessions/{id}/assignments` | Replace assignments (clock must be paused) |
| POST | `/api/sessions/{id}/leveling` | Resource-leveling proposal |
| POST | `/api/sessions/{id}/messages/{mid}/read` | Mark message read |
| POST | `/api/sessions/{id}/decisions/{did}` | Choose an option, or `postpone` |

All `/api/sessions` calls need a signed-in user (401 otherwise); another user's session is 404.
Write calls accept an optional `client_action_id`; a repeated id is ignored. Errors are
`{"detail": "..."}` with 400 / 404 / 409 / 422.

## Outside this version

The demo intentionally stops after week 1. In both modes, RACI matrix, multi-period play, licenses and
the trainer desk are not implemented; RACI remains disabled on the control page.
