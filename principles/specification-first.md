# Specification First

## Problem

模糊自然语言请求不是 AI Coding 的执行合同。它会把目标、范围、兼容性和失败处理的决策压力转移给执行者，导致看似合理但不可接受的改动。

## Principle

在修改前写清 Goal、输入、预期行为、允许与禁止范围、约束、失败行为和验收标准。规格应足以让不同执行者得到可比较的结果；不确定处应显式标为待确认，而非隐式猜测。

```text
Natural Language Request
→ TaskSpec
→ Constraints + Scope
→ Acceptance Criteria
→ Execution
```

Prompt Length ≠ Specification Quality。长 prompt 若没有可判断的非目标、边界和完成条件，仍然会把关键判断留给执行者。

## Minimum Questions

- 做什么，以及何种可观察行为应改变？
- 不做什么，哪些兼容性或不变式必须保持？
- 哪些 files/symbols/components 可以读或改，哪些禁止？
- 失败时应如何表现或报告？
- 哪些自动检查、人工检查或证据构成完成？

## Trade-offs and Failure Modes

规格化增加前置沟通和维护成本。常见失败是把实现方案当目标、遗漏 forbidden scope、沿用过期 TaskSpec，或用“正常”充当验收条件。范围发现需要扩展时，应显式更新规格，而不是静默扩大任务。

## Origin

Derived from Framework Lab's TaskSpec/TaskScope workflow, generalized as a cross-project principle. Its concrete parser was heuristic; this principle does not assume automatic specification extraction is reliable.

## Source Evidence

- `cli/lib/task-context.ts#TaskSpec`
- `cli/lib/task-context.ts#parseTaskSpec`
- `cli/lib/task.ts#TaskRecord`

## Related Patterns

- [TaskSpec Boundary](../patterns/task-spec-boundary.md)
- [Task Scope Boundary](../patterns/task-scope-boundary.md)
- [Deterministic Acceptance](deterministic-acceptance.md)
