# CLI and Headless Operation

**Ordinary terminal runs, structured output, background jobs, and the local daemon.**

[Home](Home) · [Terminal UI](Terminal-UI) · [Session Persistence](Session-Persistence)

---

Run terminal commands from your project folder. `chimera` means the installed program or its full path. Replace uppercase names such as `SESSION_ID` with real values shown by the app.

## Command groups

| Command | What it does |
| --- | --- |
| `chimera --version` | Show the app version |
| `chimera --help` | List command groups; add `--help` to any group or command for its arguments |
| `chimera init` | Create missing settings without replacing an existing file |
| `chimera doctor` | Check local settings and records; does not contact the model |
| `chimera status` | Show this project's conversation count and policy |
| `chimera tui` | Open chat |
| `chimera tui "request"` | Open chat with a starting request |
| `chimera run "request"` | Run a request in the ordinary terminal |
| `chimera run -i "request"` | Run a request in chat; `-i` means `--interactive` |
| `chimera plan "request"` | Read and plan; reject file changes and shell commands |

For exact arguments:

```sh
chimera --help
chimera run --help
chimera session --help
```

---

## Two modes of work

```mermaid
flowchart LR
    A["chimera run TEXT"] --> B["Ordinary terminal run"]
    C["chimera run -i TEXT"] --> D["Interactive chat"]
    E["chimera plan TEXT"] --> F["Read-only planning"]
    B --> G["Each action reviewed at the terminal"]
    D --> H["/approve or /deny"]
    F --> I["No file changes or shell commands"]
```

| Mode | File changes | Command | Review |
| --- | --- | --- | --- |
| `plan` | Rejected | Rejected | Reading and advice only |
| `run` | Allowed under policy | Allowed under policy | Exact action, once |
| `run -i` | Allowed under policy | Allowed under policy | `/approve` or `/deny` in chat |

A saved read-only policy still applies to `run` and to chat `/run`.

---

## Structured output for scripts

```sh
chimera run "Summarize the repository layout." --format json
```

| Flag | Behavior |
| --- | --- |
| `--format human` | Default |
| `--format json` | Structured output for scripts |
| `--profile read-only` | Restricts that invocation |
| `--profile supervised` | Still respects saved project restrictions |
| `-v`, `--verbose` | Extra diagnostics |
| `-h`, `-V` | Help and version |

> **A script must still read the result.** Without interactive review, an action is normally denied. `CHIMERA_WAIT_APPROVAL=1` lets an ordinary run wait for an exact decision from another terminal in the same project. A program reading structured output must inspect the final result and process exit status.

Interactive chat requires human output.

---

## Approvals from another terminal

```sh
chimera approve list
chimera approve next
chimera approve action ACTION_ID
chimera deny ACTION_ID
```

Approval applies once to the exact arguments and expires after five minutes. Blanket `approve plan` is unavailable.

---

## Background work

```sh
chimera schedule hourly "Read the project and report changed source files."
chimera schedule daily "Review changed source files."
chimera schedule every:900 "Review changed source files."
chimera watch "Review changed source files." --pattern "src/**"
chimera up
chimera jobs list
chimera daemon status
```

| Command | Effect |
| --- | --- |
| `schedule` | Saves a scheduled job |
| `watch` | Reacts to matching project files |
| `up` | Starts the project's background service |
| `down` | Stops it |
| `daemon start` / `daemon stop` | Aliases for `up` and `down` |
| `daemon serve` | Runs the service in the foreground for diagnosis |
| `jobs list` | Lists jobs |
| `jobs inspect JOB_ID` | Shows one job |
| `jobs pause JOB_ID` | Pauses a job |
| `jobs resume JOB_ID` | Resumes a job |
| `jobs cancel JOB_ID` | Cancels a job |

### Schedule formats

| Format | Example |
| --- | --- |
| Hourly | `hourly` |
| Daily | `daily` |
| Interval | `every:SECONDS` |
| One time | `once:DATE_WITH_TIME_ZONE` |
| Cron | `cron:FIVE_NUMERIC_UTC_FIELDS` |

The cron form is a five-part time schedule interpreted in UTC. Quote a schedule containing spaces.

> **Creating a schedule does not prove it ran.** The service uses a private local control socket, not a public network port. Merely creating a schedule does not prove it has run or delivered a notification.

Background changes still need exact approval. Failed jobs pause. After a crash, uncertain work is marked interrupted and paused, preventing automatic repetition of possible side effects. Inspect its saved result before resuming.

---

## Diagnostics

```sh
chimera doctor
chimera status
chimera trace live
chimera trace show SESSION_ID
chimera trace export SESSION_ID
chimera session export SESSION_ID
```

| Command | Use |
| --- | --- |
| `doctor` | Local settings and records |
| `status` | Conversation count and policy |
| `trace live` | Follow saved event types until Ctrl+C |
| `trace show` | Display saved conversation text |
| `trace export` | Reduced diagnostic export |
| `session export` | Reduced diagnostic export without conversation bodies, tool arguments, or file paths |

---

## Exit behavior

| Key | Effect |
| --- | --- |
| Ctrl+C in chat | Stop work and leave chat |
| Ctrl+C in ordinary terminal mode | Cancel active work |
| `/cancel` | Stop the current request and stay in chat |
| `/quit` or `/exit` | Stop work and leave the screen |

An empty or unfinished answer, a failed tool, or an exhausted work limit is unfinished work — regardless of exit code alone.

---

**Next:** [Session Persistence](Session-Persistence) for saved conversations, checkpoints, and recovery.
