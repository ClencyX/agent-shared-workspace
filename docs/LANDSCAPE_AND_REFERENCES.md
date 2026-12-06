# Architectural Landscape & Community References
# 跨 Agent 上下文架构流派对比与社区参考收录

> **Respectful Engineering Perspective / 开放互鉴与工程谦逊声明**
> Cross-session and multi-agent state management is a rapidly evolving space where thoughtful engineers have explored diverse designs. **There is no single architecture that wins every scenario**—every design trades off installation ceremony, schema strictness, auditability, and scale. Below, we compare **abstract architectural patterns** objectively so you can choose (or combine!) what fits your workflow best, followed by an open community directory where anyone is welcome to share inspiring projects and alternative approaches.
> 跨会话与多智能体上下文管理是一个正在快速演进的工程领域，不存在包打天下的“唯一最优解”——不同技术流派本质上是在**部署门槛、结构化约束、人类可读可审计性、检索规模**之间做出的理性工程取舍。本文第一部分仅按**抽象技术架构模式**温和、客观地探讨各流派的最佳适用场景与取舍边界；第二部分真诚邀请全球开发者共同收录任何优秀的同类项目、技术文章或替代方案。

---

## Part 1: Abstract Architectural Patterns Compared
## 第一部分：常见跨 Agent 上下文管理抽象架构模式对比

### Pattern 1: MCP / Local Database Memory Servers
**模式一：MCP / 本地数据库记忆服务模式**

- **Core Mechanism / 核心机制**:
  Runs a persistent local daemon, embedded SQLite/graph/vector database, or Model Context Protocol (MCP) server that exposes structured `remember` / `recall` / `search` tools to connected agents across sessions.
  在本地或服务端运行常驻记忆进程、向量/图数据库或 MCP 服务，向各编程 Agent 暴露语义检索、实体关系写入与跨会话召回工具接口。
- **Where It Shines / 最适合的场景**:
  - Long-horizon personal or org-wide knowledge bases spanning **hundreds of sessions or multiple unrelated repositories**.
    跨越数百个历史会话、跨多个独立代码库的长期个人偏好或团队知识库沉淀。
  - Fuzzy semantic recall when neither the user nor the agent knows which historical task or file holds a past clue.
    当用户与 Agent 均不确定历史线索位于何处、需要依赖语义相似度进行模糊召回时。
- **Engineering Trade-Offs / 工程取舍**:
  - Requires configuring and maintaining runtime processes/MCP registrations across every participating agent client.
    需要在每个参与协作的异构 Agent 客户端中分别配置并维护服务进程或工具连接。
  - Database-backed state is less transparent to inspect in a standard code editor or `git diff`, and semantic top-k retrieval without explicit epistemic tiers can accidentally surface stale hypotheses as current truth.
    二进制/数据库状态难以直接用普通编辑器一眼审阅或通过 `git diff` 逐行复核；若缺乏严格的证据分级，向量检索可能将早期未验证的旧设想与最新已验证事实混杂召回。

---

### Pattern 2: Single-File Overwritten Context Summaries
**模式二：单文件覆盖式动态摘要模式**

- **Core Mechanism / 核心机制**:
  Maintains one (or two to three) fixed Markdown files in the project root—such as an active context summary or rolling progress board—that the agent rewrites and condenses at the end of every session.
  在项目目录中维护单个或少数几个固定名称的 Markdown 状态文件，由 Agent 在每轮工作结束时直接覆盖重写最新摘要。
- **Where It Shines / 最适合的场景**:
  - Solo developers using **a single coding agent** on linear, small-to-medium projects with minimal ceremony.
    单人配合单一 Agent 推进线性、中小型任务，追求极致轻量与最少文件数。
- **Engineering Trade-Offs / 工程取舍**:
  - **Lossy Overwrite ("Summary Drift")**: Repeated LLM summarization gradually erases subtle failure root causes, rejected design branches, and exact benchmark numbers—causing later sessions to re-attempt already-failed ideas.
    **覆盖式失真（Summary Drift）**：多轮大模型重写压缩极易丢失“为什么某条路走不通”的踩坑细节与被否决方案边界，导致后续会话反复重踩旧坑。
  - **Single-File Contention**: Mixing unrelated workstreams in one overwritten summary inflates prompt tokens and creates edit conflicts when multiple tasks progress in parallel.
    多个独立议题挤在同一个覆盖式文件中，既浪费无关上下文 Token，也容易在并行推进时产生互相覆盖。

---

### Pattern 3: Structured JSON / PRD Atomic Task Trees
**模式三：结构化 JSON / PRD 原子任务树模式**

- **Core Mechanism / 核心机制**:
  Compiles a Product Requirements Document (PRD) into a strict machine-parsed JSON/YAML dependency graph (`tasks.json`) managed via CLI commands (`next-task`, `set-status`, `expand-subtasks`).
  将产品需求文档（PRD）解析拆解为强 Schema 约束的 JSON/YAML 原子任务树，通过专用 CLI 状态机驱动任务流转与子任务拆解。
