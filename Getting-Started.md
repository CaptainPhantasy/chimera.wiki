# Getting Started

**Get the program open, connect a model, and do one small piece of work.**

![Version](https://img.shields.io/badge/version-0.1.0-blue?style=flat-square)
![Platform](https://img.shields.io/badge/platform-macOS-lightgrey?style=flat-square)

[Home](Home) · [Configuration](Configuration-and-Connections) · [Commands](CLI-and-Headless-Operation)

---

This guide covers CHIMERA 0.1.0 on macOS. Run every command from the project folder you want CHIMERA to work on.

## At a glance

| Step | Command | Result |
| --- | --- | --- |
| 1. Build or install | `cargo build --locked --release -p chimera-cli` | `target/release/chimera` |
| 2. Open the project | `chimera init` | Creates missing settings, preserves existing ones |
| 3. Open chat | `chimera tui` | The chat screen, even before a model is configured |
| 4. Connect a model | `/connect` or **F2** | Provider chooser, connection check, saved model |
| 5. Check the model | `Reply with a short greeting. Do not use tools.` | Proof the selected model can answer |
| 6. Do small work | `/plan …` then `/run …` | A reviewed change, under approval |

---

## 1. Get the program

If CHIMERA is already installed:

```sh
chimera --version
chimera --help
```

To build from source, use Rust 1.98 or later and Cargo:

```sh
git clone https://github.com/CaptainPhantasy/chimera.git
cd chimera
cargo build --locked --release -p chimera-cli
./target/release/chimera --version
```

In the rest of the documentation, `chimera` means your installed program or the full path to `target/release/chimera`. Building does not install a model or start a model server.

> **Note:** This version targets macOS. Put `target/release` on your command search path, or keep using the full path, when you move to another project folder.

### Installing a local release package

If you have a CHIMERA package containing `release.json`, `SHA256SUMS`, and `install.py`, use its bundled installer from the unpacked package folder:

```sh
python3 install.py install --package . --prefix "$HOME/.local"
python3 install.py status --prefix "$HOME/.local"
```

Use `update` in place of `install` for an existing managed installation. The installer verifies the package and preserves replaced files. Do not point it at the source repository as though it were a packaged release.

---

## 2. Open your project

```sh
cd /path/to/your/project
chimera init
chimera tui
```

`init` creates the settings file if needed and preserves existing settings. The interactive screen can open even when model setup is incomplete. Ordinary `run` and `plan` commands require valid model settings before starting work.

> **Project records stay with the project.** Conversations, approvals, recovery copies, jobs, and artifacts live in the project's `.chimera/` folder. Settings normally live in `~/.chimera/config.json`.

---

## 3. Connect a model

Press **F2** or type `/connect` and press Enter. `/setup` opens the same chooser.

1. Choose **OpenAI**, **OpenRouter**, **Groq**, **LM Studio**, **Ollama**, or **Custom**. Type to narrow the list; use the arrow keys and Enter to select.
2. Keep the supplied address or enter your own. Local services must already be running with a model loaded.
3. Paste the access key into the masked key field. Local services can usually leave it blank. Press Enter to check the connection.
4. Choose from the models returned by the service. CHIMERA saves the connection and selected model, then returns to chat.

**Tab** moves between fields. **Ctrl+U** clears a field. **Escape** cancels without changing saved settings. Pressing **F2** while composing a request preserves the draft.

> **What the check does:** it fetches model names. It does not send a chat request. A rejected key, unavailable service, or empty model list appears in the form so you can correct it and retry.

Keys never enter the conversation or input history. Saved settings and their previous copies are readable only by your account.

---

## 4. Check the connection

Send a short request in the same chat:

```text
Reply with a short greeting. Do not use tools.
```

The provider chooser checks the model list. This greeting checks whether the selected model can answer. Follow it with a small read-only project request before a larger job.

| Check | Answers | Does not prove |
| --- | --- | --- |
| `chimera doctor` | Local settings, saved sessions, tool registration | The model connection |
| Greeting request | The model answers | Tool-call support |
| Small read-only request | The model can read the project | That a larger change is correct |

---

## 5. Do one small job

In the chat screen:

```text
/plan Read this project and suggest one small improvement. Do not change files.
```

When you are happy with the suggestion:

```text
/run Make that small improvement and run the relevant check.
```

Read each proposed action. `/approve` allows that exact action once; `/deny` refuses it. In ordinary terminal mode, answer the action prompt with `yes` or `no`. Approval applies once to those exact arguments and expires after five minutes.

Read the changed files and check output before treating the job as finished.

---

## 6. Leave and come back

Use `/quit` to leave the screen. To find and reopen saved work, run these from the original project folder:

```sh
chimera session list
chimera session resume SESSION_ID
```

| Command | Result |
| --- | --- |
| `chimera session list` | Identifiers for this project's saved conversations |
| `chimera session resume SESSION_ID` | Reopens the saved chat |
| `chimera session fork SESSION_ID` | Creates a separate saved conversation from it |
| `chimera replay SESSION_ID` | Displays the conversation without rerunning tools |
| `chimera session export SESSION_ID` | Reduced diagnostics without conversation bodies or file paths |

Keep these close: **F1** for help, **Escape** to close help, **`/cancel`** to stop work while staying in chat, and **`/quit`** to stop and leave.

The full key and command set is on **[Terminal UI](Terminal-UI)** and **[CLI and Headless Operation](CLI-and-Headless-Operation)**.

---

## Quick troubleshooting

| Symptom | What to check |
| --- | --- |
| `chimera` is not found | Use the executable's full path, or add its folder to your command search path |
| "Model setup needed" | Use `/connect`, choose the service, correct its address or key |
| Settings cannot be parsed | Check JSON syntax, recognized fields, and the file selected by `CHIMERA_CONFIG` |
| Connection refused | Start the configured model service and check the address and port |
| Authentication error | Check the service and key in private settings; never paste the key into chat |
| Model not found | Copy the exact available model name from your service |
| Work limit reached | Progress is saved; resume with a smaller request or adjust `max_iterations` |

More detail is in the [user manual](https://github.com/CaptainPhantasy/chimera/blob/main/docs/USER_MANUAL.md#when-something-goes-wrong).

---

**Next:** [Configuration and Connections](Configuration-and-Connections) to learn the settings file and precedence rules.
