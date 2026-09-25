# Models and Replay

## The model interface

```go
type Model interface {
    Name() string
    Generate(ctx context.Context, req ModelRequest) (ModelResponse, error)
}
```

A request has a system prompt, messages of content blocks, tool specifications, and an output cap. A response has text, tool uses, usage, a stop reason, and the provider's raw bytes. Return a `TransientError` for failures worth retrying, such as a connection refused or a server overload; anything else is not retried, and a timeout is returned bare so the caller can charge it as ambiguous.

## The adapters that implement it

Three adapters ship, each a nested module in the repository: `providers/ollama`, `providers/openai`, and `providers/anthropic`. They are not a provider abstraction — there is no layer between them and this interface — but they mean a consumer no longer writes one. [Provider Adapters](Provider-Adapters) covers them in full; two conventions matter everywhere else.

**`Name()` is `<provider>:<model>`** — `ollama:qwen3:30b-a3b`, `anthropic:claude-opus-5`. The name keys the price table and the recording directory, so one prefixed namespace holds several providers without collisions, and a run's model calls say which provider served them. `anthropic.Prices()` is keyed by these names; `ollama.Free(...)` and `openai.Free(...)` record local models as free, which is what `providers.PriceFor` needs to tell a free model from an unpriced one.

**`Config.Name` overrides it.** That exists for a consumer whose recordings or price table already use another name: Casework's recordings are keyed by the model name together with the request hash, so adopting the prefixed name would turn every recorded response into a miss. An override keeps existing recordings valid, at the cost of pricing the model by hand.

## The accounting caller

The driver wraps the model in a `ModelCaller` and gives that to the agent. For each `Generate`:

1. limits are checked: the call count including retries, and the token and cost totals plus a conservative estimate for this call;
2. a `model_calls` row is reserved before dispatch;
3. the call runs under a per-attempt timeout;
4. usage, latency, and cost from the price table are recorded and added to the run totals;
5. a transient error is retried with backoff, each attempt its own row, until the retry count is exhausted;
6. a timeout or lost connection after dispatch is recorded as ambiguous and charged at the conservative estimate, because the provider may have done the work.

Exhausting retries ends the run as `model_unavailable`. Crossing a limit ends it with the matching limit reason. Every attempt is visible in the store and the event log.

Configuration: `CallTimeout` defaults to two minutes, `MaxRetries` to two, `Backoff` to one second. Prices are per model name in a `PriceTable`; an unpriced model costs zero, which is why `providers.PriceFor` treats a missing price as an error rather than as free — silently charging nothing would defeat a cost limit on a paid model.

## Replay

The `replay` package provides three models so tests never call a provider:

- **Scripted** returns fixed responses in order.
- **Recorder** wraps a live model and writes each response to a directory, keyed by the model name and a canonical hash of the request.
- **Replayer** serves responses from a directory and fails on a miss.

Two properties came from the second consumer, Casework, which feeds raw provider messages back into later requests. First, the provider's raw bytes are stored as a JSON string, never as embedded JSON, so replay returns them byte-identical: an embedded value would be re-indented and, with the default encoder, HTML-escaped, and a request rebuilt from it would hash to a different key. Second, identical requests are stored in sequence, the first at `<key>.json` and the rest at `<key>.<n>.json`, and replayed in the order recorded; a request made more times than it was recorded is unrecorded, because the replayed session has diverged. Re-recording a key replaces its whole sequence.

Because the key covers the whole request, a recording is invalidated by any change to the system prompt, the tool descriptions or schemas, or the shape of tool results. That is a feature: it makes silent drift between what was measured and what is running impossible.

Run replayed tests with the provider address pointed at a closed port, so a replayer that fell through to a live call would fail loudly.

## Token estimation

`EstimateInputTokens` gives the conservative estimate used for projections. It overestimates on purpose, so a run stops before a limit rather than just after.
