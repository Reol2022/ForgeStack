# Acceptance Metric Ambiguity

## Status

Identified / Not Yet Fully Remediated

## Context

工程报告同时出现 regression tests、task acceptance criteria、distinct tasks 和 experiment trials 时，读者容易把它们压缩成一个“AI 完成了多少任务”的数字。

## Symptom

“18 real tasks accepted” 被当作可复用结论，但审计证据显示：一个受控任务工件有 18 条自动验收通过、总计 19 条且仍有人工检查；另有 18 次 Mock experiment trials。它们不是同一度量单位。

## Expected

报告应分别说明：distinct tasks、automated criteria、manual criteria、regression tests、experiment trials、runtime 与 baseline。

## Actual

历史描述将不同数字并列，容易被扩大为“18 个真实 Coding Agent 任务已接受”或“数百个测试等于数百个任务”。

## Root Cause

没有将 evaluation schema 的单位和结论状态作为公开报告的必填字段。

## Wrong Assumption

通过的 criterion 数量、测试 assertion 数量和实验 trial 数量可以互换。

## Fix Direction

输出分层指标表：

```text
distinct task → acceptance criteria → automated/manual status
regression suite → executed tests/assertions → environment
experiment → trials → runtime → outcome
```

并在 summary 中只使用对应层级的名词。

## Verification

审计核对了 Framework Lab 的 task acceptance 工件和已提交测试日志；没有将其重述为实时运行结果或真实任务成功率。

## General Lesson

AI coding 的评估首先需要可信度量单位。没有单位和证据的“大数字”不是可靠能力声明。

## Reusable Skill

[Validate AI-modified Workspace](../../skills/ai-coding/validate-ai-modified-workspace.md)

## Source Evidence

- `frameworks/<framework>/tasks/<task-id>/` (private source path generalized)
- `test-full.log`
- `CHANGELOG.md` (historical version claims)
