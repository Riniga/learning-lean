# Dependency Standard

## Purpose

How this project pins, adds, updates and checks its dependencies: the Lean toolchain, Lake
packages (Mathlib, once added) and the GitHub Actions used in CI.

> - Dependencies are **locked** to exact revisions: `lean-toolchain` pins the Lean release,
>   `lake-manifest.json` pins each Lake dependency to a git commit.
> - SBOM, SCA and licence scanning have no Lake tooling, and the repository deploys
>   nothing; Dependabot cannot update Lake manifests. How each is handled is in
>   [`quality-controls.md`](../development/quality-controls.md).

## What is pinned where

| Dependency | Pinned in | How it is installed |
|------------|-----------|---------------------|
| Lean compiler + Lake + standard library | `lean-toolchain` — one exact stable release, e.g. `leanprover/lean4:v4.N.0` | Elan reads the file and installs that toolchain on first use |
| Lake packages (Mathlib, later) | `lakefile.toml` `[[require]]` with an explicit `rev` (a release tag); exact commit locked in `lake-manifest.json` | `lake build` / `lake update` |
| GitHub Actions | the workflow file, by version tag (by commit SHA if the action allows it) | GitHub |
| Elan itself | not pinned — a user-level tool manager, installed once per machine | official installer |

`lean-toolchain`, `lakefile.toml` and `lake-manifest.json` are always committed.

## Toolchain

- One exact **stable** Lean release — no release candidates, no nightlies.
- Chosen in MVP-001 as the latest stable release at that time, verified on the machine.
- Changed only deliberately, in its own `chore/` pull request: bump `lean-toolchain`, run
  `lake build`, fix what breaks, record the bump in the learning log.
- When Mathlib is used, the toolchain **must** equal the toolchain of the pinned Mathlib
  release — Mathlib dictates it. Bump both together.

## Adding a Lake dependency

1. The MVP's plan justifies it (what it teaches, why the standard library is not enough).
2. Significant dependencies get an ADR — Mathlib certainly does (planned for MVP-006).
3. Add a `[[require]]` with a pinned `rev` (a release tag), run `lake update <name>`, and
   commit `lakefile.toml` and `lake-manifest.json` together.
4. For Mathlib: fetch the pre-built cache (`lake exe cache get`) instead of compiling
   Mathlib locally.
5. Check the dependency's licence (Mathlib: Apache-2.0) and note it in this file.

## Updating

There is no automated update PR for Lake (Dependabot does not support it). The routine is
manual and deliberate: at the **start of an MVP**, check whether a newer stable Lean (or
Mathlib) release exists, and decide — usually "not now" mid-roadmap. Record the decision in
the learning log. GitHub Actions versions *are* updated by Dependabot
(`.github/dependabot.yml`).

## Licences

Allowed licences, measured from the actual dependencies:

```text
Apache-2.0   Lean 4 (toolchain, Lake, standard library); Mathlib (once added)
```

A dependency with another licence is discussed before it is added and recorded here.

## Supply chain

- Download Elan and the toolchain only from the official sources (the `leanprover`
  GitHub organisation / lean-lang.org).
- Do **not** add the grh-lean research repository (MVP-010) as a dependency. It is read and,
  if built, built in a separate clone — never wired into this project's build.

## Related

- [`coding.md`](coding.md), [`testing.md`](testing.md), [`git.md`](git.md).
