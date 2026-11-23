# For identity admins

You've been sent this page because someone wants users to sign in to
**Sentinel Ops** with their Microsoft work accounts. That needs an app
registration in Microsoft Entra ID (Azure AD).

You need the **redirect URI** from the deployer before you start. It looks like
`https://supabase.example.com/auth/v1/callback`: the Sentinel Ops API hostname
followed by `/auth/v1/callback`. It must match character for character, with no
trailing slash.

## Register the application

1. **Entra admin center** → **Identity** → **Applications** → **App
   registrations** → **New registration**.
2. **Name:** e.g. `Sentinel Ops`. Users see it on the consent screen.
3. **Supported account types:** *Accounts in this organizational directory only*
   (single tenant), unless the decision owner asked for more.
4. **Redirect URI:** platform **Web**, the URI from the deployer.
5. **Register.**
6. On the **Overview** page, copy:
   - **Application (client) ID**
   - **Directory (tenant) ID**

## Create a client secret

1. **Certificates & secrets** → **Client secrets** → **New client secret**.
2. **Description:** e.g. `sentinel-ops prod`. **Expires:** per your policy (at
   most 24 months).
3. **Add.** Copy the **Value** column, not the *Secret ID*. It is shown once.
4. **Write down the expiry date.** When it passes, Microsoft sign-in stops
   working for everyone.

## Permissions

The default delegated permission, **Microsoft Graph → User.Read**, is enough:
Sentinel Ops only needs the user's name and e-mail. If your tenant requires admin
consent, **Grant admin consent** for it, so users aren't asked one by one.

Users must have an e-mail address in their profile. If the deployer turned on
*admin-created accounts only*, users also need a Sentinel Ops account before their
first Microsoft sign-in.

## Send back

Through your password manager, not chat or e-mail:

| Item | Secret |
|---|---|
| Application (client) ID | no |
| Directory (tenant) ID | no |
| Client secret **value** | **yes** |
| The secret's expiry date | no; it goes in the [renewal calendar](Setup-Checklist#5-things-that-expire) |

## Later

- **Before the secret expires:** create a new secret, send it to the deployer, and
  delete the old one once they confirm. They apply it with
  `sentinel-ops azure enable`. There's no downtime if the new secret is applied
  before the old one is deleted.
- **The hostname changes:** the redirect URI changes too. Add the new one under
  **Authentication → Redirect URIs** and remove the old one after the move.
