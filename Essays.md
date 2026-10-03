# Essays

Short pieces on the design ideas behind agent-runtime, for engineers
deciding whether to trust an agent to touch a real system. Each one stands
on its own, assumes no knowledge of this repository, links every claim to
the code or the test that makes it true, and ends with what it does not
claim.

1. [The model asks, the runtime decides](Essay-The-Model-Asks-the-Runtime-Decides):
   why permissions live in a policy written as code outside the model, and
   how that policy fails closed.
2. [An approval is a hash, not a yes](Essay-An-Approval-Is-a-Hash-Not-a-Yes):
   an approval bound to the exact request and to what the operator was
   shown, and checked again before it is used.
3. [Charge for what you cannot see](Essay-Charge-for-What-You-Cannot-See):
   how limits on model calls, tokens, and spend hold when a request's
   outcome is unknown.
4. [The tables are the state, the events are the explanation](Essay-The-Tables-Are-the-State-the-Events-Are-the-Explanation):
   an audit log written in the same transaction as the state, and what such
   a record can prove.
5. [When the runtime does not know, a person decides](Essay-When-the-Runtime-Does-Not-Know-a-Person-Decides):
   crashes, the run lease, and why an interrupted side effect waits for an
   operator instead of running twice.
6. [Tools from someone else's server](Essay-Tools-from-Someone-Elses-Server):
   MCP tools classified by the operator, pinned by hash, and the limit of
   what pinning covers.

The same essays are in the repository under [`docs/essays`](https://github.com/joeylking/agent-runtime/tree/main/docs/essays).
Where a test is named, [docs/status.md](https://github.com/joeylking/agent-runtime/blob/main/docs/status.md) lists it beside the
control it verifies.
