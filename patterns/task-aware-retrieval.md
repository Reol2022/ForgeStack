# Task-aware Retrieval

## Context

A coding task asks for more than text similarity: it has a target version, intended behavior, affected symbols, an allowed scope and a validation plan.

## Problem

`query → top-k` can return plausible but stale, out-of-scope or weakly evidenced material. It does not describe why a source is safe to use for the current task.

## Solution

Use TaskSpec and TaskScope as retrieval inputs, then select knowledge with metadata and evidence checks.

```text
TaskSpec + TaskScope + source version
→ candidates constrained by component / symbol / API metadata
→ evidence, status, conflict and freshness checks
→ ranked context and explicit missing items
→ bounded raw-source fallback when permitted
```

The fallback must be source-root/catalog constrained and should return an identifiable excerpt or reference, not arbitrary filesystem content.

## Trade-offs

Task-aware retrieval depends on accurate task parsing and metadata. It can be deterministic and rule-based; do not imply vector ranking, learned scoring or perfect recall where they are not implemented.

## Failure Modes

- Heuristic task parsing selects the wrong component.
- A partial document result hides the need for a better source.
- Commit mismatch or stale evidence is ignored for convenience.
- A retrieval miss is silently filled by a model guess.

## Origin

Derived from Framework Lab's component/API scoped retrieval, quality gate, conflict reporting and raw-source fallback. It is a pattern for coding context, not a promise of universal RAG quality.

## Source Evidence

- `cli/lib/task-context.ts#parseTaskSpec`
- `cli/lib/task-context.ts#createTaskScope`
- `cli/lib/task-context.ts#retrieveTaskKnowledgeCore`
- `cli/lib/component-discovery.ts#ComponentDiscoveryService.discover`

## Related Patterns

- [Context Budget](context-budget.md)
- [TaskSpec Boundary](task-spec-boundary.md)
- [Canonical Source Boundary](canonical-source-boundary.md)

