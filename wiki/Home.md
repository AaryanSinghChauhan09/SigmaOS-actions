# SigmaOS-actions

Reusable GitHub Actions for SigmaOS repos

## Overview

`SigmaOS-actions` — Reusable GitHub Actions for SigmaOS repos. It follows the fleet-wide
engineering principles: single responsibility, fail-fast errors, secure
defaults, AAA-tested code, and SigmaOS identity only.

## Component Contract

See `COMPONENT.toml` for the machine-readable contract (`provides`,
`depends_on`, maturity). See `AGENTS.md` for agent/contributor rules.

## Debian-Track Readiness (Debian/Mint-style stability)

`sigmaos-actions` provides GitHub Actions tooling used by Debian-track CI flows:

- [ ] Signed `.deb` publish into `trixie-sigmaos` via `SigmaOS-pkgs-deb/scripts/publish-deb.sh` (maintainer GPG key `SIGMAOS_DEB_SIGN_KEY` from CI secrets).
- [ ] Repo served over HTTPS at `SIGMAOS_DEB_REPO_URL`; referenced when building the Debian live image.
- [ ] Installed-system verification on clean trixie: `apt install sigmaos-actions`; `piuparts` install/upgrade and `autopkgtest` smoke green in CI.
- [ ] actions workflows interoperate with Debian CI tooling on trixie.

## Maintenance & R&D (Debian-like stability)

- Track Debian CI/tooling stable releases and backport safe action semantics compatible with SigmaOS identity.
- Maintain a compatibility matrix: every actions feature vs. Debian CI reference behavior, with exit-code fidelity notes.
- Regression watch: run actions tests on every Debian point release in CI; record results in `wiki/Regression-matrix.md`.
- Research: reproducible action-output output for deterministic CI fixtures.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
