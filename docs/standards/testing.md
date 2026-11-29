# Verification and Testing Standard

## Purpose

How this project shows that its Lean code is correct. In Lean, most "testing" is
**verification**: a proof that Lean accepts is checked by the kernel, which is stronger
than any test. Executable checks complement proofs for programs.

> Why Lean verification replaces conventional testing — the strategy shape, why a coverage
> ratchet does not apply, flaky-check policy, and AI-TDD — is recorded in
> [`quality-controls.md`](../development/quality-controls.md).

## The gate: the default build

- `lake build` builds and checks every module in the default targets (the `LearningLean`
  library and the executables). **It must pass with no errors and no warnings.**
- Warnings are treated as errors, because the warning `declaration uses 'sorry'` is how
  Lean reports an unfinished proof. **Mechanism:** the Lean option `warningAsError` set on
  the verified library in `lakefile.toml`
  (`[[lean_lib]] name = "LearningLean"`, `leanOptions = { warningAsError = true }`), so a
  plain `lake build` is the gate — locally and in CI, with no flag to remember. Verified
  in MVP-001 (Lean 4.36.0): a `sorry` in `LearningLean/` gives
  ``error: … declaration uses `sorry` `` and `build failed`. The `Exercises` library does
  not set the option, so `sorry` there stays a warning. (`lake build --wfail` would also
  work, but only when the flag is passed.)
- Run the full build before proposing a commit. CI runs the same build on every pull
  request.
- `Exercises/` is **not** part of the default build (ADR-002). A single exercise file is
  checked with `lake env lean Exercises/MvpNNN/<File>.lean`; warnings about `sorry` are
  expected there.

## The kinds of check

| Kind | Lean form | What it shows |
|------|-----------|---------------|
| Proof | `theorem` / `example` checked by the kernel | The statement holds — for all inputs |
| Definitional check | `example : f 3 = 6 := rfl` (or `by decide`) | A concrete value, checked at compile time |
| Executable assertion | `#guard f 3 == 6` | A concrete value, by evaluation, in the build |
| Expected output | `#guard_msgs in #eval …` / `#guard_msgs in #print axioms …` | The exact message output is what the docstring above it says |
| Program run | `lake exe <name>` | The compiled program behaves as expected end-to-end |

`#eval` and `#check` on their own are exploration tools — they print, but do not fail the
build. A check meant to *hold* must be a proof, `#guard`, or `#guard_msgs`. (Each command's
behaviour is confirmed in the installed Lean version in MVP-001 before it is relied on.)

## Axioms

- No `sorry`, `admit` or custom `axiom` in the verified library.
- Key theorems get an axiom check — `#print axioms <name>`, ideally wrapped in
  `#guard_msgs` so a change in axiom dependencies fails the build.
- The standard axioms `propext`, `Classical.choice` and `Quot.sound` are acceptable but
  are **documented** where they appear (e.g. a classical proof by contradiction uses
  `Classical.choice`). Anything else — `sorryAx`, a custom axiom, `Lean.ofReduceBool` from
  `native_decide` — is a failure to investigate.

## Principles

- Every finished example and proof in an MVP is in the verified build.
- Programs: property or correctness *proofs* where the MVP is about verification, `#guard`
  examples otherwise; include edge cases (empty list, zero).
- A bug in an earlier MVP's code is fixed together with a check (proof or `#guard`) that
  would have caught it.
- Everything is deterministic and offline once the toolchain and dependencies are
  downloaded.

## Coverage and flaky tests

- **No coverage metric.** No coverage tool exists for Lean; a kernel-checked proof covers
  all inputs by construction. See [`quality-controls.md`](../development/quality-controls.md).
- **Flaky tests** are not expected: elaboration is deterministic. If a check ever behaves
  non-deterministically (e.g. a timeout depending on machine load — `maxHeartbeats`), it
  is investigated and fixed, not retried. CI does not retry failed builds.

## AI-Assisted Test-Driven Development

When an AI tool writes code that ships (here: anything in the
verified library), a human-defined or human-reviewed specification of the desired
behaviour must exist **before** the implementation.

In this project:

- For a **proof**, the specification is the **theorem statement**. The learner writes or
  reviews and accepts the statement before Claude writes (or helps write) the proof.
- For a **program**, the specification is its `#guard` checks / expected output and, where
  relevant, the statement of its correctness theorem — written or reviewed by the learner
  before Claude writes the implementation.
- The check must fail (or the statement be unproved) before the implementation, and pass
  afterwards.
- Pedagogically, the learner also *attempts* the proof first (see
  [`learning-approach.md`](../development/learning-approach.md)). Throwaway exploration in a
  scratch file is exempt.

## Running

Planned commands, available once MVP-001 has created the Lake project:

```bash
lake build                                   # the gate
lake exe hello                               # run an executable
lake env lean LearningLean/Mvp001/Basics.lean   # check one file in the project environment
```
