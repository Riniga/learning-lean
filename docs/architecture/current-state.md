# Current Architecture State

Short reference for the current state of the workspace. For full context see
[`overview.md`](overview.md). Update in the same PR as any change to a module's status,
check count, toolchain or dependencies.

**As of 2026-11-29: Lake project skeleton in place (MVP-001 phase 2), no Lean code yet.**

## Lean package

| Component | Status | Verified checks | Key content |
|-----------|--------|-----------------|-------------|
| Lake package `LearningLean` (`lakefile.toml`, `lean-toolchain`, `lake-manifest.json`) | Built — MVP-001 phase 2 | `lake build` green | lib `LearningLean` (default target, `warningAsError = true`); lib `Exercises` (not default) |
| `LearningLean/Mvp001/` | Skeleton — `Basic.lean` with module docstring only | – | Hello World, `#check`/`#eval`, first `example`/`#guard` (phases 4–5) |
| `Exercises/` (outside the default build) | Skeleton — `Exercises.lean` with module docstring only | – | introductory exercise (phase 5) |
| `hello` executable | Planned — MVP-001 phase 4 | – | prints a greeting |

## Toolchain

| Item | Value |
|------|-------|
| Lean (`lean-toolchain`) | `leanprover/lean4:v4.36.0` |
| Lake | 5.0.0 (comes with the toolchain) |
| Elan on the maintainer's machines | 4.4.0 |
| VS Code Lean 4 extension | `leanprover.lean4`, installed |

## Conventions

See [`docs/standards/`](../standards/). Project-specific: exercises with `sorry` live only
in `Exercises/` ([ADR-002](decisions/ADR-002-single-lake-package-with-one-module-tree-per-mvp.md));
lessons and the learning log are in Swedish
([`documentation.md`](../standards/documentation.md)).

## Dependencies

None. Mathlib planned from MVP-006.

## Verification counts

Default build: 2 modules (`LearningLean`, `LearningLean.Mvp001.Basic`), 0 theorems/
examples, 0 `#guard` checks. From MVP-001 phase 4 on: counts per MVP and the axiom profile
of key theorems.

## CI

Not functional — `.github/workflows/ci.yml` is the template's Python pipeline; replaced in
MVP-001. Remote: <https://github.com/riniga/learning-lean> (public, created 2026-11-28);
branch protection not yet applied.

## Quality controls and known gaps

See [`docs/development/quality-controls.md`](../development/quality-controls.md).
