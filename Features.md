# Features

What Vantyr can do, and where to read more. Some features work only on Windows. See [Windows and Linux](Usage#windows-and-linux).

## Computers

These need the Vantyr agent on the computer, and each one is off until you turn on its [module](Usage#device-permissions) there.

| Feature | What it does |
| --- | --- |
| [Live screen](Usage#remote-control) | Watch the screen as it is now. |
| [Remote control](Usage#remote-control) | Use the mouse, keyboard and clipboard, and hear the sound. On Windows this includes the lock and sign-in screens. |
| [Recall](Recall) | Go back to what was on the screen, and search the text in it. |
| [Activity](Usage#find-your-way-around) | See apps, websites, typed text and idle time by day. |
| [Files](Usage#files) | Browse, upload, download, rename and delete files. |
| [Terminal](Usage#terminal) and [scripts](Usage#scripts) | Run commands on one device or several. Off until you allow it on the server. |
| [Specs and software](Usage#find-your-way-around) | See the hardware, installed programs, and CPU, memory and disk use. |
| [Power](Usage#find-your-way-around) | Lock, restart, shut down or wake a device. |
| [Agent updates](Usage#agent-updates) | Update Windows agents from the dashboard, or automatically. |

## Rules

| Feature | What it does |
| --- | --- |
| [Alerts](Rules#alerts) | Tells you about a website, typed words, high load or a device that went offline. |
| [App blocking](Rules#app-blocking) | Closes programs, always or at set hours. |
| [Internet](Rules#internet) | Cuts off a device's internet, always or at set hours. |
| [Scheduled scripts](Rules#scripts) | Runs a script every hour, day or week on Windows. |
| [Notifications](Notifications) | Sends alerts to your browser, email, Slack, Discord, Teams, Telegram, ntfy, Pushover, a webhook or [Home Assistant](Home-Assistant). |

## Home network

These need the [home setup](Deployment#pick-a-setup). They work for phones, TVs and other devices without an agent.

![The DNS log, with allowed and blocked websites](images/dns-log.png)

| Feature | What it does |
| --- | --- |
| [DNS log](DNS#log) | Shows which websites each device looked up. |
| [Blocking](DNS#blocking) | Blocks ads, adult content, gambling, apps, or websites you choose. |
| [Redirects](DNS#redirects) | Gives your own servers easy names. |
| [Safe search](DNS#safe-search) | Hides adult results on Google and Bing, and limits YouTube. |
| [Settings per device](DNS#devices) | Turns blocking, logging or safe search on or off for one device. |
| [UniFi router](Network#connect-unifi) | Lists the devices in your home and their traffic by app. |
| [Web protection](Network#web-protection) | Filters websites on a phone or tablet, including page addresses. |
| [Website alerts](Network#website-alerts) | Tells you when a device looks up a website. |

## Accounts

| Feature | What it does |
| --- | --- |
| [Roles](Usage#accounts-and-roles) | Gives each person admin, operator or viewer access. |
| [Two-factor sign-in](Usage#two-factor-sign-in) | Asks for a code from your phone as well as a password. |
| [Single sign-on](OIDC) | Signs in through Authentik or another OpenID Connect provider. |
| [Audit log](Security#audit-log) | Records who signed in, changed something, took control or looked at activity. |
| [Phone app](Usage#use-it-as-a-phone-app) | Installs the dashboard on your phone's home screen. |
