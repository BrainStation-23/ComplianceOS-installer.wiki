# For infrastructure and network admins

You've been sent this page because someone is setting up **Sentinel Ops**, a
self-hosted application that runs in Docker on one Linux server. They need a
server, and network access to and from it. Do the sections that apply. Each ends
with what to send back.

## The server

| | Requirement |
|---|---|
| OS | Ubuntu 22.04 or 24.04 (preferred), Debian, RHEL, Rocky, AlmaLinux, CentOS or Fedora |
| CPU | 4 cores or more. Postgres is sized from what it finds. |
| RAM | 4 GB minimum; 16 GB for a production fleet of agents |
| Disk | 20 GB minimum, plus room for uploaded files (App Catalog installers can be up to 4 GiB each) and local backups. 100 GB+ is comfortable for production. SSD preferred. |
| Access | SSH with `sudo` (or root) for the deployer |
| Docker | optional: the installer installs it if missing |
| Other ports in use | none of 3000, 5432, 6543, 8000, 41820 (and 9443 for Windows MDM) |

The installer enables `ufw` on Ubuntu/Debian if it is inactive (asking first; SSH
is allowed before anything is denied). On `firewalld` hosts it changes nothing on
its own.

**Send back:** the server's address, SSH access for the deployer, and its
**outgoing** public IP address (the Cloudflare admin may need it).

## Inbound

From the internet (or from wherever users and devices connect):

| Port | To | Needed for |
|---|---|---|
| TCP 443 | the reverse proxy | the app, its API, and Windows MDM enrollment |
| TCP 80 | the reverse proxy | redirect to HTTPS; ACME certificate checks (HTTP-01) |
| TCP 9443 | **the Sentinel Ops server** (not the proxy, if they are different machines) | Windows MDM check-ins only |
| TCP 22 | the server, from your admin network only | administration |

Nothing else should be reachable from the internet. In particular Supabase's
port **8000** must only be reachable through the proxy.

For **9443**, set this up the same way 443 reaches the network today: the cloud
security group, or a port forward on the router or firewall. If the reverse proxy
is a separate machine that holds the public address, it passes 9443 through with
a TCP stream rule (see [For reverse proxy admins](For-Reverse-Proxy-Admins#the-mdm-hostname)).
It must not be decrypted on the way: the PC's certificate has to reach the
server.

If two Sentinel Ops installations (e.g. staging and production) share one public
address, each needs its **own** MDM port (e.g. 9443 and 9444), forwarded to its
own server.

**Send back:** confirmation, and the MDM port if it isn't 9443.

## Outbound

The server needs to reach, over the internet or a proxy:

| Destination | Port | Why | When |
|---|---|---|---|
| `github.com` | 22 (SSH) | the application's code, with its deploy key | install, every update |
| `github.com`, `codeload.github.com`, `raw.githubusercontent.com` | 443 | the installer itself, Supabase's deployment files, restic | install, installer updates |
| `supabase.link` | 443 | Supabase's setup script | install |
| `get.docker.com`, `download.docker.com` | 443 | Docker, if not installed | install |
| Docker Hub: `registry-1.docker.io`, `auth.docker.io`, `production.cloudflare.docker.com` | 443 | container images | install, every update |
| Your OS package mirrors | 80/443 | prerequisites (`curl`, `git`, `jq`, …) | install |
| `api.pwnedpasswords.com` | 443 | breached-password check | if enabled |
| `challenges.cloudflare.com` | 443 | CAPTCHA verification | if enabled |
| `login.microsoftonline.com`, `graph.microsoft.com` | 443 | Microsoft sign-in | if enabled |
| `api.cloudflare.com`, `acme-v02.api.letsencrypt.org` | 443 | Windows MDM certificate (Cloudflare method) | if enabled |
| Your backup storage (e.g. `s3.<region>.amazonaws.com`) | 443 (or SFTP 22) | offsite backups | if enabled |

A working DNS resolver is required: image builds fail with confusing errors when
Docker Hub doesn't resolve.

If outbound traffic goes through an HTTP proxy, configure it for Docker (the
daemon) and the system before the install, and tell the deployer.

**Send back:** confirmation that outbound access is open, and any proxy settings.

## Office networks

If the office network restricts **outgoing** ports, allow TCP 9443 to the MDM
hostname, or Windows PCs in the office can't check in. Guest or hotel networks
that allow only 80 and 443 out block check-ins too; PCs catch up on a normal
network.

## Later

- Moving the server or changing its outgoing IP: tell the deployer and the
  Cloudflare admin (the MDM API token may be limited to that IP).
- Backups take space on this disk; the deployer may ask for more.
