# Status and Roadmap

This page is what is released. The forward plan has its own page now: [Roadmap](Roadmap), which mirrors `docs/roadmap.md` and its eight items.

## Released: v0.2.1, with the nested modules at v0.1.1

The audit summary for a reply cut off by the output cap or without a tool call now says so instead of reporting an unknown decision kind. Roadmap item 8: `CONTRIBUTING.md`, `SECURITY.md`, issue forms, runnable `Example` functions verified by `go test`, a pre-1.0 compatibility promise, and every module's `go` directive at 1.26 with CI on 1.26 and 1.27. No API change; the nested modules re-pin the core and drop to 1.26.

## Released: v0.2.0, with providers/ollama, providers/anthropic, providers/openai, and mcp at v0.1.0

Roadmap items 1 and 2. Nested modules carry their own tags with a directory prefix, so `go get github.com/joeylking/agent-runtime/mcp@v0.1.0` and `go get github.com/joeylking/agent-runtime@v0.2.0` are separate steps. Both consumers deleted the code these modules replace and their recorded replays passed unchanged, which is the byte-faithfulness proof the roadmap asked for. The release also added, from the migrations: matchable sentinels in `view` and `providers`, `render.DefaultObservation` and `render.InterruptedText`, and `ollama.Name` and `openai.Name`.

- **what both consumers rebuilt**: the `providers` helpers, `render`, `trace`, `view`, the `NeedApproval` and `DecodePresentation` policy helpers, the `cmd/agentrt` operator command, the three provider adapters as nested modules, and `examples/live`. See [Provider Adapters](Provider-Adapters), [Rendering Model Context](Rendering-Model-Context), and [The Operator Command](Operator-Command);
- **the MCP tool adapter**: the `mcp` nested module, which puts an MCP server's tools behind the same validation, policy, limits, and audit log as any other tool. See [MCP Tools](MCP-Tools).

`docs/status.md` in the repository has a section per item listing every capability with the test that verifies it. Two additions to the core came with them: the deliberately invalid decision kinds `truncated` and `no_tool_call`, and the `NeedApproval` and `DecodePresentation` helpers on the policy side.

## Released: v0.1.2

Fixes two replay recorder defects reported by Casework: provider raw bytes were HTML-escaped and re-indented on disk, and identical requests overwrote each other so replay served the last response for every call.

## Released: v0.1.1

Adds operator cancel for a run that is not terminal, found necessary by the first real publication run of Repo Steward: a resume failed after the approval had been granted, and nothing could close the run.

## Released: v0.1.0

The runtime that Repo Steward v0.1 runs on. `docs/status.md` in the repository lists every control with the test that verifies it. In summary, all of the following are verified by named tests:

- the loop with verbatim decisions, schema validation, policy outcomes, terminal tools, and tool aborts;
- events committed with state and delivered after commit;
- hash-bound approvals, approve and resume executing the recorded request, reject, tampering refused, re-pause on a changed policy answer, expiry;
- interrupted steps with structured reconciliation and no re-execution;
- the model interface, accounting rows, usage and cost, retries, ambiguous attempts, and call, token, and cost limits with projection;
- record and replay keyed by canonical request;
- step, failure, loop, active-time, and elapsed-time limits;
- a file-backed store surviving close and reopen.

The API is pre-1.0 and changes when its consumer needs it to.

## Not yet implemented

- A blob table for large tool outputs; observations are stored inline.
- An OpenTelemetry exporter for the event log; it is [roadmap](Roadmap) item 5.
- An evaluation vocabulary, a consumer test kit, and a portable approval channel; items 3, 4, and 6.

## Not planned

Multi-agent orchestration, a planning language, prompt templates, memory or retrieval, a multi-provider abstraction, a service mode, and a user interface. Each would be added when a consumer demonstrates the need and not before.

Note what is no longer on that list. An MCP adapter is implemented, because MCP servers turned out to be the clearest case of a large tool surface with nothing enforcing policy in front of it. Provider adapters are implemented as well, and that is not the same thing as a multi-provider abstraction: there are three adapters behind the one two-method interface the runtime already had, with no layer that translates between providers and no runtime type that switches them.

## How changes happen

A requirement arrives from a consumer. The abstraction that meets it is added with a test and a status row. Speculative abstractions are refused.
