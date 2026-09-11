# Minimal Context Retrieval

## Trigger

为代码修改、问答或分析准备模型上下文时。

## Goal

按 TaskSpec / TaskScope 提供最小且可信的 Relevant Files、Symbols、Docs 与 Evidence。

## Inputs

TaskSpec、TaskScope、仓库索引、上下文预算、检索证据。

## Procedure

1. 从任务提取目标、边界和待验证问题。
2. 先定位入口、符号和直接依赖，再补充必要文档与测试。
3. 为每项上下文记录相关理由与来源。
4. 超出预算时按直接性和证据强度裁剪，并明确缺口。

## Failure Modes

把整个仓库塞入 Context；按文件大小而非任务相关性选择；无来源地拼接摘要。

## Acceptance Criteria

每项上下文可解释；预算内覆盖任务关键调用链；无关内容不主导输入。

## Origin

Framework Lab 的 Task-aware Retrieval 与 Context Budget 思路。

## Example

修改接口错误映射时，优先包含入口、错误类型、映射器和相应测试。

