# ADR

Architecture Decision Records.

## Naming

`ADR-001-short-decision.md`

Nygard format: title, status, context, decision, consequences. An accepted ADR is never
edited afterwards — if the decision changes, write a new ADR that supersedes it, with a link
between the two. See [`docs/standards/documentation.md`](../../standards/documentation.md)
and [`ADR-TEMPLATE.md`](ADR-TEMPLATE.md) in this directory for the exact section structure.

ADRs written during project initialization have status **Proposed**; they become
**Accepted** when the pull request that introduces them is approved.

## Index

| ADR | Decision | Status |
|-----|----------|--------|
| [ADR-001](ADR-001-use-lean-4-with-elan-and-lake.md) | Lean 4 is the only implementation language; Elan pins the toolchain, Lake builds | Proposed |
| [ADR-002](ADR-002-single-lake-package-with-one-module-tree-per-mvp.md) | One Lake package, one module tree per MVP, exercises outside the verified build | Proposed |
| [ADR-003](ADR-003-adapt-the-development-methodology-to-a-learning-project.md) | MVP = learning increment; technical *and* learning done; methodology deviations recorded, not silent | Proposed |
