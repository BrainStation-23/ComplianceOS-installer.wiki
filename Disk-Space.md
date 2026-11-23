# Disk space

## The disk is filling up

1. **See where it goes.**

   ```bash
   sudo sentinel-ops disk
   ```

2. **Reclaim what the report offers.** At a terminal, `disk` ends by listing what
   can be reclaimed, numbered; answer `1 3`, `a` for all, or Enter for none. Or
   reclaim everything the retention rules allow in one go:

   ```bash
   sudo sentinel-ops cleanup --dry-run      # what would go
   sudo sentinel-ops cleanup
   ```

3. **Still short?** Look at the bigger levers the report points to:

   | Large item | Do |
   |---|---|
   | Logflare logs | `sudo sentinel-ops logflare purge` now, and `logflare retention 7` from now on. See [Logflare analytics](Logflare-Analytics#delete-collected-logs). |
   | Containers without a log limit | `sudo sentinel-ops repair apply` |
   | Write-ahead log held back by a replication slot | Find and drop the stale slot (`SELECT * FROM pg_replication_slots;`). Needs a person: the installer doesn't touch it. |
   | Backups | Lower `BACKUP_RETENTION_COUNT` / `BACKUP_RETENTION_MAX_GB`, then `cleanup`. Make sure [offsite copies](Offsite-Backups) exist first. |
   | A large application table | The report names it. That's a decision for the application, not the installer: the database and Storage are never pruned. |
   | Other Docker workloads, the journal, `/var/log` | Not this installation. `disk` shows them for comparison. |

## What `disk` shows

Measuring runs `du` over the database and Storage, so it takes a while on a
large installation. It only reads.

- **Filesystem:** how full it is, and how the used space splits between
  *Sentinel Ops* (everything this installation owns, files and Docker),
  *other Docker workloads and build cache*, and *the rest of the system*. This
  answers "is it us?".
- **Sentinel Ops in detail:** database and its write-ahead log, Storage, local
  backups, installer logs, edge functions, the application checkout; in Docker,
  the application and Supabase images (how many are superseded), each
  container's log files with its limit, container layers.
- **Inside the database:** size per database (Logflare's logs under
  `_supabase` when kept locally), the largest tables, with the known
  self-growing ones named (`cron.job_run_details`, `auth.audit_log_entries`, …).
- **Outside Sentinel Ops:** the systemd journal, `/var/log`, `/tmp`, `/home`.
- **Can be reclaimed:** backups past retention, installer logs past
  `LOG_RETENTION_DAYS`, superseded images and build cache.

Reclaim parts by name without the report:

```bash
sudo sentinel-ops disk prune images logs --dry-run
sudo sentinel-ops disk prune backups
sudo sentinel-ops disk prune all            # the same as cleanup
```

The keep rules are `cleanup`'s, and so is the update lock.

## The limits

Everything the installation writes has a limit:

| What | Limit | Setting in `config/installer.env` |
|---|---|---|
| Local backups | count and total size, oldest first ([details](Backup-and-Restore#retention)) | `BACKUP_RETENTION_COUNT` (10), `BACKUP_RETENTION_MAX_GB` (`auto`: a fifth of the disk) |
| Container logs (Supabase, frontend, MDM proxy) | files per container, each at most this size | `CONTAINER_LOG_MAX_FILES` (3), `CONTAINER_LOG_MAX_SIZE` (`50m`) |
| Installer logs in `logs/` | removed after this many days | `LOG_RETENTION_DAYS` (30; `0` keeps them) |
| Docker images and build cache | [below](#old-images) | `IMAGE_CLEANUP_ENABLED` (`true`), `IMAGE_BUILD_CACHE_MAX_AGE` (`168h`) |
| Logflare logs | days, by a daily timer | `LOGFLARE_RETENTION_DAYS` ([details](Logflare-Analytics#retention)) |
| Auto-update | skips a cycle below this much free space | `AUTO_UPDATE_MIN_FREE_GB` (5) |

Updates run the same cleanup after they succeed.

### Container logs

Docker keeps a container's output forever unless told otherwise. The Supabase
containers get their limit from a generated overlay,
`supabase/docker-compose.sentinel-logging.yml`; the frontend and MDM proxy get
it on their `docker run`. `/etc/docker/daemon.json` is not changed, so other
containers on the host keep their own settings.

A changed limit applies to a recreated container. `install`, `update supabase`
and `repair apply` recreate what changed; the frontend picks it up on its next
deployment. On an installation from before the limit existed:

```bash
sudo sentinel-ops self-update
sudo sentinel-ops repair apply     # writes the overlay, recreates the Supabase containers
sudo sentinel-ops cleanup
```

Recreated containers start their logs empty; the old unlimited files go with the
old containers.

### Old images

Every update leaves images behind, so both updates clean up once they have
succeeded:

| After | Removed | Kept |
|---|---|---|
| `update app` | other `sentinel-ops:*` tags; untagged leftovers of this installer's builds; build cache unused for `IMAGE_BUILD_CACHE_MAX_AGE` | the deployed image, the image `rollback` returns to, `:latest` |
| `update supabase` | older tags of each image repository the Supabase compose files use | the versions the compose files name now |

Anything a container uses, running or stopped, is never removed, and removal is
never forced. Images from other repositories (your proxy, other workloads) are
never touched. A failed update removes nothing.

On a shared host:

- **Build cache** can't be told apart by project, so the age-based prune applies
  to every build on the host. It's only cache: another project's build just
  starts cold.
- **Other Supabase stacks** use the same image repositories. Their older versions
  are removed after `update supabase` unless a container still uses them.

To manage images yourself, set `IMAGE_CLEANUP_ENABLED=false`.
`sentinel-ops cleanup` still works on demand.
