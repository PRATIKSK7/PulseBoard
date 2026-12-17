<div align="center">

<img src="docs/assets/pulseboard-banner.svg" alt="PulseBoard — Uptime Monitoring, UTC Latency Analytics, and Incident Management" width="100%" />

# PulseBoard

**SSRF-hardened website uptime monitoring, UTC latency analytics, and automated incident management for engineering teams.**

[![Node.js](https://img.shields.io/badge/Node.js-%E2%89%A520-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express 4](https://img.shields.io/badge/Express-4.21-1e293b?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![React 18](https://img.shields.io/badge/React-18.3-0284c7?style=flat-square&logo=react&logoColor=white)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%208-059669?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Vite 5](https://img.shields.io/badge/Vite-5.4-4f46e5?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)

[Repository](https://github.com/PRATIKSK7/PulseBoard) · [Architecture](docs/ARCHITECTURE.md) · [API Reference](docs/API.md) · [Security Model](docs/SECURITY.md) · [Screenshot Gallery](docs/SCREENSHOTS.md)

</div>

---

## Product Overview

PulseBoard is a full-stack MERN operational monitoring platform designed to monitor HTTP/HTTPS service availability, surface historical latency trends, and track outages automatically without sacrificing security or concurrency safety.

### What Problem PulseBoard Solves

- **Prevents SSRF exploitation in user-configured monitors:** Target URLs undergo strict canonical parsing, IP/hostname blocklist checks (loopback, RFC 1918 private subnets, cloud metadata endpoints), DNS resolution validation, and **pinned-DNS socket connections** on every check.
- **Eliminates split-brain polling and duplicate check records:** Manual triggers and background scheduler workers coordinate through shared **atomic MongoDB lock leases** (`checkLockToken`, `checkLockExpiresAt`). Stale workers fail safely with `MONITOR_CLAIM_LOST` before touching monitor state, check history, or incidents.
- **Prevents duplicate outage incidents:** Failure checks atomically open or increment a single open incident guarded by a MongoDB partial unique index, and recovery checks resolve it automatically.
- **Avoids misleading SLA telemetry:** Uptime percentages are strictly derived from persisted `MonitorCheck` executions in UTC—windows with no observations report `No data` (`null`) and render uninterpolated gaps (`connectNulls={false}`).

### Who Benefits

- **Backend & Platform Engineers** monitoring APIs, webhooks, and customer-facing endpoints with auditable UTC check trails.
- **Engineering Teams** needing strict multi-tenant data isolation (`req.user.id` scoping), cookie-based sessions, and automated failure-to-recovery incident timelines.

---

## Application Screenshots

All screenshots below are genuine captures (`1440×900`) from the running React + Vite frontend integrated live with the Express backend and MongoDB Atlas. Full annotations live in [`docs/SCREENSHOTS.md`](docs/SCREENSHOTS.md).

<table>
  <tr>
    <td width="50%">
      <strong>Monitoring Overview (<code>/dashboard</code>)</strong><br />
      <img src="docs/screenshots/dashboard.png" alt="PulseBoard Monitoring Overview Dashboard" />
    </td>
    <td width="50%">
      <strong>Monitor Inventory (<code>/monitors</code>)</strong><br />
      <img src="docs/screenshots/monitors.png" alt="PulseBoard Monitor Management List" />
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>Monitor Telemetry &amp; UTC Charts (<code>/monitors/:id</code>)</strong><br />
      <img src="docs/screenshots/monitor-details.png" alt="PulseBoard Monitor Details and Analytics" />
    </td>
    <td width="50%">
      <strong>Mixed Uptime &amp; Cursor Check History (<code>/monitors/:id</code>)</strong><br />
      <img src="docs/screenshots/check-history.png" alt="PulseBoard Check History and Stacked Activity Chart" />
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>Create Monitor (<code>/monitors/new</code>)</strong><br />
      <img src="docs/screenshots/create-monitor.png" alt="PulseBoard Create Monitor Form" />
    </td>
    <td width="50%">
      <strong>Automated Incidents (<code>/incidents</code>)</strong><br />
      <img src="docs/screenshots/incidents.png" alt="PulseBoard Incidents List" />
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>Incident Audit Detail (<code>/incidents/:id</code>)</strong><br />
      <img src="docs/screenshots/incident-details.png" alt="PulseBoard Incident Detail View" />
    </td>
    <td width="50%">
      <strong>Sign In (<code>/login</code>)</strong><br />
      <img src="docs/screenshots/login.png" alt="PulseBoard Login Screen" />
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <strong>Create Account (<code>/register</code>)</strong><br />
      <img src="docs/screenshots/register.png" alt="PulseBoard Registration Screen" width="75%" />
    </td>
  </tr>
</table>

---

## Core Implemented Features

### Authentication & Session Security

- Email/password registration (`bcrypt` hashing) and sign-in with email normalization and strict input validation.
- Stateless `HS256` JWT sessions stored strictly in **HTTP-only** `pulseboard_token` cookies (`SameSite=Lax`, `Secure` in production)—zero browser storage (`localStorage` / `sessionStorage`) usage.
- Double-submit HMAC-SHA256 CSRF protection (`pulseboard_csrf` cookie + `X-CSRF-Token` header + `Origin`/`Referer` validation) enforced on authenticated mutations including `POST /api/auth/logout`.
- Automatic React Query cache clearance (`queryClient.clear()`) on logout or `401` expiration.

### Monitor Management & Execution

- Full monitor CRUD supporting `GET`, `HEAD`, `POST`, `PUT`, `PATCH`, `DELETE`, and `OPTIONS`, configurable poll intervals (`30–86400s`), and timeouts (`1000–30000ms`).
- On-demand **Check Now** manual checks protected by per-user rate limiting and distributed MongoDB lock acquisition (`409 Conflict` when busy or paused).
- Concurrency-bounded background polling scheduler (`SCHEDULER_ENABLED`, `SCHEDULER_POLL_INTERVAL_MS`, `SCHEDULER_BATCH_SIZE`, `SCHEDULER_MAX_CONCURRENCY`) with non-overlapping poll cycles and graceful shutdown draining.

### Check History, UTC Analytics & Incidents

- **Cursor-paginated check history** (`GET /api/monitors/:id/checks`) sorted deterministically by `{ checkedAt: -1, _id: -1 }` with canonical base64url keyset cursors (`timestampMs.objectId`), `limit+1` lookahead, and page-retention on pagination retry errors.
- **UTC Analytics (`24h` | `7d` | `30d`)** powered by a MongoDB `$facet` pipeline computing observed check-based uptime, finite `avgMs`/`minMs`/`maxMs`/`sampleCount`, and uniform UTC buckets (`24 × 1h`, `28 × 6h`, `30 × 1d`).
- **Automated Incident Lifecycle** that opens or increments an incident on failure checks (enforced by a partial unique open-incident index) and auto-resolves on recovery checks.

### Defense-in-Depth & Data Isolation

- Multi-layer SSRF guardrails blocking loopback, private subnets, CGNAT, ULA, IPv6-mapped IPv4, link-local, and cloud metadata IPs with pinned-DNS socket lookups (`safeHttpRequest.js`) and `1 MB` response caps.
- Strict `req.user.id` ownership filtering across all monitor, history, analytics, and incident queries.
- Partial-data disclosure banners on overview accounts exceeding the `limit=100` API page ceiling and page-scope notices on client-side search/status filters.

---

## How It Works

```mermaid
flowchart LR
  User["User Browser"] -->|"React 18 + Vite"| UI["Dashboard SPA\n(TanStack Query + Axios)"]
  UI -->|"Cookies + X-CSRF-Token"| API["Express 4 API (/api)"]
  API --> Sec["Auth JWT Cookie\nHMAC CSRF + Rate Limits"]
  Sec --> Ctrl["Monitor / Auth / Incident Controllers"]
  Ctrl --> Lock["Shared MongoDB Lock Service\n(60s Token Lease)"]
  Sched["Background Scheduler\n(Bounded Workers)"] --> Lock
  Lock --> Engine["Monitor Check Engine"]
  Engine --> SafeHTTP["SSRF Validator +\nPinned-DNS HTTP Client"]
  Engine --> Inc["Incident Automation Service"]
  Ctrl --> DB[("MongoDB Atlas")]
  Lock --> DB
  Engine --> DB
  Inc --> DB
```

Deep dive into persistence ordering, concurrency fencing, and schema indexing: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## Technology Stack

| Layer              | Technologies Used (`package.json`)                                                                                                                                    |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Frontend**       | React `18.3.1`, Vite `5.4.11`, React Router DOM `6.28.1`, TanStack React Query `5.62.8`, Axios `1.7.9`, Custom CSS (dark navy/cyan design tokens)                     |
| **Charts & Icons** | Recharts `2.15.0`, Lucide React `0.468.0`                                                                                                                             |
| **Backend**        | Node.js (`>=20`, ES Modules), Express `4.21.2`, Zod `3.24.1`, Pino `9.6.0` & `pino-http` `10.3.0`                                                                     |
| **Database**       | MongoDB / MongoDB Atlas with Mongoose `8.9.3` (`strictQuery: true`)                                                                                                   |
| **Authentication** | `jsonwebtoken` `9.0.3` (`HS256`), `bcrypt` `6.0.0`, `cookie-parser` `1.4.7`                                                                                           |
| **Security**       | `helmet` `8.0.0`, `cors` `2.8.5`, `express-rate-limit` `7.5.0`, HMAC-SHA256 CSRF middleware, custom DNS-pinned SSRF guard (`node:net`, `node:dns/promises`)           |
| **Testing & QA**   | Vitest `2.1.8`, Supertest `7.0.0`, Testing Library (`@testing-library/react` `16.1.0`, `jest-dom`, `user-event`), `jsdom` `25.0.1`, ESLint `9.17.0`, Prettier `3.4.2` |

---

## Architecture & Repository Structure

```text
PulseBoard/
├── client/                         # React 18 + Vite frontend SPA
│   ├── .env.example                # Frontend env template (VITE_API_BASE_URL=/api)
│   ├── vite.config.js              # Dev server proxy (/api -> backend) & Vitest jsdom config
│   └── src/
│       ├── app/                    # QueryClient, AuthProvider, BrowserRouter & route table
│       ├── components/             # Layout shell, Auth inputs, AnalyticsChart, HistoryTable, MonitorForm/Table
│       ├── features/               # AuthContext/guards, Axios API wrappers, TanStack Query hooks
│       ├── lib/                    # apiClient (CSRF & 401 handling), UTC formatters, queryKeys
│       ├── pages/                  # Login, Register, Overview, Monitors CRUD/Detail, Incidents, NotFound
│       ├── styles/                 # globals.css, auth.css, dashboard.css
│       └── test/                   # Vitest + React Testing Library test suites
├── server/                         # Express 4 + Mongoose API & scheduler
│   ├── .env.example                # Backend env template (PORT, MONGODB_URI, JWT_SECRET, limits, scheduler)
│   ├── vitest.config.js            # Node environment Vitest config
│   └── src/
│       ├── config/                 # Zod env validation & MongoDB connect/disconnect lifecycle
│       ├── controllers/            # auth, health, monitor, incident HTTP handlers
│       ├── middleware/             # authMiddleware, csrfProtection, rateLimiters, errorHandler, notFound
│       ├── models/                 # User, Monitor, MonitorCheck, Incident schemas & indexes
│       ├── routes/                 # /api/health, /api/auth, /api/monitors, /api/incidents
│       ├── security/               # ssrfProtection.js & safeHttpRequest.js
│       ├── services/               # Lock service, check engine, UTC analytics, incidents, scheduler
│       ├── utils/                  # HTTP-only cookie helpers & JWT utilities
│       └── validators/             # Strict Zod validation schemas
├── docs/                           # Technical documentation, SVG assets & genuine screenshots
│   ├── assets/                     # pulseboard-logo.svg, pulseboard-banner.svg
│   ├── screenshots/                # 9 genuine 1440px UI captures
│   ├── API.md                      # Endpoint reference
│   ├── ARCHITECTURE.md             # System topology, locks & schema details
│   ├── SCREENSHOTS.md              # Screenshot inventory & responsive notes
│   └── SECURITY.md                 # Security architecture & threat mitigations
└── README.md
```

---

## Installation & Local Setup

### Prerequisites

- **Node.js `>= 20`** (`v22.16.0` verified locally) and **npm `>= 10`**
- **MongoDB** (MongoDB Atlas URI or reachable local `mongod` instance)

### 1. Clone & Install Dependencies

```bash
git clone https://github.com/PRATIKSK7/PulseBoard.git
cd PulseBoard

cd server && npm ci
cd ../client && npm ci
```

### 2. Configure Environment Files

Copy the example templates locally (never commit `.env` files):

```bash
cp server/.env.example server/.env
cp client/.env.example client/.env
```

Generate a cryptographically random `JWT_SECRET` (at least 32 characters):

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Edit `server/.env` and provide:

- `MONGODB_URI` — your MongoDB Atlas connection string (or local URI) pointing to a dedicated database such as `pulseboard_test` or `pulseboard`.
- `JWT_SECRET` — the generated random secret.
- `CLIENT_ORIGIN=http://localhost:5173`

> **macOS Port Note (`5000` vs `5001`):**
> `server/.env.example` defaults to `PORT=5000` and `client/vite.config.js` proxies `/api` to `http://localhost:5000`. On macOS, **ControlCenter (AirPlay Receiver)** commonly occupies port `5000`. When running the backend on `PORT=5001` in `server/.env`, start Vite with an explicit API target:
>
> ```bash
> VITE_API_BASE_URL=http://localhost:5001/api npm run dev
> ```
>
> _(Alternatively, update `client/.env` locally to `VITE_API_BASE_URL=http://localhost:5001/api` while keeping `CLIENT_ORIGIN=http://localhost:5173` in `server/.env`.)_

### 3. Start Backend & Frontend

```bash
# Terminal 1 — Express API (port 5000 default, or 5001 on macOS)
cd server
npm run dev

# Terminal 2 — React + Vite Frontend (http://localhost:5173)
cd client
npm run dev
```

Open **`http://localhost:5173`** in your browser.

---

## Environment Variables

Templates live in [`server/.env.example`](server/.env.example) and [`client/.env.example`](client/.env.example).

### Backend (`server/.env`)

| Variable                            | Required     | Default / Example                      | Description                                                                                                                     |
| ----------------------------------- | ------------ | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `NODE_ENV`                          | Optional     | `development`                          | `development` \| `test` \| `production`                                                                                         |
| `PORT`                              | Optional     | `5000`                                 | API listen port (`1–65535`; use `5001` if macOS ControlCenter uses `5000`)                                                      |
| `MONGODB_URI`                       | **Required** | `mongodb://127.0.0.1:27017/pulseboard` | MongoDB / MongoDB Atlas connection string                                                                                       |
| `CLIENT_ORIGIN`                     | **Required** | `http://localhost:5173`                | Allowed CORS & CSRF origin URL                                                                                                  |
| `JWT_SECRET`                        | **Required** | _(min 32 chars)_                       | Signing secret for `HS256` JWTs and derived HMAC CSRF keys                                                                      |
| `ALLOW_PRIVATE_TARGETS`             | Optional     | `false`                                | Non-production override allowing RFC 1918/localhost targets (forced `false` in `production`; cloud metadata IPs always blocked) |
| `LOG_LEVEL`                         | Optional     | `info`                                 | Pino logger level (`fatal`..`silent`)                                                                                           |
| `TRUST_PROXY`                       | Optional     | `false`                                | `false`, hop count (`1–20`), or trusted IP/CIDR (`"true"` / `"*"` rejected)                                                     |
| `AUTH_RATE_LIMIT_WINDOW_MS`         | Optional     | `900000`                               | Login/register rate-limit window (ms)                                                                                           |
| `AUTH_RATE_LIMIT_MAX`               | Optional     | `10`                                   | Max auth attempts per window                                                                                                    |
| `MANUAL_CHECK_RATE_LIMIT_WINDOW_MS` | Optional     | `60000`                                | Per-user manual-check rate-limit window (ms)                                                                                    |
| `MANUAL_CHECK_RATE_LIMIT_MAX`       | Optional     | `30`                                   | Max `POST /api/monitors/:id/check` calls per user per window                                                                    |
| `SCHEDULER_ENABLED`                 | Optional     | `false`                                | Enables background scheduler polling (`true` \| `false`)                                                                        |
| `SCHEDULER_POLL_INTERVAL_MS`        | Optional     | `15000`                                | Scheduler cycle delay (`1000–3600000` ms)                                                                                       |
| `SCHEDULER_BATCH_SIZE`              | Optional     | `25`                                   | Max due monitors claimed per poll cycle (`1–500`)                                                                               |
| `SCHEDULER_MAX_CONCURRENCY`         | Optional     | `5`                                    | Concurrent check workers per cycle (`1–50`)                                                                                     |

### Frontend (`client/.env`)

| Variable            | Required | Default | Description                                                                                            |
| ------------------- | -------- | ------- | ------------------------------------------------------------------------------------------------------ |
| `VITE_API_BASE_URL` | Optional | `/api`  | API base URL (`/api` uses Vite dev proxy; set `http://localhost:5001/api` if backend uses `PORT=5001`) |

---

## API Overview

Full request schemas, query rules, and error payloads are documented in [`docs/API.md`](docs/API.md).

| Group     | Method   | Endpoint                      | Auth     | CSRF                  | Summary                                                                              |
| --------- | -------- | ----------------------------- | -------- | --------------------- | ------------------------------------------------------------------------------------ |
| Health    | `GET`    | `/api/health`                 | Public   | —                     | Safe service & environment health status                                             |
| Auth      | `GET`    | `/api/auth/csrf-token`        | Public   | —                     | Issues HMAC CSRF cookie & token                                                      |
| Auth      | `POST`   | `/api/auth/register`          | Public   | —                     | Rate-limited account creation (`201`, no auth cookie)                                |
| Auth      | `POST`   | `/api/auth/login`             | Public   | —                     | Verifies credentials & sets `pulseboard_token` cookie                                |
| Auth      | `POST`   | `/api/auth/logout`            | Optional | Required if logged in | Clears `pulseboard_token` cookie                                                     |
| Auth      | `GET`    | `/api/auth/me`                | Required | —                     | Restores safe authenticated user `{ id, name, email }`                               |
| Monitors  | `POST`   | `/api/monitors`               | Required | Required              | Creates SSRF-validated HTTP/HTTPS monitor                                            |
| Monitors  | `GET`    | `/api/monitors`               | Required | —                     | Lists user monitors (`page`, `limit` `1..100`)                                       |
| Monitors  | `GET`    | `/api/monitors/:id`           | Required | —                     | Retrieves single user-owned monitor                                                  |
| Monitors  | `PATCH`  | `/api/monitors/:id`           | Required | Required              | Partial allowlisted update (`name`, `url`, `method`, `intervalSeconds`, `timeoutMs`) |
| Monitors  | `DELETE` | `/api/monitors/:id`           | Required | Required              | Deletes user-owned monitor                                                           |
| Checks    | `POST`   | `/api/monitors/:id/check`     | Required | Required              | Per-user rate-limited & DB-locked manual check                                       |
| Checks    | `GET`    | `/api/monitors/:id/checks`    | Required | —                     | Descending check history with `page` or keyset `cursor`                              |
| Analytics | `GET`    | `/api/monitors/:id/analytics` | Required | —                     | UTC observed uptime, latency stats & bucket series (`24h`\|`7d`\|`30d`)              |
| Incidents | `GET`    | `/api/incidents`              | Required | —                     | Paginated automated failure/recovery incidents                                       |
| Incidents | `GET`    | `/api/incidents/:id`          | Required | —                     | Single user-owned incident detail                                                    |

---

## Database Design & Security Summary

- **Collections (`server/src/models/`):**
  - `User`: unique lowercase `email`, hidden `password` (`select: false`, `toJSON` removed).
  - `Monitor`: owner `user` ref, URL/method/interval/timeout config, live status/latency fields, `nextCheckAt`, and distributed lock fields (`checkLockToken` stripped in `toJSON`, `checkLockExpiresAt`). Indexed on `{ user: 1, createdAt: -1 }`, `{ isPaused: 1, nextCheckAt: 1, checkLockExpiresAt: 1 }`, `{ isPaused: 1, lastCheckedAt: 1 }`, and `{ user: 1, status: 1 }`.
  - `MonitorCheck`: historical `{ monitor, user, status, responseTimeMs, statusCode, errorType, checkedAt }` indexed with compound ESR index `{ monitor: 1, user: 1, checkedAt: -1, _id: -1 }`.
  - `Incident`: `{ monitor, user, title, description, status, startedAt, resolvedAt, lastFailureType, lastStatusCode, failureCount }` protected by a **partial unique compound index** `{ monitor: 1, status: 1 }` (`status: 'open'`) ensuring at most one open incident per monitor.
- **Security Controls:** Details on JWT HTTP-only cookies, HMAC CSRF tokens, SSRF IP/DNS pinning, rate limiting, header redaction, and safe error handling are documented in [`docs/SECURITY.md`](docs/SECURITY.md).

---

## Testing & Quality Assurance

```bash
# Backend checks & tests
cd server
npm run format:check
npm run lint
npm test

# Frontend checks, tests & production bundle
cd client
npm run format:check
npm run lint
npm test
npm run build
```

### Verified Status

| Check                                      | Scope & Mode                                   | Result                                                                                                                                                                                                                                                                                            |
| ------------------------------------------ | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Backend Prettier (`npm run format:check`)  | All `server/` source & tests                   | **PASS**                                                                                                                                                                                                                                                                                          |
| Backend Syntax (`node --check`)            | 60 backend `.js` files                         | **PASS**                                                                                                                                                                                                                                                                                          |
| Backend ESLint (`npm run lint`)            | Full `server/` workspace                       | **PASS** (0 errors, 0 warnings)                                                                                                                                                                                                                                                                   |
| Backend Vitest (`singleFork`)              | 28 test files (mocked DB & HTTP)               | **PASS** (`191/191` tests)                                                                                                                                                                                                                                                                        |
| Frontend Prettier (`npm run format:check`) | All `client/` source & tests                   | **PASS**                                                                                                                                                                                                                                                                                          |
| Frontend ESLint (`npm run lint`)           | Full `client/` workspace                       | **PASS** (0 errors, 0 warnings)                                                                                                                                                                                                                                                                   |
| Frontend Vitest (`singleFork`)             | 6 test files (mocked APIs in jsdom)            | **PASS** (`22/22` tests)                                                                                                                                                                                                                                                                          |
| Frontend Vite Build (`npm run build`)      | 2,331 modules production bundle                | **PASS** (`4.01s`)                                                                                                                                                                                                                                                                                |
| Live Browser + Atlas Integration           | Vite `5173` -> Express `5001` -> MongoDB Atlas | **PASS (`1440px`)** — registered/signed in disposable user, created monitors, executed `200`/`404` checks, verified UTC charts, check history, automated incident creation, logout, zero page errors; `768px`/`390px` responsive overflow tracked in [`docs/SCREENSHOTS.md`](docs/SCREENSHOTS.md) |

### Current Scope Notes

- `PATCH /api/monitors/:id` intentionally omits `isPaused` toggling; UI reflects paused status cleanly and disables `Check Now`.
- `GET /api/monitors` and `GET /api/incidents` paginate without server-side query filters; UI search/status filtering applies to loaded pages and discloses multi-page scope.
- Automated `mongodb` test-suite integration (`npm test` against live `mongod` without mocks) remains separate from the mocked Vitest suite because `mongod`/`mongosh` binaries are not installed locally.

---

## Future Roadmap (Planned)

The following capabilities are **planned** and not yet implemented in the current codebase:

- [ ] Monitor pause/resume API & UI toggle (`isPaused`)
- [ ] Server-side search and status query filters on `GET /api/monitors` and `GET /api/incidents`
- [ ] Alerting channels (webhook, Slack, or email notifications on incident open/resolve)
- [ ] Automated live-MongoDB integration test profile (`MONGODB_URI` Ephemeral DB)
- [ ] Responsive table-grid `min-width: 0` polish for `<960px` tablet/mobile viewports

---

## Contribution Guidelines

1. Fork the repository and create a feature branch from `main`.
2. Keep changes focused and preserve security guarantees (CSRF, SSRF pinned DNS, Zod `.strict()`, ownership filters).
3. Run `npm run format:check`, `npm run lint`, and `npm test` in both `server/` and `client/` (plus `npm run build` in `client/`).
4. Never commit `.env` files, API credentials, logs, or build outputs.

---

## License

No `LICENSE` file is currently included in this repository. All rights remain reserved by the author until a license is explicitly added.

---

## Author

**Pratik S Kanoj**

GitHub: [github.com/PRATIKSK7](https://github.com/PRATIKSK7) · LinkedIn: [linkedin.com/in/pratik-s-kanoj-a81432300](https://linkedin.com/in/pratik-s-kanoj-a81432300/)
