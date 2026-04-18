# Features

This page walks through Sentinel’s dashboard **by tab**, with pointers to the underlying APIs where helpful.

> **Warning:** Sentinel includes powerful monitoring and remote-control capabilities. Use only on machines you own or manage, and only where you have handled consent, privacy, and security requirements.

---

## Global navigation

| Area | Route / location | Purpose |
|------|------------------|---------|
| **Agents (overview)** | `/` | Lists agents, online/offline status, shortcuts to open an agent. |
| **Rules** | `/rules` | Unified hub for alert rules, app blocking, internet access, scheduled scripts, and cross-agent events (see [Rules hub](#rules-hub-rules) below). |
| **Settings** | `/settings` | Global retention, storage, URL categorization, agent enrollment tokens, integrations, and related admin options (exact items depend on server capabilities). |
| **Activity log** | (global audit) | Operator-visible audit trail for sensitive actions (where implemented). |

`/notifications` redirects to `/rules` (legacy path).

![Agents overview](images/dashboard-agents-overview.jpg)

---

## Per-agent layout

The agent detail UI groups views into **sections** (Live, Control, Data, System, Settings). The **sidebar** and **top tab row** navigate the same set of **tabs** (see `frontend/src/lib/agentTabNav.tsx` in the repo).

### Live

| Tab | Description |
|-----|-------------|
| **Activity timeline** (`activity`) | Session-oriented history of foreground apps and windows; use “View in Timeline” from alert events to deep-link with a highlight. |
| **Screen + activity** (`live`) | Live MJPEG screen view plus activity context; capture is **demand-driven** (starts when viewers connect). |

![Activity timeline](images/agent-activity-timeline.jpg)

![Screen viewer](images/agent-screen-viewer.jpg)

### Control

| Tab | Description |
|-----|-------------|
| **Control** (`control`) | Remote mouse/keyboard and related controls. **Viewer** role users receive telemetry but do not send control commands over `/ws/view`. Internet access policy for the agent is linked from here to **Rules → Internet Access**. |

### Data (captured data)

| Tab | Description |
|-----|-------------|
| **Analytics** (`analytics`) | **URL analytics**: charts and tables derived from captured URLs — category mix over time, top sites, and browsing sessions (server APIs under `/api/agents/:id/analytics/...`). Requires URL history and, for categories, [URL categorization](Configuration) data. |
| **URLs** (`urls`) | Raw URL history as captured from the agent. |
| **Keystrokes** (`keys`) | Captured keystroke-related events (when enabled). |
| **Windows** (`windows`) | Foreground window focus history (app + title). |
| **Events** (`alerts`) | Alert rule hits for **this** agent (rule name, channel, snippet, etc.). Some rule types can attach extra evidence you can open from the event row when present. |
| **Logs** (`logs`) | Tail selected Windows log channels forwarded by the agent (when available). |

### System & tools

| Tab | Description |
|-----|-------------|
| **Specs** (`specs`) | Hardware/OS/agent version and related metadata. |
| **Software** (`software`) | Installed software inventory; operators can trigger a fresh collection run. |
| **Scripts** (`scripts`) | Ad-hoc remote scripts **only if** `ALLOW_REMOTE_SCRIPT_EXECUTION=true` on the server (remote code execution — keep off unless you explicitly trust the deployment). |
| **Files** (`files`) | Remote file browser and downloads; typically starts under the user’s Documents folder, with navigation to other drives. |

### Settings (agent-scoped)

| Tab | Description |
|-----|-------------|
| **Settings** (`settings`) | Per-agent options such as retention overrides, auto-update preferences, local UI password (when used), and other agent-specific configuration exposed by the server. |

---

## Rules hub (`/rules`)

The **Rules** page (`RulesPage` in the frontend) has five tabs:

| Tab | Label | What it does |
|-----|-------|----------------|
| `alert-rules` | **Alert Rules** | Create rules scoped to all agents, a group, or one agent. Channels include **URL**, **URL category**, and **Keystrokes**, with substring or regex match modes. Matches feed the agent **Events** tab and optional external notifications (e.g. Home Assistant). |
| `app-blocking` | **App Blocking** | Define executable/process patterns to block; optional **schedules** (time windows). Events appear in the **Events** tab and in per-agent app-block views. |
| `internet-access` | **Internet Access** | Rules that restrict outbound internet on Windows (agent enforces via firewall policy; the agent’s connection to Sentinel stays allowed). Optional schedules. |
| `scheduled-scripts` | **Scheduled Scripts** | Server-side cron-style schedules to run scripts on agents (**requires** `ALLOW_REMOTE_SCRIPT_EXECUTION=true` and trusted operators). |
| `events` | **Events** | Cross-agent feed: alert matches, app-block actions, scheduled script runs, and related connection events — unified timeline with filtering. |

Deep links use query parameters, for example: `/rules?tab=internet-access`.

---

## Feature ↔ API map (quick reference)

For automation or debugging, the REST surface is defined in `server/src/api/mod.rs`. Examples:

- Telemetry: `GET /api/agents/:id/windows`, `/keys`, `/urls`, `/activity`, …
- URL analytics: `GET /api/agents/:id/analytics/url-categories`, `.../url-sites`, `.../url-sessions`
- Screen: `GET /api/agents/:id/mjpeg`, `GET /api/agents/:id/screen`
- Rules: `/api/alert-rules`, `/api/app-block-rules`, `/api/internet-block-rules`, `/api/scheduled-scripts`, …

Unauthenticated paths include `GET /healthz`, `GET /readyz`, `GET /metrics` (if enabled), `GET /ws/agent`, and auth endpoints under `/api/login`, `/api/auth/*`. The dashboard session is required for `/api/*` (except auth) and `/ws/view` when authentication is enforced.
