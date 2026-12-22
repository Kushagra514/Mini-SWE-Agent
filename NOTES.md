
- 2026-12-19: Exceptions carry exit messages; `run()` catches `InterruptAgentFlow`.
  See `docs/exceptions.md`, `docs/control-flow.md`.
- 2026-12-21 — Environment: command execution via `subprocess.Popen` with
  process-group kill on timeout; submission detected by magic first output
  line. See `docs/environment.md`.
- 2026-12-22 — Model: text protocol with regex action extraction
  (```mswea_bash_command fenced block); FormatError on != 1 action;
  observations rendered through a truncating Jinja template. See
  `docs/model.md`.
