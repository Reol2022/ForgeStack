# Evidence First

## Problem

AI summary、retrieval result 和工程结论都可能过期、失真或脱离来源。没有版本和可恢复来源的“引用”不足以让读者判断可信度。

## Principle

主张与证据分开记录，并尽可能形成可追溯链：

```text
Claim
→ Evidence
→ Source
→ Version / hash / scope
```

工程结论可指向复现步骤、trace、日志摘要、测试、diff、源码或文档。AI summary 不是 source；retrieval result 也不自动等于事实。证据不足时，结论保持为假设、partial 或 Not Verified。

## Practical Rule

为可复用知识保存稳定 identity、来源类型、版本/commit、必要 metadata 和 evidence reference。把 retrieval 当成候选选择层；在向 agent 或人呈现“已验证”主张前，恢复或校验 canonical source。

## Costs and Failure Modes

Evidence First 需要维护 metadata、source version、stale state、hash 和 broken reference。常见失败包括：摘要比源码活得更久、索引指向失效证据、context compaction 丢掉 evidence，或把 similarity score 当成真实性。

## Origin

Derived from Framework Lab's evidence-bearing knowledge and context workflow, generalized without framework-specific content.

## Source Evidence

- `cli/lib/knowledge.ts#EvidenceRef`
- `cli/lib/knowledge.ts#validateEvidence`
- `cli/lib/catalog.ts#scanCatalog`
- `cli/lib/task-context.ts#buildTaskContext`

## Related Patterns

- [Evidence-backed Knowledge Unit](../patterns/evidence-backed-knowledge-unit.md)
- [Canonical Source Boundary](../patterns/canonical-source-boundary.md)
- [Task-aware Retrieval](../patterns/task-aware-retrieval.md)
