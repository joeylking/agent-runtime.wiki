# Interruption and Reconciliation

## The problem

A process dies while a step is executing. The tool may have done nothing, part of its work, or all of it. The runtime cannot know, because side effects live outside it. Re-executing would risk doing the work twice; assuming success would risk claiming work that never happened.

## What the runtime does

`Resume` on a run found `RUNNING` with a step in flight:

1. marks the run `INTERRUPTED` and the step `interrupted`, with an `interrupted` observation, and writes both events;
2. calls the consumer's `Reconcile` function with the run view;
3. acts on the answer.

| Outcome | Effect |
|---|---|
| `continue` | the loop proceeds with the next decision; the agent sees the interrupted observation |
| `completed` | the interrupted operation had already succeeded; the run completes with the given result |
| `waiting` | the run must wait for an approval again |
| `conflict` | external state contradicts the record; the run fails with `reconcile_conflict` and the detail |

Without a `Reconcile` function, the runtime marks the step interrupted, which counts as a failure observation, and continues the loop. That is correct only when no tool has side effects that outlive the process.

## What the consumer does

The consumer journals each side effect before it starts, with enough identity to recognize its result: a hash of the before and after states, a marker in a remote object, a deterministic id. Reconciliation reads the journal and the world and decides. It never re-runs an action because a journal row says it was in progress; it finishes from the journal when the world matches, restores when nothing happened, and reports a conflict when neither.

Repo Steward's manifest promotions, proposal commits, and publications are worked examples; see its [Reliability and Recovery](https://github.com/joeylking/repo-steward/wiki/Reliability-and-Recovery) page.

## Testing

Fault points compiled in under a build tag let a test build a binary, kill it at a chosen point, run `Resume`, and assert the outcome. The runtime's own test drives a resume with a scripted reconciliation for each outcome.
