# Getting Started

## Requirements

Go 1.26 or later; CI runs every module on the current and previous release. The only dependencies are a pure-Go SQLite driver and a JSON Schema validator; no network access is needed after modules download, and nothing in the library calls a model unless you give it one.

## Run the example that needs nothing

```sh
git clone https://github.com/joeylking/agent-runtime.git
cd agent-runtime
go test -race ./...
go run ./examples/scripted
```

The example drives a scripted agent through three in-memory tools, including one malformed request the runtime rejects and one destructive request the policy denies, then prints the persisted event trace. There is no model and no network. Reading that trace is the fastest way to see what the runtime records.

## Run the example that stops for you

`examples/live` is the shortest complete consumer: the scripted example's tools plus a terminal one to finish on, an agent that is `render.Messages` and `render.Decide` around a model, a stderr trace, and a policy that sends the first change to the counter to an operator. It needs a local Ollama server and nothing else — no key, no account, no cost.

```sh
go run ./examples/live                              # pauses, and prints the two below
go run ./cmd/agentrt -db <path> approve <run>
go run ./examples/live -db <path> -resume <run>
```

It runs `ollama:qwen3:30b-a3b` by default; `-model openai:<id>` with `-base-url http://127.0.0.1:11434/v1` runs the same agent through the OpenAI-compatible adapter. The example is its own module, because it imports the provider adapters, so running it from a clone needs the workspace [Provider Adapters](Provider-Adapters) describes. Those three commands are the whole point of the project in one sequence: the run stops itself before a change, a human grants a specific request, and the consumer continues it. Nothing between the pause and the resume is the model's decision.

## Look at what happened

`cmd/agentrt` is the operator surface over any runs database, including the scripted example's:

```sh
go run ./cmd/agentrt -db runs.db runs          # every run, newest first
go run ./cmd/agentrt -db runs.db show <run>    # steps, and any approval waiting
go run ./cmd/agentrt -db runs.db events <run>  # the audit log; -json for JSON Lines
```

It reads `-db` or `AGENTRT_DB` and exits 0, 1, or 2. See [The Operator Command](Operator-Command).

## Minimal consumer

```go
import agentrt "github.com/joeylking/agent-runtime"

store, err := agentrt.OpenStore("runs.db")
driver, err := agentrt.NewDriver(agentrt.Config{
    Store:  store,
    Agent:  myAgent,                 // Decide(ctx, StepInput) (Decision, error)
    Policy: agentrt.DefaultPolicy(), // read and local allowed, remote needs approval, destructive denied
    Tools:  []agentrt.Tool{...},     // each with a JSON schema, side-effect class, and timeout
})
run, err := driver.Start(ctx, "describe the goal", agentrt.DefaultLimits())
```

`Start` blocks until the run ends or pauses. `run.Status` is then `COMPLETED`, `FAILED` with `run.Reason`, or `WAITING_FOR_APPROVAL`. A waiting run is continued with `Approve` or `Reject`, then `Resume`.

## Adding a model

```go
driver, err := agentrt.NewDriver(agentrt.Config{
    ...
    Model: &agentrt.ModelConfig{Model: myModel, Prices: prices},
})
```

The agent then receives a `ModelCaller` in its `StepInput`. It is the agent's only handle to the model and does the accounting, retries, and limit checks. The model itself comes from a nested module:

```sh
go get github.com/joeylking/agent-runtime/providers/ollama
```

```go
model, err := ollama.New(ollama.Config{Model: "qwen3:30b-a3b"})
prices := ollama.Free(model)
```

See [Models and Replay](Models-and-Replay), [Provider Adapters](Provider-Adapters), and [Rendering Model Context](Rendering-Model-Context) for the agent that goes with it. To put an MCP server's tools behind the same controls, see [MCP Tools](MCP-Tools).

## Adding recovery

If your tools have side effects that survive a crash, set `Reconcile` in the configuration. It runs before an interrupted run continues and tells the runtime whether to continue, complete, wait, or stop. See [Interruption and Reconciliation](Interruption-and-Reconciliation).

## Where to go next

[Concepts](Concepts) names every type you will meet. [Writing Tools](Writing-Tools) and [Writing a Policy](Writing-a-Policy) are where the safety of your agent is actually decided.
