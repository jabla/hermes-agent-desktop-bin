# Security

## Scope

This repository contains packaging automation for the upstream Hermes Agent
desktop app:

- `PKGBUILD` / `aur/PKGBUILD`: recipes, no application code
- `*.patch`, `hermes-desktop`, `launcher.test.cjs`: the patches applied to
  the upstream app (package-managed runtime and bootstrap, HUD helper
  flags), the launcher and its test
- `.github/workflows/build.yml`: CI pipeline (bump, plan, build, smoke,
  release)
- `scripts/`: bump automation, the AUR packages, the metadata check and the
  release-notes range

The packaged application itself lives at
https://github.com/NousResearch/hermes-agent: report application
vulnerabilities there. A way around the patched guards (the in-app updater,
its channel switch or the first-run bootstrap writing an agent tree) is a bug
of this package: report it here.

## Supply-chain notes

- Builds run in a fresh `archlinux:latest` container, not pinned to a digest
  (rolling distro).
- GitHub Actions are pinned to commit SHAs (official `actions/*`), kept current by Dependabot (weekly, grouped).
- CI holds no AUR key and never pushes to the AUR. The maintainer pushes the
  wrapper (`aur/`, prepared by `scripts/aur-wrapper.py`) and the source package
  `hermes-agent-desktop` (`aur-source/`, generated from `PKGBUILD` and checked
  by `build`) by hand.
- The patches, launcher and tests live in this repository and change only
  through reviewed pull requests. The bump job moves the upstream tag, commit,
  pnpm pin and checksums. It never edits these files.
- A release may take the package that the merged pull request's run built
  and smoke-tested, when that run built exactly the pushed tree and its
  artifact still exists. Fork pull requests and every other case build on
  `main`.
- The `smoke` job downloads a pinned release artifact of `hermes-agent-bin`
  (version and sha256 hard-coded in the workflow, verified before install) to
  boot the app against a real package runtime.
- `release` attests the package before it publishes it. The attestation names
  the release run. If a pull request's run built the package, the `plan` log
  names that run.
- `main` is protected: pull requests required, `build` + `smoke` checks
  mandatory, force-push blocked.

## Reporting

To report a security issue in this repository's automation, open a private
vulnerability report with *Report a vulnerability* on the repository's
*Security* tab (or contact the maintainer through the AUR package page).
