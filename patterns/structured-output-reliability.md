# Structured Output Reliability

将 `Provider → Raw Response → Parse → Schema Validation → Business Validation → Final Result` 分为独立边界。每一段记录 Trace ID、阶段、脱敏输入输出摘要和错误类别。

至少区分 `ProviderError`、`TimeoutError`、`ParseError`、`SchemaValidationError`、`BusinessValidationError`。下游解析或验证失败不得改写成 Provider Error；否则重试、告警和排障都会指向错误位置。

