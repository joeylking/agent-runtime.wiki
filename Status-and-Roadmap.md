# Status and Roadmap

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
- An OpenTelemetry exporter for the event log.

## Not planned

Multi-agent orchestration, a planning language, prompt templates, memory or retrieval, a multi-provider abstraction, a service mode, a user interface, and an MCP adapter. Each would be added when a consumer demonstrates the need and not before.

## How changes happen

A requirement arrives from a consumer. The abstraction that meets it is added with a test and a status row. Speculative abstractions are refused.
