# Controlled AI Code Change

这是多个 Skill 的编排，不是要求 Framework Lab 或任何单一工具充当 Coding Agent。

## Use Case

需要让 AI 协助修改已有仓库，同时保留最小范围、可追溯上下文和可验证完成标准。

## Flow

```text
Requirement
→ TaskSpec
→ TaskScope + ChangePolicy
→ Minimal Trusted Context
→ Plan
→ Isolated Modification
→ Diff Review
→ Deterministic Checks
→ Task Acceptance
→ Merge / Reject / Partial
```

## Steps

1. 用 [Task Specification](../skills/ai-coding/task-specification.md) 将 request 转成目标、非目标、约束、兼容性、失败行为和 acceptance criteria。
2. 用 [Define Safe Task Scope](../skills/ai-coding/define-safe-task-scope.md) 分开定义 relevant context 与 allowed modification scope，记录 baseline。
3. 用 [Minimal Context Retrieval](../skills/rag/minimal-context-retrieval.md) 组装带来源、版本和预算的 context package；明确冲突、缺失和 fallback。
4. 要求执行者先给出最小修改计划；计划未覆盖 acceptance 或越过范围时回到前两步。
5. 在隔离 workspace 或可恢复分支中执行修改。不要把修改权限从 prompt 推断出来。
6. 审阅 Git status 与 diff；遇到范围扩大先更新规格与 policy，再继续。
7. 用 [Validate AI-modified Workspace](../skills/ai-coding/validate-ai-modified-workspace.md) 执行适用检查和任务级验收。
8. 所有 required evidence 满足才合并；人工项未完成则保留 partial，失败则保留工件并 reject/repair。

## Failure Handling

- **知识缺失或冲突：**查受控原始来源，或停止并请求澄清；不让模型猜测。
- **预算不足：**优先任务直接调用链和 evidence，记录排除项；不要塞入全仓。
- **越界 diff：**拒绝或显式扩展 scope 后重新审阅。
- **基线/环境失败：**与修改后结果分开记录，避免错误归因。
- **自动检查通过但人工项未完成：**状态为 partial，不是 accepted。

## Acceptance

- TaskSpec、scope、context package、diff 和验证结论均可追溯。
- 没有 out-of-scope change、required skipped check 或无证据的“done”。
- 合并决定明确为 accept、reject 或 partial。

## Origin

Derived from Framework Lab's controlled coding workflow, generalized without framework-specific APIs, private source trees or runtime assumptions.

## Related Principles and Patterns

- [Specification First](../principles/specification-first.md)
- [Minimal Trusted Context](../principles/controlled-ai-coding.md)
- [Deterministic Acceptance](../principles/deterministic-acceptance.md)
- [Agent Tool Contract](../patterns/tool-registry.md)

