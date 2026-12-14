# Glossary

**Terms used throughout the CHIMERA documentation.**

[Home](Home) · [Agent Core Runtime](Agent-Core-Runtime) · [Security](Security-Policy-and-Sandboxing)

---

## A–C

| Term | Meaning |
| --- | --- |
| **Agent loop** | The model-and-tool cycle driven by `run_agent_loop`: send messages, receive tool calls, run them, record results, repeat until done or the iteration limit |
| **Approval** | A one-time decision for one exact tool call and its arguments; expires after five minutes |
| **ApprovalClass** | The risk class attached to an action (low, medium, high) used to decide review |
| **Autonomy** | The review level for agent tools: `none` stops tools, `low` reviews every tool, `medium` reviews changes and commands |
| **Checkpoint** | Saved conversation state plus only the files explicitly named with `--file` |
| **Composer** | The input area of the terminal UI |
| **Creature** | A specialist session with a saved scope and result |
| **CreatureSpec** | The definition of a specialist creature |
| **`CHIMERA_*`** | Environment variables that override settings-file values |

## D–H

| Term | Meaning |
| --- | --- |
| **Daemon** | The project's background service started with `chimera up` or `daemon start`; uses a private local control socket |
| **`ExecutionScope`** | The allowed/denied paths, network permission, and commit permission for a run |
| **`FileSessionStore`** | The session backend that stores conversations and records under `.chimera/` |
| **Fork** | A new saved conversation created from an existing one |
| **Harness** | The `chimera-core` orchestrator that holds subsystem backends and runs the phases |

## I–M

| Term | Meaning |
| --- | --- |
| **Iteration** | One model/tool step; capped by `agent.max_iterations` |
| **Leash** | A review setting (`leash all`) that selects review of every action |
| **MCP** | Model Context Protocol; the shared format CHIMERA uses to connect external tool programs |
| **Memory** | Saved project reference facts that requests can read; memory cannot grant permission |

## O–R

| Term | Meaning |
| --- | --- |
| **`ObjectiveRequest`** | The operator's request entering the harness |
| **OpenAI-compatible** | A service that accepts the chat request format CHIMERA sends; it may run locally or be hosted |
| **Pack** | A saved team definition used to start specialist work |
| **Policy** | Project restrictions such as `read-only` or `supervised` |
| **Provider** | The model service and the settings CHIMERA uses to reach it |
| **Replay** | Displaying a saved conversation without rerunning tools; may show private text |
| **`RunReport`** | The result of a completed run |
| **`RunLease`** | The claim that one process owns an active session run |

## S–Z

| Term | Meaning |
| --- | --- |
| **Session** | A saved conversation and its records, identified by a session ID |
| **Skill** | A completed objective saved so it can be run again under current permissions |
| **`CapturedSkill`** | The stored form of a saved skill |
| **ToolRouter** | The abstraction that lists tools, checks approval, and invokes a tool call |
| **Trace** | Saved event records for live follow, replay, and audit |
| **`TraceSink`** | The channel-based destination for trace events |
| **World** | A saved environment for commands: `local_shell`, `worktree_read_only`, or `worktree_read_write` |
| **`WorldManager`** | The sandbox backend that spawns, pauses, resumes, and closes worlds |
| **Worktree** | A separate Git working copy used as an execution world |

---

## Terms that are not proof

| Phrase | What it does not prove |
| --- | --- |
| "Tool listed" | The tool works in a real call |
| "Health check passed" | A real invocation succeeded |
| "Command exists" | Its outside service is configured |
| "Job scheduled" | The job ran or delivered a notification |
| "Notification delivered" | A person read it |
| "Model says done" | The change is correct |

---

**Back to [Home](Home).**
