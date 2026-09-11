# Controlled AI Code Change

## Context

Framework Lab 面向 Coding Agent 提供框架知识、TaskSpec、TaskScope、任务感知检索、Context Budget、Tool Registry、受控修改与自动验收。本案例不将其描述为重新实现 Coding Agent。

## Symptom

“帮我改一下这个功能”一类请求缺少范围和验收，AI 即使给出看似合理的改动，也难以判断是否可接受。

## Root Cause

任务没有被翻译为可执行的 Goal、Inputs、Expected Behavior、Allowed Scope、Forbidden Scope、Constraints 和 Acceptance Criteria。

## Wrong Assumption

“更长的 Prompt 会自然带来更好的代码。”任务规格和可靠上下文缺失时，长 Prompt 不能替代工程边界。

## Fix

先形成 TaskSpec 与 TaskScope；按任务检索最小可信上下文；实施后审阅 diff 并执行 lint、typecheck、test、build 和专项验收。

## General Principle

AI Coding 质量首先受任务规格、范围控制和确定性验收影响。

## Reusable Skill

[Task Specification](../../skills/ai-coding/task-specification.md) 与 [Controlled AI Code Change](../../skills/ai-coding/controlled-code-change.md)。

