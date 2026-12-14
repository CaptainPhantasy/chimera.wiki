# Agent Core Runtime

**How an objective becomes reviewed work: the harness, the agent loop, and the subsystems around them.**

[Home](Home) · [Workspace Layout](Workspace-Layout-and-Build) · [Security](Security-Policy-and-Sandboxing)

---

The runtime lives in `chimera-core`. A `Harness` holds trait-object handles to subsystem backends and drives a phased execution model.

## The execution phases

```mermaid
flowchart LR
    A["Intake"] --> B["Decompose"]
    B --> C["Assign creatures"]
    C --> D["Assign worlds"]
    D --> E["Execute"]
    E --> F["Verify"]
    F --> G["Approve"]
    G --> H["Commit"]
    H --> I["Memory update"]
```

| Phase | What happens |
| --- | --- |
| **Intake** | Operator issues an `ObjectiveRequest` |
| **Decompose** | The harness breaks the objective into task reports |
| **Assign creatures** | `CreatureSpec` instances are attached to tasks |
| **Assign worlds** | Execution environments are selected |
| **Execute** | Creatures call tools through the `ToolRouter`; shells and worlds run commands |
| **Verify** | Results and evaluations are checked |
| **Approve** | `ApprovalClass` gates low, medium, and high-risk actions |
| **Commit** | Successful runs produce a `RunReport` |
| **Memory update** | Useful facts and captured skills are recorded |

## The agent loop

`run_agent_loop` in `crates/chimera-core/src/agent.rs` drives the model-and-tool cycle. `run_agent_loop_with_history` runs the same cycle with conversation history attached.

```mermaid
sequenceDiagram
    participant U as Operator
    participant H as Harness
    participant M as Model provider
    participant T as ToolRouter
    participant S as Session store

    U->>H: ObjectiveRequest
    H->>S: Open or resume session
    loop Until done or iteration limit
        H->>M: Messages + tool schemas
        M-->>H: Text and/or tool calls
        alt Tool call
            H->>T: Policy check and approval
            T-->>H: ToolResult
            H->>S: Append event
        else Final answer
            H-->>U: Answer
        end
    end
    H->>S: Close run with outcome
```

The maximum number of model/tool steps per request is `agent.max_iterations` (default example: 40). When the limit is reached, progress is saved; resume with a smaller request or intentionally adjust the limit.

## Domain types

| Type | Location | Role |
| --- | --- | --- |
| `ObjectiveRequest` | `chimera-core::lib.rs` | The operator's request |
| `Harness` | `chimera-core::lib.rs` | Orchestrates the run |
| `ApprovalClass` | `chimera-core::lib.rs` | Risk class for approvals |
| `RunReport` | `chimera-core` | Result of a completed run |
| `CreatureSpec` | `chimera-core` | Specialist definition |
| `CapturedSkill` | `chimera-core` | A completed objective saved for reuse |
| `ExecutionScope` | `chimera-core::packs` | Allowed/denied paths, network, commit permissions |

## Subsystems

| Subsystem | Crate | Role |
| --- | --- | --- |
| Model access | `chimera-llm` | Provider-agnostic `LlmProvider` with OpenAI-compatible streaming |
| Tool routing | `chimera-tools` | `ToolRouter` trait; `DefaultToolRouter` for built-ins |
| Shells | `chimera-shell` | Command execution |
| Worlds | `chimera-sandbox` | `WorldManager`; local shells and worktree worlds |
| Sessions | `chimera-session` | `FileSessionStore` and record lifecycle |
| Memory | `chimera-memory` | Scratch, session, episodic, semantic, and pattern layers |
| Traces | `chimera-trace` | Channeled `TraceSink` for live follow, replay, and audit |
| Evaluations | `chimera-eval` | Named checks and checkpoint comparison |
| Creatures | `chimera-creatures` | Specialist sessions with scopes and results |

## Specialist creatures

Teams run separate saved specialist sessions with scopes and results.

```sh
chimera swarm "Read the project and investigate the reported problem."
chimera pack ship-hotfix --objective "Fix the reported issue and check the result."
chimera creature spawn raven --count 1 --objective "objective"
chimera creature list
chimera creature inspect CREATURE_ID
```

| Command | Effect |
| --- | --- |
| `creature stop CREATURE_ID` | Stops the specialist |
| `creature leash CREATURE_ID` | Puts it under closer review |
| `creature promote CREATURE_ID` | Restores supervised operation |
| `pack NAME --definition team.json` | Starts a custom team definition |

> **A role name does not prove work happened.** A specialist called `tester` does not prove tests ran. Inspect the actual result and the commands it ran.

## Project memory

Project memory stores reference facts that new and resumed requests can read.

```sh
chimera memory remember test-command "Run cargo test --workspace."
chimera memory list
chimera memory show MEMORY_ID
chimera memory forget MEMORY_ID
chimera memory compact
```

| Behavior | Detail |
| --- | --- |
| Read | New and resumed requests read a limited selection of saved facts |
| Permission | Saved text cannot grant permission |
| Forget | Archives the fact rather than deleting it outright |
| Compact | Combines exact duplicates |

## Skills and evaluations

A **skill** saves a completed objective so it can be run again under current permissions.

```sh
chimera skill capture project-review SESSION_ID --description "Review the project"
chimera skill inspect project-review
chimera skill run project-review
```

An **evaluation** is a named check with an explicit command and target file.

```sh
chimera eval define tests --file Cargo.toml --command "cargo test --workspace"
chimera eval run tests
chimera eval list
chimera eval compare CHECKPOINT_A CHECKPOINT_B
```

Capturing a workflow does not authorize its later changes. Missing and failed checks are not passing results.

---

**Next:** [Security, Policy, and Sandboxing](Security-Policy-and-Sandboxing) for the approval and world boundaries around this runtime.
