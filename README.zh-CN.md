# Forge Stack

[English](README.md)

Forge Stack 是一套基于 Git 和 Markdown 的 AI 辅助软件工程工具箱：定义任务、限制变更、审查 diff、验证结果。它让开发者和 Coding Agent 按同一套边界协作；不运行 Agent、不部署代码，也不授予权限。

能编译的补丁未必解决了问题。把范围、反例和验收证据留在任务旁，方便别人核对究竟改对了什么。

## 从一个任务开始

```sh
git clone https://gitee.com/Reol2022/forge-stack.git
git -C forge-stack rev-parse HEAD
```

在 Coding Agent 中打开要修改的项目，把 Forge Stack 本地副本中的 [`skills/reol-mode/SKILL.md`](skills/reol-mode/SKILL.md) 完整路径交给它，明确要求先读再做。如果 Agent 无法读取该路径，就附上文件。这种用法不需要安装，也不依赖斜杠命令。记录 Forge Stack 的提交，并用 `git -C forge-stack status --short` 检查是否有本地改动，避免把提交号当成工作树的精确规则版本。

例如：

> 先读我给出的 reol-mode 文件。这个报告把未观测的检查写成了成功。找出当前源码、应遵守的契约，以及能区分通过、失败和未知的例子。先只读，说明最小改法和验证方式，确认后再修改。

小且可逆的改动选 **Fast**；普通功能需要人确认方案时选 **Standard**；迁移、权限、外部写入等高风险任务选 **Strict**。具体边界以模式文件为准。按任务选用[受控变更](playbooks/controlled-ai-code-change.md)、[AI 代码审查](playbooks/review-ai-generated-code.md)或[发布门禁](playbooks/integration-release-gates.md)。范围需要写清时，从 [TaskSpec](templates/task-spec-template.md) 开始。

## 内容放在哪里

| 区域 | 用途 |
| --- | --- |
| [RES 与 Reol Model](docs/reol-model.md) | 个人工程实践体系和当前工作方法。 |
| [Skills](skills/README.md) | 按需引用的工程能力，包括显式启用的 Coding Agent 工作模式 reol-mode。 |
| [Playbooks](playbooks/README.md)、[Templates](templates/README.md) | 针对任务的操作手册和可复用的记录。 |
| [Principles](principles/README.md)、[Patterns](patterns/README.md) | 稳定的工程判断和可复用的设计。 |
| [Cases](cases/README.md)、[ADRs](adr/README.md) | 脱敏案例及架构取舍的理由。 |
| [Source reading](source-reading/README.md)、[Career](career/README.md) | 源码阅读方法、审查演练和面试材料。 |

## 证据与边界

先查现状，再动手。能保护实际行为的规则要保留；不能改变结果的重复代码可以删。负责放行的检查器也需要验证：正确能通过，真正错误会被拒绝。

Reol Model v0.2 是当前实践基线，未证明优于 v0.1。[两次试点](docs/reol-model.md#evidence)支持了具体的验证做法；本地 A/B 中 Fast、Standard 打平，Strict 未形成完整有效主对照。没有已证实的效率提升，也没有定版 RES v1.0。另见[路线图](docs/roadmap.md)和[贡献规则](CONTRIBUTING.md)。

## 来源与许可

案例来自 GaitLogic 和 Framework Lab。Lauren Tan 的 [PStack](https://github.com/cursor/plugins/tree/dc596cc050ee187d0a3d67360e764e4c8238f543/pstack)启发了对直接验证和删除冗余规则的重视；本仓库没有打包或复制 PStack 的文字、Skills 或代码。Forge Stack 采用 [Apache-2.0](LICENSE)。
