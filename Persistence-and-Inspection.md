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

`GetRun`, `ListRuns`, `ListSteps`, `ListModelCalls`, `ListApprovals`, `GetApproval`, and `ListEvents` read the state. A consumer's inspection command is a thin renderer over these.

## Observing

`Config.Observer` receives every event after its transaction commits. Use it for live tracing; it is not a substitute for the log, which is durable and ordered by sequence.

## Event types

Run lifecycle: `run.created`, `run.started`, `run.finished`, `run.resumed`, `run.interrupted`. Steps: `step.started`, `step.decided`, `step.policy`, `step.tool_started`, `step.tool_finished`, `step.failed`, `step.interrupted`. Approvals: `approval.requested`, `approval.decided`. Limits: `limit.exceeded`, `loop.detected`. Models: `model.dispatched`, `model.completed`, `model.failed`.

## What the records are for

Answering, after the fact, what the agent asked for, what the policy said, what ran, what it produced, what it cost, and who approved what. The decision is recorded before validation, so an invalid request is in the log. The model's stated reason is recorded as data. Every model attempt, including retries and ambiguous ones, has a row.

## Trust

The database is trusted as the operator's filesystem is. Hashes on observations and approvals catch corruption and code paths that mutate a record after it was fixed, not a local user with write access.
