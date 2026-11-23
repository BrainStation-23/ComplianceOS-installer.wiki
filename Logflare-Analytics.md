# Logflare analytics

Supabase Analytics collects every container's log lines so Supabase Studio's
**Logs** pages work. It is two services, **analytics** (Logflare) and
**vector** (collection), added through Supabase's own optional overlay. It is
on by default and is not a dependency of the application: when it is degraded,
the application keeps serving.

```
container stdout/stderr → vector → Logflare (:4000, not published) → log store → Studio's Logs pages
```

**Logflare's dashboard has no authentication.** Never publish or proxy port 4000.

## Day to day

```bash
sudo sentinel-ops logflare status          # configuration vs what Compose runs
sudo sentinel-ops logs logflare
```

The thing to manage is how much log data it keeps. On the default backend that
data lives in this server's Postgres, and grows until something deletes it.

## Retention

```bash
sudo sentinel-ops logflare retention          # show
sudo sentinel-ops logflare retention 7        # keep a week
sudo sentinel-ops logflare retention off
sudo sentinel-ops logflare prune              # apply it now
```

`LOGFLARE_RETENTION_DAYS`. New installs are asked (7 offered). Installations from
before this setting have it empty, which means **off**: set it. A daily timer
(`sentinel-ops-logflare-retention.timer`) runs `logflare prune`; it keeps running
while Logflare is disabled, and skips a run while an update holds the lock.

## Delete collected logs

```bash
sudo sentinel-ops logflare purge                    # everything (asks first)
sudo sentinel-ops logflare purge --older-than 30    # only older logs
sudo sentinel-ops --yes logflare purge              # no question (scripts)
```

Works whether Logflare is enabled or not, on the local or remote backend. It
only touches the `log_events_*` tables, never Logflare's metadata. A full purge
truncates, which returns the space to the disk at once. `--older-than` deletes
rows and runs a plain `VACUUM`: the space is reused, not returned. Purged logs
can't be restored (backups leave them out anyway).

**Never `DROP SCHEMA _analytics`.** It also holds Logflare's metadata and is only
created on a fresh database, so a later `enable` would fail.

## Where the logs are stored

`remote` and `bigquery` need values from the **storage admin**; send them
[For storage admins: log storage](For-Storage-Admins#log-storage) first.

| `LOGFLARE_BACKEND` | Logs stored in | Needs |
|---|---|---|
| `local` (default) | this server's `_supabase` database, schema `_analytics` | nothing |
| `remote` | the `_analytics` schema of a Postgres elsewhere | a `postgres://` URL |
| `bigquery` | Google BigQuery | a GCP project ID and number, and a service-account JSON key |

```bash
sudo sentinel-ops logflare backend            # asks
sudo sentinel-ops logflare backend remote
sudo sentinel-ops logflare backend bigquery
sudo sentinel-ops logflare backend local
```

Switching checks the new backend first, then restarts analytics. **Logs already
collected stay where they were** and Studio stops showing them: purge before
switching to free the space. Upstream calls the Postgres backend fine for getting
started but not for high-volume inserts, and recommends BigQuery for production.

- **Remote Postgres:** `postgresql://user:password@host:5432/dbname`, optionally
  `?sslmode=require`. Percent-encode `$`, quotes and spaces in the password (`$`
  → `%24`). The user must be able to create tables in `_analytics`, and the
  schema unless it exists. The connection is made from the database container.
- **BigQuery:** a project with billing, a service account with BigQuery access
  (roles: see the [upstream reference](https://supabase.com/docs/reference/self-hosting-analytics/introduction)),
  Docker Compose 2.24+. The key is copied to `supabase/gcloud.json` (mode 600).
  Purge and retention don't apply: set a table expiration on the dataset.

Logflare's own metadata stays local whichever backend you choose.

## Turn it off or on

Answer *no* at install time to skip it. On a running installation:

```bash
sudo sentinel-ops logflare disable
sudo sentinel-ops logflare enable
```

`disable` sets `ENABLE_LOGFLARE=false`, takes the overlays out of
`COMPOSE_FILE`, regenerates the container log-limit overlay and removes the
`analytics` and `vector` containers. Collected logs, the retention timer and the
`LOGFLARE_*` secrets stay, so `enable` carries on where it left off. Studio's Logs
pages are empty while it's off.

Both need the Supabase release's `run.sh`, as the install does. A release
without it skips analytics with a warning; re-running the installer retries.

## If it goes wrong

| What you see | Do |
|---|---|
| No logs in Studio | Usually a token mismatch or the Docker socket. `LOGFLARE_PUBLIC_ACCESS_TOKEN` must be identical everywhere; check `grep DOCKER_SOCKET_LOCATION /opt/sentinel-ops/supabase/.env` and `ls -l /var/run/docker.sock`. |
| `analytics` missing from `docker compose ps` | The overlay isn't registered: `grep COMPOSE_FILE /opt/sentinel-ops/supabase/.env` should include `docker-compose.logs.yml`. `sudo sentinel-ops logflare enable`. |
| Logflare restarting in a loop | Usually the backend: check the `_analytics` schema is reachable with the configured credentials. First boot is slow (its own migrations; 180 s allowed). |
| Errors about decrypting columns | `LOGFLARE_DB_ENCRYPTION_KEY` changed after data was written. Put the old key back, or move it to `LOGFLARE_DB_ENCRYPTION_KEY_RETIRED` and let Logflare re-encrypt. |
| `_supabase` is large | `sudo sentinel-ops disk` shows it; purge and set retention. |

## Settings the installer owns

In `supabase/.env`, generated once at install and re-applied after every
Supabase update:

| Variable | Purpose |
|---|---|
| `LOGFLARE_SINGLE_TENANT` | `true`: one implicit tenant, no account creation |
| `LOGFLARE_SUPABASE_MODE` | `true`: seeds the log sources Studio expects |
| `LOGFLARE_PUBLIC_ACCESS_TOKEN` | ingest token, used by vector |
| `LOGFLARE_PRIVATE_ACCESS_TOKEN` | query token, used by Studio |
| `LOGFLARE_DB_ENCRYPTION_KEY` | base64 key encrypting sensitive Logflare columns |
| `LOGFLARE_DB_ENCRYPTION_KEY_RETIRED` | empty except during a key rotation |
| `POSTGRES_BACKEND_SCHEMA` | `_analytics` |
| `LOGFLARE_REMOTE_BACKEND_URL` | `remote` only |
| `GOOGLE_PROJECT_ID`, `GOOGLE_PROJECT_NUMBER` | `bigquery` only |
| `DOCKER_SOCKET_LOCATION` | socket vector reads; `/var/run/docker.sock` unless rootless Docker or Podman |

The tokens and key are never rotated automatically. **Rotating the encryption
key:** move the current value to `LOGFLARE_DB_ENCRYPTION_KEY_RETIRED`, put the new
key in `LOGFLARE_DB_ENCRYPTION_KEY`, restart, and clear the retired key once
Logflare has re-encrypted.

For `remote` and `bigquery` the installer generates
`supabase/docker-compose.sentinel-analytics.yml`, listed after upstream's
`docker-compose.logs.yml` in `COMPOSE_FILE`, which overrides the `analytics`
service. See [Design decisions #37](Design-Decisions#37-logflares-logs-can-be-purged-aged-out-and-stored-off-the-server).
