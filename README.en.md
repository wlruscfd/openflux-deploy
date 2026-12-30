# OpenFlux Deploy

[Русский](README.md) | **English**

One-command VPS installers for [openflux-server](https://github.com/wlruscfd/openflux-server) (`controlplane`, optional SvelteKit/Bun web dashboard, and the first managed `openflux-nodeagent` exit node) on Linux.

In the OpenFlux workspace, this repository handles server-side installation and removal. The Android client lives in [openflux-app](https://github.com/wlruscfd/openflux-app), and the signed JS transport catalog in [openflux-transports](https://github.com/wlruscfd/openflux-transports).

## Quick start

Run as `root` on the target VPS:

```bash
# Interactive setup (or redeploy in place over an existing install)
curl -fsSL https://raw.githubusercontent.com/wlruscfd/openflux-deploy/main/install.sh -o install.sh && sudo bash install.sh

# No-questions setup on a fresh VPS (set OPENFLUX_LANG=en for English messages)
curl -fsSL https://raw.githubusercontent.com/wlruscfd/openflux-deploy/main/easy-install.sh | sudo bash

# Full uninstall (saves a DB + env backup under /root/openflux-uninstall-* first)
curl -fsSL https://raw.githubusercontent.com/wlruscfd/openflux-deploy/main/uninstall.sh | sudo bash
```

Re-running `install.sh` on an existing server preserves PostgreSQL data, `CONTROLPLANE_TOKEN_PEPPER`, and issued keys, saving a pre-upgrade dump under `/opt/openflux/backups/`.

## What is installed and verification

- The `openflux` system user, sources and binaries in `/opt/openflux/` (`/opt/openflux/bin/controlplane` and `/opt/openflux/bin/universal-bypass-tool`), and `/etc/openflux/*.env` (`chmod 600`).
- Local PostgreSQL role/database plus systemd units `openflux-controlplane`, optional `openflux-web`, and `openflux-nodeagent`.
- In `domain` and `ip` TLS modes, Nginx + TLS (Let's Encrypt via certbot or self-signed fallback); in `http` mode, plain HTTP without Nginx.
- Syntax check and VPS service inspection:

```bash
bash -n install.sh easy-install.sh uninstall.sh
systemctl status openflux-controlplane openflux-web openflux-nodeagent
journalctl -u openflux-nodeagent -f
```

## Layout

| File | Purpose |
| --- | --- |
| `install.sh` | Main installer (interactive prompts or env vars; also driven over SSH by `openflux-app`'s Deploy tab) |
| `easy-install.sh` | Unattended wrapper for a fresh VPS (picks free ports, adds a 2 GB swap file if RAM is low) |
| `uninstall.sh` | Removes OpenFlux services, DB, Nginx/certbot config, and node iptables rules (`CONFIRM=yes`, `NO_BACKUP=y`, `REMOVE_GO=y`) |
| `docs/install.md`, `docs/install.ru.md` | Full env-var reference, non-interactive examples, paths, IP certificates, and troubleshooting |
| `README.md`, `README.en.md` | Short overview in Russian and English |

## Further reading and limitations

- See [the deploy guide](docs/install.md) for all environment variables, redeploy behavior, and captcha troubleshooting.
- Supports `root` on Debian/Ubuntu and AlmaLinux/RHEL-family Linux only; `easy-install.sh` requires at least `2500 MB` free disk space on `/opt`.
- Short-lived Let's Encrypt IP certificates are less reliable than domain certificates (with self-signed fallback). Plain `http` mode sends the admin token unencrypted.

## License

GNU General Public License v3.0 or later. See [LICENSE](LICENSE), [COPYRIGHT](COPYRIGHT), and [NOTICE](NOTICE).
