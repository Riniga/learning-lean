# Plan: MVP-001 – Hello Lean

Reference: [`docs/mvp/MVP-001-hello-lean.md`](../mvp/MVP-001-hello-lean.md)

**Status:** In progress — phase 1 (plan approved 2026-11-27)

## 0. Investigation

Done at project initialization, 2026-11-27, on the maintainer's machine (Windows 11,
PowerShell 5.1), read-only:

| Check | Command | Result |
|-------|---------|--------|
| Git | `git --version` | 2.56.1.windows.1 |
| Repository | `git status`, `git log`, `git remote -v` | on `main`, one commit (`inital code`), **no remote** |
| Elan / Lean / Lake | `Get-Command elan, lean, lake`; `Test-Path ~/.elan` | **none installed**; `~/.elan` absent |
| VS Code | `Get-Command code` | installed |
| VS Code Lean 4 extension | `code --list-extensions` | **not installed** (13 extensions, none Lean) |
| Python / Conda | `Get-Command python, conda` | `python` is only the Windows Store alias; no Conda |

Consequences for the plan:

- The MVP cannot assume any Lean tooling: phase 1 installs it, with explicit approval.
- No local Python is needed or available — CI-only tools (secret scan, instruction-file
  scan) stay in CI (ADR-001).
- With no remote, CI cannot run yet. Decided 2026-11-27: the repository becomes a
  **public** repository under `riniga` on GitHub; the maintainer creates it when asked in
  phase 3 (TODO 3.5).
- The Python scaffolding, `dast.yml`, the UAT checklist and the template examples were
  removed at initialization (approved 2026-11-27); only `ci.yml` remains to be replaced.

**Phase 1 findings (2026-11-27)**

