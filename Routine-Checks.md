# Routine checks

What to look at to know the installation is healthy, and how often.

## Every time you touch the server

```bash
sudo sentinel-ops status
```

`status` is the one view of everything. It shows, for each part, whether it is
running and healthy, and warns when something needs attention:

| Section | What it tells you |
|---|---|
| System | OS, Docker and Compose, free disk where Docker keeps its data (warns below 10%), reclaimable images, size of `backups/` and `logs/`, installer version |
| Supabase | Version, each service's health, migrations applied, the upload limit Storage advertises, `shared_buffers`/`work_mem` as Postgres reports them (a warning means Postgres hasn't restarted onto its [sizing](Database-Sizing)) |
| Logflare | Running or not (a warning, never a failure), where logs are kept, their size, retention |
| Sentinel Ops | Branch, commit and image deployed, auto-update's last result, frontend container and HTTP health |
| Backups | Latest local backup, retention, last replication for each [offsite role](Offsite-Backups), whether the schedule is on |
| URLs | Mode (loopback, LAN, domain), the public URLs and the two upstreams for the proxy |
| Azure AD | On or off, and the redirect URI to register |
| Auth email | SMTP server and from address, or the placeholder; whether autoconfirm is on |
| Auth hardening | Each feature, and whether HIBP and CAPTCHA can still reach their APIs |
| History | Installed, last update, last installer update, previous commit, latest backup |

## Weekly

| Check | Command | Look for |
|---|---|---|
| Overall health | `sudo sentinel-ops status` | Anything not green |
| Backups are being taken and replicated | `sudo sentinel-ops backup list` and `sudo sentinel-ops remote status` | A recent backup; recent replication times for `secondary` and `offsite` |
| The latest backup is intact | `sudo sentinel-ops backup verify` | Every checksum matches |
| Disk is not filling | `sudo sentinel-ops disk` | Use growing week on week; see [Disk space](Disk-Space) |
| Auto-update is not stuck | `sudo sentinel-ops auto-update status` | A `holding:` result; see [Automatic updates](Automatic-Updates#reading-auto-update-status) |
| Installer is current | `sudo sentinel-ops self-update check` | Changes waiting; see [Update the installer](Update-the-Installer) |

## Quarterly

- **Rehearse a restore.** Checksums and `restic check` prove a backup is intact,
  not that it restores. Restore one into a disposable install; see
  [Backup and restore](Backup-and-Restore#rehearse-a-restore).
- **Check the MDM proxy certificate** if you run one:
  `sudo sentinel-ops mdm-proxy status`.
- **Check the [expiry calendar](Setup-Checklist#5-things-that-expire)**: the
  Entra ID client secret, the Cloudflare token, storage credentials. Ask the
  owner for a replacement a month ahead.
- **Review credentials** access: `sudo sentinel-ops credentials` (masked) shows
  what exists. Rotate anything that left the team.

## Reading logs

```bash
sudo sentinel-ops logs app              # the frontend container
sudo sentinel-ops logs supabase         # the Supabase stack
sudo sentinel-ops logs logflare         # analytics
sudo sentinel-ops logs installer        # the installer's own latest log file
sudo sentinel-ops logs app 500          # more lines (default 100)
```

Container logs follow (`-f`); press Ctrl+C to stop.

Installer logs are files under `logs/`, one per run, kept for
`LOG_RETENTION_DAYS` (30). Timers log to the journal too:

```bash
journalctl -u sentinel-ops-autoupdate --since today
journalctl -u sentinel-ops-backup.service --since today
journalctl -u sentinel-ops-logflare-retention --since today
```

## Credentials

```bash
sudo sentinel-ops credentials           # masked
sudo sentinel-ops credentials --show    # revealed
```

This is the one place the installer discloses secrets. It shows the Studio
login (`DASHBOARD_USERNAME`/`DASHBOARD_PASSWORD`), the database password, the
API keys, Logflare's tokens and the Windows MDM proxy secret.
