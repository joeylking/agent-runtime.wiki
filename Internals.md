# Internals

## Files

The driver was one file until v0.3.0, when it was split into the files below as pure moves; what each file holds is what the loop does at that stage. Since v0.4.0 the sequence the loop runs is written once, over a `Session`, and both the `Driver` and a [`Gate`](The-Gate) run it: a `Driver` is a gate with an agent.

| File | Contents |
|---|---|
| `agentrt.go` | every public type: run, step, decision, observation, tool, policy, approval, agent, reconciliation, event, limits |
| `driver.go` | `Config`, `NewDriver`, `Start`, `StartWithID`, the per-driver claim on runs it is executing |
| `loop.go` | the `Driver`'s loop over a session, and the code it shares with the gate: starting a step with its limit checks, proposing a decision, validation, the one dispatch over policy outcomes (`apply`) shared with resume, and tool execution |
| `gate.go` | `GateConfig`, `Gate`, `Begin` and `Attach`, `Session`, `OpenStep`, `Verdict`, `ErrSessionClosed`, and `Session.Input`; see [The Gate](The-Gate) |
| `step.go` | starting, recording, and ending a step; `settle`, which ends a step and its run in one transaction; the late `step.tool_finished` after an operator's cancel |
| `approval.go` | the approval hash, the pause, `Approve`, `Reject`, `ApproveShown`, `RejectShown`, `Cancel`, expiry and `ErrApprovalExpired`, and `Operator`, the driverless decision path on a chosen clock |
| `resume.go` | `Resume`, and the `attach` a gate's `Attach` shares with it: the approved path, the interrupted path, reconciliation, and the `interrupted_side_effect` pause |
| `lease.go` | the run lease: `DefaultLeaseTTL`, the heartbeat, and release |
| `cache.go` | the step cache: the loop's kept steps and approvals, and the mirrors handed to the agent and the policy |
| `store.go` | `OpenStore`, `OpenExisting`, migrations, file-mode checks, queries, page reads, `Store.Lease`, `Store.ListEventsAfter`, and `Store.ApprovalReason`, the lease statements, and the transaction helper that writes state and events together |
| `store_mode_unix.go`, `store_mode_other.go` | whether the file-mode rules apply on this platform, and how to read a file's owner |
| `model.go` | model types, the accounting caller, reservations, retries and `Retry-After`, usage checks, the price table, token estimation |
| `policy.go` | `PolicyFunc`, `SideEffectPolicy`, `DefaultPolicy`, `NeedApproval`, `DecodePresentation` |
| `schema.go` | JSON Schema compilation, with no loader beyond the document and the standard metaschemas, and validation; `CompileTool`, `ToolSchema.Check`, and `CheckArgs`, the runtime's acceptance of a tool's arguments without a driver, which `NewDriver` and the loop go through too |
| `hash.go` | the canonical JSON encoder, written out and pinned to the stored hashes; content hashes; the boundary check on consumer JSON (`checkJSON`, `checkDepth`, and since v0.4.0 `checkNumbers`, which refuses a number past the bound); ids |
| `canonical.go` | `CanonicalJSON`, the exported form of that encoder, which refuses what the runtime refuses where consumer JSON enters |
| `replay/` | scripted, recording, and replaying models |
| `scripted/` | the scripted agent |
| `providers/` | the dependency-free helpers every provider adapter shares |
| `render/` | recorded steps to model messages, and a response back to a decision |
| `trace/` | the aligned and JSON Lines event observers, and `Sanitize` |
| `view/` | the run, step, and approval read models, full and paged |
| `cmd/agentrt/` | the operator command |
| `testkit/` | the interruption harness, which also runs over a caller's own loop on a gate, the policy conformance table, schema fuzzing, and the render equivalence check a consumer's tests use; see [Testing a Consumer](Testing-a-Consumer) |
| `export/` | the read-only follower of the events table, its cursors, and the JSON Lines sink; see [Exporting Events](Exporting-Events) |
| `approver/` | the interface an operator surface decides approvals through, and its store-backed implementation |
| `approver/webhook/` | the reference signed HTTP approval channel over `approver`, and its plain-text rendering; see [Approval Channels](Approval-Channels) |
| `api_test.go` | tests of the v0.3.1 core additions: `Store.Lease`, `Store.ListEventsAfter`, `ErrApprovalExpired`, `Operator`, `Store.ApprovalReason`, `CheckArgs` |
| `schema_internal_test.go` | the test that `CheckArgs` compiles a spec once and keeps its cache bounded, which reads the compile counter and so lives inside the package |
| `examples/scripted/` | the runnable example with no model |
| `examples/live/` | the same tools against a local model, pausing for an operator |
| `examples/mcp/` | the MCP filesystem server behind the policy |
| `examples/approver/` | a scripted run decided through the webhook as a chat bot would, then resumed; a plain core example with no `go.mod` of its own |

