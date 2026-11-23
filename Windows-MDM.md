# Windows MDM

Sentinel Ops can manage Windows PCs through Windows' own device management
(MDM): enforce settings such as BitLocker or the firewall, restart or wipe a PC,
read its inventory. No Microsoft account or licence is involved; PCs talk to
this server directly.

This page is for whoever runs the server: what has to be reachable, a message to
send IT, the commands, and how to check it. Enrolling PCs and building profiles
is covered in the application's own documentation.

## How it works, in one paragraph

An enrolled PC proves who it is at every check-in with a **client
certificate**, so whatever receives check-ins must ask for that certificate and
pass it on. A PC that isn't enrolled yet has none, and Windows refuses to enroll
(`0x80192F0C`) wherever it is asked for one. TLS is negotiated before the request
path is known, so one port can't do both. So: Zoraxy keeps port **443** for
everything, enrollment included, and never asks for certificates; a small proxy
run by this installer listens on a second port, **9443**, for check-ins only.
PCs use the same hostname for both.

```
                      ┌─ port 443  → Zoraxy (unchanged)        → Sentinel Ops
 Windows PC ──────────┤              discovery, sign-in, enrollment,
 mdm.example.com      │              certificate renewal, the console
                      └─ port 9443 → MDM proxy (this installer) → Sentinel Ops
                                     check-ins (asks for the PC's certificate)
```

This holds whatever proxy runs on 443: even nginx or Caddy, which *can* request
client certificates, must not on the MDM hostname.

## Before you start: who provides what

Windows MDM needs something from four other roles. Send these requests first,
with the linked page; each says what to do and what to send back. Then set it up
when everything on the right is on hand.

