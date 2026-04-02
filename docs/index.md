# Sentinel

A lightweight, self-hosted monitoring system built with Rust and React. A Windows agent streams telemetry to a Rust server, which powers a live web dashboard.

## Quick tour

### Agents overview

![Agents overview](assets/sentinel/dashboard-agents-overview.jpg)

- See which agents are online/offline and when they were last seen.
- Jump into an agent to review activity history, screen, software, scripts, and files.

### Live screen viewer

![Screen viewer](assets/sentinel/agent-screen-viewer.jpg)

- Demand-driven MJPEG streaming: capture starts when viewers connect and stops when nobody is watching.
- Optional remote control (mouse/keyboard) from the dashboard.

### Activity timeline

![Activity timeline](assets/sentinel/agent-activity-timeline.jpg)

- Timeline of foreground applications/windows with durations.
- Drill down into captured data and related events.

## Features (detailed)

### Activity & captured data

- **Window focus history**

  ![Window focus history](assets/sentinel/agent-window-focus-history.jpg)

- **Alert notifications**

  ![Alert notifications](assets/sentinel/agent-alert-notifications.jpg)

### System & tools

- **System specs**

  ![System specs](assets/sentinel/agent-system-specs.jpg)

- **Installed software inventory**

  ![Installed software](assets/sentinel/agent-installed-software.jpg)

- **Remote script execution** (high risk)

  ![Remote script](assets/sentinel/agent-remote-script.jpg)

  Only enable this feature in trusted environments.

- **File browser**

  ![File browser](assets/sentinel/agent-file-browser-documents.jpg)

## Administration & auditing

- **Agent audit log**

  ![Agent audit log](assets/sentinel/agent-audit-log.jpg)

- **Global activity log**

  ![Activity log](assets/sentinel/activity-log.jpg)

- **Users**

  ![Users](assets/sentinel/settings-users.jpg)

- **Retention & storage**

  ![Retention & storage](assets/sentinel/settings-retention-storage.jpg)

- **Notifications configuration**

  ![Agent groups](assets/sentinel/notifications-agent-groups.jpg)

  ![Edit alert rule](assets/sentinel/notifications-alert-rule-edit.jpg)
