# Retry + Fallback

仅对瞬态、幂等且分类明确的失败重试，例如 Timeout 或可恢复 ProviderError。Parse、Schema 和业务验证失败应返回其原始类别，或进入受控修复流程，不能盲目重试。

Fallback 需要预先定义质量、成本和降级语义，并保留首次失败及最终路径的证据。

