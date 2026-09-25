# The Operator Command

`cmd/agentrt` is the operator surface over a runs database: list runs, show one, print its audit log, and approve, reject, or cancel. It reads and it decides; it never executes a step. Both consumers had written the same command, so it is in the core module and adds no dependency.

```sh
go run ./cmd/agentrt -db runs.db runs
go install github.com/joeylking/agent-runtime/cmd/agentrt@latest
```

Nothing in it is privileged. It calls the same package-level `Approve`, `Reject`, and `Cancel` that take a store and an observer rather than a driver, which is precisely why an operator can decide an approval from a machine that has no copy of the consumer's agent, tools, or policy.

## Invocation

```
agentrt [-db path] [-json] <command> [arguments]
```

| Global flag | Effect |
|---|---|
| `-db path` | the SQLite database; falls back to `AGENTRT_DB` |
| `-json` | emit JSON instead of aligned text |

With neither `-db` nor `AGENTRT_DB` the command is a usage error, not a guess at a default path: writing to the wrong runs database is worse than being told to name one. `help` and `-h` print the usage text to stdout and exit 0.

| Exit | Means |
|---|---|
| 0 | the command did what was asked |
| 1 | an error: no such run, an approval that is not pending, a hash that does not match, a terminal run that cannot be cancelled |
| 2 | a usage problem: no database, an unknown command, a missing run id, a bad flag. The usage text is printed to stderr with it |

The distinction is for scripts. A 2 means the invocation was wrong and retrying it will fail the same way; a 1 means the invocation was right and the state said no.

## Commands

### `runs`

Every run, newest first: id, status, terminal reason, step count, creation time, the id of a waiting approval if there is one, and the goal clipped to 60 characters. `no runs` when the database is empty. `-json` emits the `view.RunSummary` array, which is the shape a dashboard consumes.

### `show <run>`

The run, then its steps. The header carries the id, the goal, the status with its reason and reason detail, the step count, and the creation and finish times. When the run made model calls it also carries a model line: the call count, input and output tokens, and the estimated cost to four decimal places.

If the run is waiting, **the approval is printed before the steps**, because it is the only thing on the page that needs a decision:

```
APPROVAL WAITING  6b1f0c94a2e74d3895c0af12de7b4a03
kind    counter_change
tool    add {"n":5}
expires 2026-09-26 11:04:12
presentation
  {
    "question": "May the agent change the counter?",
    "call": "add",
    "arguments": { "n": 5 }
  }
decide with: agentrt -db /tmp/agentrt-live.db approve 2d7e5b0184af4c639e12b7a0d5c38f61
```

The kind and the exact tool call say what would happen; the indented presentation is what the policy meant for a human to read, and it is part of the approval's hash, so what is on screen is what was bound. The expiry line appears only when the approval has one. The last line is the command with the database path and run id already filled in, because an operator who has to retype a run id will mistype one.

Then the steps table: index, tool, decision kind, step status, policy outcome, observation kind, and the observation summary clipped to 60 characters. A run's whole history fits on a screen, and the kinds are the vocabulary from [Concepts](Concepts). `-json` returns the run summary, the step summaries, every approval, and the waiting one separately.

### `events <run>`

The run's audit log. The run is fetched first, so an unknown id is an error rather than an empty log. The stored events are then replayed through the same observers that print a live run, which means the format an operator reads afterwards is the format they watched: `trace.Writer` by default, `trace.JSONL` under `-json`.

### `approve <run>` and `reject <run>`

```sh
agentrt -db runs.db approve <run> -by joey -note "checked the diff"
agentrt -db runs.db reject  <run> -approval apr_7f2c -note "wrong base"
```

| Flag | Default |
|---|---|
| `-approval id` | the run's only pending approval (see the selection rule below) |
| `-by who` | `$USER` |
| `-note text` | none |

`Approve` recomputes the approval's hash and refuses a row that does not match. `Reject` cancels the run with reason `approval_rejected`. Both write an event, which the command echoes to stderr through a trace observer, and then print the approval's new status and the run's.

After a successful approve the command prints **"the run stays waiting until the consumer resumes it"**. That is the most important line in the tool, because approving is not resuming: the run is still `WAITING_FOR_APPROVAL` and nothing has executed.

### `cancel <run>`

