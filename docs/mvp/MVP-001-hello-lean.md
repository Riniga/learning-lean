# MVP-001 – Hello Lean

**Roadmap area:** R1 – Foundations and tooling · **Status:** Not started

## Purpose

Everything later in the roadmap — functional programming, proofs, Mathlib — needs a working,
reproducible Lean environment and a basic feel for how Lean is used: writing a definition,
asking Lean for its type, evaluating it, building and running a program, and reading the
Infoview. This MVP establishes the project's technical foundation (toolchain, Lake project,
verification gate, CI) and, on top of it, the learner's first contact with Lean as a
language.

It is the "walking skeleton" of the project: small in content, but every later MVP plugs
into what it builds.

## Learning Goals

After this MVP the learner can:

1. Explain the roles of **Elan**, **Lake**, `lean-toolchain` and `lakefile.toml`, and why
   the toolchain is pinned.
2. Build the project (`lake build`), run an executable (`lake exe hello`) and check a single
   file (`lake env lean <file>`) — and say what each one does.
3. Use the **Infoview** in VS Code to see types, `#eval` output and errors.
4. Write simple `def`s with explicit types, and use `#check` and `#eval` to inspect them —
   and explain the difference between the two.
5. Explain what `IO Unit` and `def main : IO Unit` mean at a first, practical level
   (an action that does input/output), without monads in depth.
6. Explain the difference between `#eval` (prints, never fails the build) and a check that
   *must hold* (`example … := rfl`, `#guard`) — the first glimpse of computation vs. proof.

## Concepts Introduced

In order: toolchain (Elan, `lean-toolchain`) → Lake package (`lakefile.toml`, library,
executable, `lake build`) → `def` with type annotations, basic types (`Nat`, `String`,
`Bool`) → `#check` → `#eval` → Infoview → `IO Unit`, `main`, `IO.println`, string
interpolation → `example … := rfl` and `#guard` as checks that fail the build → `sorry` and
why the verified build forbids it.

## Context

- The project is newly initialized: no Lean code, no Lake project, no CI that works
  (see [`current-state.md`](../architecture/current-state.md)).
- On the maintainer's machine (2026-11-27): Git and VS Code installed; **Elan, Lean, Lake
  and the VS Code Lean 4 extension not installed**.
- Structure and toolchain decisions:
  [ADR-001](../architecture/decisions/ADR-001-use-lean-4-with-elan-and-lake.md),
  [ADR-002](../architecture/decisions/ADR-002-single-lake-package-with-one-module-tree-per-mvp.md),
  [ADR-003](../architecture/decisions/ADR-003-adapt-the-development-methodology-to-a-learning-project.md).
- Closes gap `GAP-CI` in [`quality-controls.md`](../development/quality-controls.md#known-gaps).
- Original idea: MVP "01 – Hello Lean" and the start assignment in
  [`LEARNING-LEAN.md`](../LEARNING-LEAN.md).

## Scope

- **Technical work:**
  - Install Elan and the VS Code Lean 4 extension (with the maintainer's approval).
  - Choose and pin a stable Lean release in `lean-toolchain`.
  - Create the Lake package per ADR-002: verified library `LearningLean`, a separate
    `Exercises` library outside the default build, a `hello` executable.
  - A build gate that fails on warnings (and thus on `sorry`).
  - A Lean CI workflow replacing the template's Python CI, keeping the secret and
    instruction-file scans.
  - The repository published as a **public** GitHub repository under `riniga` (the
    maintainer creates it and applies its settings when asked), with CI green on a pull
    request.
  - Setup/environment/architecture docs updated to the verified reality.
- **Lesson:** `docs/lessons/MVP-001-hello-lean.md` (Swedish) covering the concepts above.
- **Worked examples:** Hello World; a few `def`s inspected with `#check`/`#eval`; a first
  `example … := rfl` and `#guard`; a `#print axioms` check.
- **Exercises:** at least one introductory exercise in `Exercises/Mvp001/` (e.g. write and
  run a personalised greeting with a helper function, inspect it with `#check`/`#eval`, add
  a `#guard`).

## Out of Scope

- Functions in depth, pattern matching, recursion, inductive types, polymorphism — MVP-002.
- `Prop`, `theorem`, tactics beyond `rfl` — MVP-003. (`example … := rfl` appears only as a
  "check that fails the build", not as proof theory.)
- Monads, `do`-notation beyond a straight sequence of `IO` actions.
- Mathlib — MVP-006.
- A Lean formatter (none established — `GAP-FORMATTER`).

## Acceptance Criteria

**Technical**

1. Elan, Lean and Lake are installed; `elan show`, `lean --version` and `lake --version`
   output is recorded in the learning log.
2. `lean-toolchain` pins one exact stable Lean release (no RC/nightly).
3. From a clean state (`lake clean`), `lake build` succeeds with **no errors and no
   warnings**.
4. Introducing a `sorry` into a verified module makes the build **fail** (demonstrated,
   then reverted).
5. `lake exe hello` prints the expected greeting.
6. The MVP-001 module contains `#check`/`#eval` examples and at least one `example … :=
   rfl` and one `#guard` that are part of the default build.
7. Axioms of at least one checked declaration are inspected with `#print axioms`, and the
   result is recorded.
8. `Exercises/` is not compiled by `lake build`; an exercise file can be checked on its own
   with `lake env lean`.
9. The repository is public on GitHub under `riniga`; a CI workflow runs the build gate,
   the secret scan and the instruction-file scan on pull requests, green, and the jobs are
   required checks on `main`.
10. No instruction or standard still refers to pytest, Conda, Ruff or pip-compile (the
    Python scaffolding files were removed at initialization).
11. `setup.md`, `environment.md`, `overview.md`, `current-state.md`, `testing.md` reflect
    the verified commands and versions; ADR-001/002 still hold (or are superseded).

**Learning** (judged by the learner)

12. The lesson `docs/lessons/MVP-001-hello-lean.md` exists and covers the concepts
    introduced.
13. The learner has solved the introductory exercise independently (hints allowed) and
    seen it verified.
14. The learner can explain, in their own words: `#check` vs `#eval`; `#eval` vs
    `#guard`/`rfl`; what `IO Unit` is; what `lean-toolchain` and `lakefile.toml` do.
15. The learning log has an entry with concepts, exercise, verification results and open
    questions.
16. The learner says MVP-001 is mastered.

## Outcome at close (YYYY-MM-DD)

<!-- Fill in when the MVP is closed — honestly, criterion by criterion. -->
