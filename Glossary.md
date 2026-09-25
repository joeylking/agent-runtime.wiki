# Glossary

**Agent.** The thing that decides: one method, `Decide`, from a step input to a decision.

**Ambiguous attempt.** A model call whose outcome is unknown after dispatch; counted and charged conservatively.

**Approval.** A durable, hash-bound pause awaiting a human decision.

**Capability.** The JSON in an approval describing exactly what would be authorized.

**Decision.** The agent's output for a step: a tool call, completion, or failure.

**Driver.** The object that runs the loop and exposes start, approve, reject, and resume.

**Event.** One row of the append-only audit log.

**Hint mismatch.** An MCP server annotation that contradicts the operator's classification of a tool. It refuses the tool unless the rule allows the mismatch, and the load report records the override. Annotations can only contradict a classification, never relax it.

**Interrupted.** A step found in flight by a process that did not start it.

**Limit.** A cap enforced by the driver with a named terminal reason.

**Loop detection.** Ending a run when the same tool call produces the same observation a set number of times in a row.

**Manifest.** What an MCP server presented when an operator pinned it: each tool's name, description, and canonical input schema, with a hash of the schema and of the description.

**ModelCaller.** The accounting wrapper that is the agent's only handle to a model.

**Observation.** What a step produced for the agent to consider next.

**Observer.** A function that receives every event after commit.

**Pin.** Recording an MCP server's tool set in a manifest the operator reviews and stores, so that a later change to a schema or a description refuses that tool rather than reaching the model.

**Policy.** Code that answers allow, deny, abort, or require approval for each validated tool request.

**Presentation.** The JSON in an approval meant for the human reviewer.

**Provider name.** What an adapter's `Name()` reports, `<provider>:<model>`. It keys the price table and the recording directory, and `Config.Name` overrides it for a consumer whose recordings already use another name.

**Pseudo decision kinds.** `truncated` and `no_tool_call`: the kinds a model agent records when the model asked for nothing executable. They are deliberately not valid decisions, so the driver records an `invalid_decision` observation, the step counts against the failure limit, and the next render nudges the model.

**Reconciliation.** The consumer's structured answer about an interrupted step.

**Replay.** Serving recorded model responses keyed by a hash of the exact request.

**Rule.** An operator's classification of one MCP server tool: its side-effect class, a call timeout, and optionally a description override, denied or fixed parameters, a rename, or permission to register despite a hint mismatch.

**Run.** One execution toward a goal under limits.

**Side-effect class.** Read-only, local mutation, remote mutation, or destructive.

**Step.** One turn of the loop: decide, validate, police, execute, observe.

**Terminal tool.** A tool whose success completes the run with its result.

**Terminal reason.** Why a run ended: goal completed, a limit, an abort, a rejection, a conflict, or an error.

**Transient error.** A model error worth retrying.
