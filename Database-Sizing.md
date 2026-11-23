# Database sizing

Upstream starts Postgres with image defaults (`shared_buffers` 128 MB,
`work_mem` 4 MB, Docker's 64 MB `/dev/shm`) and PostgREST with its default pool,
whatever the host. The installer sizes both from the host's RAM and cores, at
install, `update supabase` and `repair apply`. It's automatic; this page is for
checking it and for hosts shared with other heavy workloads.

## Check it

```bash
sudo sentinel-ops repair check     # overlay values, and whether Postgres runs with them
sudo sentinel-ops status           # shared_buffers and work_mem as Postgres reports them
docker exec supabase-db psql -U postgres -c 'SHOW shared_buffers;' -c 'SHOW work_mem;'
docker logs supabase-rest 2>&1 | grep -i pool
```

`status` warns when the running value differs from the overlay: Postgres hasn't
restarted since it changed.

## After resizing the VM, or on an older installation

```bash
sudo sentinel-ops self-update
sudo sentinel-ops repair apply     # writes the overlay, recreates db and rest
```

The overlay is rewritten only when a value changes, and only then are the `db`
and `rest` containers recreated. Postgres restarts once and keeps its data.

## Share the host

In `config/installer.env`, then `sudo sentinel-ops repair apply`:

| Setting | Default | Meaning |
|---|---|---|
| `DB_TUNING` | `auto` | `off` removes the overlay; Postgres goes back to image defaults |
| `DB_TUNING_MEMORY_MB` | empty (detect) | size for this much RAM instead of the whole host |
| `DB_TUNING_CPUS` | empty (detect) | the same for cores |

## The values

| Setting | Formula | 16 GB / 16 cores |
|---|---|---|
| `shared_buffers` | 25% of RAM | 4 GB |
| `effective_cache_size` | 75% of RAM | 12 GB |
| `work_mem` | RAM / 512, 4–64 MB | 32 MB |
| `maintenance_work_mem` | RAM / 16, 64 MB–2 GB | 1 GB |
| `max_connections` | fixed | 200 |
| `max_wal_size` / `min_wal_size` | 4 GB / 1 GB from 8 GB of RAM, else 2 GB / default | 4 GB / 1 GB |
| `checkpoint_completion_target` | fixed | 0.9 |
| `max_worker_processes` | cores + 8 | 24 |
| `max_parallel_workers` | cores | 16 |
| `max_parallel_workers_per_gather`, `max_parallel_maintenance_workers` | cores / 4, 1–4 | 4 |
| `random_page_cost`, `effective_io_concurrency` | 1.1 and 200; 4 and 2 on a rotational disk | 1.1, 200 |
| `/dev/shm` (`shm_size`) | RAM / 16, 256 MB–2 GB | 1 GB |
| PostgREST `PGRST_DB_POOL` | cores × 2 + 8, 10–100 | 40 |
| PostgREST `PGRST_DB_POOL_ACQUISITION_TIMEOUT` | fixed | 5 s |

RAM is `MemTotal` rounded to the nearest GiB, so a 16 GB machine counts as 16384
MB. The values go into a generated overlay,
`supabase/docker-compose.sentinel-db-tuning.yml`, as `-c` arguments appended to
upstream's command; they take precedence over `postgresql.conf`.

PostgREST stays connected to Postgres directly, not through the pooler: it pools
its own connections, and through a transaction-mode pooler it would lose prepared
statements and the channel that reloads its schema cache after a migration.

## Not set here

Two settings belong in the application's migrations, because they are per role
or per table:

- **Timeouts for the agent role**, e.g. `ALTER ROLE authenticated SET
  lock_timeout = '5s'` and a `statement_timeout`.
- **Autovacuum on high-churn tables** (the queue tables, `audit_logs`
  partitions), e.g. `autovacuum_vacuum_scale_factor = 0.01`.

Check what a deployment has:

```sql
SELECT rolname, rolconfig FROM pg_roles WHERE rolconfig IS NOT NULL;
SELECT relname, reloptions FROM pg_class WHERE reloptions IS NOT NULL;
```
