# Quality controls and known gaps

Which engineering controls apply to this project, which do not and why, and which are still
open. Decided once here under
[ADR-003](../architecture/decisions/ADR-003-adapt-the-development-methodology-to-a-learning-project.md);
plans and standards link here instead of repeating it.

**Project profile behind every decision below:** one maintainer who is also the only
learner; Lean 4 only; no deployed system, no users, no personal data, no secrets.

**Last updated:** 2026-11-28

---

## Decisions

### 1. Verification instead of conventional testing

The strategy is **kernel-checked proofs first, executable checks second**: theorems and
`example`s for anything stated as a property, `#guard`/`#guard_msgs` for concrete values and
expected output, a run of each executable in CI. The risk in this project is an *unfinished
or wrongly stated* proof, not an untested code path — so the gate is `lake build` with
warnings as errors (catches `sorry`) plus axiom checks of key theorems. See
[`testing.md`](../standards/testing.md).

**No coverage metric.** No coverage tool exists for Lean, and a kernel-checked theorem covers
all inputs of its statement by construction. "Verification cannot silently regress" is
provided instead by: every finished module being in the default build, warnings failing the
build, and `#guard_msgs`-wrapped `#print axioms` checks that fail if a proof starts depending
on `sorryAx` or an unexpected axiom.

### 2. Flaky checks and retries

Lean elaboration is deterministic. The only known source of non-determinism is resource
limits (`maxHeartbeats` timeouts on slower machines); such a case is fixed (simplify the proof
or raise the limit locally with a comment), never retried. CI does not retry failed builds.

### 3. AI-assisted test-driven development

For proofs the theorem **statement** is the specification; for programs the `#guard` checks /
expected output are. These are written or reviewed and accepted by the learner **before**
Claude writes a proof or implementation. Exploration in scratch files is exempt. See
[`testing.md`](../standards/testing.md#ai-assisted-test-driven-development).

### 4. Formatter, linter and complexity

`.editorconfig` (with a `.lean` section) sets the baseline. Lean 4 has no established,
binding automatic formatter and no complexity metric for proofs. Interim: Lean's built-in
linters on, their warnings fail the build; style and proof structure per
[`coding.md`](../standards/coding.md). The VS Code Lean server shows the same warnings while
typing, which is the practical local layer. Open gap: `GAP-FORMATTER`.

### 5. Dependencies

- **Locked** by design: `lean-toolchain` + `lake-manifest.json`.
- **SBOM, SCA and licence scanning: not applicable yet** — nothing is delivered or deployed,
  and no such tool understands Lake. The dependency surface is tiny (Lean toolchain; Mathlib
  from MVP-006), Apache-2.0, from the official `leanprover` / `leanprover-community`
  organizations. Licences are checked by hand when a dependency is added
  ([`dependencies.md`](../standards/dependencies.md)).
- **Updates:** Dependabot updates GitHub Actions; Lake dependencies are reviewed manually at
  the start of each MVP. Open gap: `GAP-LAKEUPDATES`.

### 6. Secure coding, SAST, DAST, threat modelling

No SAST tool has Lean rules; there is no running system for DAST; no external surface, auth
or sensitive data, so threat-modelling passes are expected to be rare (supply chain only).
**Not applicable yet** — revisit if the project ever ships a program that takes untrusted
input. See [`threat-modeling.md`](../standards/threat-modeling.md).

### 7. Secrets and AI data protection

`detect-secrets` in CI against `.secrets.baseline`; `.env` git-ignored. No local pre-commit
hook (it would need a local Python environment for one check on a repository with no
secrets) — open gap `GAP-PRECOMMIT`. Only public learning material enters an AI tool's
context. See [`secrets-rotation.md`](secrets-rotation.md).

### 8. Review and branch protection

Pull requests to `main` with branch protection ([`repo-settings.md`](repo-settings.md)).
Required approvals = 0 because non-author review is impossible with one maintainer — see
[EX-001](#ex-001--single-maintainer-no-non-author-review). Claude Code never commits, pushes
or merges without explicit approval. No CODEOWNERS (single owner).

### 9. Versioning, CI, environments, observability

- **Semantic Versioning: not applicable yet** — no releases; progress is identified by MVP.
- **No AI trailer in commit messages** — see [`git.md`](../standards/git.md).
- **CI on every pull request**, fast checks first (instruction-file and secret scans), then
  `lake build`; `main` kept green via required checks. Open gap until MVP-001: `GAP-CI`.
- **Feature flags, environments, observability: not applicable** — no deployed system.

### 10. Documentation

See [`documentation.md`](../standards/documentation.md). All Lean code is validated by the
build; code blocks in Markdown lessons are not — the rule is to put runnable code in `.lean`
files and link to it. Open gap: `GAP-DOCEXAMPLES`. Project documentation is in English;
learning material (lessons, learning log, exercise instructions) is in Swedish.

---

## Exceptions

### EX-001 — Single maintainer: no non-author review

| | |
|---|---|
| **Status** | Active |
| **Granted** | 2026-11-27 |
| **Responsible** | The repository maintainer |
| **Review** | When a second person contributes to the repository |

A personal learning project with one maintainer, who is also the only learner; approval by a
second human is impossible. Compensating controls: every change still goes through a pull
request with the Definition of Done checklist; CI (from MVP-001) must be green; the AI tool
never commits, pushes or merges on its own; the maintainer reviews every AI-written change
before committing it. Required approvals in the ruleset stay 0 while this exception is
active. Tracked as `GAP-REVIEW`.

---

## Known gaps

Rows are added when a gap is found and struck through (`~~GAP-ID~~`) when closed.
**Severity:** `H` blocks a core guarantee; `M` a required control that is scheduled or awaits
an owner decision; `L` a recommendation or polish item. **Owner:** `plan` (an MVP plan closes
it) or `owner` (a repository setting applied by the maintainer).

| ID | Sev. | Gap | Owner | Follow-up | Status |
|----|------|-----|-------|-----------|--------|
| GAP-CI | H | No working CI: `ci.yml` is the template's Python pipeline. No PR gate for `lake build`, secret scan or instruction-file scan | plan | [MVP-001](../plans/MVP-001-hello-lean.plan.md) phase 3 | open |
| GAP-BRANCHPROTECT | M | No branch protection on `main`; repository not hosted yet (decided: public, under `riniga`) | owner | MVP-001 TODO 3.7 | open |
| GAP-REVIEW | M | No non-author review possible (single maintainer) | owner | [EX-001](#ex-001--single-maintainer-no-non-author-review) | open (exception) |
| GAP-FORMATTER | M | No established automatic formatter for Lean 4 | plan | Revisit when one exists (decision 4) | open |
| GAP-DEPSEC | L | Dependency graph, Dependabot alerts and private vulnerability reporting not enabled | owner | MVP-001 TODO 3.7 | open |
| GAP-LAKEUPDATES | L | Lake dependencies have no automated update routine (Dependabot lacks Lake support) | plan | Manual check at the start of each MVP | open |
| GAP-PRECOMMIT | L | Secret scan runs only in CI, not as a local pre-commit hook | plan | Revisit if the project ever handles secrets | open |
| GAP-DOCEXAMPLES | L | Code blocks in Markdown lessons are not validated automatically | plan | Runnable code lives in `.lean` files, lessons link to it | open |
