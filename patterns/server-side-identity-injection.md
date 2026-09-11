# Server-side Identity Injection

## Context

In a multi-tenant agent system, tools must retrieve data for the authenticated actor without allowing the model to choose the actor.

## Problem

`user_id`, `tenant_id`, and permissions supplied through a prompt, model output, or tool arguments are untrusted. Entry-point authentication alone is insufficient if deeper services query by an unconstrained resource ID.

## Solution

Resolve identity at the trusted request boundary and inject it into a request-scoped execution context. Tools use that context; user-scoped services and queries enforce the same scope again.

```text
Authenticated Request
→ Server resolves identity
→ Request-scoped execution_context
→ Tool
→ User-scoped Service / Query
```

## Why the Model Must Not Provide `user_id`

The model can be influenced by untrusted text and cannot prove ownership. Treating a model-selected identifier as authority creates an insecure direct object reference path.

## Deep Enforcement

- Authenticate at the API or message boundary.
- Store `current_user` or `tenant_id` in an immutable request-scoped context.
- Pass context to tools through dependency injection, not model arguments.
- Apply tenant/user filters in the domain service or ORM query as a second boundary.
- Return “not found” rather than disclosing whether another tenant's object exists.

## Background Tasks and Queues

Serialize a minimal trusted principal or a server-issued job identity when enqueuing work. A worker must re-establish authorization and scope before reading or mutating data; never replay user-supplied identity fields as authority.

## Trade-offs

Request-scoped dependencies make testing and background execution more deliberate. A centralized context is safer but does not remove the need for query-level scope checks.

## Failure Modes

- A new query omits the tenant predicate.
- A tool schema exposes `tenant_id` as model-controlled input.
- A cache key omits tenant scope.
- A background worker loses or trusts an unverified principal.

## Example

`current_user` is resolved from authentication. The server creates `execution_context` with that principal; `get_recent_records` reads the principal from the context and queries only that tenant's records.

## Origin

Derived from engineering experience in GaitLogic Planner.

## Related Patterns

- [Read-only Capability Boundary](read-only-capability-boundary.md)
- [Canonical Source Boundary](canonical-source-boundary.md)
- [Validation Over Trust](../principles/validation-over-trust.md)

## Source Evidence

- `server/api/deps.py`
- `server/api/routes/coach.py`
- `server/agent/schemas.py`
- `server/agent/tools/training_tools.py`
- `server/integrations/activity_sync/facade.py`
