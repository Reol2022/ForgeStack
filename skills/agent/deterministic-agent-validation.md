# Deterministic Agent Validation

## Trigger

Agent 生成会影响安全、业务规则或状态的建议/动作时。

## Goal

将 Agent 提案限制在确定性规则允许的范围内。

## Inputs

Proposal、输入上下文、规则/Policy、Validator、拒绝后的处理策略。

## Procedure

1. 把 Agent 输出解析为明确的候选结构。
2. 运行 Schema、规则和 Policy 校验。
3. 通过则接受；拒绝则返回可解释原因，不执行动作。
4. 记录判定和规则版本；为关键规则写测试。

## Failure Modes

仅靠 prompt 约束；Validator 含模糊判断；拒绝后仍执行副作用。

## Acceptance Criteria

非法候选无法通过；合法候选有可重复结果；拒绝原因可定位到规则。

## Origin

GaitLogic 的 Agent 安全与业务正确性实践。

## Example

模型提出的计划先经过规则检查，只有满足政策约束才进入下一步。

