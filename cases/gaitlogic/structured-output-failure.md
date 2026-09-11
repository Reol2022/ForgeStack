# Structured Output Failure

## Context

GaitLogic 是跑者训练管理与 AI Coach Agent 项目。本案例仅记录经抽象的结构化输出处理问题。

## Symptom

LLM Provider 已成功返回，但文本不是严格符合预期的纯 JSON；下游 Structured Parser 或 Validator 失败后，对外错误被表示为 `Provider Unavailable`。

## Root Cause

调用链没有把 Provider、Parse、Schema 和业务验证作为独立失败边界，导致下游错误被统一映射为上游 Provider 错误。

## Wrong Assumption

“只要最终结构化结果失败，Provider 一定不可用。”这是错误的；Provider 成功与输出可解析、符合 Schema 或业务规则是不同事实。

## Fix

采用 `LLM Provider → Raw Response → Parse → Schema Validation → Business Validation → Final Result`，保留阶段错误类型并记录 Trace ID 与脱敏摘要。

## General Principle

错误必须在产生它的边界被分类和观测，不能为了统一接口丢失语义。

## Reusable Skill

[Structured Output Reliability](../../skills/agent/structured-output-reliability.md)。

