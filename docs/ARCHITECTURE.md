# PulseBoard Architecture

This document details the runtime topology, monitoring check lifecycle, concurrency guarantees, database models, and frontend state design implemented across `client/` and `server/`.

## 1. System Topology

```mermaid
flowchart TB
  subgraph Client["Frontend (client/ — React 18 + Vite)"]
    UI["Pages & Components\n(Overview, Monitors, Detail, Incidents)"]
    TQ["TanStack Query v5\n(queryKeys, useQuery, useInfiniteQuery)"]
    AuthCtx["AuthContext & Route Guards\n(ProtectedRoute, PublicRoute)"]
    Axios["Axios apiClient\n(withCredentials + In-Memory CSRF + 401 Handler)"]
    UI --> TQ --> Axios
    UI --> AuthCtx --> Axios
  end

  subgraph Server["Backend API (server/ — Express 4 + Node.js ES Modules)"]
    MW["Middleware Pipeline\n(Helmet, CORS, JSON 1MB, Cookie Parser, Pino Redact, CSRF)"]
    Routes["Express Routes\n(/api/health, /api/auth, /api/monitors, /api/incidents)"]
    Validators["Zod Strict Schemas & SSRF Validator"]
    Lock["monitorCheckLockService.js\n(Token + Lease Lock in MongoDB)"]
    Engine["monitorCheckService.js\n(Check Engine + Cursor Pagination)"]
    SafeHTTP["safeHttpRequest.js + ssrfProtection.js\n(Pinned DNS Lookup, Timeouts, 1MB Cap)"]
    Analytics["monitorAnalyticsService.js\n(MongoDB $facet Aggregation in UTC)"]
    Incidents["incidentService.js\n(Atomic Open / Increment / Auto-Resolve)"]
    Scheduler["monitorScheduler.js\n(Bounded Polling Workers)"]

    MW --> Routes
    Routes --> Validators
    Routes --> Lock
    Routes --> Analytics
    Scheduler --> Lock
    Lock --> Engine
    Engine --> SafeHTTP
    Engine --> Incidents
  end

  subgraph Storage["Database (MongoDB)"]
    Users[("users")]
    Monitors[("monitors")]
    Checks[("monitorchecks")]
    Inc[(incidents)]
  end

  Axios -->|"HTTP/JSON + Cookies + X-CSRF-Token"| MW
  Routes --> Users
  Lock --> Monitors
  Engine --> Monitors
  Engine --> Checks
  Analytics --> Checks
  Incidents --> Inc
```

---

## 2. Backend Module Responsibilities

| Directory                 | Files                                                                                                                             | Responsibility                                                                                                                                    |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `server/src/config/`      | `env.js`, `database.js`                                                                                                           | Zod startup environment validation (`PORT`, `MONGODB_URI`, `JWT_SECRET`, rate limits, scheduler knobs) and Mongoose connection/shutdown lifecycle |
| `server/src/middleware/`  | `authMiddleware.js`, `csrfProtection.js`, `rateLimiters.js`, `errorHandler.js`, `notFound.js`                                     | JWT cookie verification, Origin/Referer + HMAC CSRF enforcement, auth & manual-check rate limiting, safe error formatting                         |
| `server/src/models/`      | `User.js`, `Monitor.js`, `MonitorCheck.js`, `Incident.js`                                                                         | Mongoose schemas, field validation, compound/partial unique indexes, `toJSON` redaction                                                           |
| `server/src/security/`    | `ssrfProtection.js`, `safeHttpRequest.js`                                                                                         | URL/IP/DNS validation and pinned-DNS HTTP(S) execution with strict timeouts and byte caps                                                         |
| `server/src/services/`    | `monitorCheckLockService.js`, `monitorCheckService.js`, `monitorAnalyticsService.js`, `incidentService.js`, `monitorScheduler.js` | Shared distributed check lock, check execution & cursor history, `$facet` UTC analytics, incident automation, and background scheduler            |
| `server/src/controllers/` | `authController.js`, `healthController.js`, `monitorController.js`, `incidentController.js`                                       | HTTP request orchestration, strict field allowlists, `req.user.id` ownership scoping                                                              |
| `server/src/validators/`  | `monitorValidators.js`                                                                                                            | Zod schemas for monitor creation/updates, pagination (`page` vs `cursor`), and analytics time ranges (`24h`, `7d`, `30d`)                         |

---

## 3. Monitoring Execution & Distributed Lock Lifecycle

Both manual triggers (`POST /api/monitors/:id/check`) and scheduled workers (`monitorScheduler.js`) share `monitorCheckLockService.js` so two workers cannot overlap or overwrite one another:

