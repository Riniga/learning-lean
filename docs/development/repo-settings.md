# Repository settings (owner-applied)

Some controls are **GitHub repository settings**, not files in the repo. They cannot be
committed — the owner applies them in the GitHub UI (or via `gh api`). This is the
checklist.

> **Status: not yet applied.** The repository has no remote yet (checked 2026-11-28).
> Decided 2026-11-27: it becomes a **public** repository under <https://github.com/riniga/>,
> created by the maintainer in MVP-001 phase 3. Apply this checklist right after, and record
> the date and ruleset id here. Each setting is tracked as a known gap in
> [`quality-controls.md`](quality-controls.md#known-gaps) until applied
> (`GAP-BRANCHPROTECT`, `GAP-DEPSEC`).

---

## 1. Branch protection on `main`

Applied as a **repository ruleset** (Settings → Rules → Rulesets) targeting
`~DEFAULT_BRANCH`, or as a classic branch-protection rule.

| Setting | Value | Why |
|---------|-------|-----|
| Require a pull request before merging | **on** | Every change to `main` is reviewed, including AI-written changes |
| Required approvals | **0** — single maintainer; documented exception [EX-001](quality-controls.md#ex-001--single-maintainer-no-non-author-review). Raise to 1 if a second reviewer ever joins | Non-author review is impossible with one maintainer |
| Require conversation resolution before merging | **on** | Review comments are not lost |
| Require status checks to pass before merging | **on** — the CI jobs (`Instruction file scan`, `Secret scan`, and from MVP-001 phase 3 `Lean build`) | `main` always builds |
| Require branches to be up to date before merging | **on** | The checks ran against what is actually merged |
| Block force pushes | **on** | [git.md](../standards/git.md) |
| Block branch deletion | **on** | git.md |

The **bypass list stays empty** — no roles, apps or deploy keys, admins included. A
guardrail the owner's own token can skip is not a technical guardrail.

Each CI job's `name:` is its status-check context. A check appears in the ruleset search
only after it has run once on a pull request.

```bash
gh api repos/<owner>/<repo>/rulesets            # inspect
```

## 2. Access for AI-tool / bot accounts

No AI tool has write access to the repository. Claude Code works in the local clone; the
maintainer commits and pushes. If that ever changes: branch + pull request only, subject to
the same ruleset, never a self-merge.

## 3. Dependency security

- **Dependabot version updates** for GitHub Actions — committed in
  `.github/dependabot.yml`.
- **Dependency graph** and **Dependabot alerts** — enable in Settings → Security once hosted.
  They cover GitHub Actions; Lake dependencies are not supported (see
  [`dependencies.md`](../standards/dependencies.md)).
- **Private vulnerability reporting** — enable, so [`SECURITY.md`](../../SECURITY.md)'s
  reporting route exists.

---

## Owner checklist

- [x] Confirmed that all content may be public (MVP-001 TODO 3.4) — organization-specific
      material removed 2026-11-28.
- [ ] Public repository created under `riniga`; name and description recorded here.
- [ ] Ruleset on `main` per section 1 — record ruleset id and date here.
- [ ] Bypass list confirmed empty.
- [ ] CI jobs added as required status checks (after their first run).
- [ ] Dependency graph, Dependabot alerts and private vulnerability reporting enabled.
