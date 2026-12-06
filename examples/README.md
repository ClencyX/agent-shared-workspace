# Synthetic Multi-Agent Walkthrough: `ShelfMark` / 合成多智能体实战演示样本

> **100% Synthetic Example / 纯虚构脱敏工程样本**
> `ShelfMark` is a fictional open-source offline bookmark & full-text archive desktop utility created specifically to demonstrate how heterogeneous AI coding agents collaborate, challenge over-engineering, and cross-audit each other inside `.Shared Workspace`.
> `ShelfMark`（本地离线书签与全文归档小工具）是一个专为演示本协议而构建的虚构开源工程样本，旨在直观展示异构编程智能体（如 `Codex` 与 `Antigravity`）与人类开发者如何在 `.Shared Workspace` 上跨会话无缝接力、相互制衡与交叉验证。

---

## What This Example Demonstrates / 本示例展示的两大高价值场景

### Scenario 1: Scope-Creep Peer Review & 10-Minute Zero-Re-explanation Handoff
**场景一：异构 Agent 方案防扩大化审查与 10 分钟无缝接力实现**
File: [`TASK-001_local_search_engine_selection.md`](./synthetic-project/.Shared%20Workspace/tasks/TASK-001_local_search_engine_selection.md)

1. **Turn 1 (`Codex` — Proposal)**: Drafts an ambitious benchmark plan evaluating **6 embedded vector databases** plus an ONNX cross-encoder reranking pipeline (`~130 MB` model weights), properly labeled as `[Proposed / Hypothesis]`.
   - `Codex` 起草本地检索选型，铺开了 6 种嵌入式向量数据库与重排模型评测计划，并按协议标记为 `[Proposed / Hypothesis]`（待验证假设）。
2. **Turn 2 (`Antigravity` — Read-Only Peer Review)**: Enters in strict **read-only mode (zero source code edits)**, inspects `pyproject.toml` and `AGENTS.md` constraints, and posts a `[Finding / Analysis]` flagging **Scope Creep**: for a 10,000-bookmark offline utility, bundling native C++/Rust vector wheels and ML weights breaks zero-dependency portability while hurting exact code-token recall. Recommends converging on Python stdlib `SQLite FTS5 + BM25`.
   - `Antigravity` 以**只读审查模式（零业务代码改动）**进场，基于项目约束发出 `[Finding / Analysis]` 预警：针对 1 万条书签规模引入重型向量库属于典型的过度设计（Scope Creep），建议收敛为 Python 标准库内置的 `SQLite FTS5 + BM25` 单一管线。
3. **Turn 3 (`User` — Binding Decision)**: Leaves a concise `[Human Note]` in the top override section approving `SQLite FTS5 + BM25`.
   - 人类维护者在任务顶部写入 `[Human Note]` 一锤定音，批准 `SQLite FTS5` 方案并砍掉外部向量依赖。
4. **Turn 4 (`Codex` — Fresh Session Handoff)**: Launches a brand-new session **without re-explaining background in chat**, reads `INDEX.md` -> `TASK-001`, implements `src/shelfmark/search_fts.py` with **42 passing unit tests** (`[Verified Fact]`), and records a Windows NTFS SQLite WAL file-lock gotcha under `[Failed Attempt / Pitfall]` so future agents never repeat it.
   - `Codex` 在全新会话中**零重复背景解释**直接读档接棒，完成 `src/search_fts.py` 实现并通过 42 项单元测试（更新为 `[Verified Fact]`），同时如实记录一条 Windows 文件句柄锁死踩坑记录（`[Failed Attempt / Pitfall]`）供后续会话避坑。

---

### Scenario 2: Cross-Drive Relocation with "One Executes + Another Independently Audits via SHA-256"
**场景二：跨盘/目录迁移时“一方执行 + 另一方独立 SHA-256 交叉审计”**
File: [`TASK-002_workspace_relocation_audit.md`](./synthetic-project/.Shared%20Workspace/tasks/TASK-002_workspace_relocation_audit.md)

1. **Turn 1 (`Antigravity` — Inventory & Execution)**: Before moving the workspace from `C:\Workspaces\shelfmark` to `D:\Workspaces\shelfmark`, inventories path-coupled files (catching hardcoded interpreter paths embedded inside Windows `.venv\Scripts\*.exe` launchers), copies clean project files, rebuilds `.venv` from lockfile, and passes `118` unit tests.
   - 项目跨盘搬迁时，`Antigravity` 先盘点路径耦合项（识别并规避 Windows 下直接拷贝 `.venv\Scripts\*.exe` 仍指向旧盘解释器的隐蔽陷阱），完成克隆、重建 `.venv` 与测试自检。
2. **Turn 2 (`Codex` — Independent Read-Only Cryptographic Audit)**: Enters in a separate read-only session, computes **SHA-256 digests** across all `47` project and `.Shared Workspace` files between source and target drives, verifies `0` unexpected byte differences and `0` residual `C:\Workspaces\shelfmark` path strings, and signs off before the old folder is deleted.
   - `Codex` 在独立会话中只读进场，对新旧目录全部受控源文件与任务文档执行 **SHA-256 哈希交叉复核**及残留路径扫描，确认零意外差异后闭环签字。

---

The example index is L1. The two task chronicles are L2. Their header rows illustrate L3 using fictional titles and paths. 本示例的会话标题与路径均为虚构，阅读演示只需总览与任务档案。

## Recommended Reading Order / 推荐阅读顺序

1. [`synthetic-project/AGENTS.md`](./synthetic-project/AGENTS.md) — See how existing project build/test rules coexist non-destructively with a thin `.Shared Workspace` pointer. / 查看宿主项目原有构建测试规范如何与 `.Shared Workspace` 薄指针无损共存。
2. [`synthetic-project/.Shared Workspace/INDEX.md`](./synthetic-project/.Shared%20Workspace/INDEX.md) — The global routing dashboard (`TASK-000`, `TASK-001`, `TASK-002`). / 全局任务路由看板。
3. [`synthetic-project/.Shared Workspace/tasks/TASK-001_local_search_engine_selection.md`](./synthetic-project/.Shared%20Workspace/tasks/TASK-001_local_search_engine_selection.md) — 4-turn heterogeneous design debate, human decision, implementation, and Windows pitfall log. / 4 回合选型收敛与无缝接力全记录。
4. [`synthetic-project/.Shared Workspace/tasks/TASK-002_workspace_relocation_audit.md`](./synthetic-project/.Shared%20Workspace/tasks/TASK-002_workspace_relocation_audit.md) — Cross-drive migration + independent SHA-256 verification. / 跨盘迁移与独立哈希交叉审计全记录。
