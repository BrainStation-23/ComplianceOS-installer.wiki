# For DNS and Cloudflare admins

You've been sent this page because someone is setting up **Sentinel Ops** and
needs changes in the domain's DNS or Cloudflare account. Do the sections they
asked for. Each one ends with what to send back.

**Send secrets through your password manager** (a shared vault item or a one-time
share link), never chat, e-mail or a ticket.

Replace `example.com` and the hostnames with the ones you were given.

## DNS records

Records for the hostnames the deployer gives you, all pointing at the same public
address (the server's, or the reverse proxy's if it is on another machine):

| Hostname | Type | Value | Cloudflare proxy status |
|---|---|---|---|
| `app.example.com` | A (or CNAME) | the public address | either |
| `supabase.example.com` | A (or CNAME) | the public address | either; DNS only is simplest |
| `mdm.example.com` (only for Windows MDM) | A (or CNAME) | the public address | **DNS only (grey cloud)** |

**The MDM hostname must be DNS only.** If Cloudflare proxies it, Cloudflare ends
the TLS connection, the PC's certificate never reaches the server, and Windows
PCs can enroll but never check in. Cloudflare also doesn't proxy port 9443.

**The MDM hostname is permanent.** Every enrolled PC remembers it. Changing it
later means enrolling every PC again.

**Send back:** confirmation the records exist.

## Turnstile widget (CAPTCHA)

Sentinel Ops can put a Cloudflare Turnstile CAPTCHA on its sign-in page.

1. In the Cloudflare dashboard, open **Turnstile** (account level, not a zone).
2. **Add widget.**
   - **Widget name:** e.g. `Sentinel Ops sign-in`
   - **Hostnames:** the application hostname, e.g. `app.example.com`. That is
     where the sign-in page and the widget appear.
   - **Widget mode:** *Managed* (recommended).
   - Leave pre-clearance off.
3. **Create.** Cloudflare shows a **Site key** and a **Secret key**.

Don't hand over Cloudflare's published *test* keys: the installer detects them
and refuses, because they give no protection.

**Send back:**

| Item | Secret |
|---|---|
| Site key | no (it is served to browsers) |
| Secret key | **yes** |

**Later:** if you rotate the secret key in Cloudflare, tell the deployer the same
day. Until they enter the new one, every password sign-in is refused.

## API token for Windows MDM certificates

For Windows MDM, the Sentinel Ops server gets its own Let's Encrypt certificate
for the MDM hostname on port 9443. It proves it controls the hostname by creating
a temporary `_acme-challenge` TXT record through the Cloudflare API. That needs
an API token.

The token stays on the server (readable by root only) and is used **every time
the certificate renews, about every 60 days**. If it is revoked or expires,
renewal fails and Windows PCs stop checking in when the certificate runs out.

1. Cloudflare dashboard → **My Profile** → **API Tokens** → **Create Token**.
   (Or **Manage Account → Account API Tokens** if your organisation uses
   account-owned tokens, which survive a person leaving.)
2. Use the **Edit zone DNS** template.
3. **Permissions:** *Zone → DNS → Edit* (from the template).
4. **Zone Resources:** *Include → Specific zone →* the zone of the MDM hostname
   (e.g. `example.com`). Not all zones.
5. **Client IP Address Filtering** (recommended): *Is in* the Sentinel Ops
   server's **outgoing** public IP address. Ask the infrastructure admin if you
   don't know it. The token can then only be used from that server.
6. **TTL:** leave it without an end date, or put the end date in a calendar with
   the deployer (see [Setup checklist: things that expire](Setup-Checklist#5-things-that-expire)).
7. **Continue to summary → Create Token.** Copy it: Cloudflare shows it once.

Also check the MDM hostname's record is **DNS only** ([above](#dns-records)).

**Send back:**

| Item | Secret |
|---|---|
| API token | **yes** |
| The MDM hostname and its zone | no |

**Later:** before revoking or rolling this token, give the deployer a new one;
they apply it with `sentinel-ops mdm-proxy enable --cloudflare` again.

## If your DNS is not on Cloudflare

DNS records work the same on any provider. Turnstile works for any hostname
whatever its DNS (it only needs a Cloudflare account). For the MDM certificate
without Cloudflare, the reverse proxy admin provides certificate files instead:
see [For reverse proxy admins](For-Reverse-Proxy-Admins#certificate-files-for-the-mdm-port).
