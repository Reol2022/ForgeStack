# Debug Production Issue

适用于已上线系统的异常；操作生产环境前必须遵守项目权限和变更流程。

`Triage → Preserve Evidence → Trace → Hypothesize → Reproduce → Fix → Verify → Learn`

1. 记录影响、时间、环境和预期/实际行为，避免收集隐私原文。
2. 用 Trace ID 关联调用链，优先寻找第一个失败边界。
3. 将假设按证据强弱排序，用最小复现验证。
4. 以最小修复解决根因，补回归检查。
5. 验证故障路径与相邻边界，写入 [Debug Report](../templates/debug-report-template.md)。

