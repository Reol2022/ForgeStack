# Minimal Context Retrieval

## Trigger

为代码修改、问答或分析准备模型上下文时。

## Goal

按 TaskSpec / TaskScope 提供最小且可信的 Relevant Files、Symbols、Docs 与 Evidence。

## Inputs

TaskSpec、TaskScope、仓库索引、上下文预算、检索证据。

## Preconditions

目标 source version、知识来源和预算单位已知；如果 source 不可验证，必须将其标记为 partial/unknown，而不是作为已验证事实。

## Procedure

1. 从任务提取目标、行为、边界、source version 和待验证问题。
2. 先定位入口、符号和直接依赖，再补充必要文档、测试与受控原始来源。
3. 为候选记录相关理由、source/version、evidence、freshness/status 与冲突。
4. 按 relevance、trust、freshness 和 budget 选择；记录被排除项与缺口。
5. 预算不足时优先保留任务约束和 selected claim 的 evidence/stable reference；必要时提供有边界的 fallback，不发送整个仓库。

## Failure Modes

把整个仓库塞入 Context；按文件大小而非任务相关性选择；无来源地拼接摘要；忽略 stale/commit mismatch；在最终截断中丢掉 evidence。

## Acceptance Criteria

每项上下文可解释且可追溯；预算内覆盖任务关键调用链；无关内容不主导输入；冲突、缺失和 fallback 被明确说明。

## Origin

Derived from Framework Lab's task-aware retrieval, Context v3 and context-budget workflow. It is not limited to vector RAG and does not assume a learned ranker.

## Example

修改接口错误映射时，优先包含入口、错误类型、映射器和相应测试。

## Related Patterns

- [Task-aware Retrieval](../../patterns/task-aware-retrieval.md)
- [Context Budget](../../patterns/context-budget.md)
- [Evidence-backed Knowledge Unit](../../patterns/evidence-backed-knowledge-unit.md)
