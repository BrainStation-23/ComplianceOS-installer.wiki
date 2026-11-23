# Roll back

Use this when a release deployed successfully but turns out to be broken. (A
release that fails its health check during the update is rolled back
automatically; you don't need this.)

## Steps

```bash
sudo sentinel-ops rollback
sudo sentinel-ops status       # the previous commit and image, frontend healthy
```

This restores the previous image and moves the checkout back to the previous
commit. The image is always there: cleanup never removes the image `rollback`
returns to. If [auto-update](Automatic-Updates) is on, the commit you rolled
back from is held, so it is not redeployed an hour later.

## Migrations are not reverted

`rollback` leaves the database schema as the newer release left it. Rolling
application code back onto a slightly newer schema is usually fine. Reverting
schema automatically would mean running unknown down-migrations or discarding
every write since the deployment.

If the release made a breaking schema change, restore the backup taken just
before it. `rollback` prints its path; `sudo sentinel-ops backup list` shows them
all, with their reason. Then:

```bash
sudo sentinel-ops restore <backup-name>
```

Everything written since that backup is lost. See
[Backup and restore](Backup-and-Restore).

## Going forward again

Push a fixed commit to the branch (auto-update will pick it up), or deploy by
hand with `sudo sentinel-ops update app`.
