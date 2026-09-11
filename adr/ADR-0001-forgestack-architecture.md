# ADR-0001: ForgeStack Architecture

## Status

Accepted, 2026-09-11.

## Context

ForgeStack 需要长期沉淀软件工程与受控 AI Coding 经验，但 v0.1 不应引入 Web、服务、数据库、RAG、MCP、Agent、CLI、搜索或自动生成平台。

## Decision

以 Markdown 目录作为 Canonical Source，按 Principle、Pattern、Skill、Playbook、Case、ADR 和 Template 分层组织；仅使用 Git 提供版本化与协作基础。

## Alternatives Considered

立即构建知识库网站或 RAG；单一长文档；绑定某个 AI 工具的专有格式。

## Rationale

Markdown 可审查、可链接、可迁移且维护成本低。分层使真实案例能够逐步抽象为可执行资产，同时不锁定模型或厂商。

## Consequences

初期发现和检索依赖目录与链接，自动化较少；未来可增加机器可读元数据或 Adapter，但它们不能取代 Markdown Canonical Source。

## Validation

v0.1 验证目录、内部链接、内容最低数量、敏感信息边界和 Git 可追踪性。

