# Configuration reference

Every setting in `/opt/sentinel-ops/config/installer.env`, with its default.
[Change configuration](Change-Configuration) says how to apply each one.

Secrets are never in this file. They live in `supabase/.env` (Supabase,
Logflare, Azure AD and Turnstile secrets, the SMTP password, the MDM proxy secret),
`config/restic-<role>.pass`/`.env` (backup repositories) and
`config/mdm-proxy/cloudflare.ini` (the Cloudflare token), all readable by root
only.

## Paths

| Setting | Default | |
|---|---|---|
| `INSTALL_DIR` | `/opt/sentinel-ops` | |
| `SUPABASE_DIR`, `APP_DIR`, `BACKUP_DIR` | `<INSTALL_DIR>/supabase`, `/app`, `/backups` | Informational; always derived from `INSTALL_DIR` |

## Application

| Setting | Default | |
|---|---|---|
| `APP_REPOSITORY` | `git@github.com:BrainStation-23/sentinel-ops.git` | |
| `APP_BRANCH` | `main` | Change with `branch set` |
| `DEPLOY_KEY` | `<INSTALL_DIR>/config/deploy_key` | |
| `APP_PORT` | `41820` | Frontend port. Not 3000, 5432, 6543 or 8000. |
| `APP_BIND` | `0.0.0.0` on a LAN install, `127.0.0.1` behind a domain | Set by `network` and `domain` |
| `APP_IMAGE_NAME` | `sentinel-ops` | |
| `APP_CONTAINER_NAME` | `sentinel-ops-frontend` | |

## URLs

| Setting | Default | |
|---|---|---|
| `SUPABASE_PUBLIC_URL` | `http://<LAN IP>:8000` | The Supabase URL browsers use |
| `API_EXTERNAL_URL` | as `SUPABASE_PUBLIC_URL` | Auth's external URL; base of the Azure AD redirect URI |
| `SITE_URL` | `http://<LAN IP>:41820` | The application; sign-in redirects go here |

## Analytics

| Setting | Default | |
|---|---|---|
| `ENABLE_LOGFLARE` | `true` | |
| `LOGFLARE_BACKEND` | `local` | `local`, `remote`, `bigquery` |
| `LOGFLARE_RETENTION_DAYS` | asked at install (7 offered); empty = off | |

## Azure AD

| Setting | Default |
|---|---|
| `ENABLE_AZURE_AD` | `false` |
| `AZURE_CLIENT_ID` | empty |
| `AZURE_TENANT_ID` | empty (multi-tenant `common` endpoint) |

## Auth email (SMTP)

| Setting | Default |
|---|---|
| `ENABLE_SMTP` | `false` |
| `ENABLE_EMAIL_AUTOCONFIRM` | `true` (`false` once SMTP is enabled) |
| `SMTP_HOST` | empty (`supabase/.env` keeps upstream's `supabase-mail` placeholder) |
| `SMTP_PORT` | `587` |
| `SMTP_USER` | empty |
| `SMTP_ADMIN_EMAIL` | empty (the from address) |
| `SMTP_SENDER_NAME` | `Sentinel Ops` |

The SMTP password is in `supabase/.env` only. See [Auth email (SMTP)](Auth-Email-SMTP).

## Auth hardening

| Setting | Default |
|---|---|
| `AUTH_DISABLE_SIGNUP` | `false` |
| `AUTH_PASSWORD_POLICY` | `false` |
| `AUTH_PASSWORD_MIN_LENGTH` | `12` |
| `AUTH_HIBP_ENABLED` | `false` |
| `AUTH_HIBP_FAIL_CLOSED` | `false` |
| `AUTH_CAPTCHA_ENABLED` | `false` |
| `TURNSTILE_SITE_KEY` | empty |
| `AUTH_RATE_LIMIT_HEADER` | empty (off); `X-Sentinel-Client-IP` when enabled |
| `AUTH_RATE_LIMIT_TOKEN` | empty (gotrue's default) |

## Windows MDM

| Setting | Default | |
|---|---|---|
| `MDM_CLIENT_CERT_HEADER`, `MDM_PROXY_SECRET_HEADER` | empty (`X-Client-Cert`, `X-MDM-Proxy-Secret`) | Only for your own listener |
| `MDM_PROXY_ENABLED` | `false` | |
| `MDM_PROXY_PORT` | `9443` | |
| `MDM_PROXY_BIND` | `0.0.0.0` | |
| `MDM_PROXY_CERT_SOURCE` | `files` | `files` or `cloudflare` |
| `MDM_PROXY_CERT_FILE`, `MDM_PROXY_KEY_FILE` | empty | For `files` |
| `MDM_PROXY_DOMAIN`, `MDM_PROXY_ACME_EMAIL` | empty | For `cloudflare` |
| `MDM_PROXY_IMAGE` | `caddy:2.11.7-alpine` | Pinned |
| `MDM_PROXY_CERTBOT_IMAGE` | `certbot/dns-cloudflare:v5.8.0` | Pinned |

## Storage, images, logs

| Setting | Default | |
|---|---|---|
| `STORAGE_FILE_SIZE_LIMIT` | `4294967296` (4 GiB) | Bytes |
| `IMAGE_CLEANUP_ENABLED` | `true` | Remove superseded images after updates |
| `IMAGE_BUILD_CACHE_MAX_AGE` | `168h` | Build cache unused this long is pruned |
| `LOG_RETENTION_DAYS` | `30` | Installer logs; `0` keeps them |
| `CONTAINER_LOG_MAX_SIZE` | `50m` | Per log file |
| `CONTAINER_LOG_MAX_FILES` | `3` | Per container |

## Database sizing

| Setting | Default | |
|---|---|---|
| `DB_TUNING` | `auto` | `off` uses the image defaults |
| `DB_TUNING_MEMORY_MB` | empty (detect) | |
| `DB_TUNING_CPUS` | empty (detect) | |

## Backups

| Setting | Default | |
|---|---|---|
| `BACKUP_RETENTION_COUNT` | `10` | |
| `BACKUP_RETENTION_MAX_GB` | `auto` | A fifth of the filesystem; `0` = no size limit |
| `BACKUP_EXCLUDE_DATA` | empty | Extra `<db>:<schema>.<table>` patterns to leave out |
| `BACKUP_INCLUDE_LOG_DATA` | `false` | `true` takes every table's data |
| `BACKUP_SCHEDULE_ENABLED` | `false` | |
| `BACKUP_SCHEDULE_CALENDAR` | `daily` | systemd `OnCalendar` |
| `BACKUP_SCHEDULE_CHECK_DAY` | `Sun` | Day for `restic check` |
| `RESTIC_SECONDARY_ENABLED`, `RESTIC_OFFSITE_ENABLED` | `false` | |
| `RESTIC_SECONDARY_REPOSITORY`, `RESTIC_OFFSITE_REPOSITORY` | empty | restic URL |
| `RESTIC_<ROLE>_KEEP_DAILY` / `_WEEKLY` / `_MONTHLY` | `7` / `4` / `6` | Snapshot retention |

## Updates

| Setting | Default | |
|---|---|---|
| `AUTO_UPDATE_ENABLED` | `false` | |
| `AUTO_UPDATE_CALENDAR` | `hourly` | systemd `OnCalendar` |
| `AUTO_UPDATE_MIN_FREE_GB` | `5` | `0` disables the check |
| `INSTALLER_BRANCH` | `main` | Branch `self-update` follows |
