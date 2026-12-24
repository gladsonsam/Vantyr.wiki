# Usage

This page covers everyday use: accounts, devices, remote control and your data. To install the server first, see [Deployment](Deployment).

To look around without a server, run `npm ci` and then `npm run demo` in a copy of the source code. It opens the dashboard with made-up data.

## Accounts and roles

### Create the parent account

1. Open your dashboard address, such as `https://vantyr.example.com`.
2. On **Create your parent account**, enter a **Username** and a **Password** of at least 12 characters.
3. Choose **Get started**.

You are signed in as an admin. The **Network** page opens first.

This screen shows only while there are no accounts. You can also create the first account from your settings file. See [Configuration](Configuration#first-account).

After 10 wrong passwords in 15 minutes, sign-in is locked for a while.

### Add a person

1. Go to **Admin > People** and choose **Add person**.
2. Enter their name. That is enough to assign devices to them.
3. To let them use the dashboard, turn on **Can sign in** and set a username and a password.

New sign-ins start as **Viewer**. The menu on a person's row has **Edit profile**, **Change role**, **Reset password** and **Linked identities**. Turn **Can sign in** off to stop someone signing in.

To link a person to their devices, open a device and choose **Assign people…** in its **…** menu.

| Role | Can do |
| --- | --- |
| **Viewer** | See devices, their recorded activity and the live screen. Can't change or control anything, or open Recall. |
| **Operator** | Everything a viewer can. Also control devices, hear sound, open Recall, files and logs, run scripts and the terminal, and restart, lock or wake devices. |
| **Admin** | Everything. Only admins add devices, manage people and groups, set rules, block the internet and change settings. |

Recorded activity can include keystrokes, so give even the **Viewer** role with care.

To sign in with an existing identity provider, see [OIDC](OIDC).

## Two-factor sign-in

Two-factor sign-in asks for a code from your phone as well as your password. Each person turns it on for their own account.

1. Open the account menu at the bottom of the sidebar and choose **Account settings**.
2. Under **Two-factor sign-in**, choose **Set up**.
3. Copy the key into your authenticator app, or choose **Open in authenticator app**.
4. Enter the 6-digit code and choose **Turn on**.
5. Save the recovery codes. They are shown once, and each works once.

If you lose your phone, sign in with a recovery code.

## Add a device

The agent is the small program that connects a computer to Vantyr. It runs on Windows and on 64-bit Intel or AMD Linux. It needs a secure `wss://` address, so set up [HTTPS](Deployment#https-with-a-reverse-proxy) first.

### Get a pairing code

1. Go to **Devices** and choose **Enroll agent**.
2. Choose **Generate code**. The 6-digit code is shown once and works for 10 minutes.

A device that uses the code is added at once. Under **Options** you can set a name, a longer time, or how many devices may use the code. To cancel a code, go to **Settings > Agents**.

A device can also ask to join without a code. It then appears under **Waiting for approval** on the **Devices** page. Choose **Approve** only if you recognise it.

### Windows

1. Download the `.msi` file from the [releases page](https://github.com/gladsonsam/Vantyr/releases) and install it.
2. The agent window opens. If it doesn't, press **Ctrl+Shift+F12**.
3. Under **Connection**, choose **Find on network**, or type the **Server URL**, such as `wss://vantyr.example.com/ws/agent`.
4. Enter the **Pairing code** and choose **Request access**.
5. Turn on what you want to use. See [Device permissions](#device-permissions).

If **Find on network** finds nothing, see [Let agents find the server](Deployment#let-agents-find-the-server).

### Linux

The Linux agent has no window. Install it as the person who uses the computer, not as root.

1. Download `vantyr-agent-linux-x86_64.tar.gz` from the [releases page](https://github.com/gladsonsam/Vantyr/releases).
2. Install the agent and its service:

   ```bash
   tar xzf vantyr-agent-linux-x86_64.tar.gz
   install -Dm755 vantyr-agent-linux/vantyr-agent ~/.local/bin/vantyr-agent
   install -Dm644 vantyr-agent-linux/packaging/linux/vantyr-agent.service ~/.config/systemd/user/vantyr-agent.service
   ```

3. Create `~/.config/vantyr/enroll.json` with your server address and pairing code:

   ```json
   {
     "server_url": "wss://vantyr.example.com/ws/agent",
     "pairing_code": "123456",
     "agent_name": "linux-pc"
   }
   ```

4. Start the agent. It deletes the file once it has paired.

   ```bash
   systemctl --user daemon-reload
   systemctl --user enable --now vantyr-agent.service
   ```

5. Turn on what you want to use. See [Device permissions](#device-permissions).

To record keystrokes and idle time, the agent needs access to input devices. Run `sudo usermod -aG input "$USER"`, then sign out and in again.

### Many devices at once

Make one code with enough uses and a longer time. Put an `enroll.json` file like the one above on each computer before the agent starts. On Windows the file goes in `%ProgramData%\Vantyr\`. Give each device its own `agent_name`, because two devices can't share a name.

### Reinstall or replace a computer

Open the device and go to **Settings > General > Move to a new install**. Choose **Get code** and pair the new install with it. The old install is disconnected. The device keeps its history and settings.

## Device permissions

A new device shares nothing until you turn on modules on the device itself. The dashboard can turn a module off under the device's **Settings > Modules**, but never on.

- **Windows:** open the agent window, go to **Security** and tick what you need under **Modules**. Each tick saves at once.
- **Linux:** run `~/.local/bin/vantyr-agent --module-permission live_screen on`. Use `off` to turn it off. Leave out the name and value to list the current state.

| Group | Modules and their Linux names |
| --- | --- |
| Monitoring | Keyboard text `keyboard_text`, Idle activity `idle_activity`, Active window `window_activity`, Browser URLs `browser_urls`, Recall recordings `recall` |
| Remote control | Live screen `live_screen`, Live audio `live_audio`, Remote input `remote_input`, Clipboard text `clipboard` |
| Device access | File access `files`, Terminal `terminal`, Scripts `scripts`, Log access `logs` |
| System and rules | Software inventory `software_inventory`, Resource metrics `resource_metrics`, System details `system_info`, System control `system_control` (lock, restart, shut down), App rules `app_policy`, Network rules `network_policy` |

### The agent window

This window is Windows only. Open it with **Ctrl+Shift+F12**, or **Show Agent Settings** in the tray icon's menu. Closing it leaves the agent running.

To stop others changing it, set a password under **Security**. It is then needed to open the window or choose **Exit agent**.

## Windows and Linux

Most features work on both. These differ:

| Feature | Windows | Linux |
| --- | --- | --- |
| Watch the screen | Yes | X11, or Wayland with Hyprland or Sway. Not GNOME or KDE on Wayland. |
| Take control | Yes | X11 only |
| See the lock and sign-in screens | Yes | No |
| Sound | Yes | No |
| Website history from the agent | Yes | No |
| App history | Yes | Best on Hyprland, limited elsewhere |
| App blocking | Yes | Only programs run by the same user |
| Internet blocking by the agent | Yes | Needs root rights |
| Restart and shut down | Yes | Only if the system allows that user to |
| Ctrl+Alt+Del, messages on the device, blocking its mouse and keyboard | Yes | No |
| Update from the dashboard | Yes | No |

## Find your way around

The **Devices** page lists every device. Filter it with **All**, **Active**, **Away** and **Offline**, or search. It also shows devices without an agent that Vantyr knows from your [network](Network). Press **Ctrl+K** (**⌘K** on a Mac) to search from any page.

In the list view, admins can select several devices to run a script, add them to a group or remove them.

Open a device and the sidebar changes to that device's menu. **All devices** takes you back.

- **Overview** has the live screen, CPU and memory, and activity by day.
- **Activity** has the timeline, websites, apps, keystrokes, alerts and usage.
- **Settings** has modules, [Recall](Recall), retention, updates, groups, the icon, and moving or deleting the device.

The other pages, such as **Blocking**, **Software** and **Specs**, do what their names say. **DNS** and **Proxy** appear only if the device uses [DNS](DNS) or [web protection](Network).

The top of the page has **Internet** to block or allow access, and **Power** to lock, restart or shut down. When the device is off, use **Wake on LAN**.

### Groups

Groups let you apply [rules](Rules) to several devices at once. Go to **Fleet > Groups**, choose **Create group** and pick its members. A device follows the rules of every group it is in.

## Remote control

The live screen is on the device's **Overview**. It needs the Live screen module, and Remote input to take control. Choose **Take control** to use its mouse and keyboard, and **Release control** when you finish. Only one person can control a device at a time.

If a device is offline, operators see its last screen.

**Screen tools** has the rest. Some of it is [Windows only](#windows-and-linux).

- **Quality:** **Auto** suits most connections. Pick **Bandwidth saver** on a slow one, or **Sharp** or **Ultra** for small text.
- **Monitor** and **Zoom:** choose a screen, or zoom in up to 400%.
- **Keys:** **Ctrl+Alt+Del**, **Task Manager**, **Windows key**, **Alt+Tab** and more.
- **Notification…:** show a message on the device.
- **Block the device's mouse and keyboard:** only you can use it while you are in control.
- **Fullscreen takes control:** on by default. Turn it off to watch in fullscreen without taking control.

**Sound** starts when you take control or go fullscreen. The sound button turns it off, and your choice is remembered. It needs the Live audio module.

**Lock and sign-in screens** work on Windows, including admin prompts.

**Copy and paste** works both ways while you are in control, with the Clipboard text module on. Your browser may ask for permission. If the dashboard is not on HTTPS, use the **Clipboard** button instead.

**Files** dropped on the screen are copied to the device's desktop. This needs the File access module.

**Browser shortcuts** such as **Ctrl+W** go to the device in Chrome and Edge while you are in fullscreen control. Hold **Esc** to leave.

**On a phone or tablet,** open **Screen tools > Touch**. **Direct** taps where you touch. **Trackpad** moves the pointer like a laptop. You can also choose what a tap does, such as **Right click**, **Drag** or **Scroll**. Use the keyboard button to type.

## Files

Open **Files** on the device to browse its drives and folders. You need the operator role and the File access module.

Use **Upload**, or drag files in, to copy files to the device. You can also download, rename, move and delete files. **Delete** is permanent.

## Terminal

The terminal opens a command line on the device: PowerShell on Windows, or the user's own shell on Linux. You need:

- the operator role
- `ALLOW_REMOTE_SCRIPT_EXECUTION=true` in the server's settings, then a server restart. It is off by default. See [Configuration](Configuration#scripts-and-schedules).
- the Terminal module on the device

Anyone with terminal access can run any command, so turn it on only if you need it.

## Scripts

**Scripts** runs a script once and shows the result. It needs the same server setting as the terminal, the operator role and the Scripts module.

Choose PowerShell or Command Prompt on Windows, or sh or Bash on Linux, then **Run**. A script is stopped after 2 minutes.

To run one on several devices, select them in the **Devices** list view and choose **Run script**. To run scripts on a schedule, see [Rules](Rules).

## Agent updates

### Windows

- **One device:** open it and go to **Settings > Updates > Update now**. The device must be on, and goes offline for a moment.
- **All devices:** the **Devices** page shows **Update all** when there is a new version.
- **Automatic:** turn on **Settings > System > Update Windows agents automatically**. It is off by default. To treat one device differently, use **Update automatically** in that device's **Settings > Updates**.

You can also update from the agent window with **Check for updates**.

### Linux

Update on the device itself. Download and unpack the new release, then run:

```bash
install -Dm755 vantyr-agent-linux/vantyr-agent ~/.local/bin/vantyr-agent
systemctl --user restart vantyr-agent.service
```

## Data and clearing

Keystrokes, app activity and website history are kept for 30 days by default. Older data is deleted automatically.

- **All devices:** go to **Settings > Data > Keep data for** and enter the days for each kind. Leave a box empty to keep that data forever.
- **One device:** open it and go to **Settings > Retention**. Leave a box empty to use the setting for all devices, or enter `0` to keep forever.

A shorter time deletes older data, and you can't get it back.

To remove a device and all its history, open it and go to **Settings > General > Delete**. This can't be undone.

Recall has its own limits. See [Recall](Recall). For alerts, scripts, performance graphs and the audit log, see [Configuration](Configuration#how-long-to-keep-data).

## Use it as a phone app

You can install the dashboard like an app if it is on HTTPS. Open it in your phone's browser and choose **Add to Home Screen** or **Install**. In Chrome and Edge you can also use **Settings > Alerts > This browser > Install app**.

To get alerts on your phone, see [Notifications](Notifications).
