# Contributing & release process

## Versioning (semver)

App releases follow semantic versioning via **git tags**: `vMAJOR.MINOR.PATCH` (e.g. `v1.0.0`).
The tag is the source of truth for the app version: `.github/workflows/release.yml`
writes it into `rpm/harbour-tailscale.spec` (`Version:`) on release and publishes a
GitHub Release with the built RPM attached.

- `MAJOR`: breaking / Harbour-incompatible changes
- `MINOR`: new features
- `PATCH`: bug fixes, dependency bumps (incl. bundled Tailscale binary)

## Dependency updates (Renovate)

`renovate.json` tracks the bundled Tailscale version (`%define tailscale_version` in
`rpm/harbour-tailscale.spec`) against upstream `tailscale/tailscale` GitHub releases
and opens PRs to bump it to the latest version.

Run Renovate via the GitHub App, or self-hosted via `.github/workflows/renovate.yml`
(needs a `RENOVATE_TOKEN` secret: PAT with `repo` scope).

## Required checks

`build.yml` builds the aarch64 RPM in the dockerized Sailfish OS SDK on every PR and
push to `master`. Enable it as a required status check under
Settings -> Branches -> Branch protection rules.

## Releasing

```
git tag v1.2.3
git push origin v1.2.3
```

## OpenRepos listing

List the app on https://openrepos.net pointing at this repository; OpenRepos builders
pick up GitHub Releases and build for all supported architectures. Do not commit the
downloaded `tailscale_*.tgz` binaries to git (CI fetches and sha256-verifies them).
