# Reference Implementation

Repository: [SWE-agent/mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent)

## Core

| File | Description |
|------|-------------|
| `src/minisweagent/agents/default.py` | Agent loop (~100 lines) |
| `src/minisweagent/environments/local.py` | Bash execution via subprocess |
| `src/minisweagent/models/litellm_textbased_model.py` | LLM calls, regex action parsing |
| `config/mini_textbased.yaml` | Prompt templates (system, task, observation, format error) |
| `src/minisweagent/exceptions.py` | `FormatError`, `InterruptAgentFlow`, `Submitted`, `LimitsExceeded`, `TimeExceeded` |

## Supporting

| File | Description |
|------|-------------|
| `docs/advanced/control_flow.md` | Official control-flow diagram |
| `src/minisweagent/run/hello_world.py` | Minimal usage example |
| `src/minisweagent/run/mini.py` | CLI entry point |

Browse online: press `.` on the GitHub repository page for github.dev.