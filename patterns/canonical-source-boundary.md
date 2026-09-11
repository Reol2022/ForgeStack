# Canonical Source Boundary

## Context

Agents consume business facts, retrieved knowledge, caches, and model output. These representations have different freshness, authority, and integrity properties.

## Problem

A retrieval result, vector payload, cache entry, or LLM output is easy to use as if it were the final truth. That can turn approximate search results, stale copies, or generated claims into authoritative data.

## Solution

Declare a canonical source for each fact class and restore or verify against it before presenting a result as evidence or executing a decision.

### Business Fact

```text
Database / Domain Service
→ Schema-validated Tool Result
→ Agent
```

The agent receives bounded, schema-validated facts from a domain service. Its narrative cannot silently replace those facts.

### Knowledge Evidence

```text
Vector Search
→ Stable ID
→ Canonical Corpus Restore
→ Evidence
→ LLM
```

The vector index selects candidates; a stable identifier restores canonical, versioned content. The model cites bounded evidence rather than treating similarity payload as proof.

## Why This Boundary Matters

```text
Vector Store ≠ Canonical Knowledge Store
LLM Output ≠ Canonical Business Fact
```

This prevents the search layer from becoming an accidental system of record and makes evidence validation possible.

## Version Consistency

Store stable IDs, content hashes, and version metadata. Index build and corpus publication should be coordinated; a missing or mismatched restore is an explicit retrieval failure, not an invitation for the model to fill gaps.

## Trade-offs

The pattern adds lookup latency, manifests or catalogs, and index/corpus synchronization work. It is less useful for intentionally ephemeral, non-authoritative search snippets.

## Failure Modes

- Index references content no longer present in the canonical corpus.
- A cache key or index omits version/tenant context.
- Search metadata is exposed as evidence without restore.
- The LLM invents a citation ID or copies unavailable content.

## Example

A search backend returns a document chunk ID and score. The application loads that ID from a versioned corpus, verifies its hash/status, creates an evidence reference, and only then provides an excerpt to the model.

## Origin

Derived from engineering experience in GaitLogic Planner.

## Related Patterns

- [Read-only Capability Boundary](read-only-capability-boundary.md)
- [Validation Over Trust](../principles/validation-over-trust.md)
- [ADR-0002: Keep Canonical Knowledge Outside the Vector Store](../adr/ADR-0002-keep-canonical-knowledge-outside-vector-store.md)

## Source Evidence

- `server/agent/knowledge_references.py`
- `server/agent/validator.py`
- `server/knowledge_retrieval/retriever.py`
- `server/knowledge_retrieval/vector_stores/qdrant.py`
