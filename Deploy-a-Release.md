# Deploy a release

## Steps

```bash
sudo sentinel-ops update app       # "update" alone does the same
sudo sentinel-ops status           # afterwards: new commit, frontend healthy
```

That is all. The update backs up the database first, and puts the old release
back by itself if the new one fails its health check.

## What happens

1. Checks the installation and that **Supabase is healthy**. Nothing proceeds otherwise.
2. Fetches and fast-forwards the application checkout to the configured branch.
3. Regenerates the application's environment from the live Supabase configuration.
4. Builds the image, tagged `sentinel-ops:<git-sha>`.
5. Takes a database-only backup. If it fails (no space, say), that is a
   warning and the update continues.
6. Applies pending migrations, with background jobs paused ([below](#migrations-background-jobs-and-locks)).
7. Deploys edge functions.
8. Starts the new image on a staging container, checks it, then swaps the live container.
9. Health-checks it. On failure, rolls back to the previous image automatically.
10. Records the deployed commit and image, then removes superseded images.

Steps 1–4 change nothing that is running. A build failure or an unreachable
repository costs nothing.

The order is always:

```
Supabase → migrations → edge functions → frontend image → frontend container
```

Only one update runs at a time. A second `update` or `rollback`, manual or
automatic, is refused with "Another update is already running" until the first
finishes.

## Migrations, background jobs and locks

The application's pg_cron jobs keep writing while migrations run. The agent
ingest drains handle a batch per run in one transaction, which can take tens of
seconds, and a migration that needs a strong lock on their tables would queue
behind them, with every other query on that table queued behind it.

So, when migrations are pending:

1. Every active pg_cron job is paused. Runs in progress get up to
   `SO_MIGRATION_JOB_WAIT` seconds (120) to finish. Agents keep sending; their
   data waits in the queue and is drained after the update.
2. Each migration runs in one transaction, together with the row that records
   it, with `lock_timeout = SO_MIGRATION_LOCK_TIMEOUT` (15s). One that can't get
   its lock, or loses a deadlock, is rolled back and retried up to
   `SO_MIGRATION_LOCK_RETRIES` times (5), waiting `SO_MIGRATION_RETRY_DELAY`
   seconds (5), doubled each time. Each retry names the session holding the lock:

   ```
   [WARN]    A lock was not free within 15s; rolled back, retry 1/5 in 5s
   [WARN]      waiting on pid 4123 (pg_cron: agent-ingest-drain-1m, 22s): select public._agent_ingest_drain(...)
   ```
3. The paused jobs are resumed, whether the migrations succeeded or not. Jobs that
   were already inactive stay inactive.

The paused job ids are kept in `.state/migrations-paused-cron-jobs` until
resumed. If an update is killed half way, the next update or
`sentinel-ops repair apply` resumes them, and `repair check` reports them.

Override the settings for one run with environment variables:

```bash
sudo SO_MIGRATION_LOCK_TIMEOUT=60s sentinel-ops update app
```

Migrations are tracked in `supabase_migrations.schema_migrations`, the same
table the Supabase CLI uses. Two files with the same version prefix are refused
before anything runs. If a migration fails, see
[Troubleshooting: a migration failed](Troubleshooting#a-migration-failed).

### Releases, retired migrations and baselines

The app lists every release's migrations in `supabase/releases.json`. Releases
are tagged (`v1.1.0`), and an update fetches the tags. With that list:

- A released migration that is missing from the server's database is applied
  from the checkout. If it was retired from the checkout, it is read from its
  release tag instead. The update log names the source of each file:
  `(from checkout)`, `(from v1.0.0)` or `(unreleased, from checkout)`.
- A released file that was edited in the checkout, a missing tag, or a tag
  whose file differs from the list stops the update before anything runs.
- `status` and `repair check` show the database's release:
  `Database: release 1.1.0`, or `release 1.0.0, behind: target 1.1.0`.

Now and then a release ships a **baseline**: one migration that builds what
every migration up to an older release builds. That older release's files
leave the checkout. The update handles a baseline in one of three ways:

| The server | What the update does | The log shows |
|---|---|---|
| New: the database has no tables yet | Runs the baseline instead of the files it covers; nothing is read from tags | `…_baseline_v1_1_0.sql (baseline, on an empty database)` |
| Has every release the baseline covers | Records the baseline without running it | `(baseline of release 1.1.0, recorded without running it)` |
| Is older than the release the baseline covers | First applies the missing releases from their tags, then records the baseline | `(from v1.1.0)` lines, then the same as above |

Rows already recorded are never removed. A [rollback](Roll-Back) to an older
image still finds every migration it knows.

#### Fingerprint warnings

A baseline carries a fingerprint: a hash of the schema of the release it
covers. The update compares it only when the database is exactly at that
release, which is the third case in the table. A server that already has later
releases logs `Fingerprint not compared`, which is normal. If the schema
differs, the update says so and records the baseline anyway:

```text
[WARN]   The schema differs from release 1.1.0: fingerprint 3f2a…, recorded b8ec…
[WARN]   It differed before this update: recording the baseline changes no schema. Recorded anyway.
```

`status` and `repair check` then show `Schema: differs from release 1.1.0`. The
database's schema lines are kept in `.state/schema-1.1.0.lines`. To see what
differs, compare that file with the output of the app's
`supabase/baselines/fingerprint.sql` on a fresh install of that release. The
usual cause is an object that was created or changed by hand. Once it is fixed,
delete `.state/schema-differs` to clear the warning.

## Deploy a different branch

```bash
sudo sentinel-ops branch                 # configured vs deployed branch
sudo sentinel-ops branch set dev         # switch, then offers to deploy it now
```

`branch set` checks the branch exists, saves `APP_BRANCH` in
`config/installer.env` and offers to run `update app`. If you decline, the next
`update app` deploys it, and so does [auto-update](Automatic-Updates) at its next
check.

Migrations only go forward. If the new branch does not contain the deployed
commit (going from `dev` back to `main`, say), the command warns and asks first.
Migrations the old branch applied stay applied. If the new branch can't run on
that schema, restore a backup taken while it was deployed
([Backup and restore](Backup-and-Restore)).

This chooses the application branch only. The installer's own branch is
`INSTALLER_BRANCH` ([Update the installer](Update-the-Installer)).

## If it goes wrong

| What you see | Do |
|---|---|
| The update rolled itself back | The old release is running. Read `sudo sentinel-ops logs installer` and `sudo sentinel-ops logs app`. |
| The new release runs but is broken | [Roll back](Roll-Back) |
| "Migration failed" | [Troubleshooting: a migration failed](Troubleshooting#a-migration-failed) |
| "Cannot fast-forward" | [Troubleshooting](Troubleshooting#cannot-fast-forward--to-originmain) |
| "Cannot access … repository" | [Troubleshooting](Troubleshooting#cannot-access-repository-with-the-supplied-deployment-key) |
| The build fails with a Docker Hub / token error | DNS on the host. The build checks Docker Hub resolves first and retries network failures twice. See [Troubleshooting](Troubleshooting#the-image-build-fails-on-docker-hub). |
| "Another update is already running" | An auto-update is in progress. Wait: `systemctl status sentinel-ops-autoupdate.service`. |
