# Architecture

What runs where, what is on disk, and how the installer changes it safely.

## What runs

```
                Internet
                   │
                   ▼
          your reverse proxy              ← yours (Zoraxy, nginx, …)
              ┌────┴─────┐
              ▼          ▼
      127.0.0.1:41820   127.0.0.1:8000
      Sentinel Ops       Supabase gateway (Kong / Envoy)
      frontend               │
      (Node, Nitro SSR)      ├── Auth (gotrue), REST (PostgREST), Storage,
                             │   Realtime, Edge Functions, Studio
                             ▼
                         PostgreSQL ──► Logflare + vector (analytics)

      :9443  MDM proxy (Caddy, optional) ──► frontend, Windows check-ins only
```

| Component | Container(s) | Managed by |
|---|---|---|
| Supabase | `supabase-*` (a dozen services) | upstream's Docker Compose files, plus the installer's overlays |
| Analytics | `analytics` (Logflare), `vector` | upstream's optional `docker-compose.logs.yml` overlay |
| Frontend | `sentinel-ops-frontend` | `docker run` by the installer |
| MDM proxy | Caddy, optional | `docker run` by the installer |
| Reverse proxy on 443 | none | you |

**No reverse proxy is installed on 443.** The installer guarantees two stable
upstreams and prints them. See [Design decisions #7](Design-Decisions#7-no-reverse-proxy-is-installed).

**Where things listen.** A fresh install defaults to LAN access: the frontend on
every interface and both ports open to private ranges in the firewall.
`network disable` or `domain set` puts the frontend on loopback. Supabase's
gateway always binds `0.0.0.0:8000` (upstream's compose file); the firewall's
`default deny incoming` keeps it off the internet. Logflare's port 4000 is never
published.

**Frontend.** A TanStack Start / Nitro application: it renders HTML on the
server, so it runs as `node .output/server/index.mjs` as an unprivileged user,
with no source and no `node_modules` in the image. It reads its Supabase URL and
key from the environment at runtime (`/runtime-config.js`), so a URL change needs
a restart, not a rebuild. Only the publishable (anon) key reaches the browser.

## Files on the server

```
/opt/sentinel-ops/
├── bin/sentinel-ops          the CLI (linked from /usr/local/bin)
├── lib/                      installer modules
├── assets/                   Dockerfile and templates
├── config/
│   ├── installer.env         the installer's settings
│   ├── deploy_key            chmod 600, used only for Git
│   ├── known_hosts           pinned Git host key
│   ├── restic-<role>.pass/.env   backup repository credentials, chmod 600
│   └── mdm-proxy/            MDM proxy certificate, Cloudflare token
├── supabase/
│   ├── .env                  secrets and settings; secrets never regenerated
│   ├── docker-compose.yml    upstream's, replaced on update supabase
│   ├── docker-compose.logs.yml               upstream's analytics overlay
│   ├── docker-compose.sentinel-*.yml         the installer's overlays (below)
│   └── volumes/              database data, Storage files, edge functions
├── app/                      the application checkout
├── backups/<timestamp>/      local backups
├── logs/                     installer and auto-update logs
├── .installer-prev/          installer copy replaced by the last self-update
└── .state/                   deployed commit and image, versions, phase markers, update lock
```

## The installer's overlays

Upstream's `docker-compose.yml` is replaced on every `update supabase`, so the
installer never edits it to add settings (Azure AD's commented-out lines are the
one exception). It generates its own Compose files instead, registered in
`COMPOSE_FILE` in `supabase/.env`, the mechanism upstream uses for its own
optional overlays. They are rewritten on install, `update supabase` and
`repair apply`. **Don't edit them**; change `installer.env`.

| Overlay | Sets | Page |
|---|---|---|
| `docker-compose.sentinel-auth.yml` | gotrue hardening settings | [Auth hardening](Auth-Hardening) |
| `docker-compose.sentinel-storage.yml` | Storage upload limit (4 GiB) | [Reverse proxy](Reverse-Proxy#things-that-will-bite-you) |
| `docker-compose.sentinel-logging.yml` | container log limits | [Disk space](Disk-Space#container-logs) |
| `docker-compose.sentinel-db-tuning.yml` | Postgres and PostgREST sizing | [Database sizing](Database-Sizing) |
| `docker-compose.sentinel-analytics.yml` | Logflare's remote or BigQuery backend | [Logflare analytics](Logflare-Analytics) |

Because `COMPOSE_FILE` decides which services exist, run Compose from
`supabase/` without `-f`: `cd /opt/sentinel-ops/supabase && docker compose ps`.

## How an application update stays safe

```
build new image (tagged :<git-sha>)
      ↓
back up the database
      ↓
run migrations (jobs paused), deploy functions
      ↓
verify the image on a staging container
      ↓
swap the live container
      ↓
health check ──fail──► automatic rollback to the previous image
```

- Nothing running changes until the new image has built.
- Images are tagged by commit, and cleanup always keeps the previous one, so
  there is always something to roll back to.
- Each migration runs in one transaction with the row that records it.
- `rollback` never reverts schema; it names the backup instead.
- One update at a time: `update`, `rollback` and auto-update take
  `.state/update.lock`.

## Idempotency

Every expensive install phase leaves a marker in `.state/phases/`. Re-running a
failed install resumes: Supabase isn't reinstalled, secrets aren't regenerated,
volumes aren't deleted, the repository isn't re-cloned. `--force` re-runs
completed phases.

## Secrets

- Generated by Supabase's setup (or the installer's fallback) once, and never
  requested from the operator, except the Azure AD client secret, the SMTP
  password, the Turnstile secret and the Cloudflare token, which are real external credentials.
- Never printed during installation or written to logs. `sentinel-ops
  credentials` is the one disclosure point, masked by default.
- The service-role key never reaches the browser bundle.
- The deploy key is `chmod 600`, used only for Git, and excluded from the Docker
  build context.

## Frontend build

The build runs inside Docker (multi-stage), so the server needs no JavaScript
toolchain. Dependencies install from whichever lockfile the repository keeps
(`bun.lock`, `pnpm-lock.yaml`, `yarn.lock`, then `package-lock.json`), always
from the lock. The builder is `node:22-alpine`. Nitro's preset is pinned to
`node-server` inside the build layer. A `Dockerfile` in the application
repository wins over the installer's template in `assets/app/`.

## Supported systems

| Family | Distributions |
|---|---|
| Debian | Debian, Ubuntu, and derivatives via `ID_LIKE` |
| RHEL | RHEL, CentOS, Fedora, Rocky, AlmaLinux |

Linux only. Docker is checked at three levels: the binary exists, the daemon
answers, a container actually runs.
