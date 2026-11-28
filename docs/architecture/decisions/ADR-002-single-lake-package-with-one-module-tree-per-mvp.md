# ADR-002: One Lake package, one module tree per MVP, exercises outside the verified build

**Status:** Proposed
**Date:** 2026-11-27

## Context

The project template assumes a multi-application workspace (`apps/<app>/`, `packages/<shared>/`), with
code moving to a shared package only when reused by two or more apps. This project is
different: a single learner works through a sequence of MVPs (see
[`docs/roadmap.md`](../../roadmap.md)), and later MVPs build directly on lemmas proved in
earlier ones (e.g. parity lemmas from MVP-006 are reused in MVP-007).

The project also has a rule that pulls in the opposite direction: **finished proofs may not
contain `sorry`, `admit` or custom axioms**, but unfinished exercises — by design —
contain placeholders until the learner has solved them. Both need to live in the same
repository without the placeholders weakening the verified build.

## Decision

**One Lake package at the repository root, with one library of verified modules and one
separate library of exercises that is not part of the default build.**

Planned layout (created in MVP-001, not yet present):

```text
lean-toolchain            exact Lean release (ADR-001)
lakefile.toml             package config: libraries, executables, dependencies
lake-manifest.json        locked dependency revisions (once there are dependencies)
LearningLean.lean         root module — imports every verified module
LearningLean/
    Mvp001/               one directory per MVP (UpperCamelCase, as Lean requires)
        HelloWorld.lean
        ...
Exercises/                separate lean_lib, NOT in defaultTargets
    Mvp001/
        ...
docs/lessons/             lesson text per MVP (Markdown)
```

- `lake build` builds the default targets only: the `LearningLean` library and the
  executables. It must succeed with no warnings, so it can contain no `sorry`.
- `Exercises` is a separate `lean_lib` that is deliberately left out of `defaultTargets`. A
  single exercise file is checked on demand with `lake env lean Exercises/…`. When an
  exercise is solved, its finished solution moves into `LearningLean/` and becomes part of
  the verified build.
- Cross-MVP reuse is a plain `import LearningLean.Mvp00N.Module`. There is no `packages/`
  layer; this ADR replaces the template's "shared package only at ≥ 2 apps" rule for this
  repository.

The exact `lakefile.toml` keys (`defaultTargets`, `lean_lib`, `lean_exe`) are verified
against the installed Lake version in MVP-001 before being relied on.

## Consequences

**Benefits:**

- `lake build` is a single, honest gate: everything in it is machine-checked and free of
  placeholders.
- Exercises can be committed half-done without breaking the build or CI.
- The learning progression is visible in the module tree.

**Trade-offs:**

- A solved exercise is copied (moved) into the verified tree, so its history is split
  across two paths. Accepted: the learning record lives in the learning log and the lesson,
  not in the file history.
- One package means one toolchain and one Mathlib version for every MVP. Upgrading Mathlib
  later may require touching early modules. Accepted: that maintenance is itself
  instructive and is done in its own PR.

## Alternatives considered

- **One Lake package per MVP**: rejected — later MVPs reuse earlier lemmas, and separate
  packages would mean cross-package `require`s and several toolchains to keep in sync.
- **Exercises in the same library, marked with `sorry`**: rejected — the default build would
  either always warn (making the gate meaningless) or require per-file exceptions.
- **The template's `apps/` + `packages/` layout**: rejected — designed for independently
  deployable applications, which this project does not have.
