# grok-update

Public binary upgrade packages for **Grok Code Web**.

The application's **Settings → Upgrade** page reads GitHub Releases from this repository, verifies SHA-256, snapshots the running binary and web assets, installs the package, and can roll back if the new backend does not become healthy.

## Package layout

```
packages/v1.0.0/
  grok-code-upgrade-1.0.0-linux-amd64.tar.gz
  grok-code-upgrade-1.0.0-linux-amd64.tar.gz.sha256
```

Each archive contains:

```
manifest.json
gateway/grok-web-gateway
dist/
```

## Publish a new version

1. Build the package in the application checkout:

   ```bash
   cd /home/code/grok-web
   APP_VERSION=1.0.0 scripts/pack-release.sh
   ```

2. Copy the assets into `packages/v<version>/`.

3. Commit, tag and push:

   ```bash
   git add packages/v1.0.0
   git commit -m "release: v1.0.0"
   git tag v1.0.0
   git push origin main --tags
   ```

GitHub Actions creates the Release and uploads both files.

## Configure the application

```bash
GROK_WEB_UPDATE_REPO=OWNER/grok-update
GROK_WEB_UPDATE_CHANNEL=stable
```

`GROK_WEB_GITHUB_TOKEN` is not required for this public repository.
