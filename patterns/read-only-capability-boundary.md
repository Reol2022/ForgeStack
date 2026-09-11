# Read-only Capability Boundary

## Context

An agent needs selected business facts or operations to complete a task, but must not inherit unrestricted access to the application's services or APIs.

## Problem

An implicit “all tools are available” model makes prompt injection, accidental writes, privilege expansion, and review difficult. Prompt wording alone is not an authorization mechanism.

## Solution

Expose a minimal, task-specific capability allowlist. Make capabilities read-only by default; validate every invocation at runtime. A write is a separate, explicit mutation workflow rather than a side effect of ordinary retrieval.

```text
Request intent
→ select allowed capabilities
→ validate input schema and permission
→ execute bounded operation
→ validate output schema
→ return canonical result
```

## Runtime Enforcement

- Register capabilities explicitly with purpose, input/output schema, permission, and timeout.
- Reject unregistered, out-of-scope, or disallowed calls server-side.
- Validate both input and output; require serializable bounded results.
- Record a safe audit event without capturing sensitive payloads.

## Schema Boundary

Schemas constrain shape, not authorization. Authorization, tenant scope, resource ownership, and operation type must be checked independently at the execution boundary.

## Intent / Capability Selection

Select tools from the request's supported intent and policy, not from arbitrary model text. Keep the selected registry request-scoped so cached results and authority do not leak across requests.

## Why Read-only by Default

Read-only is a safety baseline, not a claim that every agent tool must remain read-only forever. It makes common fact-gathering tasks safer and forces a visible decision before introducing mutation.

## Mutation Boundary

For a write, use a separately named and auditable workflow with authorization, deterministic validation, stale-state protection, optional approval, idempotency, and a transaction. See [Proposal Before Mutation](proposal-before-mutation.md).

## Trade-offs

Explicit schemas and registrations create maintenance work. Teams must decide whether a new capability belongs in the agent at all, rather than exposing a convenient service method.

## Failure Modes

- A new capability is registered too broadly or not scoped by intent.
- Tool schemas accept tenant identifiers supplied by the model.
- Execution exceptions are flattened so aggressively that diagnosis loses the failing subsystem.
- A “temporary” write capability bypasses the mutation workflow.

## Example

An assistant may read a current record through `get_current_record`, but cannot update it. It can instead create a validated proposal that an authorized workflow later applies.

## Origin

Derived from engineering experience in GaitLogic Planner.

## Related Patterns

- [Tool Registry](tool-registry.md)
- [Server-side Identity Injection](server-side-identity-injection.md)
- [Proposal Before Mutation](proposal-before-mutation.md)
- [Validation Over Trust](../principles/validation-over-trust.md)

## Source Evidence

- `server/agent/tool.py`
- `server/agent/registry.py`
- `server/agent/tools/factory.py`
