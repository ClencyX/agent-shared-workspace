# Changelog

## v0.2.0 (2026-12-06)

### What's new

- Protocol v1.2 defines three levels of context. Use the global index and task chronicle for handoffs. Consult the original local session only to resolve an evidence gap, conflicting details or a human request for exact wording.
- Both template kits now include a session index with tool, UI title or first-turn summary, and a home-relative path. The migration guides cover resumed and archived sessions, missing metadata and header-only backfills.
- The loading matrix documents common local transcript locations for four agents. Two ShelfMark tasks demonstrate synthetic pointers.

---

### 更新内容

- 协议 v1.2 明确三级上下文。日常接手只读任务总览和任务编年史，遇到来源缺失、细节冲突或人工要求核对原话时才按需查原始会话。
- 中英文模板新增工具、会话标题或首轮摘要、主目录相对路径三列索引。迁移指南补充续写、归档、缺项标记和只改头部的回填校验。
- 加载矩阵列出四种工具的常见本地会话位置，两份 ShelfMark 任务展示合成路径。

## v0.1.0 (2026-12-06)

### What's new

- **Protocol v1.0 & Bilingual Templates (`template/en/`, `template/zh-CN/`)**: Introduced the zero-dependency `.Shared Workspace/` Markdown blackboard protocol with non-destructive `AGENTS.snippet.md` thin-pointer mounting, multi-task chronological routing (`TASK-000` bootstrap + `TASK-001..N`), two-zone read/write isolation (mutable top *Current State Snapshot* + immutable bottom *Chronological Append-Only Process & Discovery Log*), five-level evidence tagging (`[Verified Fact]`, `[Finding / Analysis]`, `[Proposed / Hypothesis]`, `[Failed Attempt / Pitfall]`, `[Missing Source / To Verify]`), and supreme `[Human Note]` override priority.
- **Brownfield Project Migration & Cross-Agent Acceptance (`MIGRATION_AND_ACCEPTANCE.md` / `存量项目接入与迁移指南.md`)**: Added a structured historical session archaeology guide for ongoing mid-flight projects—enforcing read-only source protection, earliest-timestamp task ordering, disk-verified evidence grading, and a 5-step cross-agent acceptance checklist.
- **AI Self-Bootstrap & Portable Skill (`llms.txt`, `AGENTS.md`, `skills/shared-workspace/SKILL.md`)**: Added standard `llms.txt` 4-step self-bootstrap instructions for external AI agents, dual-role repository `AGENTS.md` guidelines, and a reusable `SKILL.md` package compatible with OpenAI Codex, Google Antigravity, Claude Code, and Cursor.
- **Synthetic Multi-Agent Walkthrough (`examples/synthetic-project/`)**: Included the `ShelfMark` end-to-end example demonstrating cross-vendor scope review (`Codex` proposal -> `Antigravity` read-only critique -> `[Human Note]` decision -> `Codex` 10-minute implementation) and independent SHA-256 workspace relocation auditing.
- **Empirical Loading Boundaries & Ecosystem Landscape (`docs/`)**: Documented honest host auto-loading boundaries across mainstream coding agents (`docs/AGENT_LOADING_MATRIX.md`), a respectful pattern-level architectural comparison (`docs/LANDSCAPE_AND_REFERENCES.md`), and open community templates for protocol feedback and sharing similar projects.

---

### 更新内容

- **协作协议 v1.0 与中英双语开箱即用模板包（`template/zh-CN/`、`template/en/`）**：首次发布零外部依赖的 `.Shared Workspace/` 本地 Markdown 共享黑板协议，包含无损挂载宿主规则的 `AGENTS.snippet.md` 极简薄指针、多任务时间正序路由（`TASK-000` 初始化与 `TASK-001..N`）、单任务档案上下两区读写物理隔离（顶部可演进「当前状态快照」+ 底部严格按时间正序只追加「任务全过程与发现日志」）、阻断跨模型幻觉传染的五级证据标签（`[已验证事实]`、`[调研/分析发现]`、`[待确认方案/假设]`、`[失败尝试/避坑]`、`[来源缺失/待核实]`）以及最高优先级的 `【人工批注】` 机制。
- **存量中途项目考古迁移与五步联调验收（`存量项目接入与迁移指南.md` / `MIGRATION_AND_ACCEPTANCE.md`）**：内置面向半路接入存量项目的历史会话回填规范，严格约束原业务文件只读保护、按首次创建时间正序编号、磁盘实况交叉核验防幻觉，以及第二智能体五步联调验收表。
- **外部 AI 寻址自举地图与标准技能封装（`llms.txt`、`AGENTS.md`、`skills/shared-workspace/SKILL.md`）**：提供遵循 `llms.txt` 规范的外部 AI 四步安全自举指令、区分“来访参考 AI”与“仓库维护 AI”的双角色 `AGENTS.md` 手册，以及适配 OpenAI Codex、Google Antigravity、Claude Code、Cursor 的标准 `SKILL.md` 技能包。
- **脱敏合成跨智能体实战演示样本（`examples/synthetic-project/`）**：提供虚构桌面工具 `ShelfMark` 的完整多回合接力档案，直观演示“异构模型防过度设计只读审查收敛 + 10 分钟接棒落地”与“跨盘搬迁后异构模型独立 SHA-256 哈希对账”两大高价值场景。
- **加载边界实测矩阵与开放生态互鉴（`docs/`）**：在 `docs/AGENT_LOADING_MATRIX.md` 中诚实披露各主流编程 Agent 的自动加载前提与一行口令兜底方案；在 `docs/LANDSCAPE_AND_REFERENCES.md` 中以不点名的抽象架构模式客观对比技术取舍，并配备低门槛 Issue 模板公开征集协议改进意见与社区同类优秀项目参考。
