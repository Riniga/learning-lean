# Development Environment

The Lean environment is defined by files in the repository, not by what happens to be
installed globally ([ADR-001](../architecture/decisions/ADR-001-use-lean-4-with-elan-and-lake.md)).

> **Status:** the commands below were verified on 2026-11-28 with Elan 4.4.0 and
> Lean 4.36.0 in a scratch project (MVP-001 phase 1). The repository's own `lean-toolchain`
> and `lakefile.toml` are created in MVP-001 phase 2.

## What defines the environment

| File | Role |
|------|------|
| `lean-toolchain` | The exact Lean release, one line: `leanprover/lean4:v4.36.0`. Elan selects it automatically in this directory. |
| `lakefile.toml` | Package name, libraries (`LearningLean`, `Exercises`), executables (`hello`), default targets, dependencies. |
| `lake-manifest.json` | Exact commits of Lake dependencies (appears once there are dependencies). |
| `.lake/` | Build output and downloaded dependencies. Generated, git-ignored, safe to delete. |

### `lakefile.toml` keys

What `lake new probe .toml` generates:

```toml
name = "probe"                 # the package
version = "0.1.0"
defaultTargets = ["probe"]     # what a plain `lake build` builds

[[lean_lib]]                   # a library; root module = its name → Probe.lean
name = "Probe"

[[lean_exe]]                   # an executable
name = "probe"                 # → lake exe probe
root = "Main"                  # module with `main` → Main.lean
```

Module names map to file paths: `Probe.Basic` is `Probe/Basic.lean`. Lake follows the
`import` lines to decide what else to build. A target that is not in `defaultTargets`,
and not imported by one that is, is not built by `lake build`. It has to be named, as in
`lake build Exercises`.

## Everyday commands

```powershell
lake build                 # build and check the default targets
lake build --wfail         # the same, but any warning (e.g. a `sorry`) fails the build: the gate
lake exe hello             # build and run the hello executable (from MVP-001 phase 4)
lake env lean <file>.lean  # check one file with the project's search path (e.g. an exercise)
lake clean                 # remove build output in .lake/ (next build is a full rebuild)
elan show                  # which toolchain is active here
elan toolchain list        # installed toolchains
```

`sorry` is only a **warning**: a plain `lake build` succeeds with it. That is why the gate
is `lake build --wfail`. A failing `#guard` or `#guard_msgs` is an **error** and fails
any build.

In VS Code, the Lean server checks a file as you type; **"Lean 4: Restart File"** re-checks
a file after its imports have been rebuilt.

## Changing the toolchain

Only deliberately, in its own pull request; see
[`docs/standards/dependencies.md`](../standards/dependencies.md):

1. Edit `lean-toolchain`.
2. `lake build`: Elan fetches the new version; fix whatever breaks.
3. Record the change in the learning log.

## Adding a dependency

See [`docs/standards/dependencies.md`](../standards/dependencies.md): justified in a plan,
pinned in `lakefile.toml`, locked in `lake-manifest.json`, ADR if significant.

## Cleaning up

`lake clean` resets this project's build. Old toolchains accumulate under
`%USERPROFILE%\.elan`. `elan toolchain list` shows them. `elan toolchain uninstall <name>`
removes one that is no longer referenced (not yet needed, so not yet run).
