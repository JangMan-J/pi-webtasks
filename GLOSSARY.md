# pi-webtasks

Terms for Parallel web research runs and the session-local evidence store.

**Run**: One locally recorded request to Parallel, identified by its local reference (`run_…`).
_Not_: a Parallel run id (`trun_…`), which stays internal to the store.
_Avoid_: job, record, task (except a run of kind `task`).

**Recorded paid call**: A run recorded before its request is sent, sent once without retries, and settled once.
_Not_: a status read, result fetch, or event stream on an existing run.

**Settle**: Commit a run's terminal state together with its evidence and completion alert in one store transaction.
_Not_: binding a provider run id or moving between non-terminal states.

**Terminal state**: A committed final run state (`completed`, `failed`, or `cancelled`) that later events never overwrite.
_Not_: `uncertain` (reconciled) or `action_required` (alerted once and watched until terminal).

**Uncertain**: A run that may have reached Parallel without confirmation (for example, a timed-out submission); cleared once Parallel reports any status.
_Not_: `failed` (a definite rejection such as 4xx or a missing key).

**Progress timetable**: The per-run interval for progress alerts while a Task run executes, set by its processor (overridable via `WEBTASKS_PROGRESS_MS`).
_Not_: a deadline or completion percentage.

**Receipt**: The bounded text returned directly to the agent for a tool call (for example, a `web_search` result under 4200 chars listing sources and handles).
_Not_: an alert, which arrives later as a message.

**Evidence**: One stored item received from Parallel: a report, structured field, finding, source, or excerpt.

**Handle**: The local id (`ev_…`) of one evidence item read via `web_recall`.
_Not_: a reference (`run_…`), which names a run.
