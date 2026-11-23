# Contributing

For people changing the installer itself, or this wiki.

## Run the tests

```bash
./tests/run.sh
```

Shell syntax checks, a CRLF guard, shellcheck (when installed) and the unit
tests. Tests run on Linux; a few assert Linux-only file behaviour and fail under
Git Bash on Windows.

Pull requests go to `main`.

## Where things live

| Path | Contents |
|---|---|
| `install.sh` | Bootstrap: downloads the installer if needed, then hands over to `bin/sentinel-ops` |
| `bin/sentinel-ops` | CLI entry point, argument parsing, help text |
| `lib/*.sh` | Shared modules (config, Supabase, frontend, backups, firewall, …) |
| `lib/commands/*.sh` | One file per command |
| `assets/` | Dockerfile and templates copied into the installation |
| `tests/test_*.sh` | Unit tests, run by `tests/run.sh` |

## Line endings

The scripts must be LF. `.gitattributes` enforces it, and `install.sh` refuses
to run a CRLF checkout rather than failing with `bad interpreter`. Mind this
when editing from Windows.

## Editing this wiki

This wiki is the installer's only documentation (see
[Design decisions #40](Design-Decisions#40-the-wiki-is-the-only-documentation)).
There is no `docs/` folder to keep in step.

**When a change alters behaviour, update the wiki before merging.** Edit in the
browser, or clone it:

```bash
git clone https://github.com/BrainStation-23/ComplianceOS-installer.wiki.git
```

Then link the wiki edit in the pull request description, so reviewers check both.

House rules:

- **Pages are runbooks.** Lead with the steps and how to check them; put the
  explanation after. A reader is usually mid-task or mid-incident.
- **One home per fact.** Explain a thing on one page and link to it from others.
  The [command reference](Command-Reference) and
  [configuration reference](Configuration-Reference) list everything once.
- **Say who provides what.** If a feature needs something from someone other
  than the deployer (a key, a record, a port), add it to the
  [setup checklist](Setup-Checklist), the [roles](Roles) table, and the right
  `For-…` page, with step-by-step instructions written for that person and a
  "send back" list. The feature page starts with a "before you start" pointing
  there.
- **Every new command or setting** gets a row in the command or configuration
  reference, and a home on a runbook page.
- **New design decisions** get the next number on
  [Design decisions](Design-Decisions). Never renumber: code comments cite them.
- **Page names are permanent.** The CLI, config comments and warnings link to
  them (`grep -rn "wiki" bin lib`). Renaming a page means updating those links.
- **This repository is public, and so is this wiki.** No internal hostnames,
  customer names, credentials, or details of unfixed security issues.
- Use `example.com` hostnames, and `sudo` in commands run on the server.
