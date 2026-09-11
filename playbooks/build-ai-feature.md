# Build AI Feature

适用于包含模型调用但有明确产品/工程边界的功能。

`Understand → Specify → Scope → Retrieve Context → Plan → Implement → Validate → Review → Accept`

1. Understand：收集现状与用户目标，区分证据和假设。
2. Specify：以 [TaskSpec](../templates/task-spec-template.md) 写目标、约束和验收。
3. Scope：确定允许文件、禁止改动和风险。
4. Retrieve Context：用最小可信上下文支撑计划。
5. Plan / Implement：优先最小可验证改动。
6. Validate：分离 Provider、解析、Schema、业务验证；关键约束使用确定性 Validator。
7. Review / Accept：审阅 diff，执行适用的 lint、typecheck、test、build 和验收。

只有验收证据完成后才将功能视为完成。

