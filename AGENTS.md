# Asm198x — org container

> Read [`PRINCIPLES.md`](.github/PRINCIPLES.md) first. [`MANIFESTO.md`](.github/MANIFESTO.md) is why the project exists.

This folder is the org container for the **`asm198x` GitHub organisation**. It is not a Git repo; each child folder is an independent repo with its own remote. Commit inside the repo that owns the file.

Asm198x is a sibling in the 198x family — a family of modern,
single-binary assemblers and disassemblers for retro CPUs — peer to Code198x
(curriculum) and Emu198x (emulator). See the 198x family's shared project context (private; not part of this repository) and the binding architecture decision, the 198x family's decision *Asm198x is a third sibling, built on a shared declarative ISA-spec layer* (private).

## Repos in this org

| Folder | GitHub repo | Role |
|--------|-------------|------|
| [`asm198x/`](asm198x/) | `asm198x/asm198x` | **Flagship workspace.** The Rust workspace: the `asm198x` engine/CLI (the ISA specs come from Isa198x's `isa198x` crate), and the source of the user-facing book (`docs/book/`). Start here for assembler work; it has its own [`AGENTS.md`](asm198x/AGENTS.md) and `decisions/`. |
| [`ir/`](ir/) | `asm198x/ir` | `asm198x-ir`, the published contract between dialect front ends (Lang198x's `z80-asm` and `ca65`) and the `asm198x` engine. Moved out of the flagship workspace on 2026-11-30 with its own version, starting at 0.1.0. Has its own [`AGENTS.md`](ir/AGENTS.md). |
| [`setup-asm198x/`](setup-asm198x/) | `asm198x/setup-asm198x` | GitHub Action that installs Asm198x on a runner, from a release held to a SHA-256 digest or from a commit built from source. Callers pin the moving `v1` tag. |
| [`.github/`](.github/) | `asm198x/.github` | Org profile (`profile/README.md`) and shared community-health files. |
| [`docs/`](docs/) | `asm198x/docs` | Standalone specs — the ISA spec format, the CLI, per-dialect references. The user-facing **book** is not here: it lives in [`asm198x/docs/book/`](asm198x/docs/book/) so its generated parts fail the build that stales them. |
| [`asm198x.github.io/`](asm198x.github.io/) | `asm198x/asm198x.github.io` | Public site (Astro, GitHub Pages via Actions). House style mirrors the family sites. Its workflow also builds the book from `asm198x/asm198x` and publishes it at `/docs/`. |

## Working here

- **Commit in the right subfolder.** Each repo is independent; `git status` from
  the container shows nothing (it isn't a repo).
- **Cross-project decisions** live in the 198x family's decisions (private; not part of this repository);
  Asm198x-only decisions live in [`asm198x/decisions/`](asm198x/decisions/).
- **Hardware facts** come from the project's private reference library, which is
  never cited by path; cite the published source by name (title, publisher or
  author, year, page or section). The library is governed by the 198x family's
  decision *Shared Hardware Reference Canon* (private; not part of this
  repository).
