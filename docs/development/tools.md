# Developer Tools

The tools required for local work, and what each is for. Installation:
[`setup.md`](setup.md).

## Required tools

| Tool | Purpose | Status (verified 2026-11-28) |
|------|---------|------------------------------|
| Git | Version control | Installed (2.56.1) |
| VS Code | Editor | Installed |
| Lean 4 extension for VS Code (`leanprover.lean4`) | Infoview, interactive checking, setup guide | Installed |
| Elan | Toolchain manager; installs the Lean version named in `lean-toolchain` | 4.4.0 (via the extension's setup guide) |
| Lean 4 | Compiler, kernel (proof checker), language server — comes with the toolchain | 4.36.0 via Elan |
| Lake | Build system and package manager — comes with the toolchain | 5.0.0 (bundled with Lean 4.36.0) |

No Python, Conda or Node environment is needed locally.

## Later

| Tool | Purpose | When |
|------|---------|------|
| Mathlib | Mathematics library (Lake dependency) and its pre-built cache (`lake exe cache get`) | MVP-006, with its own ADR |

## Used in CI only

| Tool | Purpose |
|------|---------|
| `leanprover/lean-action` (GitHub Action) or plain Elan install | Installs the toolchain and runs `lake build` in CI — chosen and pinned in MVP-001 |
| `detect-secrets` | Secret scan of the repository |
| `scripts/scan_instruction_files.py` | Scans `AGENTS.md`/`CLAUDE.md` for hidden Unicode |

CI runners provide Python for the last two; it is not part of the local setup.

## AI coding assistants

| Tool | Purpose |
|------|---------|
| Claude Code | Tutor and primary AI development partner — follows [`AGENTS.md`](../../AGENTS.md) |
| GitHub Copilot | Optional secondary assistant — reads `AGENTS.md` too |

## Learning resources

- Lean: <https://lean-lang.org/>
- *Theorem Proving in Lean 4*: <https://lean-lang.org/theorem_proving_in_lean4/>
- *Functional Programming in Lean*: <https://lean-lang.org/functional_programming_in_lean/>
- *Mathematics in Lean*: <https://leanprover-community.github.io/mathematics_in_lean/>
- Community documentation: <https://leanprover-community.github.io/documentation.html>
