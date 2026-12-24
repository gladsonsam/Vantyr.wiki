# Deployment

Vantyr runs in Docker: one server image that includes the dashboard, plus PostgreSQL. All settings are on [Configuration](Configuration).

## What you need

- A Linux machine with Docker and Docker Compose v2. The published image is for x86-64. On other processors, [build the image](#build-the-image-yourself).
- An HTTPS address with a certificate your devices trust. Agents only connect over HTTPS, so you can open the dashboard without it but you can't add devices.
- For home DNS: TCP and UDP port 53 free on the machine's LAN address.

## Pick a setup

| | Devices only | Devices plus DNS and web protection |
| --- | --- | --- |
| Folder | Repository root | `deploy/home` |
| Compose file | `docker-compose.yml` | `compose.yaml` |
| Monitoring, remote control, Recall, rules | Yes | Yes |
| [DNS](DNS), router connection, [web protection](Network) | No | Yes |
| Agents find the server by themselves | Yes | No, type the address |
| Dashboard listens on | Port 9000 on every address | Port 9000 on this machine only |
| Settings from `.env` | All of them | Only the ones named in `compose.yaml` |

Choose before you start. Each setup has its own database, and nothing moves data from one to the other.

## Start: devices only

1. Get the files and create your settings file.

   ```bash
   git clone https://github.com/gladsonsam/Vantyr.git
   cd Vantyr
   cp .env.example .env && chmod 600 .env
   ```

2. In `.env`, set `POSTGRES_PASSWORD` to the output of `openssl rand -hex 32`. Use only letters and numbers: characters such as `/` break the database address.
3. Run `docker compose up -d`.
4. Open `http://192.168.1.10:9000`, using your server's address, and create the first account. Do this right away: until then, anyone who can open the page can create it.
5. Set up [HTTPS](#https-with-a-reverse-proxy), then [add devices](Usage).

## Start: devices plus DNS and web protection

1. Get the files and create your settings file.

   ```bash
   git clone https://github.com/gladsonsam/Vantyr.git
   cd Vantyr/deploy/home
   cp env.example .env && chmod 600 .env
   ```

2. In `.env`, set `POSTGRES_PASSWORD` to the output of `openssl rand -hex 32`.
3. Set `DNS_LISTEN_ADDRESS` to this machine's own LAN address, not the router's. Give the machine a fixed address first.
4. Run `docker compose up -d`.
5. Open `http://127.0.0.1:9000` on the server and create the first account. From another computer, run `ssh -L 9000:127.0.0.1:9000 user@192.168.1.10` first, then open the same address there.
6. Set up [HTTPS](#https-with-a-reverse-proxy).
7. Connect your router under **Network > Router**, or set your router's DNS server to `DNS_LISTEN_ADDRESS` yourself. See [Network](Network).

Phones with web protection connect on TCP port 15354. If the server stops, DNS keeps answering with its last saved settings.

### Add more settings

This setup ignores any setting in `.env` that `compose.yaml` does not name. To use the others from [Configuration](Configuration), create `compose.override.yaml` next to `compose.yaml`:

```yaml
services:
  server:
    env_file: .env
```

Docker Compose reads this file by itself. Values set in `compose.yaml` still win.

## HTTPS with a reverse proxy

Vantyr has no HTTPS of its own. Put a proxy such as Caddy in front of it. This `Caddyfile` is enough when Caddy runs on the same machine:

```caddyfile
vantyr.example.com {
    respond /metrics 404
    reverse_proxy 127.0.0.1:9000
}
```

Caddy passes WebSockets and the `X-Forwarded-Proto` header without extra settings. With another proxy, turn both on. Devices need a certificate they trust, so if you use your own certificate authority, install it on each device.

Then set these in `.env` and run `docker compose up -d`:

| Setting | Value |
| --- | --- |
| `PUBLIC_BASE_URL` | `https://vantyr.example.com` |
| `ENFORCE_HTTPS` | `true`. Plain HTTP requests are then refused. |
| `TRUSTED_PROXY_CIDRS` | The proxy's address as Vantyr sees it, not your whole LAN. See below. |

What to put in `TRUSTED_PROXY_CIDRS`:

| Where the proxy runs | Value |
| --- | --- |
| Same machine, devices only setup | `127.0.0.1` |
| Same machine, home setup | The Docker gateway address. Run `docker network inspect vantyr-home_default -f '{{(index .IPAM.Config 0).Gateway}}'`. |
| Another machine | That machine's LAN address |

Limit who can reach port 9000 directly:

- **Devices only setup:** with the proxy on the same machine, set `LISTEN_ADDR=127.0.0.1:9000`. Otherwise, use your firewall.
- **Home setup:** port 9000 is already closed to other machines. If the proxy runs elsewhere, set `DASHBOARD_ADDRESS` in `.env` to this machine's LAN address and allow only the proxy in your firewall.

Agents connect to `wss://vantyr.example.com/ws/agent`.

## Let agents find the server

In the devices only setup, the server announces itself on your LAN (mDNS) so you don't have to type its address on each device.

1. Set `PUBLIC_BASE_URL`. Without it, or `VANTYR_MDNS_WSS_URL`, nothing is announced.
2. Allow UDP port 5353 through the server's firewall.
3. If the server announces the wrong network, set `VANTYR_MDNS_ADDRESSES` to its LAN address.

This does not work in the home setup, on Docker Desktop, or across guest or isolated Wi-Fi. Type the server address on the device instead. See [LAN discovery settings](Configuration#lan-discovery).

## Health and metrics

| Address | Answer |
| --- | --- |
| `/healthz` | `200` when the server is running. Docker uses this check. |
| `/readyz` | `200` when the database also answers, otherwise `503`. |
| `/metrics` | Prometheus metrics: requests, database connections, connected agents and viewers. |

These work without signing in and over plain HTTP, even with `ENFORCE_HTTPS=true`. The Caddy example hides `/metrics` from outside. Set `METRICS_ENABLED=false` to turn it off.

For logs, run `docker compose logs -f server`.

## What is stored where

Everything lives in Docker volumes, so it survives updates and `docker compose down`. `docker compose down -v` deletes it all.

| Data | Devices only | Home setup |
| --- | --- | --- |
| Database: accounts, devices, activity, rules, logs | `pgdata` | `database` |
| Recall pictures | `screen_history` | `screen-history` |
| Browser notification key | `notification_keys` | `web-keys` |
| Web protection certificates and keys | | `web-keys` |
| Key for saved router sign-ins | | `router-keys` |
| DNS server state and saved settings | | `dns-state` |
| Link between the server and DNS | | `dns-control` |

A database backup alone does not include Recall pictures or keys.

## Back up: devices only

`tools/secure_backup.py` makes an encrypted backup of the database, Recall pictures, the Recall key if you use one, `docker-compose.yml` and `.env`. It stops the server briefly and starts it again. You need Python 3.11 or newer and [age](https://github.com/FiloSottile/age).

1. On another computer, create a key pair. Keep `backup-identity.txt` safe and off the server: without it you can't open your backups.

   ```bash
   age-keygen -o backup-identity.txt
   age-keygen -y backup-identity.txt > backup-recipient.txt
   ```

2. Copy only `backup-recipient.txt` to the server, then run this from the repository root. Use a new folder for `--output`.

   ```bash
   python3 tools/secure_backup.py create --project-dir . \
     --output /srv/vantyr-backups --recipient-file backup-recipient.txt
   ```

3. Copy the new folder off the server, then check it where you keep the key:

   ```bash
   python3 tools/secure_backup.py verify \
     --backup BACKUP_FOLDER --identity backup-identity.txt
   ```

The script does not save the `notification_keys` volume or any override file. If you lose that volume, turn browser notifications on again in each browser.

### Restore

There is no restore command. On a fresh copy of the repository, put back `.env` from `config.tar.age`, and the Recall key if you had one. Then, from the repository root:

```bash
docker compose up -d --wait db
docker compose stop server
docker compose exec db sh -c 'dropdb --if-exists -U "$POSTGRES_USER" "$POSTGRES_DB" && createdb -U "$POSTGRES_USER" "$POSTGRES_DB"'
age -d -i backup-identity.txt BACKUP_FOLDER/database.dump.age |
  docker compose exec -T db sh -c 'pg_restore -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
age -d -i backup-identity.txt BACKUP_FOLDER/recall.tar.age |
  docker compose run --rm -T --no-deps --user root --entrypoint tar server -x -C /app
docker compose up -d
```

This replaces the current database. Try it on a spare machine before you need it.

## Back up: home setup

`secure_backup.py` does not work with this setup. Stop Vantyr and copy all its volumes together. DNS stops too, so pick a quiet moment. From `deploy/home`:

```bash
mkdir -m 700 backup
docker compose stop
for v in database dns-control dns-state screen-history router-keys web-keys; do
  docker run --rm --entrypoint tar -v vantyr-home_$v:/data:ro -v "$PWD/backup:/backup" \
    postgres:16-alpine -czf /backup/$v.tar.gz -C /data .
done
cp .env backup/
docker compose up -d
```

These files are not encrypted and contain passwords and keys. Store them somewhere private, off the server.

To restore, put `.env` and the `backup` folder back in `deploy/home`. The volumes must be empty.

```bash
docker compose create
for v in database dns-control dns-state screen-history router-keys web-keys; do
  docker run --rm --entrypoint tar -v vantyr-home_$v:/data -v "$PWD/backup:/backup:ro" \
    postgres:16-alpine -xzf /backup/$v.tar.gz -C /data
done
docker compose up -d
```

## Update

**Settings > System** shows your version and whether a newer one is out. Back up, then run this in the folder with your Compose file:

```bash
git pull
docker compose pull
docker compose up -d
```

The server updates the database by itself when it starts. Agents update separately. See [Usage](Usage).

### Stay on one version

Both setups follow `latest`. To stay on one version:

- **Home setup:** set `VANTYR_IMAGE=ghcr.io/gladsonsam/vantyr/server:v0.3.2` in `.env`.
- **Devices only setup:** add this to `compose.override.yaml` next to `docker-compose.yml`:

  ```yaml
  services:
    server:
      image: ghcr.io/gladsonsam/vantyr/server:v0.3.2
  ```

### Go back a version

Set the older version as above and run `docker compose up -d`. This only works if the newer version did not change the database. If it did, the old server refuses to start, and you need to restore the backup you made before updating.

## Build the image yourself

- **Devices only setup:** `docker compose up -d --build`
- **Home setup:** run `docker build -f server/Dockerfile -t my-vantyr .` in the repository root, set `VANTYR_IMAGE=my-vantyr` in `.env`, then run `docker compose up -d` in `deploy/home`.
