# Task Specification

## Trigger

收到“改一下功能”等目标不清或范围不明的开发请求时。

## Goal

产出可执行、可验收的 TaskSpec。

## Inputs

需求描述、相关代码/文档、现有行为、约束和已知风险。

## Procedure

1. 写出 Goal 和 Background，区分事实与假设。
2. 列出 Inputs、Expected Behavior、Allowed Scope、Forbidden Scope 和 Constraints。
3. 将每条验收条件转成可观察结果或命令。
4. 标记需确认的缺口；确认后冻结本轮范围。

## Failure Modes

把实现方案当目标；范围未写导致无关重构；验收只写“正常”。

## Acceptance Criteria

TaskSpec 包含上述字段，允许/禁止范围可判断，验收可由测试、检查或人工审阅验证。

## Origin

Framework Lab 的 TaskSpec / TaskScope 工作流。

## Example

“为某接口补充失败分类；仅改适配和错误映射层；不得改变成功响应；以分类测试通过为验收。”

