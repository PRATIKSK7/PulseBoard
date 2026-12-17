# PulseBoard Screenshots & UI Verification Gallery

All screenshots under `docs/screenshots/` are genuine 1440×900 (`2x` DPR) captures from running the actual React + Vite frontend (`http://localhost:5173`) integrated live with the Express 4 backend (`http://127.0.0.1:5001`) and MongoDB Atlas using a disposable test account and public HTTP/HTTPS test endpoints. No browser DevTools, terminal windows, credentials, or synthetic UI mockups were included.

## Screenshot Inventory

| Screenshot                                                   | Route            | What It Demonstrates                                                                                                                                                                  |
| ------------------------------------------------------------ | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`dashboard.png`](./screenshots/dashboard.png)               | `/dashboard`     | Monitoring overview stat cards (`Total`, `Up`, `Down`, `Paused`, `Open Incidents`), monitor health table, automated open incident card, and derived UTC activity feed                 |
| [`monitors.png`](./screenshots/monitors.png)                 | `/monitors`      | Searchable, page-scoped filterable monitor management table with latency, check interval, status badges, quick check, edit, and delete controls                                       |
| [`create-monitor.png`](./screenshots/create-monitor.png)     | `/monitors/new`  | Monitor creation form with method selector, check interval bounds (`30–86400s`), timeout bounds (`1000–30000ms`), and server SSRF validation notice                                   |
| [`monitor-details.png`](./screenshots/monitor-details.png)   | `/monitors/:id`  | Single-monitor telemetry header, `Check Now` / `Edit` / `Delete` actions, `24h` / `7d` / `30d` range toggles, observed KPI summary cards, and UTC charts                              |
| [`check-history.png`](./screenshots/check-history.png)       | `/monitors/:id`  | Mixed Up/Down (`50%` observed uptime) Recharts visualization and cursor-paginated Check History table showing `200` and `404` (`HTTP_STATUS_ERROR`) executions in UTC                 |
| [`incidents.png`](./screenshots/incidents.png)               | `/incidents`     | Automated incident list with `All` / `Open` / `Resolved` filtering, failure counts, error category, and monitor navigation link                                                       |
| [`incident-details.png`](./screenshots/incident-details.png) | `/incidents/:id` | Incident audit detail view displaying `Started At`, `Resolved At`, `Failure Count`, `Last Failure Type`, `Last HTTP Status Code`, associated monitor link, and auto-resolution notice |
| [`login.png`](./screenshots/login.png)                       | `/login`         | Dark-first authentication view with password visibility toggle, accessible validation, and platform security overview                                                                 |
| [`register.png`](./screenshots/register.png)                 | `/register`      | Account creation screen with full name, email, password, confirm password, and client/server validation support                                                                       |

## Browser Viewport Checks Recorded

During the live Playwright Chromium verification run (0 uncaught page errors):

- **Desktop (`1440×900`):** `scrollWidth === 1440`, `overflow: false`. Clean desktop sidebar + multi-column overview grid.
- **Tablet / Mobile (`768×1024` and `390×844`):** Automated DOM measurement detected horizontal `scrollWidth` exceeding `innerWidth` on `/dashboard` (`994px` at `768px`, `971px` at `390px`) because `.panel-card` containers inside `.overview-grid` did not constrain `min-width: 0` around wide `.table-scroll` elements. Left unedited per Phase 7 documentation-only constraint and recorded cleanly as a known UI polish item.
