# Deploy guide

[Back to README](../README.en.md) · Russian version: [install.ru.md](install.ru.md)

## Interactive install

Run `install.sh` directly on the target VPS as root:

```bash
curl -fsSL https://raw.githubusercontent.com/wlruscfd/openflux-deploy/main/install.sh | sudo bash
```

The script asks for:

- Which `openflux-server` repo/branch to deploy (defaults to the `wlruscfd` one, override for your fork).
- Which TLS mode to use: `domain`, `ip` or `http`.
  - `domain` uses standard Let's Encrypt through certbot's Nginx plugin; you need a domain already pointing at the server's IP and an email for the Let's Encrypt account.
  - `ip` needs no domain; it tries Let's Encrypt's short-lived IP-address certificate and falls back to a self-signed certificate with a warning, so the panel remains reachable over HTTPS.
  - `http` serves the admin API in plain HTTP on the controlplane port without Nginx/TLS; only use it when managing everything from the app and accepting that the admin token travels unencrypted.
- The admin token, or press Enter to generate one. Save it: it is stored hashed and cannot be recovered from the server afterwards. The panel is at `https://<your-domain-or-ip>/admin/` in TLS modes.
- The HTTPS port (default `443`) in `domain`/`ip` modes; change it only if another service already owns 443.
- Whether to reserve port 80 for another service (default no). Say yes only if something else needs port 80; this skips Let's Encrypt entirely and uses a self-signed certificate on the HTTPS port.
- Whether to install the full SvelteKit web panel (requires Bun; default yes). It serves `/admin/` behind Nginx next to controlplane's `/v1/*`. Say no to use the embedded panel inside the controlplane binary. If Bun cannot be installed or the build fails, the script degrades to the embedded panel and says so.
- The PostgreSQL password for the `openflux` role, or Enter to generate one.
- Whether to register a first exit node (default yes), then its name, maximum key count and whether to also run it on this server.

The script checks that the services are actually running before finishing and prints the panel address, admin token and node token. If you run the node on this server, its outbound-ports-per-key setting defaults to 96 and is controlled by `NODE_PORT_RANGE_SIZE`; lower it to fit more keys on one node, raise it if one key needs more simultaneous connections. The answer is remembered across redeploys in the node environment file.

## Non-interactive use

Every prompt is skipped when its variable is already present in the environment. The script uses these names: `REPO_URL`, `GIT_REF`, `TLS_MODE`, `DOMAIN`, `LE_EMAIL`, `SERVER_IP`, `HTTPS_PORT`, `RESERVE_PORT_80`, `ADMIN_TOKEN`, `DB_PASSWORD`, `REGISTER_NODE`, `NODE_NAME`, `NODE_MAX_KEYS`, `RUN_NODE_HERE`, `WEB_PANEL`. `CONTROLPLANE_PORT` and `NODE_PORT_RANGE_SIZE` are also read from the existing installation. `RESERVE_PORT_80` defaults to `n` and applies to `domain`/`ip` modes only: set it to `y` to skip Let's Encrypt entirely and keep port 80 free.

```bash
REPO_URL=https://github.com/wlruscfd/openflux-server.git GIT_REF=main \
TLS_MODE=domain DOMAIN=panel.example.com LE_EMAIL=you@example.com \
ADMIN_TOKEN="$(openssl rand -hex 32)" DB_PASSWORD="$(openssl rand -hex 24)" \
REGISTER_NODE=y NODE_NAME=node-1 NODE_MAX_KEYS=500 WEB_PANEL=y \
bash install.sh
```

