# Framework Knowledge Refresh

## Use Case

框架源码、文档或版本变化后，需要刷新供 AI 使用的工程知识，同时保留旧知识为何仍有效、已过期或需要重学的证据。

## Scope and Limitation

这是一个**命令/流程驱动**的 playbook，不假定存在自动 Git polling、网站 change detection 或自动重建。若没有可靠的 source/version input，应停止而不是宣称知识已经新鲜。

## Steps

1. 固定待比较的 source version：commit/tag/package version、文档 snapshot 或内容 hash；记录 canonical source 与时间。
2. 采集当前 source/docs catalog，保留路径、hash、source type、采集失败和 partial result。
3. 重新抽取与任务有关的 symbols/components/configuration，记录 parser diagnostics 和未解析内容。
4. 比较旧/新 snapshot：文件、public API、symbols、examples、docs 和 evidence refs 的变化。
5. 为每个知识单元决定 carry forward、stale、retire 或 relearn；不要把“未检查”当作仍然有效。
6. 重建或更新 canonical knowledge/index，并验证 stable IDs、hash、source version 和 evidence restore。
7. 用代表性任务检查 retrieval/context：确认 stale item 被过滤、冲突可见、fallback 有边界。
8. 发布 freshness report，包含 source version、变更摘要、未解决 provider failure、未覆盖知识和回滚/恢复路径。

## Required Skills

- [Read Framework Source](read-framework-source.md)
- [Minimal Context Retrieval](../skills/rag/minimal-context-retrieval.md)
- [Validate AI-modified Workspace](../skills/ai-coding/validate-ai-modified-workspace.md)（若刷新会修改受控工件）

## Failure Handling

- docs provider 失败或仅 partial：记录 source quality，不将其升级为权威事实。
- commit/hash mismatch：阻断发布或降级为 stale。
- 证据引用无法 restore：标记受影响 unit，不用模型摘要填补。
- index 更新失败：保留旧 canonical snapshot，禁止只更新检索层。

## Acceptance

- 每个已发布 knowledge unit 均能关联 source/version/evidence 状态。
- stale、carry、retire、relearn 的判定有可审查依据。
- retrieval/context regression 覆盖至少一组代表性任务。
- 报告明确自动化程度和未解决的 freshness 风险。

## Origin

Derived from Framework Lab's catalog/symbol snapshots, version diff and knowledge-impact workflow. Its audited implementation is Level B: it supports impact and refresh planning but does not provide a complete automatic update chain.

## Source Evidence

- `cli/lib/catalog.ts#scanCatalog`
- `cli/lib/symbols.ts#extractSymbols`
- `cli/lib/docs.ts#DocsProvider`
- `cli/lib/version.ts`

