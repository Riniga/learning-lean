# Plan: MVP-NNN – <short, concrete title>

<!--
Naming: MVP-NNN-<slug>.plan.md, next to docs/mvp/MVP-NNN-<slug>.md.
A plan answers HOW the linked MVP is carried out. See docs/development/methodology.md
"Implementation Plan" and docs/development/learning-approach.md.
-->

Reference: [`docs/mvp/MVP-NNN-<slug>.md`](../mvp/MVP-NNN-<slug>.md)

**Status:** Not started – awaiting plan review

## 0. Investigation

<!--
Before committing to a mechanism, investigate for real: check the installed Lean/Lake
version, confirm a tactic, lemma or Lake option exists and behaves as assumed (#check,
#print, a scratch build), measure a baseline. Record what you found, with commands and
results — especially anything that overturned an assumption in the MVP.
-->

## 1. Goal

What will exist when this plan is done, in implementation terms (modules, files, checks)
— and which learning goals each part serves.

## 2. Scope boundary

- **In:** the concrete files, modules and mechanisms this plan touches.
- **Out:** anything adjacent that is tempting to fold in — named explicitly.

## 3. Quality controls addressed

<!-- Decisions and known gaps in docs/development/quality-controls.md this plan touches or closes. Delete if none. -->

## 4. TODOs

<!--
Grouped in phases. Each phase states its learning goal (if any), and ends with a proposed
commit message (docs/standards/git.md). Each TODO is small, says how it is verified
(command, check, observation), and is checked off (- [x]) only when verified. Add a
"Result:" line under any TODO whose outcome differs from the plan.

Order inside a phase: lesson/concept first → statement or expected output agreed with the
learner (AI-TDD) → learner attempts → implementation/proof → verification → docs.
Docs, ADRs and current-state.md are updated in the same phase as the change they describe.
The last phase verifies the MVP's acceptance criteria one by one.
-->

### Phase 1 – <name>

*Learning goal:* …

- [ ] 1.1 … — *verify:* …

*Commit:* `<imperative message>`

## 5. Risks / open questions

<!-- What could go wrong, what is uncertain, what is deliberately deferred and why. A short
     STRIDE pass if the change has significant security impact (rare here). -->
