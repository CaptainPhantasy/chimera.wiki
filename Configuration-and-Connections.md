# Configuration and Connections

**Settings, provider precedence, environment overrides, and connection checks.**

[Home](Home) · [Getting Started](Getting-Started) · [Workspace Layout](Workspace-Layout-and-Build)

---

CHIMERA uses a service that accepts OpenAI-compatible chat requests. The service can run locally or be hosted elsewhere.

## Settings files

| File | Contains | Created by |
| --- | --- | --- |
| `~/.chimera/config.json` | Provider, model, timeouts, request limits, `agent.max_iterations` | `chimera init`, provider chooser |
| `<project>/.chimera/` | Conversations, approvals, recovery copies, jobs, artifacts | Normal use |

`chimera init` creates a missing settings file and preserves an existing one. It does not install or start a model service.

---

## Which settings win

CHIMERA reads its defaults, overlays the selected file, then overlays `CHIMERA_*` environment values.

<div align="center">

![Settings precedence: defaults, then the selected file, then CHIMERA environment values](https://raw.githubusercontent.com/wiki/CaptainPhantasy/chimera/diagrams/figures/settings-precedence.svg)

*Each layer overrides the one before it. `OPENAI_API_KEY` is a last-resort fallback for the access key.*

</div>

`OPENAI_API_KEY` is a fallback when neither an explicit CHIMERA key nor a file key is set. This fallback also applies to local providers.

| Environment variable | Overrides |
| --- | --- |
| `CHIMERA_CONFIG` | Selected settings-file path |
| `CHIMERA_PROVIDER` | Provider name |
| `CHIMERA_BASE_URL` | Service address |
| `CHIMERA_MODEL` | Model name |
| `CHIMERA_API_KEY` | Access key |
| `CHIMERA_TEMPERATURE` | Temperature |
| `CHIMERA_MAX_TOKENS` | Output limit |
| `CHIMERA_REQUEST_TIMEOUT_SECS` | Total request timeout |
| `CHIMERA_IDLE_TIMEOUT_SECS` | Response idle timeout |
| `CHIMERA_MAX_RESPONSE_BYTES` | Response size limit |
| `CHIMERA_MAX_ITERATIONS` | Work step limit |

To choose a separate file for one launch:

```sh
CHIMERA_CONFIG=/absolute/path/to/config.json chimera tui
```

> **Environment values keep winning in that session.** After editing the file, finish or cancel active work and use `/reload`. Changes to environment values require restarting the app.

---

## Example settings file

```json
{
  "provider": {
    "name": "local",
    "base_url": "http://127.0.0.1:1234/v1",
    "model": "YOUR_LOADED_MODEL",
    "api_key": "",
    "temperature": 0.0,
    "max_tokens": 8192,
    "request_timeout_secs": 120,
    "idle_timeout_secs": 30,
    "max_response_bytes": 8388608
  },
  "agent": {
    "max_iterations": 40
  }
}
```

Use the service's actual address and model name. CHIMERA adds `/chat/completions` to the base address. The example does not start a server.

| Setting | Meaning |
| --- | --- |
| `name` | Provider label shown in the app |
| `base_url` | Service base address, usually ending in `/v1` |
| `model` | Exact model name recognized by that service |
| `api_key` | Access key, when required |
| `temperature` | Sampling setting passed to the model |
| `max_tokens` | Requested output limit |
| `request_timeout_secs` | Total time allowed for one model request |
| `idle_timeout_secs` | Allowed wait between response pieces |
| `max_response_bytes` | Maximum response size CHIMERA accepts |
| `agent.max_iterations` | Maximum model/tool steps for a request |

Settings are JSON: double quotes, no trailing commas. Unknown fields and invalid explicit settings produce errors rather than silently switching services.

> **Never enter keys into chat.** Use private settings, `CHIMERA_API_KEY`, or your service's own credential store. Keys are masked in the setup form and are not written to conversation history.

---

## The provider chooser

Press **F2**, or type `/connect` or `/setup`.

| Control | Action |
| --- | --- |
| Type | Filter the provider list |
| Arrow keys + Enter | Select |
| Tab | Move between fields |
| Ctrl+U | Clear the current field |
| Enter on the key field | Check the connection |
| Escape | Cancel without changing saved settings |
| F2 while composing | Open setup and preserve the draft |

Saved connections appear at the top of `/connect`. The check reads the model list without sending a chat request.

### Changing models later

| Command | Effect |
| --- | --- |
| `/model` | Show the selected model |
| `/models` | List a saved service's models and save your choice as a lasting default |
| `/model NAME` | Change the model for this open chat; does not save it to the file |
| `/reload` | Read saved settings again when no request is running |

When `CHIMERA_MODEL` or another environment value is set, it keeps winning in that session and the screen says so. Reloading returns to the configured settings.

---

## Connection checks

```sh
chimera doctor
chimera run "Reply with a short greeting. Do not use tools."
```

| Command | Checks | Limits |
| --- | --- | --- |
| `chimera doctor` | Settings, saved sessions, tool registration | Does not contact the model |
| Greeting request | The model answers | Does not prove tool-call support |
| Small read-only request | Project reading works | Does not prove a larger change is correct |

Hosted requests use your account and may cost money. Usage totals appear only when the service supplies them; CHIMERA does not estimate cost.

---

## Optional connection settings

| Area | Needs | Page |
| --- | --- | --- |
| Browser steps | Node.js, Chrome, Puppeteer | [Tools and Integrations](Tools-and-Integrations) |
| External tool programs | An installed MCP server program | [Tools and Integrations](Tools-and-Integrations) |
| Android | Android development tools and an emulator profile | [Tools and Integrations](Tools-and-Integrations) |
| Notifications | A local inbox or an HTTPS webhook | [Tools and Integrations](Tools-and-Integrations) |

> **A command being listed does not mean its outside service is configured.** Each optional connection has its own dependencies and review requirements.

---

**Next:** [Workspace Layout and Build](Workspace-Layout-and-Build) for the crate map and build commands.
