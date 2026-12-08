# Controlled AI Code Change

这是多个 Skill 的编排，不是要求 Framework Lab 或任何单一工具充当 Coding Agent。

## Use Case

需要让 AI 协助修改已有仓库，同时保留最小范围、可追溯上下文和可验证完成标准。

## Steps

先按 [reol-mode](../skills/reol-mode/SKILL.md) 选风险档位。Fast 不走下方完整流程。

1. 用 [Task Specification](../skills/ai-coding/task-specification.md) 将 request 转成目标、非目标、约束、兼容性、失败行为和 acceptance criteria。
2. 用 [Define Safe Task Scope](../skills/ai-coding/define-safe-task-scope.md) 分开定义 relevant context 与 allowed modification scope，记录 baseline。
3. 用 [Minimal Context Retrieval](../skills/rag/minimal-context-retrieval.md) 组装带来源、版本和预算的 context package；明确冲突、缺失和 fallback。
4. 依所选档位完成实现前的取证与确认；计划漏掉验收或越界，先修订任务规格。
5. 在已授权的隔离 workspace 或可恢复分支中实施。
6. 审阅 Git status 与 diff；遇到范围扩大先更新规格与 policy，再继续。
7. 用 [Validate AI-modified Workspace](../skills/ai-coding/validate-ai-modified-workspace.md) 执行适用检查和任务级验收。
8. 所有 required evidence 满足才合并；人工项未完成则保留 partial，失败则保留工件并 reject/repair。

## 日常执行与分工

- **我决定**：什么算正确、什么不做、哪些地方必须保持兼容，以及哪些操作需要另行批准。
- **AI 加速**：定位文件和调用链、提出可能原因、准备最小 diff 和测试。引用源码和命令输出，不把模型的自我总结当作证据。
- **我复核**：对照原始规格、实际 diff 和验证证据，说明为什么接受或拒绝修改。

配套：[变更审计记录](../templates/ai-change-review-template.md)、[现场演练](vibe-coding-live.md)、[发布门禁](integration-release-gates.md)。

## 从源码探索到任务交接

开工用 [TaskSpec](../templates/task-spec-template.md) 记录目标、范围和验收，回答「要做什么」。跨会话、换环境或临近发布时，在同一任务记录更新交接：**基线、环境、授权、已验（附证据）、未验、下一步**。只补状态和证据引用，不复写需求、不新建表；执行关键操作前重新核对可能变化的状态。

示例：[订单查询练习](../cases/ai-coding/order-query-review-drill.md)。重复的工程约束见[最小工程环境](ai-coding-harness.md)。

## Failure Handling

- **知识缺失或冲突：**查受控原始来源，或停止并请求澄清；不让模型猜测。
- **预算不足：**优先任务直接调用链和 evidence，记录排除项；不要塞入全仓。
- **越界 diff：**拒绝或显式扩展 scope 后重新审阅。
- **基线/环境失败：**与修改后结果分开记录，避免错误归因。
- **副作用结果不明：**失败或超时不等于没有写入。先在授权范围内用回执、版本或只读回查确认实际状态，再决定重试、恢复还是继续；仍不明时不重复写入或回滚。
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

