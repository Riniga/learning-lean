# MVP-NNN – <short, concrete title>

<!--
Naming: MVP-001-short-name.md, MVP-002-short-name.md, ...
An MVP here is a LEARNING INCREMENT (ADR-003). It describes the desired outcome — what the
learner can do afterwards and what Lean will have verified — not how it is carried out
(that's the plan's job, docs/plans/TEMPLATE.md). See docs/development/methodology.md "MVP"
and docs/development/learning-approach.md.
-->

**Roadmap area:** R<n> – <area> · **Status:** Not started | In progress | Closed (YYYY-MM-DD)

## Purpose

Why learn this now? What does it build on from earlier MVPs, and what does it unlock?

## Learning Goals

What the learner can do after this MVP, stated so each can be checked — "can explain …",
"can prove … without help", "can write … and run it". A few goals, not a syllabus.

## Concepts Introduced

The new Lean concepts, tactics and (if any) library notions, in the order they will be
introduced. Each is explained before it is used.

## Context

What exists today that is relevant: earlier MVPs, lemmas to reuse, ADRs, open questions
from the learning log.

## Scope

- **Lesson:** what the theory part covers (`docs/lessons/MVP-NNN-<slug>.md`).
- **Worked examples:** what is shown and verified (`LearningLean/MvpNNN/`).
- **Exercises:** what the learner does themself (`Exercises/MvpNNN/`).
- **Technical work:** any tooling, structure or dependency change.

## Out of Scope

What is deliberately not included, and why — especially concepts that are tempting but
belong to a later MVP.

## Acceptance Criteria

Each criterion checkable — verified for real (build output, command, observation), not
asserted.

**Technical**

- `lake build` passes with no warnings; no `sorry`/`admit`/custom axioms in the verified
  build.
- …

**Learning** (judged by the learner)

- The learner has solved at least one exercise independently.
- The learner has explained or modified a proof/example.
- The learning log records what was verified, what was learnt and open questions.
- The learner says the level is mastered.

## Outcome at close (YYYY-MM-DD)

<!--
Fill in when the MVP is closed. Report honestly against each acceptance criterion,
including partial delivery and criteria not met, with the reason. A plain "delivered" /
"partially delivered" / "not delivered" verdict, then each criterion, with the evidence.
-->