```mermaid
sequenceDiagram
  participant Caller as Manual Endpoint / Scheduler Worker
  participant Lock as monitorCheckLockService
  participant Engine as monitorCheckService
  participant SafeHTTP as safeHttpRequest (Pinned DNS)
  participant DB as MongoDB

  Caller->>Lock: acquireManualCheckLock / acquireScheduledCheckLock
  Lock->>DB: findOneAndUpdate({ isPaused: false, lock null or expired }, $set token + 60s lease)
  alt Already locked or paused
    DB-->>Caller: null (409 Conflict for manual / skipped for scheduler)
  else Lock acquired
    Caller->>Engine: executeMonitorCheck(monitor, { lockToken, lockExpiresAt })
    Engine->>SafeHTTP: Execute single HTTP(S) request (no auto-redirects)
    SafeHTTP-->>Engine: statusCode / mapped errorType + monotonic responseTimeMs
    Engine->>DB: Token+lease fenced Monitor.findOneAndUpdate(...)
    alt Lock expired or replaced
      DB-->>Engine: null -> throw MONITOR_CLAIM_LOST (409)
    else Monitor state updated authoritatively
      Engine->>DB: MonitorCheck.create(...)
      Engine->>DB: handleMonitorFailure() or handleMonitorRecovery()
      Engine-->>Caller: { check, monitor, incident }
    end
    Caller->>Lock: finally -> releaseCheckLock({ monitorId, lockToken })
    Lock->>DB: Clear lock only when checkLockToken === lockToken
  end
```

### Persistence Ordering & Stale-Worker Protection

1. `executeMonitorCheck()` checks lease expiration locally before database writes and issues a **token- and lease-fenced** `Monitor.findOneAndUpdate()`.
2. `MonitorCheck.create()` and `handleMonitorFailure()` / `handleMonitorRecovery()` run **only after** the fenced `Monitor` update succeeds. A stale worker stops with `MONITOR_CLAIM_LOST` (`409`) without writing history or incident mutations.
3. Because operations span three collections (`Monitor`, `MonitorCheck`, `Incident`) without assuming multi-document replica-set transactions, lock ownership is retained across all three writes (`lockCleared: false`) and released by the caller inside an awaited `try ... finally` block before sending the HTTP response.

---

## 4. Database Schemas & Indexes

| Collection / Model | Key Fields                                                                                                                                                                                                                                                                               | Indexes                                                                                                                                                                                  | Safety / Serialization                                                                    |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `User`             | `name`, `email` (unique lowercase), `password` (`select: false`)                                                                                                                                                                                                                         | Unique `{ email: 1 }`                                                                                                                                                                    | `toJSON` deletes `password`, `__v`                                                        |
| `Monitor`          | `user`, `name`, `url`, `method`, `intervalSeconds` (`30–86400`), `timeoutMs` (`1000–30000`), `isPaused`, `status` (`pending`/`up`/`down`/`paused`), `lastCheckedAt`, `lastStatusChangeAt`, `lastResponseTimeMs`, `lastStatusCode`, `nextCheckAt`, `checkLockToken`, `checkLockExpiresAt` | `{ user: 1, createdAt: -1 }`<br>`{ isPaused: 1, lastCheckedAt: 1 }`<br>`{ isPaused: 1, nextCheckAt: 1, checkLockExpiresAt: 1 }`<br>`{ user: 1, status: 1 }`                              | `toJSON` deletes `__v` and `checkLockToken`                                               |
| `MonitorCheck`     | `monitor`, `user`, `status` (`up`/`down`), `responseTimeMs`, `statusCode`, `errorType`, `checkedAt`                                                                                                                                                                                      | `{ monitor: 1, checkedAt: -1 }`<br>`{ monitor: 1, user: 1, checkedAt: -1, _id: -1 }`<br>`{ user: 1, checkedAt: -1 }`                                                                     | Never stores headers, bodies, cookies, or resolved IPs; `toJSON` deletes `__v`            |
| `Incident`         | `monitor`, `user`, `title`, `description`, `status` (`open`/`resolved`), `startedAt`, `resolvedAt`, `lastFailureType`, `lastStatusCode`, `failureCount`                                                                                                                                  | `{ user: 1, startedAt: -1 }`<br>`{ user: 1, status: 1, startedAt: -1 }`<br>`{ monitor: 1, startedAt: -1 }`<br>**Partial unique:** `{ monitor: 1, status: 1 }` where `{ status: 'open' }` | Database-level guarantee of at most one open incident per monitor; `toJSON` deletes `__v` |

---

## 5. Frontend State & Routing Architecture

- **Routes (`client/src/app/router.jsx`):**
  - Public-only routes (`PublicRoute`): `/login`, `/register` (redirect authenticated users to saved safe relative path or `/dashboard`).
  - Protected routes (`ProtectedRoute`): `/dashboard`, `/monitors`, `/monitors/new`, `/monitors/:id`, `/monitors/:id/edit`, `/incidents`, `/incidents/:id`.
  - Fallback: `/` -> `/dashboard`; `*` -> `NotFoundPage`.
- **Server-State Management (`client/src/lib/queryKeys.js`, `useMonitors.js`, `useIncidents.js`):**
  - All monitor queries, cursor-paginated `useInfiniteQuery` check histories (`limit: 10`), and UTC analytics queries are scoped in `queryKeys.monitors.*` by `monitorId` and parameters.
  - Mutations (`create`, `update`, `delete`, `manualCheck`) invalidate affected list, detail, checks, analytics, and incident keys. Deleting a monitor from `/monitors/:id` disables detail/checks/analytics queries (`enabled: !deleteMutation.isSuccess`) and removes deleted monitor queries to avoid spurious `404` refetches.
  - `AuthContext` clears React Query cache (`queryClient?.clear()`) on logout or `401` session expiration so data never leaks across accounts in the same browser tab.
