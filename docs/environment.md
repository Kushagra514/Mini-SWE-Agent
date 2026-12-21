# Environment Layer

Source: `src/minisweagent/environments/local.py`

`LocalEnvironment.execute(action)` runs `action["command"]` via
`subprocess.Popen(shell=True)` and returns
`{"output", "returncode", "exception_info"}` (on failure, `returncode: -1`
plus `extra` with the exception details).

## Execution (`_run`)

- `start_new_session=True` (POSIX) puts the command in its own process group.
- On timeout: `os.killpg(process.pid, SIGKILL)` kills the entire group so no
  child processes are orphaned; partial stdout is still captured and re-raised
  inside `TimeoutExpired`.
- `stderr` is merged into `stdout` (`stderr=subprocess.STDOUT`).
- Env vars: `os.environ | self.config.env` — config env overrides the parent
  environment.

## Submission detection (`_check_finished`)

If the first output line is `COMPLETE_TASK_AND_SUBMIT_FINAL_OUTPUT` and
`returncode == 0`, raises `Submitted` whose message content is the remaining
lines — that text is the agent's final answer.

## Config

`LocalEnvironmentConfig`: `cwd` (working directory), `env` (extra environment
variables), `timeout` (seconds, default 30). Rendering templates also receives
`platform.uname()` and the environment via `get_template_vars()`.
