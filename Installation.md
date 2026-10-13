> Source: [`README.md`](https://github.com/BrainStation-23/SentinelOps-installer/blob/main/README.md) in the repository. Change it there first, then update this page to match.

Everything needed to go from a clean server to a running stack.

## Before you install

**Server:** Ubuntu 22.04/24.04, Debian, or RHEL/CentOS/Fedora. At least **4 GB
RAM** — the Supabase stack runs a dozen containers — and 20 GB of disk. Root or
sudo.

**Deploy key.** The application repository is private. Register an SSH deploy key
on it and put the **private** key (not the `.pub`) where the installer looks:

```
./deploy_key                        next to the installer, or the directory you run it from
/opt/sentinel-ops/deploy_key
/opt/sentinel-ops/config/deploy_key
```

```bash
chmod 600 deploy_key
```

Place it **before** running — it is needed partway through, after Supabase comes
up.

**DNS.** Only needed if you are serving this under a domain rather than on
localhost. Point both hostnames at this server before installing, so your
reverse proxy can obtain certificates:

```bash
dig +short app.your-domain.tld
dig +short supabase.your-domain.tld
```

**Firewall.** Nothing in this stack should be reachable from the public
internet except through your reverse proxy. Stock Ubuntu/Debian images ship
`ufw` installed but **inactive** — a fresh host is wide open until something
turns it on — so `sentinel-ops install` checks for this and, with your
confirmation, enables it itself: it allows the SSH port(s) actually configured
in `sshd_config` first (so it can never lock out the session doing the
install), then Supabase's gateway port and the frontend port (both scoped to
private/LAN address ranges — `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` —
not the world), then sets `default deny incoming` and enables `ufw`. Decline
the prompt and configure it yourself if you'd rather:

```bash
sudo ufw default deny incoming
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

> Supabase's compose file publishes Kong on `0.0.0.0:8000`. The `default deny
> incoming` rule above is what keeps it off the internet — do not skip it.
> On `firewalld` hosts the installer does not enable anything automatically:
> firewalld ships active by default on the distributions that use it, so an
> inactive one there is assumed to be a deliberate choice.

**Reverse proxy.** The installer does not install one. Point yours at the
upstreams it prints — see [Reverse proxy and domains](Reverse-Proxy-and-Domains).

**LAN access is on by default.** A fresh install binds the frontend to every
interface (Supabase's gateway already does — upstream's own default) and opens
both ports to private/LAN address ranges only, so it's reachable from other
devices on the same network with zero configuration. There is no TLS on either
port this way. `sentinel-ops network disable` reverts the frontend to
loopback-only at any time; `sentinel-ops network status` shows which mode is
active. Ready for a real domain instead? `sentinel-ops domain set <hostname>`
switches over with a config change and a restart — no reinstall.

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

## Without cloning first

`install.sh` can fetch the rest of the installer itself. Run it from the
directory that holds your `deploy_key`:

```bash
curl -fsSL https://raw.githubusercontent.com/BrainStation-23/SentinelOps-installer/main/install.sh | sudo bash
```

It downloads the `main` branch into a temporary directory and starts the
guided install, with your terminal reattached so the prompts still work. To
install another branch, pass the variable after `sudo` so it survives it:

```bash
curl -fsSL https://raw.githubusercontent.com/BrainStation-23/SentinelOps-installer/main/install.sh | sudo SENTINEL_OPS_INSTALLER_BRANCH=my-branch bash
```

## Installing from a branch

To install from a branch instead of `main`, clone it directly:

```bash
git clone --branch my-branch https://github.com/BrainStation-23/SentinelOps-installer.git
cd SentinelOps-installer
sudo ./install.sh
```

## Supported systems

| Family | Distributions |
|---|---|
| Debian | Debian, Ubuntu (and derivatives via `ID_LIKE`) |
| RHEL | RHEL, CentOS, Fedora, Rocky, AlmaLinux |

The installer refuses to run on a non-Linux kernel. Prerequisites — `curl`,
`git`, `openssl`, `jq`, `ssh` — are verified and installed when missing.

Docker is checked at three levels, because `docker --version` succeeding proves
nothing: the **binary** exists, the **daemon** answers, and a **container
actually runs**.

## After installing

- `sentinel-ops status` shows what is running and the URLs it is served on.
- `sentinel-ops credentials` shows the generated Supabase credentials (masked;
  add `--show` to reveal).
- Serving under a real domain: [Reverse proxy and domains](Reverse-Proxy-and-Domains).
- Recommended next: [schedule backups](Backups#scheduling), and decide whether
  you want [automatic application updates](Updating#automatic-application-updates).
