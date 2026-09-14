# Evidence-backed Knowledge Unit

## Context

Reusable engineering knowledge is often built from source code, documentation, examples and prior analysis. A text chunk can help retrieval, but it does not necessarily say what claim it supports or whether it is current.

## Problem

Without stable identity and source binding, summaries drift from code, citations break, and a retrieval result is mistaken for a verified fact.

## Solution

Store reusable knowledge as a structured unit with at least:

```text
claim or capability
+ source evidence
+ source/version/commit identity
+ metadata and confidence/status
+ stable ID and lifecycle information
```

Use a retrieval chunk as a transport or ranking unit when useful. Restore or validate the knowledge unit and its evidence before treating a claim as trusted context.

## Why It Is Not Only a Chunk

Chunks optimize local recall. Knowledge units optimize reuse, versioning, provenance, conflict handling and review. One knowledge unit may create several retrieval chunks; several chunks may support one claim.

## Trade-offs

Evidence metadata, source hashes and lifecycle state require maintenance. Multiple knowledge representations must have a declared canonical relationship, otherwise the system creates two competing truths.

## Failure Modes

- A summary outlives the commit or source it described.
- Evidence path/hash no longer restores.
- A selected knowledge item loses its evidence during context compaction.
- Card-like and reconciled knowledge stores diverge without a lifecycle rule.

## Origin

Derived from Framework Lab's evidence-bearing KnowledgeCard model and its newer reconciled component knowledge path. The two paths coexist there, so this pattern explicitly requires a canonical relationship rather than assuming one.

## Source Evidence

- `cli/lib/knowledge.ts#EvidenceRef`
- `cli/lib/knowledge.ts#validateEvidence`
- `cli/lib/knowledge.ts#KnowledgeCard`
- `cli/lib/task-context.ts#retrieveTaskKnowledgeCore`

## Related Patterns

- [Evidence First](../principles/evidence-first.md)
- [Canonical Source Boundary](canonical-source-boundary.md)
- [Task-aware Retrieval](task-aware-retrieval.md)

