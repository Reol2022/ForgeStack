# ADR-0002: Keep Canonical Knowledge Outside the Vector Store

## Status

Accepted

## Context

Knowledge retrieval needs vector similarity and filtering metadata, while evidence also needs stable content, versioning, integrity checks, and a clear source of truth. A vector index is optimized for retrieval, not necessarily for canonical document stewardship.

## Decision

The vector store serves as a retrieval index. It may contain vectors, stable identifiers, and necessary filtering metadata. Canonical content remains in an independent, versioned, verifiable knowledge source. Retrieval returns identifiers; the application restores canonical content before creating evidence for an agent or user.

## Alternatives Considered

1. **Vector store stores complete content.** Simple retrieval response, but duplicates the canonical corpus and broadens sensitive content exposure.
2. **Relational database plus vector extension.** Can unify operations and transactions, but may impose operational or scaling constraints and still requires a canonical-content policy.
3. **Raw document runtime parsing.** Minimizes indexed copies, but raises latency and makes stable chunk identity and version control harder.
4. **Separate canonical corpus plus vector index.** Chosen approach; adds synchronization work in exchange for an explicit truth boundary.

## Rationale

Stable IDs, hashes, and versions let the application verify what a retrieval result refers to. The index can be rebuilt or replaced without changing the canonical corpus, and evidence can be traced to a controlled content version.

## Consequences

- An additional restore lookup is required after search.
- Publication must coordinate corpus, manifest, and index versions.
- Missing, stale, or mismatched canonical content is a retrieval failure that must be surfaced safely.
- This is not universally optimal: small, non-sensitive applications may reasonably choose a simpler store-of-record design.

## Validation

- Index payload contains stable IDs and filtering metadata, not the sole copy of canonical content.
- Every retrieved evidence item restores to a known canonical version and passes hash/status checks.
- Rebuild, rollback, and missing-content scenarios are tested.
- The agent cannot present an invented ID as verified evidence.

## Origin

Derived from engineering experience in GaitLogic Planner.

## Source Evidence

- `server/knowledge_retrieval/vector_stores/qdrant.py`
- `server/knowledge_retrieval/retriever.py`
- `server/knowledge_retrieval/index_service.py`

## Related Patterns

- [Canonical Source Boundary](../patterns/canonical-source-boundary.md)
- [Validation Over Trust](../principles/validation-over-trust.md)
