# Auth hardening

Supabase Auth (gotrue) ships permissive: anyone can sign up, six characters is
a password, and self-hosted there is no per-IP rate limit. Five optional
settings tighten that. **All are off by default**; each is asked at install time
and can be changed any time.

| Feature | Name | Needs | Ask |
|---|---|---|---|
| Admin-created accounts only | `signup` | nothing; Microsoft sign-in users must be provisioned first | |
| Strong password policy | `password-policy` | nothing | |
| Reject breached passwords | `hibp` | outbound HTTPS to `api.pwnedpasswords.com` | [Infrastructure admin](For-Infrastructure-and-Network-Admins#outbound) |
| CAPTCHA on sign-in (Cloudflare Turnstile) | `captcha` | a Turnstile **site key** and **secret key**; outbound HTTPS to `challenges.cloudflare.com`; an application that sends the token | [Cloudflare admin](For-DNS-and-Cloudflare-Admins#turnstile-widget-captcha), [Infrastructure admin](For-Infrastructure-and-Network-Admins#outbound) |
| Per-IP rate limiting | `rate-limit` | the proxy sets a client-IP header; port 8000 reachable only through it | [Reverse proxy admin](For-Reverse-Proxy-Admins#client-ip-header-for-sign-in-rate-limiting) |

Send those requests before you sit down to enable the feature: the people who
hold Cloudflare and the proxy are rarely the person running the installer.

```bash
sudo sentinel-ops auth status
sudo sentinel-ops auth enable password-policy
sudo sentinel-ops auth disable captcha
```

`enable`/`disable` save the setting and recreate the `auth` container (and the
frontend, for `captcha`). After editing the `AUTH_*` settings in
`config/installer.env` by hand, run `sudo sentinel-ops repair apply`.

Some protections live in the application, not here: per-account lockout after
repeated failures, password-strength hints, the CAPTCHA widget itself.

## signup: admin-created accounts only

Turns off `POST /auth/v1/signup` for the public key. Admins still create
accounts through the admin API: user management, bulk import, first-admin setup
and agent registration are unaffected.

With [Azure AD](Azure-AD-Sign-In) on, a first-time SSO user without an account
may be refused. Provision them first (e.g. with the employee sync) and test one
SSO sign-in after enabling.

The installer only ever turns sign-up *off*; turning it back on is always an
explicit `auth disable signup`.

**Verify:** a sign-up with the anon key returns `422 signup_disabled`:

```bash
curl -X POST -H "apikey: $ANON_KEY" -H 'Content-Type: application/json' \
  -d '{"email":"x@example.com","password":"Xx1!xxxxxxxx"}' "$SUPABASE_PUBLIC_URL/auth/v1/signup"
```

## password-policy: length and character classes

Minimum length 12 (asked when enabling, never below 6), and lowercase,
uppercase, digits and symbols required. Enforced on every path that sets a
password, including the admin API. Existing passwords keep working until next
changed.

**Verify:** creating a user with `Password1` fails with `weak_password`.

## hibp: reject breached passwords

Checks each new password against [Pwned Passwords](https://haveibeenpwned.com/Passwords)
with k-anonymity: only the first 5 characters of the SHA-1 hash leave the server.
No API key needed.

Before enabling, the installer makes a real lookup (from the `auth` container if
Supabase is running, else from the host) and checks the answer contains a known
hash, so a captive portal's 200 doesn't count. If it fails, the feature is **not
enabled** and the installer says which egress to open. `status` and
`auth status` repeat the check.

By default it **fails open**: if the API can't be reached, the password is
accepted. Choose fail-closed only if nobody setting a password during an outage
is acceptable.

## captcha: Cloudflare Turnstile on sign-in

**Before you start**, have on hand the **site key** and **secret key** of a
Turnstile widget for the application's hostname. Someone with access to the
organisation's Cloudflare account creates it:
[For DNS and Cloudflare admins: Turnstile widget](For-DNS-and-Cloudflare-Admins#turnstile-widget-captcha)
has the steps to send them. Then:

```bash
sudo sentinel-ops auth enable captcha     # asks for the site key and secret key
```

The **secret** goes only to `supabase/.env` (`TURNSTILE_SECRET_KEY`). The
**site key** is public: saved in `installer.env` and passed to the frontend.

**The application must send the token**, or every password sign-in is rejected.
The installer checks whether the deployed application reads
`TURNSTILE_SITE_KEY` and asks for confirmation if it doesn't. gotrue applies the
CAPTCHA to every password grant, browser or not, so check any server-side caller
that signs in with a password first.

Before enabling, the installer sends the secret and a dummy token to
Cloudflare's `siteverify` (from the `auth` container if Supabase is running):

| Answer | Meaning | Result |
|---|---|---|
| `invalid-input-response` | secret valid, dummy token rejected | enabled |
| `invalid-input-secret` | wrong or truncated secret | **not** enabled |
| `result_with_testing_key` | a Cloudflare test secret (no protection) | **not** enabled |
| no answer, or not Cloudflare | no route to Cloudflare | **not** enabled |

`status` and `auth status` repeat the check and warn if password sign-in is being
refused (key rotated in Cloudflare, egress closed).

## rate-limit: per-IP limiting keyed on the real client

Self-hosted gotrue applies **no** per-IP limit unless `GOTRUE_RATE_LIMIT_HEADER`
names a header that carries the client address. With it set, sign-in and token
refresh share a limit of 150 requests per 5 minutes per IP, burst 30 (override
with `AUTH_RATE_LIMIT_TOKEN`); sign-up, OTP and verify have their own.

Use a header only your edge proxy sets. The default is `X-Sentinel-Client-IP`.
Don't use `X-Forwarded-For` (the gateway appends to it, so the first entry is
whatever the client sent) or `X-Real-IP` (older Kong overwrites it with the
proxy's own address, putting every user in one bucket).

Requirements:

1. The proxy **overwrites** the header on every request: see the
   [Zoraxy](Reverse-Proxy#zoraxy) and [nginx](Reverse-Proxy#sign-in-rate-limiting-optional)
   configurations.
2. Port 8000 is reachable only through that proxy, or a client could set the
   header itself.

**Verify:** through the proxy, 30+ rapid failed sign-ins from one address return
`429`.

## How the settings reach gotrue

`signup` is a plain `supabase/.env` setting (`DISABLE_SIGNUP`), which upstream
already wires. The others don't exist in upstream's compose file, so the
installer generates an overlay, `supabase/docker-compose.sentinel-auth.yml`,
registered in `COMPOSE_FILE`. It is rewritten on every install,
`update supabase`, `repair apply` and `auth` run, and deleted when every
overlay-backed feature is off. **Don't edit it.** See
[Design decisions #28](Design-Decisions#28-auth-hardening-ships-as-a-generated-compose-overlay-not-a-compose-patch).
