# Reference Implementation

We use [SWE-agent/mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent) as a reference implementation for understanding a minimal LLM-powered software engineering agent.

The repository provides a lightweight architecture covering agent execution, environment interaction, model integration, and control flow.

## Core Components

| File | Description |
|---|---|
| `src/minisweagent/agents/default.py` | Implements the main agent execution loop. |
| `src/minisweagent/environments/local.py` | Handles local shell command execution using Python subprocesses. |
| `src/minisweagent/models/litellm_textbased_model.py` | Manages LLM interactions and action parsing. |
| `config/mini_textbased.yaml` | Defines system prompts, task prompts, observation templates, and formatting instructions. |
| `src/minisweagent/exceptions.py` | Defines exceptions for agent control flow, execution limits, interruptions, and submission handling. |

## Agent Control Flow

The following flowchart illustrates the execution lifecycle, including model interaction, action execution, error handling, exception handling, and termination.

```mermaid
flowchart TD
    A["run: add system + task messages"] --> B["step"]
    B --> C["query: check limits, call model, append reply"]

    C --> D["execute_actions: run each command in an environment"]
    C --> E["Submitted / LimitsExceeded / TimeExceeded"]

    D --> F["append observation output to transcript"]
    D --> G["FormatError"]

    G --> H["append error feedback, continue"]
    E --> I["exception carries exit message"]

    F --> J{"last message role == exit?"}
    H --> J
    I --> J

    J -->|No| B
    J -->|Yes| K["return result"]
```

## Supporting Components

| File | Description |
|---|---|
| `docs/advanced/control_flow.md` | Documents the agent's control-flow architecture. |
| `src/minisweagent/run/hello_world.py` | Demonstrates basic agent usage. |
| `src/minisweagent/run/mini.py` | Provides the command-line interface. |

## Repository

- **Source:** [SWE-agent/mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent)
- **Documentation:** [Official Repository Documentation](https://github.com/SWE-agent/mini-swe-agent/tree/main/docs)

## Purpose

This implementation serves as an architectural reference for studying agent loops, tool execution, LLM integration, and structured agent control flow. It is used for design reference rather than as a direct replacement for the project's own implementation.
