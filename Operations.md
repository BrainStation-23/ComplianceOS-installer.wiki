> Source: [`docs/OPERATIONS.md`](https://github.com/BrainStation-23/SentinelOps-installer/blob/main/docs/OPERATIONS.md), [`README.md`](https://github.com/BrainStation-23/SentinelOps-installer/blob/main/README.md) in the repository. Change it there first, then update this page to match.

Day-two tasks once the stack is running. Updates have their own page: [Updating](Updating).

## Backups

```bash
sentinel-ops backup create
sentinel-ops backup list
sentinel-ops restore 2026-09-11-121500     # or omit for the latest
```

Backups are taken automatically before the first migration run, before every
application update, before every Supabase update and before any restore, and
capture the whole stack (database, Storage files, edge functions and the
config needed to rebuild the install) — not just the database.

> `restore` replaces the current database contents. It takes a safety copy of
> the current state first, so a bad restore is still recoverable.

See [Backups](Backups) for the full backup layout, retention, restore
flags, and setting up a real 3-2-1 setup (a second local/attached copy plus an
offsite one, both replicated by [restic](https://restic.net) on a schedule).

## Changing configuration

Edit `/opt/sentinel-ops/config/installer.env`, then apply:

| Changed | Apply with |
|---|---|
| `SUPABASE_PUBLIC_URL`, `SITE_URL`, `API_EXTERNAL_URL` | `sentinel-ops update app` (restarts the container with the new values — read from `process.env` at runtime, not baked into the bundle) |
| `APP_BRANCH`, `APP_REPOSITORY` | `sentinel-ops update app` |
| `APP_BIND`, `APP_PORT` | `sentinel-ops update app` |
| `ENABLE_LOGFLARE` | `sentinel-ops install` (re-runs the analytics phase) |

Changing a URL requires a **restart**, not a rebuild: the app reads
`SUPABASE_URL`/`SUPABASE_PUBLISHABLE_KEY` from `process.env` at runtime via
`/runtime-config.js`.

## Repairing supabase/.env

`sentinel-ops repair check` scans `supabase/.env` for the class of mistake
that silently corrupts a value Compose or gotrue read literally: CRLF line
endings, trailing whitespace, spaces around `=` (`SITE_URL = http://x` is not
the same value as `SITE_URL=http://x`), duplicate keys, and a trailing slash
on `SUPABASE_PUBLIC_URL`/`API_EXTERNAL_URL`/`SITE_URL`. `sentinel-ops repair
apply` fixes what it can (keeping a timestamped backup alongside the file),
re-wires Azure AD if its compose wiring drifted back to upstream's broken
redirect URI, and restarts Kong/Auth so the fixes actually take effect — a
container already has the old environment loaded; editing the file alone
changes nothing until it is recreated. It never touches a real configuration
choice (a custom domain, a disabled provider), only mechanical formatting.

## Stopping without destroying anything

```bash
cd /opt/sentinel-ops/supabase && docker compose down      # keeps volumes
docker rm -f sentinel-ops-frontend
```

The database survives; `sentinel-ops install` brings it all back.

## Uninstalling, and testing a fresh install

```bash
sudo sentinel-ops nuke
```

This is the counterpart to `install`. In order, it:

1. Stops and removes the auto-update and backup timers, so neither fires
   during or after the teardown
2. Removes the frontend container and its staging container
3. Runs `docker compose down -v --remove-orphans` — **this destroys the
   database and all uploaded objects**
4. Sweeps up anything still labelled with the Compose project, in case the
   compose file was already missing or unreadable
5. Removes the `sentinel-ops:*` images
6. Deletes `/opt/sentinel-ops` and the `/usr/local/bin/sentinel-ops` symlink

Docker is torn down **before** the filesystem on purpose: `compose down` needs
`supabase/docker-compose.yml` and `supabase/.env` to know what to remove, so
deleting the directory first would orphan every container and volume.

| Flag | Effect |
|---|---|
| `--keep-backups` | Keeps `backups/` |
| `--keep-config` | Keeps `config/` — `installer.env` and the deploy key |
| `--keep-all` | Both |
| `--yes` | Skips the typed confirmation (for scripted loops) |

Confirmation is the typed word `nuke`, not a y/N prompt. Without a terminal and
without `--yes` it refuses and exits **2**, so a script that runs
`sentinel-ops nuke && ./install.sh` cannot mistake a missing terminal for a
completed teardown.

**Not removed:** Supabase's pulled images (re-pulling is several GB per cycle
and a cached image cannot make an install stale) and Docker itself (a
prerequisite, not part of the deployment).

### The reinstall loop

```bash
sudo sentinel-ops nuke --keep-config --yes
sudo ./install.sh --yes
sentinel-ops status
```

`--keep-config` preserves `installer.env` and `deploy_key`, so the reinstall
needs no prompts and no re-copied key. Phase markers under `.state/` are always
removed, so every phase genuinely re-runs rather than reporting *already
completed*.

If Docker is not running when you nuke, the files are removed but the
containers and volumes survive — the command says so. Start Docker and run it
again to clear them.

If a secondary or offsite backup repository is configured (see
[Backups](Backups)), nuke never touches it — those live on a
separate medium precisely so a mistake on this host can't take them out too.
