# Repair

`repair` finds and fixes drift between what the installer configured and what is
actually on disk and running. It only fixes mechanical problems; it never
changes a real configuration choice (a domain, a disabled provider).

```bash
sudo sentinel-ops repair check     # report only
sudo sentinel-ops repair apply     # fix, then restart only what needs it
```

Run `repair apply` when:

- you hand-edited `config/installer.env` (auth hardening, upload limit, database
  sizing, container log limits);
- `repair check` or `status` reports something missing;
- an update was killed half way;
- after `self-update`, to bring an older installation up to what the current
  installer sets up.

## What it checks and fixes

| Area | Check | `apply` |
|---|---|---|
| `supabase/.env` formatting | CRLF line endings, trailing whitespace, spaces around `=` (`SITE_URL = http://x` is a different value), duplicate keys, a trailing slash on `SUPABASE_PUBLIC_URL`/`API_EXTERNAL_URL`/`SITE_URL` | fixes them, keeping a timestamped backup next to the file |
| Background jobs | pg_cron jobs left paused by an interrupted update | resumes them |
| Azure AD | compose wiring drifted back to upstream's (broken) redirect URI | re-wires it |
| Auth hardening | overlay missing from `COMPOSE_FILE`, or `installer.env` edited | re-applies it |
| Storage upload limit | overlay missing (uploads capped at 50 MiB) | re-applies it, recreates `storage` |
| Logflare | backend overlay dropped, retention timer missing | re-applies them |
| Container log limits | overlay missing (logs grow without limit) | re-applies it, recreates the Supabase containers |
| Database sizing | overlay missing, out of date, or Postgres not running with it | re-applies it, recreates `db` and `rest` |
| Restore grant | the migration role may set `session_replication_role` (needed for in-app restores; PostgreSQL 15+) | grants it |

Then it restarts Kong and Auth, because a running container keeps the
environment it started with: editing the file alone changes nothing until the
container is recreated.

Postgres restarts only when its sizing changes. Recreating containers starts
their logs empty.