Nested modules, each with its own `go.mod` so its dependencies stay out of the core: `providers/ollama`, `providers/openai`, `providers/anthropic`, and `mcp`, plus `bench`, which has no dependencies at all, and `export/otel` with its `example/` program, which brings OpenTelemetry (see [Measuring Agents](Measuring-Agents) and [Exporting Events](Exporting-Events)), plus `proxy`, the MCP proxy `agentrt-proxy` with its fake payment server and its `example/` demonstration (see [MCP Proxy](MCP-Proxy)), plus the two model examples. `./...` in the root module does not reach them; see [Provider Adapters](Provider-Adapters#developing-inside-the-repository) for the workspace that does.

## The gate and the loop

The loop below is what a `Driver` does. A `Gate` runs the same steps with the caller standing where `Decide` does. `Gate.Begin` and `Driver.StartWithID` share one `begin`, `Gate.Attach` and `Driver.Resume` share one `attach`, and a session's `Step`, `Propose`, and `Execute` are the loop's start-a-step, validate-and-apply, and execute stages, called by the caller's code instead of by the loop. `TestGate_ExternalLoopMatchesTheDriver` is the test that keeps the two the same: rows, events, payloads, transaction boundaries, and clock readings.

## The loop

`loop` runs until the run leaves `RUNNING`. Each iteration:

1. read the run row, which model calls and an operator change; stop if it is no longer `RUNNING`, and stop with `ErrLeaseLost` if the lease is gone;
2. on the first iteration, or when the cache is stale, load the run's steps and approvals; refuse to continue from a row that would not decode;
3. check the step, failure, active-time, elapsed-time, and loop limits;
4. start a step: claim the next index on the run (compare-and-set on the step count, status, and lease owner) and write `step.started`;
5. call `Decide` with a fresh copy of the steps and approvals;
6. record the decision verbatim, with unusable JSON moved to the `Invalid` fields, and write `step.decided`;
7. validate; an invalid decision ends the step as `invalid_decision` and loops;
8. on `complete` or `fail`, settle the step and the run together;
9. evaluate the policy on a copy of the view and apply its outcome: on allow, check the lease is held and unexpired, mark the step executing, and write `step.policy` and `step.tool_started` in one transaction; execute under the tool's timeout with panic recovery; record the observation with its hash and `step.tool_finished`; a terminal tool's success or a tool abort settles the run; on deny, end the step; on abort, settle the run as `policy_abort`; on require_approval, write the approval and pause.

Every write goes through `Store.tx`, which opens an immediate transaction, runs the mutation, appends the events, commits, and only then delivers the events to the observer. An observer never sees an event whose state did not commit. A panic inside the mutation rolls the transaction back and propagates.

Every write the loop makes to a `RUNNING` run is guarded inside its transaction: the run must still be `RUNNING` and this driver must hold its lease, or the write fails with `ErrRunState` or `ErrRunLeased`, and the loop answers through `lost`, which returns the run as it now is if an operator cancelled it and `ErrLeaseLost` otherwise.

## The step cache

The loop loads its run's steps and approvals once, when `Start` or `Resume` enters it, and keeps them in a `runCache`. After each write commits, it decodes the columns that write bound, with the same code `ListSteps` and `ListApprovals` use, so what it keeps equals a fresh load. A write that fails applies nothing; a row that cannot be applied marks the cache stale and the next iteration reloads. Nothing is kept between loops.

The agent and the policy each get a `mirror` of the cache: bytes of their own, copied only for a step that changed since the last handout, and fresh structs over them at every handout. Neither can reach the driver's copy or the other's. [Performance](Performance#the-step-cache) has the measurements and the equivalence tests; `Driver.reload`, reachable only from tests, runs the old reread-every-step path for comparison.

## Clocks

Two clocks are read. `Config.Now` stamps what is recorded and judges approval expiry and the time limits, one reading per recorded state change, in an order pinned by `TestDriver_ClockReadingsAreStable`: a consumer with a deterministic clock keys its own records on that sequence. The wall clock stamps leases and nothing else, and is never `Now`. See [Testing](Testing#the-clock-reading-contract).

## Identity

Run and step ids come from `Config.NewID`, defaulting to random 128-bit hex ids; `StartWithID` lets a consumer supply a run id it has already recorded elsewhere. The lease owner is `Config.LeaseOwner` plus a random suffix per driver. `Config.Now` supplies time. All are overridable for tests.

## Resume paths

`Resume` dispatches on the run's state, after refusing a run this driver is already executing.

- **`WAITING_FOR_APPROVAL`**: take the awaiting step's latest approval; expire it if its `ApprovalTTL` or `GrantTTL` has passed; require it approved and its hash intact; check the recorded arguments against the tool's current schema; evaluate the policy while the run is still waiting; and apply the outcome through the same `apply` the loop uses, so the move to `RUNNING`, the lease, `step.policy`, and the tool start commit together.
- **`RUNNING`**: refuse with `ErrRunLeased` while another owner's lease is live; otherwise take the lease and mark the steps in flight interrupted in one transaction, then reconcile, or pause an interrupted side effect for an operator, or continue. See [Interruption and Reconciliation](Interruption-and-Reconciliation).
- **Terminal**: refuse with `ErrRunState`.

## Connections

The store uses one SQLite connection in WAL mode, plus, for a file-backed store opened for writing, a second connection used only by the lease heartbeat. The loop's seven hot statements are prepared on the main connection at open. Queries must not be issued inside an open transaction on the same connection, or the process deadlocks: load what you need before `tx`. A consumer transaction on `DB()` holds the main connection and stalls the loop, but not the heartbeat.

## Adding a public type

Only when a consumer demonstrates the need. The runtime stays small on purpose; an abstraction without a consumer is refused.
