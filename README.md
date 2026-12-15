# Zenova APT Repository

Public package distribution for Zenova OS.

> **Status: not yet an active APT source.** This repository is being prepared for signed package publishing. Do not add it to an installed system's APT sources until a signed repository endpoint and its trusted public key have been published in an official Zenova release.

## Repository separation

- `Isaacog12/zenova-os` — private source code and development.
- `Isaacog12/zenova-apt` — public binary package distribution and repository metadata.
- Package signing private keys must remain outside Git and outside built ISO images. Only the public verification key may be distributed.

## Planned repository format

The published APT site will expose a Debian-compatible repository for Debian Trixie, initially targeting amd64:

```text
dists/
  trixie/
    InRelease
    Release
    Release.gpg
    main/
      binary-amd64/
        Packages
        Packages.gz
pool/
  main/
    *.deb
```

The repository will be generated with Debian repository tooling and published as static files (planned GitHub Pages deployment). The default source branch is for repository documentation and maintenance; generated APT content must be published through a controlled release workflow.

## Security requirements

1. Sign APT repository metadata with a dedicated Zenova archive signing key.
2. Keep the private signing key in a protected signing environment or protected CI secret; never commit it.
3. Install only the public key on Zenova systems and configure the source with `signed-by=`.
4. Require valid signatures and reject expired, unsigned, or invalid metadata.
5. Never use `trusted=yes`, disable signature verification, or run downloaded scripts as root.
6. Publish only packages that passed CI checks and an explicitly approved release process.
7. Do not place credentials, tokens, private keys, or user data in this repository or in published packages.

## Activation checklist

- [ ] Build and test the `zenova-desktop` Debian package.
- [ ] Establish the archive signing-key lifecycle and recovery procedure.
- [ ] Configure the `zenova-production` environment with required reviewers.
- [ ] Add an encrypted signing-key secret, passphrase secret and approved public-key fingerprint to that environment.
- [ ] Add a deploy token scoped only to this repository's contents.
- [ ] Generate and verify signed APT metadata.
- [ ] Enable GitHub Pages from `gh-pages` / root.
- [ ] Publish the static repository and verify it from a clean Debian Trixie amd64 environment.
- [ ] Ship the public key and APT source configuration in a tested Zenova release.
- [ ] Test update notification, user approval, package upgrade, and failure recovery.

Until all required checks pass, this repository is **not an update channel** and Zenova installations should not be configured to fetch packages from it.
