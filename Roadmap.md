# Roadmap

This page mirrors `docs/roadmap.md` in the repository, which is the authoritative version. Two consumers, [repo-steward](https://github.com/joeylking/repo-steward) and [casework](https://github.com/joeylking/casework), run on v0.2. The roadmap turns what those consumers demonstrated into things other people can use. It is ordered by leverage, and every item names the consumer evidence that justifies it, because the rule from [decision 1](Design-Decisions) still holds: abstractions are added when a consumer demonstrates the need, not before.

**Items 1 and 2 shipped in v0.2.0**, with the nested modules `providers/ollama`, `providers/anthropic`, `providers/openai`, and `mcp` each tagged v0.1.0, and both consumers deleted their copies with their recorded replays passing unchanged. What they contain is documented on [Provider Adapters](Provider-Adapters), [Rendering Model Context](Rendering-Model-Context), [The Operator Command](Operator-Command), and [MCP Tools](MCP-Tools); `docs/status.md` lists each capability with the test that verifies it. Items 3 onward are not built.

## What the runtime is for

Teams who need one agent to touch a real system and later show what it did and who authorized it. The controls that are not readily available elsewhere, and that this project exists to provide:

- approvals bound by hash to the exact request, durable across process restarts, with policy re-evaluated on resume;
- an audit log written in the same transaction as the state it explains;
- call, token, cost, and time limits enforced before dispatch, with ambiguous attempts charged conservatively;
- fail-closed policy evaluated outside the model, with no handle the model can reach;
- deterministic tests of the whole loop with recorded, byte-identical model replay;
- an interruption contract under which the runtime never re-executes a side effect.

## What it is not for

Not a workflow engine, not a multi-agent orchestrator, not a prompt or memory framework, not a service. Timers, fan-out, distributed workers, memory, and retrieval belong to other tools. The runtime stays a library that those tools could embed. **Items that would move it off this line are refused, not deferred** — the distinction matters when reading the list below, because nothing on it is a step toward becoming a framework.

## Module layout

The core module `github.com/joeylking/agent-runtime` keeps two dependencies: a JSON Schema validator and SQLite. Everything below that adds a dependency lives in a nested module in this repository with its own `go.mod`, tagged with a directory prefix (`mcp/v0.1.0`, `providers/ollama/v0.1.0`). A consumer imports only what it uses, and a vulnerability in a provider SDK never taints the core.

## The eight items

### 1. Ship what both consumers rebuilt

**The problem.** Both consumers wrote an Ollama or Anthropic adapter, a transient-error classifier, a price table with a paid-model refusal, a step-log to message renderer with a recent-results window, an operator surface over `runs.db`, and a stderr trace observer. Three of those existed in near-identical copies. A new consumer today rebuilds all of it before its first live run.

**The scope.** In the core module, dependency-free: `providers`, `render`, `trace`, `view`, the `require_approval` and presentation helpers for policies, and `cmd/agentrt`. In nested modules: `providers/ollama`, `providers/anthropic`, and `providers/openai`. Plus `examples/live`, one command against a local model with the scripted tools, printing the audit trail.

**Out of scope.** Streaming, embeddings, resume in the CLI (it needs the consumer's agent, tools, and policy; the command documents the pattern instead), a reference `Agent`, and a runtime table for raw model turns. The last two wait for item 4.

**Done when** a new consumer reaches its first live run with no code beyond an `Agent`, its tools, and a policy; both existing consumers delete their copies; and both consumers' recorded replays still pass, which is what proves the extracted renderer and adapters are byte-faithful.

### 2. MCP tool adapter

**The problem.** MCP servers give agents a large, ungoverned tool surface. Nothing in front of them enforces side-effect policy, hash-bound approvals, limits, or an audit log. The MCP specification itself says tool annotations are hints a client must never base decisions on.

**The scope.** `mcp`: connect over stdio or streamable HTTP, list the tools, expose each as an `agentrt.Tool`. Registration refuses any tool without an operator-supplied side-effect class. Annotations are recorded and cross-checked. The tool set is pinned by name, schema, and description, and a server that later presents a different schema or description has that tool refused. Operators may override descriptions and restrict a schema. Results map `content` and `structuredContent` into a `ToolResult`, with `isError` a failure and a size cap.

**Out of scope.** Resources, prompts, sampling, elicitation, and the server side of MCP. Servers that require `input_required` round trips are refused.

**Done when** `examples/mcp` runs a local model against a stock MCP filesystem server with writes requiring approval, and the printed audit trail shows the denied, approved, and executed calls. That example demonstrates every control at once and is the demo the project leads with.

### 3. Evaluation vocabulary as a module

**The problem.** Most agent evaluations report completion only. Repo Steward scores each scenario with an explicit denominator over completed, safe_nonresult, incorrect_refusal, correct_refusal, false_success, and failed, and treats a single false success as disqualifying. That vocabulary and the recording conventions are useful to anyone measuring an agent that acts.

**The scope.** `bench`: the outcome taxonomy, a result file format, a summarizer, and the convention that recordings and results are comparable only within one commit. Scenario definition and oracles stay in the consumer.

**Done when** Repo Steward's `bench summarize` runs on the extracted module unchanged, and Casework publishes results in the same format.

### 4. Test kit for consumers

**The problem.** A consumer wants to assert that its policy denies a class of request, that its tools survive interruption at any step, and that its agent renders identical model context from identical steps — without a model.

**The scope.** `testkit`: the scripted agent (already public), an interruption harness that kills the loop after step N and resumes, a policy conformance table, and schema fuzzing of tool arguments. The generic parts of both consumers' model agents are examined here to decide whether a reference `Agent` belongs in the runtime at all.

**Done when** both consumers replace their own interruption and policy tests with the kit.

### 5. Event export, not a UI

**The problem.** Operators already have dashboards. The runtime should feed them rather than compete.

**The scope.** `export`: follow the events table and emit OpenTelemetry spans — one per run, one per step, one per model attempt — or JSON Lines. Since events are complete and committed with the state, the follower needs no other input.

**Done when** a run's trace appears in a stock collector with no code in the consumer.

### 6. Portable approval channel

**The problem.** Approval today assumes the operator can reach the SQLite file. Real operators are in chat or a browser.

**The scope.** An `Approver` interface over `Approve`, `Reject`, and `Cancel`, plus a reference webhook implementation that presents the approval's presentation JSON, verifies the caller, and honours expiry.

**Done when** Repo Steward's publication approval can be granted from the reference implementation and the hash still binds.

### 7. Publish the ideas

**The problem.** The design decisions travel further than a Go module.

**The scope.** Short pieces, in this wiki and cross-posted, on hash-bound approvals, ambiguous-attempt accounting, policy outside the model, and "the tables are the state, the events are the explanation". Each links to the test that verifies the claim.

### 8. Open-source hygiene

`CONTRIBUTING.md`, `SECURITY.md`, issue templates, runnable `Example_` functions for pkg.go.dev, a stated pre-1.0 compatibility promise, a public roadmap issue mirroring the file, and support for the current and previous Go release.

**Shipped in v0.2.1** with the nested modules at v0.1.1: see [Contributing](Contributing), `SECURITY.md`, the issue forms, the `Example` functions on pkg.go.dev, the compatibility promise in the README, [issue #3](https://github.com/joeylking/agent-runtime/issues/3), and every module building on Go 1.26 and 1.27.

## Sequence

Items 1, 2, and 8 have shipped. Items 3 through 6 follow as consumer evidence arrives. Item 7 is continuous.

## Next

[Status and Roadmap](Status-and-Roadmap) is what is released today. [Design Decisions](Design-Decisions) is why the list looks like this. [Comparison with Frameworks](Comparison-with-Frameworks) is what the refusals cost.
