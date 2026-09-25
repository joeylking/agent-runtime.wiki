# Testing

```sh
go test -race ./...
```

Everything runs in memory or against a temporary SQLite file, with no network and no model. The suite is organized by concern:

| File | Covers |
|---|---|
| `driver_test.go` | the loop, verbatim decisions, schema validation, policy outcomes, terminal tools, `ErrAbortRun`, timeouts, panics, step and failure limits, loop detection, persistence and reopen |
| `approval_test.go` | hash-bound approvals, approve then resume, reject, tampering refused, re-pausing when policy changes its answer, expiry |
| `interrupted_test.go` | interrupted steps, reconciliation outcomes, side effects never re-executed |
| `model_test.go` | accounting rows, usage and cost, call limits before dispatch, projected token and cost limits, transient retries, exhaustion, ambiguous attempts, record and replay |
| `limits_test.go` | active time excludes approval waits, elapsed time includes them, both end runs |
| `policy_test.go` | the `require_approval` constructor and the typed presentation decoder |

The packages above the nested modules — `providers`, `render`, `trace`, `view`, `cmd/agentrt` — are covered by their own tests in the same run. The nested modules are not: `./...` does not cross a `go.mod`, so they need a workspace, and each local provider adapter has one round trip behind the `live` build tag that is skipped in CI. [Provider Adapters](Provider-Adapters) has the commands.

## Patterns

**Scripted agent, in-memory tools.** Most tests build a driver with a `scripted.Agent` and tools that close over a counter or a slice, then assert on the run and the store.

**Events as assertions.** Tests read the event log and check that the expected sequence was written, which also verifies that events and state are committed together.

**Fault injection lives in consumers.** The runtime has no fault points; consumers inject at their journaled writes and drive `Resume`.

## What a change should come with

A control gets a named test, and `docs/status.md` points at it. A change to what is recorded gets a test that reads it back after close and reopen. A new limit gets a test that crosses it and checks the reason.