| Role | They do | You get | Their page |
|---|---|---|---|
| DNS admin | a record for the MDM hostname, **DNS only** (grey cloud) on Cloudflare | the hostname resolves | [DNS records](For-DNS-and-Cloudflare-Admins#dns-records) |
| Reverse proxy admin | a rule and ACME certificate for the MDM hostname on 443, to the frontend | Zoraxy serves the hostname with a trusted certificate | [The MDM hostname](For-Reverse-Proxy-Admins#the-mdm-hostname) |
| Infrastructure admin | TCP 9443 in, all the way to the Sentinel Ops server | port 9443 reachable from outside | [Inbound](For-Infrastructure-and-Network-Admins#inbound) |
| **Either** Cloudflare admin | an API token with *Zone → DNS → Edit* on the zone | the **API token** (secret) | [API token](For-DNS-and-Cloudflare-Admins#api-token-for-windows-mdm-certificates) |
| **or** Reverse proxy admin | the proxy's certificate files for the MDM hostname, on this server | two **file paths** | [Certificate files](For-Reverse-Proxy-Admins#certificate-files-for-the-mdm-port) |
| Sentinel Ops administrator | **Settings → MDM** in the console, then a test PC | the console shows the check-in address with `:9443` | [Windows MDM](For-Sentinel-Ops-Administrators#windows-mdm) |

Use the Cloudflare token if the domain's DNS is on Cloudflare: the server then
gets and renews its own certificate, and nothing is copied between machines. The
token stays on the server and is used at every renewal, so it must not be revoked.

When Zoraxy and Sentinel Ops run on the same server (the usual case), nothing is
added to Zoraxy for port 9443: those connections never go through it.

## Set it up

Three parts have to be done, by different people: the proxy rule on 443, the MDM
proxy on 9443, and the console settings. Each looks finished on its own, and
missing any one breaks enrollment or check-ins. Use the same port everywhere.

1. **Update** the installer and the application (the console needs the MDM port
   setting):

   ```bash
   sudo sentinel-ops self-update
   sudo sentinel-ops update app
   ```

2. **Check the proxy rule on 443** is in place (the reverse proxy admin's part):
   the first `openssl` line in [check it from outside](#check-it-from-outside)
   must show your hostname and a trusted certificate, not `Zoraxy Self-host`.
   The certificate from step 3 only covers port 9443; two certificates for one
   name is normal.

3. **Start the MDM proxy.** With the Cloudflare API token (it asks for it; never
   pass it as an option):

   ```bash
   sudo sentinel-ops mdm-proxy enable --port 9443 --cloudflare --domain mdm.example.com
   ```

   Or with the proxy's certificate files:

   ```bash
   sudo sentinel-ops mdm-proxy enable --port 9443 \
     --cert /path/to/zoraxy/conf/certs/mdm.example.com.pem \
     --key  /path/to/zoraxy/conf/certs/mdm.example.com.key
   ```

   It checks the certificate and key belong together and haven't expired, opens
   the port in the server's firewall, and starts the proxy. A daily timer renews
   the Let's Encrypt certificate, or picks up the proxy's renewed files. `--email`
   gives Let's Encrypt an address for notices. Unattended, pass the token in the
   environment:
   `sudo CLOUDFLARE_API_TOKEN=... sentinel-ops -y mdm-proxy enable --cloudflare --domain mdm.example.com`.

4. **Check it**, then [from outside](#check-it-from-outside):

   ```bash
   sudo sentinel-ops mdm-proxy status    # every line green
   ```

   It should show the proxy running, the certificate valid, client certificates
   requested, and `/ManagementServer/MDM.svc` answering 401 without a
   certificate (the request reached the app with the proxy secret). It also
   prints the port the console must show.

5. **Hand over to the Sentinel Ops administrator** with the hostname and port.
   They set **Settings → MDM** (Windows device CA, MDM hostname, MDM port) and
   enroll one test PC: [For Sentinel Ops administrators](For-Sentinel-Ops-Administrators#windows-mdm).
   The port must be set **before** PCs enroll: a PC keeps the check-in address it
   enrolled with. Roll out only once the test PC shows a **last check-in**.

### Check it from outside

From a machine **not** on the server's network (a laptop on a phone hotspot;
Git Bash on Windows has `openssl`):

```bash
H=mdm.example.com
# 443 (Zoraxy): expect your hostname, issued by Let's Encrypt, "Verify return code: 0 (ok)"
echo | openssl s_client -connect $H:443  -servername $H 2>&1 | grep -E "^ *0 s:|i:|Verify return"
# 9443 (the MDM proxy): the same
echo | openssl s_client -connect $H:9443 -servername $H 2>&1 | grep -E "^ *0 s:|i:|Verify return"
# discovery through Zoraxy: expect 200, not a redirect
curl -s -o /dev/null -w "%{http_code}\n" https://$H/EnrollmentServer/Discovery.svc
# check-ins through the MDM proxy: expect 401
curl -s -X POST -o /dev/null -w "%{http_code}\n" https://$H:9443/ManagementServer/MDM.svc
```

| You get | It means |
|---|---|
| `CN=Zoraxy Self-host`, "self-signed certificate" on 443 | Zoraxy has no rule or certificate for this hostname: [the reverse proxy admin](For-Reverse-Proxy-Admins#the-mdm-hostname) |
| A 3xx from `Discovery.svc` | Same: Zoraxy sends the hostname to its default site |
| A certificate for a **different** hostname on either port | That port leads to another installation (e.g. staging) |
| No connection on 9443 | The proxy isn't running, or the port isn't forwarded or allowed |
| `503` from `MDM.svc` | The app has no proxy secret yet: `sudo sentinel-ops update app` |

## Common mistakes

- **No Zoraxy rule for the MDM hostname.** The app works, the MDM proxy is green,
  the console is set up, but nothing on 443 knows `mdm.example.com`. Zoraxy
  answers with its self-signed certificate and Windows shows "Website
  certificate problem". Add the rule and its certificate.
- **Thinking the installer's certificate covers 443.** It covers 9443 only.
- **Different ports in the console and the installer** (or a typo: `9433` for
  `9443`). PCs enroll and never check in. `mdm-proxy status` prints the port the
  console must show.
- **Two installations behind one public address** (staging and production). 443
  can be shared (Zoraxy routes by hostname); the MDM port can't, because the MDM
  proxy ends TLS itself. Give each its own port (e.g. 9443 and 9444), its own
  forward, and that port in its own console.
- **Port open on the server but not on the way in.** The installer opens
  ufw/firewalld only. The router forward, cloud security group or Zoraxy Stream
  Proxy is still needed.
- **The MDM hostname proxied through Cloudflare** (orange cloud). Cloudflare
  ends TLS, the PC's certificate never arrives, and 9443 isn't reachable through
  Cloudflare at all. Set it to **DNS only**. Only the app hostname may be proxied.
- **Setting the MDM port after PCs enrolled.** Those PCs keep the old address
  and must enroll again.
- **Testing from inside the office.** Many routers don't loop traffic for their
  own public address back in. Test from a phone hotspot.
- **Reading "We couldn't auto-discover a management endpoint" as the error.**
  It's normal when the e-mail domain has no `EnterpriseEnrollment` DNS record.
  Enter `https://mdm.example.com/EnrollmentServer/Discovery.svc` in the field it
  shows.

## When something is wrong

| What you see | Likely cause | Do |
|---|---|---|
| Windows: "Website certificate problem" while enrolling | 443 serves an untrusted certificate for the MDM hostname, usually Zoraxy's default | Ask [the reverse proxy admin](For-Reverse-Proxy-Admins#the-mdm-hostname) for the rule, then check from outside |
| Windows: `0x80192F0C` while enrolling | Something on 443 asks for a client certificate on the MDM hostname | Turn that off on 443 |
| PCs enroll, console says none has checked in | MDM port not set in the console, or 9443 doesn't reach the server | Check **Settings → MDM** shows `:9443`; check from outside |
| `mdm-proxy status`: "Reaches the app: 503" | No proxy secret in the app yet | `sudo sentinel-ops update app` |
| `mdm-proxy status`: certificate expires soon | Zoraxy's files aren't renewing or the copy stopped; or Cloudflare renewal fails | Fix the renewal or copy, then `sudo sentinel-ops mdm-proxy sync-cert`; for Cloudflare read `sentinel-ops logs installer` |
| `enable --cloudflare`: "Let's Encrypt did not issue the certificate" | The token can't edit DNS in that zone, or expired | Check the token's zone, permission and IP filter |
| `enable`: "the key does not belong to the certificate" | `.pem` and `.key` from different hostnames or renewals | Use the pair from the same Zoraxy certificate |
| Laptops on hotel or guest Wi-Fi stop checking in | That network allows only 80 and 443 out | Nothing; they catch up on a normal network. The agent keeps working. |
| You moved the port | PCs keep the old address | Enroll them again |

Turn it off: `sudo sentinel-ops mdm-proxy disable`, then clear the MDM port in
the console.

## Certificates for port 9443

PCs check the MDM proxy's certificate like any HTTPS site, so it must be a
public certificate for the MDM hostname.

**Let's Encrypt through Cloudflare DNS** (`--cloudflare`). The installer runs
certbot in a pinned container (nothing installed on the server), proves control
of the hostname with a temporary TXT record through the Cloudflare API, and
renews 30 days before expiry. No port has to reach the server for that, so it
works wherever Zoraxy runs.

- Token: Cloudflare, **My Profile → API Tokens → Create Token → Edit zone DNS**,
  limited to the one zone. It can change any record in that zone, so also limit
  it to the server's outgoing IP (**Client IP Address Filtering**). Kept in
  `config/mdm-proxy/cloudflare.ini`, root-only, removed on `mdm-proxy disable`.
- The MDM record must be **DNS only** (grey cloud).

**Zoraxy's certificate files** (`--cert`/`--key`). The installer copies them,
and the daily timer copies them again after Zoraxy renews. From another machine,
something has to copy the files over first.

## Your own listener on the MDM port

Instead of the installer's proxy, any server that can **request** (not require) a
client certificate and forward it works. It must:

1. **Request** a client certificate but neither require nor verify it: the
   application checks it against its own Windows device CA.
2. **Forward** it in `X-Client-Cert`, with the **proxy secret** in
   `X-MDM-Proxy-Secret`. The app trusts the certificate header only alongside
   the secret.
3. **Set** both headers itself, never pass through what a client sent.
4. Answer `/ManagementServer/MDM.svc` only.

The secret is generated on the first install or update that starts the frontend
and kept in `supabase/.env`:

```bash
sudo sentinel-ops credentials --show     # "Windows MDM (reverse proxy)"
```

Different header names: set `MDM_CLIENT_CERT_HEADER` and `MDM_PROXY_SECRET_HEADER`
in `config/installer.env` and run `sentinel-ops update app`.

nginx:

```nginx
server {
    listen 9443 ssl;
    server_name mdm.example.com;
    ssl_certificate     /etc/letsencrypt/live/mdm.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/mdm.example.com/privkey.pem;

    # ask for the PC's certificate, but don't verify it here
    ssl_verify_client optional_no_ca;

    location = /ManagementServer/MDM.svc {
        proxy_pass http://127.0.0.1:41820;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Client-Cert $ssl_client_escaped_cert;
        proxy_set_header X-MDM-Proxy-Secret "<proxy secret>";
    }
    location / { return 404; }
}
```

Caddy:

```caddy
mdm.example.com:9443 {
    tls {
        client_auth {
            mode request
        }
    }
    handle /ManagementServer/MDM.svc {
        reverse_proxy 127.0.0.1:41820 {
            header_up X-Client-Cert {http.request.tls.client.certificate_der_base64}
            header_up X-MDM-Proxy-Secret "<proxy secret>"
        }
    }
    handle {
        respond 404
    }
}
```

The app accepts the certificate as URL-encoded PEM (nginx), PEM on one line, or
base64 DER (Caddy).

## Questions IT may ask

- **Why not port 443 for everything?** Check-ins need the server to ask for the
  PC's certificate; enrolling needs it not to. TLS is set up before the server
  knows which a connection is for. A second port changes nothing about the
  existing setup.
- **Is 9443 exposed to everything?** Only the check-in path answers; everything
  else gets 404, and every check-in needs a certificate this server issued to
  that PC.
- **Does anything decrypt traffic in between?** No. The MDM proxy is where TLS
  ends for 9443, as Zoraxy is for 443.
- **Can it be another port?** Yes: `--port`, and the same port in the console.
  Not 443, 8000 or the app's own port. 9443 is also Portainer's default; pick
  another if the server runs Portainer. Moving it later means
  `mdm-proxy enable --port <new>`, the console, the network rules, and
  re-enrolling PCs.
- **Does the Sentinel Ops agent need 9443?** No. Only Windows' own MDM client
  uses it.
