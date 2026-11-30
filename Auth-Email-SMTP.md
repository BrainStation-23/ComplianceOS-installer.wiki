# Auth email (SMTP)

Supabase Auth sends mail for sign-up confirmation, password recovery, invites
and email changes. Out of the box it has nowhere to send it: upstream's
`supabase/.env` points at a placeholder server (`supabase-mail`) that does not
exist. Choose one of two modes:

| Mode | What happens | Use it when |
|---|---|---|
| **SMTP** | Auth mails through your provider. New accounts must click a confirmation link. | Production, or any install users reach from outside the LAN |
| **Autoconfirm** (default) | No mail is sent. New accounts are active immediately. Password recovery and invites **do not work**. | LAN installs, first-boot testing, or while waiting for SMTP credentials |

With autoconfirm on, anyone who can reach the sign-up form gets an active
account under any address, without proving they own it. Once the install is
reachable beyond a trusted network, configure SMTP or turn on
[`signup` hardening](Auth-Hardening#signup-admin-created-accounts-only).

## What you need

From whoever runs your mail (or your provider, e.g. SendGrid, Amazon SES,
Microsoft 365, Mailgun):

- SMTP **host** and **port** (usually `587`)
- SMTP **user** and **password or API key**: a secret, sent through a password manager
- A **from address** the provider is allowed to send as, e.g.
  `noreply@example.com`. Its domain needs the provider's SPF/DKIM records, or
  mail lands in spam.

The server needs outbound access to that host and port. Ask Infrastructure to
open it if outbound traffic is filtered.

## Set it up

The installer asks at install time. Answer **no** if you don't have the values
yet: autoconfirm is offered next, and you can switch to SMTP later.

```bash
sudo sentinel-ops smtp enable     # asks host, port, user, password, from address, sender name
sudo sentinel-ops smtp status
```

`enable` turns autoconfirm **off** (real confirmation mails from now on) and
recreates only the `auth` service. Run it again to change any value: the
current values are the defaults, and a blank password keeps the one already
configured.

Test it: on the sign-in page, request a password reset for an existing account
and check that the mail arrives. Its links use `SITE_URL` and
`API_EXTERNAL_URL`, so test after [going live on a domain](Go-Live-on-a-Domain).

## Other commands

| Command | Does |
|---|---|
| `smtp status` | Mode, server, from address, autoconfirm (also in `sentinel-ops status`) |
| `smtp disable` | Back to the placeholder server; asks whether to turn autoconfirm on (recommended). The stored password is removed, so re-enabling asks for it again. |
| `smtp autoconfirm on\|off` | Toggle autoconfirm alone. `off` without SMTP means sign-up confirmations can't be delivered. |

All of these are also under **Auth email** in the `sentinel-ops` menu.

## Where the settings live

| Setting | Where |
|---|---|
| `ENABLE_SMTP`, `ENABLE_EMAIL_AUTOCONFIRM`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_ADMIN_EMAIL`, `SMTP_SENDER_NAME` | `config/installer.env` (not secret) |
| The same keys, which Auth reads as `GOTRUE_SMTP_*` and `GOTRUE_MAILER_AUTOCONFIRM` | `supabase/.env` |
| `SMTP_PASS` | `supabase/.env` **only**. Entered with echo off, never logged. |

A password containing `$`, `#` or spaces is single-quoted in `supabase/.env` so
Docker Compose takes it literally. A password containing a single quote (`'`)
is refused; generate another one.

`update supabase` re-applies these settings, and re-running `install` keeps
them: every prompt defaults to what's configured now.

Installs that set SMTP by editing `supabase/.env` by hand before this feature
existed are detected: the installer reads the server and autoconfirm setting
from `.env` and keeps them rather than resetting to the placeholder.

## If it goes wrong

| What you see | Do |
|---|---|
| No mail arrives, nothing in spam | `sudo sentinel-ops logs supabase` and look at the `auth` container for SMTP errors. A timeout means the port is blocked outbound; an auth error means the user or password is wrong: `smtp enable` again. |
| Mail goes to spam | The from address's domain lacks the provider's SPF/DKIM records. |
| Links in the mail point to the wrong host or a LAN IP | `SITE_URL` / `API_EXTERNAL_URL` are wrong: [Go live on a domain](Go-Live-on-a-Domain). |
| "Error sending confirmation email" on sign-up | Autoconfirm is off and SMTP isn't working: fix SMTP, or `sudo sentinel-ops smtp autoconfirm on`. |
| Password reset or invite fails while sign-up works | SMTP isn't configured. Autoconfirm only skips confirmation mails; recovery and invites always need SMTP. |
