# Security, Policy, and Sandboxing

**Exact-action approvals, project policy, autonomy levels, and bounded execution worlds.**

![Approvals](https://img.shields.io/badge/review-exact%20action-important?style=flat-square)

[Home](Home) · [Agent Core Runtime](Agent-Core-Runtime) · [Tools and Integrations](Tools-and-Integrations)

---

CHIMERA reviews file changes and shell commands before they run. An approval is specific to one action, one set of arguments, and one short window. It is not a blanket permission for the machine or the network.

## Approvals

Ordinary execution reviews each file change and shell command.

| Context | How to decide |
| --- | --- |
| Inside chat | `/approve` or `/deny` |
| Ordinary terminal | Type `yes` or `no` at the review prompt |
| Another terminal in the same project | `chimera approve list`, `chimera approve action ACTION_ID`, `chimera deny ACTION_ID` |

Read the tool name, file, command, and arguments before deciding. Approval applies **once** to those exact arguments and **expires after five minutes**.

> **`approve plan` is deliberately unavailable.** Approve exact actions instead.

### Pending actions from another terminal

```sh
chimera approve list
chimera approve next
chimera approve action ACTION_ID
chimera deny ACTION_ID
```

`approve next` opens review of the oldest pending action. `ACTION_ID` comes from the saved list.

### Non-interactive runs

| Setting | Behavior |
| --- | --- |
| Default, no interactive review | Actions are normally denied |
| `CHIMERA_WAIT_APPROVAL=1` | An ordinary run waits for an exact decision from another terminal in the same project |
| `--format json` | Structured output for scripts; the caller must inspect the final result and exit status |

---

## Project policy

```sh
chimera policy show
chimera policy edit
chimera policy set read-only
chimera policy set supervised
```

| Setting | Effect |
| --- | --- |
| `read-only` | Saves a project restriction on file changes and commands |
| `supervised` | Returns to normal review |
| `--profile read-only` | Restricts one invocation |
| `--profile supervised` | Respects saved project restrictions |

> **Supervised mode does not cancel an existing saved read-only restriction.** Check `chimera policy show` when behavior seems stricter than expected.

`policy edit` prints the policy-file path and guidance; it does not open an editor.

---

## Autonomy and leashes

```sh
chimera autonomy set none
chimera autonomy set low
chimera autonomy set medium
chimera leash all
```

| Level | Behavior |
| --- | --- |
| `none` | Stops agent tools |
| `low` | Asks before every tool |
| `medium` | Asks before changes and commands |
| `leash all` | Selects review of every action |

Higher automatic permission levels are unavailable. A disabled tool remains disabled until explicitly enabled. `promote` can restore supervised operation, not unrestricted permission.

---

## Built-in tool boundaries

| Control | Command |
| --- | --- |
| List tools | `chimera tool list` |
| Inspect one tool | `chimera tool inspect TOOL_NAME` |
| Check registration | `chimera tool healthcheck TOOL_NAME` |
| Disable the shell tool | `chimera tool disable bash` |
| Re-enable it, still under review | `chimera tool enable bash` |

Files read before an edit are checked for intervening changes. Original file contents are preserved for recovery. Tools have project and private-data boundaries; an approval does not grant unrestricted access to the machine or the network.

> **Health check is registration, not a successful call.** `tool healthcheck` shows the tool is known. It does not prove a real invocation will succeed.

---

## Execution worlds

A **world** is a saved environment for commands.

```sh
chimera world spawn local_shell
chimera world exec WORLD_ID "pwd"
chimera run "Read the project and explain it." --world WORLD_ID
chimera world close WORLD_ID
```

| World kind | Meaning |
| --- | --- |
| `local_shell` | Commands in the local shell environment |
| `worktree_read_only` | A separate Git working copy, read-only |
| `worktree_read_write` | A separate Git working copy with edits (`worktree` is an alias) |

Virtual-machine and container world types are **not implemented** in this version. The `WorldKind` enum in `chimera-sandbox` also names container, micro-VM, browser-sandbox, mobile-emulator, and remote-runner variants; the documented usable set for 0.1.0 is the three above.

| Rule | Detail |
| --- | --- |
| Approval | Commands require approval |
| Ownership | Pausing or closing a world stops its owned commands |
| Edits | Closing preserves working copies with edits |
| Attachment | Worlds attach to ordinary terminal runs, not interactive chat |
| Combination | `--world` cannot be combined with `--mcp-config` |

Use `world list` and `world inspect WORLD_ID` to inspect saved worlds.

---

## Execution scope

`ExecutionScope` defines allowed and denied paths, network permission, and commit permission for a run. Approval classes (`ApprovalClass`) gate low, medium, and high-risk actions. Stubs and mocks allow safe local runs without side effects during development and testing.

```mermaid
flowchart TD
    A["Proposed action"] --> B{"Tool and arguments"}
    B --> C["ExecutionScope check"]
    C -->|outside scope| D["Refused"]
    C -->|inside scope| E["ApprovalClass"]
    E -->|read-only| F["Run"]
    E -->|change or command| G["Operator review"]
    G -->|approve once| F
    G -->|deny or timeout| H["Not run"]
```

---

## Private data

| Location | Contains |
| --- | --- |
| `<project>/.chimera/` | Conversations, approvals, recovery copies, jobs, artifacts |
| `~/.chimera/` | Settings and saved connections |

- Keep both private and backed up.
- Ignore `.chimera/` and secret environment files in every project where you use CHIMERA.
- `replay` and `trace show` display private conversation text.
- `session export` and `trace export` reduce diagnostic data but should still be inspected before sharing.

---

## A practical review habit

1. Read the exact action, file, or command.
2. Decide once for that action — not for the class of actions.
3. After it runs, read the changed files and the command output.
4. Treat "the model said it worked" as a claim, not evidence.

---

**Next:** [Tools and Integrations](Tools-and-Integrations) for built-in tools, MCP programs, browser steps, and notifications.
