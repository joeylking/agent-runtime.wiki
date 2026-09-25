# agent-runtime

agent-runtime is a small Go library for running tool-using agents under deterministic control. A consumer supplies an agent, a set of tools, and a policy. The runtime supplies the loop and every control around it: schema validation of each request, a policy the agent cannot influence, durable hash-bound approvals, hard limits, an audit log written in the same transaction as the state, and recovery after interruption.

The model loop itself is not the point; any SDK provides one in fifty lines. This library exists for what the loop needs around it when the agent reads untrusted input and takes real actions. Its first consumer is [repo-steward](https://github.com/joeylking/repo-steward), which performs sandboxed dependency upgrades and supplies most of the requirements for the public API; the second is [casework](https://github.com/joeylking/casework). What both of them had to write twice is now in the repository: the provider adapters, the renderer that turns recorded steps into model messages, the trace and read models, and the operator command.

## Start where you are

| If you are... | Read |
|---|---|
| Evaluating whether to build on it | [Getting Started](Getting-Started), [Safety Properties](Safety-Properties), [Comparison with Frameworks](Comparison-with-Frameworks), [Status and Roadmap](Status-and-Roadmap), [Roadmap](Roadmap) |
| Building an agent on it | [Concepts](Concepts), [Writing an Agent](Writing-an-Agent), [Writing Tools](Writing-Tools), [Writing a Policy](Writing-a-Policy), [Models and Replay](Models-and-Replay), [Approvals and Resume](Approvals-and-Resume), [Interruption and Reconciliation](Interruption-and-Reconciliation), [Limits](Limits) |
| Connecting a model or an MCP server | [Provider Adapters](Provider-Adapters), [Rendering Model Context](Rendering-Model-Context), [MCP Tools](MCP-Tools) |
| Working on the runtime itself | [Internals](Internals), [Persistence and Inspection](Persistence-and-Inspection), [Testing](Testing) |
| Responsible for operating an agent built on it | [The Operator Command](Operator-Command), [Safety Properties](Safety-Properties), [Persistence and Inspection](Persistence-and-Inspection), [Limits](Limits) |
| Curious why it is built this way | [Design Decisions](Design-Decisions), [FAQ](FAQ), [Glossary](Glossary) |

## The loop in one picture

```
Start(goal, limits)
  loop until terminal or paused
    check limits (steps, failures, loops, time)
    agent.Decide(StepInput)             the agent sees the run, every prior step, approvals, tool specs, a model caller
    record the decision verbatim        even an invalid one is in the log
    validate args against the schema    invalid becomes an observation the agent sees next
    policy.Evaluate(request, view)      allow, deny, abort, or require_approval
    execute with timeout                a panic or timeout becomes an observation
    record the observation
    terminal tool succeeded             run COMPLETED with its result
```

## The modules

| Import path | What it is |
|---|---|
| `github.com/joeylking/agent-runtime` | the core: the loop, the store, approvals, limits, the model interface. Two dependencies, a JSON Schema validator and SQLite |
| `.../replay` | scripted, recording, and replaying models, so tests never call a provider |
| `.../scripted` | the scripted agent |
| `.../providers` | the dependency-free helpers a provider adapter shares: error classification, bounded body reads, price lookup, dollar parsing |
| `.../render` | recorded steps to model messages, and a model response back to a decision |
| `.../trace` | aligned and JSON Lines event observers |
| `.../view` | run, step, and approval read models for an operator surface |
| `.../cmd/agentrt` | the operator command over a runs database |
| `.../providers/ollama` | a local Ollama server. Nested module, standard library only |
| `.../providers/openai` | any OpenAI-compatible endpoint. Nested module, standard library only |
| `.../providers/anthropic` | the Claude Messages API through the official SDK. Nested module |
| `.../mcp` | an MCP server's tools as runtime tools. Nested module |

The packages inside the core module add no dependency beyond the two the core already has. Each nested module has its own `go.mod` and its own directory-prefixed tag, so a provider SDK never reaches the core and a consumer imports only what it uses. See [Provider Adapters](Provider-Adapters) and [MCP Tools](MCP-Tools).

## Where the source of truth lives

The repository's `docs/` folder holds the architecture, status, and decision documents that ship with the code. This wiki explains the same runtime at more length. Where they differ, the repository documents win.
