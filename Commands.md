> Source: [`README.md`](https://github.com/BrainStation-23/SentinelOps-installer/blob/main/README.md), [`bin/sentinel-ops`](https://github.com/BrainStation-23/SentinelOps-installer/blob/main/bin/sentinel-ops) in the repository. Change it there first, then update this page to match.

Run `sentinel-ops` with no arguments for a guided menu; every menu entry is
one of the commands below, so anything done in the menu can be scripted.
Commands that change the system need `sudo`.

| Command | What it does |
|---|---|
| `sentinel-ops` | Guided menu; detects whether an installation exists |
| `sentinel-ops install` | First installation |
| `sentinel-ops update app` | Update the application only *(the common case)* |
| `sentinel-ops update supabase` | Update Supabase only |
| `sentinel-ops update all` | Update Supabase, then the application |
| `sentinel-ops self-update [check\|from <path>]` | Update this installer itself (also `update installer`); the stack is untouched - see [Operations](Updating#updating-the-installer-itself) |
| `sentinel-ops auto-update [status\|enable\|disable\|run-now]` | Check the application branch on a timer and update **only** when it has a new commit - see [Operations](Updating#automatic-application-updates) |
| `sentinel-ops status` | Health and version of every component |
| `sentinel-ops credentials` | Show generated credentials (masked; `--show` to reveal) |
| `sentinel-ops backup [create\|list\|verify]` | Full-stack backups (database, Storage, functions, config) |
| `sentinel-ops restore [backup] [--scope\|--from]` | Restore a backup (latest local if omitted) - see [Backups](Backups) |
| `sentinel-ops rollback` | Roll the application back to the previous image |
| `sentinel-ops logs <target>` | `app`, `supabase`, `logflare`, `installer` |
| `sentinel-ops remote [status\|secondary\|offsite]` | Configure the 3-2-1 replication targets - see [Backups](Backups) |
| `sentinel-ops schedule [status\|enable\|disable\|run-now]` | Run backups on a systemd timer - see [Backups](Backups) |
| `sentinel-ops network [status\|enable\|disable]` | Expose (or restrict) the frontend and Supabase API directly on the LAN |
| `sentinel-ops domain [status\|set <hostname>]` | Point the stack at a real domain (config + restart, no reinstall) |
| `sentinel-ops azure [status\|enable\|disable]` | Configure Azure AD (Microsoft Entra ID) sign-in |
| `sentinel-ops auth [status\|enable\|disable] <feature>` | Optional Supabase Auth hardening - see [Auth hardening](Auth-Hardening) |
| `sentinel-ops repair [check\|apply]` | Validate `supabase/.env` for known mechanical mistakes and fix them |
| `sentinel-ops nuke` | **Destroy this installation** so a fresh one can be tested |

Global options: `--dir <path>`, `--yes`, `--show`, `--force`, `--debug`.

## Global options

| Option | Effect |
|---|---|
| `-d`, `--dir <path>` | Installation directory (default `/opt/sentinel-ops`; also `SENTINEL_OPS_DIR`) |
| `-y`, `--yes` | Non-interactive: accept every default |
| `--show` | Reveal secrets in `credentials` output |
| `--force` | Re-run install phases that already completed |
| `--debug` | Verbose logging |
| `-h`, `--help` | Usage |

`sentinel-ops version` prints the installer version.

When the installed copy of the tool differs from the checkout it was installed
from, every command prints a warning with the exact `self-update from <path>`
command to refresh it.
