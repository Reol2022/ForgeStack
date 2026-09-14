# Read Framework Source

目标是理解关键调用链、核心抽象与设计边界，而不是“读完源码”。

`Documentation / Demo → Define Question → Locate Entry Point → Trace One Call Chain → Find Core Data Structure → Run Minimal Example → Debug / Breakpoint → Draw Architecture → Extract Pattern → Write Source Reading Note`

## Steps

1. 从官方文档、最小示例或现有行为定义一个问题，例如“请求如何到达验证器”。
2. 定位入口，沿一条真实 runtime path 追踪；不要从第一行开始通读。
3. 找到承载状态、版本、范围或错误的核心数据结构。
4. 检查 extension point、配置、failure handling、trace 和测试如何约束该路径。
5. 在可行时用最小样例、断点、测试或已保存工件验证理解；无法验证时标 `Not Verified`。
6. 用 [Source Reading Template](../templates/source-reading-template.md) 记录 source evidence、边界、failure/limitation 与可复用 Pattern。

## Failure Modes

- 把 README/feature list 当成 runtime evidence。
- 同时追太多链路，不能回答一个完整问题。
- 只记录成功路径，遗漏 timeout、fallback、scope violation 或 validation failure。
- 从私有代码复制 API、路径或实现细节到可公开知识库。

## Acceptance

读者能够指出入口、关键数据结构、至少一条调用链、一个 failure/limitation 和相应 source evidence；抽取内容可脱离来源项目独立理解。

## Origin

Strengthened from Framework Lab engineering-audit practice. The method is question-driven and evidence-first, not a claim that every framework must be exhaustively read.

## Related Patterns

- [Evidence First](../principles/evidence-first.md)
- [Evidence-backed Knowledge Unit](../patterns/evidence-backed-knowledge-unit.md)