- **Where It Shines / 最适合的场景**:
  - Top-down greenfield feature implementation where requirements are clear upfront and an automated loop executes dozens of well-scoped coding tickets sequentially.
    需求前置清晰、自顶向下拆解的新功能开发，尤其适合自动化流水线批量推进数十个边界明确的开发子工单。
- **Engineering Trade-Offs / 工程取舍**:
  - Higher upfront schema and CLI ceremony when doing open-ended root-cause debugging, architectural trade-off debates, or operational migrations where the task graph cannot be predicted on Turn 1.
    面对开放式疑难排障、架构选型辩论或运维迁移审计时，预设 JSON 任务树的前置仪式感较重，且 JSON 格式不利于人类直观阅读长篇推理交锋与审查批注。

---

### Pattern 4: Git-Branch Ephemeral Handoff Notes
**模式四：Git 分支一次性交接便签模式**

- **Core Mechanism / 核心机制**:
  Writes a short-lived `HANDOFF.md` or scratchpad file on a feature branch to pass immediate next steps to the next session, then deletes the scratchpad before merging the pull request.
  在特定 Git 功能分支上临时创建一次性交接便签（如 `HANDOFF.md`），仅服务于当前 PR 的上下文传递，合并前即清理删除。
- **Where It Shines / 最适合的场景**:
  - Short-lived PR workflows inside strict Git repositories where commit messages, CI logs, and PR review threads serve as the permanent system of record.
    强绑定 Git / PR 工作流的短期特性开发，长期历史沉淀完全交由 Git Commit 与代码评审平台承载。
- **Engineering Trade-Offs / 工程取舍**:
  - Does not generalize cleanly to non-Git workspaces (local experiments, cross-repo operations, data analysis directories), and deleting the handoff note discards negative knowledge (`[Failed Attempt / Pitfall]`) that rarely makes it into clean squashed commit messages.
    不适用于非 Git 工作区（如本地综合工作台、跨项目目录等）；且交接便签阅后即焚后，Squash 合并的 Commit 往往只保留“最终成功代码”，丢失了宝贵的试错避坑过程。

---

### Pattern 5: Multi-Task Routed + Snapshot/Append-Only Segregated + 5-Tier Epistemic Markdown Blackboard *(This Project)*
**模式五：多任务路由 + 快照与正序只追加隔离 + 五级证据分级 Markdown 黑板模式（本项目采用）**

- **Core Mechanism / 核心机制**:
  A zero-dependency plain Markdown folder (`.Shared Workspace/`) combining:
  1. **`INDEX.md` Thin Router** — O(1) routing so agents load only the relevant `tasks/TASK-XXX_*.md` file rather than reading the entire history of unrelated tasks.
  2. **Snapshot vs. Append-Only Segregation** — Each task file separates a concise, mutable `## Current Snapshot` (fast orientation) from a strictly append-only `## Chronological Execution & Discussion Log` (lossless audit trail).
  3. **`[Human Note]` Authority + 5-Tier Epistemic Tags** — Explicitly distinguishes `[Verified Fact]`, `[Finding / Analysis]`, `[Proposed / Hypothesis]`, `[Failed Attempt / Pitfall]`, and `[Open Question / Blocker]` so a peer agent never mistakes an earlier agent's unverified plan for completed truth.
  零外部依赖的纯 Markdown 目录结构（`.Shared Workspace/`），核心由三项机制正交组合：① `INDEX.md` 多任务按需路由（避免无关历史撑爆上下文）；② 每个任务内严格隔离“顶部可变最新快照（`Current Snapshot`）”与“底部正序只追加完整历史（`Chronological Log`）”；③ 显式区分 `[Human Note]` 最高决策权与五级证据可信度标签，防止后继 Agent 把前序 Agent 的未验证猜想误判为既成事实。
- **Where It Shines / 最适合的场景**:
  - **Heterogeneous Multi-Agent Check-and-Balance**: E.g., Agent A drafts an implementation plan or executes a migration while Agent B enters in strict read-only mode to critique scope creep or verify SHA-256 integrity (see [`examples/`](../examples/README.md)).
    **异构多智能体交叉制衡与无缝接力**：例如一个模型负责提案与编码，另一个异构模型以只读模式进场做防过度设计审查或独立哈希复核。
  - **Zero-Install & Universal Portability**: Works identically on air-gapped machines, Windows/macOS/Linux, Git repos, and plain non-Git folders—readable in any text editor or GitHub UI.
    **零安装成本与全环境通用**：无需启动后台进程或安装依赖，同时兼容 Git 仓库与普通本地文件夹，人类用任意编辑器即可直接审阅和批注。
