# Roadmap

This roadmap describes the learning progression planned for Learning Lean, from a first
Hello World to reading research-level formalised mathematics.

Each roadmap area is implemented through one or more MVPs. An MVP here is a **learning
increment** with verifiable learning goals (see
[ADR-003](architecture/decisions/ADR-003-adapt-the-development-methodology-to-a-learning-project.md)).
Once an MVP document exists it is the source of truth for that step; this file stays a
lightweight index. MVPs after MVP-001 are written in detail only when the previous one is
closed, so the progression can adapt to what was actually learnt.

The order is a suggestion, not a schedule. Complexity rises step by step, and the next MVP
starts only when the learner says the current level is mastered.

---

## Current Status

Project initialized 2026-11-27: vision, roadmap, standards and architecture decisions
(ADR-001–003) are in place; no Lean code exists yet and the Lean toolchain is not yet
installed. **Active MVP:** [MVP-001 – Hello Lean](mvp/MVP-001-hello-lean.md), not started —
its [plan](plans/MVP-001-hello-lean.plan.md) awaits review. Day-to-day status lives in
[`learning-log.md`](learning-log.md).

---

## R1 – Foundations and tooling (Planned)

The toolchain, the project structure, the verification gates, and the first contact with
Lean as a language.

* [MVP-001 – Hello Lean](mvp/MVP-001-hello-lean.md) — Elan, Lake, VS Code, Infoview, `def`,
  `#check`, `#eval`, `IO`; a runnable Hello World, a verified build, CI.

## R2 – Functional programming (Planned)

Lean as a programming language, before it is used as a proof assistant.

* MVP-002 – Functional programming — functions, lambdas, pattern matching, inductive
  types, recursion, polymorphism; own functions over lists and numbers.

## R3 – Logic and proof (Planned)

Propositions as types, and the core proof techniques.

* MVP-003 – First proofs — `Prop`, propositions-as-types, `theorem`, `example`, `rfl`,
  `rw`, `simp`; simple equalities and properties of functions; computation vs. proof.
* MVP-004 – Formal logic — implication, conjunction, disjunction, negation, quantifiers,
  constructive vs. classical logic; `intro`, `apply`, `exact`, `cases`, contradiction.
* MVP-005 – Induction — `Nat`, structural induction, helper lemmas; a summation formula
  and a property of lists.

## R4 – Mathematics with Mathlib (Planned)

Mathlib is introduced here, when it adds learning value (an ADR will record the version and
how it is added).

* MVP-006 – Number theory — divisibility, parity, gcd, primes; prove that if *n²* is even
  then *n* is even; proof by contradiction.
* MVP-007 – Irrationality of √2 — rational and real numbers, reduced fractions; an own,
  step-by-step proof of `Irrational (Real.sqrt 2)`, compared with Mathlib's — which may not
  be used as the proof itself (see the special goal in
  [`LEARNING-LEAN.md`](LEARNING-LEAN.md)).
* MVP-009 – Classical mathematics — combine helper lemmas and earlier techniques; prove
  there are infinitely many primes.

## R5 – Formal verification (Planned)

Specifying and proving properties of programs.

* MVP-008 – Formal verification — specifications, invariants, correctness and
  termination; e.g. insertion sort, proved to return a sorted permutation of its input.

## R6 – Reading research formalisations (Planned)

* MVP-010 – Advanced mathematics — reading Mathlib code, dependencies, abstractions and
  axioms; study selected parts of [lsernau/grh-lean](https://github.com/lsernau/grh-lean)
  and map the missing mathematical prerequisites. Building the whole research project is
  not a requirement.

## Backlog of ideas to be implemented / fixed

* Decide whether Mathlib enters as a dependency of the whole package (simplest) or only
  for the R4+ modules — decided in MVP-006 with its own ADR.
* Evaluate a Lean formatter/linter set once one is established in the ecosystem (tracked as
  `GAP-FORMATTER` in [`quality-controls.md`](development/quality-controls.md#known-gaps)).

---

## Maintaining the Roadmap

- Update "Current Status" whenever an MVP opens or closes.
- Write an MVP document in full only when the previous MVP is closed; link it here then.
- Add a new `## R<n> – <Area>` section only when a genuinely new phase starts.
- Keep MVP links current — an MVP is the source of truth for its own scope.
