# Writing a Policy

```go
type Policy interface {
    Evaluate(ctx context.Context, req ToolRequest, view RunView) (PolicyDecision, error)
}
```

The policy is called for every tool request after the arguments passed schema validation and before anything executes. It receives the request, including the tool's specification and the parsed arguments, and a read-only view of the run: the run row, every step, and every approval.

## The four answers

| Outcome | Effect |
|---|---|
| `allow` | execute |
| `deny` | a `policy_denied` observation with the reason; counts as a failure; the agent decides again |
| `abort` | the run ends `FAILED` with reason `policy_abort` |
| `require_approval` | the run pauses in `WAITING_FOR_APPROVAL` with an approval row |

Use `deny` for a request the agent could reasonably correct. Use `abort` for a request that shows the run cannot succeed within its rules, such as crossing a hard limit. Use `require_approval` for actions a human must see.

## The default policy

`DefaultPolicy` maps side-effect classes: read-only and local mutations allowed, remote mutations require approval, destructive denied. A class with no mapping is denied. It is a sensible base to wrap: answer the requests your domain knows about, and fall through to it for the rest.

## Approvals

A `require_approval` decision carries three things the runtime stores and hashes together with the exact request:

- `Kind`, a short name such as `publication` or `scope_expansion`;
- `Capability`, JSON describing exactly what would be authorized, such as an artifact id and hash;
- `Presentation`, JSON for the human, such as the branch, base, commit, and changed files.

`NeedApproval` builds the decision and marshals both:

```go
return agentrt.NeedApproval("publication", "publishing needs an operator",
    map[string]any{"artifact": id, "hash": sum},                      // capability
    map[string]any{"branch": branch, "base": base, "files": changed}) // presentation
```

It is named for what a policy does rather than for the `RequireApproval` outcome it carries, and it returns an error for a value that will not marshal, which is better found in the policy than as a corrupt approval row. A nil capability or presentation becomes `{}`. Both enter the hash, so a changed presentation cannot inherit an old approval: what the reviewer was shown is part of what they granted.

Make the capability specific. On resume, the policy is evaluated again; the recorded request executes only if the answer is `allow` or a `require_approval` whose kind and capability match the granted one. A capability that names a hash means a changed artifact can never inherit an old approval.

`DecodePresentation[T]` reads one back:

```go
pres, err := agentrt.DecodePresentation[Publication](approval)
```

It is for a front end that renders the approval and for a consumer that rechecks it before resuming — that the branch is still what it was, say. The error names the approval and what was wrong with it, including the case of an approval with no presentation at all.

## Using the run view

The view lets a policy make stateful decisions without state of its own: count validations to enforce a budget, see whether an expansion was already granted, check which phase the run is in by looking at what has happened. Deriving such facts from the view rather than storing them elsewhere keeps the policy consistent with the log.

## Testing

A policy is a pure function of the request and the view. Construct a `RunView` with the steps and approvals you need and assert the decision. No model, no driver, no store.

## MCP servers

A tool loaded from an MCP server reaches the policy like any other, under its prefixed name, with the schema the operator restricted. The operator's side-effect class is what the policy switches on, and no server chooses its own. See [MCP Tools](MCP-Tools).

## What a policy cannot see

The model's reasoning beyond the recorded `Reason`, and anything outside the run. Domain facts such as file contents or a projected diff come through an interface the consumer supplies to the policy, testable without a model.
