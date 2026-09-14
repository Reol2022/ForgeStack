# Validate AI-modified Workspace

## Trigger

AI 或其他自动化执行者提交了代码修改，或声称任务已经完成。

## Goal

基于可复查证据，把结果标为 accepted、rejected 或 partial，而不是接受自报结论。

## Inputs

TaskSpec、ChangePolicy、baseline commit/status、modified workspace、项目可用命令、task-level acceptance criteria。

## Preconditions

- 已知哪些检查对该项目适用；没有 lint/typecheck 的项目不应伪造这些步骤。
- 基线状态和既有失败已记录，避免错误归因给本次修改。

## Procedure

1. 检查 Git status、changed/untracked files 与 baseline；保存 diff/patch 的可复查引用。
2. 对实际 diff 执行 allowed/denied path、文件数、diff size、lockfile/manifest、generated/binary/submodule/conflict-marker policy。
3. 执行适用的格式、lint、typecheck、unit/integration tests、build、静态安全检查或部署前检查。
4. 执行任务级 acceptance：预期文本/导出/行为、HTTP 或 UI 检查、兼容性和非目标不变式。
5. 对每个失败记录命令、环境、输出摘要、证据与 baseline attribution；不要只保存“failed”。
6. required automated check 失败时 reject；required manual check 未完成时标为 partial；全部 required evidence 满足后才 accept。
7. 记录未覆盖的风险和人工结论；接受后再进入合并流程。

## Failure Modes

- 将 regression suite 通过等同于任务完成。
- 将 acceptance criteria 数量等同于完成任务数。
- 忽略基线失败、超时或 skipped check。
- 只执行一项检查，或在越界 diff 上运行测试后仍接受。
- 自动检查无法评估语义，却被标成 passed。

## Acceptance Criteria

- 工作区 diff 与 policy 的结论可追溯。
- 所有适用且 required 的自动检查都有状态和证据。
- task-level acceptance 与通用 regression checks 分开报告。
- manual/browser/custom 项未确认时不会标为 accepted。
- 结论为 accept、reject 或 partial，且原因可解释。

## Origin

Derived from Framework Lab's `ExistingValidationService`, verification phases and acceptance documents. The workflow is general: select only checks applicable to the target repository.

## Example

修改 API error mapping 后，先确认只改允许目录，再运行项目提供的 typecheck、相关 tests 和 build；最后验证旧成功响应未变化。若浏览器检查未完成，即使所有自动检查通过也记录为 partial。

## Related Patterns

- [Deterministic Acceptance](../../principles/deterministic-acceptance.md)
- [Task Scope Boundary](../../patterns/task-scope-boundary.md)
- [Review AI-Generated Code](review-ai-generated-code.md)

