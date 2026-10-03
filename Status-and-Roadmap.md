# Status and Roadmap

This page is what is released, newest first. The forward plan has its own page: [Roadmap](Roadmap), which mirrors `docs/roadmap.md` and its eight items. Items 1, 2, and 8 shipped earlier. Items 3 to 6 shipped together in v0.3.1; item 5 meets its done-when, and items 3, 4, and 6 wait on adoption in both consumers. Item 7 is ongoing.

## Released: v0.3.2, with bench/v0.1.1

Published 2026-10-03, both additive patches found while repo-steward and casework adopted v0.3.1. Added: `approver.RunReader`, implemented by `approver.Local`, so a channel can show the run it is about to cancel without opening the store; `testkit.StandIn`, a tool of a class none of a consumer's tools has, for `Never`. Fixed: bench's means-across-repetitions table shows mixed reached states the way it shows mixed outcomes, pinned by a golden test; doc comments on `approver.Decision`, `approver.Open`, `approver.Local.Now`, `bench.File.Commit`, `export.Follower.Follow`, and `testkit.Result.Resumes` now say what the code does. `export/otel` v0.1.0 and the v0.2.0 modules are unaffected. See the [Essays](Essays) published the same day.

## Released: v0.3.1, with bench/v0.1.0 and export/otel/v0.1.0

The current release, published 2026-10-02: core v0.3.1, with two new nested modules, `bench` and `export/otel`, each at v0.1.0. `mcp` and the three provider modules stay at v0.2.0, which pins v0.3.0 and is unaffected. The release is additive: nothing a v0.3.0 consumer calls changes, and no migration or operator step is needed. Roadmap items 3 to 6 shipped here, and both consumers adopted them on 2026-10-03.

- **Scoring an agent that acts: the `bench` module** (item 3). A consumer declares a closed set of outcomes, each classed success, safe non-success, or unsafe, and scores every trial into exactly one. Every count carries its denominator, an excluded trial is in none, one unsafe outcome disqualifies a mode, and `Compare` refuses results from different commits unless the caller allows it, which the output then says. The result file refuses anything that does not follow from its trials and encodes byte for byte. It reproduces repo-steward's nine result files and casework's published evaluation exactly. It has no dependencies, so it requires no core version. See [Measuring Agents](Measuring-Agents).
- **Testing a consumer without a model: the `testkit` package** (item 4). `testkit.Run` crashes the loop at a chosen point, resumes it in a fresh driver after the lease expires, and asserts the interruption contract. It also provides a policy conformance table (`CheckPolicy`, `Never`), schema fuzzing of tool arguments, and a render equivalence check. See [Testing a Consumer](Testing-a-Consumer).
- **Watching runs in a tool you already have: the `export` package and the `export/otel` module** (item 5). `export.Follower` delivers a database's events in commit order from a cursor, read-only and from a separate process, with a JSON Lines sink. `export/otel` turns them into OpenTelemetry spans with ids derived from the run's own, and `export/otel/example` sends a database's runs to the collector the `OTEL_*` environment names. Checked against a stock collector on 2026-10-02. See [Exporting Events](Exporting-Events).
- **Approving from a chat bot or a browser: the `approver` and `approver/webhook` packages** (item 6). `approver.Approver` shows an approval, approves, rejects, or cancels the run, and `approver/webhook` serves it over HTTP behind an HMAC signature, a timestamp window, replay refusal, a rate limit, and a body bound. `examples/approver` runs the whole exchange with no model and no network beyond loopback. repo-steward's publication approval was granted through it and the hash still bound on resume. See [Approval Channels](Approval-Channels).
- **Core additions the new packages are built on, all additive.** `Store.Lease`, `Store.ListEventsAfter`, `Store.ApprovalReason`, `ErrApprovalExpired`, the `Operator` type, and `CompileTool`, `ToolSchema.Check`, and `CheckArgs`. See [Persistence and Inspection](Persistence-and-Inspection), [Approvals and Resume](Approvals-and-Resume), and [Writing Tools](Writing-Tools).
- **Fixes.** `approve </dev/null` now refuses at exit 2 instead of prompting and declining at exit 1, and reaching the end of input at a real terminal refuses the same way. `cancel` on a finished run names the run's status instead of reporting an approval already decided, because `view` now matches the core's sentinel errors with `errors.Is` instead of searching their messages. `show`'s nested JSON indents consistently, and `agentrt`'s usage text lists `-limit` and `-offset`. See [The Operator Command](Operator-Command).
- **Documentation corrections.** The README and changelog now name the third case where v0.3.0 changed what `render` produces: the recent-results window counts rendered steps, so a run with a step interrupted while deciding inside the window renders differently. The provider package docs and a `docs/status.md` row now say 408, 409, and 425 are transient along with 429 and 5xx, as the code has since v0.3.0.

