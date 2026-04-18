# Usage

## Dashboard

1. **Sign in** with the bootstrap admin password (`ADMIN_PASSWORD` or legacy `UI_PASSWORD`). The UI calls `POST /api/login` and receives a **CSRF token** for mutating requests.
2. **Overview** lists agents; open one for per-agent tabs (see [Features](Features)).
3. **Rules** (`/rules`) centralizes alert rules, app blocking, internet access rules, scheduled scripts, and a cross-agent **Events** feed.
4. **Settings** (`/settings`) covers global retention, storage, URL categorization, agent enrollment tokens, and related admin options.
5. **Audit / activity log** (where exposed in the UI) records operator actions.

**Remote script execution** (ad-hoc scripts on an agent, or scheduled scripts) is **off** unless `ALLOW_REMOTE_SCRIPT_EXECUTION=true` on the server. Turning it on is effectively **arbitrary code execution** on monitored machines — use only in trusted environments.

### Roles

Dashboard users have a **role** (`admin`, `operator`, or `viewer`). Over the viewer WebSocket (`/ws/view`), only **operator** and **admin** users may send remote-control messages; **viewer** users receive telemetry only.

---

## Windows agent

### Connection URL

Configure a **WebSocket URL** that includes the path `**/ws/agent`**, for example:

- `wss://192.168.1.10:9000/ws/agent`
- `wss://monitor.example.com/ws/agent`

The agent **refuses plain `ws://`** and requires `**wss://**` (TLS). This is enforced in `agent/src/main.rs` so accidental cleartext exposure is blocked.

### Authentication: shared secret vs enrollment

The server can authenticate agents in two ways (see startup logs in `server/src/main.rs`):


| Server configuration                                                      | Agent behavior                                                                                                                                        |
| ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `**AGENT_SECRET` set**                                                    | Agents send `?name=…&secret=…` matching the shared secret (agent field `**AGENT_PASSWORD**` / stored password in config).                             |
| `**AGENT_SECRET` unset** (and `ALLOW_INSECURE_AGENT_AUTH` is not enabled) | **Per-device tokens** only. Admins create **enrollment codes** in the dashboard; the agent exchanges a code for a token via `POST /api/agent/enroll`. |


You can use `**AGENT_SECRET**` for a simple shared password across all agents, or rely on **enrollment** for per-machine tokens without sharing one global secret.

### Display name

Defaults to the Windows `**COMPUTERNAME**` environment variable unless overridden.

### Settings UI (default)

Configure server URL, name, and secret in the agent settings window. The process runs without a normal taskbar entry; open the window with the global hotkey **Ctrl+Shift+F12**.

Closing the window **hides** it (the service keeps running). Use **Exit Agent** to terminate.

### Config file location

The Windows agent stores settings in `**%ProgramData%\Sentinel\config.dat**`. The file is **DPAPI**-encrypted at machine scope (see `agent/src/config.rs` in the repo). The agent does not use `%LOCALAPPDATA%` for this file.

### Enrollment file (optional)

To adopt a machine **without** typing the enrollment code in the UI, place a plaintext `enroll.json` under `%ProgramData%\Sentinel\` on Windows with the **six-digit code** from the dashboard. On startup the agent calls `**POST /api/agent/enroll`**, receives a **per-device** WebSocket token, writes `config.dat`, and **deletes** `enroll.json`.

### Headless / automation overrides

Non-empty environment variables override saved disk config:


| Variable           | Purpose                                                                                                          |
| ------------------ | ---------------------------------------------------------------------------------------------------------------- |
| `AGENT_SERVER_URL` | Full WebSocket URL including `/ws/agent` (query parameters for name/secret are appended by the agent as needed). |
| `AGENT_NAME`       | Agent display name.                                                                                              |
| `AGENT_PASSWORD`   | Must match server `AGENT_SECRET` when using shared-secret mode, or stores the per-device token after enrollment. |


Also useful:

- `--no-ui` or `AGENT_NO_UI` — run without the settings window.
- `--show-ui` or `AGENT_SHOW_UI` — force UI when needed.
- `AGENT_LOG_FILE`, `RUST_LOG` — logging.

### Build (Windows target)

From the `agent/` directory (example using **cargo-xwin** from Linux):

```bash
cd agent
cargo xwin build --release
```

Output path depends on the target (e.g. `target/x86_64-pc-windows-msvc/release/sentinel-agent.exe`).

---

## HTTPS, cookies, and reverse proxies

- **TLS at a reverse proxy:** Configure the proxy to send `**X-Forwarded-Proto: https`**. Then `ENFORCE_HTTPS=true` is appropriate, and session cookies can use secure settings when the request is treated as HTTPS.
- **WebSocket upgrades:** The proxy may send `**X-Forwarded-Proto: wss`** for upgrade requests; Sentinel treats `wss` like TLS for enforcement purposes.
- **Plain HTTP only:** Set `**ENFORCE_HTTPS=false`**. Avoid forcing `**COOKIE_SECURE=true`** unless browsers actually connect over HTTPS to the dashboard origin.

**Agents** must still use `**wss://`** to the server host even when the dashboard is served over plain HTTP on a lab network — terminate TLS for the **same host** (or a dedicated TLS endpoint) that agents use for WebSockets.