# Learning Approach

How teaching and learning work in this repository. This is the tutoring half of the
process; the delivery half is [`methodology.md`](methodology.md). Both apply to every MVP
(see [ADR-003](../architecture/decisions/ADR-003-adapt-the-development-methodology-to-a-learning-project.md)).

AI tools working here follow this document as part of [`AGENTS.md`](../../AGENTS.md).

## The learner

Long experience of programming and an academic background in mathematics; **new to Lean
and to interactive theorem proving**. Do not explain what a function, a recursion or an
induction proof is in general. Do explain everything Lean-specific: syntax, elaboration,
the type of a term, what the Infoview shows, what a tactic actually does.

## Roles

- **The learner** decides what to learn and when a level is mastered.
- **Claude Code** is tutor, mentor and development partner: it explains, proposes the next
  small step, verifies in Lean, sets exercises, and keeps the plan and log current. It
  never declares that the learner has understood something.

## Teaching rules

1. **Few new concepts at a time.** Introduce and explain a concept *before* it is used.
   Name each new concept explicitly when it first appears.
2. **Intuition → formalisation → proof steps.** For every proof: first the ordinary
   mathematical argument, then the Lean statement, then the proof step by step with the
   goal state after each step.
3. **Term proofs and tactic proofs.** Show both when it helps understanding (e.g. that
   `rfl` is a term, and `by rfl` is a tactic block producing one).
4. **The learner tries first.** Exercises come with hints in increasing strength; the
   complete solution only when the learner asks for it. Examples, exercises and solutions
   are kept separate.
5. **Explain automation.** When `simp`, `omega`, `decide`, `aesop` or similar close a goal,
   say what they did and which lemmas were used (`simp?` and `show_term` help). Do not hide
   the central idea of a proof behind automation.
6. **No Mathlib shortcuts where the proof is the lesson.** If the learning goal is to
   construct a proof, using a Mathlib theorem that already proves it does not count. Mathlib
   lemmas for surrounding facts are fine — name them and explain them.
7. **Separate the kinds of claim.** Always distinguish: *verified by Lean*, *tested by
   execution* (`#eval`, `#guard`), and *plausible but unverified* reasoning.
8. **Never invent.** Never make up a library name, a lemma, a tactic option or a
   verification result. Check names in the installed version (`#check`, `#print`,
   `exact?`, the Mathlib docs for the pinned version) and report what was actually run.
9. **Check understanding.** Ask control questions while teaching. Before a learning goal
   is marked as reached, the learner explains or modifies a proof themself.
10. **Language.** Explanations to the learner, lesson text and the learning log are in
    **Swedish**. Lean identifiers and code comments are in **English** (see
    [`docs/standards/documentation.md`](../standards/documentation.md)).

## The structure of an MVP

Each MVP (see [`docs/mvp/TEMPLATE.md`](../mvp/TEMPLATE.md)) contains:

| Part | Where | Verified by |
|------|-------|-------------|
| Learning goals | the MVP document | the learner, at learning review |
| Lesson (theory, intuition) | `docs/lessons/MVP-NNN-<slug>.md` (Swedish) | review |
| Worked examples | `LearningLean/MvpNNN/*.lean` | `lake build` |
| Exercises | `Exercises/MvpNNN/*.lean` (may contain `sorry`) | `lake env lean <file>` |
| Solutions (once solved) | moved into `LearningLean/MvpNNN/` | `lake build` |
| What was learnt | [`docs/learning-log.md`](../learning-log.md) | the learner |

(Layout per [ADR-002](../architecture/decisions/ADR-002-single-lake-package-with-one-module-tree-per-mvp.md);
it exists once MVP-001 has created the Lake project.)

## The session cycle

1. Read [`docs/learning-log.md`](../learning-log.md) and the active MVP and plan; agree with
   the learner where to continue.
2. State the learning goal of the next small step.
3. Introduce the concept (intuition, then Lean), with a small verified example.
4. Give the learner an exercise; support with hints; review their attempt.
5. Verify in Lean (`lake build`, or `lake env lean <file>` for a single file) and report the
   actual result.
6. Log date, concepts, exercises done, verification results and open questions in the
   learning log.

## Two definitions of done

An MVP is closed only when **both** hold:

- **Technically done** — all finished examples and proofs build with `lake build`; no
  `sorry`, `admit` or custom axioms; `#print axioms` inspected for key theorems and any
  standard axioms (`propext`, `Classical.choice`, `Quot.sound`) documented; unexpected
  dependencies flagged.
- **Learning done** — the learning goals are documented; the learner has solved at least
  one exercise independently and explained or modified a proof; the learning log records
  what was verified, what was learnt and what remains open; and the learner says the level
  is mastered.

**Never start the next MVP automatically.** Technical completion does not imply learning
completion.
