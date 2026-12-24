# Rules

Rules watch your devices, block apps or the internet, and run scripts on a schedule. Open **Rules** in the menu. Only admins see it.

| Tab | What it does | Windows | Linux |
| --- | --- | --- | --- |
| [**Alerts**](#alerts) | Tells you when something happens | Yes | Part |
| [**App blocking**](#app-blocking) | Closes programs | Yes | Limited |
| [**Internet**](#internet) | Cuts a device's internet, always or at set times | Yes | Needs the agent to run as root |
| [**Scripts**](#scripts) | Runs scripts on a schedule | Yes | No |
| [**Events**](#events) | Lists what happened | Yes | Yes |

Rules only work on devices with the Vantyr agent. For phones, TVs and other devices, use [DNS](DNS) and [Network](Network).

## Before you start

Each rule needs a module that is turned on at the device. The dashboard can turn modules off, but not on. See [Device permissions](Usage#device-permissions).

| Rule | Module |
| --- | --- |
| URL and URL category alerts | **Browser URLs** |
| Keystroke alerts | **Keyboard text** |
| Resource alerts | **Resource metrics** |
| Alert screenshots | **Live screen** |
| App blocking | **App rules** |
| Internet | **Network rules** |
| Scripts | **Scripts** |

Every rule has an **Applies to** or similar choice: **All devices**, a **Group**, or one **Agent** (a single device). Use **Add scope** to pick more than one. You make groups on the **Groups** page.

The switch on each row turns a rule off without deleting it.

## Alerts

1. Open **Rules > Alerts** and choose **New rule**.
2. Pick a **Channel** and fill in what to look for.
3. Choose who it applies to.
4. Choose **Create rule**.

| Channel | Fires when | Works on |
| --- | --- | --- |
| **URL** | A visited web address matches the pattern | Windows |
| **URL category** | A visited site is in a category, such as `adult` | Windows |
| **Keystrokes** | Typed text matches the pattern | Windows, and Linux if the agent may read the keyboard |
| **Resource threshold** | CPU, memory or disk use goes above or below a percentage | Both |
| **Agent offline** | A device has been offline for a number of minutes (5 by default) | Both |

For URL category alerts, turn on [website categories](#website-categories) first. Use the category's original name from the list, even if you renamed it.

A resource alert fires on a single reading. It does not wait to see if the load stays high.

| Setting | Meaning |
| --- | --- |
| **Contains** / **Regex** | Find the text anywhere, or use a regular expression |
| **Case insensitive** | Treat capital and small letters the same. On by default. |
| **Cooldown (seconds)** | How long the rule stays quiet on that device after it fires. 300 by default, `0` for no wait. |
| **Take screenshot on trigger** | Save a picture of the screen with the event. The device must be online. Not available for **Agent offline**. |

An offline alert repeats after each cooldown until the device is back.

Every alert goes to **Events**, to the device's **Alerts** tool, and to all your [notification channels](Notifications). Screenshots stay in Vantyr and are not sent.

Deleting a rule also deletes its history. Turn it off instead if you want to keep that.

## App blocking

1. Open **Rules > App blocking** and choose **New rule**.
2. Type the program's file name in **App (EXE name)**, such as `tiktok.exe`.
3. Leave the match on **Contains**.
4. To block only at certain times, turn on **Only during set hours** and add a day, start and end. A window can run past midnight.
5. Choose **Add rule**.

The agent looks for matching programs every 2 seconds and closes them. The person sees the app close. There is no message, and unsaved work is lost.

- On Windows, the match is made against the full path, such as `C:\Program Files\App\app.exe`. **Contains** also matches folder names, so be specific. **Exact** needs the whole path, not only the file name.
- On Linux, the match also covers the command line, so a short pattern can close more than you want.
- Vantyr refuses patterns that match programs Windows needs, such as `explorer.exe`.

Choose **History** in the row's menu to see the latest closes.

This blocks programs, not websites. To block websites, see [DNS](DNS) and [Network](Network).

## Internet

An internet rule stops all network traffic from a device, including to other devices at home. The device keeps its connection to Vantyr, so you can still manage it.

1. Open **Rules > Internet** and choose **New rule**.
2. Under **Blocks**, choose the devices.
3. Turn on **Only during set hours** for a schedule, such as bedtime. Without hours, the devices lose internet right away.
4. Save the rule.

The person sees pages and apps fail to load. Vantyr shows no message on the device.

After you create a rule, you can change its hours but not its name or devices. To change those, delete it and make a new one.

- **A new schedule for a single device doesn't start:** turn the rule off and on again. This sends it to the device.
- **Before you delete a rule:** turn it off first. Otherwise a connected device can stay blocked until it reconnects.

To block one device now, open it and choose **Internet > Block internet…** at the top. Choose **Allow internet** to undo it.

### Hours and offline devices

App and internet hours follow the device's own clock. The rules are saved on the device, so they keep working when it is offline and after a restart. If someone turns the module off at the device, the block ends.

## Scripts

Scheduled scripts run in PowerShell or CMD, so they only work on Windows.

First set these on the server and restart it. See [Configuration](Configuration#scripts-and-schedules).

- `ALLOW_REMOTE_SCRIPT_EXECUTION=true`. Without it you can save a script, but it never runs. This also allows other remote commands, so read [Security](Security) first.
- `SCHEDULER_TIMEZONE`, such as `Europe/London`. Without it, times are in UTC.

Then:

1. Open **Rules > Scripts** and choose **New script**.
2. Give it a name, pick **PowerShell** or **CMD**, and paste the script.
3. Set a timeout, from 5 to 300 seconds. The default is 120.
4. Choose where it runs.
5. Choose **Add schedule**: every hour, day or week.
6. Choose **Create script**.

Use **Run now** in the row's menu to try it, and **Run history** to see the results. A device that is offline is skipped. It does not catch up later.

Results are kept for 90 days by default.

## Events

**Rules > Events** shows alerts, app blocks, script runs and device connections in one list. Filter it with **All**, **Alerts**, **App blocks**, **Scripts** or **Connections**. From an alert you can open its screenshot, or the device's activity at that time.

The list holds the latest 500 of each kind. Alerts are kept forever unless you set `ALERT_EVENT_RETENTION_DAYS`.

## Website categories

Categories label visited websites, such as `adult`. You see them in a device's activity, and alerts can use them. They do not block anything. They work on Windows devices with **Browser URLs** on.

1. Open **Settings > Data > Website categories**.
2. Turn on **Categorize websites**.
3. Choose **Download now** to get the lists.

Only new visits are labelled. The rest of the screen is optional:

| Setting | Use it to |
| --- | --- |
| **Update the lists automatically** | Keep the lists fresh. On by default. |
| **Categories > Manage** | Rename or hide categories, or count several as one group |
| **Overrides > Manage** | Put a site in a category yourself |
| **Apply to history**, in the overrides window | Label visits you already have. **Fill in missing categories** leaves existing labels alone. **Recheck recent sessions** checks recent visits again. |
| **List source** | Use another list. The address must be public and use HTTPS. |

The default lists come from UT1 (Toulouse), under the CC BY-SA 4.0 licence.
