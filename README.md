# OpenFlux deployer

**English** | [Русский](README.ru.md)

Shell scripts that install OpenFlux server on a fresh Debian/Ubuntu or AlmaLinux/RHEL-family VPS: the controlplane, PostgreSQL, Nginx, a TLS certificate and an optional first exit node. Run them as root on the target VPS. The Android app's **Deploy** tab runs `install.sh` over SSH the same way.

## Quick start

```bash
# install on a fresh VPS without questions
curl -fsSL https://raw.githubusercontent.com/wlruscfd/openflux-deploy/main/easy-install.sh | sudo bash

# redeploy or update in place (keeps database, token pepper and admin token)
curl -fsSL https://raw.githubusercontent.com/wlruscfd/openflux-deploy/main/install.sh | sudo bash

# remove everything this repository installed
curl -fsSL https://raw.githubusercontent.com/wlruscfd/openflux-deploy/main/uninstall.sh | sudo bash
```

`install.sh` asks a few questions; every question can be pre-answered through an environment variable. `easy-install.sh` wraps it with defaults and prints the panel address and admin token. `uninstall.sh` requires typing `DELETE` (or `CONFIRM=yes`) and saves a database dump unless `NO_BACKUP=y`.

## Where it fits

| Repository | Relation |
| --- | --- |
| [openflux-server](https://github.com/wlruscfd/openflux-server) | Installed on the VPS: `controlplane`, the web panel and the managed exit node |
| [openflux-app](https://github.com/wlruscfd/openflux-app) | Android client; its Deploy tab runs `install.sh` over SSH |
| [openflux-transports](https://github.com/wlruscfd/openflux-transports) | Signed transport packages downloaded by the app and node |

## What gets installed

- `openflux` system user, `/opt/openflux/{bin,server,web}` and `/etc/openflux` environment files with mode `600`.
- A local PostgreSQL role and database.
- `openflux-controlplane.service`; optional SvelteKit web panel in `openflux-web.service` (falls back to the embedded panel).
- Nginx and TLS in `domain`, `ip` or `http` mode; optional first exit node in `openflux-nodeagent.service`.

## Build and check

There is nothing to compile: these are Bash scripts for Linux. Check their syntax with:

```bash
bash -n install.sh easy-install.sh uninstall.sh
```

## Repository layout

| Path | Purpose |
| --- | --- |
| `install.sh` | Main installer and interactive/scripted redeploy |
| `easy-install.sh` | Unattended wrapper that detects defaults and calls `install.sh` |
| `uninstall.sh` | Removes services, files, database and certificate |
| `docs/install.md` | Full options, non-interactive variables, backups and troubleshooting |
| `README.md`, `README.ru.md` | Short overview in English and Russian |

## Documentation

Read [docs/install.md](docs/install.md) for interactive questions, every environment variable, redeploy backups and troubleshooting. Russian version: [docs/install.ru.md](docs/install.ru.md).

## Limitations

- Linux VPS only; run on the target machine as root, not over SSH from a workstation.
- TLS `ip` mode uses Let's Encrypt short-lived IP certificates when available and falls back to a self-signed certificate; `domain` mode is the better-tested path.
- Ports `443`/`80` (or the chosen `HTTPS_PORT`/`CONTROLPLANE_PORT`) must be reachable from the internet.
- Uninstall leaves system packages such as PostgreSQL, Nginx, snapd and git in place; Go in `/usr/local/go` is removed only with `REMOVE_GO=y`.

## License

GNU GPL v3.0 or later. See [LICENSE](LICENSE), [COPYRIGHT](COPYRIGHT) and [NOTICE](NOTICE).
