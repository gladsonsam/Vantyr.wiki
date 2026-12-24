# Security

Vantyr is experimental. It can watch screens, record typed text and control devices, and its code has had no professional security review. Don't use it where a break-in would do real harm, and only monitor devices and people you are allowed to.

## Report a problem

Don't open a public issue. Open the repository's [Security tab](https://github.com/gladsonsam/Vantyr/security) and choose **Report a vulnerability**. If you can't, use a private contact listed on the project's GitHub profile.

Say what goes wrong, how to repeat it, which part is affected and whether it needs a sign-in. Leave out real screenshots, typed text, passwords and tokens. Only the latest commit on `main` is supported, and fixes are best effort. The full policy is in [SECURITY.md](https://github.com/gladsonsam/Vantyr/blob/main/SECURITY.md).

## Accounts

| Protection | How it works |
| --- | --- |
| Passwords | Stored as Argon2 hashes. The first account needs 12 characters. Accounts added later accept fewer (6 or 8, depending on the screen), so choose long ones yourself. |
| Sessions | Last one day. The browser holds a random token in a cookie that scripts can't read, and the database holds only its SHA-256 hash. |
| Ending sessions | Resetting a password, changing a role or turning off **Can sign in** ends that person's sessions. |
| CSRF | Requests that change something need a token tied to the session. |
| Sign-in limit | 10 failures in 15 minutes lock the address, the username or both. The dashboard shows how long to wait. A server restart clears the count. |
| Two-factor | Optional, for each person, under **Account settings > Two-factor sign-in**. You get 10 recovery codes, each good for one sign-in. |

Keep the recovery codes. An admin can't switch off someone else's two-factor sign-in from the dashboard.

Two-factor applies to password sign-in only. With single sign-on, set it up at your provider.

### Roles

| Role | Can do |
| --- | --- |
| Viewer | Watch live screens and read activity, **including typed text**, alerts and the audit log. Can't control devices or open Recall. |
| Operator | Also control devices, use files, the terminal and scripts, hear live audio, open Recall and clear a device's history. |
| Admin | Everything, including people, rules, settings and adding or removing devices. |

A viewer is not a low-trust guest: there is no way yet to limit someone to certain devices. Rights to the [Network](Network) pages are given separately and don't come with a role.

### Single sign-on

**If `OIDC_ALLOWED_GROUPS` is empty, everyone your sign-in provider accepts gets a Vantyr account.** They become admin or operator if they are in the groups you mapped, and otherwise **viewer**. A viewer can already see screens and typed text, so set the allowed groups. The list is checked only when the account is first created. See [OIDC](OIDC).

## Devices

**Adding a device.** An admin makes a six-digit pairing code. It lasts 10 minutes and works once unless you choose otherwise. A device with a valid code is added straight away. A device that asks without a code waits for an admin to approve it. Attempts are limited per address.

**Device tokens.** Each device gets its own random token. The server stores only an Argon2 hash. Agents refuse to connect without TLS (`wss://`).

**Modules.** Each kind of access, such as **Live screen**, **Keyboard text**, **Remote input**, **File access** or **Terminal**, is a module. All modules start off and are turned on at the device:

- Windows: agent settings, **Security > Modules**.
- Linux: for example `vantyr-agent --module-permission live_screen on`.

The dashboard can turn a module off but has no switch to turn one on. The agent checks modules itself, whatever the server asks. Turn on only what you need.

**Scripts and terminal.** `ALLOW_REMOTE_SCRIPT_EXECUTION` is off by default. While it is off, the server refuses scripts, scheduled scripts and the terminal for every role. Once on, they also need the operator role (admin for scheduled scripts) and the matching module on the device. The switch does not cover files or remote control.

**Agent updates.** The Windows agent checks the signature of an update after downloading it.

## Server

### HTTPS

`ENFORCE_HTTPS` is on unless you turn it off, but both supplied Docker setups turn it off so the first start works. Put a reverse proxy with HTTPS in front, have it send `X-Forwarded-Proto: https`, and set `ENFORCE_HTTPS=true`. Plain requests then get error 426, except the health checks and `/metrics`. Cookies are marked `Secure` on HTTPS.

The server believes that header from anyone, so only the proxy should be able to reach port 9000.

### Trusted proxies

Set `TRUSTED_PROXY_CIDRS` to your proxy's exact address. Otherwise everyone behind the proxy shares one sign-in limit, and one person's wrong passwords lock out all. Vantyr uses the first address in `X-Forwarded-For`, so the proxy should replace that header instead of adding to it. In nginx:

```nginx
proxy_set_header X-Forwarded-For $remote_addr;
proxy_set_header X-Forwarded-Proto $scheme;
```

### Secrets and keys

| What | Where it is kept |
| --- | --- |
| Database URL, admin password, integration token | An environment variable, or a file named with `_FILE`, such as `ADMIN_PASSWORD_FILE`. |
| `OIDC_*` and notification channel secrets | Environment only. `_FILE` does not work for these. |
| Router sign-in | Encrypted (AES-256-GCM) in the database. The key is in a private folder outside it (`VANTYR_CONTROLLER_KEY_DIR`). |
| Browser notification keys | A file only the server can read (`VANTYR_NOTIFICATION_KEY_DIR`), unless you supply your own keys. |
| Recall pictures | Not encrypted unless you set up a keyring. See [Recall](Recall). |
| Agent settings and token | Windows: encrypted for that machine. Linux: a plain file only its user can read. |

[Configuration](Configuration) lists the settings. Back up the key folders with the database.

## Audit log

**Audit log** records sign-ins and failed attempts, account changes, remote control, terminal sessions, scripts, and who viewed activity or searched Recall. Network changes are listed under **Network > Change history**.

The dashboard can't edit or delete entries. They are kept forever unless you set `VANTYR_AUDIT_DAYS` (at least 30). Each device and account entry is also written to the server log, so you can keep a copy elsewhere.

## Known limits

- **The database is not encrypted by Vantyr.** Typed text, addresses, the text found in Recall pictures and two-factor secrets are readable to anyone with the database or a backup. Encrypt the disk and the backups.
- **The server can read everything**, including encrypted Recall pictures. This is not end-to-end encryption.
- **Whoever controls the server controls the devices**, as far as their modules allow. With terminal, scripts, files or remote input on, that can mean the whole device, including its module switches.
- **An agent password protects the settings window only.** Someone running programs as that user can get around it.
- **The Windows update signature is not checked again** by the service that installs the update. A program already running on that PC might abuse this.
- **The audit log is not tamper-proof.** Someone with database access can change it, and the addresses in it can be faked unless your proxy replaces `X-Forwarded-For`.
- **`/metrics` needs no sign-in.** Block it at the proxy or set `METRICS_ENABLED=false`.
- **Removing someone at your sign-in provider does not end their open session**, which can last up to a day. Turn off **Can sign in** too.

## Checklist

1. Keep Vantyr on your home network or a VPN if you can.
2. Use HTTPS, set `ENFORCE_HTTPS=true` and `TRUSTED_PROXY_CIDRS`, and close port 9000 to everything but the proxy.
3. Use long passwords, and turn on two-factor sign-in for admins and operators.
4. With single sign-on, set `OIDC_ALLOWED_GROUPS`.
5. Give each person the lowest role that works.
6. Leave `ALLOW_REMOTE_SCRIPT_EXECUTION` off unless you use it.
7. Turn on only the modules you need on each device.
8. Revoke unused pairing codes under **Settings > Agents**.
9. Encrypt the server's disk, the Recall pictures and the backups.
10. Set `API_RATE_LIMIT_PER_SECOND` and block `/metrics` if the dashboard is on the internet.
11. Tell people what is recorded on their device.
