# Design Decisions

The repository keeps short decision records under `docs/decisions`. This page gives each the space to say what it rules out and what it cost.

## 1. A small custom runtime rather than an agent framework

The tool loop is fifty lines with any model SDK. What is not available off the shelf, and what the first consumer needs, is policy enforced outside the model, a durable pause with the approval bound to the exact request, hard limits enforced by the driver, an audit log written with the state, and a loop that runs against a scripted agent in tests. Frameworks bundle those with orchestration and prompt machinery this project does not want. The cost is discipline: every public type is justified by a consumer requirement, and speculative abstractions are refused. The decision would be revisited if a second consumer with different needs appeared, or if the first stopped needing the pause, policy, and limit machinery.

## 2. Persisted current state plus an audit log, not event sourcing

Runs, steps, approvals, and model calls are the source of truth; events are appended in the same transaction and never read for control flow. Resumption happens at most a few times per run and needs no replay into alternative states. Ordinary table migrations are simpler and safer than versioned event payloads with upcasters, and the current state is visible with one query rather than after a fold. The cost is two writes per transition, kept honest by a completeness test and a consistency test on the log. Event sourcing would be reconsidered if a consumer needed projections or replay into branches.

## 3. The model never decides its own permissions

Every tool request passes schema validation and then a policy evaluated by the runtime with a read-only view of the run. The agent receives outcomes as observations and has no handle to the policy. Repository content, dependency sources, and command output are untrusted input to the model; whatever the model concludes from them, the set of actions it can take is bounded by code the model cannot influence. The alternatives, asking the model to confirm risky actions or giving it a permissions tool, put the decision inside the thing being defended against. The cost is that policy needs domain facts, so the consumer supplies them through an interface that is testable without a model. This decision is the premise of the project and is not revisited.

A fourth record, on operator-classified tools, is being written alongside the MCP adapter; this page will cover it once it lands.

## Smaller decisions worth recording

- **Decisions are recorded before validation.** The log must show what the agent asked for, not only what was accepted.
- **Denials are observations, aborts are terminal.** A correctable request gets a second chance; an impossible run stops.
- **Loop detection keys on the observation.** Repeating a call with a changed result is progress.
- **Ambiguous model attempts are charged.** A lost response may have cost money; the conservative choice is to count it.
- **Token and cost limits use projections.** Stopping before a limit is cheaper than discovering it afterwards.
- **Active and elapsed time are separate.** One measures work, the other staleness.
- **Replay keys cover the entire request.** Drift between what was measured and what runs is made impossible rather than detected.
- **One SQLite connection.** Simplicity over concurrency; the consumer's inspection reads are cheap and rare.
