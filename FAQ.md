# FAQ

**Is this an agent framework?**
No. It is the loop and the controls around it. It has no prompts, memory, orchestration, or provider layer.

**Which model providers does it support?**
Any, through a two-method interface. Three adapters ship, each a nested module so its dependencies stay out of the core: Ollama, any OpenAI-compatible endpoint, and the Claude API through the official SDK. The runtime also ships scripted, recording, and replaying models. See [Provider Adapters](Provider-Adapters).

**Can the agent be a framework?**
Yes. Implement `Decide` by calling into it and return the chosen tool call as a decision.

**Why does the agent get all prior steps every time?**
So it is stateless, so a resumed run in another process sees exactly what a continuous one would, and so the audit log and the agent's view are the same data.

**Why is a denied request not the end of the run?**
Because the agent may correct it. The consecutive-failure limit ends the run if denials repeat, and the policy can answer `abort` when a request shows the run cannot succeed.

**What happens if a tool panics or hangs?**
A panic is recovered and a hang is cancelled at the tool's timeout. Both become failure observations.

**Can two processes run the same run?**
The runtime does not lock. A consumer that needs exclusivity takes an OS lock around the store; the first consumer does.

**What is an ambiguous model call?**
One that timed out or lost its connection after dispatch. The provider may have completed it, so it is counted and charged conservatively.

**I approved a run and no longer want it. Now what?**
An approval cannot be un-approved. Call `Cancel` on the run; it ends as `operator_cancelled` and the recorded request never executes.

**Why are approvals hashed?**
So that a modified approval row cannot be granted, and so that an approval for one request can never authorize a different one.

**Can it use MCP servers?**
Yes, through the `mcp` module, which exposes a server's tools as runtime tools. An operator classifies each one, the tool set is pinned by schema and description, and the server's own annotations are never a source of permission. See [MCP Tools](MCP-Tools).

**Does the runtime retry a tool after a crash?**
Never. It marks the step interrupted and asks the consumer's reconciliation what happened.

**Why SQLite?**
One file, transactions, no service to run, and the consumer can keep its own tables beside the runtime's.

**Is the API stable?**
It is pre-1.0 and changes when its consumer needs it to. Changes come with tests and status rows.

**How do I inspect a run?**
`cmd/agentrt`: `runs`, `show`, `events`, in aligned text or JSON. Under it, the `view` package's read models over the store's list methods, and `trace` for live events through an observer. See [The Operator Command](Operator-Command).
