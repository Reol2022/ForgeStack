# Controlled AI Code Change

## Trigger

需要借助 AI 修改已有代码，且变更必须可审计时。

## Goal

在既定 TaskSpec 和范围内完成可验证的最小改动。

## Inputs

TaskSpec、TaskScope、最小可信上下文、仓库命令和基线状态。

## Preconditions

已知当前 baseline；允许和禁止修改范围已经明确；适用检查可执行或已说明为何不可执行。

## Procedure

1. Understand 当前行为，确认 TaskSpec、Relevant Context Scope 与 Allowed Modification Scope。
2. 检索相关文件、符号、文档和 evidence，控制 Context Budget；遇到冲突或缺失时说明 fallback。
3. 在隔离或可恢复 workspace 中先给出计划，再实施最小修改。
4. 审阅 Git status 与 diff，检查 out-of-scope、untracked、generated、lockfile/manifest 和 conflict marker。
5. 执行适用的 lint、typecheck、test、build 和专项 acceptance；记录 baseline attribution。
6. required manual check 未完成时标为 partial；只有 required evidence 完整才接受。

## Failure Modes

上下文过大；改动越界；只相信“完成”；只运行单一测试；把 context scope 当文件写入权限；忽略基线失败。

## Acceptance Criteria

diff 不越界；所有适用 required checks 有结果；TaskSpec 每条验收均有 evidence；人工项未完成时不会误标 accepted。

## Origin

Derived from Framework Lab's controlled modification / acceptance workflow. It describes a general workflow, not a claim that Framework Lab itself reimplements Coding Agent reasoning.

## Example

为错误分类增加测试和映射，不顺带重构无关 Provider 客户端。

## Related Patterns

- [Task Scope Boundary](../../patterns/task-scope-boundary.md)
- [Context Budget](../../patterns/context-budget.md)
- [Deterministic Acceptance](../../principles/deterministic-acceptance.md)
