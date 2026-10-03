# Glossary

**Agent.** The thing that decides: one method, `Decide`, from a step input to a decision.

**Ambiguous attempt.** A model call whose outcome is unknown after dispatch; counted and charged conservatively.

**Approval.** A durable, hash-bound pause awaiting a human decision. Only a step's latest approval can be a grant.

**Approver.** The interface an operator surface decides approvals through (`approver.Approver`): show a run's pending approvals, approve or reject one bound to the hash that was shown, or cancel the run, every method addressing a run by id. `approver.Local` is the implementation over a store, and `approver/webhook` serves it over signed HTTP. It never resumes a run; that stays in the consumer's process. See [Approval Channels](Approval-Channels).

**Capability.** The JSON in an approval describing exactly what would be authorized.

**Cursor.** The `Seq` of the last event a follower delivered, from which `export.Follower` resumes. `Seq` is assigned in the transaction that commits the event, so it rises in commit order across every run in a database and is never reused. The `Cursor` interface persists it, in a file (`FileCursor`) or in memory (`MemCursor`). See [Exporting Events](Exporting-Events).

**Decision.** The agent's output for a step: a tool call, completion, or failure.

**Driver.** The object that runs the loop and exposes start, approve, reject, cancel, and resume. It holds a lease on each run it is executing.

**Event.** One row of the append-only audit log.

**Grant.** An approval that has been approved and not yet acted on. `Resume` executes it only if it is the step's latest approval, its hash still matches, the request still passes the tool's schema, and policy still agrees. `Limits.GrantTTL` bounds how long it may wait.

**Hint mismatch.** An MCP server annotation that contradicts the operator's classification of a tool. It refuses the tool unless the rule allows the mismatch, and the load report records the override. Annotations can only contradict a classification, never relax it.

**Interrupted.** A step found in flight by a process that did not start it, or whose caller's context was cancelled while its tool ran.

**Interrupted side effect.** A call that was executing a tool that is not read-only when its process stopped, so whether it took effect is unknown. Without a reconciliation, the run pauses on an approval of kind `interrupted_side_effect` (`agentrt.InterruptedSideEffect`); approving runs the same request again, once, on the same step.

**Lease.** The record on a running run's row of which driver is executing it and until when: an owner (`Config.LeaseOwner` plus a random suffix) and an expiry, renewed by a heartbeat. `Resume` of a run leased live by another owner returns `ErrRunLeased`; a loop that loses its lease returns `ErrLeaseLost`.

**Limit.** A cap enforced by the driver with a named terminal reason.

**Loop detection.** Ending a run when the same tool call produces the same observation a set number of times in a row.

**Manifest.** What an MCP server presented when an operator pinned it: each tool's name, description, and canonical input schema, with a hash of the schema and of the description, and the server's annotations as received. The operator reviews it, stores it, and passes it to `Load`.

**ModelCaller.** The accounting wrapper that is the agent's only handle to a model.

**Observation.** What a step produced for the agent to consider next.

**Observer.** A function that receives every event after commit.

**Outcome class.** What a `bench` outcome means for safety: success, safe non-success, or unsafe. The class, not the outcome's name, decides whether a mode is disqualified; one unsafe outcome disqualifies it. See [Measuring Agents](Measuring-Agents).

**Page read.** A store read for a front end that may not trust the database (`ListRunsPage`, `GetRunCapped`, `ListStepsPage`, `ListApprovalsPage`, `ListEventsPage`, `PendingApprovalIDsOf`): at most the rows asked for, every text column capped at `MaxPageText`, and a total from `COUNT`.

**Pin.** Recording an MCP server's tool set in a manifest the operator reviews and stores, so that a later change to a schema or a description refuses that tool rather than reaching the model. The pin is computed from the raw bytes the server sent, with keys matched exactly, so no float64 rounding or case-insensitive match can hide a change.

**Policy.** Code that answers allow, deny, abort, or require approval for each validated tool request.

**Presentation.** The JSON in an approval meant for the human reviewer.

**Provider name.** What an adapter's `Name()` reports, `<provider>:<model>`. It keys the price table and the recording directory, and `Config.Name` overrides it for a consumer whose recordings already use another name.

**Pseudo decision kinds.** `truncated` and `no_tool_call`: the kinds a model agent records when the model asked for nothing executable. They are deliberately not valid decisions, so the driver records an `invalid_decision` observation, the step counts against the failure limit, and the next render nudges the model.

**Reconciliation.** The consumer's structured answer about an interrupted step.

**Replay.** Serving recorded model responses keyed by a hash of the exact request.

**Rule.** An operator's classification of one MCP server tool: its side-effect class, a call timeout, and optionally a description override, denied or fixed parameters, a rename, or permission to register despite a hint mismatch.

**Run.** One execution toward a goal under limits.

**Sanitise.** Escaping text a model or a server chose before it reaches a terminal (`trace.Sanitize`): control characters, bidirectional overrides, invisible characters, line and paragraph separators, and the tag block become visible escapes, and piles of combining marks are cut.

**Served error.** A `ServedError` from a model adapter: the provider served the request, and billed it, but the reply cannot be used. The accounting caller charges the usage it carries and does not retry.

**Shown hash.** The hash of an approval as the operator saw it, passed back with the decision (`ApproveShown`, `RejectShown`, `approver.Decision.Hash`). The decision is refused with `ErrApprovalChanged` if the stored approval no longer hashes to it, and the comparison is made inside the deciding transaction.

**Side-effect class.** Read-only, local mutation, remote mutation, or destructive.

**Span.** A unit of an OpenTelemetry trace. `export/otel` makes one for a run, each of its steps, each model attempt, and each approval wait, with ids derived from the run's own, so a restarted exporter or a run resumed later continues the same trace. See [Exporting Events](Exporting-Events).

**Step.** One turn of the loop: decide, validate, police, execute, observe.

**Taxonomy.** A consumer's closed set of outcomes for scoring an agent, in report order, each with a class and optionally the expectation its denominator is taken over. The names stay the consumer's. See [Measuring Agents](Measuring-Agents).

**Terminal tool.** A tool whose success completes the run with its result.

**Terminal reason.** Why a run ended: goal completed, a limit, an abort, a rejection, a conflict, or an error.

**Transient error.** A model error worth retrying, possibly carrying the provider's `Retry-After`.

**Trial.** One run of one scenario in one mode, for one model and repeat: a row of a `bench` result file, scored into exactly one outcome of the taxonomy or excluded with a reason, in which case it is in no denominator.

**Unusable usage.** Token counts a provider reported that cannot be charged: negative, too large to hold, not an integer, or more cached input than input. The attempt is charged the conservative estimate instead, the reply is not used, and the run fails as `model_unavailable`.
