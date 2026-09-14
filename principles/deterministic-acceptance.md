# Deterministic Acceptance

## Problem

“Agent 说已完成”是执行者的声明，不是工程证据。即使 patch 能编译，也可能越过范围、漏掉任务行为，或把原有失败误判为本次变更造成的问题。

## Principle

任务完成由预先声明的、可复查的验收证据决定，而不是由模型自报、单一测试或代码外观决定。

```text
Agent says Done
→ inspect baseline and diff
→ check allowed scope
→ run applicable deterministic checks
→ evaluate task-level acceptance
→ accept / reject / mark partial
```

## Deterministic Checks and Task Acceptance

Lint、typecheck、unit/integration test、build、`git diff --check` 等检查回答“仓库是否满足某类通用技术约束”。任务级验收回答“这次规格中的行为、边界和不变式是否实现”。两者互补；任何一方都不能替代另一方。

人工或浏览器检查不是失败，也不是通过。它应保持为 `partial` 或 `manual required`，直到有明确的人工结论。

## Failure Modes

- 把所有通过的 regression tests 表述为已完成的真实任务。
- 把通过的 acceptance criteria 数量表述为 distinct tasks。
- 只验证变更后状态，未记录基线失败与归因。
- 用“测试通过”掩盖 out-of-scope diff 或未执行的 required check。
- 将无法自动判断的语义问题伪装成已自动验收。

## Trade-offs

验收需要维护 baseline、命令、环境、任务标准和证据工件，速度也通常低于只让 agent 自评。回报是可复查的接受结论，以及对失败位置的清楚归因。

## Origin

Derived from engineering experience in Framework Lab. It generalized its worktree inspection, change policy, validation phases, and task acceptance; it does not claim a universal test stack.

## Source Evidence

- `cli/lib/task.ts#executePhase`
- `cli/lib/task.ts#evaluateAcceptance`
- `cli/lib/task.ts#closeTask`
- `cli/lib/harness-controller.ts#ExistingValidationService`

## Related Patterns

- [Task Scope Boundary](../patterns/task-scope-boundary.md)
- [Deterministic Validation](../patterns/deterministic-validation.md)
- [Controlled Code Change](controlled-ai-coding.md)

