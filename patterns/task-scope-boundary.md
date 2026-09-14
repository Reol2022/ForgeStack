# Task Scope Boundary

## Context

AI-assisted coding needs two different boundaries: what information is relevant to read, and what files or symbols are permitted to change.

## Problem

Treating retrieval relevance as modification permission lets an agent infer authority from context. Conversely, a file allowlist alone may omit the symbols, tests and documentation needed to make a safe change.

## Solution

Model the boundaries separately and connect both to the same TaskSpec.

```text
TaskSpec
├─ Relevant Context Scope: packages, components, symbols, docs, source version
└─ Allowed Modification Scope: allowed/denied paths, generated files,
   lockfiles, manifests, file count and diff-size limits
```

Validate the modification boundary against the actual diff. Keep generated/build/vendor output explicit: ignore it deliberately, forbid it, or include it as an expected artifact—never leave it implicit.

## Trade-offs

Fine-grained scopes take time to prepare and may need revision when investigation reveals a legitimate dependency. A scope change should be recorded and approved, not silently expanded.

## Failure Modes

- Using a context scope as an authorization policy.
- Detecting out-of-scope changes only after mutation and calling that prevention.
- Forgetting untracked files, binary output, manifests, lockfiles or submodules.
- Allowing a broad directory because symbols were not resolved.

## Origin

Derived from Framework Lab's separate `TaskScope` and `ChangePolicy` structures. In that implementation, file policy is principally diff-time detection; it is not a complete write-time sandbox.

## Source Evidence

- `cli/lib/task-context.ts#TaskScope`
- `cli/lib/task-context.ts#createTaskScope`
- `cli/lib/task.ts#ChangePolicy`
- `cli/lib/task.ts#evaluateChangePolicy`

## Related Patterns

- [TaskSpec Boundary](task-spec-boundary.md)
- [Read-only Capability Boundary](read-only-capability-boundary.md)
- [Deterministic Acceptance](../principles/deterministic-acceptance.md)

