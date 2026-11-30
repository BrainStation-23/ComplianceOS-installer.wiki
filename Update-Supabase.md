# Update Supabase

Supabase updates are always manual. Plan a short maintenance window: the stack
restarts.

## Before

- Check there is room for a full backup (database plus Storage, 10% and 1 GiB
  on top): `sudo sentinel-ops disk`. The update refuses to start without a backup.
- Check the stack is healthy now: `sudo sentinel-ops status`.

## Steps

```bash
sudo sentinel-ops update supabase
sudo sentinel-ops status
```

To update Supabase and then deploy the latest application in one go:

```bash
sudo sentinel-ops update all
```

## What happens

1. A **mandatory** full backup. If it fails, the update stops.
2. Refreshes Supabase's deployment files from upstream, preserving:
   - `supabase/.env`: secrets are generated once and never regenerated
   - `supabase/volumes/db/data`: the database
   - `supabase/volumes/storage`: uploaded files
   - `supabase/volumes/functions`: deployed edge functions
3. Re-applies everything the installer owns, which an upstream refresh would
   otherwise undo: the URLs, Logflare settings, Azure AD wiring, Auth email (SMTP), auth hardening,
   the Storage upload limit, database sizing and container log limits.
4. Pulls images, restarts, health-checks, verifies Logflare.
5. Removes older tags of the Supabase images it no longer uses.

`update app` never touches Supabase's version, secrets, configuration or
volumes.

## If it goes wrong

If the stack doesn't come back healthy, the failure message names the
pre-update backup.

```bash
sudo sentinel-ops logs supabase
cd /opt/sentinel-ops/supabase && docker compose ps
```

If you need to go back to the state before the update, restore that backup with
`--scope=full`: see [Backup and restore](Backup-and-Restore).