`docs/status.md` lists every capability with the test that verifies it, under "Item 3" to "Item 6" and "Core additions for items 3 to 6".

## Released: v0.3.0, with the nested modules at v0.2.0

The release before v0.3.1, published 2026-10-01: core v0.3.0, with `providers/ollama`, `providers/anthropic`, `providers/openai`, and `mcp` at v0.2.0, each requiring core v0.3.0. No roadmap item moved; this release is an audit and a four-position security review of v0.2.1, and several of its changes are ones a consumer or an operator meets on the first run. **Read [Upgrading to v0.3](Upgrading-to-v0.3) before v0.3.0 opens an existing database.**

- **Integrity, from the audit.** Run and step transitions are compare-and-set, so two resumers execute an approved request once and a cancel is never overwritten; a step and the run it ends commit together, as do a resume and the tool start it approved; only a step's latest approval can be a grant; an approved request is checked against the tool's current schema on resume; nothing stored or hashed is replaced by a stand-in; a row that will not decode no longer wedges its run; migrations run in one immediate transaction; lists follow insertion order.
- **The [run lease](Run-Lease)**, migration 5. A running run belongs to the driver executing it; another process's `Resume` gets `ErrRunLeased`; a loop that loses its lease starts nothing more. ADR 5.
- **Interrupted side effects wait for an operator** when the consumer has no reconciliation, on an `interrupted_side_effect` approval. ADR 6.
- **Fail-closed handling throughout, from the security review.** The database is owner-only and refused when others can write it or it carries a trigger or a view; consumer JSON that would hash lossily is refused where it enters; implausible provider usage is charged the conservative estimate; a tool schema cannot refer outside itself; every commit is synced. See [Security Model](Security-Model).
- **The operator command** opens existing databases only, read-only for reading, pages its output with `-limit` and `-offset`, sanitises what it prints, requires `-approval`, `-yes`, or a typed `y` before deciding, and binds the decision to the hash of what it showed (`ApproveShown`, `RejectShown`). See [The Operator Command](Operator-Command).
- **The adapters** refuse redirects and keys over plain http except to loopback, read only their own environment variables, redact keys, check usage, honour `Retry-After`, and charge a body cut off mid-read as ambiguous; `anthropic.New` needs a key and a priced model. See [Provider Adapters](Provider-Adapters).
- **The MCP adapter** gives a stdio server a minimal environment and its own process group, refuses schemas that refer outside themselves, bounds its connect phase with `ConnectTimeout`, pins from the raw bytes, and refuses a call that sets a fixed parameter. `examples/mcp` runs a server pinned by `package-lock.json`. See [MCP Tools](MCP-Tools).
- **Performance.** The loop keeps its steps in memory instead of rereading them every step, so a step's cost no longer grows with the run; synced commits then cost about a third per step on an SSD. See [Performance](Performance).
- **Project.** CI gained a lint job (gofmt, staticcheck, govulncheck, a tidy check) and a release check that builds each nested module against its pinned core; `CHANGELOG.md` and a written release procedure arrived. See [Releasing](Releasing).

Removed: `Store.CreateRun`, `StatusCreated`, and `EventRunInterrupted`. `docs/status.md` lists every fix with the test that verifies it, under "Core audit fixes", "Run lease", "Security sweep", and "Performance".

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
- Roadmap items 3, 4, and 6 were adopted by both consumers on 2026-10-03, which met their done-whens; item 7, the write-ups, is the only open roadmap item.

## Not planned

Multi-agent orchestration, a planning language, prompt templates, memory or retrieval, a multi-provider abstraction, a service mode, and a user interface. Each would be added when a consumer demonstrates the need and not before.

Note what is no longer on that list. An MCP adapter is implemented, because MCP servers turned out to be the clearest case of a large tool surface with nothing enforcing policy in front of it. Provider adapters are implemented as well, and that is not the same thing as a multi-provider abstraction: there are three adapters behind the one two-method interface the runtime already had, with no layer that translates between providers and no runtime type that switches them.

## How changes happen

A requirement arrives from a consumer. The abstraction that meets it is added with a test and a status row. Speculative abstractions are refused.
