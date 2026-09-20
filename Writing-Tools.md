# Writing Tools

A tool is the only way an agent acts. Its specification is what the policy reasons about, so the shape of a tool decides how much the policy can see.

```go
type Tool interface {
    Spec() ToolSpec
    Call(ctx context.Context, call ToolCall) (ToolResult, error)
}
```

## The specification

| Field | Rule |
|---|---|
| `Name` | unique within the driver |
| `Description` | for the model; keep it stable, it is part of every request |
| `InputSchema` | JSON Schema; use `additionalProperties: false` so unknown arguments are rejected |
| `SideEffect` | `read_only`, `local_mutation`, `remote_mutation`, or `destructive` |
| `Timeout` | required; the call is cancelled and the timeout becomes an observation |
| `Terminal` | success completes the run with the result |

`NewDriver` refuses a tool with a missing schema, a zero timeout, or an invalid side-effect class.

## Design rules

**Expose the thing policy needs to decide as an argument.** A `write_file` tool takes a path, so policy can match protected paths and compute the projected diff. A `run_command` tool takes a string, and policy can say nothing. Prefer many narrow tools to one wide one.

**Contain inside the tool as well.** Policy is the second line; the tool is the first. A file tool should refuse traversal, symlinks, and escapes itself, so that a policy bug does not become a breach.

**Put nothing run-specific in results.** Run ids, absolute paths, and timestamps in tool results make every model request unique, which breaks recording and replay and makes runs incomparable.

**Return errors for tool failures, not results describing failures.** An error becomes a `tool_error` observation, counts toward the consecutive-failure limit, and is visible to the policy as a failed step. A result that says "failed" inside its content is invisible to both.

**Use `ErrAbortRun` for conditions that make continuing pointless.** For example, a frozen artifact found invalid at publication. The run ends `FAILED` with reason `tool_abort` and the detail.

**Mark terminal tools.** A tool that finishes the task should be terminal so the agent cannot keep acting after success.

**Register conditionally rather than changing shapes.** If a tool is only sometimes available, add or omit it; do not change its description or schema between runs.

## Identity

`ToolCall` carries the run id and step id the driver assigned, so a tool can journal its own work against them. It is the only place a tool learns which run it serves.

## Panics and timeouts

A panic inside `Call` is recovered and becomes a `tool_error` observation. A timeout cancels the context and becomes a `tool_error`. Neither ends the run by itself; the consecutive-failure limit does if they repeat.
