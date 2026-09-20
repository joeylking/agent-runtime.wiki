# Getting Started

## Requirements

Go 1.27 or later. The only dependencies are a pure-Go SQLite driver and a JSON Schema validator; no network access is needed after modules download, and nothing in the library calls a model unless you give it one.

## Run the example

```sh
git clone https://github.com/joeylking/agent-runtime.git
cd agent-runtime
go test -race ./...
go run ./examples/scripted
```

The example drives a scripted agent through three in-memory tools, including one malformed request the runtime rejects and one destructive request the policy denies, then prints the persisted event trace. Reading that trace is the fastest way to see what the runtime records.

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

The agent then receives a `ModelCaller` in its `StepInput`. It is the agent's only handle to the model and does the accounting, retries, and limit checks. See [Models and Replay](Models-and-Replay).

## Adding recovery

If your tools have side effects that survive a crash, set `Reconcile` in the configuration. It runs before an interrupted run continues and tells the runtime whether to continue, complete, wait, or stop. See [Interruption and Reconciliation](Interruption-and-Reconciliation).

## Where to go next

[Concepts](Concepts) names every type you will meet. [Writing Tools](Writing-Tools) and [Writing a Policy](Writing-a-Policy) are where the safety of your agent is actually decided.
