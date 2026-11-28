# Vision

## Purpose

Learning Lean is a personal learning project: its maintainer learns **Lean 4** as a
functional programming language and as an interactive theorem prover, step by step, with
Claude Code as tutor and development partner.

The main deliverable is **knowledge**. Code and machine-checked proofs are the concrete,
verifiable evidence that the knowledge is there.

---

## Vision

To be able to state mathematical claims precisely in Lean, construct their proofs
independently, verify algorithms, and read advanced formalised mathematics with
understanding.

The project should support:

* understanding functional programming, dependent types, logic and *proofs as objects*;
* formulating mathematical statements and constructing verified proofs without help;
* fluent use of Lean, Lake, VS Code, the Infoview and Mathlib;
* specifying and proving correctness of algorithms (formal verification);
* reading advanced formal proofs — such as the research artefact
  [lsernau/grh-lean](https://github.com/lsernau/grh-lean), whose README describes
  machine-checked proofs of RH and GRH that have not yet had full human review — and
  mapping the mathematics they depend on.

The project deliberately does **not** try to reproduce that research artefact. It is the
inspiration and the long-term reading target (MVP-010), not a goal to rebuild.

The learner has long programming experience and an academic background in mathematics, but
is new to Lean and to interactive theorem proving. Every level of the project is pitched at
that profile.

---

## Principles

* **Understanding before quantity.** A small proof the learner can explain beats a large
  one they cannot.
* **Rising complexity, one MVP at a time.** From Hello World to classical mathematics; the
  next MVP starts only when the learner says the current level is mastered.
* **Lean is the judge.** A finished proof is one Lean accepts, with no `sorry`, `admit` or
  custom axioms. Plausible reasoning is labelled as such, never presented as verified.
* **The learner tries first.** Hints before solutions; complete solutions on request.
* **Intuition, then formalisation.** Every proof is motivated mathematically before it is
  written in Lean.
* **No hidden shortcuts.** Where constructing a proof is the lesson, an existing Mathlib
  theorem is not used in its place; automation is explained, not used to hide the key idea.
* **Lightweight governance.** The project template's process and quality principles are kept, scaled
  to a single-learner project ([ADR-003](architecture/decisions/ADR-003-adapt-the-development-methodology-to-a-learning-project.md)).

---

## Origin

The project's original idea, including the suggested progression and the tutoring rules,
is preserved unchanged in [`LEARNING-LEAN.md`](LEARNING-LEAN.md). It proposed four files;
this repository maps them onto the template's structure:

| Idea document | This repository |
|---|---|
| `CLAUDE.md` (tutor instructions) | [`AGENTS.md`](../AGENTS.md) + [`docs/development/learning-approach.md`](development/learning-approach.md), with [`CLAUDE.md`](../CLAUDE.md) as a thin pointer |
| `ROADMAP.md` | [`docs/roadmap.md`](roadmap.md) and one MVP document per step in [`docs/mvp/`](mvp/) |
| `STATUS.md` | [`docs/learning-log.md`](learning-log.md) (current status, learning log, decisions and obstacles) |
| `BOOTSTRAP.md` | The project initialization itself, and [MVP-001](mvp/MVP-001-hello-lean.md) with its [plan](plans/MVP-001-hello-lean.plan.md) |
