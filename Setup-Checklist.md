# Setup checklist

Work through this before you start installing, so that when you sit down at the
server, everything you need is already on hand. It is for the **deployer**.
Whoever holds each other [role](Roles) gets a link to their own page.

1. [Make the decisions](#1-decisions). They decide which requests you send.
2. [Send the requests](#2-requests) to the people who hold the other roles.
3. [Collect what comes back](#3-what-to-have-on-hand) on the handover sheet.
4. [Install](Install) and set up the features, in the [order below](#4-order-of-work).
5. [Put the expiry dates in a calendar](#5-things-that-expire).

## 1. Decisions

Get these agreed with the **decision owner** first.

| Decision | Options | Affects |
|---|---|---|
| Where it is reachable | LAN only, or a domain on the internet | whether you need DNS, a proxy and certificates |
| Hostnames | e.g. `app.example.com`, `supabase.example.com`, and `mdm.example.com` for Windows MDM | DNS, proxy, Microsoft sign-in redirect URI. **The MDM hostname is permanent**: changing it means re-enrolling every PC. |
| Who can create accounts | anyone, or admins only (`signup`) | [Auth hardening](Auth-Hardening) |
| Password rules | default, or strong policy and/or breached-password check | [Auth hardening](Auth-Hardening) |
| CAPTCHA on sign-in | no / yes (Cloudflare Turnstile) | a request to the Cloudflare admin |
| Sign-in rate limiting | no / yes | a request to the proxy admin |
| Microsoft sign-in | no / yes; one tenant only, or any Microsoft account | a request to the identity admin |
| Windows MDM | no / yes; MDM port (default 9443) | requests to four roles; see [Windows MDM](Windows-MDM) |
| Backup copies | local only, plus a second disk/NAS, plus offsite; how long to keep them | a request to the storage admin |
| Log retention, and where logs live | days to keep (7 offered); this server, another Postgres, or BigQuery | [Logflare analytics](Logflare-Analytics) |
| Updates | manual, or automatic for the application | [Automatic updates](Automatic-Updates) |
| Branch | `main`, or another | [Deploy a release](Deploy-a-Release#deploy-a-different-branch) |

## 2. Requests

Tick what applies to your decisions, and send each person the link to their
page. Each page tells them exactly what to do and what to send back.

**Always**

- [ ] **Infrastructure admin:** a server, root access, the inbound and outbound
  network access it needs. → [For infrastructure and network admins](For-Infrastructure-and-Network-Admins)
- [ ] **Repository admin:** add the server's deploy key, read-only. You generate
  the key; they register it. → [For repository admins](For-Repository-Admins)

**A domain on the internet**

- [ ] **DNS admin:** DNS records for the app and Supabase hostnames. → [For DNS and Cloudflare admins](For-DNS-and-Cloudflare-Admins#dns-records)
- [ ] **Reverse proxy admin:** proxy rules and certificates for both hostnames. → [For reverse proxy admins](For-Reverse-Proxy-Admins#the-app-and-supabase-hostnames)
- [ ] **Infrastructure admin:** 443 (and 80) in to the proxy. → [For infrastructure and network admins](For-Infrastructure-and-Network-Admins#inbound)

**CAPTCHA on sign-in**

- [ ] **Cloudflare admin:** a Turnstile widget for the app hostname; send back
  the site key and secret key. → [For DNS and Cloudflare admins](For-DNS-and-Cloudflare-Admins#turnstile-widget-captcha)
- [ ] **Infrastructure admin:** outbound HTTPS to `challenges.cloudflare.com`.

**Breached-password check**

- [ ] **Infrastructure admin:** outbound HTTPS to `api.pwnedpasswords.com`.

**Sign-in rate limiting**

- [ ] **Reverse proxy admin:** set the client-IP header on the Supabase rule. → [For reverse proxy admins](For-Reverse-Proxy-Admins#client-ip-header-for-sign-in-rate-limiting)

**Microsoft sign-in**

- [ ] **Identity admin:** an Entra ID app registration with your redirect URI;
  send back the client ID, tenant ID and client secret. → [For identity admins](For-Identity-Admins)

**Windows MDM**

- [ ] **DNS admin:** the MDM hostname, **DNS only** if it is on Cloudflare. → [For DNS and Cloudflare admins](For-DNS-and-Cloudflare-Admins#dns-records)
- [ ] **Reverse proxy admin:** a rule and certificate for the MDM hostname on 443. → [For reverse proxy admins](For-Reverse-Proxy-Admins#the-mdm-hostname)
- [ ] **Infrastructure admin:** TCP 9443 in, all the way to the Sentinel Ops server. → [For infrastructure and network admins](For-Infrastructure-and-Network-Admins#inbound)
- [ ] A certificate for port 9443, **one of**:
  - **Cloudflare admin:** an API token that can edit DNS in the zone. → [For DNS and Cloudflare admins](For-DNS-and-Cloudflare-Admins#api-token-for-windows-mdm-certificates)
  - **Reverse proxy admin:** the paths of the proxy's certificate files for the MDM hostname. → [For reverse proxy admins](For-Reverse-Proxy-Admins#certificate-files-for-the-mdm-port)
- [ ] **Sentinel Ops administrator:** set up **Settings → MDM** and enroll a test PC (after the install). → [For Sentinel Ops administrators](For-Sentinel-Ops-Administrators#windows-mdm)

**Offsite backups**

- [ ] **Storage admin:** a bucket (or NAS share) and credentials for it. → [For storage admins](For-Storage-Admins#backup-storage)

**Logs off the server**

- [ ] **Storage admin:** a BigQuery project and service-account key, or a Postgres
  database URL. → [For storage admins](For-Storage-Admins#log-storage)

## 3. What to have on hand

Fill this in as answers come back. Keep secrets in your team's password manager,
never in chat, e-mail or a ticket; the "Secret" column says which are.

| Item | From | Secret | Used by |
|---|---|---|---|
| Server address, SSH access with `sudo` | Infrastructure | yes | everything |
| Confirmation that outbound access is open | Infrastructure | | `install` |
| Deploy key registered (the private key stays on the server) | Repository | private key | `install` |
| App and Supabase hostnames resolve to the server | DNS | | `domain set` |
| Proxy rules live, certificates issued | Reverse proxy | | `domain status` |
| Turnstile **site key** | Cloudflare | no | `auth enable captcha` |
| Turnstile **secret key** | Cloudflare | **yes** | `auth enable captcha` |
| Entra **Application (client) ID**, **Directory (tenant) ID** | Identity | no | `azure enable` |
| Entra **client secret value**, and its expiry date | Identity | **yes** | `azure enable` |
| SMTP **host**, **port**, **user**, **from address** | Mail admin or provider | no | `smtp enable` |
| SMTP **password or API key** | Mail admin or provider | **yes** | `smtp enable` |
| Outbound access to the SMTP host and port | Infrastructure | | `smtp enable` |
| MDM hostname resolves, DNS only | DNS | | `mdm-proxy enable` |
| Port 9443 reaches the server from outside | Infrastructure | | `mdm-proxy status` |
| Cloudflare **API token** (Edit zone DNS) | Cloudflare | **yes** | `mdm-proxy enable --cloudflare` |
| *or* paths to the MDM certificate and key files | Reverse proxy | key file | `mdm-proxy enable --cert --key` |
| Backup repository URL, e.g. `s3:s3.amazonaws.com/bucket/sentinel-ops` | Storage | | `remote offsite configure` |
| Backup credentials, e.g. `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | Storage | **yes** | `remote offsite configure` |
| Backup **repository password** | you generate it | **yes** | `remote … configure`; needed to restore |
| BigQuery project ID, project number, service-account JSON key | Storage | key: **yes** | `logflare backend bigquery` |
| *or* remote Postgres URL | Storage | **yes** | `logflare backend remote` |

## 4. Order of work

1. [Before you install](Before-You-Install) and [Install](Install). You need the
   server, outbound access and the deploy key. The install asks about Logflare,
   Microsoft sign-in, SMTP and hardening: answer **no** to anything you don't have the
   values for yet, and turn it on later with its own command.
2. [Go live on a domain](Go-Live-on-a-Domain), once DNS and the proxy are ready.
3. Auth email (SMTP), Microsoft sign-in, auth hardening, Windows MDM, offsite backups and the log
   backend, in any order, as their values arrive. Each feature page starts with
   what it needs.
4. Hand over to the Sentinel Ops administrator:
   [For Sentinel Ops administrators](For-Sentinel-Ops-Administrators).

## 5. Things that expire

Put these in a shared calendar, with the person who renews them:

| What | Expires | Who renews | Then run |
|---|---|---|---|
| Entra ID client secret | at the date chosen when it was created (at most 2 years) | Identity admin | `sudo sentinel-ops azure enable` with the new secret |
| Cloudflare API token for MDM | only if a TTL was set on it | Cloudflare admin | `sudo sentinel-ops mdm-proxy enable --cloudflare …` again |
| MDM certificate from the proxy's files | every ~60–90 days (ACME) | automatic on the same server; a copy job if Zoraxy is elsewhere | nothing; `mdm-proxy status` warns when it is close |
| Backup storage credentials | per the storage admin's policy | Storage admin | `sudo sentinel-ops remote <role> configure` |
| BigQuery service-account key | per your Google Cloud policy | Storage admin | `sudo sentinel-ops logflare backend bigquery` |
| SMTP password or API key | per the mail provider's policy, or when rotated | Mail admin | `sudo sentinel-ops smtp enable` with the new password (Auth mail fails until you do) |
| Turnstile secret | only if rotated in Cloudflare | Cloudflare admin | `sudo sentinel-ops auth enable captcha` (password sign-in fails until you do) |

People leave, too: when someone who received a secret leaves, have the owner
rotate it, then run the command in the last column.
