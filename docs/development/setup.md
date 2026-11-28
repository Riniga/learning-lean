# Local Setup

How to get from a fresh Windows machine to a working Lean 4 environment for this
repository.

Verified on 2026-11-27 and 2026-11-28 on two Windows 11 machines with Elan 4.4.0 and
Lean 4.36.0 (MVP-001 phase 1). Every command below was run there; the results are
recorded in the [MVP-001 plan](../plans/MVP-001-hello-lean.plan.md) (§0).

## 1. Prerequisites

- **Git** (`winget install Git.Git`; 2.56.1 was used).
- **VS Code**, installed with "Add to PATH" so that `code` works in a terminal.
- `curl.exe` (ships with Windows 11). Only needed for the manual Elan route.
- To push: a GitHub account with access to the repository.

## 2. Lean 4 extension for VS Code

Install the official **Lean 4** extension (id `leanprover.lean4`, publisher `leanprover`)
from the VS Code marketplace. It provides syntax highlighting, the **Infoview** (goal
state, `#eval` and `#check` output, errors) and a **setup guide** that installs Elan.

```powershell
code --list-extensions | Select-String lean   # → leanprover.lean4
```

## 3. Elan (the Lean toolchain manager)

**Recommended route, used on both machines:** follow the extension's setup guide. It
installs Elan into `%USERPROFILE%\.elan` and puts `elan`, `lean` and `lake` on `PATH`.
Restart the terminal and VS Code afterwards.

A manual installer exists as an alternative. It was not used here; see
<https://lean-lang.org/install/manual/>. In Windows PowerShell 5.1 `curl` is an alias for
`Invoke-WebRequest`, so write `curl.exe` there.

Check the installation in a **new** terminal:

```powershell
elan --version   # elan 4.4.0 (3cc76985a 2026-11-18)
elan show        # leanprover/lean4:v4.36.0 (resolved from default 'leanprover/lean4:stable')
```

Before the first toolchain is downloaded, Elan prints `warning: could not canonicalize
path: '...\.elan\toolchains'`. This is harmless and disappears after the first download.

## 4. Clone the repository

```powershell
git clone https://github.com/riniga/learning-lean.git
cd learning-lean
```

You do not install a Lean version by hand. Elan downloads a toolchain the first time
`lean` or `lake` needs it (about 590 MB for 4.36.0). Once the repository has a
`lean-toolchain` file (MVP-001 phase 2), Elan uses exactly the version that file names.

> **Until MVP-001 phase 2 is done** the repository has no `lakefile.toml`, so
> `lake build` stops with `error: no configuration file with a supported extension`.
> That is expected and does not mean the installation is broken.

## 5. Check it works

```powershell
lean --version   # Lean (version 4.36.0, x86_64-w64-windows-gnu, commit 611c117b…, Release)
lake --version   # Lake version 5.0.0-src+611c117 (Lean version 4.36.0)
```

To check the whole chain before the repository's Lake project exists, use a throwaway
project **outside** the repository:

```powershell
cd D:\scratch          # any directory outside learning-lean
lake new probe .toml   # creates a Lake package with a lakefile.toml
cd probe
lake build             # → Build completed successfully
lake exe probe         # → Hello, world!
```

Then open the folder (not a single file) in VS Code, open a `.lean` file, and put the
cursor on a `#check` or `#eval` line: the Infoview shows the result.

### Known problem: `lake exe` → "access is denied"

On a machine with an application-control policy (AppLocker), executables built locally
may be blocked: `lake exe probe` → `error: access is denied. (error code: 5)`, even though
`lake build` succeeds. This happened on the first machine and not on the second. Building
and checking Lean code is not affected; only running compiled programs is.

## Next

[`environment.md`](environment.md): day-to-day use of Elan and Lake.
[`tools.md`](tools.md): what each tool is for.
