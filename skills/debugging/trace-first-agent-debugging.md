# Trace First Agent Debugging

## Trigger

Agent 或 RAG 系统的最终回答异常、不可用或不符合预期时。

## Goal

沿真实调用链定位首个失败边界，而非只猜测最终回答原因。

## Inputs

Trace ID、时间范围、脱敏输入输出摘要、阶段日志、错误分类。

## Procedure

1. 从 Request 开始关联 `Agent → Tool → RAG → LLM → Parse → Validator → Response`。
2. 找到第一个状态异常或输入/输出不一致的阶段。
3. 用最小复现验证假设，区分 Provider、解析、Schema 和业务错误。
4. 修复后验证整个链路，并记录一般教训。

## Failure Modes

只看最终回答；缺少关联 ID；记录原始隐私内容；把相关性误认成根因。

## Acceptance Criteria

有可关联 trace、明确根因与复现；修复验证覆盖原故障路径；数据已脱敏。

## Origin

GaitLogic 的 Agent/RAG 排障实践。

## Example

Provider 正常、Parse 失败时，从 Parse 事件而不是 Provider 健康检查开始修复。

