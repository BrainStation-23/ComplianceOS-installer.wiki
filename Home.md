# Sentinel Ops Installer Playbook

The `sentinel-ops` installer turns a clean Linux server and a deploy key into a
running Sentinel Ops installation with one command: self-hosted **Supabase**,
**Logflare** and the **Sentinel Ops frontend**, all in Docker. After that, the
same command runs the installation: updates, backups, restores, rollbacks,
hardening and disk hygiene.

This wiki is the installer's only documentation. Each page is a runbook: what
it is for, the commands to run, how to check they worked, and what to do when
they didn't.

## What do you need to do?

### Set up a new server

1. [Before you install](Before-You-Install): server, deploy key, DNS, firewall
2. [Install](Install)
3. [Go live on a domain](Go-Live-on-a-Domain): TLS and a reverse proxy (Zoraxy, nginx, Caddy, Traefik)
4. [Set up offsite backups](Offsite-Backups)
5. Optional: [Windows MDM](Windows-MDM), [Azure AD sign-in](Azure-AD-Sign-In), [Auth hardening](Auth-Hardening)

### Run it day to day

| Task | Runbook |
|---|---|
| Check that everything is healthy | [Routine checks](Routine-Checks) |
| Ship a new application release | [Deploy a release](Deploy-a-Release) |
| Deploy a different branch (e.g. `dev`) | [Deploy a release](Deploy-a-Release#deploy-a-different-branch) |
| Let releases deploy themselves | [Automatic updates](Automatic-Updates) |
| Undo a bad release | [Roll back](Roll-Back) |
| Update Supabase | [Update Supabase](Update-Supabase) |
| Update the `sentinel-ops` tool itself | [Update the installer](Update-the-Installer) |
| Take a backup, or restore one | [Backup and restore](Backup-and-Restore) |
| Keep copies on another disk and offsite | [Offsite backups](Offsite-Backups) |
| Free disk space, or find out what is using it | [Disk space](Disk-Space) |
| Change a URL, port, limit or other setting | [Change configuration](Change-Configuration) |
| Stop the stack, or wipe it and reinstall | [Stop, tear down, reinstall](Stop-Teardown-Reinstall) |

### Something is wrong

| Situation | Go to |
|---|---|
| Anything: start here | [Troubleshooting](Troubleshooting) |
| The server is gone and you need it back | [Rebuild on a new server](Rebuild-on-a-New-Server) |
| `supabase/.env` or the stack's wiring looks off | [Repair](Repair) |

### Look something up

- [Command reference](Command-Reference): every command and option
- [Configuration reference](Configuration-Reference): every setting in `config/installer.env`
- [Architecture](Architecture): what runs where, the files on the server, how a deployment works
- [Design decisions](Design-Decisions): why the installer works the way it does
- [Contributing](Contributing): working on the installer, and editing this wiki

## Conventions in this wiki

- Commands are run on the server as root or with `sudo`.
- The installation directory is `/opt/sentinel-ops` (change it with `--dir`).
  Relative paths such as `config/installer.env` are relative to it.
- `app.example.com`, `supabase.example.com` and `mdm.example.com` stand for
  your own hostnames.
- The application repository is private. Its own documentation covers the
  application side (enrolling devices, profiles, in-app backups).
