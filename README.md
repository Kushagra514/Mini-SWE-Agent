
**README.md**

```markdown
# mini-swe-agent-rebuild

A from-scratch reconstruction of the core of
[mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent) (~200 lines) to
understand how coding agents work. 14 days, 1 hour/day, one commit per day.

## Core Idea

A coding agent requires no frameworks or tool systems — only a conversation
transcript, a loop (`step() = execute_actions(query())`), a shell environment,
and a termination condition.

## Plan

| Day | Focus |
|-----|-------|
| 1 | Agent loop (`agents/default.py`) |
| 2 | Control flow (`docs/advanced/control_flow.md`, `exceptions.py`) |
| 3 | Environment (`local.py`), model layer (`litellm_textbased_model.py`), prompts (`mini_textbased.yaml`) |
| 4 | Run the reference implementation, inspect a trajectory |
| 5 | Environment class (subprocess) |
| 6 | Model class (API call, regex action parsing) |
| 7 | Agent loop |
| 8 | Prompts and observation template |
| 9 | Format error recovery |
| 10 | Submission detection, limits, trajectory saving |
| 11 | End-to-end wiring |
| 12 | Evaluation on a small task, comparison with reference |
| 13 | Output truncation and fixes |
| 14 | Retrospective and extensions |

## Conventions

- Architecture (loop, exception flow, message format) is reimplemented independently.
- Plumbing code (subprocess handling, templates) may be reused with source attribution.
- Prompts are written independently and compared against the reference afterwards.

## Documentation

- [NOTES.md](NOTES.md) — design notes and analysis
- [REFERENCES.md](REFERENCES.md) — reference implementation file index