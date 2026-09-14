# Tool Registry

## Context

Agent 需要调用知识、上下文或验证能力，但任意函数暴露给模型会使权限、失败语义和审计边界模糊。

## Problem

“有名字的函数”不是完整工具合同。调用者仍可能不知道输入是否合法、输出是否可信、失败能否恢复、是否有副作用，以及 trace 是否泄露敏感内容。

## Solution

为每个工具维护显式、版本化的 contract：

```text
Tool Name
+ Purpose / task boundary
+ Input Contract
+ Output Contract
+ Failure Contract
+ Side Effect / permission
+ Validation
+ Trace policy
```

注册表维护发现、选择、替换和 request-scoped exposure；调用边界执行 input/output validation、权限和超时检查；调用后记录安全、可审查 trace。

调用前按 TaskSpec/TaskScope 筛选，调用后记录可审查 trace。read-only 应是常见默认值；任何 write 必须属于独立、明确的 mutation workflow。

注册表降低“任意工具都可调用”的隐式权限风险，并让工具能力可发现、可替换、可测试。

## Trade-offs and Limitations

注册表、schema、错误 taxonomy 和 trace redaction 都需要持续维护。schema 约束 shape，不替代授权和业务 policy。也不要把拥有 schema metadata 误说成已经完成运行时 schema enforcement。

## Failure Modes

- 工具注册过宽，或 TaskScope 被当成唯一授权检查。
- 输入/输出 schema 存在但调用边界没有强制验证。
- 未分类异常被压平，无法定位失败 subsystem。
- trace 清洗参数，却遗漏错误消息或结果中的敏感数据。

## Origin

Derived from Framework Lab's ToolRegistry, AgentToolServer, stdio JSON-lines transport and Tool Trace. That implementation had structured tools and a common result envelope, but not independently schema-enforced contracts for every tool.

## Source Evidence

- `cli/lib/agent-tools.ts#ToolRegistry`
- `cli/lib/agent-tools.ts#AgentToolServer.invoke`
- `cli/lib/agent-tools.ts#serveStdio`
- `test/agent-tools.test.ts`

## Related Patterns

- [Read-only Capability Boundary](read-only-capability-boundary.md)
- [Task Scope Boundary](task-scope-boundary.md)
- [Controlled AI Code Change](../playbooks/controlled-ai-code-change.md)
