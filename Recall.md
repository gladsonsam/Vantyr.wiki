# Recall

Recall saves pictures of a device's screen so you can go back and see what was on it. Admins and operators can open it. Viewers can't.

Recall records everything on the screen, including private messages and passwords that are visible. Tell the people who use the device.

## Turn it on

1. At the device, open the Vantyr Agent app and go to **Security > Modules**.
2. Turn on **Recall recordings**. The dashboard can't do this for you.
3. Also turn on **Active window**, to see which app was open, and **Idle activity**, to stop recording when nobody is there.

On Linux there is no app window. Run `~/.local/bin/vantyr-agent --module-permission recall on`. See [Device permissions](Usage#device-permissions).

Pictures appear under **Recall** in the menu, and in the device's **Recall** tool.

To stop, turn the module off at the device. You can also turn off **Record screens** in the dashboard.

## Settings

Admins can change these under **Settings > Data > Recall** for all devices. For one device, open it, go to **Settings > Recall**, and set **Recording** to **Custom**.

| Setting | Default |
| --- | --- |
| **Record screens** | On |
| **Capture every** | 20 seconds |
| **While typing or clicking, every** | 6 seconds |
| **Make text in screens searchable** | On |
| **Image quality** | 45 of 100 |
| **Longest side** | 1600 pixels. `0` keeps full size. |
| **Skip similar screens** | 4 of 64. `0` skips only identical screens. |
| **Always keep one every** | 5 minutes |

For less storage, capture less often or lower the quality.

## What is recorded

| | |
| --- | --- |
| Screens | Every monitor, each on its own |
| App and window title | With **Active window** on. On Linux, only with Hyprland. |
| Searchable text | Windows only. The device reads the text itself. |
| Linux desktops | X11, and Wayland desktops such as Hyprland and Sway. Not GNOME or KDE on Wayland. |

Recall skips:

- a screen that looks almost the same as the last one
- time when nobody has used the keyboard or mouse for 60 seconds, if **Idle activity** is on

**Nothing else is left out.** Private browser windows are recorded like any other window. You can't exclude an app or a website.

When the device is offline, it keeps up to 512 MB of pictures and sends them later. If that fills up, the oldest go first. Turning off the module deletes pictures that were not sent yet.

## Look back

1. Open **Recall** and pick a device and a day.
2. Drag the timeline, or press play. Use the arrow keys to step and the space bar to play or pause.
3. With more than one monitor, choose one under **Display**.

- **Go to a time** jumps to an exact moment.
- **Select text** lets you copy text from the picture.
- **Bookmarks** saves moments and searches. They stay in this browser only.
- **Copy link** copies a link to the moment. The other person needs an account that can open Recall.
- Below the player you see the day's apps. Choose one to jump there.

## Search

Type in **Search text on screen**. You can narrow results by time, app and window title, and sort by best match or newest.

Search finds text only from Windows devices, and only from pictures taken while **Make text in screens searchable** was on.

## Who looked

The [audit log](Security#audit-log) records when someone replays a device or searches. It includes the words they searched for.

## Where pictures are stored

The server saves pictures in the folder set by `SCREEN_HISTORY_DIR`. The rest, such as times, app names and searchable text, is in the database.

Both Compose files already put this folder in a volume. If you use your own setup, do the same. A folder inside the container is emptied each time you update, and the pictures are gone.

## How long pictures are kept

Pictures are kept for 30 days. Change this with `SCREEN_HISTORY_RETENTION_DAYS` on the server. `0` keeps them forever. See [Configuration](Configuration#how-long-to-keep-data).

The retention times in the dashboard are for other data and do not change Recall.

## Delete pictures

There is no button that clears only Recall. You can:

- set `SCREEN_HISTORY_RETENTION_DAYS` lower and restart the server. Older pictures go at the next clean-up, within an hour by default.
- delete the device under its **Settings > General**. This deletes all its history, not only Recall.

## Encrypt pictures

You can encrypt the saved pictures with a key file. This helps if someone gets a copy of the picture folder but not the key. It does not cover the text, app names and window titles in the database, so encrypt the server's disk too.

**You can't turn this off again.** Lose the key and the pictures are gone. Make a [backup](Deployment#back-up-devices-only) first.

1. On the server, make a folder for the key, outside the picture folder. The server runs as user 10001 and must own it.

   ```bash
   sudo install -d -m 700 -o 10001 -g 10001 /srv/vantyr-recall-key
   ```

2. In the folder with your Compose file, create the key.

   ```bash
   docker compose run --rm --no-deps -v /srv/vantyr-recall-key:/recall-key \
     server recall-keygen /recall-key/keyring.json
   ```

3. Add this to `compose.override.yaml` next to your Compose file. Create the file if you don't have one.

   ```yaml
   services:
     server:
       environment:
         SCREEN_HISTORY_KEYRING_FILE: /recall-key/keyring.json
       volumes:
         - /srv/vantyr-recall-key:/recall-key:ro
   ```

4. Stop the server and check the pictures you already have. This changes nothing.

   ```bash
   docker compose stop server
   docker compose run --rm --no-deps server recall-encrypt --dry-run
   ```

5. Encrypt them, then start the server.

   ```bash
   docker compose run --rm --no-deps server recall-encrypt --apply
   docker compose up -d
   ```

6. Open **Recall** and check that old and new pictures load.
7. Copy `keyring.json` somewhere safe, away from the server.

If the server later says the key is missing, put the original file back. Never make a new one.

To change the key, see [Recall storage and recovery](https://github.com/gladsonsam/Vantyr/blob/main/server/docs/recall-security.md#key-rotation).

## Back up

A database backup has no pictures in it. Save the database, the picture folder and the key file from the same moment. [Deployment](Deployment#back-up-devices-only) has the steps. In the home setup, also copy `/srv/vantyr-recall-key` and `compose.override.yaml`, because those steps don't include them.
