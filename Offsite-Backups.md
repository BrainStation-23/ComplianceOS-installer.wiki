# Offsite backups (3-2-1)

3 copies, on 2 different media, 1 of them offsite. Local backups are the first
copy and sit on the same disk as the data. This page adds the other two and puts
them on a schedule.

| Copy | Where | Set up with |
|---|---|---|
| 1 | Local, `backups/` on this disk | on by default |
| 2 | **Secondary**: another medium you can mount (second disk, NAS share) | `sentinel-ops remote secondary configure` |
| 3 | **Offsite**: remote or cloud (S3-compatible bucket, B2, SFTP, …) | `sentinel-ops remote offsite configure` |

Both are [restic](https://restic.net) repositories. restic encrypts,
deduplicates and applies retention, so copies grow by what changed, not by the
full size each time. A repository is a URL: a local path, `s3:...`, `b2:...`,
`sftp:...` and [more](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html).

## Before you start

Ask the **storage admin** for somewhere to put the copies; send them
[For storage admins: backup storage](For-Storage-Admins#backup-storage). Have on
hand:

| For | You need | Secret |
|---|---|---|
| Secondary | a mounted path on this server, e.g. `/mnt/backup/sentinel-ops` | |
| Offsite | the repository URL, e.g. `s3:s3.eu-west-1.amazonaws.com/bucket/prod` | |
| Offsite | the backend credentials, e.g. `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | **yes** |
| Both | outbound access to the storage endpoint | |

The **repository password** is yours to create (or let `configure` generate).
Store it in the team password manager before you finish: without it nothing can
be restored, and it is not recoverable.

## Set it up

1. **Configure each copy.**

   ```bash
   sudo sentinel-ops remote secondary configure    # e.g. /mnt/backup-disk/sentinel-ops
   sudo sentinel-ops remote offsite configure      # e.g. s3:s3.amazonaws.com/my-bucket/sentinel-ops
   ```

   Each asks for:
   - the repository URL;
   - a repository password. Leave it blank to generate one. **Write it down
     somewhere other than this server.** It encrypts the repository, restic can't
     recover a repository without it, and you need it to
     [rebuild on a new server](Rebuild-on-a-New-Server).
   - backend credentials as `KEY=VALUE` lines (e.g. `AWS_ACCESS_KEY_ID`,
     `AWS_SECRET_ACCESS_KEY`), blank to finish;
   - how many daily, weekly and monthly snapshots to keep (7, 4, 6).

   Credentials are kept in `config/restic-<role>.pass` and
   `config/restic-<role>.env` (chmod 600), never in `installer.env`.

2. **Schedule it.**

   ```bash
   sudo sentinel-ops schedule enable     # asks for a systemd OnCalendar value (default: daily)
   ```

3. **Run one cycle now and check it.**

   ```bash
   sudo sentinel-ops schedule run-now
   sudo sentinel-ops remote status       # last backup and last check per role
   ```

## Schedule it

```bash
sudo sentinel-ops schedule status
sudo sentinel-ops schedule enable
sudo sentinel-ops schedule disable
sudo sentinel-ops schedule run-now       # one full cycle, now
```

Each cycle (`sentinel-ops-backup.timer`):

1. Takes a full local backup. If this fails, nothing else runs.
2. Copies it to `secondary` and `offsite`, where configured. A failure here is a
   loud warning, not fatal: the local backup must survive a network outage.
3. Applies each repository's retention (`restic forget --prune`).
4. Verifies the local backup's checksums.
5. On `BACKUP_SCHEDULE_CHECK_DAY` (`Sun`), runs `restic check` on each repository.

Logs: `journalctl -u sentinel-ops-backup.service`.

Without systemd (containers, WSL), `schedule enable` warns and does nothing.
Run `sudo sentinel-ops schedule run-now` from your own cron instead.

## Day to day

```bash
sudo sentinel-ops remote status                 # both roles
sudo sentinel-ops remote offsite status         # one role
sudo sentinel-ops remote offsite check          # restic check, now
sudo sentinel-ops remote offsite forget         # apply retention, now
```

`sentinel-ops status` shows the last replication per role too, so a silently
failing offsite copy shows up there.

Restore from either with `--from=secondary` or `--from=offsite`; see
[Backup and restore](Backup-and-Restore#restore). The snapshot is downloaded to
a staging directory and restored exactly like a local backup.

`nuke` never touches the secondary or offsite repositories.

## If it goes wrong

| What you see | Do |
|---|---|
| `configure` can't install restic | No network, or no static binary for this architecture. Install `restic` yourself and run `configure` again. |
| `configure` fails to initialise the repository | The URL or credentials are wrong. Run `configure` again. |
| A cycle logs a replication warning | `sudo sentinel-ops remote <role> status`, then `remote <role> check`. |
| "systemctl not available" | No systemd; run `schedule run-now` from cron. |
| A backend credential leaked or expired | `sudo sentinel-ops remote <role> configure` again; it overwrites `config/restic-<role>.env`. |
