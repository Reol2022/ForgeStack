# Context Budget

## Context

Repositories and framework knowledge usually exceed the useful context window of a coding task. Sending all available material creates noise, stale API exposure and weaker reviewability.

## Problem

An unbounded context collector cannot explain why an item was selected or omitted. A last-minute text truncation can also remove the evidence that made a claim trustworthy.

## Solution

Treat context construction as an explicit selection problem.

```text
Candidate context
→ relevance + trust + freshness priority
→ item / size / example budget
→ selected context package + exclusion manifest
```

Use project-appropriate units—tokens, characters, items, examples or cost—but do not make a model-specific number part of the pattern. Reserve space for task constraints, uncertainty, source references and validation guidance. When the budget is insufficient, drop lower-priority material, state the gap, and offer a controlled source lookup rather than silently expanding context.

## Evidence Retention Rule

Evidence for selected claims should be retained or represented by a stable reference before prose is truncated. If that cannot fit, downgrade the claim or surface the missing evidence; do not present it as equally verified.

## Trade-offs

Selection policy and manifests add implementation work. Too small a budget misses dependencies; too large a budget adds noise. The right budget is task- and system-dependent.

## Failure Modes

- Whole-repository context hides the actual call chain.
- Fixed priority ignores freshness or conflicts.
- Budget overflow silently truncates source evidence.
- “Fallback” returns an unbounded raw file instead of a controlled excerpt.

## Origin

Derived from Framework Lab Context v3. Its implementation used character/item/example limits and recorded rejected items, but could truncate the final Evidence section; that limitation is intentionally preserved here as a warning.

## Source Evidence

- `cli/lib/task-context.ts#buildTaskContext`
- `cli/lib/task-context.ts#retrieveTaskKnowledgeCore`

## Related Patterns

- [Task-aware Retrieval](task-aware-retrieval.md)
- [Evidence-backed Knowledge Unit](evidence-backed-knowledge-unit.md)
- [Minimal Context Retrieval](../skills/rag/minimal-context-retrieval.md)

