# Model Layer

Source: `src/minisweagent/models/litellm_textbased_model.py`

`LitellmTextbasedModel` calls any LLM via `litellm.completion` and uses a
text protocol: the model replies in natural language plus exactly one bash
command inside a fenced block.

## Action extraction

Regex `r"```mswea_bash_command\s*\n(.*?)\n```"` extracts the command from the
reply. If the number of matches is not exactly one, a `FormatError` is raised
carrying the model's (billed) message plus a rendered format-error template —
this is what makes format recovery work in the agent loop.

## Observations

`format_observation_messages` renders each command result through a Jinja
observation template: exception info (if any), return code, and the output —
truncated with head/tail plus an elided-character warning when it exceeds
10,000 characters.

## Config

`action_regex` and `format_error_template` are overridable via config; extra
arguments pass through `model_kwargs` to the API call.
