# Features

This page walks through Sentinel’s UI *by tab*, and shows what each area does (with screenshots).

> [!WARNING]
> Sentinel includes powerful monitoring and remote-control capabilities. Use only on machines you own/manage, and only in environments where you’ve handled consent, privacy, and security requirements.

## Overview (Agents)

The landing page lists agents and their status (online/offline, last seen, and summary details).

![Agents overview](docs/assets/sentinel/dashboard-agents-overview.png)

- Use this page to find the machine you want to inspect.
- Clicking an agent opens the per-agent view described below.

## Agent detail

The agent page is divided into top-level areas (Activity, System, Data, Settings). The sidebar also exposes quick links.

### Activity → Activity timeline

The Activity timeline gives a session-oriented view of what apps/windows were active over time.

![Activity timeline](docs/assets/sentinel/agent-activity-timeline.png)

Typical uses:
- High-level “what was happening” view during an incident window
- Jumping between active apps/windows to correlate with other captured signals

### System & tools → Specs

Shows system and agent details (OS, hardware info, uptime, etc.).

![System specs](docs/assets/sentinel/agent-system-specs.png)

### System & tools → Screen

Live screen viewing (MJPEG) is demand-driven: capture starts when viewers connect and should stop when nobody is watching.

![Screen viewer](docs/assets/sentinel/agent-screen-viewer.png)

Common uses:
- Confirm what is currently on-screen
- Remote assistance / triage (when paired with remote control)

### System & tools → Software

Installed software inventory collected from the agent.

![Installed software](docs/assets/sentinel/agent-installed-software.png)

### System & tools → Scripts (Remote script execution)

Allows sending scripts to run on the agent **if enabled on the server**.

![Remote script](docs/assets/sentinel/agent-remote-script.png)

Notes:
- This feature is intentionally gated by server config because it is effectively remote code execution.
- Only enable it in trusted environments.

### System & tools → Files

Browse the remote file system and download files.

![File browser](docs/assets/sentinel/agent-file-browser-documents.png)

Tips:
- The file browser opens in the user’s Documents folder by default.
- Use “Root” to jump to “This PC” (drive list) and browse other volumes.

### Data → Windows

Window focus history shows foreground window changes (app + window title).

![Window focus history](docs/assets/sentinel/agent-window-focus-history.png)

### Data → Alerts

Alert hits produced by the rules engine (URL/keys channels depending on what’s enabled/collected).

![Alert notifications](docs/assets/sentinel/agent-alert-notifications.png)

### Data → Audit (agent-scoped)

Audit log entries related to this agent’s views/actions (where implemented).

![Agent audit log](docs/assets/sentinel/agent-audit-log.png)

## Global admin areas

### Activity log (global)

Centralized audit/activity view across the system.

![Activity log](docs/assets/sentinel/activity-log.png)

### Users

Manage dashboard users and roles (admin-only).

![Users](docs/assets/sentinel/settings-users.png)

### Settings: retention & storage

Configure retention policies and see database/storage usage.

![Retention & storage](docs/assets/sentinel/settings-retention-storage.png)

### Notifications configuration

Create agent groups and alert rules.

![Agent groups](docs/assets/sentinel/notifications-agent-groups.png)

![Edit alert rule](docs/assets/sentinel/notifications-alert-rule-edit.png)

