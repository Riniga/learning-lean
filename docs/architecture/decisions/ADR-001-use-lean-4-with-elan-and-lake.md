# ADR-001: Use Lean 4, managed by Elan and built with Lake, as the project's only language

**Status:** Proposed
**Date:** 2026-11-27

## Context

This repository was created from a general project template, which ships a Python toolchain:
Conda (`environment.yml`), pip-compile (`requirements.in`), Ruff, pytest, pre-commit, and a
Python-oriented CI pipeline (`.github/workflows/ci.yml`).

The project's purpose (see [`docs/vision.md`](../../vision.md) and the original idea in
[`docs/LEARNING-LEAN.md`](../../LEARNING-LEAN.md)) is to learn **Lean 4**: functional
programming, dependent types, interactive theorem proving and formal verification. None of
the Python tooling serves that goal. Keeping it would add a second ecosystem to install,
lock, scan and maintain with no code to apply it to.

Investigated on 2026-11-27, on the maintainer's Windows 11 workstation (PowerShell 5.1):

- `git` 2.56.1 and VS Code are installed.
- `elan`, `lean` and `lake` are **not** installed (`Get-Command` finds none; `~/.elan`
  does not exist).
- The VS Code Lean 4 extension is **not** installed.
- No Python environment manager (`conda`) is installed; `python` resolves only to the
  Windows Store alias.

The Lean ecosystem's established toolchain is:

- **Elan** — the toolchain manager (the Lean equivalent of `rustup`). It reads the
  repository's `lean-toolchain` file and installs/selects exactly that Lean version.
- **Lake** — Lean's build system and package manager, shipped with every Lean toolchain.
  Configuration in `lakefile.toml` (or `lakefile.lean`); resolved dependency revisions are
  locked in `lake-manifest.json`.
- **VS Code + the Lean 4 extension** — the reference editor, with the Infoview showing goal
  states, `#eval`/`#check` output and errors interactively.
- **Mathlib** — the community mathematics library, added as a Lake dependency when needed.

## Decision

**Lean 4 is the project's only implementation language.** The toolchain is pinned to one
exact stable Lean release in `lean-toolchain`, installed and selected by Elan, and every
build, run and check goes through Lake. VS Code with the Lean 4 extension is the supported
editor. The template's Python toolchain is removed from the project's instructions and,
once approved, from the repository.

The exact Lean version is chosen in MVP-001 (the latest stable release at that time,
verified on the actual machine) and recorded in `lean-toolchain`. It is changed only
deliberately, in its own pull request, together with any Mathlib upgrade.

Repository tooling that is language-neutral and only runs in CI — the secret scan
(`detect-secrets`) and the instruction-file scan (`scripts/scan_instruction_files.py`) —
may keep using Python inside CI runners; no local Python environment is required.

## Consequences

**Benefits:**

- One ecosystem to install and understand; the tooling is itself part of what is learnt.
- Reproducible builds: `lean-toolchain` pins the compiler, `lake-manifest.json` pins
  dependency revisions.
- The Lean kernel is the verifier: a successful `lake build` *is* the check that every
  proof in the build is correct.

**Trade-offs:**

- Several of the template's quality gates have no established Lean equivalent: no standard
  automatic formatter, no coverage tool, no Semgrep/SAST ruleset, and Dependabot does not
  understand Lake manifests. These are recorded as decisions or gaps in
  [`quality-controls.md`](../../development/quality-controls.md), not silently dropped.
- Lean toolchain and Mathlib upgrades are frequent and can break proofs; pinning trades
  freshness for stability.
- Mathlib builds are heavy unless the pre-built cache (`lake exe cache get`) is used.

## Alternatives considered

- **Keep the template's Python toolchain alongside Lean**: rejected — there is no Python code
  to apply it to, and it doubles setup and maintenance for a single-learner project.
- **Install Lean via a system package manager instead of Elan**: rejected — Elan is the
  officially recommended route and is what makes `lean-toolchain` pinning work.
- **Coq/Rocq, Isabelle or Agda**: out of scope — learning Lean 4 specifically is the
  project's stated goal.
