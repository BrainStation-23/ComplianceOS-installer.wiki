# For repository admins

You've been sent this page because someone is installing **Sentinel Ops** on a
server, and the server needs to read the private application repository
(`BrainStation-23/sentinel-ops`) to build and update it.

It uses an SSH **deploy key**: a key pair for that one server, with read access to
that one repository. The **deployer** creates the key on the server, so the
private half never leaves it. You register the public half.

## The deployer: create the key

On the Sentinel Ops server:

```bash
ssh-keygen -t ed25519 -N "" -C "sentinel-ops@$(hostname)" -f ./deploy_key
cat ./deploy_key.pub
```

Send the **`.pub`** line to the repository admin. It isn't secret. Keep
`deploy_key` (no extension) where the installer will find it:
[Before you install: deploy key](Before-You-Install#deploy-key).

## The repository admin: register it

1. GitHub → the application repository → **Settings** → **Deploy keys** →
   **Add deploy key**.
2. **Title:** the server and environment, e.g. `sentinel-ops prod (srv-01)`, so
   you can tell keys apart later.
3. **Key:** paste the `.pub` line.
4. **Allow write access:** leave **unchecked**. The server only reads.
5. **Add key.**

GitHub doesn't allow one deploy key on two repositories, and each server should
have its own key anyway.

**Send back:** confirmation. The deployer checks it with:

```bash
GIT_SSH_COMMAND="ssh -i ./deploy_key -o IdentitiesOnly=yes" \
    git ls-remote git@github.com:BrainStation-23/sentinel-ops.git
```

## Later

- **A server is retired, or its key may have leaked:** delete its deploy key in
  **Settings → Deploy keys**. Updates on that server stop working at once.
- **Replacing a key:** the deployer creates a new one, you register it, the
  deployer puts it at `/opt/sentinel-ops/config/deploy_key` (`chmod 600`), then
  you delete the old one.
- **The repository is renamed or moved:** tell the deployer. They update
  `APP_REPOSITORY` in `config/installer.env`.
