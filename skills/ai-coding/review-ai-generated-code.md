# Review AI-Generated Code

## Trigger

AI 或协作者提交了代码 diff，准备合并前。

## Goal

判断改动是否满足规格、边界和工程质量要求。

## Inputs

TaskSpec、diff、测试结果、相关调用链和风险清单。

## Procedure

1. 对照 TaskSpec 检查行为和范围。
2. 追踪受影响的成功、失败和边界路径。
3. 检查错误分类、输入校验、敏感信息和可观测性。
4. 运行或审阅确定性验证；记录问题和接受理由。

## Failure Modes

按代码风格替代行为审阅；忽略失败路径；把生成解释当证据。

## Acceptance Criteria

每项验收有证据，无未解释的范围扩大，关键失败路径有测试或明确风险记录。

## Origin

受控 AI Coding 的通用评审实践。

## Example

确认 ParseError 未被统一映射为 ProviderError，并存在相应测试。

