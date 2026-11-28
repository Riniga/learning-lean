# Local Setup

How to get from a fresh Windows machine to a working Lean 4 environment for this
repository.

> **Status: planned, not yet verified.** The Lean toolchain is not installed yet
> (checked 2026-11-27). MVP-001 phase 1 performs these steps on the real machine, checks
> them against the official instructions at <https://lean-lang.org/install/> **at that
> time**, and replaces this note with the commands that were actually run and their
> results. Until then, treat the commands below as the expected shape, not a verified
> recipe. Do not install anything without the maintainer's approval.

## 1. Already in place

- **Git** — `winget install Git.Git` (installed: 2.56.1).
- **VS Code** — installed.
- An SSH key registered with GitHub, for cloning/pushing (`ssh-keygen -t ed25519`, then
  GitHub → Settings → SSH and GPG keys).

## 2. Lean 4 extension for VS Code

Install the official **Lean 4** extension (publisher `leanprover`) from the VS Code
marketplace. It provides syntax highlighting, the **Infoview** (goal state, `#eval` and
`#check` output, errors), and a setup guide that can install Elan.

## 3. Elan (the Lean toolchain manager)

Either through the extension's setup guide, or manually in PowerShell using the official
installer script from the `leanprover/elan` repository (exact URL and flags: check the
official install page first):

```powershell
# Expected shape — verify against https://lean-lang.org/install/ before running.
curl.exe -O --location https://raw.githubusercontent.com/leanprover/elan/master/elan-init.ps1
powershell -ExecutionPolicy Bypass -File elan-init.ps1
Remove-Item elan-init.ps1
```

Elan installs into `%USERPROFILE%\.elan` and adds `elan`, `lean` and `lake` to `PATH`
(restart the terminal and VS Code afterwards).

## 4. The project's toolchain

You do not install a specific Lean version by hand. The repository's `lean-toolchain` file
names it; the first `lake build` in the repository makes Elan download exactly that
version.

```bash
git clone https://github.com/riniga/learning-lean.git
cd learning-lean
elan show          # shows the toolchain selected by lean-toolchain
lake build         # downloads the toolchain if needed, then builds and verifies
```

## 5. Check it works

```bash
lean --version
lake --version
lake build
lake exe hello
```

Then open the repository folder (not a single file) in VS Code, open a `.lean` file, and
check that the Infoview shows `#eval`/`#check` output when the cursor is on those lines.

## Next

[`environment.md`](environment.md) — day-to-day use of Elan and Lake.
[`tools.md`](tools.md) — what each tool is for.
