# Backup and restore

Local backups are on by default. The installer takes one before every change
that could lose data; you can take one any time.

```bash
sudo sentinel-ops backup create           # a full backup now (--scope=db leaves Storage out)
sudo sentinel-ops backup list             # what's on disk: size, scope, reason
sudo sentinel-ops backup verify           # checksum the latest (or: verify <name>)
sudo sentinel-ops backup size             # largest tables, and which ones backups take
```

Local backups sit on the same disk as the data. For copies on another disk and
offsite, set up [Offsite backups](Offsite-Backups).

## When backups are taken

| Scope | Contains | Taken automatically |
|---|---|---|
| `full` | database, Storage files, edge functions, config | before `update supabase`, on the [schedule](Offsite-Backups#schedule-it), before a `--scope=full` restore |
| `db` | everything but Storage files | before `update app` (so before every auto-update), before the first migration run, before a database restore |

Application updates never touch Storage, so copying all of it (App Catalog
installers can be up to 4 GiB each) before every update is what used to fill
disks.

## What's in a backup

One directory per backup, under `backups/<timestamp>/`:

```
/opt/sentinel-ops/backups/2026-09-11-121500/
├── database.sql.gz     roles and every database, less log data (gzip)
├── storage.tar.gz      Storage's uploaded files, less the in-app backups bucket (full only)
├── functions.tar.gz    the deployed edge functions
├── config.tar.gz       supabase/.env, installer.env, the deploy key (chmod 600)
├── checksums.txt       sha256 of every file above
└── metadata.txt        time, reason, scope, versions, sizes, what was left out
```

`config.tar.gz` holds real secrets (`JWT_SECRET`, `POSTGRES_PASSWORD`, API
keys). If any archive can't be written (a full disk, say), the whole backup is
discarded: a truncated archive is never kept with a checksum vouching for it.

### What a backup leaves out

A backup is for bringing an installation back, not for keeping its logs. These
tables keep their **definition** but not their **data**; after a restore they
exist, empty, and fill up again on their own:

| Database | Tables | What they are |
|---|---|---|
| `_supabase` | `_analytics.*` | Logflare's log store |
| `postgres` | `auth.audit_log_entries`, `net._http_response`, `cron.job_run_details`, `pgmq.a_*`, `realtime.messages*` | Supabase housekeeping logs and archives |
| `postgres` | `public.agent_power_windows`, `agent_awake_hours`, `dlp_file_health_samples`, `dlp_event_merges`, `yara_event_receipts`, `yara_agent_event_counters`, `compliance_*_results`, `compliance_eval_pending`, `storage_sweep_runs`, `software_catalog_enrich_runs`, `integration_sync_runs` | Rolling telemetry and derived state the application rebuilds |
| `postgres` | `public.audit_logs*` (the table and its daily partitions) | Agent log ingest, which the application drops after 7 days anyway |

Everything else is kept: users, Vault secrets, MDM certificates and recovery
keys, and the audit trails (`user_activity_logs`, `command_audit_logs`,
`*_change_audit`).

Full backups also leave out Storage's `backups` bucket, where the in-app backups
keep their files. Those are already copies at their own destinations.

Tune it in `config/installer.env`:

- `BACKUP_EXCLUDE_DATA`: more tables to leave out, space-separated
  `<database>:<schema>.<table>` patterns with `*`, e.g.
  `"postgres:public.alert_events postgres:public.dlp_events"`.
- `BACKUP_INCLUDE_LOG_DATA=true`: take every table's data.

## Restore

```bash
sudo sentinel-ops restore                                  # latest local backup, database only
sudo sentinel-ops restore 2026-09-11-121500                # a specific local backup
sudo sentinel-ops restore --scope=full                     # also Storage, functions, and (if you confirm) config
sudo sentinel-ops restore --from=secondary --scope=full    # from the secondary repository
sudo sentinel-ops restore --from=offsite --snapshot=<id>   # a specific offsite snapshot (default: latest)
```

Every restore, whatever its source:

1. Verifies the backup's checksums before touching anything live.
2. Shows its metadata and asks for confirmation.
3. Takes a safety backup of the current state, of the same scope.
4. Restores the database.
5. With `--scope=full`: restores Storage and edge functions, then asks a
   **second** question before restoring `config.tar.gz`. Say no unless you are
   [rebuilding on a new server](Rebuild-on-a-New-Server): restoring config
   overwrites live secrets and invalidates every session and token.
6. Restarts Supabase and health-checks it.

Anything written after the backup was taken is lost. The tables in
[what a backup leaves out](#what-a-backup-leaves-out) come back empty.

`--scope=full` from a database-only backup restores the database, functions and
(if confirmed) config, and leaves Storage files as they are, with a warning.

After a full restore, in-app backups' files are wherever their destinations
kept them; restore those from the application.

## Retention

After every backup, and on `sentinel-ops cleanup`:

- `BACKUP_RETENTION_COUNT` (10): keep at most this many.
- `BACKUP_RETENTION_MAX_GB` (`auto`, a fifth of the filesystem): keep at most
  this many GiB, oldest removed first. `0` turns the size limit off.

The newest backup and the newest **full** backup are never removed, because the
newest full one is the only local copy of Storage. So the limits can be exceeded
by those two.

A backup checks free space first: about the size of the databases (plus Storage
for a full one), 10%, and 1 GiB to spare. Before an app update a shortfall is a
warning and the update continues. Before a Supabase update it stops the update.

## Rehearse a restore

Checksums and `restic check` prove a backup is intact, not that it restores.
Nothing here runs a restore drill for you. Every quarter, and after a Postgres
version change:

1. On a spare server, [install](Install) fresh.
2. Copy a backup directory into its `/opt/sentinel-ops/backups/` (or configure
   the same [offsite repository](Offsite-Backups)).
3. `sudo sentinel-ops restore <name> --scope=full` (decline the config step).
4. Sign in and check recent data is there.

Tear it down afterwards with `sudo sentinel-ops nuke`.

## If it goes wrong

| What you see | Do |
|---|---|
| A backup seems stuck | It shows progress: dumped of about how much, compressed size, rate, table. A line every `BACKUP_PROGRESS_INTERVAL` seconds (30) in logs. If the table and counts stop moving for a long time, look at `pg_stat_activity` for a lock or slow disk. |
| "Not enough free space for a … backup" | `sudo sentinel-ops cleanup --dry-run`, then `cleanup`. Still short: lower the retention limits, or see [Disk space](Disk-Space). |
| `backup verify` fails | The backup is corrupt. Don't restore it. Use an older one, or a [secondary or offsite](Offsite-Backups) copy: `restore --from=secondary`. |
| Logs or telemetry empty after a restore | Expected; see [what a backup leaves out](#what-a-backup-leaves-out). |
| `backups/` much bigger than expected | `sudo sentinel-ops backup size` to see which tables; add large regenerable ones to `BACKUP_EXCLUDE_DATA`. Old full backups age out, or `cleanup` removes them now. |

Older backups hold `database.sql` instead of `database.sql.gz`. Restore reads
either.
