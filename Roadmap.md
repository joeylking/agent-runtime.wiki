# Roadmap

This page mirrors `docs/roadmap.md` in the repository, which is the authoritative version. agent-runtime is a library for running one tool-using agent under deterministic control, and two consumers, [repo-steward](https://github.com/joeylking/repo-steward) and [casework](https://github.com/joeylking/casework), run on it. The roadmap turns what those consumers demonstrated into things other people can use. It is ordered by leverage, and every item names the consumer evidence that justifies it, because the rule from [decision 1](Design-Decisions) still holds: abstractions are added when a consumer demonstrates the need, not before.

**Items 1 and 2 shipped in v0.2.0**, with the nested modules `providers/ollama`, `providers/anthropic`, `providers/openai`, and `mcp` each tagged v0.1.0, and both consumers deleted their copies with their recorded replays passing unchanged. **Item 8 shipped in v0.2.1**, with the nested modules at v0.1.1. v0.3.0, with the nested modules at v0.2.0, moved no item: it was an audit and a security review of what had shipped; see [Status and Roadmap](Status-and-Roadmap). **Items 3 to 6 shipped together in v0.3.1**, with `bench/v0.1.0` and `export/otel/v0.1.0` as new nested modules and the other four nested modules unchanged at v0.2.0. Item 5 meets its done-when. Items 3, 4, and 6 meet theirs in everything but adoption: both consumers still have to switch. Item 7 is continuous.

## What the runtime is for

Teams who need one agent to touch a real system and later show what it did and who authorized it. The controls that are not readily available elsewhere, and that this project exists to provide:

- approvals bound by hash to the exact request, durable across process restarts, with policy re-evaluated on resume;
- an audit log written in the same transaction as the state it explains;
- call, token, cost, and time limits enforced before dispatch, with ambiguous attempts charged conservatively;
- fail-closed policy evaluated outside the model, with no handle the model can reach;
- deterministic tests of the whole loop with recorded, byte-identical model replay;
- an interruption contract under which the runtime never re-executes a side effect.

## What it is not for

Not a workflow engine, not a multi-agent orchestrator, not a prompt or memory framework, not a service. Timers, fan-out, distributed workers, memory, and retrieval belong to other tools. The runtime stays a library that those tools could embed. **Items that would move it off this line are refused, not deferred**; the distinction matters when reading the list below, because nothing on it is a step toward becoming a framework.

## Module layout

The project is pre-1.0, and this is the whole compatibility promise. Within a minor version of the core, the exported API is additive only. A minor bump may change or remove exported API, and the release notes say which symbols and what to do instead. The nested modules version independently, with their own directory-prefixed tags, and each names the core version it requires in its `go.mod`. The SQLite schema only migrates forward: a newer core opens a database written by an older one and applies what is missing, and there are no down migrations. The replay key is the model name and the canonical JSON of the request (`replay.Key`), and its shape has not changed. (The README states the one qualification: a recording made through `render` stops matching when a release changes what `render` produces for a step in it, and the release notes say when; v0.3.0 did so in the cases listed on [Upgrading to v0.3](Upgrading-to-v0.3#what-does-not-change).)

The core module `github.com/joeylking/agent-runtime` keeps two dependencies: a JSON Schema validator and SQLite. Everything below that adds a dependency lives in a nested module in this repository with its own `go.mod`, tagged with a directory prefix (`mcp/v0.2.0`, `providers/ollama/v0.2.0`, `bench/v0.1.0`, `export/otel/v0.1.0`). A consumer imports only what it uses, and a vulnerability in a provider SDK never taints the core.

## The eight items

### 1. Ship what both consumers rebuilt

**The problem.** Both consumers wrote an Ollama or Anthropic adapter, a transient-error classifier, a price table with a paid-model refusal, a step-log to message renderer with a recent-results window, an operator surface over `runs.db` (list, show, approve, reject, cancel), and a stderr trace observer. Three of those existed in near-identical copies. A new consumer rebuilt all of it before its first live run.

**The scope.**

- In the core module, dependency-free: `providers` helpers (transport classification, price lookup that refuses an unpriced paid model, dollar parsing, bounded body reads); `render` (steps to messages with synthesized tool-use ids, a recent-results window, a content cap, and hooks for the opening message and observation text); `trace` (stderr and JSON Lines observers); `view` (run, step, and approval summaries, and the pending-approval selection rule); `NeedApproval` and `DecodePresentation` helpers for policies; `cmd/agentrt` with `runs`, `show`, `events`, `approve`, `reject`, `cancel`.
- Nested modules: `providers/ollama`, `providers/anthropic` (official SDK, raw assistant turn round trip so signed thinking blocks survive, opt-in strict schema subset), `providers/openai` (OpenAI-compatible chat completions, which covers most local servers).
- `examples/live`: one command against a local model with the scripted tools, printing the audit trail.

**Out of scope.** Streaming, embeddings, resume (it needs the consumer's agent, tools, and policy; the CLI documents the pattern), a reference `Agent`, and a runtime table for raw model turns. The last two wait for item 4.

**Done when** a new consumer reaches its first live run with no code beyond an `Agent`, its tools, and a policy; both existing consumers delete their copies; and both consumers' recorded replays still pass, which proves the extracted renderer and adapters are byte-faithful.

**Shipped in v0.2.0.** See [Provider Adapters](Provider-Adapters), [Rendering Model Context](Rendering-Model-Context), and [The Operator Command](Operator-Command).

### 2. MCP tool adapter

**The problem.** MCP servers give agents a large, ungoverned tool surface. Nothing in front of them enforces side-effect policy, hash-bound approvals, limits, or an audit log. The MCP specification itself says tool annotations are hints that clients must never base decisions on.

**The scope.** `mcp`: connect to an MCP server over stdio or streamable HTTP, list its tools, and expose each as an `agentrt.Tool`.

- Registration refuses any tool without an operator-supplied side-effect class. Server annotations are recorded and cross-checked: an operator class more permissive than the server's own hint fails registration unless explicitly overridden.
- The tool set is pinned: name, input schema, and description are hashed into a manifest at registration. A server that later presents a different schema or description for a pinned tool has that tool refused, because descriptions are model input and a changed description is an injection vector.
- Operators may override descriptions and restrict a tool's schema (deny a parameter, fix its value).
- Results map `content` and `structuredContent` into `ToolResult`, with `isError` becoming an observation failure, and a size cap.

**Out of scope.** Resources, prompts, sampling, elicitation, and the server side of MCP. A server that asks for more input during a call has that call refused.

**Done when** `examples/mcp` runs a local model against a stock MCP filesystem server with writes requiring approval; the load report shows the unclassified tools refused, and the audit trail shows the allowed, approved, and executed calls. This example demonstrates every control at once and is the demo the project leads with.

**Shipped in v0.2.0.** See [MCP Tools](MCP-Tools).

### 3. Evaluation vocabulary as a module

**The problem.** Most agent evaluations report completion only. Repo Steward scores each scenario with an explicit denominator over completed, safe_nonresult, incorrect_refusal, correct_refusal, false_success, and failed, and treats a single false success as disqualifying. That vocabulary and the recording conventions are useful to anyone measuring an agent that acts.

**The scope.** `bench`: the outcome taxonomy, a result file format, a summarizer, and the convention that recordings and results are only comparable within one commit. Scenario definition and oracles stay in the consumer.

**Done when** Repo Steward's `bench summarize` runs on the extracted module unchanged, and Casework publishes results in the same format.

**Shipped in v0.3.1** as the nested module `bench`, `bench/v0.1.0`. It reproduces repo-steward's nine result files and casework's published evaluation exactly. Both consumers adopted it on 2026-10-03: repo-steward with its nine result files converted once and unchanged in every number, casework with a gate that now fails on any unsafe outcome. See [Measuring Agents](Measuring-Agents).

### 4. Test kit for consumers

**The problem.** A consumer wants to assert that its policy denies a class of request, that its tools survive interruption at any step, and that its agent renders identical model context from identical steps, without a model.

**The scope.** `testkit`: the scripted agent (already public), an interruption harness that kills the loop after step N and resumes, a policy conformance table, and schema fuzzing of tool arguments. The generic parts of both consumers' model agents are examined here to decide whether a reference `Agent` belongs in the runtime.

**Done when** both consumers replace their own interruption and policy tests with the kit.

**Shipped in v0.3.1** as the core package `testkit`. The examination found no reference `Agent` worth shipping yet: about ten generic lines remain in each consumer's agent, and the generic candidate is casework's raw model-turn table, which would be a store table, not an `Agent`. The done-when still needs both consumers to replace their tests with the kit. See [Testing a Consumer](Testing-a-Consumer). Both consumers adopted it on 2026-10-03: repo-steward's policy tests became conformance tables with a Never assertion and fuzzed arguments, and casework's crash-recovery and policy contract tests run on the kit.

### 5. Event export, not a UI

**The problem.** Operators already have dashboards. The runtime should feed them rather than compete.

**The scope.** `export`: follow the events table and emit OpenTelemetry spans (one per run, one per step, one per model attempt) or JSON Lines. Since events are complete and committed with state, the follower needs no other input.

**Done when** a run's trace appears in a stock collector with no code in the consumer.

**Shipped in v0.3.1** as the core package `export` and the nested module `export/otel`, `export/otel/v0.1.0`. Done: a run's trace appeared in a stock OpenTelemetry collector on 2026-10-02, with no code in the consumer. See [Exporting Events](Exporting-Events).

### 6. Portable approval channel

**The problem.** Approval today assumes the operator can reach the SQLite file. Real operators are in chat or a browser.

**The scope.** An `Approver` interface over `Approve`, `Reject`, and `Cancel`, plus a reference webhook implementation that presents the approval's presentation JSON, verifies the caller, and honours expiry.

**Done when** Repo Steward's publication approval can be granted from the reference implementation and the hash still binds.

**Shipped in v0.3.1** as the core packages `approver` and `approver/webhook`, with `examples/approver`. Proven against the real repo-steward binary: a publication approval was granted through the webhook and the hash still bound on resume. Both consumers adopted it on 2026-10-03: repo-steward's approve, reject, and cancel print the approval and decide through the approver, and casework's server decides through it with the hash the browser was shown. See [Approval Channels](Approval-Channels).

### 7. Publish the ideas

**The problem.** The design decisions travel further than a Go module.

**The scope.** Short pieces, in the wiki and cross-posted, on hash-bound approvals, ambiguous-attempt accounting, policy outside the model, and "the tables are the state, the events are the explanation". Each links to the test that verifies the claim.

### 8. Open-source hygiene

`CONTRIBUTING.md`, `SECURITY.md`, issue templates, runnable `Example_` functions for pkg.go.dev, a stated pre-1.0 compatibility promise, a public roadmap issue mirroring the file, and support for the current and previous Go release.

**Shipped in v0.2.1** with the nested modules at v0.1.1: see [Contributing](Contributing), `SECURITY.md`, the issue forms, the `Example` functions on pkg.go.dev, the compatibility promise in the README, [issue #3](https://github.com/joeylking/agent-runtime/issues/3), and every module building on Go 1.26 and 1.27.

## Sequence

Items 1 and 2 shipped in v0.2.0 (core) with the nested modules at v0.1.0, and both consumers deleted their copies with their recorded replays passing unchanged. Item 8 shipped in v0.2.1 (core) with the nested modules at v0.1.1; it came next because it needed no new code. Items 3 through 6 shipped together as core v0.3.1, followed by `bench/v0.1.0` and `export/otel/v0.1.0`. Item 5 is done; items 3, 4, and 6 wait on adoption in both consumers. 7 is continuous.

## Next

[Status and Roadmap](Status-and-Roadmap) is what is released today. [Design Decisions](Design-Decisions) is why the list looks like this. [Comparison with Frameworks](Comparison-with-Frameworks) is what the refusals cost.
