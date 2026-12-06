# Changelog

## v0.1.0 (2026-12-06)

### What's new

- Protocol v1.0 provides a Markdown workspace for agents and human collaborators. A global task index routes each handoff to a chronicle with a current snapshot, human notes and an append-only log. Five evidence labels distinguish verified results, analysis, proposals, failed attempts and missing sources.
- Each task can record the contributing tool, conversation title or first-turn summary, and home-relative transcript path. Routine work uses the global index (L1) and task chronicle (L2). Open the local transcript (L3) only for missing evidence, conflicting accounts or a human request for exact wording.
- English and Simplified Chinese templates include non-destructive entrypoint snippets, a brownfield migration guide and a five-step acceptance check. The guide covers resumed and archived sessions, missing metadata and header-only backfills.
- `llms.txt` and the portable skill guide project setup. The loading matrix lists local transcript locations for Codex, Claude Code, Antigravity and Cursor. Two synthetic ShelfMark tasks illustrate scope review, implementation and an independent relocation audit.

---

### 更新内容

- 协议 v1.0 以 Markdown 支持多个智能体与人工协作。接手方从任务总览定位任务，在档案内查看当前快照、人工批注和只追加的过程日志。五级证据标签区分已验证结果、分析、方案、失败尝试与来源缺口。
- 每份任务可登记参与工具、会话标题或首轮摘要，以及以用户主目录为基准的原件路径。日常接手读任务总览（L1）与任务编年史（L2）。仅在来源缺失、细节冲突或人工要求核对原话时查阅原始会话（L3）。
- 中英文模板包含可追加到现有项目的入口、存量迁移指南和五步验收表。指南说明如何处理会话续写、归档、元数据缺失，以及如何仅回填任务头部。
- `llms.txt` 与可复用技能提供接入指引。加载矩阵列出 Codex、Claude Code、Antigravity 和 Cursor 的本地会话位置，两份虚构的 ShelfMark 任务展示范围评审、实施与迁盘后的独立核验。
