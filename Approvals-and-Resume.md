# Approvals and Resume

## Why approvals are durable

A pause for a human can last minutes or days, and the process that paused may not be the one that continues. So an approval is a row, not a callback: the runtime writes it, returns, and any later process with the same store can decide and resume it.

## What is stored

When the policy answers `require_approval`, the runtime writes an approval with the kind, capability, presentation, the exact tool request, and a SHA-256 over all of them. The run moves to `WAITING_FOR_APPROVAL` and the step to `awaiting_approval`. `Start` returns the waiting run.

## Deciding

```go
err := driver.Approve(ctx, runID, approvalID, "reviewer", "note")
err := driver.Reject(ctx, runID, approvalID, "reviewer", "note")
```

`Approve` recomputes the hash from the stored fields and refuses a row that does not match, so a modified approval cannot be granted. `Reject` cancels the run with reason `approval_rejected`. Neither continues the run.

A decided approval cannot be decided again. A run that was approved but never resumed, or that the operator no longer wants for any reason, is closed with `Cancel`, which ends any non-terminal run as `operator_cancelled`, fails the in-flight step with an observation naming the cancellation, and leaves approvals as they are. The caller must hold whatever lock keeps other processes off the run; the runtime does not lock. This came from the first real publication run, where a resume failed after approval and nothing could close the run.

An approval may carry an expiry from the run's `ApprovalTTL`. An expired approval cancels the run with `approval_expired` when it is next approved or resumed.

## Resuming

```go
run, err := driver.Resume(ctx, runID)
```

`Resume` evaluates the policy again on the recorded request with the current run view. Then:

- `allow`: the recorded request executes and the loop continues;
- `require_approval` with the same kind and capability as the granted approval: the recorded request executes and the loop continues;
- `require_approval` with a different kind or capability: a new approval is written and the run pauses again;
- `deny` or `abort`: as for any request.

Only the recorded request ever executes. The agent is not asked to decide again for that step, so it cannot swap the action after the human said yes.

## Time

Time spent waiting is excluded from the active-time limit and included in the elapsed-time limit. A resumed step's active clock starts from the resume.

## Presentation

The presentation JSON is for the human. It should contain exactly what a reviewer needs to decide and nothing that would differ between two runs of the same action, so that the hash is stable and reviewers see the same thing for the same request.