This is the path used by the [openflux-app](https://github.com/wlruscfd/openflux-app) Android app's Deploy tab over SSH, so there is no prompt there. Non-interactive callers that do not set `WEB_PANEL` get the embedded panel when stdin is not interactive.

`easy-install.sh` is the no-questions wrapper for a fresh VPS. It detects the server IP, picks free ports, creates swap when memory is short, generates tokens and calls `install.sh`. It accepts the same overrides, including `OPENFLUX_LANG=en` for English messages. Its log is `/var/log/openflux-install.log` (mode `600`).

## Redeploys and backups

Re-running `install.sh` on a server it already set up (to deploy a newer `openflux-server` branch/tag, or from the app's Deploy button) keeps the existing database, admin token and token pepper; issued keys, nodes and ingest tokens keep working. The script remembers the chosen `CONTROLPLANE_PORT` and `NODE_PORT_RANGE_SIZE` from the saved environment files.

Before touching anything on an existing install, it dumps the database to `/opt/openflux/backups/<timestamp>/openflux.sql` and copies the environment files there. A first-time install has nothing to preserve or back up yet.

## What it sets up

- The `openflux` system user, `/opt/openflux/{bin,server,web}` and `/etc/openflux/controlplane.env` (mode `600`, holding the database URL, token pepper and admin token).
- A local PostgreSQL role and database.
- `openflux-controlplane.service` (systemd unit embedded in `install.sh`), enabled and started.
- With the web panel: Bun in `/opt/openflux/bun`, the built SvelteKit app in `/opt/openflux/web`, and `openflux-web.service` (`bun server.js` on `127.0.0.1:3000`, with `CONTROLPLANE_UPSTREAM` pointing at controlplane).
- Nginx in `domain`/`ip` modes: `/admin/` goes to the web panel (or the embedded panel when Bun was skipped), `/v1/` and `/healthz` go to controlplane on `127.0.0.1:8080` (overridable with `CONTROLPLANE_PORT` if another service holds 8080; a redeploy remembers the last port), all over TLS per the chosen mode. In `http` mode without a web panel, controlplane answers directly.
- With a first exit node on this server: `/etc/openflux/nodeagent.env` (mode `600`), the node binaries, `openflux-guard.sh`, and `openflux-nodeagent.service` with a memory limit of 70% of RAM.
- Iptables rules for the node's raw-socket traffic when the node runs here.

## Uninstall details

`uninstall.sh` removes the `openflux-web`, `openflux-nodeagent` and `openflux-controlplane` systemd units, `/opt/openflux`, `/etc/openflux`, the `openflux` PostgreSQL database and role, the Nginx configuration and the Let's Encrypt certificate, the `openflux` system user, the node's iptables rules, and Go in `/usr/local/go` only when `REMOVE_GO=y`. Before deleting anything it saves a database dump and the environment files to `/root/openflux-uninstall-<timestamp>/` unless `NO_BACKUP=y`. You must type `DELETE` (or set `CONFIRM=yes`).

PostgreSQL, Nginx, snapd, git and other system packages are left alone because other services may rely on them.

## Troubleshooting: the key connects but no traffic comes back

The exit node reports what its transport is doing in the journal; `--debug` is not needed:

```bash
journalctl -u openflux-nodeagent -f
```

- `worker started` / `transport connected` - the node reached the provider's document; if traffic is still one-way, check the exit side (firewall, `iptables`, provider blocking raw packets).
- `the provider asked for a captcha; waiting for a cookie jar` - the node's IP is being challenged. Push cookies from the app (profile editor - "Send cookies"), then look for `applying the uploaded cookie jar`. If the captcha line keeps returning, the provider is rejecting the jar for this server's IP; try another VPS/IP or another transport (`mailru`, `mts`).
- `attempt N failed (...)` - the reason code and cause of each failed attempt (once a minute per reason).
- A line a minute shows how many keys run and which are not connected to their provider yet.

## IP-certificate path

Let's Encrypt's short-lived certificates for bare IP addresses are newer and less tested than the domain path. They need a recent certbot (`--ip-address` needs 5.3+, webroot support 5.4+), while the certbot package in Debian/Ubuntu apt or AlmaLinux EPEL is normally much older, so `install.sh` installs certbot through snap specifically to get a current one. If issuance still fails, the script falls back to a self-signed certificate instead of leaving the install half-finished. A domain pointed at the server remains the better-tested route.
