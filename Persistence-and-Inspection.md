# Persistence and Inspection

## The tables

| Table | Rows |
|---|---|
| `runs` | id, goal, status, reason, result, limits, totals for steps, model calls, tokens, cost, active time, timestamps |
| `steps` | id, run, index, status, decision, policy decision, observation with content hash, timestamps |
| `model_calls` | id, run, step, attempt, status, request hash, usage, latency, cost, error |
| `approvals` | id, run, step, kind, capability, presentation, request, hash, status, decided by, note, expiry |
| `events` | sequence, run, step, time, type, payload |
| `schema_migrations` | applied versions |

Tables are the state. Events are the explanation. Nothing is reconstructed by replaying events.

## Consumers' tables

A consumer may keep its own tables in the same file under its own migrations, and may write them in the same transaction as the runtime's when it has a reason to. `Store.DB()` exposes the connection for that purpose.

## Reading

`GetRun`, `ListRuns`, `ListSteps`, `ListModelCalls`, `ListApprovals`, `GetApproval`, and `ListEvents` read the state.

The `view` package is the read model above them, so a consumer's inspection command does not have to invent one: `RunSummary` and `StepSummary` are a run and a step as an operator needs to see them, `Runs`, `Summary`, and `Steps` build them, and `PendingApproval` implements the rule for choosing the approval an operator means — a named one must be pending, and without a name the run must have exactly one, with the error naming the candidates when it does not. The model totals come from the run row, so a summary costs no extra query.

`cmd/agentrt` is a thin renderer over `view` and is what the runtime ships instead of a UI: `runs`, `show`, `events`, `approve`, `reject`, and `cancel`, in aligned text or `-json`, against `-db` or `AGENTRT_DB`. It has no `resume`, because resuming continues the loop and that needs the consumer's agent, tools, and policy. See [The Operator Command](Operator-Command).

## Observing

`Config.Observer` receives every event after its transaction commits. Use it for live tracing; it is not a substitute for the log, which is durable and ordered by sequence.

The `trace` package has the two observers worth having: `trace.Writer(w)` prints one aligned line per event, and `trace.JSONL(w)` writes one JSON object per event with HTML escaping off, for a collector. Both are safe for concurrent events, because the runtime delivers them from whichever goroutine committed them. `events` replays a stored log through the same two, so what an operator reads afterwards is what they watched.

## Event types

Run lifecycle: `run.created`, `run.started`, `run.finished`, `run.resumed`, `run.interrupted`. Steps: `step.started`, `step.decided`, `step.policy`, `step.tool_started`, `step.tool_finished`, `step.failed`, `step.interrupted`. Approvals: `approval.requested`, `approval.decided`. Limits: `limit.exceeded`, `loop.detected`. Models: `model.dispatched`, `model.completed`, `model.failed`.

## What the records are for

Answering, after the fact, what the agent asked for, what the policy said, what ran, what it produced, what it cost, and who approved what. The decision is recorded before validation, so an invalid request is in the log. The model's stated reason is recorded as data. Every model attempt, including retries and ambiguous ones, has a row.

## Trust

The database is trusted as the operator's filesystem is. Hashes on observations and approvals catch corruption and code paths that mutate a record after it was fixed, not a local user with write access.
