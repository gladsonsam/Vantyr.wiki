# Configuration

You set up the server with environment variables. With Docker Compose, put them in `.env` next to the Compose file and run `docker compose up -d` to apply changes.

Start from [`.env.example`](https://github.com/gladsonsam/Vantyr/blob/main/.env.example). You only have to set `POSTGRES_PASSWORD`. The home setup starts from [`deploy/home/env.example`](https://github.com/gladsonsam/Vantyr/blob/main/deploy/home/env.example) and needs [one extra file](Deployment#add-more-settings) before it reads the other settings on this page.

For on/off settings, use `true` or `false`.

## Read a value from a file

Settings marked **File** can come from a file, such as a Docker secret. Add `_FILE` to the name and give the path:

```bash
ADMIN_PASSWORD_FILE=/run/secrets/admin_password
```

Remove the plain setting when you do this. If it is there, even empty, the file is ignored.

## Docker Compose

These are used by the Compose files, not by the server itself.

| Setting | Setup | Default | Meaning |
| --- | --- | --- | --- |
| `POSTGRES_PASSWORD` | Both | Required | Database password. Use `openssl rand -hex 32`. It is fixed the first time the database starts. |
| `POSTGRES_DB` | Devices only | `monitor` | Database name. |
| `POSTGRES_USER` | Devices only | `monitor` | Database user. |
| `DNS_LISTEN_ADDRESS` | Home | Required | This machine's LAN address, for DNS and web protection. |
| `DASHBOARD_ADDRESS` | Home | `127.0.0.1` | Address the dashboard listens on. |
| `VANTYR_IMAGE` | Home | `ghcr.io/gladsonsam/vantyr/server:latest` | Server image to run. |

## Server and database

| Setting | Default | File | Meaning |
| --- | --- | --- | --- |
| `DATABASE_URL` | `postgres://monitor:monitor@localhost:5432/monitor` | Yes | PostgreSQL address. Both Compose files set it for you. |
| `POOL_MAX_CONNECTIONS` | `20` | Yes | Most database connections at once, 1 to 200. |
| `LISTEN_ADDR` | `0.0.0.0:9000` | Yes | Address and port the server listens on. Keep port 9000 in Docker: the health check uses it. |
| `STATIC_DIR` | `./static` | Yes | Folder with the dashboard files. The Docker image sets `/app/static`. |
| `PUBLIC_BASE_URL` | Not set | Yes | The address people use, such as `https://vantyr.example.com`. Used for links in notifications, LAN discovery and phone setup. |

## First account

You normally create the first account in the browser. These are for setting it up without one.

| Setting | Default | File | Meaning |
| --- | --- | --- | --- |
| `ADMIN_PASSWORD` | Not set | Yes | Creates an admin account at startup if there are no accounts yet. It never changes an existing account. |
| `ADMIN_USERNAME` | `admin` | Yes | Name for that account. |
| `ALLOW_INSECURE_DASHBOARD_OPEN` | `false` | Yes | For development only. Released versions ignore it. |

## HTTPS and proxies

See [HTTPS with a reverse proxy](Deployment#https-with-a-reverse-proxy) for the values to use.

| Setting | Default | File | Meaning |
| --- | --- | --- | --- |
| `ENFORCE_HTTPS` | `true` | No | Refuse plain HTTP requests. `.env.example` and the home setup turn this off so you can start without a proxy. |
| `TRUSTED_PROXY_CIDRS` | None | Yes | Proxy addresses or ranges to trust, separated by commas. Needed for correct sign-in limits and for phone setup. |
| `COOKIE_SECURE` | `false` | No | Always mark sign-in cookies as HTTPS only. Behind an HTTPS proxy this happens by itself. |
| `CORS_ORIGINS` | None | No | Other websites allowed to call the API from a browser, separated by commas. |

## Limits

| Setting | Default | File | Meaning |
| --- | --- | --- | --- |
| `API_RATE_LIMIT_PER_SECOND` | `0` (no limit) | Yes | Most requests per second from one address. |
| `WOL_MIN_INTERVAL_SECS` | `15` | No | Seconds between Wake-on-LAN attempts for one device. `0` means no wait. |

## Scripts and schedules

| Setting | Default | File | Meaning |
| --- | --- | --- | --- |
| `ALLOW_REMOTE_SCRIPT_EXECUTION` | `false` | Yes | Allow scripts and the terminal on devices. Anyone with that access can run any command, so turn it on only if you need it. |
| `SCHEDULER_TIMEZONE` | `UTC` | Yes | Time zone for scheduled scripts, such as `Asia/Kuala_Lumpur`. Recall also uses it for devices that don't report their own. An unknown name means UTC. |

## How long to keep data

Set limits for keystrokes, app activity and websites in the dashboard, under **Settings > Data**. These settings cover the rest.

| Setting | Default | File | Meaning |
| --- | --- | --- | --- |
| `RETENTION_INTERVAL_SECS` | `3600` | Yes | Seconds between clean-ups, at least 60. |
| `SCREEN_HISTORY_RETENTION_DAYS` | `30` | Yes | Days to keep Recall pictures. `0` keeps them forever. |
| `METRICS_RETENTION_DAYS` | `90` | Yes | Days to keep CPU, memory and disk history. `0` keeps it forever. |
| `SCRIPT_EXECUTION_RETENTION_DAYS` | `90` | Yes | Days to keep scheduled script results. `0` keeps them forever. |
| `ALERT_EVENT_RETENTION_DAYS` | Forever | Yes | Days to keep alerts and their screenshots, at least 1. |
| `SOFTWARE_INVENTORY_RETENTION_DAYS` | Forever | Yes | Days to keep old installed software lists, at least 1. |
| `VANTYR_AUDIT_DAYS` | Forever | No | Days to keep the audit log, at least 30. |
| `VANTYR_DNS_EVENT_DAYS` | `7` | No | Days to keep the DNS log, 1 to 30. |
| `VANTYR_DNS_EVENT_MAX` | `1000000` | No | Most DNS lookups to keep, up to 2,000,000. |

The two DNS settings are upper limits. You can choose less in the dashboard. See [DNS](DNS).

## Recall storage

See [Recall](Recall) for how to turn on encryption.

| Setting | Default | File | Meaning |
| --- | --- | --- | --- |
| `SCREEN_HISTORY_DIR` | `./screen_history` | Yes | Folder for Recall pictures. Both Compose files set `/app/screen_history` and keep it in a volume. |
| `SCREEN_HISTORY_KEYRING_FILE` | Not set | It is a path | Key file that encrypts Recall pictures. Keep it outside `SCREEN_HISTORY_DIR`. |

## Logs and metrics

| Setting | Default | File | Meaning |
| --- | --- | --- | --- |
| `RUST_LOG` | `info` | No | How much to log, such as `warn` or `info,vantyr_server=debug`. |
| `LOG_JSON` | `false` | Yes | Write logs as JSON. The home setup turns this on. |
| `NO_COLOR` | Not set | No | Any value turns off log colours. |
| `LOG_FORCE_COLOR` | `false` | No | Keep log colours in Docker. The devices only setup turns this on. |
| `METRICS_ENABLED` | `true` | Yes | Show Prometheus metrics at `/metrics`, without a sign-in. |
| `EXPOSE_INTERNAL_ERRORS` | `false` | No | Show internal error details to the browser. For debugging only. |

## LAN discovery

The server announces itself on the LAN when it has an address to give. See [Let agents find the server](Deployment#let-agents-find-the-server). None of these can be read from a file.

| Setting | Default | Meaning |
| --- | --- | --- |
| `VANTYR_MDNS` | `true` | Set to `false` to stop announcing. |
| `VANTYR_MDNS_DISABLE` | `false` | Set to `true` to do the same. |
| `VANTYR_MDNS_WSS_URL` | From `PUBLIC_BASE_URL` | Agent address to announce, such as `wss://vantyr.example.com/ws/agent`. Must start with `wss://`. |
| `VANTYR_MDNS_ADDRESSES` | Found automatically | Server IP addresses to announce, separated by commas. |
| `VANTYR_MDNS_PORT` | Port in `LISTEN_ADDR` | Port to announce. |

The announced machine name comes from `COMPUTERNAME`, then `HOSTNAME`, then `vantyr`.

## Single sign-on

Set all four required settings to turn it on. None can be read from a file. [OIDC](OIDC) explains the setup.

| Setting | Default | Meaning |
| --- | --- | --- |
| `OIDC_ISSUER_URL`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_REDIRECT_URL` | Not set | Required. |
| `OIDC_SCOPES` | `openid profile email` | What to ask the provider for. |
| `OIDC_ADMIN_GROUP`, `OIDC_OPERATOR_GROUP` | Not set | Groups that get the admin or operator role. |
| `OIDC_ALLOWED_GROUPS` | Everyone | Only these groups can sign in. |
| `OIDC_AUTO_LOGIN` | `false` | Skip the Vantyr sign-in page. |
| `VANTYR_AUTHENTIK_DIRECTORY_TOKEN` | Not set | Authentik API token, to bring people in from Authentik. |
| `VANTYR_AUTHENTIK_DIRECTORY_PROVIDER_ID` | Not set | Number of the Authentik provider Vantyr uses. Needed with the token. |

## Notifications and integrations

[Notifications](Notifications) explains each channel. Only `INTEGRATION_API_TOKEN` and the `VAPID_` settings can be read from a file.

| Channel | Required | Optional |
| --- | --- | --- |
| Email | `SMTP_HOST`, `SMTP_FROM`, `SMTP_TO` | `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`, `SMTP_TLS` (`starttls`), `SMTP_SUBJECT_PREFIX` |
| Slack | `SLACK_WEBHOOK_URL` | |
| Discord | `DISCORD_WEBHOOK_URL` | |
| Microsoft Teams | `TEAMS_WEBHOOK_URL` | |
| Telegram | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | |
| ntfy | `NTFY_URL` | `NTFY_TOKEN` |
| Pushover | `PUSHOVER_TOKEN`, `PUSHOVER_USER_KEY` | |
| Webhook | `NOTIFY_WEBHOOK_URL` | `NOTIFY_WEBHOOK_AUTH_HEADER` |
| [Home Assistant](Home-Assistant) | `HOME_ASSISTANT_URL`, `HOME_ASSISTANT_ACCESS_TOKEN` | `HOME_ASSISTANT_EVENT_TYPE` (`vantyr_alert`), `HOME_ASSISTANT_SKIP_TLS_VERIFY` (`false`) |
| Browser | Nothing with Docker Compose | `VANTYR_NOTIFICATION_KEY_DIR`, or `VAPID_PUBLIC_KEY` with `VAPID_PRIVATE_KEY`, and `VAPID_SUBJECT` |

Browser notifications need a saved key. Both Compose files set `VANTYR_NOTIFICATION_KEY_DIR`, and the server creates the key there. If that key is later missing or damaged, the server does not start until you restore it. `VAPID_SUBJECT` is a contact address. It defaults to `PUBLIC_BASE_URL` when that is HTTPS, otherwise `mailto:admin@localhost`.

`INTEGRATION_API_TOKEN` is the password for reading live device status from your own tools at `/api/integration/agents/live`. It is off until you set it. See [Home Assistant](Home-Assistant).

## Home DNS and web protection

`deploy/home/compose.yaml` sets the ones it needs. Change them only if you build your own setup.

| Setting | Default | File | Meaning |
| --- | --- | --- | --- |
| `VANTYR_CONTROLLER_KEY_DIR` | Not set | Yes | Private folder for the key that protects saved router sign-ins. Without it you can't connect a router. |
| `VANTYR_LOCAL_CONTROL_DIR` | Not set | Yes | Private folder the server shares with the DNS server. |
| `VANTYR_LOCAL_DNS_DIR` | Not set | Yes | DNS server state folder. Needs the setting above and the one below. |
| `VANTYR_LOCAL_DNS_ADDRESS` | Not set | Yes | LAN address the DNS server answers on. |
| `VANTYR_HOME_PROXY_DIR` | Not set | Yes | Private folder for web protection keys. Turns web protection on. Needs the DNS settings above and Linux. |
| `VANTYR_HOME_PROXY_PORT` | `15354` | Yes | Port phones connect to, 1024 or higher. |
| `VANTYR_HOME_PROXY_BIND_ADDRESS` | `VANTYR_LOCAL_DNS_ADDRESS` | Yes | Address web protection listens on. The home setup uses `0.0.0.0` inside the container. |
| `VANTYR_HOME_PROXY_DNS_SERVER` | `VANTYR_LOCAL_DNS_ADDRESS`, port 53 | Yes | DNS server web protection uses, as address and port. |
| `VANTYR_LOCAL_DNS_WORKER` | `home-dns` | Yes | Name of the DNS server that web protection follows. |
| `VANTYR_LOCAL_DNS_ADOPT_GATEWAY`, `VANTYR_LOCAL_DNS_ADOPT_CREDENTIAL`, `VANTYR_LOCAL_DNS_ADOPT_CONFIG` | Not set | Yes | Keep using a Vantyr DNS server that was already set up. Set all three or none. |
| `VANTYR_ROUTER_OBSERVATIONS_ENABLED` | `true` | No | Set to `false` to stop reading the device list and traffic from the router. |

## Rarely needed

These limit small internal records. None can be read from a file, and a value outside the range is ignored.

| Setting | Default | Range | Meaning |
| --- | --- | --- | --- |
| `VANTYR_DNS_EVENT_BATCH_MAX` | `1000` | 1 to 10000 | DNS log deliveries to remember, so none is counted twice. |
| `VANTYR_GATEWAY_REPORT_DAYS` | `7` | 1 to 30 | Days to keep DNS server status reports. |
| `VANTYR_GATEWAY_REPORT_MAX` | `1000` | 1 to 10000 | Status reports to keep for each DNS server. |
| `VANTYR_ENROLL_ATTEMPT_DAYS` | `7` | 1 to 30 | Days to keep attempts to join a device to the home network. |
| `VANTYR_ENROLL_ATTEMPT_MAX` | `200` | 1 to 1000 | Attempts to keep. |
| `VANTYR_ENROLL_RECORD_DAYS` | `7` | 1 to 30 | Days to keep ended network access records. |
| `VANTYR_ENROLL_RECORD_MAX` | `500` | 1 to 5000 | Ended records to keep. |
