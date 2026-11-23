# Automatic updates

A systemd timer checks the application branch and runs `update app` only when
it has a new commit. Supabase and installer updates stay manual.

## Turn it on

```bash
sudo sentinel-ops auto-update enable     # asks how often (default: hourly)
sudo sentinel-ops auto-update status     # last check, result, next check, any held commit
```

Other commands:

```bash
sudo sentinel-ops auto-update run-now    # check now; update only if the branch moved
sudo sentinel-ops auto-update disable    # stops future checks; a running update finishes
```

The schedule is `AUTO_UPDATE_CALENDAR` (a systemd `OnCalendar` value), with up to
5 minutes of random delay.

## How it behaves

Each check is one `git ls-remote` against the configured branch, compared with
the **deployed** commit. Equal: nothing else happens. Moved: it runs exactly
`sentinel-ops update app`, with its backup, staged deploy and health check
([Deploy a release](Deploy-a-Release)).

- **A failed update is not retried** for the same commit. That commit is held
  until the branch moves on, or someone runs `update app` by hand.
- **`rollback` is respected.** The commit you rolled back from is held, and not
  redeployed until the branch moves past it.
- **One update at a time.** If a manual update is running, the check skips that
  cycle. A manual update started during an auto-update is refused.
- **Low disk skips the cycle.** While less than `AUTO_UPDATE_MIN_FREE_GB` (5) is
  free where it would write, it logs an error and does nothing. `0` turns the
  check off.
- **It follows the configured branch.** `sentinel-ops branch set` changes what it
  deploys.

Logs: `logs/auto-update-<date>.log`, and the journal:

```bash
journalctl -u sentinel-ops-autoupdate --since today
```

## Reading auto-update status

| Last result | Meaning | Do |
|---|---|---|
| `up to date (abc1234)` | The branch is on the deployed commit. | Nothing. |
| `holding: abc1234 failed to deploy` | That commit failed once and is not retried. | Fix it and push a newer commit, or `sudo sentinel-ops update app` to retry now. |
| `holding: abc1234 rolled back` | You rolled back from that commit. | Push a newer one, or `update app` to deploy it anyway. |
| `skipped: another update was running` | A manual update or rollback held the lock. | Nothing; the next check retries. |
| `skipped: low disk space (...)` | Below `AUTO_UPDATE_MIN_FREE_GB`. | [Disk space](Disk-Space). |
| `skipped: nothing deployed yet` | No release has been deployed. | Finish the [install](Install). |
| `check failed: repository unreachable` | `git ls-remote` failed: network, deploy key or host key. | [Troubleshooting](Troubleshooting#cannot-access-repository-with-the-supplied-deployment-key) |
| `check failed: no usable deployment key` | The key is missing or unreadable. | Put it back at `config/deploy_key`, `chmod 600`. |
| Timer: `Not active` | The timer is off. | `sudo sentinel-ops auto-update enable` |
