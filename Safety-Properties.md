# Safety Properties

These are the properties a consumer can rely on, each with the test that verifies it in `docs/status.md`. They are stated as what the runtime guarantees and what it leaves to the consumer.

## Guaranteed by the runtime

**No tool runs without passing its schema and the policy.** Arguments are validated against the tool's JSON schema; the policy sees every validated request; the agent has no handle to either.

**The policy sees the truth.** It receives the run, every step, and every approval as recorded. Facts it derives from the view cannot drift from the log.

**Every decision is recorded before it is validated.** An invalid or denied request appears in the log with the agent's stated reason.

**State and audit are written together.** Every transition and its event commit in one transaction; an observer sees an event only after commit.

**A pause is bound to the request.** An approval hashes its kind, capability, presentation, and the exact request. A tampered row is refused. On resume only the recorded request executes, and only if policy still allows it or asks for precisely the granted approval.

**Limits are enforced by the driver.** Steps, consecutive failures, loops, model calls, tokens, cost, active time, elapsed time, and approval expiry end the run with a named reason. Token and cost limits stop before the call that would cross them.

**Every model attempt is accounted.** A row is reserved before dispatch; retries and ambiguous attempts are counted and charged.

**A side effect is never re-executed by the runtime.** An interrupted step is marked, the consumer reconciles, and the runtime acts on the answer.

**A terminal run stays terminal.** Resume refuses completed, failed, and cancelled runs.

## Left to the consumer

- Containment inside tools: paths, hosts, processes. The runtime bounds which tool runs with which arguments; the tool bounds what those arguments can reach.
- Domain policy: which paths are protected, what scope means, which targets are eligible.
- Journals for side effects, and the reconciliation that reads them.
- Keeping untrusted content out of the system prompt and labelled as data in tool results.
- Sandboxing anything that executes untrusted code.

## Not claimed

Protection against a compromised host, a local user with write access to the store, or a provider that misreports usage. Any property of the model's output beyond what the policy checks.
