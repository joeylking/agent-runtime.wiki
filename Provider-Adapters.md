# Provider Adapters

The runtime's model interface is two methods, and for a long time no adapter shipped with it: each consumer wrote its own. Two consumers later the same adapters existed twice, with the same classification bugs fixed twice. They are now in the repository, one nested module each.

```sh
go get github.com/joeylking/agent-runtime/providers/ollama
go get github.com/joeylking/agent-runtime/providers/openai
go get github.com/joeylking/agent-runtime/providers/anthropic
```

## Three nested modules

| Module | Reaches | Dependencies |
|---|---|---|
| `providers/ollama` | a local Ollama server over its native `/api/chat` | the standard library and the core |
| `providers/openai` | any OpenAI-compatible `/chat/completions` endpoint, including Ollama's `/v1` | the standard library and the core |
| `providers/anthropic` | the Claude Messages API through the official SDK | `github.com/anthropics/anthropic-sdk-go` and the core |

Each has its own `go.mod`. A consumer imports the one provider it uses, and a vulnerability or a breaking change in a provider SDK never reaches the core module, which still depends on nothing but a JSON Schema validator and SQLite. The price of that is a directory-prefixed tag per module and a workspace when working inside the repository; see [the workspace note](#developing-inside-the-repository) below.

## The shared contract

Every adapter is built the same way, so a consumer swaps one for another without touching the agent:

```go
m, err := ollama.New(ollama.Config{Model: "qwen3:30b-a3b"})
m, err := openai.New(openai.Config{Model: "gpt-4.1-mini"})
m, err := anthropic.New(anthropic.Config{Model: "claude-opus-5"})
```

`Config.Model` is the provider's own model id and is required; `New` refuses an empty one. `Config.HTTPClient` overrides the client, which is how a consumer adds a proxy or a transport timeout. Everything else is per provider.

### Naming

`Name()` reports `<provider>:<model>` — `ollama:qwen3:30b-a3b`, `openai:gpt-4.1-mini`, `anthropic:claude-opus-5`. The prefix matters because the name is a key in two places: the price table the driver charges against, and the directory a recording is written to. One prefixed namespace lets a consumer hold several providers in one price table and one recording directory without collisions, and lets an operator read a run's model calls and see which provider served them.

`Config.Name` overrides it. That exists for a consumer whose recordings or price table already use another name — Casework's do. Its recordings are keyed by the model name together with a canonical hash of the request, so adopting the prefixed name would turn every recorded response into a miss and every replayed session into a divergence. An override keeps the extracted adapter byte-faithful to what was already measured. Setting it is otherwise discouraged: `anthropic.Prices()` is keyed by the default name, so an override on a paid model means pricing it by hand. `ollama.Free` and `openai.Free` take the adapter itself and key on whatever it reports, so an override on a local model costs nothing extra.

### Stop reasons

A response's `StopReason` is one of four words, whatever the provider called it:

| Word | Means |
|---|---|
| `tool_use` | the model asked for a tool |
| `end_turn` | the model finished normally |
| `max_tokens` | the reply hit the output cap |
| `refusal` | the provider declined |

A reason none of the adapters recognize is passed through as the provider wrote it rather than reported as a normal end of turn, because a consumer reading a recorded response should see what the server actually said.

`max_tokens` and `refusal` are the two that change the response. A truncated reply may carry a half-written tool call and a refused one may carry a stale block, so **the tool uses are dropped and the usage is kept**. Dropping the calls means a partial request can never reach schema validation, let alone the policy; keeping the usage means the attempt is charged as the provider charged it. What the agent does with such a response is [`render.Decide`](Rendering-Model-Context)'s business: a refusal fails the run, a truncation becomes a recorded pseudo decision kind and a nudge.

### Transient classification

The adapters classify failures exactly as the accounting caller expects, and `providers` holds the shared implementation:

- a **`TransientError`** is retried with backoff, each attempt its own row;
- a **plain error** is permanent and ends the run;
- a **timeout, returned bare**, is neither. The caller records the attempt as ambiguous and charges it at the conservative estimate, because a request that timed out after dispatch may have been received, served, and billed. Wrapping it as transient would retry work that may already have happened and understate the bill; reporting it as permanent would end a run over a slow connection. Returning it bare hands the ambiguity to the one component that accounts for it.

### What an adapter does not do

**No retries.** The accounting caller owns them, so every attempt gets a `model_calls` row and counts against `MaxModelCalls`; an adapter that retried internally would hide attempts from the audit log and from the limits. The Anthropic adapter switches the SDK's own retries off with `option.WithMaxRetries(0)` for exactly this reason. **No streaming**, because the runtime decides one step at a time from a complete response.

Every response carries the provider's bytes in `Raw`, which is what makes recording faithful and what Casework feeds back into a later request. See [Models and Replay](Models-and-Replay) for why those bytes are stored as a JSON string.

## Ollama

The free provider, and the one to develop against: nothing reaches beyond the configured host, and a model it serves costs nothing.

```go
m, err := ollama.New(ollama.Config{Model: "qwen3:30b-a3b", Think: true, NumCtx: 65536})
prices := ollama.Free(m)
```

| Field | Behaviour |
|---|---|
| `Host` | the server, with or without a scheme. Empty means `OLLAMA_HOST`, then `127.0.0.1:11434`. `http://` is prefixed when no scheme is given and a trailing slash is trimmed. The same resolution is exported as `ollama.Host(string)`, because a consumer that probes the server before a run must get the answer the adapter will use. |
| `Think` | leaves the model's thinking mode on. Off by default, because tool-calling models are steadier without it — but see [`examples/live`](Getting-Started), which turns it on so the server routes the model's narration to its own channel instead of leaving a tool call written out as prose. |
| `NumCtx` | the requested context window, default 32768. Ollama's own default is far smaller than a tool-using agent's rendered context, and a server that silently truncates the prompt is worse than one that refuses it. |

Requests set `temperature` to 0, `num_ctx` from the config, and `num_predict` from the request's output cap. The system prompt becomes a `system` message; a tool result becomes a `role: "tool"` message carrying `tool_name`. A tool call that arrives without an id gets one from `providers.SynthesizeToolUseID`, and empty arguments become `{}`.

Ollama reports `done_reason`. `length` becomes `max_tokens` with the tool uses dropped; `stop` and an empty reason become `end_turn`; a response carrying tool calls is `tool_use`. A 200 response with a non-empty `error` field is the server refusing the request — a context length it cannot serve, for instance — and is returned as an error rather than an empty turn.

## OpenAI-compatible endpoints

One adapter for the shape OpenAI documents and most local servers implement.

```go
m, err := openai.New(openai.Config{Model: "qwen3:30b-a3b", BaseURL: "http://127.0.0.1:11434/v1"})
prices := openai.Free(m)
```

`BaseURL` defaults to `https://api.openai.com/v1` and has `/chat/completions` appended. `APIKey` falls back to `OPENAI_API_KEY`, and an empty key is allowed: a local server needs none, and no `Authorization` header is sent when there is none to send.

Requests carry `temperature` 0, `max_tokens` from the output cap, function definitions built from each tool's input schema, and — when there are tools — `tool_choice: "auto"` with `parallel_tool_calls: false`. Parallel calls are refused up front rather than discarded afterwards, because the runtime executes one call per step. An assistant turn carries `tool_calls`; a tool result is its own `role: "tool"` message keyed by `tool_call_id`, which must follow the assistant message carrying the call it answers.

Arguments arrive as a JSON-encoded **string**. The adapter validates that string as JSON before it becomes arguments, so nothing but JSON reaches schema validation and the audit log; anything else is an error naming the tool and the offending text.

Usage comes from `prompt_tokens`, `completion_tokens`, and `prompt_tokens_details.cached_tokens`. `finish_reason` maps `tool_calls` to `tool_use`, `stop` to `end_turn`, `length` to `max_tokens`, and `content_filter` to `refusal`; some servers answer a tool call with no finish reason at all, which is read as `tool_use` when calls are present and `end_turn` when they are not. A 200 body carrying an `error` object, and a response with no choice, are both errors.

There is **no price table here**. The endpoint is whatever the consumer configured, so a paid one is priced by the consumer that chose it; `openai.Free(...)` records local ones as free.

## Anthropic

The paid provider. A consumer runs it with the price table and a cost limit, and nothing in the repository's tests or CI reaches the API.

```go
m, err := anthropic.New(anthropic.Config{Model: "claude-opus-5", Strict: true})
prices := anthropic.Prices()
```

| Field | Behaviour |
|---|---|
| `APIKey` | empty leaves the SDK to read `ANTHROPIC_API_KEY` |
| `BaseURL` | overrides the endpoint, which is how the tests point the adapter at an `httptest` fake |
| `Effort` | the `output_config` effort; empty leaves the API default |
| `MaxTokens` | caps output when a request does not; zero means 4096, because the API requires a value |
| `Strict` | opt in to strict tool use (see below) |
| `RawAssistantBlock` | the content block type that carries a provider message verbatim; empty means `anthropic.raw_assistant` |

**The SDK's retries are off**, so the accounting caller sees and records every attempt. SDK errors are classified through `providers.ClassifyAPIError` on the status the SDK reports; a status of zero means there was no HTTP response at all, so the error is treated as a transport failure.

**Parallel tool use is disabled** whenever tools are sent, with `ToolChoiceAutoParam{DisableParallelToolUse: true}`, for the same reason as the OpenAI adapter: one call per step.

**`StrictSubset` is opt-in.** Strict tool use rejects a set of JSON Schema keywords with a 400 — numeric bounds, string length bounds, `maxItems`, `pattern`, `uniqueItems` — so `Strict` sends a reduced copy of each schema: those keywords removed, `minItems` clamped to 0 or 1, `additionalProperties: false` on every object, and `strict: true` on the tool. **No constraint is lost**, because the runtime keeps validating the model's arguments against the full schema; the reduction only affects what the provider is told. `StrictSubset` is exported so a consumer that shows an operator the schema it sent applies the same transform. Without `Strict`, the whole schema goes through, with the fields the SDK does not model passed as extra fields.

**The raw assistant round trip.** An assistant message consisting of exactly one block of type `RawAssistantBlock`, whose text is a provider message as JSON, is unmarshalled back into an SDK `Message` and replayed with `ToParam()`. That is how a signed thinking block survives a continuation: the signature covers bytes the adapter must not rebuild, and a synthesized turn would break it. `Model.RawAssistantBlock()` reports the configured type, because a consumer's renderer needs it to build such a turn; [Casework's renderer](Rendering-Model-Context) is the worked example. A synthesized turn instead sends an empty tool input as `{}`, drops empty text blocks (the API rejects one, which a renderer's nudge can produce when the model returned nothing at all), and substitutes `(no output)` rather than send a message with no blocks.

**Usage folding.** `agentrt.Usage` has three counters and the provider reports four numbers, so:

```
InputTokens       = input + cache reads + ceil(cache writes × 1.25)
CachedInputTokens = cache reads
OutputTokens      = output
```

Cache reads are reported separately and priced at the cached rate. Cache writes have no counter of their own, so they are folded into input at the 1.25 multiple they are billed at, rounded up. The accounting therefore never understates a bill, which is what a cost limit needs.

**The price table** is `anthropic.Prices()`: per-million-token prices in USD micros, read from the Claude API reference on a stated date (2026-09-25 as written) and keyed by the default `anthropic:<model>` name. Cache reads are a tenth of input, except on Claude Fable 5.1 where they are a fortieth. It is a dated snapshot, not a live lookup: a price that moved is a code change with a date on it, which is auditable, rather than a number that quietly differs between two runs of the same recording. A model absent from the table has no price, which `providers.PriceFor` treats as a refusal rather than as free.

## The `providers` helper package

In the core module, standard library only. An adapter for a provider none of the three cover is mostly these calls.

| Helper | What it does |
|---|---|
| `ClassifyTransport(err)` | a timeout is returned bare; any other transport error becomes a `TransientError` |
| `ClassifyStatus(provider, status, body)` | nil for 2xx; a `StatusError` carrying the provider, status, and a bounded body excerpt; wrapped as transient when the status is retryable |
| `ClassifyAPIError(status, err)` | the same judgement for an SDK that yields only a status code; status 0 means no HTTP response, so it is a transport failure |
| `Transient(status)` | 408, 429, and every 5xx, which includes Anthropic's 529 overloaded |
| `ReadBody(r)` | reads at most `MaxBodyBytes` (16 MiB), so a provider answering with an unbounded stream cannot exhaust the process |
| `SynthesizeToolUseID(i)` | names the *i*th tool use for a provider that returns no id; ids only have to be unique within a request |
| `PriceFor(prices, name)` | the price recorded for a name, or an **error** |
| `Free(names...)` | zero-price entries for local models |

`ollama.Name(model)` and `openai.Name(model)` return the default reported name, for a consumer that keys a price table or a recording directory before it builds the adapter.
| `Merge(tables...)` | one table from several; later tables win |
| `ParseDollars(s)` | `5`, `4.41`, or `$0.50` into micros, rounded to the nearest micro; negatives, NaN, and infinities refused |

`PriceFor` returning an error for an unknown name is the point of the package. `agentrt.PriceTable` charges nothing for a name it does not hold, which is correct for a local model and silently defeats a cost limit for a paid one. So local models are recorded with `Free`, a paid model runs only with a known price, and "free" and "unpriced" stay distinguishable. A consumer checks it once at startup:

```go
local, _ := ollama.New(ollama.Config{Model: "qwen3:30b-a3b"})
prices := providers.Merge(ollama.Free(local), anthropic.Prices())
if _, err := providers.PriceFor(prices, model.Name()); err != nil {
    return err // a paid model with no price never gets to run
}
```

`StatusError` carries the status as a field, so a caller acts on it without matching strings; the body excerpt is trimmed to 2048 bytes with an ellipsis, enough to read a provider's complaint and not enough to fill a log.

## Testing

No test in this repository reaches a provider. The Anthropic adapter runs against an `httptest` fake, which is what `Config.BaseURL` is for; each local adapter has one round trip behind the `live` build tag, which skips unless a server answers and is excluded from CI. In a consumer's own tests the adapter is not the thing to mock: record once with `replay.Recorder` and run the suite against `replay.Replayer` with the provider address pointed at a closed port.

## Developing inside the repository

`./...` in the root module does not reach a nested module, so working on the adapters needs a workspace, which is also what CI builds:

```sh
go work init . ./providers/ollama ./providers/anthropic ./providers/openai ./mcp ./examples/live
for m in providers/ollama providers/anthropic providers/openai mcp examples/live; do
  (cd "$m" && go vet ./... && go test -race -count=1 ./...)
done
```

The workspace makes each nested module resolve the in-tree core rather than a published version, which is the only way a change to the core and a change to an adapter are testable together. `go.work` is not committed.

## Next

[Rendering Model Context](Rendering-Model-Context) is the other half of a model-driven agent. [Models and Replay](Models-and-Replay) covers the interface these adapters implement, the accounting caller that wraps them, and recording. [Writing an Agent](Writing-an-Agent) shows the whole shape.
