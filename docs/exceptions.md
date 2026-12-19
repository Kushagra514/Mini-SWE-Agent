# Exception Hierarchy

All flow-control exceptions inherit from `InterruptAgentFlow`, which carries
`.messages`. `run()` catches it and appends those messages to the transcript.

    Exception
    └── InterruptAgentFlow
        ├── Submitted          task complete
        ├── LimitsExceeded     cost or step budget hit
        │   └── TimeExceeded   wall-clock limit
        ├── UserInterruption
        └── FormatError        bad model output; recoverable

- `FormatError`: error is fed back to the model and the loop continues.
- Any other `InterruptAgentFlow`: messages appended, loop ends on `role == "exit"`.
- Anything else: logged and re-raised.
