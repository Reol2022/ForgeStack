# GaitLogic 工程案例地图

这组笔记从训练管理平台近期开发中抽取工程决策。保留现象、约束、解决方式和证据边界；不复制业务实现、真实训练、对话、部署配置或未经公开的原始工件。

| 遇到的问题 | 先读案例 | 可以带走的判断 |
| --- | --- | --- |
| AI 要改真实记录，又要支持批量和重试 | [审批、版本与执行回执](proposal-approval-and-replay.md) | 审批是对固定内容的授权，不能变成通用写权 |
| 新旧客户端、分支、数据库需要一起升级 | [Beta 集成与客户端降级](beta-integration-and-client-degradation.md) | 先把集成事实、构建证据和发布授权分开 |
| 任务显示成功，用户却没看到最新数据 | [同步状态和数据新鲜度](sync-job-and-freshness.md) | 入队、上游处理、持久化和当前数据水位是不同事实 |
| AI 有历史和知识，却给出了没有事实依据的判断 | [上下文、证据与结论边界](context-and-evidence-boundaries.md) | 历史负责连续性；当前事实和规则负责可采信的判断 |
| 模型响应存在，但界面误报模型不可用 | [生成成功却被标成不可用](successful-generation-misclassified-as-model-unavailable.md) | 分清调用、解析、业务校验和用户提示 |

如何使用：先读一个问题，再跳到对应 Pattern 或 Playbook，最后用[改动审查表](../../templates/ai-change-review-template.md)记录自己的案例。准备面试可直接用[项目表达卡](../../career/project-storytelling/gaitlogic-engineering-stories.md)。
