# Development Environment

The Lean environment is defined by files in the repository, not by what happens to be
installed globally ([ADR-001](../architecture/decisions/ADR-001-use-lean-4-with-elan-and-lake.md)).

> **Status: planned.** The files below are created in MVP-001; commands are verified
> against the installed versions there and this note is then removed.

## What defines the environment

| File | Role |
|------|------|
| `lean-toolchain` | The exact Lean release (e.g. `leanprover/lean4:v4.N.0`). Elan selects it automatically in this directory. |
| `lakefile.toml` | Package name, libraries (`LearningLean`, `Exercises`), executables (`hello`), default targets, dependencies. |
| `lake-manifest.json` | Exact commits of Lake dependencies (appears once there are dependencies). |
| `.lake/` | Build output and downloaded dependencies. Generated, git-ignored, safe to delete. |

## Everyday commands

```bash
lake build                 # build + verify the default targets (the gate)
lake exe hello             # build and run the hello executable
lake env lean <file>.lean  # check one file with the project's search path (e.g. an exercise)
lake clean                 # remove build output in .lake/ (next build is a full rebuild)
elan show                  # which toolchain is active here, and which are installed
```

In VS Code, the Lean server checks a file as you type; **"Lean 4: Restart File"** re-checks
a file after its imports have been rebuilt.

## Changing the toolchain

Only deliberately, in its own pull request — see
[`docs/standards/dependencies.md`](../standards/dependencies.md):

1. Edit `lean-toolchain`.
2. `lake build` — Elan fetches the new version; fix whatever breaks.
3. Record the change in the learning log.

## Adding a dependency

See [`docs/standards/dependencies.md`](../standards/dependencies.md) — justified in a plan,
pinned in `lakefile.toml`, locked in `lake-manifest.json`, ADR if significant.

## Cleaning up

`lake clean` resets this project's build. Old toolchains accumulate under
`%USERPROFILE%\.elan`; `elan toolchain list` and `elan toolchain uninstall <name>` remove
ones no longer referenced.
