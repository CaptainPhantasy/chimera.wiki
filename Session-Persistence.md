# Session Persistence

**Saved conversations, checkpoints, restoration, and recovery.**

![Storage](https://img.shields.io/badge/records-project--local-2ea44f?style=flat-square)

[Home](Home) · [Agent Core Runtime](Agent-Core-Runtime) · [CLI](CLI-and-Headless-Operation)

---

Conversations and project records live in the project's `.chimera/` folder, handled by `FileSessionStore` in `chimera-session`. Run session commands from the original project folder.

## What is stored where

| Location | Contents |
| --- | --- |
| `<project>/.chimera/` | Conversations, approvals, recovery copies, jobs, artifacts |
| `~/.chimera/config.json` | Provider and model settings |

Keep both private and backed up. Ignore `.chimera/` and secret environment files in every project where you use CHIMERA.

---

## Session commands

```sh
chimera session list
chimera session resume SESSION_ID
chimera session fork SESSION_ID
chimera session recover SESSION_ID
chimera session export SESSION_ID
chimera replay SESSION_ID
```

| Command | Result |
| --- | --- |
| `session list` | Identifiers for this project's saved conversations |
| `session resume SESSION_ID` | Opens the saved chat |
| `session fork SESSION_ID` | Creates another saved conversation from it; use the returned identifier to resume the copy |
| `session recover SESSION_ID` | Restores the previous saved record and preserves the damaged copy |
| `session export SESSION_ID` | Diagnostic data without conversation bodies, tool arguments, or file paths |
| `replay SESSION_ID` | Displays the saved conversation without rerunning tools |

<div align="center">

![Session lifecycle: live session, saved record, resume, fork, replay, export, recover](https://raw.githubusercontent.com/wiki/CaptainPhantasy/chimera/diagrams/figures/session-lifecycle.svg)

*A saved record can be resumed, forked, replayed, exported, or recovered without losing the damaged copy.*

</div>

> **Replay can expose private text.** `replay` and `trace show` display the saved conversation. `export` reduces content but should still be inspected before sharing.

---

## Checkpoints and file restoration

A checkpoint saves conversation state and **only the files named with `--file`**.

```sh
chimera checkpoint create --session SESSION_ID --file src/example.rs --file notes.txt
chimera checkpoint list
chimera rollback CHECKPOINT_ID
```

| Rule | Detail |
| --- | --- |
| Files | Only `--file` paths are captured |
| No file arguments | It is **not** a project backup |
| No `--session` | Selects the newest session |
| Restore | Requires review in an interactive terminal |
| Intervening edits | Checked before restoring |
| Preservation | Replaced versions and restoration history are preserved |
| Unlisted files | Remain outside the restoration |

> **A checkpoint is not a backup.** If you want restore coverage, name every file that matters.

---

## Recover versus roll back

| Action | Targets | Preserves damaged data |
| --- | --- | --- |
| `session recover SESSION_ID` | The saved session record | Yes — the damaged copy is preserved |
| `rollback CHECKPOINT_ID` | The named project files in a checkpoint | Yes — replaced versions and history are preserved |

Recovering a damaged session record is different from rolling back project files.

---

## Run lifecycle

Each run is leased to one process while it is active. Events are appended to the session as the run proceeds, and the run is closed with an outcome. This is what lets CHIMERA:

- resume a saved chat,
- fork a conversation without disturbing the original,
- replay a conversation without rerunning tools,
- detect and quarantine damaged records.

Background work uses the same records. After a crash, uncertain work is marked interrupted and paused so possible side effects are not automatically repeated.

---

## Housekeeping

| Task | Command |
| --- | --- |
| Find saved work | `chimera session list` |
| Inspect project status | `chimera status` |
| Reduced diagnostics | `chimera session export SESSION_ID` |
| Follow trace events | `chimera trace live` |
| Display saved conversation | `chimera trace show SESSION_ID` |

Removing the executable is not a way to erase conversations. A managed package's `uninstall` action moves program files to quarantine and preserves project data and settings.

---

**Next:** [Development, Testing, and Release](Development-Testing-and-Release) for build, test, and packaging workflows.
