# Go live on a domain

A fresh install answers on the LAN over plain HTTP. To serve it under real
hostnames with TLS you need DNS, a reverse proxy, and the installer told about
the new URLs. Moving is a config change and a restart: no reinstall, no
rebuild, no data loss.

The installer never runs the proxy on 443 for you. TLS and routing belong to the
host (see [Design decisions #7](Design-Decisions#7-no-reverse-proxy-is-installed)).
We usually run **Zoraxy**.

The usual layout is two hostnames:

| Hostname | Upstream | Serves |
|---|---|---|
| `app.example.com` | `127.0.0.1:41820` | the Sentinel Ops frontend |
| `supabase.example.com` | `127.0.0.1:8000` | the Supabase API: REST, Auth, Storage, Realtime, Edge Functions, Studio |

## Steps

Two of these steps belong to other people. Ask early, with their pages:
the [DNS admin](For-DNS-and-Cloudflare-Admins#dns-records) for the records, and
the [reverse proxy admin](For-Reverse-Proxy-Admins#the-app-and-supabase-hostnames)
for the rules and certificates. The
[infrastructure admin](For-Infrastructure-and-Network-Admins#inbound) opens 443
and 80 if they aren't already.

1. **DNS.** Point both hostnames at the server's public address (DNS admin).

2. **Move the site to the domain.**

   ```bash
   sudo sentinel-ops domain set app.example.com
   ```

   This sets `SITE_URL` (and the other two URLs, see step 3) to
   `https://app.example.com`, adds it to `ADDITIONAL_REDIRECT_URLS` so sign-in
   redirects keep working, sets `APP_BIND=127.0.0.1` (with a proxy in front, the
   frontend no longer needs to be on the network), closes the LAN firewall
   rules, and restarts Kong, Auth and the frontend.

3. **Point the API at its own hostname.** `domain set` puts all three URLs on
   the one hostname you give it. With the two-hostname layout above, the API
   URLs must name the Supabase hostname instead. Edit
   `config/installer.env`:

   ```
   SUPABASE_PUBLIC_URL=https://supabase.example.com
   API_EXTERNAL_URL=https://supabase.example.com
   SITE_URL=https://app.example.com
   ```

   and apply it:

   ```bash
   sudo sentinel-ops network disable
   ```

   With the frontend already on loopback this changes no binding. It rewrites
   `supabase/.env` from `installer.env` and restarts Kong, Auth and the
   frontend, so all of them use the new URLs.

4. **Configure the proxy** (reverse proxy admin) with the two rules from the table. Worked
   configurations for Zoraxy, nginx, Caddy and Traefik are on the
   [Reverse proxy](Reverse-Proxy) page. Read its
   [things that will bite you](Reverse-Proxy#things-that-will-bite-you) whichever
   proxy you use.

5. **Check it.**

   ```bash
   sudo sentinel-ops domain status
   sudo sentinel-ops status
   ```

   `domain status` shows the active mode (loopback, LAN or domain), and under
   **Uploads** pushes one 6 MiB upload chunk through the proxy. A `413` there
   means the proxy caps request bodies too low for App Catalog uploads.

   Then sign in at `https://app.example.com`, open a page with live data
   (Realtime uses WebSockets) and upload a file.

## If the proxy runs somewhere else

- **On another machine:** the frontend must listen on the network.
  `sudo sentinel-ops network enable` binds it to every interface and opens its
  port to private address ranges in `ufw`/`firewalld` if one is active. If no
  firewall is enforcing anything, firewall the port yourself. `network enable`
  keeps URLs that already point at a domain.
- **In a Docker container on this host:** connect the proxy container to the
  Supabase network and use container names as upstreams:

  ```bash
  docker network connect "$(docker inspect -f \
    '{{range $k,$v := .NetworkSettings.Networks}}{{$k}}{{end}}' supabase-db)" my-proxy
  ```

  Upstreams: `sentinel-ops-frontend:41820` and `kong:8000`.

## Network modes

```bash
sudo sentinel-ops network status     # which mode is active, and the firewall
sudo sentinel-ops network enable     # frontend on every interface, ports open to private ranges
sudo sentinel-ops network disable    # frontend on loopback only
```

Both rewrite the URLs Supabase uses and restart Kong, Auth and the frontend.
Supabase's gateway always binds every interface (upstream's compose file), so
the firewall is what keeps port 8000 private in every mode.

## Related

- Windows PCs managed through MDM need a hostname and a second port of their own:
  [Windows MDM](Windows-MDM).
- Per-IP sign-in rate limiting needs the proxy to set a header:
  [Auth hardening](Auth-Hardening#rate-limit-per-ip-limiting-keyed-on-the-real-client).
