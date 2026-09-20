# Writing an Agent

An agent implements one method:

```go
type Agent interface {
    Decide(ctx context.Context, in StepInput) (Decision, error)
}
```

## What it receives

`StepInput` holds the run, every prior step in order with its decision and observation, the approvals, the tool specifications, and a `ModelCaller` when the driver was configured with a model. That is the whole context. The agent keeps no state between calls, which means:

- a resumed run in a new process renders exactly what a continuous one would;
- the audit log and the agent's view are the same data;
- tests can construct any history and ask for the next decision.

## What it returns

A `Decision` of kind `tool_call` with a tool name and JSON arguments, `complete` with a result, or `fail` with a message. Put the model's stated rationale in `Reason`; it is recorded as data and never acted on.

Return an error only for infrastructure failures. A model that produced nothing usable is a `fail` decision, which the runtime records and counts as a step failure, not an error that ends the run immediately. Errors from the `ModelCaller` should be returned as they are: limit and unavailability errors are typed and the driver maps them to the right terminal reason.

## Model-driven agents

Render the steps into the provider's message shape: for each tool-call step an assistant tool-use block, then a user tool-result block with the observation and an error flag when it was a failure. Summarize older results and keep the recent ones in full if context is a concern. Send the fixed system prompt, the messages, and `in.Tools` through `in.Model.Generate`. Take the first tool use as the decision.

Keep the system prompt constant and free of untrusted content. Untrusted content belongs in tool results, labelled as data, so that the model's requests are reproducible and recordable.

If the provider returns text without a tool call, one nudge is reasonable; a second failure is a `fail` decision.

## Scripted agents

The `scripted` package provides an agent that returns a fixed list of decisions in order. Use it to test the runtime, tools, and policy deterministically:

```go
ag := &scripted.Agent{Decisions: []agentrt.Decision{
    scripted.ToolCall("read_file", `{"path":"main.go"}`, "look first"),
    scripted.ToolCall("write_file", `{"path":"main.go","content":"..."}`, "fix"),
    scripted.Complete(`{"done":true}`),
}}
```

Scripted agents leave `Model` nil in the driver configuration.

## Things the agent cannot do

Reach the policy, the store, or the observer. Change a tool's specification. Execute anything except through a tool call that passed validation and policy. See a tool result before the step that produced it completed.
