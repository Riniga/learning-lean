# Development Methodology

> **Scope of this document.** This is the lightweight **project process** — how work flows
> from Vision through Roadmap, MVP, Plan, Implementation and Pull Request. It is **not** the
> complete engineering standard: the rules are in [`docs/standards/`](../standards/), and
> which quality controls apply — with exceptions and known gaps — is in
> [`quality-controls.md`](quality-controls.md).
>
> This repository is a **personal learning project** (see
> [ADR-003](../architecture/decisions/ADR-003-adapt-the-development-methodology-to-a-learning-project.md)).
> The process below is the project template's, with three adaptations: an MVP is a *learning
> increment*, completion has a *learning* criterion next to the technical one, and Claude
> Code acts as *tutor*. The teaching side is in [`learning-approach.md`](learning-approach.md).

## Purpose

Keep the process simple, useful and sustainable: documents support thinking, planning and
learning — they must not become a burden. The process works for a human learner and an AI
tutor together, and evolves incrementally as the project does.

---

## Core Idea

```text
Vision
    ↓
Roadmap
    ↓
MVP                 (a learning increment)
    ↓
Implementation Plan
    ↓
Plan Review         (by the learner)
    ↓
Implementation      (lessons, verified examples, exercises — one phase at a time)
    ↓
MVP Review          (technically done + learning done)
    ↓
Pull Request
    ↓
Continuous Improvement
```

| Document | Purpose |
| -------- | ------- |
| Vision | The long-term direction |
| Roadmap | The suggested learning progression |
| MVP | One learning increment: goals, scope, acceptance criteria |
| Plan | How the MVP is carried out, phase by phase |
| Lesson | Theory and intuition for the MVP (Swedish) |
| Lean code | Verified examples, proofs and programs — the source of truth |
| Learning log | Current status and what was actually learnt |
| ADR | Important decisions |

---

## Roles

### Product Team — the learner

Decides **what** to learn and **when** a level is mastered: maintains the vision and
roadmap, approves MVPs and plans, does the exercises, and approves MVP completion —
including the learning criterion, which only the learner can judge.

### Engineering Team — the learner, supported by Claude Code

Decides **how** the approved MVP is carried out: writes the plan, prepares lessons and
verified examples, sets exercises, keeps the plan and learning log current, verifies with
Lean, prepares pull requests.

Claude Code supports both roles and acts as tutor, but does not replace the learner's
judgement — in particular it never declares that the learner has understood something.

---

## Directory Structure

```text
docs/
├── vision.md
├── roadmap.md
├── learning-log.md
├── mvp/            TEMPLATE.md, MVP-NNN-<slug>.md
├── plans/          TEMPLATE.md, MVP-NNN-<slug>.plan.md
├── lessons/        MVP-NNN-<slug>.md (planned, from MVP-001)
├── architecture/   overview.md, current-state.md, decisions/
├── development/    setup, environment, tools, methodology, learning-approach, repo-settings
└── standards/      coding, testing, git, documentation, dependencies, threat-modeling
```

Lean code lives at the repository root (`LearningLean/`, `Exercises/`) per
[ADR-002](../architecture/decisions/ADR-002-single-lake-package-with-one-module-tree-per-mvp.md).
Keep the structure small; add folders only for a clear, recurring need.

---

## Roadmap

`docs/roadmap.md` — the learning progression in areas (R1, R2, …), each with its MVPs.
Lightweight; the order is a suggestion that adapts to what is actually learnt.

---

## MVP

An MVP is a **learning increment**. It answers:

* Why learn this now — what does it build on, and what does it unlock?
* Which learning goals, stated so they can be checked?
* What is included (concepts, examples, exercises) and what is not?
* What are the acceptance criteria — technical *and* learning?

Location `docs/mvp/`, naming `MVP-001-short-name.md`, template
[`docs/mvp/TEMPLATE.md`](../mvp/TEMPLATE.md).

