<!--
  Pull request template.
  The Definition of Done is scaled to this learning project (ADR-003,
  docs/development/quality-controls.md). Items marked
  N/A carry a one-line reason.
-->

## Purpose

<!-- What does this change do, and why? One short paragraph. -->

## Linked MVP / plan

<!-- e.g. docs/mvp/MVP-001-hello-lean.md, docs/plans/MVP-001-hello-lean.plan.md, phase N -->
-

## AI assistance

- [ ] An AI tool (Claude Code / GitHub Copilot / other) contributed to this change
  - Tool(s): <!-- name them -->
- [ ] No AI tool was used

## Definition of Done

- [ ] **Build gate** — `lake build` passes with no errors and no warnings; CI `Lean build`
  green ([`testing.md`](../docs/standards/testing.md))
- [ ] **No placeholders** — no `sorry`, `admit`, custom `axiom` or `native_decide` in
  `LearningLean/`; `#print axioms` checked for key theorems, standard axioms documented
  ([`testing.md`](../docs/standards/testing.md))
- [ ] **Specification before implementation** — theorem statements / `#guard` expectations
  were written or reviewed by the maintainer before AI-written proofs or code
  ([`testing.md`](../docs/standards/testing.md#ai-assisted-test-driven-development)) *(N/A if no AI-written
  Lean code)*
- [ ] **Code standard** — naming, docstrings and proof structure per
  [`coding.md`](../docs/standards/coding.md)
- [ ] **Review** — the maintainer has reviewed every change, including all AI-written code;
  no non-author approval possible ([EX-001](../docs/development/quality-controls.md#ex-001--single-maintainer-no-non-author-review))
- [ ] **Security checks** — `Secret scan` and `Instruction file scan` green; dependency
  changes (toolchain, Lake, Actions) pinned and justified
  ([`dependencies.md`](../docs/standards/dependencies.md))
- [ ] **No secrets** in the code or its history
- [ ] **Documentation** — plan, lesson, learning log, roadmap status and architecture docs
  updated **in this PR** ([`documentation.md`](../docs/standards/documentation.md))
- [ ] **AI action rules met** — no AI commit/push/merge without explicit approval
  ([`AGENTS.md`](../AGENTS.md))
  *(N/A if no AI assistance)*
- [ ] **MVP closed?** — if this PR closes an MVP: both technically done and learning done,
  "Outcome at close" written ([`methodology.md`](../docs/development/methodology.md))
  *(N/A otherwise)*

## Notes for the reviewer

<!-- A deliberate deviation, a follow-up left for later, a risk. -->
