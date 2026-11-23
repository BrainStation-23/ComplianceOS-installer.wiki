# For reverse proxy admins

You've been sent this page because someone is setting up **Sentinel Ops** behind
your reverse proxy. It needs two rules (three for Windows MDM) and certificates.
The steps are written for **Zoraxy**; for nginx, Caddy or Traefik see the worked
configurations on [Reverse proxy](Reverse-Proxy).

Replace the hostnames with the ones you were given. The upstream addresses below
assume the proxy runs on the same machine as Sentinel Ops; if not, use the
Sentinel Ops server's address and ask the deployer to run
`sentinel-ops network enable`.

## The app and Supabase hostnames

**Create Proxy Rule** twice:

| Matching Keyword / Domain | Target | Remote Target Require TLS |
|---|---|---|
| `app.example.com` | `127.0.0.1:41820` | off |
| `supabase.example.com` | `127.0.0.1:8000` | off |

Then:

1. **TLS / SSL certificates:** issue an ACME certificate for each hostname.
2. Turn on **Force redirect HTTP request to HTTPS** on the listener.

Leave alone:

- **No request body limit.** File uploads arrive in 6 MiB chunks; App Catalog
  installers can be gigabytes in total. Zoraxy has no limit by default.
- **Don't set a non-zero `-writetimeout`** when starting Zoraxy. Long uploads and
  live (WebSocket) connections need it unlimited.
- **Per-rule rate limiting** on the Supabase rule, if you use it, must stay well
  above 100 requests per second.

**Send back:** confirmation that both rules and certificates are live. The
deployer checks uploads through the proxy with `sentinel-ops domain status`.

## Client-IP header for sign-in rate limiting

Only if the deployer is turning on sign-in rate limiting. On the
`supabase.example.com` rule, **Edit Custom Header**:

| Direction | Name | Value |
|---|---|---|
| To upstream | `X-Sentinel-Client-IP` | `$remote_ip` |

If Zoraxy itself sits behind another proxy, load balancer or CDN, `$remote_ip`
is that hop's address, so every user would share one limit. Set the header at the
outermost proxy instead, and tell the deployer.

**Send back:** confirmation.

## The MDM hostname

Only for Windows MDM. Windows PCs use one hostname on two ports:

- **443, through you:** discovery, sign-in and enrollment. Add a third rule:

  | Matching Keyword / Domain | Target | Remote Target Require TLS |
  |---|---|---|
  | `mdm.example.com` | `127.0.0.1:41820` (the same as the app) | off |

  and issue an ACME certificate for it. **Never require or request client
  certificates on this hostname**: Windows can't enroll if asked for one.
  Without this rule, Zoraxy answers with its self-signed certificate and Windows
  shows "Website certificate problem".

- **9443, not through you:** check-ins go straight to a small proxy the installer
  runs on the Sentinel Ops server, which asks for the PC's certificate.
  - Zoraxy on the **same** server: nothing to do.
  - Zoraxy on **another machine that holds the public address**: add a
    **Stream Proxy** rule, TCP, listening on 9443, to the Sentinel Ops server's
    9443. It only passes the connection through; Zoraxy must not decrypt it.

**Send back:** confirmation that the MDM rule and certificate are live.

## Certificate files for the MDM port

Only for Windows MDM, and only when the Cloudflare API token method isn't used
(e.g. DNS isn't on Cloudflare). The installer's MDM proxy reuses **your**
certificate for the MDM hostname.

Zoraxy keeps it as:

```
<zoraxy>/conf/certs/mdm.example.com.pem
<zoraxy>/conf/certs/mdm.example.com.key
```

- Zoraxy on the **same server**: send the full paths (on the host, if Zoraxy runs
  in Docker). The installer copies them and picks up renewals daily.
- Zoraxy on **another machine**: set up a scheduled copy of both files to the
  Sentinel Ops server (e.g. daily `scp` to a root-only directory), and send the
  destination paths. Zoraxy renews about every 60 days; if the copy stops, PCs
  stop checking in when the old certificate expires.

**Send back:** the two paths (the `.key` is secret: send the path, never the
file's contents).
