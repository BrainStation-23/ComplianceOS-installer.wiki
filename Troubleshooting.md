> Source: [`docs/OPERATIONS.md`](https://github.com/BrainStation-23/SentinelOps-installer/blob/main/docs/OPERATIONS.md) in the repository. Change it there first, then update this page to match.

Always start here:

```bash
sentinel-ops status
```

| Symptom | Where to look |
|---|---|
| Install failed mid-way | `sentinel-ops logs installer`, then re-run — completed phases are skipped |
| Frontend not responding | `sentinel-ops logs app` |
| Supabase unhealthy | `sentinel-ops logs supabase` |
| TLS / routing not working | Your reverse proxy — see [Reverse proxy and domains](Reverse-Proxy-and-Domains). Realtime needs WebSocket headers. |
| No logs in Studio | [Analytics (Logflare)](Analytics-Logflare) |

## "Supabase health check failed"

Installation stops rather than deploying an application against a broken
database. Common causes: insufficient memory (the stack wants ~4 GB), a port
already bound on 8000, or images that failed to pull.

```bash
cd /opt/sentinel-ops/supabase && docker compose ps
```

## "Cannot fast-forward … to origin/main"

The checkout at `/opt/sentinel-ops/app` was edited locally. The installer
refuses to discard that silently.

```bash
git -C /opt/sentinel-ops/app status
git -C /opt/sentinel-ops/app stash      # or reset --hard origin/main to discard
```

## "Cannot access …repository with the supplied deployment key"

```bash
GIT_SSH_COMMAND="ssh -i /opt/sentinel-ops/config/deploy_key -o IdentitiesOnly=yes" \
    git ls-remote git@github.com:BrainStation-23/sentinel-ops.git
```

Check the key is registered as a deploy key on the repository, and that it is
the private key rather than the `.pub`.

## A migration failed

Each migration runs in a single transaction together with the row recording it,
so a failure leaves neither partial schema changes nor a bogus tracking entry.
Fix the migration in the repository and re-run `sentinel-ops update app`;
already-applied migrations are skipped.

Tracking lives in `supabase_migrations.schema_migrations` — the same table the
Supabase CLI uses, so `supabase db push` stays compatible.

## Re-running a failed install

Just run it again. Phase markers in `.state/phases/` mean Supabase is not
reinstalled, secrets are not regenerated, volumes are not deleted and the
repository is not re-cloned.

```bash
sudo sentinel-ops install            # resume
sudo sentinel-ops install --force    # re-run completed phases too
```

## Auto-update didn't update

```bash
sudo sentinel-ops auto-update status
journalctl -u sentinel-ops-autoupdate --since today
```

`status` shows the last check and its result:

| Last result | Meaning |
|---|---|
| `up to date (abc1234)` | The branch is on the deployed commit. Nothing to do, by design. |
| `holding: abc1234 failed to deploy` | That commit failed once and is not retried. Fix it and push a newer commit, or run `sudo sentinel-ops update app` to retry it now. |
| `holding: abc1234 rolled back` | You rolled back from that commit. Push a newer one, or run `update app` to deploy it anyway. |
| `skipped: another update was running` | A manual update or rollback held the update lock. The next check retries. |
| `check failed: repository unreachable` | `git ls-remote` failed: network, deploy key or host key. Try the deploy-key check above. |
| `Timer: Not active` | Run `sudo sentinel-ops auto-update enable` again. |

A manual `update` or `rollback` that says **"Another update is already
running"** found an auto-update in progress. Wait for it
(`systemctl status sentinel-ops-autoupdate.service`) and try again.

## `self-update` refused or failed

- **"has a syntax error" / "Windows line endings"**: the downloaded installer
  failed validation and nothing was changed. Report it; the branch is broken.
- **"Could not download"**: the server can't reach GitHub. Copy a checkout
  over and use `sudo sentinel-ops self-update from /path/to/checkout`.
- **`self-update` is an unknown command**: the installation predates it. Run
  `git pull` and `sudo ./install.sh` in a checkout once; after that,
  `self-update` is available.
- **The new installer misbehaves**: put the previous one back; see
  [Updating the installer itself](Updating#updating-the-installer-itself).

## Feature-specific troubleshooting

- [Backups](Backups#troubleshooting)
- [Analytics (Logflare)](Analytics-Logflare#troubleshooting)
- [Azure AD sign-in](Azure-AD-Sign-In#troubleshooting)
- [Reverse proxy: things that will bite you](Reverse-Proxy-and-Domains#things-that-will-bite-you)
