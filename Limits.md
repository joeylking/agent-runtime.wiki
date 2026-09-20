# Limits

Limits are enforced by the driver, not by asking the model to be careful. Each ends the run `FAILED` with a specific reason and a `limit.exceeded` or `loop.detected` event that names it.

| Limit | Checked | Reason |
|---|---|---|
| `MaxSteps` | before each step | `limit_steps` |
| `MaxConsecutiveToolFailures` | before each step, on the streak of failure observations; a success resets it | `repeated_tool_failures` |
| `LoopThreshold` | before each step, on identical (tool, arguments, observation) in a row; a changed result is progress | `loop_detected` |
| `MaxModelCalls` | before each model dispatch, counting retries and ambiguous attempts | `limit_model_calls` |
| `MaxOutputTokensPerCall` | as the request cap | none; it bounds, not ends |
| `MaxTotalTokens` | before each model dispatch, on totals plus a conservative estimate | `limit_tokens` |
| `MaxEstimatedCost` | before each model dispatch, on totals plus an estimate, in micro-units | `limit_cost` |
| `MaxActiveTime` | before each step, on the sum of step durations; approval waits excluded | `limit_active_time` |
| `MaxElapsedTime` | before each step, as an absolute deadline from creation | `limit_elapsed_time` |
| `ApprovalTTL` | on approve or resume of a pending approval | `approval_expired` |

`DefaultLimits` sets 50 steps, three consecutive failures, and a loop threshold of three; the rest are off. `MaxSteps`, `MaxConsecutiveToolFailures`, and `LoopThreshold` must be positive.

## Why projections

Token and cost limits are checked before a call using an overestimate of what the call will use. A run therefore stops slightly before the limit rather than after crossing it. The estimate is deliberately generous; tune the limit, not the estimate.

## Why loop detection keys on the observation

Repeating a call is not a loop if the result changes: re-running validation after a fix is progress. The same call with the same result three times in a row is not, whatever the agent says about it.

## Why active and elapsed are separate

Active time measures the agent's work and is the right thing to cap for cost. Elapsed time measures the wall clock including days waiting for a human and is the right thing to cap for staleness. A consumer sets either or both.

## Where a consumer adds its own

Domain budgets, such as a number of validation cycles or a no-progress rule, belong in the policy as `abort` decisions, where they are visible in the log with a reason.
