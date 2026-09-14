# Define Safe Task Scope

## Trigger

在允许 AI 或其他执行者修改既有代码前，任务涉及多个模块、存在不应触碰的文件，或需要可审查的最小 diff 时。

## Goal

定义可读上下文范围和可修改范围，并让 out-of-scope change 可被检测。

## Inputs

已确认的 TaskSpec、当前 Git baseline、目标文件/符号、生成物规则、构建与发布约束、风险说明。

## Preconditions

- 工作区与基线版本已识别；重要未提交变更不会被误纳入任务。
- TaskSpec 中的目标、非目标和 acceptance criteria 足够明确；否则先回到 [Task Specification](task-specification.md)。

## Procedure

1. 列出为理解任务必须读取的入口、直接依赖、测试、文档和符号，形成 Relevant Context Scope。
2. 列出允许修改的 path、symbol 或 component；为每项写出与目标的关系。
3. 明确 forbidden scope：无关模块、认证/基础设施、lockfile、manifest、generated/build/vendor 文件、二进制或 submodule 的处理方式。
4. 设定可审查上限，例如最大变更文件数、最大 diff 规模、是否允许 untracked file。
5. 从干净 baseline 创建或选择隔离 workspace；记录基线 commit 和初始 status。
6. 把范围和例外写入 TaskSpec/ChangePolicy，交给执行者前冻结本轮版本。
7. 修改后用 Git status、diff 和 policy 检查实际变化；任何例外先更新范围并复审，再继续。

## Failure Modes

- 把“检索到的文件”误当作“允许写的文件”。
- 忘记 untracked、generated、lockfile、manifest 或 binary 变化。
- 为追求方便给出仓库根目录级 allowlist。
- 只在完成后才发现越界，却把它描述为预防控制。

## Acceptance Criteria

- target files/symbols 与禁止范围可由独立审阅者判断。
- generated/build/vendor 文件的处置明确。
- baseline commit 与初始工作区状态已记录。
- out-of-scope changes 可通过 diff/policy 检出。
- 任何范围扩大有显式理由和复审记录。

## Origin

Derived from Framework Lab's `TaskScope`, `ChangePolicy`, isolated worktree and diff-inspection workflow. Its source implementation detects much of file policy after mutation; use project sandboxing when pre-write enforcement is required.

## Example

为一个解析器增加错误映射：允许改 `parser/` 与对应 tests；禁止修改 package manifest、lockfile、生成目录和部署配置；若发现必须改公共错误类型，先更新 TaskSpec 并重新确认 compatibility constraint。

## Related Patterns

- [Task Scope Boundary](../../patterns/task-scope-boundary.md)
- [TaskSpec Boundary](../../patterns/task-spec-boundary.md)
- [Controlled Code Change](controlled-code-change.md)

