# Command reference

```
sentinel-ops [options] <command> [arguments]
```

With no command, a guided menu is shown. `sentinel-ops --help` prints this list
on the server. Most commands need root.

## Options

| Option | Effect |
|---|---|
| `-d`, `--dir <path>` | Installation directory (default `/opt/sentinel-ops`; also `SENTINEL_OPS_DIR`) |
| `-y`, `--yes` | Non-interactive: accept every default |
| `--show` | Reveal secrets in `credentials` |
| `--force` | Re-run install phases that already completed |
| `--debug` | Verbose logging |
| `-h`, `--help` | Help |

## Install and update

| Command | Does | Runbook |
|---|---|---|
| `install` | First installation; resumes a failed one | [Install](Install) |
| `update [app]` | Deploy the latest commit of the configured branch | [Deploy a release](Deploy-a-Release) |
| `update supabase` | Update Supabase only (mandatory backup first) | [Update Supabase](Update-Supabase) |
| `update all` | Supabase, then the application | [Update Supabase](Update-Supabase) |
| `rollback` | Previous image and commit; migrations stay | [Roll back](Roll-Back) |
| `branch [status\|set <name>]` | Choose the application branch | [Deploy a release](Deploy-a-Release#deploy-a-different-branch) |
| `auto-update [status\|enable\|disable\|run-now]` | Deploy new commits on a timer | [Automatic updates](Automatic-Updates) |
| `self-update [check\|from <path>]` | Update the installer itself (also `update installer`) | [Update the installer](Update-the-Installer) |
| `version` | Print the installer version | |

## Inspect

| Command | Does | Runbook |
|---|---|---|
| `status` | Health and version of everything | [Routine checks](Routine-Checks) |
| `credentials [--show]` | Generated credentials, masked unless `--show` | [Routine checks](Routine-Checks#credentials) |
| `logs [app\|supabase\|logflare\|installer] [lines]` | Follow a component's logs (default `app`, 100 lines) | [Routine checks](Routine-Checks#reading-logs) |
| `disk [usage]` | Where the disk goes; offers what can be reclaimed | [Disk space](Disk-Space) |

## Backups

| Command | Does | Runbook |
|---|---|---|
| `backup create [--scope=full\|db] [--label <text>]` | Take a backup now (default full) | [Backup and restore](Backup-and-Restore) |
| `backup list` | Backups on disk: size, scope, reason | |
| `backup verify [backup]` | Check a backup's checksums (default latest) | |
| `backup size [n]` | Largest tables per database, and which ones backups take | |
| `restore [backup] [--scope=db\|full] [--from=local\|secondary\|offsite] [--snapshot=<id>]` | Restore (default: latest local, database only) | [Backup and restore](Backup-and-Restore#restore) |
| `remote [status]` | Both replication roles | [Offsite backups](Offsite-Backups) |
| `remote <secondary\|offsite> [status\|configure\|check\|forget]` | Configure a role, `restic check` it, apply its retention | |
| `schedule [status\|enable\|disable\|run-now]` | The scheduled backup cycle | [Offsite backups](Offsite-Backups#schedule-it) |

## Disk

| Command | Does | Runbook |
|---|---|---|
| `cleanup [--dry-run]` | Backups past retention, old installer logs, superseded images, stale build cache | [Disk space](Disk-Space) |
| `disk prune <backups\|logs\|images\|all>... [--dry-run]` | Reclaim only the named parts (`all` = `cleanup`) | [Disk space](Disk-Space#what-disk-shows) |

## Network and domain

| Command | Does | Runbook |
|---|---|---|
| `domain [status\|set <hostname>]` | Move to a domain; check uploads through the proxy | [Go live on a domain](Go-Live-on-a-Domain) |
| `network [status\|enable\|disable]` | Frontend on the LAN, or loopback only | [Go live on a domain](Go-Live-on-a-Domain#network-modes) |
| `mdm-proxy [status\|enable\|disable\|sync-cert]` | Windows MDM check-in port. `enable` takes `--port N` and either `--cert FILE --key FILE` or `--cloudflare --domain HOST [--email ADDR]` | [Windows MDM](Windows-MDM) |

## Features

| Command | Does | Runbook |
|---|---|---|
| `azure [status\|enable\|disable]` | Microsoft Entra ID sign-in | [Azure AD sign-in](Azure-AD-Sign-In) |
| `smtp [status\|enable\|disable\|autoconfirm on\|off]` | Outbound mail for sign-up, recovery and invites, or email autoconfirm without it | [Auth email (SMTP)](Auth-Email-SMTP) |
| `auth [status\|enable <feature>\|disable <feature>]` | `signup`, `password-policy`, `hibp`, `captcha`, `rate-limit` | [Auth hardening](Auth-Hardening) |
| `logflare [status\|enable\|disable]` | Analytics on or off; collected logs are kept | [Logflare analytics](Logflare-Analytics) |
| `logflare purge [--older-than DAYS]` | Delete collected logs | [Logflare analytics](Logflare-Analytics#delete-collected-logs) |
| `logflare retention [DAYS\|off]` | Daily deletion of old logs | [Logflare analytics](Logflare-Analytics#retention) |
| `logflare prune` | Apply retention now | |
| `logflare backend [local\|remote\|bigquery]` | Where logs are stored | [Logflare analytics](Logflare-Analytics#where-the-logs-are-stored) |

## Maintenance

| Command | Does | Runbook |
|---|---|---|
| `repair [check\|apply]` | Find and fix configuration drift | [Repair](Repair) |
| `nuke [--keep-backups\|--keep-config\|--keep-all]` | **Destroy** the installation, database included | [Stop, tear down, reinstall](Stop-Teardown-Reinstall) |

## Environment variables for one run

| Variable | Default | Effect |
|---|---|---|
| `SENTINEL_OPS_DIR` | `/opt/sentinel-ops` | Installation directory |
| `SENTINEL_OPS_INSTALLER_BRANCH` | `INSTALLER_BRANCH` | Branch for `install.sh` bootstrap and `self-update` |
| `SO_MIGRATION_LOCK_TIMEOUT` | `15s` | Lock wait per migration attempt |
| `SO_MIGRATION_LOCK_RETRIES` | `5` | Retries after a lock timeout or deadlock |
| `SO_MIGRATION_RETRY_DELAY` | `5` | Seconds before the first retry, doubled each time |
| `SO_MIGRATION_JOB_WAIT` | `120` | Seconds to let running pg_cron jobs finish before migrating |
| `BACKUP_PROGRESS_INTERVAL` | `30` | Seconds between backup progress lines in logs |
| `CLOUDFLARE_API_TOKEN` | | Token for `mdm-proxy enable --cloudflare`, unattended |

Example: `sudo SO_MIGRATION_LOCK_TIMEOUT=60s sentinel-ops update app`.
