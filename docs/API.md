# PulseBoard API Reference

All API routes are mounted under `/api`. Authenticated routes require the HTTP-only `pulseboard_token` cookie; cookie-authenticated state-changing requests (`POST`, `PUT`, `PATCH`, `DELETE`) also require matching `pulseboard_csrf` cookie and `X-CSRF-Token` header values plus an allowed `Origin` / `Referer`.

## Response Conventions

- **Success:** `{ "success": true, ... }`
- **Error (`errorHandler.js`):** `{ "success": false, "message": "...", "errors": [...] }`
  - In error paths (`>= 500`), stack traces and internal details are omitted (`"Internal server error"`).

---

## 1. Health

| Method | Endpoint      | Auth   | CSRF | Purpose                                                                                               | Status Codes |
| ------ | ------------- | ------ | ---- | ----------------------------------------------------------------------------------------------------- | ------------ |
| `GET`  | `/api/health` | Public | N/A  | Returns `{ success, service, timestamp, environment }` only (never exposes DB credentials or secrets) | `200`        |

---

## 2. Authentication (`/api/auth`)

| Method | Endpoint               | Auth     | CSRF                          | Request / Behavior                                                                                                                                                             | Status Codes               |
| ------ | ---------------------- | -------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------- |
| `GET`  | `/api/auth/csrf-token` | Public   | N/A                           | Sets readable `pulseboard_csrf` cookie (`SameSite=Lax`) and returns `{ success: true, csrfToken }`                                                                             | `200`                      |
| `POST` | `/api/auth/register`   | Public   | Exempt (public entry)         | Rate-limited (`registerRateLimiter`). Body: `{ name (2–100), email, password (min 8) }`. Hashes password with `bcrypt` (`cost 10`). Returns `user` without setting auth cookie | `201`, `409`, `422`, `429` |
| `POST` | `/api/auth/login`      | Public   | Exempt (public entry)         | Rate-limited (`loginRateLimiter`). Body: `{ email, password }`. Sets HTTP-only `pulseboard_token` JWT cookie (`7d`) and returns `{ success, message, user }`                   | `200`, `401`, `422`, `429` |
| `POST` | `/api/auth/logout`     | Optional | **Required if authenticated** | Clears `pulseboard_token` cookie using matching cookie attributes                                                                                                              | `200`, `403`               |
| `GET`  | `/api/auth/me`         | Required | N/A                           | Verifies JWT + user record; returns `{ success: true, user: { id, name, email } }`                                                                                             | `200`, `401`               |

---

## 3. Monitors, Checks & Analytics (`/api/monitors`)

All `/api/monitors/*` routes require `authMiddleware` and scope every query/mutation to `{ user: req.user.id }`.

| Method   | Endpoint                      | CSRF     | Request Parameters / Body                                                                                                                                                                                                                                                                                    | Response / Notes                                                                                                                   | Status Codes                                    |
| -------- | ----------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| `POST`   | `/api/monitors`               | Required | Strict body: `{ name, url, method?, intervalSeconds?, timeoutMs? }`. Validates SSRF rules + DNS before saving                                                                                                                                                                                                | `201 { success, message, monitor }`                                                                                                | `201`, `401`, `403`, `422`                      |
| `GET`    | `/api/monitors`               | N/A      | Query: `page` (min `1`, default `1`), `limit` (`1..100`, default `10`)                                                                                                                                                                                                                                       | `200 { success, monitors, pagination: { page, limit, total, totalPages } }` sorted `createdAt` desc                                | `200`, `401`, `422`                             |
| `GET`    | `/api/monitors/:id`           | N/A      | Path `:id` (ObjectId)                                                                                                                                                                                                                                                                                        | `200 { success, monitor }` (`404` for missing or non-owned monitors)                                                               | `200`, `401`, `404`, `422`                      |
| `PATCH`  | `/api/monitors/:id`           | Required | Strict partial body of `{ name, url, method, intervalSeconds, timeoutMs }` (at least one defined field; `isPaused` and internal fields rejected). Re-validates SSRF if `url` changes                                                                                                                         | `200 { success, message, monitor }`                                                                                                | `200`, `401`, `403`, `404`, `422`               |
| `DELETE` | `/api/monitors/:id`           | Required | Path `:id` (ObjectId)                                                                                                                                                                                                                                                                                        | `200 { success, message }`                                                                                                         | `200`, `401`, `403`, `404`, `422`               |
| `POST`   | `/api/monitors/:id/check`     | Required | Per-user rate limited (`manualCheckRateLimiter`). Must send empty body (`{}` or none; client parameters rejected with `422`). Acquires shared MongoDB lock (`409` if paused or active lock exists), runs `safeHttpRequest`, writes `Monitor` -> `MonitorCheck` -> `Incident`, releases lock before returning | `200 { success, message, check, monitor }`                                                                                         | `200`, `401`, `403`, `404`, `409`, `422`, `429` |
| `GET`    | `/api/monitors/:id/checks`    | N/A      | Strict query: `limit` (`1..100`, default `10`) + optional `page` OR base64url `cursor` (cannot supply both `page` and `cursor`, nor unknown query keys)                                                                                                                                                      | `200 { success, checks, pagination: { page, limit, total, totalPages, hasMore, nextCursor } }` sorted `{ checkedAt: -1, _id: -1 }` | `200`, `401`, `404`, `422`                      |
| `GET`    | `/api/monitors/:id/analytics` | N/A      | Strict query: `range` (`24h` \| `7d` \| `30d`, default `24h`)                                                                                                                                                                                                                                                | `200 { success, range, monitor, summary, latency, timeSeries }`                                                                    | `200`, `401`, `404`, `422`                      |

### Analytics Calculation Semantics

- **Observed Uptime (`summary.uptimePercentage`):** `(successfulChecks / totalChecks) * 100` rounded to 2 decimals over persisted `MonitorCheck` records inside `[startTime, endTime]`. Returns `null` when `totalChecks === 0` — unobserved gaps or paused periods are never fabricated as `100%`.
- **Latency (`latency`):** `avgMs`, `minMs`, `maxMs`, and `sampleCount` computed strictly from finite numeric `responseTimeMs >= 0` measurements (`0 ms` included; invalid/missing excluded).
- **Time-Series Buckets:** Rolling UTC partitions (`24h`: 24 × `1h`, `7d`: 28 × `6h`, `30d`: 30 × `1d`). Empty intervals emit `totalChecks: 0`, `uptimePercentage: null`, and `null` latencies.

---

## 4. Incidents (`/api/incidents`)

Incidents are opened and resolved automatically by check execution (`incidentService.js`); manual incident creation or resolution endpoints are intentionally not exposed.

| Method | Endpoint             | Auth     | Query / Path                                                    | Response                                                                                                               | Status Codes               |
| ------ | -------------------- | -------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| `GET`  | `/api/incidents`     | Required | `page` (min `1`, default `1`), `limit` (`1..100`, default `10`) | `200 { success, incidents, pagination: { page, limit, total, totalPages } }` sorted `{ startedAt: -1, createdAt: -1 }` | `200`, `401`, `422`        |
| `GET`  | `/api/incidents/:id` | Required | `:id` (ObjectId)                                                | `200 { success, incident }` scoped to `{ _id: id, user: req.user.id }`                                                 | `200`, `401`, `404`, `422` |
