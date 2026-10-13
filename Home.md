# Sentinel Ops Installer

An installation and update system for the Sentinel Ops stack: self-hosted
**Supabase**, **Logflare**, and the **Sentinel Ops React frontend**, all running
under Docker.

A shell installer for Linux servers. A clean supported server plus a deployment
key becomes a working Sentinel Ops
installation with one command, and every subsequent release ships with
`sentinel-ops update app`.

## Start here

| I want to... | Go to |
|---|---|
| Install Sentinel Ops on a new server | [Installation](Installation) |
| See every command and option | [Commands](Commands) |
| Ship a new application release, or turn on automatic updates | [Updating](Updating) |
| Update the `sentinel-ops` tool itself | [Updating the installer](Updating#updating-the-installer-itself) |
| Back up, restore, or set up offsite copies | [Backups](Backups) |
| Put the stack behind a domain and TLS | [Reverse proxy and domains](Reverse-Proxy-and-Domains) |
| Turn on Microsoft sign-in | [Azure AD sign-in](Azure-AD-Sign-In) |
| Lock down sign-up, passwords, CAPTCHA, rate limits | [Auth hardening](Auth-Hardening) |
| Change configuration, repair `.env`, uninstall | [Operations](Operations) |
| Fix something that is broken | [Troubleshooting](Troubleshooting) |
| Understand how it is laid out and why | [Architecture](Architecture), [Design decisions](Design-Decisions) |
| Work on the installer | [Development](Development) |

## Quick start

Before you begin you need an **SSH deploy key** for the private Sentinel Ops
application repository, and DNS for your two hostnames already pointing at this
server. See [Before you install](Installation#before-you-install).

Clone the installer and run it from a directory containing your `deploy_key`:

```bash
git clone https://github.com/BrainStation-23/SentinelOps-installer.git
cd SentinelOps-installer
cp /path/to/deploy_key ./deploy_key      # private SSH key for the app repo
chmod 600 ./deploy_key
chmod +x install.sh                      # git doesn't always preserve this bit - see below
sudo ./install.sh
```

`install.sh` is committed as executable, but some ways of getting the code
onto the server strip that bit anyway (a GitHub "Download ZIP", an `scp`/`rsync`
without `-p`, a corporate file-transfer tool) — `chmod +x` is a no-op if it's
already set, so it's safe to run unconditionally. If you forget it,
`./install.sh` fails with `Permission denied`; either run `chmod +x install.sh`
and retry, or run it via the interpreter instead: `sudo bash install.sh`.

After installation the `sentinel-ops` command is on `PATH`:

```bash
sentinel-ops                 # guided menu
sentinel-ops status          # what is actually running
sentinel-ops credentials     # generated Supabase credentials
```

### Non-interactive (CI, image bakes)

```bash
sudo ./install.sh --yes
```

`--yes` accepts every default. The endpoint defaults are this host's own
**LAN IP address** (detected automatically), and the frontend and Supabase API
are opened to the local network only — so a non-interactive run is reachable
from another device on the same network with no further configuration, but
not from the internet. To serve it under a real domain instead, install first
and then run `sentinel-ops domain set <hostname>` — no reinstall needed.

## About this wiki

The repository's `README.md` and `docs/` are the source of truth. These pages
are built from them (last from commit
[`0d0dde7`](https://github.com/BrainStation-23/SentinelOps-installer/commit/0d0dde7a44a17eb126dbb58ca63a203d9bead559))
and reorganised by task. If a page and the repository disagree, the
repository wins.
