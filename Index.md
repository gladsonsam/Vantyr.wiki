# Sentinel

A lightweight, self-hosted monitoring system built with Rust and React. A Windows agent streams telemetry to a Rust server, which powers a live web dashboard.

## Quick tour

### Agents overview

![Agents overview](docs/assets/sentinel/dashboard-agents-overview.jpg)

- See which agents are online/offline and when they were last seen.
- Jump into an agent to review activity history, screen, software, scripts, and files.

### Live screen viewer

![Screen viewer](docs/assets/sentinel/agent-screen-viewer.jpg)

- Demand-driven MJPEG streaming: capture starts when viewers connect and stops when nobody is watching.
- Optional remote control (mouse/keyboard) from the dashboard.

### Activity timeline

![Activity timeline](docs/assets/sentinel/agent-activity-timeline.jpg)

- Timeline of foreground applications/windows with durations.
- Drill down into captured data and related events.

## Features (detailed)

### Activity & captured data

- **Window focus history**

  ![Window focus history](docs/assets/sentinel/agent-window-focus-history.jpg)

- **Alert notifications**

  ![Alert notifications](docs/assets/sentinel/agent-alert-notifications.jpg)

### System & tools

- **System specs**

  ![System specs](docs/assets/sentinel/agent-system-specs.jpg)

- **Installed software inventory**

  ![Installed software](docs/assets/sentinel/agent-installed-software.jpg)

- **Remote script execution** (high risk)

  ![Remote script](docs/assets/sentinel/agent-remote-script.jpg)

  Only enable this feature in trusted environments.

- **File browser**

  ![File browser](docs/assets/sentinel/agent-file-browser-documents.jpg)

## Administration & auditing

- **Agent audit log**

  ![Agent audit log](docs/assets/sentinel/agent-audit-log.jpg)

- **Global activity log**

  ![Activity log](docs/assets/sentinel/activity-log.jpg)

- **Users**

  ![Users](docs/assets/sentinel/settings-users.jpg)

- **Retention & storage**

  ![Retention & storage](docs/assets/sentinel/settings-retention-storage.jpg)

- **Notifications configuration**

  ![Agent groups](docs/assets/sentinel/notifications-agent-groups.jpg)

  ![Edit alert rule](docs/assets/sentinel/notifications-alert-rule-edit.jpg)