*TODO 1.1 — official install route and Lean version* (read: <https://lean-lang.org/install/>,
<https://lean-lang.org/install/manual/>, <https://github.com/leanprover/lean4/releases>,
<https://github.com/leanprover/elan>):

- **Recommended route:** VS Code and the official Lean 4 extension (`leanprover.lean4`),
  then the extension's **setup guide**, which installs Elan. Manual installation is the
  documented alternative; the manual page "strongly" advises the recommended procedure.
- **Manual Windows commands** (official, verbatim):
  `curl -O --location https://elan.lean-lang.org/elan-init.ps1`,
  `powershell -ExecutionPolicy Bypass -f elan-init.ps1`, `del elan-init.ps1`; choose `1`
  (default installation), then reopen the terminal. The script URL is
  `https://elan.lean-lang.org/elan-init.ps1`, **not** the raw GitHub URL that
  `setup.md` assumed. In Windows PowerShell 5.1, `curl` is an alias for
  `Invoke-WebRequest`, so the command must be written `curl.exe` there (or run from
  Command Prompt).
- **Prerequisites:** Git (installed, 2.56.1) and curl (`curl.exe` ships with Windows 11).
  VS Code with "Add to PATH" (confirmed: `code` is on PATH).
- **Latest stable Lean:** `v4.36.0`, released 16 Nov (marked "Latest" on GitHub). Newer
  pre-release `v4.37.0-rc1` (18 Nov) is excluded: stable releases only
  ([`dependencies.md`](../standards/dependencies.md)). **Chosen: `leanprover/lean4:v4.36.0`.**
- Elan's own version is not shown on these pages; it is recorded from `elan --version`
  after installation (1.3).

*TODO 1.4 — partial results (paused 2026-11-27):*

- `elan toolchain install leanprover/lean4:v4.36.0` → installed; `lean --version` →
  `Lean (version 4.36.0, x86_64-w64-windows-gnu, commit 611c117b…, Release)`;
  `lake --version` → `Lake version 5.0.0-src+611c117 (Lean version 4.36.0)`.
- `lake new probe .toml` (scratch dir) generates: `lakefile.toml` with top-level
  `name`, `version`, `defaultTargets = ["probe"]`, a `[[lean_lib]]` table (`name`) and a
  `[[lean_exe]]` table (`name`, `root = "Main"`); `lean-toolchain`; `Main.lean`;
  `Probe.lean` + `Probe/Basic.lean`; `.gitignore` (`/.lake`); and
  `.github/workflows/lean_action_ci.yml` using `actions/checkout@v7` +
  `leanprover/lean-action@v1` (input for 3.1).
- `lake build` → "Build completed successfully (11 jobs)".
- `lake --help` lists `--wfail` ("fail build if warnings are logged", same as
  `--fail-level=warning`) — the expected gate mechanism exists; not yet tested with
  `sorry`.
- **Blocker found:** `lake exe probe` → `error: access is denied. (error code: 5)`.
  Running `probe.exe` directly fails the same way, also after copying it into the
  repository (`.local/probe-test/`). An AppLocker policy is applied on this machine
  (AppLocker event log, id 8001). `lean.exe`/`lake.exe` under `%USERPROFILE%\.elan` run
  fine. Hypothesis: the machine's application-control policy blocks unsigned
  executables built locally. This threatens AC 5 (`lake exe hello`) — to be resolved
  before phase 4 (options: check the blocking event/policy with IT, run programs via
  `lean --run` / `#eval main` instead of a compiled exe, or build on a machine without
  the policy).

*TODO 1.4 — completed on the second development machine (2026-11-28):*

- Elan 4.4.0; the first `lake build` downloaded `lean-4.36.0-windows.tar.zst` (587 MiB).
  `elan show` → `leanprover/lean4:v4.36.0`; `lean --version`/`lake --version` identical to
  the first machine. `code --list-extensions` lists `leanprover.lean4`.
- `lake build` in the repository before phase 2 fails as expected: `no configuration file
  with a supported extension` (no `lakefile.toml` yet).
- `lake new probe .toml` in `D:\scratch` generated the same layout as above:
  `lakefile.toml` (`name = "probe"`, `version = "0.1.0"`, `defaultTargets = ["probe"]`,
  `[[lean_lib]] name = "Probe"`, `[[lean_exe]] name = "probe"`, `root = "Main"`),
  `lean-toolchain` (`leanprover/lean4:v4.36.0`), `Main.lean`, `Probe.lean`,
  `Probe/Basic.lean`.
- `lake build` → `.lake/build/bin/probe.exe` built. `lake exe probe` → `Hello, world!`
  (with an added `#check hello` the build also logged `hello : String`).
- **The AppLocker blocker does not apply on this machine:** locally built executables run.
  AC 5 (`lake exe hello`) is verifiable here; on the first machine it remains blocked.

*TODO 1.5 — results (2026-11-28, Lean 4.36.0, second machine).* Learner ran `lake build`
in `D:\scratch\probe`; Claude reproduced each case with `lean <file>` in its own scratch
directory:

- (a) `theorem tmp : 1 = 1 := sorry` → ``warning: declaration uses `sorry` ``; **plain
  `lake build` succeeds** (`lean` exit 0). `lake build --wfail` → fails. So the gate
  needs `--wfail` (or an equivalent option); `sorry` alone is not an error.
- (b) `#guard double 2 = 5` → ``error: Expression decide (double 2 = 5) did not evaluate
  to `true` ``; build fails. A `#guard` on a declaration that uses `sorry` → `error: cannot
  evaluate code because 'hello' uses 'sorry' and/or contains errors`.
- (c) `#print axioms double` (axiom-free `def`) → `'double' does not depend on any
  axioms`; with `sorry` → `'tmp' depends on axioms: [sorryAx]`. `#print axioms` alone only
  logs info and never fails a build; `#print axioms` without a name → ``Unknown constant
  `axioms` ``. Asserting it works:
  `/-- info: 'hello' does not depend on any axioms -/ #guard_msgs in #print axioms hello`
  → no output, exit 0; after `def hello : String := sorry` → ``error: ❌️ Docstring on
  `#guard_msgs` does not match generated message`` with a `-`/`+` diff; build fails.

**Still to investigate — in phase 1, against the installed versions, before relying on
them** (this plan states the expected behaviour; each item gets a "Result:" line):

- The current stable Lean release and the officially recommended Windows install route.
- What `lake new`/`lake init` generates with a TOML config, and the exact `lakefile.toml`
  keys for libraries, executables and `defaultTargets`.
- How to make warnings fail the build (expected: `lake build --wfail`; alternative: a Lean
  option in `lakefile.toml`).
- The exact output of `#print axioms` for a declaration with no axioms, and whether
  `#guard_msgs` can assert it.
- Which version of `leanprover/lean-action` is current and which inputs it takes.

## 1. Goal

When the plan is done:

- Elan and the VS Code Lean 4 extension are installed; `lean-toolchain` pins one stable
  Lean release.
- A Lake package `LearningLean` at the repository root (ADR-002) with: the verified library
  `LearningLean` (root `LearningLean.lean`, modules under `LearningLean/Mvp001/`), the
  `Exercises` library outside the default targets, and the `hello` executable.
- `lake build` is the gate: it fails on any warning, so on any `sorry`.
- `.github/workflows/ci.yml` runs the instruction-file scan, the secret scan and the Lean
  build on every pull request, green on a public GitHub repository under `riniga` with
  branch protection on `main`.
- `docs/lessons/MVP-001-hello-lean.md` (Swedish) teaches the MVP's concepts; worked
  examples are verified; the learner has solved the introductory exercise.
- Setup, environment, testing and architecture docs describe the verified reality.

Learning goals served: LG1–2 by phases 1–2, LG3 and LG5 by phase 4, LG4 and LG6 by phase 5
(numbering as in the MVP).

## 2. Scope boundary

- **In:** `lean-toolchain`, `lakefile.toml`, `LearningLean.lean`, `LearningLean/Mvp001/`,
  `Exercises/Mvp001/`, `docs/lessons/MVP-001-hello-lean.md`, `.github/workflows/ci.yml`,
  connecting the public GitHub remote (the maintainer creates the repository and applies
  its settings), updates to `docs/development/{setup,
  environment,tools,repo-settings}.md`, `docs/standards/testing.md`,
  `docs/architecture/{overview,current-state}.md`, the known gaps in `quality-controls.md`, the learning log and
  the roadmap status.
- **Out:**
  - Pattern matching, recursion, inductive types, `Prop`/tactics beyond `rfl` (MVP-002/003).
  - Monads and `do`-notation beyond a straight sequence of `IO` actions.
  - Mathlib (MVP-006) — not even "to try it".
  - A Lean formatter, a local pre-commit hook.
  - Building or cloning grh-lean.

## 3. Quality controls addressed

See [`quality-controls.md`](../development/quality-controls.md).

- CI on pull requests: closes `GAP-CI` (a green `main` also needs the owner-applied
  ruleset, `GAP-BRANCHPROTECT`).
- Dependencies locked: toolchain pinned in `lean-toolchain` (decision 5).
- Build-as-verification gate and AI-TDD in its Lean form (decisions 1 and 3).
- Secret scan and instruction-file scan kept in the new CI (decision 7).

## 4. TODOs

Every install or environment change needs the maintainer's explicit approval at the
moment it is done. Commands the learner should run themself for learning value are marked
**(learner)**.

### Phase 1 – Toolchain: install and investigate

*Learning goal:* LG1 — what Elan, a toolchain and Lake are.

- [x] 1.1 Read the official install page (<https://lean-lang.org/install/>) and the Lean
      releases page; record the recommended Windows route and the latest **stable**
      release in §0. — *verify:* URLs and version written in §0 with the date.
      Result: recommended route is the VS Code extension's setup guide (installs Elan);
      the manual installer URL differs from what `setup.md` assumed. Chosen version
      `v4.36.0`. See §0 "Phase 1 findings".
- [x] 1.2 **(learner, after approval)** Install the VS Code Lean 4 extension. —
      *verify:* `code --list-extensions` lists `leanprover.lean4`.
      Result: confirmed 2026-11-27. Question raised: use a Conda environment for Lean?
      Recommendation: no (awaiting the learner's decision) — Elan + `lean-toolchain`
      already are the per-project environment, and
      conda-forge has no `lean`/`elan` package (anaconda.org/conda-forge/{lean,elan}
      return 404). Consistent with ADR-001.
- [x] 1.3 **(learner, after approval)** Install Elan by the route from 1.1. — *verify:*
      new terminal: `elan --version` prints a version; `elan show` runs.
      Result (2026-11-27, via the extension's setup guide): `elan 4.4.0 (3cc76985a
      2026-11-18)`; `elan show` → `leanprover/lean4:v4.36.0 (resolved from default
      'leanprover/lean4:stable')`, "no installed toolchains" (the toolchain is downloaded
      on first use). `lake.exe` is on PATH under `%USERPROFILE%\.elan\bin`. Harmless
      warning before the first toolchain exists: `could not canonicalize path:
      '...\.elan\toolchains'`. Learner confirmed: Elan, not Conda.
- [x] 1.4 In a scratch directory **outside the repository**, create a throwaway project
      with `lake new` (TOML config) on the chosen version; build and run it. Record the
      generated `lakefile.toml` and the keys for `lean_lib`, `lean_exe`, `defaultTargets`.
      — *verify:* `lake build` and `lake exe <name>` succeed there; findings in §0.
      Result (2026-11-28, second machine): `lake build` and `lake exe probe` →
      `Hello, world!` succeed. On the first machine `lake exe` is blocked (AppLocker).
- [x] 1.5 In the same scratch project, confirm: (a) the warnings-as-errors mechanism — a
      `sorry` makes the build fail; (b) a failing `#guard` fails the build; (c) the output
      of `#print axioms` for an axiom-free `def`, and that `#guard_msgs` can assert it. —
      *verify:* the commands and their actual output recorded in §0.
      Result (2026-11-28): (a) only with `lake build --wfail`; (b) yes; (c) yes. See §0.
- [x] 1.6 Update `setup.md`, `environment.md` and `tools.md` to the commands actually run
      and the versions installed; remove their "planned" notes; first learning-log entry
      (versions, `elan show` output). — *verify:* every command in those files was run in
      1.2–1.5.
      Result (2026-11-28): rewritten. In addition, Claude ran `elan toolchain list`,
      `lake env lean <file>`, `lake clean` and `lake --help` in the scratch project (all
      exit 0). Exceptions, marked as such in the text: the manual Elan installer (link only,
      not used), `lake exe hello` (exists from phase 4), `elan toolchain uninstall` (not
      yet needed).

*Commit:* `Document verified Lean toolchain setup`

### Phase 2 – Lake project skeleton and the build gate

*Learning goal:* LG1–2 — the package structure, building, and why `sorry` is forbidden in
the verified build.

- [x] 2.1 Write lesson part 1 in `docs/lessons/MVP-001-hello-lean.md` (Swedish): Elan and
      `lean-toolchain`, Lake and `lakefile.toml`, library vs. executable, the default build
      vs. `Exercises`, the build gate. — *verify:* the learner has read it and asked/
      answered control questions.
      Result (2026-11-29): written and read; the learner answered the four control
      questions (Q1 and Q4 right; Q2 and Q3 partly — corrected in the session, see the
      learning log). **Gate decision (learner):** `leanOptions = { warningAsError = true }`
      on the `LearningLean` library rather than `lake build --wfail`. Claude verified it in
      a scratch project (Lean 4.36.0): `sorry` in the library with the option →
      ``error: … declaration uses `sorry` `` and `build failed`; `sorry` in a library
      without it → warning, `Build completed successfully`.
- [x] 2.2 Create `lean-toolchain` with the release chosen in 1.1. — *verify:* `elan show`
      in the repository root reports that toolchain.
      Result (2026-11-29): `elan show` → `leanprover/lean4:v4.36.0 (overridden by
      '…\learning-lean\lean-toolchain')`.
- [x] 2.3 Create `lakefile.toml`: package `LearningLean`; `lean_lib LearningLean`
      (default target); `lean_lib Exercises` (not a default target); the
      warnings-as-errors mechanism from 1.5. No executable yet (phase 4). — *verify:*
      file reviewed against the keys recorded in 1.4.
      Result (2026-11-29): keys as in 1.4 plus `leanOptions` (decision in 2.1). Note:
      `import` must come before the module docstring in `LearningLean.lean`. A copy of
      the skeleton in Claude's scratch directory: `lake build` → `Build completed
      successfully (6 jobs)`, no warnings; `lake build Exercises` → success (4 jobs).
- [x] 2.4 Create `LearningLean.lean` and `LearningLean/Mvp001/Basic.lean` with only a module
      docstring, and `Exercises.lean` likewise. — *verify:* **(learner)** `lake build`
      succeeds with no warnings.
      Result (2026-11-29, learner): `lake build` → `Build completed successfully (6 jobs).`,
      no warnings.
- [x] 2.5 Confirm `.lake/` is git-ignored. — *verify:* after the build, `git status` does
      not list `.lake/`.
      Result (2026-11-29, learner): `git status` lists no `.lake/`. New untracked
      `lake-manifest.json` (empty `packages`), to be committed.
- [x] 2.6 Gate demonstration: add a temporary `theorem tmp : 1 = 1 := sorry` to
      `Basic.lean`. — *verify:* **(learner)** `lake build` fails and names the `sorry`;
      revert; `lake build` green again. Output recorded in the learning log (AC 4).
      Result (2026-11-29): the learner ran it (build failed, `lake build Exercises`
      green, green after revert). Claude re-ran it for the exact output:
      ``error: LearningLean/Mvp001/Basic.lean:6:8: declaration uses `sorry` ``,
      `Some required targets logged failures: - LearningLean.Mvp001.Basic`,
      `error: build failed` (exit 1); after revert `✔ Built LearningLean.Mvp001.Basic`,
      `Build completed successfully (6 jobs).` (exit 0). One earlier green run with the
      `sorry` on disk turned out to be the learner and Claude editing the file at the same
      time (the file was reverted between Claude's `cat` and `lake build`), not a gate
      failure.
- [x] 2.7 Update `overview.md`, `current-state.md` (structure, toolchain version) and
      `testing.md` (the confirmed gate mechanism). If the verified keys or layout differ
      from ADR-002, write a superseding ADR instead of editing it. — *verify:* docs match
      `lakefile.toml` and the repository tree.
      Result (2026-11-29): updated. Layout and keys match ADR-002 (it leaves the mechanism
      open), so no superseding ADR. New open question for phase 4: the option is set on the
      library, so check whether the `hello` executable's root module is covered by the
      gate.

*Commit:* `Add Lake project skeleton with warnings-as-errors build gate`

### Phase 3 – CI and removal of the Python scaffolding

- [ ] 3.1 Choose the CI mechanism: `leanprover/lean-action` (pinned tag, or commit SHA) or
      an explicit Elan install + `lake build`; record the choice and why in §0. —
      *verify:* the action's README at the pinned version documents the inputs used.
- [ ] 3.2 Rewrite `.github/workflows/ci.yml`: jobs `Instruction file scan` and `Secret
      scan` (fast, first), then `Lean build` (`needs:` both) running the same gate as
      locally. Remove the Ruff, Dependencies, SAST and Conda test jobs. — *verify:* YAML
      reviewed; job names match `repo-settings.md`; if the repository is hosted by then, a
      pull request run is green (otherwise see §5).
- [ ] 3.3 Confirm no Python tooling remains in the instructions. (The scaffolding files
      themselves were removed at initialization, approved 2026-11-27.) — *verify:*
      `grep -rniE "pytest|conda|ruff|pip-compile|requirements-lock"` over the
      instruction and rule files — `AGENTS.md`, `CLAUDE.md`, `.github/`,
      `docs/standards/`, `docs/development/` — returns nothing (AC 10). Descriptive
      mentions in ADRs, this plan and the MVP are history, not instructions, and stay.
- [x] 3.4 **Publishing check before going public:** the maintainer confirms that everything
      in the repository may be public. — *Result (2026-11-28):* the maintainer decided that
      no organization-specific material may be in the public repository. The organization's
      methodology text and the compliance record were removed; the project's own decisions
      and known gaps now live in `docs/development/quality-controls.md`. The local git history
      is re-initialized so the removed material is not in any commit (learning log).
- [x] 3.5 **Hosting (maintainer creates, Claude asks):** ask the maintainer to create a
      **public** repository under <https://github.com/riniga/>, proposing a name and a
      description; then, with approval, add it as `origin` and push the branch. —
      *verify:* `git remote -v` shows the new URL; the branch is visible on GitHub.
      *Result (2026-11-28):* <https://github.com/riniga/learning-lean>, public. Git history
      re-initialized first (TODO 3.4); the maintainer pushed `main` (`e53afca` "Initialize
      Learning Lean project") directly as the first commit. `git remote -v` shows
      `origin https://github.com/riniga/learning-lean.git`; `git ls-remote origin` shows
      `refs/heads/main` at `e53afca`. MVP-001 continues on `feature/mvp-001-hello-lean`.
- [ ] 3.6 Open a pull request from the feature branch and let CI run. — *verify:* the three
      jobs (`Instruction file scan`, `Secret scan`, `Lean build`) are green on GitHub
      (AC 9).
- [ ] 3.7 **(maintainer)** Apply the repository settings in
      [`repo-settings.md`](../development/repo-settings.md): ruleset on `main` with the
      three CI jobs as required checks, Dependabot alerts, private vulnerability reporting.
      — *verify:* ruleset id and date recorded in `repo-settings.md`.
- [ ] 3.8 Update `repo-settings.md` (status-check names, applied status), `tools.md` (CI
      tools), `README.md` (real clone URL), the known gaps (`GAP-CI` closed when
      green; `GAP-BRANCHPROTECT` and `GAP-DEPSEC` closed when applied), and
      `current-state.md` (CI, remote). — *verify:* docs reviewed against `ci.yml` and the
      GitHub settings.

*Commit:* `Replace Python CI with Lean build gate`

### Phase 4 – Hello World

*Learning goals:* LG3 (Infoview), LG5 (`IO Unit`, `main`).

- [ ] 4.1 Lesson part 2 (Swedish): `def` with types, `String`/`Nat`, `#check`, `#eval`,
      the Infoview, `IO Unit`, `main`, `IO.println`, string interpolation. — *verify:*
      the learner has read it; control questions answered.
- [ ] 4.2 **Specification first (AI-TDD):** agree with the learner (a) the exact line(s)
      `lake exe hello` should print, and (b) a pure helper `greeting : String → String`
      with two `#guard` expectations. The learner approves before any implementation. —
      *verify:* the agreed spec written into the lesson.
- [ ] 4.3 **(learner)** Write `greeting`, its `#guard`s and `main` in
      `LearningLean/Mvp001/Hello.lean`, with hints from Claude on request (full solution
      only if asked). — *verify:* `lake build` green, no warnings.
- [ ] 4.4 Add `lean_exe hello` to `lakefile.toml` (root as decided in 1.4). — *verify:*
      **(learner)** `lake exe hello` prints exactly the agreed text (AC 5).
- [ ] 4.5 **(learner)** In VS Code, put the cursor on `#check`/`#eval` lines and an
      introduced type error; observe the Infoview. — *verify:* the learner describes what
      the Infoview showed; noted in the learning log (LG3).

*Commit:* `Add Hello World executable and lesson on definitions and IO`

### Phase 5 – Checks that must hold, and the first exercise

*Learning goals:* LG4 (`#check` vs `#eval`), LG6 (printing vs. a check that must hold).

- [ ] 5.1 Lesson part 3 (Swedish): `#eval` prints but never fails; `example … := rfl` and
      `#guard` fail the build when false; `sorry`; `#print axioms` and what an axiom is,
      at a first level. — *verify:* the learner has read it; control questions answered.
- [ ] 5.2 Worked examples in `LearningLean/Mvp001/Basic.lean`: a few `def`s (e.g. `double
      : Nat → Nat`, `square`), `#check`/`#eval` on them, one `example … := rfl`, one
      `#guard`. The learner **predicts** each output before it is shown. — *verify:*
      `lake build` green; then a deliberately false `#guard` fails the build, reverted
      (AC 6).
- [ ] 5.3 Add a `#print axioms` check on one declaration, wrapped in `#guard_msgs` if 1.5
      confirmed it works. — *verify:* `lake build` green; the actual output recorded in
      the learning log (AC 7).
- [ ] 5.4 Write the exercise `Exercises/Mvp001/Intro.lean` (instructions in Swedish, Lean
      in English) with `sorry` placeholders, and a hint ladder in the lesson. — *verify:*
      `lake build` stays green and does not compile `Exercises`; `lake env lean
      Exercises/Mvp001/Intro.lean` reports only the expected `sorry` warnings (AC 8).
- [ ] 5.5 **(learner)** Solve the exercise. Claude reviews the attempt and gives hints;
      full solution only on request. — *verify:* `lake env lean Exercises/Mvp001/Intro.lean`
      with no warnings.
- [ ] 5.6 Move the solution into `LearningLean/Mvp001/IntroSolution.lean` (imported from
      the root module). — *verify:* `lake build` green; `current-state.md` verification
      counts updated.

*Commit:* `Add first verified checks and introductory exercise`

### Phase 6 – MVP review

Verify each acceptance criterion against the real system, one by one, and record the
evidence in the MVP's "Outcome at close". Use
[`complete-mvp.md`](../claude-prompts/complete-mvp.md).

- [ ] 6.1 AC 1 — run `elan show`, `lean --version`, `lake --version`; output in the
      learning log.
- [ ] 6.2 AC 2 — `lean-toolchain` contains one exact stable release (no `-rc`, no
      `nightly`).
- [ ] 6.3 AC 3 — `lake clean` then `lake build`: success, zero warnings.
- [ ] 6.4 AC 4 — the `sorry` demonstration from 2.6 recorded; repeat if anything in the
      gate changed since.
- [ ] 6.5 AC 5 — `lake exe hello` output equals the agreed text.
- [ ] 6.6 AC 6 — `Basic.lean` contains `#check`/`#eval`, an `example … := rfl` and a
      `#guard`, all in the default build.
- [ ] 6.7 AC 7 — `#print axioms` result recorded.
- [ ] 6.8 AC 8 — `lake build` output does not include `Exercises`; `lake env lean` on an
      exercise works.
- [ ] 6.9 AC 9 — the CI run on the pull request is green on GitHub, and the three jobs are
      required checks on `main`.
- [ ] 6.10 AC 10 — the grep from 3.3 returns nothing.
- [ ] 6.11 AC 11 — docs re-read against the repository; ADR-001/002 still accurate (or
      superseded).
- [ ] 6.12 AC 12–13 — lesson complete; exercise solved and verified (5.5).
- [ ] 6.13 AC 14 — learning review: the learner explains the four points in their own
      words; Claude asks follow-up questions but does not judge mastery.
- [ ] 6.14 AC 15 — learning-log entry written (concepts, exercise, verification, open
      questions).
- [ ] 6.15 AC 16 — the learner states that MVP-001 is mastered. Only then: MVP status
      "Closed", "Outcome at close" written, roadmap "Current Status" and
      `current-state.md` updated, ADR-001–003 proposed for acceptance in the PR.

*Commit:* `Close MVP-001 Hello Lean`

## 5. Risks / open questions

- **Going public.** The repository becomes public under `riniga`. Everything in it becomes
  world-readable and indexed; TODO 3.4 made this an explicit decision before the first push. Public repositories also get GitHub's
  native secret scanning and Dependabot alerts at no cost; `detect-secrets` stays as the
  repository's own, reviewable gate.
- **Hosting timing.** CI can only be validated once the maintainer has created the
  repository (TODO 3.5). If that slips, phases 4–5 can continue locally; AC 9 then waits.
- **Toolchain facts not yet verified.** `--wfail`, the `lakefile.toml` keys, `#guard_msgs`
  with `#print axioms`, and the `lean-action` inputs are all expected behaviour from the
  Lean ecosystem, not yet observed on this machine. Phase 1 verifies them before anything
  depends on them; if one differs, the plan gets a "Result:" note and the affected docs/ADR
  are corrected (superseded, for ADRs).
- **Windows specifics.** Elan on Windows needs a terminal and VS Code restart for `PATH`;
  antivirus scanning can make the first toolchain download and build slow. Not a blocker.
- **Version churn.** Lean releases roughly monthly; the pinned version will soon be behind.
  Accepted — upgrades are deliberate (`dependencies.md`). Mathlib (MVP-006) will dictate
  the toolchain then.
- **Pacing.** Phases 4–5 move at the learner's pace; phase 6 cannot be completed by Claude
  alone (AC 13–16).
- **Security (STRIDE).** No new authentication, external surface, sensitive data or trust
  boundary — no STRIDE pass needed. The only security-relevant change is supply chain:
  Elan and the toolchain are downloaded from the official `leanprover` sources (installer
  script run with `-ExecutionPolicy Bypass`, reviewed before running), and a third-party
  GitHub Action is pinned by tag or SHA and updated by Dependabot.
