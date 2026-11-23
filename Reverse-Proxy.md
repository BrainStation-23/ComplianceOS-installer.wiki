# Reverse proxy

The installer doesn't install or manage the proxy on 443. It gives you two
stable upstreams to point one at. For the whole move to a domain, follow
[Go live on a domain](Go-Live-on-a-Domain); this page has the proxy
configurations and the problems to avoid.

| Upstream | Default | Serves |
|---|---|---|
| Frontend | `127.0.0.1:41820` | the Sentinel Ops application (Node, Nitro SSR) |
| Supabase API | `127.0.0.1:8000` | REST, Auth, Storage, Realtime, Edge Functions, Studio |

`sentinel-ops status` prints both under **URLs**. After setting up any proxy:

```bash
sudo sentinel-ops domain status
```

Under **Uploads** it reports Storage's upload limit, directly and through the
proxy, and pushes one 6 MiB upload chunk through the proxy. A `413` means the
proxy caps request bodies below what App Catalog uploads send.

The examples below are references, not managed files. Use your own hostnames.

## Zoraxy

What we usually run. It needs the least configuration: it streams request
bodies with **no size limit**, upgrades WebSockets (Realtime) on its own, and
sets `X-Forwarded-Proto`, which Storage uses to build upload URLs.

Create two rules with **Create Proxy Rule**:

| Matching Keyword / Domain | Target | Remote Target Require TLS |
|---|---|---|
| `app.example.com` | `127.0.0.1:41820` | off |
| `supabase.example.com` | `127.0.0.1:8000` | off |

Issue certificates under **TLS / SSL certificates** (ACME), and turn on
**Force redirect HTTP request to HTTPS** on the listener.

Leave alone:

- **Don't start Zoraxy with a non-zero `-writetimeout`.** The default, `0`, lets
  long uploads and Realtime connections run as long as they need.
- **Per-rule rate limiting** on the Supabase rule, if you use it, must stay well
  above the upload rate: one request per 6 MiB chunk, plus many small requests
  per page. 100 req/s is a reasonable floor.

For [per-IP sign-in rate limiting](Auth-Hardening#rate-limit-per-ip-limiting-keyed-on-the-real-client),
add a custom header to the Supabase rule (**Edit Custom Header**): direction
*to upstream*, name `X-Sentinel-Client-IP`, value `$remote_ip`. If Zoraxy itself
sits behind another proxy or a CDN, `$remote_ip` is that hop's address: set the
header at the outermost proxy instead.

For [Windows MDM](Windows-MDM), add a third rule for the MDM hostname to the
frontend. Zoraxy never asks for client certificates, which is what enrollment
needs; check-ins get their own port from `sentinel-ops mdm-proxy`.

## nginx

```nginx
server {
    listen 443 ssl http2;
    server_name app.example.com;

    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:41820;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 443 ssl http2;
    server_name supabase.example.com;

    ssl_certificate     /etc/letsencrypt/live/supabase.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/supabase.example.com/privkey.pem;

    # Storage enforces its own limit (4 GiB); nginx's 1 MB default would
    # refuse the first 6 MiB upload chunk with a 413.
    client_max_body_size 0;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # HTTP/1.1 is required by the gateway, and Realtime uses WebSockets.
        proxy_http_version 1.1;
        proxy_set_header Upgrade    $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 3600s;
    }

    # Resumable (TUS) uploads: stream each chunk instead of spooling it to disk.
    location /storage/v1/upload/resumable {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_request_buffering off;
        proxy_send_timeout 300s;
        proxy_read_timeout 300s;
    }
}
```

### Sign-in rate limiting (optional)

Pairs with `sentinel-ops auth enable rate-limit`. The header must be set with
`proxy_set_header`, which **overwrites** whatever the client sent. A second,
coarser limit on the password-grant endpoint at the edge costs nothing:

```nginx
# http {} context
limit_req_zone $binary_remote_addr zone=auth_token:10m rate=10r/m;

# inside the supabase.example.com server {} block
    proxy_set_header X-Sentinel-Client-IP $remote_addr;   # in location / too

    location = /auth/v1/token {
        limit_req zone=auth_token burst=5 nodelay;
        limit_req_status 429;
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Host                 $host;
        proxy_set_header X-Real-IP            $remote_addr;
        proxy_set_header X-Forwarded-For      $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto    $scheme;
        proxy_set_header X-Sentinel-Client-IP $remote_addr;
    }
```

`/auth/v1/token` also serves session refreshes, so leave headroom for several
users behind one NAT.

## Caddy

```caddyfile
app.example.com {
    reverse_proxy 127.0.0.1:41820
    encode gzip zstd
}

supabase.example.com {
    reverse_proxy 127.0.0.1:8000
    encode gzip zstd
}
```

No request body limit by default. If you add `request_body { max_size … }`, keep
it at or above Storage's limit (`4GB`).

## Traefik (file provider)

```yaml
http:
  routers:
    sentinel-app:
      rule: "Host(`app.example.com`)"
      service: sentinel-app
      tls:
        certResolver: letsencrypt
    sentinel-supabase:
      rule: "Host(`supabase.example.com`)"
      service: sentinel-supabase
      tls:
        certResolver: letsencrypt
  services:
    sentinel-app:
      loadBalancer:
        servers:
          - url: "http://127.0.0.1:41820"
    sentinel-supabase:
      loadBalancer:
        servers:
          - url: "http://127.0.0.1:8000"
```

No request body limit by default. A `buffering` middleware on the Supabase
router must allow at least one 6 MiB chunk in `maxRequestBodyBytes`, or leave
buffering off that router.

## Things that will bite you

**WebSockets.** Realtime needs `Upgrade`/`Connection` headers and a long read
timeout. Without them Realtime silently fails while everything else looks fine.

**Upload size.** App Catalog installers are uploaded in 6 MiB chunks, so the
proxy must accept a ~7 MiB request body. nginx defaults to 1 MB and answers with
a confusing HTML 413. Separately, Storage has its own limit: upstream ships 50
MiB, the installer raises it to 4 GiB (`STORAGE_FILE_SIZE_LIMIT`, applied with
`sentinel-ops repair apply`). `status` shows the limit Storage advertises;
`domain status` tests the proxy.

**nginx must speak HTTP/1.1 to Supabase.** nginx proxies with HTTP/1.0 unless
told otherwise, and current Supabase releases put Envoy in front, which answers
HTTP/1.0 with `426 Upgrade Required` on every route. Keep
`proxy_http_version 1.1;` in every `location` that points at port 8000.

**Slow uplinks.** The gateway gives each Storage request 30 seconds, so a 6 MiB
chunk needs roughly 2 Mbit/s of upload bandwidth.

**URLs come from runtime settings.** The hostnames must match
`SUPABASE_PUBLIC_URL` and `SITE_URL`. Changing a hostname needs the containers
restarted with the new values ([Change configuration](Change-Configuration)),
not just the proxy reloaded.

**TLS offloading in front of the proxy.** A load balancer that terminates TLS
before your proxy hides the PC's client certificate, and Windows MDM check-ins
fail.

**Don't expose Logflare.** Its dashboard has no authentication. Port 4000 is not
published; keep it that way.

**Studio** is reached through the Supabase hostname, behind HTTP basic auth
(`DASHBOARD_USERNAME`/`DASHBOARD_PASSWORD`, see `sentinel-ops credentials`).
Consider restricting it by IP at the proxy too.
