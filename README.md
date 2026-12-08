# Forge Stack

简体中文 · [English](README.en.md)

Forge Stack 是一套基于 Git 和 Markdown 的 **AI 辅助软件工程工具箱**。用它把含糊需求变成可验收的任务，让 Coding Agent 在明确范围内改代码，再用 diff、反例和实际运行结果判断改动能不能接受。

它不是 Agent Framework、自动化开发平台或部署工具。仓库不运行模型、不授予权限、不替你合并或发布代码。你可以用自己的 Coding Agent，也可以直接把这些文档当作人工工作手册。

## 适合解决什么问题

- **不知道从哪改。** 先追当前入口、调用链和数据归属，判断旧报告中的问题是否仍存在，再选最小改动。
- **AI 的 diff 看起来合理，但无法确认。** 按原始需求审实际 diff，用正向和拒绝路径验证。拒绝写入不能只看错误码，还要回读状态。
- **测试绿了，还是不知道能不能上线。** 把实现、隔离验证、部署和真实使用验收分开记录；影响放行的检查器本身也要有独立的正反对照。

## 快速开始

选一个地址克隆，无需安装 Forge Stack：

```sh
# GitHub
git clone https://github.com/Reol2022/ForgeStack.git forge-stack
# 或用 Gitee（任选其一）
# git clone https://gitee.com/Reol2022/forge-stack.git forge-stack
git -C forge-stack rev-parse HEAD
git -C forge-stack status --short
```

在 Coding Agent 中打开**要修改的项目**，不是 Forge Stack。把 Forge Stack 副本中 [`skills/reol-mode/SKILL.md`](skills/reol-mode/SKILL.md) 的完整路径贴进对话，明确让它先读这个文件。若当前会话读不到该路径，就附上文件。这个用法不依赖全局安装、自动加载或斜杠命令。记录 Forge Stack 的提交；如果工作树有改动，也要注明，因为提交号不再代表实际读取的内容。

可以直接从这段开始：

> 先按我给你的路径读取 reol-mode。目标：修正报告将「未观测」写成成功的问题。范围：只查报告生成和对应校验，不改调用方权限或生产配置。验收：成功、失败、未知能被区分，旧报告仍可读。先只读定位现有行为，给出最小方案、反例和验证命令，等我确认再改。

## 按风险选工作方式

| 档位 | 适用场景 | 交付到什么程度 |
| --- | --- | --- |
| **Fast** | 文案、样式、局部且可撤销的小改动 | 窄核对、最小 diff、定向验证。不为小修写一份发布方案。 |
| **Standard** | 普通功能、行为保持型重构、有明确取舍的改动 | 先说明现状、复用点、修改范围和验收，确认后再做。用原始需求与实际 diff 判断是否接受。 |
| **Strict** | 权限、持久化、迁移、外部写入或发布 | 在授权的环境中先跑一条能区分对错的关键反例，修改后复跑并独立复核；缺环境则标阻塞。方案确认不等于生产授权。 |

完整边界以 [reol-mode](skills/reol-mode/SKILL.md) 为准。按影响面和可逆性选档，不按代码行数：改一行归属判断也可能需要 Strict。

一次普通任务可以这样走：

1. 用 [TaskSpec](templates/task-spec-template.md) 记录目标、非目标、必须保留的行为和可观察的验收条件。小任务可以缩成几句。
2. 读一条真实调用链，确认问题还在、哪个模块负责、现有机制能否复用。需要比较架构方案时，再用 [ADR 模板](templates/adr-template.md) 记录会改变交付的取舍。
3. 做最小改动，追踪 diff 中真正影响状态或结果的位置。自己先预测一个反例会怎样，再按[代码审查手册](playbooks/review-ai-generated-code.md)看实际证据。
4. 如实交付：哪条必要验收已跑、结果是什么、什么还没验证。写入或发布报错时先查实际状态，不把超时当作未提交。完成约定验收后停止，无关问题只记录。

跨会话时，用现有任务记录更新 **基线、环境、授权、已验、未验、下一步**，不重复抄整份需求。详见[受控变更](playbooks/controlled-ai-code-change.md)。

## 仓库内容

**RES**（Reol Engineering System）是经过研究与试点整理的个人工程实践体系；**Reol Model** 是其中的工作方法；**reol-mode** 把它变成可明确引用的执行规则。Forge Stack 是承载这些规则和案例的工具箱。方法说明不替代项目自身的规范与权限。

| 入口 | 从这里解决什么 |
| --- | --- |
| [RES 与 Reol Model](docs/reol-model.md) | 人和 Agent 如何分工；哪些做法有案例支持，哪些只是偏好。 |
| [Skills](skills/README.md) · [Playbooks](playbooks/README.md) | 查任务规格、可信上下文、结构化输出、故障追踪，或完整的改动、审查与发布流程。 |
| [Templates](templates/README.md) | 复用任务规格、审计记录、ADR、排障报告等，不另造表格。 |
| [Principles](principles/README.md) · [Patterns](patterns/README.md) | 查可复用的工程判断和设计做法，如证据边界、数据归属与失败恢复。 |
| [Cases](cases/README.md) · [ADRs](adr/README.md) | 看脱敏后的真实案例，以及当时选择某种设计的理由。 |
| [源码阅读](source-reading/README.md) · [Career](career/README.md) | 练习沿调用链读代码、审查 AI 的 diff、现场讲清工程取舍。 |

想直接练一轮，可以用[现场 Vibe Coding 演练](playbooks/vibe-coding-live.md)；涉及高风险交付时，看[集成与发布门禁](playbooks/integration-release-gates.md)，不要把本地绿色测试当成生产放行。

## 已有证据与项目边界

- **阶段归档迁移**：隔离 MySQL 的合法结构和错误列类型区分开。说明检查器也需要独立正反例。
- **Coach 降级路径**：去掉重复执行路径后业务回答一致；有意去掉降级 trace 的错误变体被独立断言拦住。只比对回答文本不足以验收观测行为。
- **本地 A/B 对照**：Fast、Standard 打平；Strict 未形成完整有效主对照。补测和探索性观察没有替代首轮结果。

因此，[Reol Model v0.2](docs/reol-model.md#evidence) 是当前实践基线，不是已证明优于 v0.1 的方法。没有已证实的提效，也没有定版 RES v1.0。Forge Stack 已进入日常维护；机器可读 Skill Registry、Adapter 和自动发布仍不是现有能力，见[路线图](docs/roadmap.md)。

## 贡献、来源与许可

案例来自 GaitLogic 和 Framework Lab。Lauren Tan 的 [PStack](https://github.com/cursor/plugins/tree/dc596cc050ee187d0a3d67360e764e4c8238f543/pstack) 启发了对直接验证与删减冗余规则的重视；本仓库没有打包或复制其文字、Skills 或代码。

欢迎通过[贡献说明](CONTRIBUTING.md)补充可复核、可脱敏的经验。提交前读[开源边界](docs/contribution-boundary.md)，不要加入密钥、生产配置、原始日志或私人数据。仓库采用 [Apache-2.0](LICENSE)。
