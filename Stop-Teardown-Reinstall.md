# Stop, tear down, reinstall

## Stop everything, keep the data

```bash
cd /opt/sentinel-ops/supabase && sudo docker compose down     # keeps volumes
sudo docker rm -f sentinel-ops-frontend
```

The database and files survive. `sudo sentinel-ops install` brings it all back
(completed phases are skipped).

## Destroy the installation

```bash
sudo sentinel-ops nuke
```

You are asked to type `nuke`. This **destroys the database and every uploaded
file**. In order, it:

1. stops and removes the auto-update and backup timers;
2. removes the frontend container and its staging container;
3. runs `docker compose down -v --remove-orphans`: the database and Storage volumes go;
4. sweeps up anything still labelled with the Compose project;
5. removes the `sentinel-ops:*` images;
6. deletes `/opt/sentinel-ops` and the `/usr/local/bin/sentinel-ops` link.

Keep parts of it:

| Flag | Keeps |
|---|---|
| `--keep-backups` | `backups/` |
| `--keep-config` | `config/`: `installer.env` and the deploy key |
| `--keep-all` | both |
| `--yes` | (skips the typed confirmation, for scripts) |

Not removed: Supabase's pulled images (re-pulling is several GB, and a cached
image can't make an install stale), Docker itself, and any
[secondary or offsite](Offsite-Backups) repository.

Without a terminal and without `--yes`, `nuke` refuses and exits **2**, so
`nuke && ./install.sh` can never install over a stack that is still running.

If Docker isn't running, the files are removed but containers and volumes
survive; it says so. Start Docker and run it again.

## Reinstall loop (testing)

```bash
sudo sentinel-ops nuke --keep-config --yes
sudo ./install.sh --yes
sentinel-ops status
```

`--keep-config` keeps `installer.env` and the deploy key, so the reinstall
needs no answers and no key copied in. Phase markers are always removed, so
every phase really runs again.
