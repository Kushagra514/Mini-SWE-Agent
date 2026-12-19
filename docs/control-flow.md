# Control Flow

`run()` repeats `step()` until the last message has `role == "exit"`.

    step() = execute_actions(query())

- `query()`: check limits, call the model, add its message to the transcript.
- `execute_actions()`: run each action in the environment, add the outputs.

Every way of stopping (submit, limits, user interrupt) is an exception that
carries its exit message, so `run()` needs only one catch point.
