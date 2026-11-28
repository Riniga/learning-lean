# Coding Standard

Conventions for Lean 4 code in this repository.

Correctness is guaranteed by Lean's kernel; this standard is about **readability and
learnability** — a proof the learner can read, explain and modify a month later.

> Lean has no established automatic formatter and no complexity metric; how this project
> handles that is recorded in [`quality-controls.md`](../development/quality-controls.md).

## Language

- English for all identifiers, docstrings and code comments.
- Explanations to the learner and lesson text are in Swedish — see
  [`documentation.md`](documentation.md).

## Naming

Follow the Lean 4 core / Mathlib naming conventions, so that names read the same as the
library the learner will use later:

| Kind | Convention | Example |
|------|------------|---------|
| Types, structures, classes, inductive types | `UpperCamelCase` | `BinTree`, `IsSorted` |
| Namespaces and module files / directories | `UpperCamelCase` | `LearningLean/Mvp001/HelloWorld.lean` |
| Functions and other non-`Prop` terms | `lowerCamelCase` | `sumTo`, `insertSorted` |
| Theorems and lemmas (proofs of `Prop`s) | `snake_case`, describing the statement | `sum_to_eq`, `even_of_even_sq` |
| Hypotheses in proofs | short, conventional | `h`, `hn`, `hab`, `ih` |

- Each MVP's declarations live in a namespace matching its directory
  (`namespace LearningLean.Mvp001`), so examples from different MVPs never collide.
- When the learner re-proves something that exists in Lean core or Mathlib, give it a
  distinguishing name or keep it in the MVP namespace — never shadow the library silently.

## File structure

- Every file starts with a module docstring `/-! ... -/` stating what the file teaches or
  proves and which MVP it belongs to.
- Public definitions and main theorems get a docstring `/-- ... -/`.
- Comments explain **why** — the idea behind a proof step — not what the syntax does.
  (Explaining the syntax is the lesson's job, in Swedish, not the code comment's.)
- Indentation is 2 spaces (`.editorconfig`); keep lines at most 100 characters (Mathlib's
  limit).

## Proofs

- **No `sorry`, `admit` or `axiom` declarations in the verified library** (`LearningLean/`).
  Placeholders belong only in `Exercises/` (see
  [ADR-002](../architecture/decisions/ADR-002-single-lake-package-with-one-module-tree-per-mvp.md)).
- **No `native_decide` in proofs** in the verified library — it makes the proof depend on
  the compiler being trusted (an extra axiom), which defeats inspecting `#print axioms`.
  `decide` is fine.
- Prefer structured, readable proofs: one tactic per line for non-trivial steps, `have`
  for named intermediate facts, `calc` for chains of equalities/inequalities.
- When automation (`simp`, `omega`, `decide`, …) closes a goal that is part of the lesson,
  keep the explicit version alongside or replace `simp` by `simp only [...]` (from `simp?`)
  so the lemmas used are visible.
- No Mathlib shortcut for the theorem being learnt (see
  [`learning-approach.md`](../development/learning-approach.md)).
- Do not leave `TODO` comments without a corresponding MVP or plan item.

## Programs

- Separate pure logic from `IO`: `main` only does input/output and calls pure functions,
  so the pure functions can be checked with `#eval`, `#guard` and proofs.
- Prefer total, structurally recursive functions. `partial` needs a comment explaining why
  termination cannot be shown (yet).

## Formatting

Lean has no established automatic formatter today. Until it has one (tracked as
`GAP-FORMATTER`):

- `.editorconfig` sets the baseline (UTF-8, LF, 2-space indent for `.lean`).
- Lean's built-in linters (e.g. unused variables) are kept on, and their warnings fail the
  build (`lake build` with warnings as errors — see [`testing.md`](testing.md)).
- Style follows the Mathlib style guide where it applies to this project's scale.

## Dependencies

Managed by Lake — see [`dependencies.md`](dependencies.md). A significant new dependency
(e.g. Mathlib) needs an ADR.

## General Principles

- Small, focused definitions and lemmas; extract a helper lemma when a proof step is worth
  naming.
- Readability over cleverness — in proofs as much as in programs.
- Write what the current MVP needs; no framework for later MVPs.
