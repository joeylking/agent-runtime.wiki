# Glossary

**Agent.** The thing that decides: one method, `Decide`, from a step input to a decision.

**Ambiguous attempt.** A model call whose outcome is unknown after dispatch; counted and charged conservatively.

**Approval.** A durable, hash-bound pause awaiting a human decision.

**Capability.** The JSON in an approval describing exactly what would be authorized.

**Decision.** The agent's output for a step: a tool call, completion, or failure.

**Driver.** The object that runs the loop and exposes start, approve, reject, and resume.

**Event.** One row of the append-only audit log.

**Interrupted.** A step found in flight by a process that did not start it.

**Limit.** A cap enforced by the driver with a named terminal reason.

**Loop detection.** Ending a run when the same tool call produces the same observation a set number of times in a row.

**ModelCaller.** The accounting wrapper that is the agent's only handle to a model.

**Observation.** What a step produced for the agent to consider next.

**Observer.** A function that receives every event after commit.

**Policy.** Code that answers allow, deny, abort, or require approval for each validated tool request.

**Presentation.** The JSON in an approval meant for the human reviewer.

**Reconciliation.** The consumer's structured answer about an interrupted step.

**Replay.** Serving recorded model responses keyed by a hash of the exact request.

**Run.** One execution toward a goal under limits.

**Side-effect class.** Read-only, local mutation, remote mutation, or destructive.

**Step.** One turn of the loop: decide, validate, police, execute, observe.

**Terminal tool.** A tool whose success completes the run with its result.

**Terminal reason.** Why a run ended: goal completed, a limit, an abort, a rejection, a conflict, or an error.

**Transient error.** A model error worth retrying.
