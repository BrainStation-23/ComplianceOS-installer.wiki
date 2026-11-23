# Update the installer

The `sentinel-ops` command on the server is a copy, under
`/opt/sentinel-ops/{bin,lib,assets}`. A `git pull` in the clone you installed
from changes nothing. Update the copy with `self-update`.

## Steps

```bash
sudo sentinel-ops self-update check      # what would change; changes nothing
sudo sentinel-ops self-update            # same as: sentinel-ops update installer
```

The deployed stack is not touched. Run `sudo sentinel-ops update app` afterwards
if you also want a new release.

- **Another branch:** set `INSTALLER_BRANCH` in `config/installer.env`, or
  `SENTINEL_OPS_INSTALLER_BRANCH=<branch>` for one run.
- **No GitHub access from the server:** copy a checkout over and
  `sudo sentinel-ops self-update from /path/to/checkout`.
- **Installations from before `self-update` existed** (`self-update` is an
  unknown command): run `git pull` and `sudo ./install.sh` in a checkout once.
  Completed phases are skipped, so this is safe.

## What it does

1. Downloads the branch (or reads the local checkout) and validates it: all three
   trees present, every script passes `bash -n`, no CRLF line endings. A broken
   download changes nothing.
2. Compares by content. Identical means "already up to date".
3. Swaps the new copy in by rename, keeping the old one in `.installer-prev/`.
4. Re-renders the systemd units for the backup schedule and auto-update.

It can run at any time, even during an auto-update: that update finishes on the
code it started with.

## Put the previous installer back

The replaced copy is kept until the next self-update:

```bash
cd /opt/sentinel-ops
for d in bin lib assets; do sudo rm -rf "$d" && sudo mv ".installer-prev/$d" "$d"; done
```

## If it refuses

| Message | Meaning | Do |
|---|---|---|
| "has a syntax error" / "has Windows line endings (CRLF)" | The downloaded installer failed validation. Nothing changed. | The branch is broken; report it. |
| "Could not download" | The server can't reach GitHub. | `self-update from <path>` with a copied checkout. |
| `self-update`: unknown command | Installation predates it. | `git pull` and `sudo ./install.sh` once. |
| The new installer misbehaves | | [Put the previous one back](#put-the-previous-installer-back) and report it. |