Only the next MVP is written in detail; later ones stay one line in the roadmap until the
previous MVP is closed.

---

## Implementation Plan

Before implementation starts, the plan answers:

* How will the MVP be carried out — which lessons, examples, exercises, in which order?
* Which files are affected?
* What are the phases and TODOs, and how is each verified?
* Which learning goal does each phase serve?
* Are there risks or open questions?
* Does the change have significant security impact? (Rarely here — supply chain at most.
  If so, a short STRIDE pass, see [`threat-modeling.md`](../standards/threat-modeling.md).)

Location `docs/plans/`, naming `MVP-001-short-name.plan.md`, template
[`docs/plans/TEMPLATE.md`](../plans/TEMPLATE.md). Plans are broken into small numbered
TODOs grouped into phases, each phase ending with a proposed commit message.

The learner reviews and approves the plan before implementation begins.

---

## Implementation

* One plan item at a time; small, reviewable changes.
* Concepts are introduced (lesson) before they are used (examples), and the learner
  attempts exercises before solutions are shown.
* Statements and expected outputs are agreed with the learner before proofs and
  implementations are written (AI-TDD, see [`testing.md`](../standards/testing.md)).
* `lake build` passes before every commit.
* Update the plan and the learning log as work completes or the approach changes.
* No work outside the agreed scope without updating the MVP or plan.

---

## MVP Review

Before an MVP is complete:

* All plan items are done (or carry a "Result:" note explaining the deviation).
* Every acceptance criterion is verified against the real system, one by one.
* **Technically done:** `lake build` passes, no `sorry`/`admit`/custom axioms, axioms of
  key theorems inspected.
* **Learning done:** the learner has solved at least one exercise independently, explained
  or modified a proof, and says the level is mastered.
* Documentation (lesson, learning log, roadmap status, architecture docs) is current;
  decisions are ADRs.
* The MVP's "Outcome at close" is written honestly.

The prompt in [`docs/claude-prompts/complete-mvp.md`](../claude-prompts/complete-mvp.md)
walks through this review.

**The next MVP is never started automatically.**

---

## Architecture

`docs/architecture/overview.md` (full picture) and `current-state.md` (quick scan) describe
the Lake package, modules per MVP, dependencies and the build/verification process — kept
current in the same PR as any structural change. Planned structure is marked as planned.

---

## Architecture Decision Records

`docs/architecture/decisions/`, naming `ADR-NNN-short-decision.md`. Write one for decisions
with long-term impact: the toolchain strategy, the package structure, adding Mathlib,
changing how verification works. Small decisions do not need ADRs.

---

## AI-Assisted Workflow

1. Read the learning log, the vision and the roadmap.
2. Read the active MVP and plan, the relevant architecture and standards.
3. Create or update the plan; the learner approves it before implementation.
4. Teach and implement one plan item at a time, following
   [`learning-approach.md`](learning-approach.md).
5. Verify with Lean; report the commands actually run.
6. Update the plan and the learning log continuously.
7. MVP Review before the pull request.

Bootstrap prompts: [`docs/claude-prompts/`](../claude-prompts/) (`create-plan-prompt.md`
for MVP-002 onwards, `complete-mvp.md` for MVP Review).

---

## Document Types We Avoid by Default

No separate documents per definition, lemma, idea or minor design choice — MVPs, plans,
lessons, the learning log, code and ADRs cover them. If a document is not used, it should
not exist.

---

## Continuous Improvement

Each closed MVP is a chance to refine the vision, adjust the roadmap order, improve this
process, the learning approach, the standards and the templates.

---

## Guiding Principles

* Keep the process simple.
* One MVP at a time; the next only when the current level is mastered.
* Understanding over quantity of code.
* Lean is the judge of correctness; the learner is the judge of understanding.
* Let MVPs define what to learn, plans how, and code the proof.
* Avoid duplicate documentation.
