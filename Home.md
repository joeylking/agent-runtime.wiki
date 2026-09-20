# agent-runtime

agent-runtime is a small Go library for running tool-using agents under deterministic control. A consumer supplies an agent, a set of tools, and a policy. The runtime supplies the loop and every control around it: schema validation of each request, a policy the agent cannot influence, durable hash-bound approvals, hard limits, an audit log written in the same transaction as the state, and recovery after interruption.

The model loop itself is not the point; any SDK provides one in fifty lines. This library exists for what the loop needs around it when the agent reads untrusted input and takes real actions. Its first consumer is [repo-steward](https://github.com/joeylking/repo-steward), which performs sandboxed dependency upgrades and supplies every requirement for the public API.

## Start where you are

| If you are... | Read |
|---|---|
| Evaluating whether to build on it | [Getting Started](Getting-Started), [Safety Properties](Safety-Properties), [Comparison with Frameworks](Comparison-with-Frameworks), [Status and Roadmap](Status-and-Roadmap) |
| Building an agent on it | [Concepts](Concepts), [Writing an Agent](Writing-an-Agent), [Writing Tools](Writing-Tools), [Writing a Policy](Writing-a-Policy), [Models and Replay](Models-and-Replay), [Approvals and Resume](Approvals-and-Resume), [Interruption and Reconciliation](Interruption-and-Reconciliation), [Limits](Limits) |
| Working on the runtime itself | [Internals](Internals), [Persistence and Inspection](Persistence-and-Inspection), [Testing](Testing) |
| Responsible for operating an agent built on it | [Safety Properties](Safety-Properties), [Persistence and Inspection](Persistence-and-Inspection), [Limits](Limits) |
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

## Where the source of truth lives

The repository's `docs/` folder holds the architecture, status, and decision documents that ship with the code. This wiki explains the same runtime at more length. Where they differ, the repository documents win.
