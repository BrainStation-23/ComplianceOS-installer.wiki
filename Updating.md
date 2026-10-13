> Source: [`docs/OPERATIONS.md`](https://github.com/BrainStation-23/SentinelOps-installer/blob/main/docs/OPERATIONS.md), [`README.md`](https://github.com/BrainStation-23/SentinelOps-installer/blob/main/README.md) in the repository. Change it there first, then update this page to match.

Four separate things can be updated, each on its own:

| What | Command | Touches the running stack? |
|---|---|---|
| The application | `sentinel-ops update app` | Yes: rebuilds and redeploys the frontend, runs migrations, deploys functions |
| The application, automatically | `sentinel-ops auto-update enable` | Only when the branch has a new commit |
| Supabase | `sentinel-ops update supabase` | Yes: new images, restart, mandatory backup first |
| The installer (`sentinel-ops` itself) | `sentinel-ops self-update` | No |

`sentinel-ops update all` runs Supabase, then the application.

## Deploying a new application release

```bash
sentinel-ops update app
```

What happens, in order:

1. Verify the installation and that **Supabase is healthy** — nothing proceeds otherwise
2. Fetch and fast-forward the application checkout
3. Regenerate `app/.env` from the live Supabase configuration
4. Build the image, tagged `sentinel-ops:<git-sha>`
5. Back up the database
6. Apply pending migrations
7. Deploy edge functions
8. Verify the new image on a staging container, then swap the live one
9. Health-check; roll back automatically on failure
10. Record the deployed commit and image in `.state/`

Steps 1–4 make no changes to the running deployment. A build failure or an
inaccessible repository costs nothing.

### Ordering

The frontend is never considered deployed until the database and functions are
ready:

```
Supabase → migrations → edge functions → frontend image → frontend container
```

## Automatic application updates

```bash
sentinel-ops auto-update enable     # prompts for how often to check (default: hourly)
sentinel-ops auto-update status     # last check, last result, next check, any held commit
sentinel-ops auto-update run-now    # check now; update only if the branch has moved
sentinel-ops auto-update disable
```

A systemd timer (`sentinel-ops-autoupdate.timer`) checks the configured
branch. When it points at the commit already deployed, nothing else happens.
When it has moved, the timer runs exactly `sentinel-ops update app`, with the
backup, staged deploy and health checks described above. Each day's checks
are logged to `logs/auto-update-<date>.log`, and the systemd journal has them
too (`journalctl -u sentinel-ops-autoupdate`).

- **A failed auto-update is not retried** for the same commit. It waits for a
  newer commit or a manual `sentinel-ops update app`.
- **`rollback` is respected.** The commit you rolled back from is not
  redeployed. Auto-update resumes when the branch moves past it.
- **Only one update runs at a time.** A manual `update`/`rollback` started
  while an auto-update is running refuses with a message rather than
  interleaving with it. An auto-update that finds a manual one running skips
  that cycle.
- Disabling stops future checks. An update already in progress is left to
  finish.

Auto-update deploys the application only. Supabase updates and installer
updates stay manual.

## Updating the installer itself

```bash
sentinel-ops self-update            # same as: sentinel-ops update installer
sentinel-ops self-update check      # show what would change, change nothing
sentinel-ops self-update from /path/to/SentinelOps-installer   # from a local checkout
```

This replaces the installed copy of this tool (`bin/`, `lib/`, `assets/` under
the installation directory) with the latest from the installer repository's
`main` branch. To track another branch, set `INSTALLER_BRANCH` in
`config/installer.env`, or set `SENTINEL_OPS_INSTALLER_BRANCH` for one run.
The deployed stack is not touched. Run `sentinel-ops update app` afterwards if
you also want a new release.

It can run at any time, including while an auto-update is in progress. That
update finishes on the installer code it started with, and the next check uses
the new copy. Downloads are checked for completeness and shell syntax before
anything is replaced.

Installations made before this command existed need one last refresh the old
way: `sudo ./install.sh` from an up-to-date checkout.

**Putting the previous installer back.** The replaced copy is kept until the
next self-update:

```bash
cd /opt/sentinel-ops
for d in bin lib assets; do sudo rm -rf "$d" && sudo mv ".installer-prev/$d" "$d"; done
```

## Updating Supabase

```bash
sentinel-ops update supabase
```

Takes a **mandatory** backup first and aborts if it fails. Refreshes the
deployment files while preserving `.env`, the database, storage and the deployed
edge functions, re-applies the installer-owned configuration, pulls images,
restarts, health-checks, and verifies Logflare.

If the stack does not come back healthy, the failure message names the
pre-update backup directory.

## Rolling back

```bash
sentinel-ops rollback
```

Restores the previous image and moves the checkout back to the previous commit.

**Migrations are not reverted.** If the release included a breaking schema
change, restore the matching backup explicitly — `rollback` prints its path.

## What is safe across updates

`sentinel-ops update app` never touches Supabase's version, secrets,
configuration or volumes. `sentinel-ops update supabase` refreshes the
deployment scaffolding and images while preserving:

- `supabase/.env` — secrets are generated once and never regenerated
- `supabase/volumes/db/data` — the database
- `supabase/volumes/storage` — uploaded objects
- `supabase/volumes/functions` — deployed edge functions

A database backup is **mandatory** before a Supabase update; the update aborts
if the backup fails.

## Deployment safety

Application updates never destroy the running deployment before the replacement
is proven:

```
build new image (tagged :<git-sha>)
      ↓
verify it on a staging container
      ↓
run migrations, deploy functions
      ↓
swap the live container
      ↓
health check ──fail──► automatic rollback to the previous image
```

Images are tagged `sentinel-ops:<git-sha>` as well as `:latest`, so there is
always a known-good image to roll back to.

`sentinel-ops rollback` restores the previous image and commit. It deliberately
does **not** revert database migrations — silently reversing schema is more
destructive than leaving it — and names the relevant backup instead.
