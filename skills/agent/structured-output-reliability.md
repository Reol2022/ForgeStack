# Structured Output Reliability

## Trigger

Provider 返回成功文本，但 Structured Parser 或下游验证无法接受时。

## Goal

定位失败阶段并返回准确、可观测的错误分类。

## Inputs

Trace ID、脱敏 raw response、目标 Schema、业务规则、Provider 状态。

## Procedure

1. 记录 Provider 调用结果，不提前推断失败来源。
2. 依次执行 Parse、Schema Validation、Business Validation。
3. 为每段记录状态、摘要与错误类型。
4. 原样保留 `ProviderError`、`TimeoutError`、`ParseError`、`SchemaValidationError`、`BusinessValidationError` 的边界。
5. 为失败阶段添加最小回归样例。

## Failure Modes

把所有失败包装为 Provider Unavailable；记录完整敏感 prompt/response；跳过业务验证。

## Acceptance Criteria

每类失败可被区分；trace 能定位阶段；下游失败不会被伪装为 Provider 失败。

## Origin

GaitLogic 的结构化输出故障抽象。

## Example

Provider 返回 200 但文本含非 JSON 前缀时，结果应为 ParseError，而非 ProviderError。

