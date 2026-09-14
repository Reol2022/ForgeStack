# TaskSpec Boundary

## Context

自然语言请求可能包含目标、实现偏好、隐含约束和未知项，但它本身不是可执行合同。AI 若直接把它当作修改指令，通常会自行补全范围和验收。

## Problem

同一个 request 会被不同执行者理解为不同任务，且检索、计划、修改和验收使用的边界不一致。

## Solution

在执行前把 request 归一为一个版本化的 TaskSpec。TaskSpec 是检索、范围定义、计划、验证和验收共享的输入，而不是某个 agent 的私有 prompt。

一个通用 TaskSpec 至少应明确：

- Goal 和待改变的可观察行为；
- 非目标与兼容性约束；
- 相关 files、symbols、components 或 APIs；
- allowed 和 forbidden modification scope；
- 失败行为与风险；
- 可自动或人工检查的 acceptance criteria；
- 来源版本、未知项和需确认假设。

```text
Natural-language request
→ TaskSpec
→ retrieval / scope / plan / validation
→ acceptance evidence
```

## Incomplete or Stale Spec

未知项应显式保留，不由 agent 静默猜测。源码、依赖或任务目标变更后，应重新确认 TaskSpec 的版本、范围和验收，而不是复用旧 prompt。

## Trade-offs

规格化增加前置沟通和记录成本。它不替代设计判断，也不会自动保证实现正确；它让判断和缺口可审查。

## Failure Modes

- 把实现方案误写成唯一目标。
- 未写 forbidden scope，导致“顺手重构”。
- TaskSpec 含有旧 commit、旧 API 或未确认假设。
- 将 prompt 很长误当作规格完整。

## Origin

Derived from Framework Lab's task parsing and controlled task workflow. Its concrete parser is heuristic; this pattern does not imply that automatic task parsing is sufficient.

## Source Evidence

- `cli/lib/task-context.ts#TaskSpec`
- `cli/lib/task-context.ts#parseTaskSpec`
- `cli/lib/task.ts#TaskRecord`

## Related Patterns

- [Task Scope Boundary](task-scope-boundary.md)
- [Task-aware Retrieval](task-aware-retrieval.md)
- [Specification First](../principles/specification-first.md)

