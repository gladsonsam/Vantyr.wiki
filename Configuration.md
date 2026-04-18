# Configuration

**Getting started:** copy `**.env.example`** to `**.env`**, edit the required variables, then `docker compose up -d` (see [Deployment](Deployment)). **This page** is the reference for server environment variables. For a **long copy-paste template** (advanced / non-Compose), see **[Environment template](Environment-template)**.

Most values can be read from the environment or from `***_FILE`** paths (Docker secrets style), for example `UI_PASSWORD_FILE`, `AGENT_SECRET_FILE`, `DATABASE_URL_FILE`.

**Exceptions:** OIDC settings use plain `**OIDC_*`** variables only (not `OIDC_*_FILE`).

Implementation reference: validated pool/retention/metrics settings live in `**server/src/config.rs`**; bootstrap, agent auth, scheduler timezone, and integration token are wired in `**server/src/main.rs`**.

---

## Server (core)


| Variable         | Default                                             | Description                                                                                                                                                                                                                                                                                           |
| ---------------- | --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DATABASE_URL`   | `postgres://monitor:monitor@localhost:5432/monitor` | PostgreSQL URL. In Compose, the compose file sets this to the `db` service.                                                                                                                                                                                                                           |
| `LISTEN_ADDR`    | `0.0.0.0:9000`                                      | Bind address for HTTP and WebSocket.                                                                                                                                                                                                                                                                  |
| `STATIC_DIR`     | `./static`                                          | Built dashboard files (`/app/static` in Docker).                                                                                                                                                                                                                                                      |
| `UI_PASSWORD`    | *(unset)*                                           | **Bootstrap admin password** for the first dashboard user when the DB has zero users (backward-compatible alias for `ADMIN_PASSWORD`). After bootstrap, passwords live in Postgres — changing `UI_PASSWORD` does not reset existing users.                                                            |
| `ADMIN_USERNAME` | `admin`                                             | Username for the default bootstrap admin (only when there are zero dashboard users).                                                                                                                                                                                                                  |
| `ADMIN_PASSWORD` | *(unset)*                                           | Bootstrap admin password. If unset, `UI_PASSWORD` is used as a fallback.                                                                                                                                                                                                                              |
| `AGENT_SECRET`   | *(unset)*                                           | If set, agents using **shared-secret mode** must send this value as the `secret` query parameter. If unset and `ALLOW_INSECURE_AGENT_AUTH` is not `true`, the server expects **per-device tokens** from **agent enrollment** (six-digit codes / `POST /api/agent/enroll`) instead of a global secret. |
| `RUST_LOG`       | `info`                                              | [Tracing](https://docs.rs/tracing-subscriber/) log filter.                                                                                                                                                                                                                                            |
| `ENFORCE_HTTPS`  | `true`                                              | When `true`, requests (except `/healthz`, `/readyz`, `/metrics`) need `X-Forwarded-Proto: https` or `wss`. Set `false` for plain HTTP without a proxy. The committed `**.env.example`** sets `false` for easy local Docker.                                                                           |
| `CORS_ORIGINS`   | *(empty)*                                           | Comma-separated browser origins. Empty means permissive CORS.                                                                                                                                                                                                                                         |
| `COOKIE_SECURE`  | *(see server)*                                      | Session cookies use `Secure` when this is true **or** `X-Forwarded-Proto` is `https`. For plain HTTP, avoid forcing `COOKIE_SECURE=true`.                                                                                                                                                             |


---

## Server (pool, retention, observability)


| Variable                            | Default   | Description                                                                                                         |
| ----------------------------------- | --------- | ------------------------------------------------------------------------------------------------------------------- |
| `POOL_MAX_CONNECTIONS`              | `20`      | SQLx connection pool size (1–200).                                                                                  |
| `RETENTION_INTERVAL_SECS`           | `3600`    | How often the background retention job runs (minimum 60).                                                           |
| `ALERT_EVENT_RETENTION_DAYS`        | *(unset)* | When set, delete alert rule events (and related screenshot blobs) older than this many days.                        |
| `SOFTWARE_INVENTORY_RETENTION_DAYS` | *(unset)* | When set, prune old software inventory rows by capture time.                                                        |
| `METRICS_ENABLED`                   | `true`    | Expose Prometheus metrics at `**GET /metrics`**.                                                                    |
| `LOG_JSON`                          | `false`   | Emit structured JSON logs (useful for Loki/ELK).                                                                    |
| `API_RATE_LIMIT_PER_SECOND`         | `0`       | When > 0, rate-limits authenticated `**/api/*`** traffic per client IP (burst scales with the limit). `0` disables. |


---

## Server (optional behaviour)


| Variable                        | Default   | Description                                                                                                                              |
| ------------------------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `ALLOW_INSECURE_DASHBOARD_OPEN` | `false`   | If `true`, allows running without bootstrap admin password vars (`ADMIN_PASSWORD` / `UI_PASSWORD`) (**insecure**).                       |
| `ALLOW_INSECURE_AGENT_AUTH`     | `false`   | If `true`, allows agent WebSocket connections **without** a shared secret or enrolled token (**insecure**).                              |
| `WOL_MIN_INTERVAL_SECS`         | `15`      | Minimum seconds between Wake-on-LAN per agent (`0` = no throttle).                                                                       |
| `ALLOW_REMOTE_SCRIPT_EXECUTION` | `false`   | If `true`, enables remote script execution APIs (**remote code** on endpoints).                                                          |
| `SCHEDULER_TIMEZONE`            | `UTC`     | IANA timezone for server-side schedules (app block / internet block / scheduled scripts), e.g. `Europe/Berlin`. Parsed with `chrono-tz`. |
| `INTEGRATION_API_TOKEN`         | *(unset)* | If set, enables `**GET /api/integration/agents/live`** with `Authorization: Bearer <token>`.                                             |
| `EXPOSE_INTERNAL_ERRORS`        | `false`   | If `true`, JSON 500 responses may include internal error text.                                                                           |
| `LOG_FORCE_COLOR`               | —         | `1` or `true` for ANSI logs when stderr is not a TTY (e.g. Docker).                                                                      |
| `NO_COLOR`                      | —         | If set, disables ANSI in logs.                                                                                                           |


---

## External notifications (Home Assistant)

To send alert rule matches into Home Assistant as a custom event:


| Variable                                  | Default          | Description                                                                                                                                            |
| ----------------------------------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `HOME_ASSISTANT_URL`                      | *(unset)*        | Home Assistant base URL, e.g. `https://homeassistant.local:8123`                                                                                       |
| `HOME_ASSISTANT_ACCESS_TOKEN`             | *(unset)*        | Long-lived access token (Home Assistant Profile → Security)                                                                                            |
| `HOME_ASSISTANT_EVENT_TYPE`               | `sentinel_alert` | Event type posted to `POST /api/events/<event_type>` (must be `[a-z0-9_]+`)                                                                            |
| `HOME_ASSISTANT_SKIP_TLS_VERIFY`          | `false`          | If `true`, disables TLS certificate verification for HA requests (**insecure**)                                                                        |
| `PUBLIC_BASE_URL`                         | *(unset)*        | When set, used for mDNS / agent discovery hints, Home Assistant deep links, and related URLs. Use a **LAN-reachable** host for mDNS (not `localhost`). |
| `SENTINEL_MDNS_WSS_URL`                   | *(unset)*        | Optional explicit `wss://…/ws/agent` for mDNS TXT when you do not want derivation from `PUBLIC_BASE_URL`.                                              |
| `SENTINEL_MDNS_PORT`                      | listen port      | Advertised SRV port for `_sentinel._tcp` (e.g. `443` when TLS terminates on 443).                                                                      |
| `SENTINEL_MDNS_ADDRESSES`                 | *(auto)*         | Comma-separated IPs for mDNS A/AAAA if auto-detection picks the wrong interface.                                                                       |
| `SENTINEL_MDNS` / `SENTINEL_MDNS_DISABLE` | on               | Set `SENTINEL_MDNS=0` or `SENTINEL_MDNS_DISABLE=1` to disable mDNS advertisement.                                                                      |


---

## Docker Compose (`docker-compose.yml`)

The committed compose file uses **host networking** on Linux for `server` and does **not** map `9000` via `ports:`. Optional Traefik **labels** are **not** in the repo file; add them locally if you use Traefik (see [Deployment](Deployment) → Traefik + mDNS).

---

## OpenID Connect (OIDC) / SSO

Sentinel supports dashboard login via OIDC (Authorization Code flow).

The required environment variables are documented on the **[OIDC](OIDC)** page, including:

- `OIDC_ISSUER_URL`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_REDIRECT_URL`
- optional `OIDC_SCOPES`, `OIDC_ADMIN_GROUP`, `OIDC_OPERATOR_GROUP`