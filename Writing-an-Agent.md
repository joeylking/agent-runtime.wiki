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

A model agent is now `render` plus a provider adapter, and the whole of it fits on a screen:

```go
type agent struct{}

func (a *agent) Decide(ctx context.Context, in agentrt.StepInput) (agentrt.Decision, error) {
    msgs := render.Messages(in, render.Options{Opening: opening})
    resp, err := in.Model.Generate(ctx, agentrt.ModelRequest{
        System: system, Messages: msgs, Tools: in.Tools, MaxOutputTokens: 4096,
    })
    if err != nil {
        return agentrt.Decision{}, err
    }
    return render.Decide(resp), nil
}

func opening(in agentrt.StepInput) string {
    return "The counter starts at 0. " + in.Run.Goal
}
```

`render.Messages` turns the recorded steps into an assistant turn and a tool-result turn each, with synthesized tool-use ids, a recent-results window, and a content cap; `render.Decide` maps the response back to a decision. The model comes from a nested module — `ollama.New`, `openai.New`, `anthropic.New` — and is given to the driver as `ModelConfig.Model`, not to the agent. See [Rendering Model Context](Rendering-Model-Context) and [Provider Adapters](Provider-Adapters). `examples/live` is this code with four tools and a policy around it.

What is left to write is the opening message and the system prompt. Keep the system prompt constant and free of untrusted content. Untrusted content belongs in tool results, labelled as data, so that the model's requests are reproducible and recordable. Domain facts belong in the opening message, which is the one hook `render` requires.

Do not retry inside `Decide` when the model returns no tool call. `render.Decide` records such a reply as a deliberately invalid decision kind, the driver observes it as `invalid_decision`, the step counts against the consecutive-failure limit, and the next render nudges the model with what went wrong. That keeps the failure in the audit log and under the driver's limits instead of inside a loop only the agent can see.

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
