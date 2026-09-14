# Task Specification

## Trigger

收到“改一下功能”等目标不清或范围不明的开发请求时。

## Goal

产出可执行、可验收的 TaskSpec。

## Inputs

需求描述、相关代码/文档、现有行为、约束和已知风险。

## Preconditions

已识别当前版本和任务所有者；若需求本身尚未确认，先记录未知项，而不是让执行者猜测。

## Procedure

1. Restate Goal 和 Background，区分事实、假设与实现偏好。
2. 写出 Expected Behavior、非目标、兼容性约束和 Failure Behavior。
3. 定义 Allowed Scope 与 Forbidden Scope；读取范围和修改范围分开写。
4. 将每条验收条件转成可观察结果、适用命令或明确人工检查。
5. 标记需确认的缺口；确认后冻结本轮范围、版本和 acceptance。

## Failure Modes

把实现方案当目标；范围未写导致无关重构；验收只写“正常”；把很长的 prompt 误当作完整规格；沿用过期版本的 TaskSpec。

## Acceptance Criteria

TaskSpec 包含目标、行为、非目标、范围、约束、失败行为和验收；允许/禁止范围可判断；验收可由测试、检查或人工审阅验证；未知项被显式保留。

## Origin

Derived from Framework Lab's TaskSpec / TaskScope workflow. Its parser is heuristic, so this Skill requires human review rather than assuming natural language is fully specified.

## Example

“为某接口补充失败分类；仅改适配和错误映射层；不得改变成功响应；以分类测试通过为验收。”

## Related Patterns

- [TaskSpec Boundary](../../patterns/task-spec-boundary.md)
- [Task Scope Boundary](../../patterns/task-scope-boundary.md)
- [Specification First](../../principles/specification-first.md)
