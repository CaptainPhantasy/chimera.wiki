# Tools and Integrations

**Built-in tools, external MCP programs, reviewed browser steps, Android control, and notifications.**

[Home](Home) · [Security](Security-Policy-and-Sandboxing) · [CLI](CLI-and-Headless-Operation)

---

## Built-in tools

The default router exposes file, search, shell, and Git tools.

| Tool | Purpose |
| --- | --- |
| `read_file` | Read a file as UTF-8 text |
| `write_file` | Write content to a file, creating parent directories |
| `edit_file` | Replace the first unique occurrence of old text with new text |
| `glob` | Find files matching a glob pattern (respects `.gitignore`) |
| `grep` | Search file contents with a regular expression (respects `.gitignore`) |
| `bash` | Run a shell command and capture output |
| `git_status` | Run `git status --porcelain=v1` in the repository |

![Built-in tool list in a real CHIMERA session](https://raw.githubusercontent.com/CaptainPhantasy/chimera/main/docs/images/chimera-tools.png)

*The actual app showing `/tools`. Captured from the built program; no generated interface or invented conversation.*

### Tool commands

```sh
chimera tool list
chimera tool inspect TOOL_NAME
chimera tool healthcheck TOOL_NAME
chimera tool test git_status
chimera tool disable bash
chimera tool enable bash
```

| Command | Effect |
| --- | --- |
| `tool list` | Show built-in tools |
| `tool inspect NAME` | Show one tool's description |
| `tool healthcheck NAME` | Check registration — not a successful real call |
| `tool test NAME` | Generic test for `glob`, `grep`, and `git_status` only |
| `tool disable NAME` | Disable a tool until explicitly enabled |
| `tool enable NAME` | Re-enable it; normal review still applies |

> **Disabling the shell tool does not disable approvals generally.** Other tools keep their own review rules.

---

## External tool programs (MCP)

The `mcp` commands connect other tool programs through MCP, a shared format for exposing tools and resources.

### Server definitions

`servers.json` is an array of server definitions. For an installed program using standard input and output:

```json
[
  {
    "name": "my-tools",
    "transport": {"type": "stdio"},
    "command": "/absolute/path/to/server-program",
    "args": [],
    "env": {}
  }
]
```

The program path is a placeholder. Use an actual installed server and its required arguments.

```sh
chimera mcp --config servers.json healthcheck my-tools
chimera mcp --config servers.json tools my-tools
chimera mcp --config servers.json call my-tools TOOL --args '{"key":"value"}'
chimera mcp --config servers.json resources my-tools
chimera mcp --config servers.json read my-tools RESOURCE_URI
chimera run "objective" --mcp-config servers.json
```

| Rule | Detail |
| --- | --- |
| Startup | Starting the program needs explicit review |
| Calls | Each later tool call has its own approval |
| Failure | Failed connections require fresh startup review |
| Uncertainty | Uncertain calls are not automatically repeated |
| Permissions | Server descriptions cannot grant permission |
| Combination | `--mcp-config` cannot be combined with `--world` or interactive chat |

---

## Browser steps

Browser actions need **Node.js**, **Chrome**, and **Puppeteer**, the program that controls Chrome.

Save actions as JSON:

```json
[
  {"action": "wait_for", "selector": "h1", "timeout_ms": 10000},
  {"action": "read_text", "selector": "h1"},
  {"action": "screenshot"}
]
```

Then review and run:

```sh
chimera browser open https://example.com \
  --allow-origin https://example.com \
  --actions actions.json \
  --output-dir evidence
```

| Rule | Detail |
| --- | --- |
| Origins | Repeat `--allow-origin` for each required origin (scheme, host, optional port) |
| Offline default | Without allowed origins, page requests stay offline |
| Network | Chrome still needs reviewed network access; the origin rule is not full machine-level network isolation |
| Output | Each run saves a report and screenshot in its own output subfolder |
| Cleanup | The run closes its owned Chrome process |

---

## Android

```sh
chimera phone boot PROFILE --app app.apk --package APP_PACKAGE --network
```

| Requirement | Detail |
| --- | --- |
| Tooling | Android development tools and an existing emulator profile |
| App location | The application file must be inside the project |
| Review | Starting the emulator, installing and opening the app, saving a screenshot, and stopping the owned emulator are reviewed |
| Network | Network-disabled operation is unavailable and is rejected |
| Verification | The macOS terminal documentation checks do not verify an Android device |

---

## Notifications

```sh
chimera notify destination local --terminal
chimera notify destination NAME --url HTTPS_URL
chimera notify destinations
chimera notify send NAME "Subject" "Body"
chimera notify approval ACTION_ID --destination NAME
chimera notify list
chimera notify inspect MESSAGE_ID
chimera notify inbox
chimera notify acknowledge MESSAGE_ID
chimera notify disable NAME
```

| Behavior | Detail |
| --- | --- |
| Send | Shows the message for review before sending once |
| Webhook | Address that accepts messages from another program |
| Receipt | A successful service response means it accepted the message, not that a person read it |
| Approval notice | `notify approval` sends an existing action for review |
| Decision | The receiver still needs an authenticated terminal for this project to approve or deny |
| Authority | A webhook response cannot approve work |

---

## What is actually connected

Use this distinction when reading the command list:

| State | Meaning |
| --- | --- |
| **Command exists** | The executable accepts it |
| **Dependencies installed** | Browser, Android, or MCP software is present |
| **Configured** | A destination, server, or profile is saved |
| **Verified** | You ran it and read the real result |

A command being listed does not prove its outside service is configured.

---

**Next:** [Terminal UI](Terminal-UI) for the chat surface, keys, and dialogs.
