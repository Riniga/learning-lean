# Current Architecture State

Short reference for the current state of the workspace. For full context see
[`overview.md`](overview.md). Update in the same PR as any change to a module's status,
check count, toolchain or dependencies.

**As of 2026-11-27: initialized — documentation only, no Lean code.**

## Lean package

| Component | Status | Verified checks | Key content |
|-----------|--------|-----------------|-------------|
| Lake package `LearningLean` (`lakefile.toml`, `lean-toolchain`) | Planned — MVP-001 | – | – |
| `LearningLean/Mvp001/` | Planned — MVP-001 | – | Hello World, `#check`/`#eval`, first `example`/`#guard` |
| `Exercises/Mvp001/` (outside the default build) | Planned — MVP-001 | – | introductory exercise |
| `hello` executable | Planned — MVP-001 | – | prints a greeting |

## Toolchain

| Item | Value |
|------|-------|
| Lean (`lean-toolchain`) | not chosen |
| Lake | comes with the toolchain |
| Elan on the maintainer's machine | not installed |
| VS Code Lean 4 extension | not installed |

## Conventions

See [`docs/standards/`](../standards/). Project-specific: exercises with `sorry` live only
in `Exercises/` ([ADR-002](decisions/ADR-002-single-lake-package-with-one-module-tree-per-mvp.md));
lessons and the learning log are in Swedish
([`documentation.md`](../standards/documentation.md)).

## Dependencies

None. Mathlib planned from MVP-006.

## Verification counts

None yet. From MVP-001: number of modules in the default build, number of theorems/examples
and `#guard` checks per MVP, and the axiom profile of key theorems.

## CI

Not functional — `.github/workflows/ci.yml` is the template's Python pipeline; replaced in
MVP-001. Remote: <https://github.com/riniga/learning-lean> (public, created 2026-11-28);
branch protection not yet applied.

## Quality controls and known gaps

See [`docs/development/quality-controls.md`](../development/quality-controls.md).
