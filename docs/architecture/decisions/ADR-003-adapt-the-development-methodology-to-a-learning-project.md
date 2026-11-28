# ADR-003: Adapt the development methodology to a personal learning project

**Status:** Proposed
**Date:** 2026-11-27

## Context

The project template this repository was created from carries a document-driven process
(`Vision → Roadmap → MVP → Plan → Implementation → Test → Pull Request`) and a set of
engineering controls (CI gates, coverage, SAST, dependency scanning, branch protection,
review). Both were written for teams delivering software with user value.

This project is a **personal learning project**. Its main deliverable is the maintainer's
own understanding of Lean 4 and formal mathematics; code and proofs are the concrete,
checkable evidence of that learning. It has one maintainer, no deployed system, no users,
no personal data and no secrets. Claude Code acts as tutor and engineering partner.

Three things therefore need an explicit decision rather than a silent reinterpretation:

1. What an MVP is when the value is knowledge, not a feature.
2. When an MVP is "done" when the learner's understanding is part of the outcome.
3. How engineering controls apply when several of them have no target here (no
   deployment, no web surface) or no Lean tooling (formatter, coverage, SAST).

## Decision

**Keep the process and the governance; redefine the increment and the definition of done;
record which controls apply, and every gap, in
[`docs/development/quality-controls.md`](../../development/quality-controls.md).**

1. **An MVP is a learning increment.** Each MVP states verifiable learning goals and
   contains: a short lesson (theory), worked examples verified by Lean, exercises for the
   learner, and acceptance criteria. See the MVP template in
   [`docs/mvp/TEMPLATE.md`](../../mvp/TEMPLATE.md).
2. **Two separate completion criteria.** An MVP is closed only when *both* hold:
   - **Technically done** — every finished example and proof builds with `lake build`, no
     `sorry`/`admit`/custom axioms, axiom dependencies of key theorems inspected.
   - **Learning done** — the learner has solved at least one exercise independently,
     explained or modified a proof, and *says* they master the level. Claude never declares
     this on the learner's behalf, and does not start the next MVP before it.
3. **Roles.** The learner is the Product Team (owns vision, roadmap, MVPs, approves plans
   and completion). Claude Code supports the Engineering Team role *and* acts as tutor,
   following [`docs/development/learning-approach.md`](../../development/learning-approach.md).
4. **AI-TDD maps onto theorem statements.** For proofs, the theorem *statement* is the
   specification. It (or the `#guard`/expected output of an executable example) is written
   or reviewed by the learner **before** Claude writes a proof or implementation.
   Pedagogically, the learner also attempts the proof first.
5. **No Mathlib shortcuts where the proof is the lesson.** When the learning goal is to
   construct a proof, citing an existing Mathlib theorem that already proves it does not
   count. Mathlib lemmas for *surrounding* facts are allowed and must be named and
   explained.
6. **Governance is kept.** Work goes on branches through pull requests; Claude never
   commits, pushes or merges without explicit approval; ADRs record lasting decisions;
   documentation is updated in the same PR as the change.
7. **Controls are scaled, not deleted.** Where a control cannot apply (no deployment, no
   web surface, single maintainer) or has no Lean tooling, the reason is recorded in
   [`quality-controls.md`](../../development/quality-controls.md) — as a decision, an
   exception or an open gap.

## Consequences

**Benefits:**

- The process stays recognisable and reusable, while measuring what actually matters here:
  verified proofs *and* understanding.
- "Done" cannot be declared by the tool alone; the learner's own judgement is a required,
  explicit gate.
- Controls that do not apply are visible and reviewable, not implicit.

**Trade-offs:**

- MVPs move at the pace of learning, not of implementation; the roadmap is a suggested
  order, not a schedule.
- Several controls stay "not applicable" for as long as the project is a single-learner,
  non-deployed repository. That is accepted and tracked.
- The two-criteria completion adds a step (learning review) to every MVP.

## Alternatives considered

- **Drop the process and use a free-form study log**: rejected — the maintainer explicitly
  wants to keep the template's governance and quality principles, and the structure is
  useful for steering an AI tutor.
- **Apply every control unchanged**: rejected — it would require a coverage ratchet, SAST,
  SBOM and DAST for a repository with nothing to deploy and no tooling for those controls
  in Lean, producing gates that check nothing.
- **Use the idea document's own file set (`ROADMAP.md`, `STATUS.md`, `BOOTSTRAP.md`) instead
  of the template's**: rejected — the template already has homes for these
  (`docs/roadmap.md`, `docs/learning-log.md`, and the MVP-001 plan). The mapping is recorded
  in [`docs/vision.md`](../../vision.md).