- **Engineering Trade-Offs (Where Other Patterns May Fit Better) / 诚实局限说明**:
  - **Protocol Discipline over Hard DB Locks**: Because files are plain Markdown, compliance relies on agent instruction adherence rather than database schema validation or OS-level row locks (so two agents simultaneously editing the exact same `TASK-XXX` file in real time without coordination could still cause text merge conflicts—prefer sequential turns on a single task or separate `TASK-XXX` files for parallel sub-streams).
    **软协议约束而非数据库强锁**：纯文本文件没有行级并发锁，不适合多个后台 Agent 在同一秒对同一个 `TASK-XXX` 文件并发高频写入（并行工作流建议拆分不同 `TASK-XXX` 文件，或按回合串行接力）。
  - **Workspace-Scoped Scale**: Designed for dozens to low hundreds of structured engineering tasks per workspace—not a replacement for vector/MCP search engines over tens of thousands of unstructured notes across years.
    **面向单工作区工程规模**：最适合单工作区内数十至上百个工程任务的精准协同；若需跨全公司成千上万篇非结构化历史文档做模糊语义问答，建议搭配“模式一（MCP / 数据库检索服务）”互补使用。

---

### Summary Decision Matrix / 架构选型速查矩阵

| Architectural Pattern | Install & Ops Cost | Preserves Failed Attempts? | Epistemic Fact vs. Hypothesis Separation | Multi-Agent Peer Audit Ergonomics | Cross-Repo / 10k+ Note Fuzzy Search |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **MCP / Local DB Memory Servers** | Medium–High | Partial (if logged) | Rare by default | Indirect (DB queries) | **Excellent** |
| **Single-File Overwritten Summaries** | Zero | Low (overwritten) | Low | Low (single-file contention) | Low |
| **Structured JSON / PRD Task Trees** | Low–Medium | Partial | Schema status only | Medium (JSON diffs) | Low |
| **Git-Branch Ephemeral Handoffs** | Zero (Git req.) | Low (deleted on merge) | Informal | Good within PRs | None |
| **`.Shared Workspace` Blackboard** *(This Repo)* | **Zero** | **High (Append-Only)** | **Built-in (5-Tier + Human Note)** | **High (Read-Only Turn Logs)** | Workspace-scoped |

> **Tip: Patterns Compose Cleanly! / 互补组合建议**
> Many power users combine patterns—for example, using an MCP knowledge server for cross-project documentation lookup while using `.Shared Workspace/` inside a repository as the high-rigor, human-auditable blackboard for active design reviews and multi-agent task handoffs.
> 这些模式并非非此即彼的零和关系——你完全可以用 MCP 记忆服务管理跨项目的个人长期知识库，同时在具体工程目录内使用 `.Shared Workspace/` 作为高严谨度、可交叉审计的多智能体任务黑板。

---

## Part 2: Community-Contributed References & Alternative Approaches
## 第二部分：社区推荐的类似项目与参考思路收录表

We firmly believe in **open ecosystem learning over reinventing the wheel in isolation**. If you maintain, use, or have read an insightful open-source project, specification, blog post, or workflow for cross-agent memory, handoffs, or multi-agent verification—**especially if it solves scenarios where `.Shared Workspace` is not the best fit**—we warmly invite you to add it here!

我们坚信**开放互鉴远胜于闭门造车**。无论你是某个同类开源项目的作者、深度用户，还是读到过优秀的跨 Agent 协作规范与工程实践文章——**哪怕它在特定场景下比本方案更优雅、更强大**——我们都热烈欢迎你分享到这里，帮助每位来访的开发者找到最契合自身需求的方案！

### How to Add an Entry / 如何推荐收录

1. **Quickest way (2 minutes)**: Open an Issue using our [**Share a Similar Project or Reference Approach**](../.github/ISSUE_TEMPLATE/share_similar_project.yml) template—just paste the link, core idea, and what makes it shine, and maintainers will gladly format and merge it for you!
   **最省心方式（2 分钟）**：直接点击提交 [**推荐类似项目或参考方案 Issue 模板**](../.github/ISSUE_TEMPLATE/share_similar_project.yml)，只需填入链接、一句话核心思路与值得借鉴之处，维护者会协助整理合入本表。
2. **Pull Request**: Submit a PR directly adding a row to the table below (please keep descriptions objective, factual, and respectful).
   **直接 PR**：欢迎直接编辑下方表格提交 Pull Request（保持客观、中立的技术描述即可）。

### Community Reference Directory / 社区共享参考名录

| Project / Article / Specification | Architectural Pattern | Key Strength & Best-Fit Scenario / 核心亮点与最佳适用场景 | Contributed By | Notes |
| :--- | :--- | :--- | :--- | :--- |
| *(Your recommendation welcome here! / 虚位以待，欢迎第一个社区推荐！)* | *e.g., MCP Server / Task DAG / Markdown Spec / CLI Orchestrator* | *Briefly describe where this approach excels and what developers can learn from it.* | *@your-handle* | *[Submit via Issue](../.github/ISSUE_TEMPLATE/share_similar_project.yml) or PR* |
