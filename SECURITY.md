# Security

## Scope

Learning Lean is a personal learning repository. It has no deployed service, no users, no
personal data and no secrets. Its security surface is the **supply chain**: the Lean
toolchain installed by Elan, Lake dependencies (Mathlib, once added) and the third-party
GitHub Actions used in CI. See
[`docs/standards/dependencies.md`](docs/standards/dependencies.md).

## Reporting a vulnerability

If you believe you have found a security problem in this repository (for example a leaked
credential or a compromised dependency pin), **do not open a public issue or pull
request.** Report it privately to the repository owner — via GitHub's private
vulnerability reporting on the repository once it is hosted there.

## Coordinated vulnerability disclosure

This repository does not run a separate disclosure process. Vulnerabilities in Lean, Lake,
Elan or Mathlib themselves should be reported to those projects through their own channels.

## `security.txt`

Not published — there is no web service to publish it from.

## Secrets and configuration

- The project needs no secrets. Secrets are never committed; `.env` is git-ignored;
  `.env.example` (repo root) lists the required keys with no values (currently none).
- If a secret is ever exposed, it is treated as compromised: rotate it immediately, then
  clean history. See
  [`docs/development/secrets-rotation.md`](docs/development/secrets-rotation.md).
