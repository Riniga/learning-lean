# Architecture Overview

<!--
Documents the CURRENT state accurately, including what is unknown or not yet decided.
Planned structure belongs under "Planned Evolution of the Workspace", marked as planned.
Update in the same PR as any change to structure, components, dependencies or the
build/verification process (docs/standards/documentation.md).
-->

## Project Overview

Learning Lean is a personal learning repository for Lean 4: functional programming,
dependent types, interactive theorem proving and formal verification. It will hold one
Lake package whose modules are the verified examples, proofs and programs produced MVP by
MVP, plus exercises and the documentation that frames them. It serves one learner; nothing
is deployed. See [`docs/vision.md`](../vision.md).

## Current Workspace Structure

As of 2026-11-27 (project initialization) the repository contains **documentation and
configuration only — no Lean code**:

```text
AGENTS.md, CLAUDE.md          AI instruction files (AGENTS.md canonical)
README.md, SECURITY.md
.github/                      PR template, Dependabot config, CI workflows (still the template's
                              Python CI — replaced in MVP-001)
.claude/settings.json         Claude Code permission baseline
scripts/
    scan_instruction_files.py instruction-file Unicode scan (used by CI)
docs/
    LEARNING-LEAN.md          original idea document (kept unchanged)
    vision.md, roadmap.md, learning-log.md
    mvp/, plans/              templates, examples, MVP-001 and its plan
    architecture/             this file, current-state.md, decisions/ (ADR-001–003)
    development/              setup, environment, tools, methodology, learning approach, …
    standards/                coding, testing, git, documentation, dependencies, threat-modeling
    claude-prompts/           bootstrap prompts (initialize, create plan, complete MVP)
```

The template's Python scaffolding (Conda/pip/Ruff/pytest/pre-commit configuration), the DAST
workflow, the UAT checklist and the template's example MVP/plan were removed at
initialization (approved by the maintainer 2026-11-27). Only `.github/workflows/ci.yml`
still carries the Python pipeline until MVP-001 replaces it.

## Major Components

None implemented. The planned components are described under "Planned Evolution".

## Existing Dependencies

### Runtime

None.

### Development Environment

Git, VS Code with the Lean 4 extension, Elan 4.4.0 and the toolchain
`leanprover/lean4:v4.36.0` (Lake 5.0.0) — verified in MVP-001 phase 1
([`setup.md`](../development/setup.md)).

### Build

Lake ([ADR-001](decisions/ADR-001-use-lean-4-with-elan-and-lake.md)), configured in
`lakefile.toml`: library `LearningLean` (the default target, with the Lean option
`warningAsError = true`, so a plain `lake build` fails on `sorry`) and library `Exercises`
(not a default target).

### AI Assistants

Claude Code as tutor and development partner, steered by [`AGENTS.md`](../../AGENTS.md)
and [`docs/development/learning-approach.md`](../development/learning-approach.md);
GitHub Copilot optional, reading the same `AGENTS.md`.

## Build and Development Process

### Environment Setup

Planned — [`docs/development/setup.md`](../development/setup.md), verified in MVP-001.

### Running Tests

`lake build` is the verification gate
([`docs/standards/testing.md`](../standards/testing.md)).

### Development Workflow

`Vision → Roadmap → MVP → Plan → Implementation → Test → Pull Request`, with MVPs as
learning increments ([`methodology.md`](../development/methodology.md),
[ADR-003](decisions/ADR-003-adapt-the-development-methodology-to-a-learning-project.md)).

### Git Workflow

Local repository on `main` with one commit; no remote yet. Feature branches and pull
requests per [`docs/standards/git.md`](../standards/git.md).

### CI/CD

`.github/workflows/ci.yml` is still the template's Python pipeline with placeholders and would
not run successfully; it is replaced by a Lean pipeline in MVP-001. No deployment exists or
is planned.

### Deployment

None — nothing is deployed.

## Architectural Observations

- **Verification is the build.** In Lean, a module that compiles has had every proof in it
  checked by the kernel. The architecture is therefore organised around keeping the
  default build honest: placeholders (`sorry`) are confined to a library outside the
  default targets ([ADR-002](decisions/ADR-002-single-lake-package-with-one-module-tree-per-mvp.md)).
- **Reproducibility comes from pinned files**, not from the machine: `lean-toolchain` and
  `lake-manifest.json`.
- **One package, not apps + packages**: later MVPs import earlier MVPs' lemmas directly.

## Planned Evolution of the Workspace

MVP-001 creates the following. The first five lines exist since phase 2 (as skeletons);
the rest is planned:

```text
lean-toolchain            leanprover/lean4:v4.36.0
lake-manifest.json        locked dependencies (none yet)
lakefile.toml             package LearningLean: lib LearningLean (default,
                          warningAsError), lib Exercises (not default); exe hello (phase 4)
LearningLean.lean         root module importing every verified module
Exercises.lean            root module of the exercises library
LearningLean/Mvp001/      Hello World, #check/#eval examples, first verified checks
Exercises/Mvp001/         introductory exercise(s)
docs/lessons/MVP-001-hello-lean.md
.github/workflows/ci.yml  Lean build gate + secret scan + instruction-file scan
```

Later MVPs add `LearningLean/Mvp00N/` and `Exercises/Mvp00N/` directories. Mathlib is
expected to be added as a Lake dependency in MVP-006 (with its own ADR); from then on the
toolchain follows Mathlib's.

## Open Questions and Areas Not Yet Implemented

- Which Lean release to pin — decided in MVP-001: `v4.36.0`.
- `lakefile.toml` keys and the warnings-as-errors mechanism — verified in MVP-001 phase 2
  (`leanOptions = { warningAsError = true }` on the `LearningLean` library).
- Whether the `hello` executable's root module is covered by the gate — to check in
  MVP-001 phase 4 (the option is set on the library, not on the executable).
- CI approach: `leanprover/lean-action` vs. a plain Elan install step — decided in MVP-001.
- GitHub hosting: decided 2026-11-27 — a **public** repository under the `riniga` account
  (<https://github.com/riniga/>); name and description are chosen in MVP-001 phase 3,
  when the maintainer creates it and the remote is connected.
- Whether Mathlib is a dependency of the whole package or a separate library — MVP-006.
