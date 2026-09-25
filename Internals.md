# Internals

## Files

| File | Contents |
|---|---|
| `agentrt.go` | every public type: run, step, decision, observation, tool, policy, approval, agent, reconciliation, event, limits |
| `driver.go` | `NewDriver`, `Start`, `StartWithID`, the loop, `Approve`, `Reject`, `Resume` |
| `store.go` | `OpenStore`, migrations, queries, and the transaction helper that writes state and events together |
| `model.go` | model types, the accounting caller, price table, retries, limits, token estimation |
| `policy.go` | `PolicyFunc`, `SideEffectPolicy`, `DefaultPolicy` |
| `schema.go` | JSON Schema compilation and validation |
| `hash.go` | canonical JSON and SHA-256 helpers for observations, approvals, and replay keys |
| `replay/` | scripted, recording, and replaying models |
| `scripted/` | the scripted agent |
| `providers/` | the dependency-free helpers every provider adapter shares, and the price table helpers |
| `render/` | recorded steps to model messages, and a response back to a decision |
| `trace/` | the aligned and JSON Lines event observers |
| `view/` | the run, step, and approval read models |
| `cmd/agentrt/` | the operator command |
| `examples/scripted/` | the runnable example with no model |
| `examples/live/` | the same tools against a local model, pausing for an operator |

Nested modules, each with its own `go.mod` so its dependencies stay out of the core: `providers/ollama`, `providers/openai`, `providers/anthropic`, and `mcp`. `./...` in the root module does not reach them; see [Provider Adapters](Provider-Adapters) for the workspace that does.

## The loop

`loop` runs until the run is terminal or paused. Each iteration: load the run; check step, failure, loop, and time limits; start a step and write `step.started`; call `Decide`; write the decision and `step.decided`; validate; evaluate policy and write `step.policy`; on allow, execute under the tool's timeout with panic recovery, write `step.tool_started` and `step.tool_finished`, and store the observation with its hash; on a terminal tool's success, finish the run `COMPLETED`; on require_approval, write the approval and pause; on abort, finish `FAILED`.

Every write goes through `Store.tx`, which opens a transaction, runs the mutation, appends the events, commits, and only then delivers the events to the observer. An observer never sees an event whose state did not commit.

## Identity

Run and step ids come from `Config.NewID`, defaulting to random ids; `StartWithID` lets a consumer supply a run id it has already recorded elsewhere. `Config.Now` supplies time. Both are overridable for tests.

## Resume paths

`Resume` dispatches on the run's state. `WAITING_FOR_APPROVAL` with an approved approval: re-evaluate policy, execute the recorded request, continue. `RUNNING` with a step in flight: mark interrupted, reconcile, act on the outcome. Terminal: refuse.

## Single connection

The store uses one SQLite connection in WAL mode. Queries must not be issued inside an open transaction on the same connection, or the process deadlocks. Load what you need before `tx`.

## Adding a public type

Only when a consumer demonstrates the need. The runtime stays small on purpose; an abstraction without a consumer is refused.
