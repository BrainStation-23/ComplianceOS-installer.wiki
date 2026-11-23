# Azure AD sign-in

Adds Microsoft Entra ID (Azure AD) as a sign-in provider. Off by default.

## Set it up

1. **Get the redirect URI** to register:

   ```
   <API_EXTERNAL_URL>/auth/v1/callback
   ```

   e.g. `https://supabase.example.com/auth/v1/callback`. `sentinel-ops azure
   status` prints the current value. Set your [domain](Go-Live-on-a-Domain)
   first: the URI follows `API_EXTERNAL_URL`.

2. **Register an app in Entra ID** (App registrations → New registration) with
   that redirect URI (platform: Web). Note its **Application (client) ID** and
   **Directory (tenant) ID**, and create a **client secret**.

3. **Enable it** (the installer also asks at install time):

   ```bash
   sudo sentinel-ops azure enable     # asks for client ID, secret, tenant ID
   sudo sentinel-ops azure status
   ```

   Give the tenant ID to restrict sign-in to your own directory. Without it,
   sign-in uses Microsoft's multi-tenant `common` endpoint.

   `enable` restarts only the `auth` service.

4. **Test** one sign-in with a Microsoft account. If
   [`signup` hardening](Auth-Hardening#signup-admin-created-accounts-only) is on,
   provision the user first.

Turn it off with `sudo sentinel-ops azure disable`.

## Where the settings live

| Setting | Where |
|---|---|
| `ENABLE_AZURE_AD`, `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` | `config/installer.env` (not secret) |
| `AZURE_ENABLED`, `AZURE_CLIENT_ID`, `AZURE_URL` (`https://login.microsoftonline.com/<tenant>`) | `supabase/.env` |
| `AZURE_SECRET`, the client secret | `supabase/.env` **only**. Entered with echo off, never logged. |

## How it works

Upstream ships the Azure settings commented out in `docker-compose.yml`, so
setting `.env` alone does nothing. The installer uncomments the
`GOTRUE_EXTERNAL_AZURE_*` lines in the `auth` service, adds the
`GOTRUE_EXTERNAL_AZURE_URL` line upstream doesn't ship (that's how a tenant is
set), and fixes upstream's redirect path from `/callback` to `/auth/v1/callback`
(the gateway only routes the latter). It is the one place the installer edits
upstream's compose file. `update supabase` replaces that file, so the wiring is
re-applied after every Supabase update.

## If it goes wrong

| What you see | Do |
|---|---|
| Sign-in redirects, then fails immediately | Redirect URI mismatch. It must equal `<API_EXTERNAL_URL>/auth/v1/callback` exactly (scheme, no trailing slash). Installs enabled before the path was corrected still use the old one: `sudo sentinel-ops repair apply`, then update the URI in Entra ID. |
| Works for some accounts and not others | No tenant set, so the `common` endpoint is used. `azure enable` again with the tenant ID. |
| "This Supabase release's docker-compose.yml has no Azure AD wiring to enable" | Upstream restructured its compose file. `.env` is right; the compose lines need adding by hand for this release. |
| Nothing happens after `azure enable` | `sudo sentinel-ops logs supabase` for the `auth` container; `status` shows whether Auth is healthy. |
| First-time SSO user refused | `signup` hardening is on and the user has no account yet. Provision them first. |
