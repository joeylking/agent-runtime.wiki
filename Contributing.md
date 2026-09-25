# Contributing

`CONTRIBUTING.md` in the repository is the authoritative version; this page is the short form.

## What gets added

A change to the runtime starts with a consumer that needs it. The rule is [decision 1](Design-Decisions): abstractions are added when a consumer demonstrates the need, not before. The two consumers today are [repo-steward](https://github.com/joeylking/repo-steward) and [casework](https://github.com/joeylking/casework); anything either had to build itself is a candidate, and the "consumer need" issue form asks who the consumer is, what it built, why the runtime is the right home, and which [roadmap](Roadmap) item it supports. Open that issue before writing code. There is no CLA; the maintainer merges.

## Layout

The core module keeps two dependencies. Anything that adds one lives in a nested module with its own `go.mod` and a directory-prefixed tag (`mcp/v0.1.1`). Inside the repository the modules resolve each other through a workspace:

```sh
go work init . ./providers/ollama ./providers/anthropic ./providers/openai ./mcp ./examples/live ./examples/mcp
```

`go.work` is not committed. Every module's `go` directive is the previous Go release; CI runs each on that and the current one. A nested module's directive can be no lower than the core release it pins, so raising the core's directive drags them up at their next re-pin.

## Suites

- core: `GOWORK=off go vet ./... && GOWORK=off go test -race ./...`
- each nested module, through the workspace: the same two commands in its directory
- live tests against a local Ollama: `go test -tags live ./...` in `providers/ollama` and `providers/openai`
- `examples/scripted` runs without a network; `examples/live` needs Ollama; `examples/mcp` needs Ollama and Node
- the `Example` functions run under `go test` and their output is checked

## Recordings

Replays key on the model name and the canonical rendered request. A change to a prompt, a tool description, or a tool result shape changes the key, so the consumers re-record, and a recording is comparable only within one commit. The renderer's hooks exist so a consumer's rendered bytes can be kept identical while it adopts the shared code; both consumers proved that when they deleted their copies.

## Style

Terse comments that say why. Tests named `TestX_Behaviour`. Every exported symbol justified by a consumer. No speculative abstraction. A row in `docs/status.md` per control, naming the test that verifies it. A design constraint gets a decision record under `docs/decisions`. Commit messages have an imperative subject and a body that says why; no attribution trailers.

## Security

`SECURITY.md` says what the runtime defends against, what it leaves to the operator, and how to report a vulnerability privately.
