# Controlled AI Code Change

## Trigger

需要借助 AI 修改已有代码，且变更必须可审计时。

## Goal

在既定 TaskSpec 和范围内完成可验证的最小改动。

## Inputs

TaskSpec、TaskScope、最小可信上下文、仓库命令和基线状态。

## Procedure

1. Understand 当前行为，确认 TaskSpec 与 TaskScope。
2. 检索相关文件、符号、文档和证据，控制 Context Budget。
3. 先给出计划，再实施最小修改。
4. 审阅 diff，执行 lint、typecheck、test、build 和专项验收。
5. 记录未覆盖风险，只有验证通过才接受。

## Failure Modes

上下文过大；改动越界；只相信“完成”；只运行单一测试。

## Acceptance Criteria

diff 不越界；所有适用检查通过；TaskSpec 每条验收均有证据。

## Origin

Framework Lab 的 Controlled Modification / Automated Acceptance 工作流。

## Example

为错误分类增加测试和映射，不顺带重构无关 Provider 客户端。

