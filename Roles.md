# Roles

Setting up Sentinel Ops is rarely one person's job. The person running the
installer usually doesn't control DNS, Cloudflare, the firewall, Microsoft Entra
ID or the GitHub repository. Each of those belongs to someone else, and each has
to do a few steps before the install can finish.

This page names the roles. The [setup checklist](Setup-Checklist) says what to
ask each of them for, and each role has a page of step-by-step instructions you
can send them.

One person may hold several roles. In a small team the deployer may hold all of
them. Then follow the role pages yourself.

## Who does what

| Role | Usually | Owns | Needed for | Their page |
|---|---|---|---|---|
| **Deployer** | the engineer setting up Sentinel Ops | the server, the `sentinel-ops` command | everything | this wiki ([Install](Install) onwards) |
| **Decision owner** | security or compliance lead, product owner | the choices: hostnames, sign-in rules, retention, backup locations, auto-update | before the install | [Setup checklist: decisions](Setup-Checklist#1-decisions) |
| **Infrastructure and network admin** | IT, cloud or network team | the server (VM), firewalls, security groups, port forwards, outbound access | always | [For infrastructure and network admins](For-Infrastructure-and-Network-Admins) |
| **DNS and Cloudflare admin** | whoever holds the domain's Cloudflare (or DNS) account | DNS records, the Turnstile CAPTCHA widget, Cloudflare API tokens | a domain; CAPTCHA; Windows MDM with Cloudflare certificates | [For DNS and Cloudflare admins](For-DNS-and-Cloudflare-Admins) |
| **Reverse proxy admin** | whoever runs Zoraxy (or nginx, …) | proxy rules, TLS certificates on 443 | a domain; Windows MDM; sign-in rate limiting | [For reverse proxy admins](For-Reverse-Proxy-Admins) |
| **Repository admin** | an admin of the Sentinel Ops GitHub repository | deploy keys | always | [For repository admins](For-Repository-Admins) |
| **Identity admin** | Microsoft Entra ID (Azure AD) admin | app registrations, client secrets | Microsoft sign-in | [For identity admins](For-Identity-Admins) |
| **Storage admin** | cloud or storage team, DBA | S3 buckets, NAS shares, BigQuery, external Postgres | offsite backups; logs kept off the server | [For storage admins](For-Storage-Admins) |
| **Sentinel Ops administrator** | the person who runs the console day to day | users, the console's settings, enrolling devices | after the install; Windows MDM | [For Sentinel Ops administrators](For-Sentinel-Ops-Administrators) |

## What each feature needs, and from whom

| You want | Needs, besides the deployer |
|---|---|
| A basic install on the LAN | Infrastructure admin (server), Repository admin (deploy key) |
| A real domain with TLS | DNS admin (records), Reverse proxy admin (rules, certificates), Infrastructure admin (443 in) |
| CAPTCHA on sign-in | Cloudflare admin (Turnstile widget) |
| Breached-password check | Infrastructure admin (outbound HTTPS to `api.pwnedpasswords.com`) |
| Sign-in rate limiting | Reverse proxy admin (a client-IP header) |
| Microsoft sign-in | Identity admin (app registration and secret) |
| Windows MDM | DNS admin (hostname), Reverse proxy admin (rule on 443), Infrastructure admin (port 9443 in), Cloudflare admin (API token) **or** Reverse proxy admin (certificate files), Sentinel Ops administrator (console settings, test PC) |
| Offsite backups | Storage admin (bucket and credentials, or a NAS share) |
| Logs stored off the server | Storage admin (BigQuery project and key, or a Postgres database) |

## Ask early

Requests to other teams take days, not minutes. Send them as soon as the
[decisions](Setup-Checklist#1-decisions) are made, before you start the install.
None of the requests depend on the server being installed, except the redirect
URI for Microsoft sign-in, which only depends on the hostname.
