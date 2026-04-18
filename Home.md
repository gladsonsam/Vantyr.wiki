# Sentinel wiki

Sentinel is a **self-hosted monitoring stack** for Windows endpoints: a Rust server with a built-in React dashboard, PostgreSQL storage, and a Windows agent that streams telemetry (windows, keystrokes, URLs, activity, optional screen capture) over WebSockets.

> **Warning:** This project was **largely written with AI assistance** and is intended for **experimentation and testing**, not as a hardened or supported product. **Do not rely on it in production** or for sensitive environments. Monitoring, remote control, and keystroke-related features carry inherent privacy and security implications; the codebase has **not** undergone professional security review and may contain bugs, weak defaults, or other issues that could expose data or systems. Use at your own risk.

---

## Documentation index


| Page                                         | What you will find                                                           |
| -------------------------------------------- | ---------------------------------------------------------------------------- |
| [Deployment](Deployment)                     | Docker Compose, `.env.example` / `.env`, mDNS, Traefik/TLS, health checks    |
| [Configuration](Configuration)               | Environment variables (server, security, Compose) — full reference           |
| [Environment template](Environment-template) | Long `.env`-style block for advanced / non-Compose setups                    |
| [Security](Security)                         | Vulnerability reporting, safe harbor, operator hardening                     |
| [OIDC](OIDC)                                 | OpenID Connect setup for dashboard login                                     |
| [Usage](Usage)                               | Dashboard, Windows agent setup, HTTPS, enrollment, cookies                   |
| [Features](Features)                         | UI walkthrough: agent tabs and **Rules** hub                               |
| [Development](Development)                   | Local development, API and WebSocket overview, troubleshooting               |
| [Home Assistant](Home-Assistant)             | Send alert-rule matches to Home Assistant (blueprint + mobile notifications) |


---

## Architecture at a glance


| Part                           | Role                                                                                                                                                                                                                                                     |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Server** (`sentinel-server`) | Listens on `LISTEN_ADDR` (default `0.0.0.0:9000`): serves the built dashboard, REST API under `/api/*`, agent WebSocket `/ws/agent`, viewer WebSocket `/ws/view`, health `/healthz` and `/readyz`, optional Prometheus `/metrics`. |
| **PostgreSQL**                 | Agents, telemetry, audit, settings, rules, URL analytics. SQL migrations run at server startup (`server/migrations`).                                                                                                                                    |
| **Agent** (`sentinel-agent`)   | Windows service + optional UI; connects with `wss://` to the server, enforces app/internet policies pushed from the dashboard, and streams telemetry. |


**Production note:** The Docker image **builds the frontend** into static files; you do not run Node in production for the dashboard.

---

## Capabilities (current codebase)

These map to recent development in the main repository (alert rules, blocking, scheduling, URL analytics, enrollment):

- **Activity timeline** — Foreground app/window history with durations.
- **Live screen** — Demand-driven MJPEG when operators connect.
- **Remote control** — Mouse and keyboard from the dashboard (subject to role: operators/admins vs viewers).
- **Telemetry** — Window focus, URLs (browser URL capture where supported), AFK/active transitions, keystroke capture (when enabled).
- **URL analytics** — Time-based views of URL categories, sites, and sessions (after categorization data is available).
- **URL categorization** — Optional server-side lists and overrides (see **Settings** in the dashboard and `/api/settings/url-categorization/`*).
- **Rules hub** (`/rules`) — Alert rules (URL, URL category, keystrokes), **app blocking** (process rules, optional schedules), **internet access** rules (Windows Firewall–based, optional schedules), **scheduled scripts** (server-scheduled remote scripts when enabled), and a cross-agent **Events** feed.
- **Agent enrollment** — Six-digit codes and per-device WebSocket tokens when `AGENT_SECRET` is not used as a shared secret (see [Usage](Usage)).

---

## Source repository

Source code, `README`, `SECURITY.md`, `docker-compose.yml`, and `.env.example` live in the **[main Sentinel repository](https://github.com/gladsonsam/Sentinel)**. This wiki is the extended operational guide.