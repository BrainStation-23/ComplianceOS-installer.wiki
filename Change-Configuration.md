# Change configuration

The installer's settings live in `/opt/sentinel-ops/config/installer.env`. Most
have a command that changes and applies them in one step. Use it when there is
one; edit the file by hand only for the rest, then apply.

Every setting is listed in the [configuration reference](Configuration-Reference).

## What to run

| To change | Run |
|---|---|
| The domain | `sentinel-ops domain set <hostname>` ([Go live on a domain](Go-Live-on-a-Domain)) |
| LAN exposure (`APP_BIND`) | `sentinel-ops network enable` / `disable` |
| `SUPABASE_PUBLIC_URL`, `API_EXTERNAL_URL`, `SITE_URL` by hand | edit, then `sentinel-ops network disable` (proxy on this host) or `network enable` (served on the LAN). Both rewrite `supabase/.env` and restart Kong, Auth and the frontend. |
| `APP_BRANCH` | `sentinel-ops branch set <name>` |
| `APP_REPOSITORY`, `APP_PORT` | edit, then `sentinel-ops update app` |
| `ENABLE_LOGFLARE` | `sentinel-ops logflare enable` / `disable` |
| `LOGFLARE_BACKEND` | `sentinel-ops logflare backend <local\|remote\|bigquery>` |
| `LOGFLARE_RETENTION_DAYS` | `sentinel-ops logflare retention <days\|off>` |
| Azure AD | `sentinel-ops azure enable` / `disable` |
| Auth email (`ENABLE_SMTP`, `SMTP_*`, `ENABLE_EMAIL_AUTOCONFIRM`) | `sentinel-ops smtp enable` / `disable` / `autoconfirm on\|off` ([Auth email (SMTP)](Auth-Email-SMTP)) |
| Auth hardening (`AUTH_*`, `TURNSTILE_SITE_KEY`) | `sentinel-ops auth enable` / `disable <feature>`; or edit, then `sentinel-ops repair apply` |
| `STORAGE_FILE_SIZE_LIMIT` | edit, then `sentinel-ops repair apply` (recreates `storage`) |
| `DB_TUNING`, `DB_TUNING_MEMORY_MB`, `DB_TUNING_CPUS` | edit, then `sentinel-ops repair apply` (recreates `db` and `rest`; [Database sizing](Database-Sizing)) |
| `CONTAINER_LOG_MAX_SIZE`, `CONTAINER_LOG_MAX_FILES` | edit, then `sentinel-ops repair apply`; the frontend picks it up on its next deployment |
| `MDM_*` | `sentinel-ops mdm-proxy enable` ([Windows MDM](Windows-MDM)); header names: edit, then `update app` |
| Backup schedule (`BACKUP_SCHEDULE_*`) | `sentinel-ops schedule enable` |
| Offsite repositories (`RESTIC_*`) | `sentinel-ops remote <role> configure` |
| Auto-update (`AUTO_UPDATE_*`) | `sentinel-ops auto-update enable` |
| Retention and cleanup (`BACKUP_RETENTION_*`, `BACKUP_EXCLUDE_DATA`, `BACKUP_INCLUDE_LOG_DATA`, `LOG_RETENTION_DAYS`, `IMAGE_*`, `AUTO_UPDATE_MIN_FREE_GB`, `INSTALLER_BRANCH`) | edit; read by the next run that uses it |

The URLs reach the frontend at runtime (through `/runtime-config.js`), not at
build time, so changing one needs a restart, never a rebuild.

## Don't edit these by hand

- **`supabase/.env`**: the installer writes the settings it owns there from
  `installer.env`. Secrets in it are generated once; regenerating `JWT_SECRET`
  would sign every user out and break every issued key. If it has gone wrong,
  use [Repair](Repair).
- **`supabase/docker-compose.yml`**: upstream's file, replaced on every
  `update supabase`.
- **`supabase/docker-compose.sentinel-*.yml`**: overlays the installer generates
  and rewrites. Change their settings in `installer.env` instead.

## Storage on S3

The installer deploys Storage on its file backend (`supabase/volumes/storage`).
If you move it to S3 yourself, add a lifecycle rule to the bucket that aborts
incomplete multipart uploads after a couple of days
(`AbortIncompleteMultipartUpload`, `DaysAfterInitiation: 2`). An abandoned
resumable upload leaves its parts behind, which nothing lists or cleans up, and
the provider bills for them.
