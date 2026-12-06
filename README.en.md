<div align="center">

<img src="apps/desktop/public/icon.svg" alt="cd-ai" width="88">

# cd-ai

**A coding agent that runs on your own computer, with local models through Ollama.**

Rust core · Tauri and Next.js · asks before it writes or runs anything · checks its own work before it calls a task done

[Running](#running) · [CLI](#cli) · [Spec](SPEC.md) · [Decisions](docs/decisions/)

[Português (Brasil)](README.md) · **English**

<br>

<picture>
  <source media="(prefers-color-scheme: light)" srcset=".github/assets/cd-ai-approval-light.png">
  <img src=".github/assets/cd-ai-approval-dark.png" alt="cd-ai asking whether to apply an edit to src/soma.ts, with the diff and Approve and Deny buttons" width="100%">
</picture>

</div>

<br>

A local-first coding agent for software development. It runs on your own computer, uses local models through Ollama and goes through the whole loop of understanding, planning, implementing, running, validating and fixing without an external AI API.

Desktop app in Tauri, with a Next.js interface and a Rust core.

Tokens cost nothing in cd-ai: inference happens on the user's own hardware. The only limits are operational and safety ones, such as available memory, run time, number of iterations and loop prevention.

The full specification is in [SPEC.md](SPEC.md) and the architecture decisions are in [docs/decisions/](docs/decisions/) (both in Portuguese).

## Overview

The screenshots come from the interface's demo mode (`?demo`), which shows sample sessions. The app's interface is in Portuguese.

### 1. Every step in the open

Each read, search, edit and command shows up as it happens, with the phase the task is in (explore, implement, validate, review) and how much of the model's context it has used.

<picture>
  <source media="(prefers-color-scheme: light)" srcset=".github/assets/cd-ai-running-light.png">
  <img src=".github/assets/cd-ai-running-dark.png" alt="A task in progress: two files explored, a missing file reported, two edits with line counts and cargo test running, with the phase bar on Validate" width="100%">
</picture>

### 2. Done means validated

Before a task counts as validated, the agent runs lint, the tests and the result itself. In the screenshot, a failing test was fixed in the code, not loosened. The task's changes can be reverted in one click.

<picture>
  <source media="(prefers-color-scheme: light)" srcset=".github/assets/cd-ai-done-light.png">
  <img src=".github/assets/cd-ai-done-dark.png" alt="A finished task: a failing test fixed by updating the help text, then lint, tests and run all passing, with a button to revert the task's changes" width="100%">
</picture>

## Prerequisites

- [Bun](https://bun.sh)
- [Rust](https://rustup.rs) (stable toolchain with edition 2024 support: rustc 1.85+)
- The [Tauri prerequisites](https://tauri.app/start/prerequisites/) for your system. On Windows that is WebView2 and the Microsoft C++ Build Tools. On Linux, WebKitGTK 4.1 + GTK 3 (details in [docs/release.md](docs/release.md)).
- [Ollama](https://ollama.com) for live tasks (the `--scripted` eval does not need it).

Check that `cargo --version` works in the terminal. If Rust is installed but the command is not found, add `%USERPROFILE%\.cargo\bin` (Windows) or `~/.cargo/bin` (Linux/macOS) to PATH and open the terminal again.

## Install (Linux x86_64)

Packages from the [releases page](https://github.com/di0rio/cd-ai/releases) or built with `bun scripts/build-linux-release.ts`. No Rust or Tauri needed on the machine that runs it.

### .deb (Debian / Ubuntu)

```bash
sudo apt install ./cd-ai_0.1.0_amd64.deb
cd-ai --version
cd-ai-desktop &
```

The CLI (`cd-ai`) and the GUI (`cd-ai-desktop`) come in the same package. The eval suite goes to `/usr/share/cd-ai/evals`.

### AppImage

```bash
chmod +x cd-ai_0.1.0_amd64.AppImage
./cd-ai_0.1.0_amd64.AppImage
```

Step by step, glibc, eval on a clean machine and what was left for later (Flatpak, RPM, Windows, macOS): [docs/release.md](docs/release.md).

## Development

```bash
bun install
```

## Running

### Full desktop app (Tauri + Next.js)

```bash
bun run dev
```

This is the real app. It:

1. Starts the Next.js dev server at `http://localhost:1420` (through Tauri's `beforeDevCommand`).
2. Builds `src-tauri` in Rust. The first build takes a few minutes.
3. Opens the native Tauri window pointing at `http://localhost:1420`.

The Tauri window is where the whole app works: the Rust core's *commands* (workspace, Ollama, tools) are only reachable through it. The Next.js server alone has no access to them.

### Interface only, in the browser (without Tauri)

```bash
bun run --cwd apps/desktop dev
```

Open `http://localhost:1420`. This mode is faster for working on the look, but anything that depends on the Rust core (through Tauri) does not work here.

To see the interface with sample sessions, open `http://localhost:1420/?demo`. This only works in development.

### CLI

```bash
cargo run -p cd-ai-cli -- --version
```

With Ollama running, `task` solves a task end to end in the terminal:

```bash
cargo run -p cd-ai-cli -- task --model <model> [--workspace <folder>] [--mode ask|auto|full-access] "<request>"
```

In the default ASK mode, every write and every command that is not a read asks for approval in the terminal (`Aprovar? [s/N]`). Without an interactive terminal the action is denied: there is no `--yes`.
`--mode auto` edits on its own and, with a sandbox (Linux, macOS or Windows), also runs write commands. On Windows the sandbox needs `cd-ai sandbox-setup` once, in an administrator terminal.
`--mode full-access` only exists with an active sandbox (Linux, macOS or Windows already set up). Network, destructive actions and secrets always ask for approval. An interrupted task comes back with `--resume <id>`, and Ctrl+C cancels the task and its child processes.

The eval suite (Phase 6) is a separate headless command, run on copies of the fixtures:

```bash
cargo run -p cd-ai-cli -- eval --scripted
cargo run -p cd-ai-cli -- eval --model <model>
```

`--scripted` does not talk to Ollama (it uses each task's `script` field). The eval approves on its own because it only edits the throwaway copy. Details in [evals/README.md](evals/README.md).

### Release packages (Linux x86_64)

```bash
bun scripts/build-linux-release.ts
```

Builds the `.deb`, the AppImage and the CLI into `dist/linux/`. Same as `bun run build` (`tauri build`) plus copying and hashes. Tauri's `beforeBuildCommand` also builds the CLI.

### Release binary (no installer)

```bash
bun tauri build --no-bundle
```

Builds the GUI executable without an installer. Useful to test the production app on any OS, including Windows and macOS, which this release does not package yet.

### Model benchmark (with Ollama running)

```bash
bun scripts/bench-models.ts <model> [model...]
```

## Other commands

| Command | What it does |
| --- | --- |
| `bun run verify` | Runs every check: Biome, typecheck, frontend tests, release metadata, `cargo fmt`, clippy and the Rust tests |
| `bun run build` | Builds the production desktop app (`tauri build`: `.deb` + AppImage on Linux) |
| `bun scripts/build-linux-release.ts` | Same, and copies the artifacts + SHA256 into `dist/linux/` |
| `bun tauri build --no-bundle` | Builds only the production GUI binary, without an installer |
| `bun run check` | Lint and formatting with Biome |
| `bun run format` | Formats the code with Biome |
| `bun run --cwd apps/desktop typecheck` | TypeScript type check |
| `bun run --cwd apps/desktop test` | Frontend tests |
| `cargo test` | Rust tests |
| `cargo run -p cd-ai-cli -- eval --scripted` | Runs the eval suite without Ollama (Phase 6) |

The installer formats live in `bundle.targets`, in [src-tauri/tauri.conf.json](src-tauri/tauri.conf.json). The first release only packages `deb` and `appimage` (Linux x86_64). Flatpak, RPM, Windows (`msi`/`nsis`) and macOS (`.dmg`) are follow-ups: see [docs/release.md](docs/release.md).

## Structure

```text
apps/desktop/       interface (Next.js + Tailwind)
apps/cli/           `cd-ai` command-line binary
crates/agent-core/  the agent's core, in Rust
src-tauri/          Tauri desktop shell
evals/              eval suite (Phase 6): tasks, fixtures, results
docs/decisions/     decision records (ADRs)
docs/release.md     Linux install (.deb / AppImage)
plans/              implementation plans
scripts/            helper scripts (benchmark, Linux release)
.github/workflows/  Linux package CI (Ubuntu 22.04)
```
