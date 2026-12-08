# RES 与 Reol Model

**RES**（Reol Engineering System）是个人工程实践体系。**Reol Model** 是其中的工作方法，**reol-mode** 是供 Coding Agent 显式阅读的执行规则。**Forge Stack** 是它们使用的工程工具箱，不是另一个运行时。Skills 解决可重复的具体任务，Playbooks 串起一类工作，Templates 保存必要的规格、取舍和证据。

人决定目标、关键取舍和放行，Agent 负责调查、在授权内实施并提交可复核证据。先从现有代码和真实行为出发，再决定是否有必要添加机制。稳定约束优先放到可执行的边界或回归测试里。没有改变判定的重复防御可以删，独立承担权限、数据或观测职责的检查不能删。

## 在哪找规则

- [reol-mode](../skills/reol-mode/SKILL.md) 管 Fast、Standard、Strict、确认和结束条件：小修不走重流程，普通开发保留人确认，高风险用可判别的反例先取证。
- [受控变更](../playbooks/controlled-ai-code-change.md) 和 [TaskSpec](../templates/task-spec-template.md) 管目标、范围、验证与换手；有副作用的操作结果不明时，先核实实际状态，再决定是否重试。
- [源码走读](../playbooks/read-framework-source.md) 和 [ADR 模板](../templates/adr-template.md) 管架构取舍。先沿一条真实链路追到数据归属，只有会改变方案的决策才值得单独记录。
- [代码审查](../playbooks/review-ai-generated-code.md) 和[发布门禁](../playbooks/integration-release-gates.md) 管独立证据与放行。人可以亲自预测一个反例的结果、复跑一次关键检查，再接受 Agent 的改动。必要时验证检查器本身。

## Evidence

- **阶段归档迁移门禁**：隔离 MySQL 证明等价默认值能通过、错误列类型会被拒绝。由实际契约确定正反例，不以检查器自己的输出定义通过。
- **Coach 降级重构**：合并重复执行路径后回答一致；去掉降级 trace 的隔离对照被独立断言拒绝。只比较业务文本会漏掉可观测性退化。
- **工作流 A/B**：Fast 和 Standard 打平；Strict 的执行中断与原始夹具缺陷导致没有完整有效主对照。补测没有替代首轮；也没有真人协作或总体提效证据。

当前采用 **Reol Model v0.2**，不是 RES v1.0，也不是普遍优于 v0.1 的结论。先方案再确认是个人使用偏好；六字段换手和前置验证的净成本继续观察。默认多 Agent、自动发布和全任务严格 TDD 暂缓。下一次自然发生的高风险任务再补证，不为了证明方法有效而制造任务。

来源：个人工程审计与项目试点；参考 Lauren Tan 的 [PStack](https://github.com/cursor/plugins/tree/dc596cc050ee187d0a3d67360e764e4c8238f543/pstack) 对真实执行、验证器和减法的实践。这里仅归纳相应经验，不移植其实现或声称其机制是 Forge Stack 原创。
