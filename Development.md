> Source: [`README.md`](https://github.com/BrainStation-23/SentinelOps-installer/blob/main/README.md), [`tests/run.sh`](https://github.com/BrainStation-23/SentinelOps-installer/blob/main/tests/run.sh) in the repository. Change it there first, then update this page to match.

```bash
./tests/run.sh
```

Runs shell syntax checks, a CRLF guard, shellcheck (when installed) and the unit
tests for the helpers that the deployment logic depends on.

> **Line endings:** these scripts must ship with LF, which matters if you edit
> them from a Windows checkout. `.gitattributes` enforces it; `install.sh` also
> refuses to run a CRLF-contaminated checkout rather than failing with an
> unhelpful `bad interpreter` error.

## Where things live

| Path | Contents |
|---|---|
| `install.sh` | Bootstrap: downloads the installer if needed, then hands over to `bin/sentinel-ops` |
| `bin/sentinel-ops` | The CLI entry point and argument parsing |
| `lib/*.sh` | Shared modules (config, Supabase, frontend, backups, firewall, ...) |
| `lib/commands/*.sh` | One file per command |
| `assets/` | Dockerfile and templates copied into the installation |
| `tests/test_*.sh` | Unit tests, run by `tests/run.sh` |
| `docs/` | Operator documentation; this wiki is built from it and `README.md` |

Tests run on Linux. A few assert Linux-only file semantics (renaming a file
another process has open), so they fail under Git Bash on Windows.

## Keeping the wiki in sync

The wiki is built from `README.md` and `docs/`, and each page names its
source files. Change the repository first, then bring the wiki page in line,
so the two never drift apart. The footer shows the commit the wiki was last
built from.
