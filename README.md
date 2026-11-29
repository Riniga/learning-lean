# Learning Lean

A personal learning project for **Lean 4** — functional programming, dependent types,
interactive theorem proving and formal verification — built up one small MVP at a time,
with Claude Code as tutor and development partner.

**Status:** initialized 2026-11-27. No Lean code yet; the active step is
[MVP-001 – Hello Lean](docs/mvp/MVP-001-hello-lean.md) (not started). Current state:
[`docs/learning-log.md`](docs/learning-log.md).
**Owner:** the repository maintainer (single learner, personal project).

## Vision

To state mathematical claims precisely in Lean, prove them independently, verify
algorithms, and read advanced formalised mathematics with understanding. See
[`docs/vision.md`](docs/vision.md); the original idea is kept in
[`docs/LEARNING-LEAN.md`](docs/LEARNING-LEAN.md).

## Workspace Structure

Planned layout ([ADR-002](docs/architecture/decisions/ADR-002-single-lake-package-with-one-module-tree-per-mvp.md));
the Lean parts are created in MVP-001:

```text
lean-toolchain        exact Lean version (planned)
lakefile.toml         Lake package configuration (planned)
LearningLean.lean     root module of the verified library (planned)
LearningLean/         verified examples and proofs, one directory per MVP (planned)
Exercises/            exercises, outside the verified build (planned)

docs/
    vision.md, roadmap.md, learning-log.md
    mvp/, plans/      learning increments and how they are implemented
    lessons/          lesson text per MVP, in Swedish (planned)
    architecture/     overview, current state, ADRs
    development/      setup, environment, tools, process, learning approach
    standards/        coding, verification, git, documentation, dependencies
```

## Getting Started

Not runnable yet — MVP-001 installs the toolchain and creates the Lake project. Once it is
done:

```bash
# one-time: install Elan + the VS Code Lean 4 extension (docs/development/setup.md)
git clone https://github.com/riniga/learning-lean.git && cd learning-lean
lake build          # downloads the pinned Lean version via Elan, then builds and verifies
lake exe hello      # runs Hello World
```

Then open the folder in VS Code and any `.lean` file: the Infoview shows types, goals and
`#eval` output. Full instructions: [`docs/development/setup.md`](docs/development/setup.md)
and [`environment.md`](docs/development/environment.md).

## Development Process

```text
Vision → Roadmap → MVP → Plan → Implementation → Test → Pull Request
```

An MVP here is a **learning increment** with a lesson, verified examples, exercises and
learning goals; it is closed only when it is both technically done (Lean accepts every
finished proof) and learning done (the learner says the level is mastered). See
[`docs/development/methodology.md`](docs/development/methodology.md),
[`docs/development/learning-approach.md`](docs/development/learning-approach.md) and
[`AGENTS.md`](AGENTS.md).

## Required GitHub Actions secrets

None.

## Documentation

| Area | Location |
|------|----------|
| Status and learning log | [`docs/learning-log.md`](docs/learning-log.md) |
| Roadmap | [`docs/roadmap.md`](docs/roadmap.md) |
| MVPs | [`docs/mvp/`](docs/mvp/) |
| Implementation plans | [`docs/plans/`](docs/plans/) |
| Architecture | [`docs/architecture/`](docs/architecture/) |
| Development process and learning approach | [`docs/development/`](docs/development/) |
| Standards | [`docs/standards/`](docs/standards/) |
| Quality controls and known gaps | [`docs/development/quality-controls.md`](docs/development/quality-controls.md) |
