# Workspace Layout and Build

**Eighteen crates, one workspace, built with Cargo.**

![Crates](https://img.shields.io/badge/workspace-18%20crates-6f42c1?style=flat-square)
![Edition](https://img.shields.io/badge/edition-2021-informational?style=flat-square)

[Home](Home) · [Getting Started](Getting-Started) · [Development](Development-Testing-and-Release)

---

CHIMERA is a Rust workspace at version 0.1.0, edition 2021, MIT licensed, resolved with Cargo resolver 2. The current build targets macOS and uses Rust 1.98.

## Workspace members

| Crate | Layer | Responsibility |
| --- | --- | --- |
| `chimera-cli` | Interface | User-facing command dispatch (`src/main.rs`) |
| `chimera-tui` | Interface | Interactive terminal UI, dialogs, composer, message log |
| `chimera-core` | Orchestration | Harness, domain types, run lifecycle, `run_agent_loop` |
| `chimera-config` | Orchestration | Settings loading and `CHIMERA_*` precedence |
| `chimera-session` | Orchestration | `FileSessionStore`, saved conversations, checkpoints |
| `chimera-llm` | Execution | Provider-agnostic `LlmProvider` trait and OpenAI-compatible streaming |
| `chimera-tools` | Execution | `ToolRouter` trait and the default built-in tool router |
| `chimera-shell` | Execution | Shell command execution |
| `chimera-sandbox` | Execution | `WorldManager` and execution worlds (`local_shell`, worktrees) |
| `chimera-browser` | Execution | Reviewed browser steps and screenshots |
| `chimera-mobile` | Execution | Android emulator and application control |
| `chimera-memory` | Knowledge | Layered project memory store |
| `chimera-trace` | Knowledge | Trace events for live follow, replay, and audit |
| `chimera-eval` | Knowledge | Named evaluations and checkpoint comparison |
| `chimera-creatures` | Knowledge | Specialist creature specifications and results |
| `chimera-mcp` | Integration | MCP client for external tool programs |
| `chimera-comms` | Integration | Notifications and approval prompts (`CommsBridge`) |
| `chimera-api` | Integration | Local daemon API over IPC / Unix socket, optional HTTP bridge |

---

## Dependency shape

```mermaid
flowchart TD
    CLI["chimera-cli"] --> CORE["chimera-core"]
    TUI["chimera-tui"] --> CORE
    CORE --> CFG["chimera-config"]
    CORE --> LLM["chimera-llm"]
    CORE --> TOOLS["chimera-tools"]
    CORE --> SES["chimera-session"]
    CORE --> TRACE["chimera-trace"]
    CORE --> MEM["chimera-memory"]
    CORE --> CRT["chimera-creatures"]
    TOOLS --> SHELL["chimera-shell"]
    TOOLS --> SBOX["chimera-sandbox"]
    CORE --> MCP["chimera-mcp"]
    CORE --> COMMS["chimera-comms"]
    CORE --> API["chimera-api"]
```

The harness in `chimera-core` holds trait-object handles to subsystem backends. Stub backends are available for safe local runs; concrete backends implement the traits for real execution.

---

## Build commands

```sh
# Whole workspace
cargo build --workspace

# The CLI used in the guides
cargo build --locked --release -p chimera-cli

# Verify the binary
./target/release/chimera --version
```

| Task | Command |
| --- | --- |
| Build everything | `cargo build --workspace` |
| Release CLI | `cargo build --locked --release -p chimera-cli` |
| Run without installing | `cargo run -p chimera-cli -- <command>` |
| Run tests | `cargo test --workspace` |
| Format | `cargo fmt` |
| Lint | `cargo clippy --workspace` |

Use `--locked` for reproducible dependency resolution from `Cargo.lock`.

---

## Key dependencies

| Dependency | Version line | Used for |
| --- | --- | --- |
| `tokio` | 1.x | Async runtime |
| `ratatui` | 0.29 | Terminal rendering |
| `crossterm` | 0.28 | Terminal events and input |
| `reqwest` | 0.12 (rustls) | Model and webhook HTTP |
| `clap` | 4.x | Command-line parsing |
| `serde` / `serde_json` | 1.x | Settings and structured output |
| `tracing` | 0.1 | Structured diagnostics |

---

## Release packages

A packaged release contains `release.json`, `SHA256SUMS`, and `install.py`. Install or update it with the bundled installer:

```sh
python3 install.py install --package . --prefix "$HOME/.local"
python3 install.py status --prefix "$HOME/.local"
python3 install.py update --package . --prefix "$HOME/.local"
```

The installer verifies the package and preserves replaced files. Its `uninstall` action moves managed program files to quarantine and preserves project data and settings. Removing the executable is not a way to erase conversations.

> **Source checkout is not a package.** Do not point `install.py` at the source repository as though it were a packaged release.

---

## Where the code lives

| Area | Path |
| --- | --- |
| CLI entry point | `crates/chimera-cli/src/main.rs` |
| Harness and domain types | `crates/chimera-core/src/lib.rs` |
| Agent loop | `crates/chimera-core/src/agent.rs` |
| Tool router | `crates/chimera-tools/src/lib.rs` |
| Session store | `crates/chimera-session/src/lib.rs` |
| Worlds | `crates/chimera-sandbox/src/lib.rs` |
| Configuration | `crates/chimera-config/src/lib.rs` |

---

**Next:** [Agent Core Runtime](Agent-Core-Runtime) for the harness phases and the agent loop.
