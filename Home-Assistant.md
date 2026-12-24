# Home Assistant

Vantyr connects to Home Assistant in two ways:

- [**Alerts**](#send-alerts-to-home-assistant): Vantyr sends an event when an [alert rule](Rules#alerts) fires. Use it to send a push, flash a light or start any automation.
- [**Device status**](#read-device-status): Home Assistant asks Vantyr which devices are online and what they are doing.

## Send alerts to Home Assistant

1. In Home Assistant, open your profile, go to **Security**, and create a **long-lived access token**. Copy it now, because it is shown once.
2. Add these to Vantyr's `.env`. The home setup needs [one extra file](Deployment#add-more-settings) first.

   ```bash
   HOME_ASSISTANT_URL=http://192.168.1.20:8123
   HOME_ASSISTANT_ACCESS_TOKEN=your-token
   ```

3. Run `docker compose up -d`.
4. In Home Assistant, open **Developer tools > Events** and listen to `vantyr_alert`.
5. In Vantyr, open **Settings > Alerts** and choose **Send test**. The event should appear.

| Setting | Default | Meaning |
| --- | --- | --- |
| `HOME_ASSISTANT_URL` | Required | Starts with `http://` or `https://` |
| `HOME_ASSISTANT_ACCESS_TOKEN` | Required | The token from step 1. It can't be read from a file. |
| `HOME_ASSISTANT_EVENT_TYPE` | `vantyr_alert` | Event name. Use small letters, numbers and `_`, and start with a letter. |
| `HOME_ASSISTANT_SKIP_TLS_VERIFY` | `false` | Accept any certificate. Avoid this: someone on your network could then steal the token. |

Set `PUBLIC_BASE_URL` too if you want a link to Vantyr in your notifications.

### Get a push on your phone

The blueprint does this for you. You need the Home Assistant app on the phone.

1. In Home Assistant, go to **Settings > Automations & scenes > Blueprints** and choose **Import blueprint**.
2. Paste this address:

   ```
   https://raw.githubusercontent.com/gladsonsam/Vantyr/main/server/src/notify/vantyr_notification.yaml
   ```

3. Create an automation from it and pick your phone. The title, icon and color are optional.

The blueprint listens to `vantyr_alert`. If you changed the event name, change it in the automation too.

It finds the phone's notify action from the name the phone had when you added it. If no push arrives, check the automation's trace for the action name, or write your own.

### Write your own automation

```yaml
alias: Vantyr alert
triggers:
  - trigger: event
    event_type: vantyr_alert
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: "Vantyr: {{ trigger.event.data.rule_name }}"
      message: >-
        {{ trigger.event.data.agent_name }}: {{ trigger.event.data.snippet }}
```

To react to one kind of alert only, add this:

```yaml
conditions:
  - "{{ trigger.event.data.channel == 'agent_offline' }}"
```

### What the event contains

| Field | Value |
| --- | --- |
| `event_id` | Number of the alert |
| `rule_id`, `rule_name` | The rule that fired |
| `channel` | `url`, `url_category`, `keys`, `resource`, `agent_offline` or `test` |
| `agent_id`, `agent_name` | The device |
| `snippet` | The matched text |
| `ts` | Time, in seconds since 1970 |
| `dashboard_url`, `dashboard_activity_url` | Links to Vantyr. Only there when `PUBLIC_BASE_URL` is set. |

The [webhook channel](Notifications#webhook) sends the same fields.

## Read device status

1. Create a password with `openssl rand -hex 32` and set it as `INTEGRATION_API_TOKEN` in Vantyr's `.env`. Run `docker compose up -d`.
2. In Home Assistant's `secrets.yaml`, add:

   ```yaml
   vantyr_auth: "Bearer your-password"
   ```

3. In `configuration.yaml`, add a sensor. This one counts the devices that are online:

   ```yaml
   rest:
     - resource: https://vantyr.example.com/api/integration/agents/live
       headers:
         Authorization: !secret vantyr_auth
       scan_interval: 60
       sensor:
         - name: Vantyr devices online
           value_template: >-
             {{ value_json.agents | selectattr('online') | list | count }}
   ```

4. Restart Home Assistant.

Each entry in `agents` has:

| Field | Value |
| --- | --- |
| `id`, `name` | The device |
| `online` | `true` or `false` |
| `connected_at` | When it connected |
| `window_app`, `window_title` | The app and window in front |
| `url` | The website that is open |
| `activity`, `idle_secs` | Whether someone is using it, and for how long nobody has |
| `live_updated_at` | When this last changed |

What a device reports depends on its modules. Anyone with this password can read all of it, so keep it private.

## If it doesn't work

- **Home Assistant is under "Not set up" in Vantyr:** a required setting is missing, the address has no `http://` or `https://`, or the event name has other characters. `docker compose logs server` says which.
- **The test fails with 401:** the access token is wrong or was deleted. Create a new one.
- **Device status gives 404:** `INTEGRATION_API_TOKEN` is not set, or the server was not restarted.
- **Device status gives 401:** the password doesn't match, or `Bearer ` is missing in front of it.
