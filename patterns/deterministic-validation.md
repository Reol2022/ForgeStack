# Deterministic Validation

把 LLM 输出视为 Proposal：`LLM Proposal → Deterministic Validator → Rule / Policy Check → Accept / Reject`。模型适合生成候选与解释；权限、边界值、状态机和业务不变量必须由可测试的确定性规则决定。

验证器应返回具体拒绝原因，避免把“拒绝”伪装为模型不可用。

