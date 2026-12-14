<div align="center">

# CHIMERA

**One shell. Many creatures. Actual work.**

![Version](https://img.shields.io/badge/version-0.1.0-blue?style=flat-square)
![Rust](https://img.shields.io/badge/rust-1.98%2B-orange?style=flat-square)
![Platform](https://img.shields.io/badge/platform-macOS-lightgrey?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)
![Workspace](https://img.shields.io/badge/workspace-18%20crates-6f42c1?style=flat-square)

*A project-local terminal assistant and agent harness for working with a language model.*

[Get started](Getting-Started) · [Configuration](Configuration-and-Connections) · [Architecture](Agent-Core-Runtime) · [Security](Security-Policy-and-Sandboxing)

</div>

---

## Purpose and scope

CHIMERA works **inside your project**. It connects a language model to the project's files, shell commands, saved conversations, and reviewable actions, then shows you what it did.

Ask it to read the code, explain a problem, make a change, or run a check. It keeps the conversation with the project and asks before changing files or running commands.

> **In one sentence:** you give CHIMERA a request; it runs a model-and-tool loop — with policy enforcement, session persistence, and reviewable execution — until the work is done or it needs your approval.

| Concern | What CHIMERA provides |
| --- | --- |
| **Runtime** | A model-and-tool agent loop with saved conversations and checkpoints |
| **Safety** | Exact-action approvals, read-only policy, autonomy levels, and bounded execution worlds |
| **Interface** | Interactive terminal UI, ordinary CLI runs, and structured JSON output |
| **Extensibility** | Built-in tools, external MCP tool programs, skills, memory, and evaluations |

---

## How a request flows

```mermaid
flowchart LR
    A["chimera run"] --> B["chimera-cli<br/>main.rs"]
    B --> C["chimera-core<br/>Harness"]
    C --> A2["run_agent_loop<br/>model + tools"]
    C --> D["chimera-tools<br/>ToolRouter"]
    C --> E["chimera-session<br/>FileSessionStore"]
    C --> F["chimera-sandbox<br/>WorldManager"]
    C --> G["chimera-trace<br/>event sink"]
```

The harness receives an objective, drives the model through `run_agent_loop`, routes each tool call through the `ToolRouter`, and records events for replay and audit. File changes and commands pass through approval before they run.

---

## Workspace at a glance

Eighteen crates, grouped by concern:

```mermaid
flowchart TD
    subgraph IF["Interface"]
        CLI["chimera-cli"]
        TUI["chimera-tui"]
    end
    subgraph ORCH["Core orchestration"]
        CORE["chimera-core"]
        CFG["chimera-config"]
        SES["chimera-session"]
    end
    subgraph EXEC["Execution and capabilities"]
        LLM["chimera-llm"]
        TOOLS["chimera-tools"]
        SHELL["chimera-shell"]
        SBOX["chimera-sandbox"]
        BRW["chimera-browser"]
        MOB["chimera-mobile"]
    end
    subgraph KNOW["Knowledge and records"]
        MEM["chimera-memory"]
        TRACE["chimera-trace"]
        EVAL["chimera-eval"]
        CRT["chimera-creatures"]
    end
    subgraph INTEG["Integration"]
        MCP["chimera-mcp"]
        COMMS["chimera-comms"]
        API["chimera-api"]
    end
    CLI --> CORE
    TUI --> CORE
    CORE --> LLM
    CORE --> TOOLS
    CORE --> SES
    CORE --> SBOX
    TOOLS --> SHELL
    CORE --> MEM
    CORE --> TRACE
```

| Layer | Crates | Responsibility |
| --- | --- | --- |
| **Interface** | `chimera-cli`, `chimera-tui` | Command parsing, interactive terminal UI |
| **Orchestration** | `chimera-core`, `chimera-config`, `chimera-session` | Agent harness, settings, saved conversations |
| **Execution** | `chimera-llm`, `chimera-tools`, `chimera-shell`, `chimera-sandbox`, `chimera-browser`, `chimera-mobile` | Model access, tool routing, shells, worlds, browser and device control |
| **Knowledge** | `chimera-memory`, `chimera-trace`, `chimera-eval`, `chimera-creatures` | Project memory, event traces, evaluations, specialist creatures |
| **Integration** | `chimera-mcp`, `chimera-comms`, `chimera-api` | External tool programs, notifications, local daemon API |

The full layout and build details are on **[Workspace Layout and Build](Workspace-Layout-and-Build)**.

---

## Where to go next

| Page | What you will find |
| --- | --- |
| **[Getting Started](Getting-Started)** | Build or install, `chimera init`, connect a model, run a first request |
| **[Configuration and Connections](Configuration-and-Connections)** | `~/.chimera/config.json`, `CHIMERA_*` variables, provider chooser, precedence |
| **[Workspace Layout and Build](Workspace-Layout-and-Build)** | All 18 workspace members, build commands, release package install |
| **[Agent Core Runtime](Agent-Core-Runtime)** | Harness phases, `run_agent_loop`, objectives, creatures, memory, traces |
| **[Security, Policy, and Sandboxing](Security-Policy-and-Sandboxing)** | Approvals, read-only policy, autonomy, leashes, worlds, private data |
| **[Tools and Integrations](Tools-and-Integrations)** | Built-in tools, MCP programs, browser steps, Android, notifications |
| **[Terminal UI](Terminal-UI)** | Chat commands, keys, dialogs, help, themes |
| **[CLI and Headless Operation](CLI-and-Headless-Operation)** | Command groups, JSON output, schedules, watches, jobs, daemon |
| **[Session Persistence](Session-Persistence)** | `.chimera/` records, resume, fork, checkpoints, recovery, export |
| **[Development, Testing, and Release](Development-Testing-and-Release)** | Build, test, format, package, and contribute |
| **[Glossary](Glossary)** | Terms used throughout the documentation |

---

## Straight talk about this build

> **CHIMERA is under active development (0.1.0).** A saved answer is the model's answer. Check the changed files and the results of the commands it ran.

- `chimera doctor` checks local settings and records. It does not contact the model.
- A short greeting checks that the selected model can answer. It does not prove tool-call support.
- A model saying "done" is not independent proof that the work is correct.
- A command being listed does not mean its outside service is configured.

For a problem report, collect the version, the exact command, the visible error, and a reviewed `chimera session export SESSION_ID`. Keep keys and raw private conversations out of reports.

---

<details>
<summary><b>Full documentation map</b></summary>

**Guides**
- [Getting Started](Getting-Started)
- [Configuration and Connections](Configuration-and-Connections)
- [Workspace Layout and Build](Workspace-Layout-and-Build)

**Runtime**
- [Agent Core Runtime](Agent-Core-Runtime)
- [Session Persistence](Session-Persistence)
- [Terminal UI](Terminal-UI)

**Operation**
- [CLI and Headless Operation](CLI-and-Headless-Operation)
- [Security, Policy, and Sandboxing](Security-Policy-and-Sandboxing)
- [Tools and Integrations](Tools-and-Integrations)

**Project**
- [Development, Testing, and Release](Development-Testing-and-Release)
- [Glossary](Glossary)

**In the repository**
- [README](https://github.com/CaptainPhantasy/chimera/blob/main/README.md)
- [Quick start](https://github.com/CaptainPhantasy/chimera/blob/main/docs/QUICKSTART.md)
- [User manual](https://github.com/CaptainPhantasy/chimera/blob/main/docs/USER_MANUAL.md)
- [Commands sheet](https://github.com/CaptainPhantasy/chimera/blob/main/docs/COMMANDS.md)
- [Architecture](https://github.com/CaptainPhantasy/chimera/blob/main/ARCHITECTURE.md)
- [Security policy](https://github.com/CaptainPhantasy/chimera/blob/main/SECURITY.md)

</details>

---

<div align="center">

**Floyds Labs — less ceremony, more working software.**

[Repository](https://github.com/CaptainPhantasy/chimera) · [Issues](https://github.com/CaptainPhantasy/chimera/issues) · [MIT License](https://github.com/CaptainPhantasy/chimera/blob/main/LICENSE)

</div>
