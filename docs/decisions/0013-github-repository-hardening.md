# 0013. Harden the public GitHub repository

**Status:** accepted · **Date:** 2026-12-08

## Context

The repository is public. `main` had no protection, so anything with push access (an AI agent, a leaked token) could force-push or delete it. Secret scanning was on, but push protection was off, so a secret was only flagged once it was already public. Actions could run any third-party action by a movable tag. The real domain was in the early history, from before the docs switched to `example.com`.

## Decision

- **A ruleset protects `main`:** no force-push or deletion, changes land through a pull request, and `lint`, `build` and `compose-hardening` must pass. No required approvals: a solo owner can't approve their own pull requests.
- **Secret scanning push protection** is on, so a push containing a known secret is blocked before it's public.
- **Actions are pinned to full commit SHAs** (tag kept as a comment, Dependabot bumps both), and the repository setting requires it. Only actions by GitHub, verified creators and `zricethezav/gitleaks-action` may run. Fork pull requests from any outside collaborator need approval before workflows run. The workflow token stays read-only by default.
- **Private vulnerability reporting** is on, described in `SECURITY.md`.
- **The real domain was removed from history** with `git filter-repo` (replaced with `example.com`, and the real LAN IP with `192.168.1.100`), and every branch and tag was force-pushed.

## Consequences

- Every clone made before December 2026 has the old history. Re-clone, or `git fetch && git reset --hard origin/main`.
- GitHub keeps old commits reachable through pull request refs and direct commit URLs until GitHub Support purges them.
- The domain isn't secret anyway: the public DNS-only wildcard record ([ADR 0006](0006-public-dns-only-wildcard.md)) and the Let's Encrypt certificate's Certificate Transparency entries publish it. Scrubbing it from the repository only stops linking this code to it.
- A new third-party action has to be added to the allow list and pinned by SHA.
