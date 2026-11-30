# Install

Done the [setup checklist](Setup-Checklist) and [before you install](Before-You-Install)? Then:

```bash
git clone https://github.com/BrainStation-23/ComplianceOS-installer.git
cd ComplianceOS-installer
cp /path/to/deploy_key ./deploy_key      # the private key for the app repository
chmod 600 ./deploy_key
chmod +x install.sh
sudo ./install.sh
```

`chmod +x` is there because some ways of copying the code (a GitHub "Download
ZIP", `scp` without `-p`, a file-transfer tool) drop the executable bit. If you
forget it, `./install.sh` fails with `Permission denied`; run
`sudo bash install.sh` instead.

To install from a branch other than `main`, clone with `--branch <name>`.

## What it asks

Every question has a default. Press Enter to accept it.

Answer **no** to any optional feature whose values you don't have yet (Microsoft
sign-in, SMTP, CAPTCHA, a remote log backend). Waiting on another team shouldn't hold up
the install: each feature has its own command to turn it on later.

| Question | Default | Notes |
|---|---|---|
| Installation directory | `/opt/sentinel-ops` | |
| Frontend port | `41820` | Ports 3000, 5432, 6543, 8000 and anything already listening are refused. |
| Expose on the local network | yes | Binds the frontend to every interface and opens both ports to private address ranges only. No TLS. |
| Supabase public URL, API external URL, site URL | `http://<this host's LAN IP>:8000` for the first two, `:41820` for the site | What browsers use, so not `localhost`. Change later with `sentinel-ops domain set`. |
| Application repository and branch | `sentinel-ops`, `main` | |
| Logflare analytics | yes | Then where to keep the logs (this server, a remote Postgres, BigQuery) and for how many days (7 offered). See [Logflare analytics](Logflare-Analytics). |
| Azure AD sign-in | no | See [Azure AD sign-in](Azure-AD-Sign-In). |
| Real SMTP server for Auth emails | no | Then: enable email autoconfirm, yes. Without SMTP, accounts activate without a confirmation mail and password recovery doesn't work. See [Auth email (SMTP)](Auth-Email-SMTP). |
| Five auth hardening features | no to each | See [Auth hardening](Auth-Hardening). |
| Enable `ufw` | yes, when it is inactive | See [firewall](Before-You-Install#firewall). |

### Non-interactive

```bash
sudo ./install.sh --yes
```

`--yes` accepts every default. The result is reachable from other devices on the
same network at this host's LAN IP, and not from the internet.

## What it does

Each step runs behind a phase marker in `.state/phases/`:

1. System checks: OS, prerequisites, Docker, firewall
2. Installs the `sentinel-ops` command (`/usr/local/bin/sentinel-ops`)
3. Supabase deployment files and secrets, then starts Supabase and waits for it to be healthy
4. Auth hardening, Storage upload limit (4 GiB), database sizing for this host, network exposure
5. Logflare analytics, container log limits
6. Clones the application, writes its environment
7. Database migrations and edge functions
8. Builds the frontend image and starts its container

It ends with a summary: the URLs, the two upstreams for your reverse proxy, and
what to do next.

## Check it worked

```bash
sentinel-ops status          # every component and its health
sentinel-ops credentials     # generated Supabase credentials (masked; --show to reveal)
```

Open the site URL from another machine on the network. Then store the
credentials somewhere safe: `supabase/.env` holds secrets that are generated
once and never regenerated.

## If the install fails

Fix the cause and run it again:

```bash
sudo sentinel-ops logs installer     # what went wrong
sudo sentinel-ops install            # resumes after the last completed phase
```

Completed phases are skipped: Supabase is not reinstalled, secrets are not
regenerated, volumes are not deleted, the repository is not re-cloned.
`--force` re-runs completed phases too. See [Troubleshooting](Troubleshooting#install)
for the common failures.

## Next

- [Go live on a domain](Go-Live-on-a-Domain), when you have a hostname and a proxy
- [Offsite backups](Offsite-Backups): local backups are on by default, but they sit on the same disk
- [Automatic updates](Automatic-Updates), if releases should deploy themselves
- [Routine checks](Routine-Checks)
