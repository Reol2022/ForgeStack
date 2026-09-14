# Tool Contract Schema Boundary

## Status

Identified / Not Yet Fully Remediated

## Context

一个 agent tool server 已有命名工具、统一结果 envelope、错误代码和 trace，因而很容易被描述为“完整的结构化工具契约”。

## Symptom

工具定义中存在 input/output schema 字段，但注册表主要负责存取；未见每个 tool 的独立 schema 文件以及在调用边界逐一强制的输入/输出 validation。

## Expected

每个对外 tool contract 应能独立描述并验证输入、输出、failure contract、side effect 与 trace policy。

## Actual

Framework Lab 的 tool server 有 10 个结构化工具和统一 `ToolResult`，但 schema 多内联且共享，未知异常还可能压为 `INTERNAL_ERROR`。这是已实现的结构化接口，不是完整 schema-enforced contract。

## Root Cause

“函数有名称和结果对象”被误认为已覆盖 schema ownership、runtime validation 和 error taxonomy。

## Wrong Assumption

只要给工具添加 schema metadata，就自动获得协议边界和可诊断的失败语义。

## Fix Direction

为每个公共 tool 建立独立、版本化 contract；在输入和输出边界运行 validation；保留可操作错误类别；将 trace 的敏感字段与错误信息放在同一 redaction policy 下。

## Verification

审计核对 `ToolRegistry`、server invocation、stdio transport 与 tool tests；未把该 limitation 写成已经修复。

## General Lesson

结构化工具不仅是命名函数。contract、validation、side effect、error 和 trace 共同构成边界。

## Reusable Skill

[Controlled AI Code Change](../../skills/ai-coding/controlled-code-change.md)

## Source Evidence

- `cli/lib/agent-tools.ts#ToolRegistry`
- `cli/lib/agent-tools.ts#AgentToolServer.invoke`
- `cli/lib/agent-tools.ts#serveStdio`
- `test/agent-tools.test.ts`

