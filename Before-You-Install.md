# Before you install

Work through this list before running the installer. Each item is needed partway
through an install, and finding out then costs a re-run. Most of it comes from
other people: the [setup checklist](Setup-Checklist) covers the whole set of
requests, including optional features.

## Checklist

| | Item | From |
|---|---|---|
| ☐ | A supported Linux server with enough memory and disk, root or `sudo` on it ([below](#server)) | [Infrastructure admin](For-Infrastructure-and-Network-Admins#the-server) |
| ☐ | Outbound access to GitHub, Docker Hub and package mirrors | [Infrastructure admin](For-Infrastructure-and-Network-Admins#outbound) |
| ☐ | A deploy key, registered on the application repository ([below](#deploy-key)) | you create it; [Repository admin](For-Repository-Admins) registers it |
| ☐ | A decision on the firewall: let the installer enable `ufw`, or do it yourself ([below](#firewall)) | you, with the infrastructure admin |
| ☐ | If serving a domain: DNS for your hostnames pointing at the server ([below](#dns)) | [DNS admin](For-DNS-and-Cloudflare-Admins#dns-records) |
| ☐ | If serving a domain: reverse proxy rules and certificates | [Reverse proxy admin](For-Reverse-Proxy-Admins) |

You can install without the domain items and [go live on a domain](Go-Live-on-a-Domain)
later.

## Server

| | Minimum |
|---|---|
| OS | Ubuntu 22.04 / 24.04, Debian, RHEL, CentOS, Fedora, Rocky, AlmaLinux (and derivatives through `ID_LIKE`) |
| RAM | 4 GB. The Supabase stack runs a dozen containers. |
| Disk | 20 GB, plus room for backups and uploaded files. App Catalog installers can be up to 4 GiB each. |
| Access | Root or `sudo` |

The installer refuses a non-Linux kernel. It checks for `curl`, `git`,
`openssl`, `jq` and `ssh` and installs any that are missing. It checks Docker
three ways (the binary exists, the daemon answers, a container actually runs)
and offers to install Docker if it isn't usable.

Ports the stack always uses, so nothing else on the host may hold them:
`8000` (Supabase gateway), `5432` and `6543` (Postgres and its pooler), `3000`
(Supabase Studio). The frontend defaults to `41820`.

## Deploy key

The application repository is private. Create an SSH key pair on the server and
have a repository admin register the **public** half as a read-only deploy key:
[For repository admins](For-Repository-Admins) has the commands for both of you.
Then put the **private** key (not the `.pub`) in one of these places:

```
./deploy_key                    next to install.sh, or in the directory you run it from
/opt/sentinel-ops/deploy_key
/opt/sentinel-ops/config/deploy_key
```

```bash
chmod 600 deploy_key
```

A key that has been through Windows (emailed, pasted into Notepad) has CRLF
line endings. The installer fixes that for you.

Check the key works before you start:

```bash
GIT_SSH_COMMAND="ssh -i ./deploy_key -o IdentitiesOnly=yes" \
    git ls-remote git@github.com:BrainStation-23/sentinel-ops.git
```

## DNS

Skip this if you will start on the LAN and move to a domain later (you can, with
no reinstall: see [Go live on a domain](Go-Live-on-a-Domain)).

Otherwise point both hostnames at this server before installing, so your
reverse proxy can get certificates:

```bash
dig +short app.example.com
dig +short supabase.example.com
```

## Firewall

Nothing in this stack should be reachable from the internet except through your
reverse proxy. Supabase publishes its gateway on `0.0.0.0:8000`, and
`default deny incoming` is the only thing that keeps it off the internet.

Stock Ubuntu and Debian images ship `ufw` installed but **inactive**. When the
installer finds that, it offers to enable it, in this order:

1. allow the SSH port(s) actually configured in `sshd_config`, so it can't lock
   you out;
2. allow the Supabase gateway port and the frontend port, **from private address
   ranges only** (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`);
3. set `default deny incoming` and enable `ufw`.

Decline and do it yourself if you prefer:

```bash
sudo ufw default deny incoming
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

On `firewalld` hosts the installer enables nothing on its own: firewalld is on by
default on those distributions, so an inactive one is taken as a deliberate
choice.

Next: [Install](Install).
