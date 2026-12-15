# Zenova APT Repository

Public package distribution for Zenova OS.

## Repository separation

- `Isaacog12/zenova-os` — private source code and release workflows.
- `Isaacog12/zenova-apt` — public signed APT archive, published to the `gh-pages` branch.
- Package signing private keys and deployment tokens must never be committed here.

## Published endpoint

`https://isaacog12.github.io/zenova-apt/apt`

The release workflow in the private source repository builds the Debian package and signed APT metadata, then publishes the generated `public/` directory to this repository's `gh-pages` branch. The expected archive layout is:

```text
apt/
  dists/stable/InRelease
  dists/stable/Release
  dists/stable/Release.gpg
  dists/stable/main/binary-amd64/Packages
  dists/stable/main/binary-amd64/Packages.gz
  pool/stable/main/*.deb
  zenova-archive-keyring.asc
```

## One-time repository configuration

In **Settings → Pages**, select **Deploy from a branch**, choose `gh-pages`, and select `/(root)`. GitHub Pages must serve the repository publicly over HTTPS.

In the private `zenova-os` repository, configure `ZENOVA_APT_DEPLOY_TOKEN` as a fine-grained token scoped only to this repository, with Contents read/write permission. The four archive signing secrets remain in `zenova-os` Actions secrets.

## Security

- Only the public archive key is published.
- APT clients must use `signed-by=` and normal signature verification.
- Never use `trusted=yes`, disable signature verification, or execute downloaded scripts as root.
- Publish only packages that pass release qualification and signed-metadata verification.
- Until a signed release has been published and independently verified, this repository is not an active update channel.
