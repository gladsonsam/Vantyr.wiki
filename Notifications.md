# Notifications

Vantyr can tell you when an alert rule fires: in your browser, by email, or through a chat or push app. Make the rules first, under [Rules](Rules#alerts).

Every alert goes to every channel you set up. You can't choose channels per rule. Alerts are always listed under **Rules > Events**, even with no channel.

Alerts about visited websites on your network are separate. See [Network](Network#website-alerts).

## Browser notifications

1. Open Vantyr over HTTPS.
2. Go to **Settings > Alerts**.
3. Under **This browser**, turn on **Notify me in this browser** and allow notifications when asked.

Do this in each browser you want alerts in. On an iPhone or iPad, first add Vantyr to the Home Screen and open it from there.

Any signed-in account can turn this on, including viewers. It then gets alerts for all devices, with the matched text.

| You see | Do this |
| --- | --- |
| Not supported | Use HTTPS and a browser that supports push notifications |
| Blocked for this site | Allow notifications for Vantyr in the browser's site settings |
| Not set up on this server | Set the [browser key settings](Configuration#notifications-and-integrations). Both Compose files already do this. |
| Disconnected | Choose **Reconnect** |

A new alert replaces the last one on screen. An alert that can't be delivered within 12 hours is dropped.

## Set up a channel

1. Add the channel's settings to `.env`. The home setup needs [one extra file](Deployment#add-more-settings) first.
2. Run `docker compose up -d`.
3. As an admin, open **Settings > Alerts**. The channel should say **Configured**.
4. Choose **Send test**. It tries every channel and shows which ones failed.

Keep these settings private. Anyone with a webhook address or token can post as you.

### Email

| Setting | Meaning |
| --- | --- |
| `SMTP_HOST` | Mail server. Required. |
| `SMTP_FROM` | Sender address. Required. |
| `SMTP_TO` | Who gets the mail. Separate addresses with commas. Required. |
| `SMTP_USERNAME`, `SMTP_PASSWORD` | Sign-in. Set both or neither. |
| `SMTP_TLS` | `starttls` (default), `implicit` or `none` |
| `SMTP_PORT` | 587 for `starttls`, 465 for `implicit`, 25 for `none`, unless you set it |
| `SMTP_SUBJECT_PREFIX` | Text before each subject |

Many mail providers need an app password here, not your normal password.

### Slack

Create an [incoming webhook](https://api.slack.com/messaging/webhooks) and set `SLACK_WEBHOOK_URL`. A Mattermost incoming webhook works too.

### Discord

In the channel's settings, open **Integrations > Webhooks**, create one and copy its address. Set `DISCORD_WEBHOOK_URL`.

### Microsoft Teams

Create an incoming webhook for the channel and set `TEAMS_WEBHOOK_URL`. Vantyr sends the older MessageCard format, so the webhook must accept it.

### Telegram

1. Create a bot with [@BotFather](https://t.me/BotFather) and set `TELEGRAM_BOT_TOKEN`.
2. Send the bot a message, or add it to your group.
3. Set `TELEGRAM_CHAT_ID` to the ID of that chat.

### ntfy

Set `NTFY_URL` to the full topic address, such as `https://ntfy.sh/my-secret-topic`. If the topic needs a sign-in, set `NTFY_TOKEN`. On a public server, anyone who guesses the topic name can read your alerts.

### Pushover

Set `PUSHOVER_TOKEN` to your application's token and `PUSHOVER_USER_KEY` to your user key.

### Webhook

Set `NOTIFY_WEBHOOK_URL`. Vantyr sends each alert there as JSON, with the fields listed under [Home Assistant](Home-Assistant#what-the-event-contains).

If the address needs a sign-in, set `NOTIFY_WEBHOOK_AUTH_HEADER` to `Header-Name: value`. A value with no header name is sent as `Authorization`.

### Home Assistant

See [Home Assistant](Home-Assistant).

## What gets sent

- **Title:** `Vantyr:` and the rule's name.
- **Text:** the device, the kind of alert, and the matched text, cut to 120 characters (48 for keystrokes).
- **Link:** opens Vantyr. You only get one when `PUBLIC_BASE_URL` is set.

Screenshots are not sent. The matched text can be private, so think about which services you send it to.

## If nothing arrives

- **The channel is under "Not set up":** a required setting is missing or wrong. Check the spelling, then run `docker compose up -d` again. `docker compose logs server` says why a channel was skipped.
- **The test fails:** the message on screen gives the reason.
- **Browser push fails in the test:** no browser has turned notifications on yet.
- **The test works but alerts don't come:** check that the rule is on, applies to the device, and shows up in **Rules > Events**. If it fired recently, it may be in its [cooldown](Rules#alerts).
