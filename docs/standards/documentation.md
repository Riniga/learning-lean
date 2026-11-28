# Documentation Standard

> The README states purpose, runnable install/run/test commands, and an ownership/status
> line; documentation is updated in the **same** pull request as the change; ADRs use the
> Nygard format and an approved ADR is superseded, never edited. Runnable examples are
> validated by Lean itself — code in `.lean` files is checked by every build — but code
> blocks in Markdown are not (`GAP-DOCEXAMPLES` in
> [`quality-controls.md`](../development/quality-controls.md#known-gaps)).

## Language

Two kinds of text, two languages:

| Kind | Language | Examples |
|------|----------|----------|
| **Project documentation** — governance, architecture, standards, process, MVPs, plans, ADRs, README, instruction files | **English** | `AGENTS.md`, `docs/standards/*`, `docs/mvp/*`, `docs/plans/*` |
| **Learning material** — written for the learner to learn from | **Swedish** | `docs/lessons/*`, `docs/learning-log.md`, exercise instructions in `Exercises/` |

- Lean identifiers, docstrings and code comments are always English (see
  [`coding.md`](coding.md)), also inside Swedish lessons.
- Established English technical terms (tactic, goal, term, type class, Infoview) may be
  used in Swedish text; introduce a Swedish explanation the first time.
- The original idea document [`docs/LEARNING-LEAN.md`](../LEARNING-LEAN.md) is kept
  unchanged, in Swedish, as the project's source material.

File and folder names use English and `kebab-case` (Markdown), except Lean module files
and directories, which Lean requires to be `UpperCamelCase`.

## Format

Markdown (`.md`) for documentation; Lean (`.lean`) with module docstrings for code.

## Length and tone

Short and practical. Write for a reader who wants to understand quickly and move on to
doing. Lessons may be longer where the mathematics needs it — but a lesson introduces only
a few concepts.

## What documentation explains

Documentation explains **why** and **what**; Lean code (and its docstrings) explains
**how**. A lesson explains the mathematical idea and the Lean concepts; it does not repeat
a proof line by line that is already readable in the `.lean` file — it links to it.

## When to update documentation

In the same pull request as the change it describes. Triggers: structure changes, new or
changed setup steps, a new tool or dependency (incl. a toolchain bump), a standards change,
an MVP opening or closing (roadmap "Current Status", learning log).

## What not to document

Implementation details clear from the code; every definition (docstrings handle that);
decisions with no lasting impact; throwaway exploration.

## Architecture Decision Records

Significant decisions are recorded as ADRs in `docs/architecture/decisions/`, numbered
(`ADR-001-...md`, …), in the **Nygard format** (title, status, context, decision,
consequences), using [`ADR-TEMPLATE.md`](../architecture/decisions/ADR-TEMPLATE.md).

An **accepted ADR is never edited afterwards.** If the decision changes, a new ADR
supersedes it, with links both ways.

Create an ADR for: a new significant dependency (e.g. Mathlib), a toolchain strategy change,
a major structure change, or a change to how verification works.

## Document types

| Type | Location | Purpose |
|------|----------|---------|
| Vision | `docs/vision.md` | Long-term purpose and principles |
| Roadmap | `docs/roadmap.md` | Learning progression and MVP index |
| MVP | `docs/mvp/` | A learning increment: goals, scope, acceptance criteria |
| Implementation plan | `docs/plans/` | How an MVP is carried out, phase by phase |
| Lesson | `docs/lessons/` | Theory and intuition for one MVP (Swedish) |
| Learning log | `docs/learning-log.md` | Current status, session log, decisions and obstacles (Swedish) |
| Architecture overview | `docs/architecture/overview.md`, `current-state.md` | Structure, dependencies, current state |
| ADR | `docs/architecture/decisions/` | Significant decisions |
| Development | `docs/development/` | Setup, environment, tools, process, learning approach |
| Standards | `docs/standards/` | Coding, verification, Git, documentation, dependencies |
