# PulseBoard Security Architecture

Security controls are enforced in depth across request transport, authentication, authorization, outbound health checks, database persistence, and frontend state handling.

## 1. Authentication, Sessions & Cookies

- **Password Hashing (`server/src/controllers/authController.js`):** Passwords require at least 8 characters and are hashed with `bcrypt` (`10` salt rounds); `User.password` is marked `select: false` in Mongoose and stripped by `User` `toJSON`.
- **JWT Signing (`server/src/utils/jwt.js`):** Tokens are signed with `HS256` (`7d` expiration) carrying `{ sub: userId }` verified strictly against `JWT_SECRET` (startup enforces minimum 32 characters via Zod in `env.js`).
- **HTTP-Only Cookie Transport (`server/src/utils/authCookie.js`):** Access JWTs are stored exclusively in the `pulseboard_token` cookie (`httpOnly: true`, `sameSite: 'lax'`, `path: '/'`, `secure: env.NODE_ENV === 'production'`). The React frontend never stores JWTs in `localStorage`, `sessionStorage`, or JS variables.
- **Session Cache Isolation (`client/src/features/auth/AuthContext.jsx`):** Logout and `401` session expiration call `queryClient?.clear()` so cached resources cannot carry over to another user signing in within the same tab.

## 2. CSRF & Origin Protection

- **Double-Submit Signed Cookie (`server/src/middleware/csrfProtection.js`):**
  - `GET /api/auth/csrf-token` issues an HMAC-SHA256-signed token (`<nonce>.<signature>`) in the readable `pulseboard_csrf` cookie and JSON response.
  - `apiCsrfProtection` validates state-changing `/api` requests whenever an authenticated `pulseboard_token` cookie is present (including `POST /api/auth/logout`), leaving only unauthenticated public `/auth/register` and `/auth/login` (and cookie-less `/auth/logout`) accessible.
  - Requests must satisfy both `Origin`/`Referer` origin matching (`CLIENT_ORIGIN`) and constant-time comparison (`crypto.timingSafeEqual`) between `pulseboard_csrf` and `X-CSRF-Token`.
- **Client Token Handling (`client/src/lib/apiClient.js`):** Stores CSRF tokens strictly in module memory (single-flight deduplicated via `ensureCsrfToken()`) and performs at most one automatic CSRF refresh retry when the server specifically returns `403` `"Invalid or missing CSRF token"` — never redirecting on arbitrary `403` responses.

## 3. Outbound SSRF Protection & Safe HTTP Client

Monitor URLs are validated at creation/update (`monitorController.js`) **and re-resolved before every outbound check** (`safeHttpRequest.js` + `ssrfProtection.js`):

- **Canonical URL Validation:** Rejects URLs over `2048` characters, control/whitespace characters, embedded `username:password` credentials, non-`http:`/`https:` schemes, numeric IP obfuscations (hex/octal/integer hosts), `.localhost`/`.local`/`.localdomain`/`.home.arpa`, and numeric TLDs.
- **IP & Cloud Metadata Blocking (`net.BlockList` + IPv6 embedded IPv4 inspection):**
  - Always blocks cloud metadata hostnames/suffixes (`metadata.google.internal`, `metadata.goog`, `.internal`, `instance-data`), link-local/metadata subnets (`169.254.0.0/16`, `100.100.100.200`, `fd00:ec2::254`), unspecified (`0.0.0.0/8`, `::`), multicast, and reserved ranges — **even if `ALLOW_PRIVATE_TARGETS=true` in development**.
  - Blocks RFC1918 private, loopback (`127.0.0.0/8`, `::1`), CGNAT, ULA (`fc00::/7`), NAT64, 6to4, Teredo, and documentation ranges. In `NODE_ENV=production`, `env.js` and `shouldAllowPrivateTargets()` force `ALLOW_PRIVATE_TARGETS=false`.
- **Pinned DNS Lookup (`createPinnedLookup`):** Resolves `resolve4`/`resolve6`, validates **every** returned IP, then pins `http.request` / `https.request` (`agent: false`) to the validated IP and TLS `servername` to defeat DNS-rebinding TOCTOU races.
- **Safe Request Guardrails (`safeHttpRequest.js`):** Strips sensitive inbound headers (`cookie`, `authorization`, `x-csrf-token`, `x-api-key`), disables automatic HTTP redirects by default (`followRedirects: false`), clamps timeouts (`1000–30000ms`), and aborts responses exceeding `1 MB`.

## 4. Rate Limiting, Authorization & Data Safety

- **Rate Limiters (`server/src/middleware/rateLimiters.js`):**
  - `registerRateLimiter` & `loginRateLimiter` bound auth endpoints (`AUTH_RATE_LIMIT_WINDOW_MS` / `AUTH_RATE_LIMIT_MAX`).
  - `manualCheckRateLimiter` throttles `POST /api/monitors/:id/check` per authenticated user (`request.user?.id || request.ip`, configurable via `MANUAL_CHECK_RATE_LIMIT_WINDOW_MS` / `MANUAL_CHECK_RATE_LIMIT_MAX`).
- **Tenant Isolation & Field Allowlists:** Every monitor, check-history, analytics, and incident query filters on `req.user.id`; Zod `.strict()` schemas and explicit allowlists (`ALLOWED_UPDATE_FIELDS`) reject query operator injection and attempts to mutate `user`, `isPaused`, `status`, or lock fields.
- **Transport, Logging & Error Hygiene:** Uses `helmet()`, strict single-origin `cors({ credentials: true })`, `express.json({ limit: '1mb' })`, `TRUST_PROXY` validation rejecting `"true"` / `"*"`, `pino-http` header redaction (`cookie`, `authorization`, `x-csrf-token`, `set-cookie`), and centralized `errorHandler.js` masking internal error stacks in HTTP responses.
