# Controlled AI Coding

AI 可以协助理解、生成和解释，但不能自行扩大范围或成为验收者。受控 AI Coding 把 AI 放在可观察、可限制和可验证的工程链中：

```text
Requirement → Specification → Scope → Trusted Context
→ Controlled Modification → Diff → Validation → Acceptance
```

Context 的目标不是最大化信息量，而是提供当前任务所需的**最小可信集合**：相关、可追溯、足够新鲜，并受预算控制。More Context ≠ Better Context。

将任务写成可检查的规格，限制可修改范围，审阅 diff，并以适用的 lint、typecheck、测试、构建和 task-level acceptance 等确定性证据决定是否接受。

适用于代码变更、有安全或业务约束的 AI 辅助任务；不意味着拒绝 AI，而是明确其责任边界。

## Trade-offs

上下文选择、范围策略、隔离 workspace 和验收工件都会增加流程成本。它们不能替代工程判断，也不等于具备完整 sandbox；但能使范围扩大、证据缺失和未完成人工检查可见。

## Origin

Derived from Framework Lab's controlled coding workflow. Framework Lab can supply knowledge, context, tool interfaces, worktree support and validation to an external Coding Agent; it is not described here as a replacement Coding Agent.

## Source Evidence

- `cli/lib/task-context.ts#buildTaskContext`
- `cli/lib/task.ts#prepareTask`
- `cli/lib/harness-controller.ts#ExistingValidationService`

## Related Patterns

- [Context Budget](../patterns/context-budget.md)
- [Task Scope Boundary](../patterns/task-scope-boundary.md)
- [Deterministic Acceptance](deterministic-acceptance.md)
