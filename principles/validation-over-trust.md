# Validation Over Trust

概率模型产生的结果默认不应被直接视为可信业务事实。结构合法并不等于事实正确、安全合规或具有执行权限；关键业务系统应使用确定性代码重新验证模型输出。

## Problem

模型可以生成看似合理、且满足 JSON Schema 的内容，但它不知道当前授权、最新状态、领域不变量或副作用后果。把它的输出直接当作命令，会把不确定性传递到业务状态。

## Principle

把模型输出当作 proposal，而不是事实或授权。验证应贴近风险，并由确定性代码在实际执行边界完成。

## Why

Schema Validation 只证明数据形状；Business Validation 才检查事实来源、范围、业务规则、授权和当前状态。两者不能互相替代。

## Recommended Architecture

```text
LLM Proposal
→ Structured Parsing
→ Schema Validation
→ Business Validation
→ Authorization / Policy
→ Optional Human Approval
→ Side Effect
```

## What LLM Should Do

- 生成解释、候选方案或受限的结构化 proposal。
- 选择已授予的 capability，并引用稳定 evidence identifier。
- 在信息不足时承认限制，而不是补造事实。

## What Deterministic Code Should Do

- 解析和验证 schema。
- 从 canonical source 读取事实，检查 tenant scope、policy 和业务不变量。
- 为高影响动作执行 approval、并发重验证、事务和审计。

## Failure Modes

- 将 schema-valid 输出误认为业务正确。
- 由 prompt 或 tool argument 提供授权主体。
- 在审批与执行之间使用已过期的 proposal。
- 因 fallback 成功而掩盖最初的验证失败。

## Trade-offs

分层验证增加 schema、规则和测试维护成本，也会提高交互延迟；换来的是可解释、可审计且可撤销的风险边界。

## Example

模型建议修改一个计划。系统先把建议保存为 proposal，验证项目范围和约束；批准前重新读取当前版本并再次验证；只有在单个事务中通过后才写入，同时留下版本记录。

## Origin

Derived from engineering experience in GaitLogic Planner. The principle has been generalized and does not include domain rules.

## Related Patterns

- [Read-only Capability Boundary](../patterns/read-only-capability-boundary.md)
- [Proposal Before Mutation](../patterns/proposal-before-mutation.md)
- [Canonical Source Boundary](../patterns/canonical-source-boundary.md)

## Source Evidence

- `server/agent/validator.py`
- `server/services/plan_adjustment_validation_service.py`
- `server/services/adaptive_plan_approval_service.py`
