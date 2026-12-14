# Terminal UI

**The chat surface: input, transcript, status, dialogs, help, and themes.**

![Ratatui](https://img.shields.io/badge/rendering-ratatui%200.29-6f42c1?style=flat-square)
![Input](https://img.shields.io/badge/input-crossterm%200.28-informational?style=flat-square)

[Home](Home) · [CLI](CLI-and-Headless-Operation) · [Security](Security-Policy-and-Sandboxing)

---

## Opening chat

```sh
chimera tui
chimera tui "Read this project and explain how its tests run."
chimera run --interactive "Help me make that improvement and check it."
```

The interactive screen can stay open while you fix missing settings. `/connect` (also `/setup` or **F2**) opens guided provider setup; `/reload` reads saved settings again.

---

## Anatomy of the screen

```mermaid
flowchart TD
    H["Header — app and model state"] --> T["Transcript — messages and tool results"]
    T --> C["Composer — your input"]
    C --> S["Status line — model, tokens, tools, cost, iterations, session"]
    H -.-> D["Dialogs — provider, sessions, files, approvals"]
```

The **status line** shows the selected model, token usage when the service supplies it, the tool count, cost when available, the iteration count, and a shortened session identifier. CHIMERA does not estimate cost.

### Responsive layout

| Terminal width | Layout behavior |
| --- | --- |
| Under 60 columns | Compact header and composer; shorter help text |
| 60–119 columns | Medium layout with the full composer and footer |
| 120 columns and wider, at least 16 rows | Side command choices appear alongside the composer |

The composer grows with the input. Transcript lines wrap to the available width.

![Help from the running CHIMERA app](https://raw.githubusercontent.com/CaptainPhantasy/chimera/main/docs/images/chimera-help.png)

*Help inside the running app. F1 opens it; Escape closes it.*

---

## Keys

| Key | Action |
| --- | --- |
| Enter | Send input |
| Shift+Enter or Alt+Enter | Add a new line, if your terminal sends that combination |
| Up / Down | Browse earlier input; scroll when help is open |
| Left / Right / Home / End | Move the input cursor |
| Alt+Left / Alt+Right | Move by word |
| PageUp / PageDown | Scroll the conversation |
| Tab | Expand the latest tool result |
| F1 / Escape | Open / close help; Escape cancels an open chooser |
| F2 | Open provider setup while keeping your draft |
| Ctrl+L | Switch theme |
| Ctrl+C | Stop work and leave chat; cancel active work in ordinary terminal mode |

> **New-line keys vary by terminal.** Some terminals send Shift+Enter as ordinary Enter. Try Alt+Enter if Shift+Enter sends the message.

---

## Chat commands

Type these inside CHIMERA, not at your shell prompt.

| Command | What it does |
| --- | --- |
| `/help` or `/?` | Open help |
| `/connect` or `/setup` | Choose a provider, enter a masked key, check its connection, save a model |
| `/reload` | Reload saved settings when no request is running |
| `/model` | Show the selected model |
| `/models` | List a service's models and save your choice as the default |
| `/model NAME` | Change the model for this open chat; does not save it to the settings file |
| `/tools` | List built-in tool descriptions |
| `/sessions` | List this project's saved session identifiers |
| `/plan TEXT` | Send a request in read-only mode |
| `/run TEXT` | Send a normal request, subject to saved permissions |
| `/approve` or `/deny` | Decide the currently displayed action once |
| `/cancel` | Stop the current request and stay in chat |
| `/clear` | Clear displayed messages; keep saved conversation context |
| `/theme` | Switch between light and dark |
| `/quit` or `/exit` | Stop work and leave the screen |

Plain text sends a normal request. A saved read-only policy still applies to `/run`.

---

## Dialogs and review

| Surface | Opens with | Notes |
| --- | --- | --- |
| Provider setup | `/connect`, `/setup`, **F2** | Masked key field, connection check, model list |
| Help | **F1**, `/help` | Escape closes |
| Session list | `/sessions` | Identifiers for this project |
| Approval prompt | A file change or command | `/approve` or `/deny` applies once |
| Provider chooser while composing | **F2** | The unsent draft is preserved |

Tab moves between fields. Ctrl+U clears a field. Escape cancels without changing saved settings.

---

## Reading results honestly

| Observation | What it means |
| --- | --- |
| Empty or unfinished answer | Unfinished work |
| Failed tool call | Unfinished work |
| Work limit reached | Progress is saved; resume with a smaller request |
| Usage totals missing | The service did not supply them |
| Model says "done" | A claim; check the files and command results |

`/clear` clears the displayed messages, not saved history or the conversation context. To start a separate conversation, leave and launch a new chat.

---

**Next:** [CLI and Headless Operation](CLI-and-Headless-Operation) for ordinary terminal runs, scripts, and background work.
