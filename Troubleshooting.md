# Troubleshooting

Always start with:

```bash
sudo sentinel-ops status
```

Then find the symptom below.

| Symptom | Go to |
|---|---|
| Install stopped part way | [Install](#install) |
| Site doesn't load / frontend unhealthy | [The application](#the-application) |
| Supabase unhealthy | [Supabase health check failed](#supabase-health-check-failed) |
| `update app` failed | [Updates](#updates) |
| A migration failed | [A migration failed](#a-migration-failed) |
| Auto-update didn't deploy | [Automatic updates: reading status](Automatic-Updates#reading-auto-update-status) |
| `self-update` refused | [Update the installer: if it refuses](Update-the-Installer#if-it-refuses) |
| TLS, routing, Realtime not connecting | [Reverse proxy: things that will bite you](Reverse-Proxy#things-that-will-bite-you) |
| Large uploads fail (App Catalog) | [Uploads fail](#uploads-fail) |
| Sign-in fails | [Sign-in](#sign-in) |
| Windows PCs won't enroll or check in | [Windows MDM: when something is wrong](Windows-MDM#when-something-is-wrong) |
| Disk full | [Disk space](Disk-Space) |
| Backup or restore problems | [Backup and restore: if it goes wrong](Backup-and-Restore#if-it-goes-wrong), [Offsite backups](Offsite-Backups#if-it-goes-wrong) |
| No logs in Studio | [Logflare analytics: if it goes wrong](Logflare-Analytics#if-it-goes-wrong) |
| `supabase/.env` looks wrong, something "missing" in `repair check` | [Repair](Repair) |
| Server lost | [Rebuild on a new server](Rebuild-on-a-New-Server) |

## Install

Read what failed, fix it, run the install again. Completed phases are skipped.

```bash
sudo sentinel-ops logs installer
sudo sentinel-ops install            # resume
sudo sentinel-ops install --force    # re-run completed phases too
```

| Message | Cause | Do |
|---|---|---|
| `./install.sh: Permission denied` | The executable bit was lost in copying | `chmod +x install.sh`, or `sudo bash install.sh` |
| "has Windows line endings (CRLF)" | The checkout went through Windows | Re-clone on the server, or run the `sed` command it prints |
| `[OK] Docker installed ()`, then a daemon failure | On WSL, `docker` is Docker Desktop's `docker.exe` | Let the installer install Docker natively, or enable WSL integration |
| "Supabase health check failed" | See [below](#supabase-health-check-failed) | |
| "Cannot access … repository" | Deploy key | See [below](#cannot-access-repository-with-the-supplied-deployment-key) |
| `Host key verification failed` | `ssh-keyscan` returned no keys | Re-run; the installer falls back to `accept-new`. Check outbound SSH (22) to GitHub. |
| Port refused at the frontend port prompt | 3000, 5432, 6543 and 8000 are reserved; or something listens there | Pick another port |

### Supabase health check failed

The install stops rather than deploy an application against a broken database.
Usual causes: not enough memory (~4 GB needed), port 8000 already bound, images
that failed to pull.

```bash
cd /opt/sentinel-ops/supabase && sudo docker compose ps
sudo sentinel-ops logs supabase
free -h
sudo ss -ltnp | grep -E ':8000|:5432|:3000'
```

### Cannot access repository with the supplied deployment key

```bash
GIT_SSH_COMMAND="ssh -i /opt/sentinel-ops/config/deploy_key -o IdentitiesOnly=yes" \
    git ls-remote git@github.com:BrainStation-23/sentinel-ops.git
```

Check the key is registered as a deploy key on the repository, and that it is
the private key, not the `.pub`. `Load key …: error in libcrypto` means a
corrupted key file; CRLF endings are fixed automatically, so re-copy it.

## The application

```bash
sudo sentinel-ops logs app
sudo docker ps -a --filter name=sentinel-ops-frontend
```

- **Container stopped or restarting:** the log says why. A recent release? 
  [Roll back](Roll-Back).
- **Loads on the server but not from other machines:** the URLs point at
  `localhost`, or the frontend is on loopback. `sudo sentinel-ops network status`.
- **Loads, but data calls fail:** `SUPABASE_PUBLIC_URL` isn't reachable from the
  browser. It must be the Supabase hostname (or LAN address), not the app's,
  unless your proxy routes the API paths there. See
  [Go live on a domain](Go-Live-on-a-Domain).

## Updates

| Message | Do |
|---|---|
| "Another update is already running" | An auto-update holds the lock. Wait: `systemctl status sentinel-ops-autoupdate.service`. |
| "Cannot fast-forward … to origin/main" | [below](#cannot-fast-forward--to-originmain) |
| The build fails with a Docker Hub, token or BuildKit error | [below](#the-image-build-fails-on-docker-hub) |
| `npm ci` refuses with "Missing: X from lock file" | The repository's lockfile is out of date. Fix it in the application repository; the installer never falls back to `npm install`. |
| The update rolled itself back | The new image failed its health check; the old one runs. `sudo sentinel-ops logs installer`, `logs app`. |
| "Refusing to update Supabase without a successful backup" | Usually free space: [Disk space](Disk-Space). |

### Cannot fast-forward … to origin/main

The checkout at `/opt/sentinel-ops/app` was edited on the server. The installer
won't discard that silently.

```bash
git -C /opt/sentinel-ops/app status
git -C /opt/sentinel-ops/app stash      # or: reset --hard origin/<branch> to discard
```

### The image build fails on Docker Hub

Every build pulls its base images from Docker Hub. The installer checks Docker
Hub resolves first (stopping with a message about DNS if not), and retries a
build that fails with a network error twice. If it still fails:

```bash
getent hosts registry-1.docker.io auth.docker.io
resolvectl status          # or: cat /etc/resolv.conf
```

### A migration failed

The report shows PostgreSQL's error (SQLSTATE, `DETAIL`, `HINT`, `CONTEXT`), the
failing statement with its line numbers in the migration file, and a hint for
common causes. psql's full output is in the log file named at the end.

```
[ERROR] Migration failed: 20240104000000_add_x.sql
        ERROR:  42601: syntax error at or near "c"
        LINE 4:     c int
                    ^
[ERROR] At supabase/migrations/20240104000000_add_x.sql:4 (statement on lines 1-5):
           1 | CREATE TABLE x (
           2 |     a int,
           3 |     b int
     >     4 |     c int
           5 | );
```

Each migration runs in one transaction with the row recording it, so a failure
leaves no half-applied schema and no false record. The running release is
untouched and background jobs are resumed.

- **A real error:** fix the migration in the application repository and run
  `sudo sentinel-ops update app` again. Applied migrations are skipped.
- **`55P03` (lock timeout) or `40P01` (deadlock) after every retry:** the report
  names the session holding the lock. Wait for it or stop it, and run the update
  again. You can raise the timeout for one run:
  `sudo SO_MIGRATION_LOCK_TIMEOUT=60s sentinel-ops update app`.
- **"Already recorded; skipped without running it"**: that version is already
  in `supabase_migrations.schema_migrations`. Expected on a retry.
- **Two files with the same version prefix:** refused before anything runs.
  Rename one in the repository.

## Uploads fail

App Catalog installers are uploaded in 6 MiB chunks.

```bash
sudo sentinel-ops status          # "Storage": the upload limit Storage advertises
sudo sentinel-ops domain status   # "Uploads": pushes one chunk through the proxy
```

| Result | Do |
|---|---|
| Storage advertises 50 MiB | `sudo sentinel-ops repair apply` |
| `413` through the proxy | Raise the proxy's body limit: nginx `client_max_body_size 0;` ([Reverse proxy](Reverse-Proxy)) |
| `426 Upgrade Required` | nginx needs `proxy_http_version 1.1;` |
| Fails mid-upload on a slow link | Each chunk has 30 s: about 2 Mbit/s of upload is needed |

## Sign-in

| What you see | Do |
|---|---|
| Every password sign-in rejected | CAPTCHA is on and the app doesn't send the token, or the secret was rotated: `sudo sentinel-ops auth status` |
| No confirmation, recovery or invite mail; "Error sending ... email" | [Auth email (SMTP): if it goes wrong](Auth-Email-SMTP#if-it-goes-wrong) |
| Microsoft sign-in fails right after redirecting | [Azure AD sign-in: if it goes wrong](Azure-AD-Sign-In#if-it-goes-wrong) |
| Redirected to the wrong address after sign-in | `SITE_URL` is wrong: [Change configuration](Change-Configuration) |
| Everyone signed out after a restore | Config was restored, so the JWT secret changed. Expected when [rebuilding](Rebuild-on-a-New-Server); otherwise decline that step. |
| "weak_password" | [Password policy](Auth-Hardening#password-policy-length-and-character-classes) is on |
| `429` on sign-in | [Rate limiting](Auth-Hardening#rate-limit-per-ip-limiting-keyed-on-the-real-client); many users behind one NAT may need a higher `AUTH_RATE_LIMIT_TOKEN` |
