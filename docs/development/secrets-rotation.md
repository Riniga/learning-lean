# Secrets Rotation Runbook

## Purpose

What to do if a secret is exposed. This project needs no secrets
today — no deploy credentials, no API keys, no GitHub Actions secrets — so this runbook
exists for the case where one is added later or committed by mistake (e.g. a personal
access token pasted into a file).

## If a secret is exposed

An exposed secret (committed, leaked in a log, visible in a screen-share) is **compromised
immediately**, regardless of repository visibility or how briefly it was exposed.

1. **Rotate first, always.** Revoke the old value at its source (e.g. GitHub → Settings →
   Developer settings → Personal access tokens) and create a new one if still needed.
2. **Update wherever it was used** (a CI secret, a local `.env`).
3. **Clean history second** — a pushed secret is compromised the moment it left
   the machine, but clean it anyway so it does not keep appearing in clones:
   `git filter-repo`, or GitHub's guidance at
   <https://docs.github.com/articles/removing-sensitive-data-from-a-repository>.
4. **Record what happened** — which secret, when, how, rotation time — in the PR or the
   learning log.

## If a secret is ever needed

Prefer not needing one. If CI ever has to authenticate somewhere, use short-lived identity
federation (OIDC) rather than a stored credential, and record the decision as an
ADR.

## Related

- [`quality-controls.md`](quality-controls.md) — decision 7 (secrets)