Ends any non-terminal run as `operator_cancelled`, with `-by` and `-note` as above. A terminal run is refused. This is the way to close a run that was approved and never resumed, since an approval cannot be un-approved; see [Approvals and Resume](Approvals-and-Resume).

## Why there is no `resume`

Resuming executes the approved request and then continues the loop, and continuing the loop means calling the agent, which needs the consumer's agent, its tools, its policy, and its model. A generic command cannot have those. It could only pretend to, and a resume that ran with a different tool set or a different policy than the run started with would be the one operation in the system that quietly changed the rules. So the runtime's own command stops at the decision, and the help text says where resume lives — a test asserts that it says so.

A consumer's resume is one line inside the binary it already builds:

```go
driver, err := agentrt.NewDriver(agentrt.Config{Store: store, Agent: myAgent, Policy: myPolicy, Tools: myTools, Model: myModel})
run, err := driver.Resume(ctx, runID)
```

`examples/live` is the smallest worked example: `-resume <run>` rebuilds the same driver and calls `Resume`. The operator's sequence is therefore three commands, two of them the consumer's:

```sh
go run ./examples/live                              # pauses, prints the two below
go run ./cmd/agentrt -db <path> approve <run>       # the generic decision
go run ./examples/live -db <path> -resume <run>     # the consumer continues
```

## The `view` package

The command is a thin renderer over `view`, which is where the read models live. Nothing in it decides anything.

| Type or function | What it is |
|---|---|
| `RunSummary` | one run as an operator needs it: id, goal, status, reason and detail, step count, timestamps, model calls, usage, estimated cost, and `PendingApprovalID`. The model totals come from the run row, so a summary costs no extra query |
| `StepSummary` | one step: index, id, tool, decision kind, step status, policy outcome, observation kind, and summary |
| `Runs`, `Summary` | every run newest first, or one |
| `Steps` | a run's steps in index order |
| `PendingApproval` | the approval an operator means |

`PendingApprovalID` is set only for a run in `WAITING_FOR_APPROVAL`, which is the only state in which an approval can still be decided, and only when exactly one is pending.

**The exactly-one rule.** `PendingApproval(ctx, store, runID, approvalID)`: given an id it fetches that approval and requires it to be *pending*, so a decided or expired one is an error rather than a second decision. Given no id, the run must have exactly one pending approval. None is an error. More than one is an error that **names the candidates**, because choosing which of two authorizations to grant is a human's decision and not something a default should make on their behalf. That is why `-approval` exists at all: the common case needs it never, and the ambiguous case must not be guessed.

A consumer building its own surface — a web view, a chat bot, a `steward runs show` — uses these types rather than reading tables, so every surface shows an operator the same thing.

## The `trace` package

Two observers, for the two places events go.

`trace.Writer(w)` prints one aligned line per event: the local time to milliseconds, two spaces, the event type padded to 22 columns, then the payload as recorded. It is the format both consumers print to stderr under `-trace`, and what `events` prints.

```
11:04:07.418  step.decided           {"kind":"tool_call","tool":"add","args":{"n":5},"reason":"..."}
11:04:07.418  step.policy            {"outcome":"require_approval","reason":"...","kind":"counter_change",...}
11:04:07.421  approval.requested     {"approval_id":"6b1f0c94...","kind":"counter_change",...}
```

The payload is whatever the runtime recorded for that event type: the decision itself for `step.decided`, the policy decision for `step.policy`, and the approval's kind, capability, presentation, and hash for `approval.requested`.

`trace.JSONL(w)` writes one JSON object per event with `seq`, `run_id`, `step_id`, `at` in RFC 3339 with nanoseconds, `type`, and `payload`. The payload passes through as recorded: HTML escaping is off, so a payload containing `<`, `>`, or `&` is not rewritten on its way out, and an empty payload becomes `{}` so every line has the same shape. This is the stream to point a collector at until the export module of the [Roadmap](Roadmap) exists.

Both hold a mutex around the write, because the runtime delivers events from whichever goroutine committed them, and a half-written line in an audit trail is worse than a slow one. Either can be passed straight to `Config.Observer`:

```go
driver, err := agentrt.NewDriver(agentrt.Config{..., Observer: trace.Writer(os.Stderr)})
```

## Next

[Persistence and Inspection](Persistence-and-Inspection) is the data this command reads. [Approvals and Resume](Approvals-and-Resume) is what a decision means. [Safety Properties](Safety-Properties) is what an operator can rely on.
