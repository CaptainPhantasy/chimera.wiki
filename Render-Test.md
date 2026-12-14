# Render test

## A — minimal graph

```mermaid
graph TD;
    A-->B;
```

## B — quoted flowchart

```mermaid
flowchart LR
    A["chimera run"] --> B["chimera-cli"]
```

## C — unquoted flowchart

```mermaid
flowchart LR
    A[chimera run] --> B[chimera cli]
```

## D — Home diagram 1

```mermaid
flowchart LR
    A["chimera run"] --> B["chimera-cli<br/>main.rs"]
    B --> C["chimera-core<br/>Harness"]
    C --> A2["run_agent_loop<br/>model + tools"]
    C --> D["chimera-tools<br/>ToolRouter"]
```

## E — subgraphs

```mermaid
flowchart TD
    subgraph IF["Interface"]
        CLI["chimera-cli"]
        TUI["chimera-tui"]
    end
    CLI --> CORE["chimera-core"]
    TUI --> CORE
```
