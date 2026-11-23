# Rebuild on a new server

The server is lost (or being replaced) and you need the installation back from
a backup. A full backup holds everything needed: the database, Storage files,
edge functions and the configuration with its secrets.

**Rehearse this before you need it.** Run it on a spare server once a quarter
(see [Backup and restore](Backup-and-Restore#rehearse-a-restore)), so the steps,
passwords and timings are known.

## You need

- A full backup: a local backup directory copied off the old server, or a
  [secondary or offsite](Offsite-Backups) repository with its URL, **repository
  password** and backend credentials.
- The application deploy key (a copy is also inside the backup's
  `config.tar.gz`).
- A server that meets [Before you install](Before-You-Install).

## Steps

1. **Install fresh** on the new server ([Install](Install)). Accept the
   defaults; the restored configuration replaces them.

2. **Get the backup onto it.** Either:
   - copy a backup directory into `/opt/sentinel-ops/backups/`; or
   - point the installer at the same repository, entering the **same URL and
     password**:

     ```bash
     sudo sentinel-ops remote offsite configure
     ```

3. **Restore everything:**

   ```bash
   sudo sentinel-ops restore <backup-name> --scope=full
   # or
   sudo sentinel-ops restore --from=offsite --scope=full     # latest snapshot
   ```

   Answer **yes** to the second question, restoring `supabase/.env` and the
   installer config. That brings back the old installation's secrets, so
   existing users, API keys and enrolled agents keep working.

4. **Restart the frontend with the restored settings:**

   ```bash
   sudo sentinel-ops update app
   ```

5. **Point DNS** (and the proxy, MDM port forward, firewall rules) at the new
   server. The restored `installer.env` keeps the old URLs: see
   [Go live on a domain](Go-Live-on-a-Domain).

6. **Check:**

   ```bash
   sudo sentinel-ops status
   sudo sentinel-ops repair check
   ```

   Sign in, check recent data, and confirm agents check in.

7. **Re-enable the timers** that were on: [backup schedule](Offsite-Backups#schedule-it),
   [auto-update](Automatic-Updates), [MDM proxy](Windows-MDM), and
   [offsite copies](Offsite-Backups) if you restored from a local directory.

Logs and telemetry come back empty; see
[what a backup leaves out](Backup-and-Restore#what-a-backup-leaves-out). In-app
backups' files are at their own destinations; restore those from the
application.
