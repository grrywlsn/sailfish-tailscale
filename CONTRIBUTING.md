# Contributing & release process

## Versioning (semver)

Releases are git tags (any tag pushed to master, e.g. `v1.0.0`); the `SailfishOS build`
workflow (`.github/workflows/build.yml`) builds all architectures and publishes a
GitHub Release with the RPMs, SHA256SUMS, and a build-provenance attestation.

## Dependency updates (Renovate)

`renovate.json` tracks the bundled Tailscale version (`TAILSCALE_VERSION` env /
`%define tailscale_version` in `rpm/harbour-tailscale.spec`) against upstream
`tailscale/tailscale` GitHub releases and opens PRs to bump it. Self-hosted Renovate
runs via `.github/workflows/renovate.yml`.

## Required checks

The `SailfishOS build` workflow runs on every PR to `master` (all three archs).
Enable it as a required status check under Settings -> Branches -> Branch protection.

## OpenRepos listing

List the app on https://openrepos.net pointing at this repository; OpenRepos builders
pick up GitHub Releases automatically. Do not commit the downloaded `tailscale_*.tgz`
binaries to git (CI fetches them).
