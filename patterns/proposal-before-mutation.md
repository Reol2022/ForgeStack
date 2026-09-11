# Proposal Before Mutation

## Context

An AI system can suggest a state change, but the change affects a user, tenant, financial record, plan, policy, or other high-impact resource.

## Problem

Model-generated text and system execution are often accidentally coupled. Between generation and execution, authorization can change, the target can be modified, approval can be duplicated, or a partial write can fail.

## Solution

Separate suggestion from execution. Persist or materialize a proposal, validate it, obtain required human or policy approval, then re-read and revalidate current state immediately before a transactional apply.

```text
AI Suggestion
→ Proposal
→ Validation
→ Human / Policy Approval
→ Re-read Current State
→ Revalidate
→ Transactional Apply
→ Version / Audit
```

## Stale Proposals

A proposal is a statement about a snapshot, not a perpetual command. Store a version, precondition, or digest; reject or regenerate it when relevant current state differs.

## Concurrent Changes

At apply time, lock or use optimistic concurrency on the relevant resources. Revalidate after acquiring the current state, not only when the proposal was created.

## Duplicate Approval and Idempotency

Give approval and apply operations stable identifiers. A second approval must return the recorded outcome or a safe conflict, never reapply the mutation.

## Transaction Rollback and Versioning

Perform the final mutation, version/audit write, and status transition in one transaction where feasible. On failure, rollback and retain enough status to diagnose or safely retry.

## Trade-offs

The workflow adds state, latency, and approval UX. It is appropriate for consequential writes, not necessarily for harmless drafts or ephemeral UI suggestions.

## Failure Modes

- Applying a proposal without re-reading current state.
- A stale or cross-tenant proposal is approved.
- Resume/approval is processed twice.
- Audit/version write is outside the mutation transaction.
- Approval is treated as proof that authorization still holds.

## Example

An assistant proposes a configuration change. A policy approves it. The apply service loads the latest configuration, verifies the proposal preconditions and actor scope, then writes the change and audit version atomically.

## Origin

Derived from engineering experience in GaitLogic Planner. A workflow engine may implement this pattern, but no particular framework is required.

## Related Patterns

- [Validation Over Trust](../principles/validation-over-trust.md)
- [Server-side Identity Injection](server-side-identity-injection.md)
- [Read-only Capability Boundary](read-only-capability-boundary.md)

## Source Evidence

- `server/services/adaptive_plan_proposal_service.py`
- `server/adaptive_workflow/graph.py`
- `server/services/adaptive_plan_approval_service.py`
- `tests/test_adaptive_plan_hitl.py`
