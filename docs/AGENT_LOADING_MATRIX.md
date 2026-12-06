# Agent Instruction Loading Matrix & Technical Boundaries
# 主流编程 Agent 引导加载矩阵与客观技术边界

> **Design Honesty Principle / 诚实工程声明**
> `.Shared Workspace` is plain Markdown, not magic middleware. While mainstream coding agents increasingly converge on root instruction files (`AGENTS.md`, `CLAUDE.md`, etc.), **no file-based protocol can claim "100% forced automatic execution under every launch condition."** This document transparently maps what loads automatically today, where automatic discovery stops working, and the exact 1-sentence fallback that guarantees alignment.
> `.Shared Workspace` 是纯文本协议而非魔法插件。尽管主流编程 Agent 正加速收敛支持项目根目录引导文件（如 `AGENTS.md`、`CLAUDE.md`），但**任何基于文件约定的方案都不应作出“100% 无条件强制自动生效”的虚假承诺**。本文诚实披露各工具的加载机制、三大客观技术边界及对应的标准兜底操作。

---

## 1. Root Instruction Discovery Matrix / 主流 Agent 根目录指令加载对照表

To avoid duplicating full protocol rules across tool-specific config files, place a **thin ~10-line pointer** inside `<workspace-root>/AGENTS.md` directing agents to `.Shared Workspace/INDEX.md`, and bridge any non-`AGENTS.md` tool to that single source of truth.

为避免在多个工具专属配置文件中重复维护长篇规则，推荐在工作区根目录的 `AGENTS.md` 中放置一段**约 10 行的薄指针（Thin Pointer）**指向 `.Shared Workspace/INDEX.md`，其余工具统一单行桥接引用。

| Coding Agent / Host Environment | Primary Auto-Loaded File(s) at Root | `.Shared Workspace` Integration Setup | Notes & Verification Behavior |
| :--- | :--- | :--- | :--- |
| **OpenAI Codex CLI / Codex App** | `AGENTS.override.md`, `AGENTS.md` | Add thin pointer directly to root `AGENTS.md`. | Walks from `.git` root down to `cwd` at session startup. In non-Git folders, reads **only** `cwd/AGENTS.md`. |
| **Google Antigravity** | `AGENTS.md`, `GEMINI.md`, `.agent/rules/*.md` | Add thin pointer to root `AGENTS.md` (or `.agent/rules/`). | Automatically discovers rules in opened workspace root(s) when starting a conversation. |
| **Claude Code** | `CLAUDE.md` (`.claude/CLAUDE.md`) | Create a 1-line `CLAUDE.md` containing `@AGENTS.md`. | `Claude Code` natively loads `CLAUDE.md`; `@AGENTS.md` imports the shared rules cleanly with zero duplication. |
| **Cursor** | `AGENTS.md`, `.cursor/rules/*.mdc` | Root `AGENTS.md` works directly when folder is opened as workspace root. | Optional: add an `alwaysApply: true` `.mdc` rule pointing to `AGENTS.md` in multi-root setups. |
| **Other `AGENTS.md`-Compatible Editors & CLIs** *(e.g., Windsurf, Zed, GitHub Copilot Coding Agent, OpenCode)* | `AGENTS.md` (or tool-specific rule file) | Keep thin pointer in root `AGENTS.md`. | Verify once per tool whether your version auto-loads `AGENTS.md`; otherwise use the 1-sentence prompt below. |
| **Web Chat / Custom CLI / Unconfigured Agents** | *None (Manual Context)* | Paste the **1-sentence wake-up prompt** at turn start. | Works in any tool capable of reading local files. |

### Minimal Bridge Snippet for `CLAUDE.md` / `CLAUDE.md` 零冗余单行桥接示例

If your team mixes `Claude Code` with `Codex` or `Antigravity`, keep all project & `.Shared Workspace` pointers inside `AGENTS.md` and create `<workspace-root>/CLAUDE.md` with:

```markdown
@AGENTS.md
```

---

## 2. Objective Technical Limitations & Why They Happen / 三大客观技术限制诚实披露

Even when `AGENTS.md` and `CLAUDE.md` are properly configured at the project root, **three real-world operational boundaries** frequently surprise users. Understanding them prevents silent protocol bypass:

即便已在根目录配置好 `AGENTS.md` 与 `CLAUDE.md`，以下**三类客观工程边界**仍可能导致 Agent 未按预期读取共享工作空间，务必提前知悉：

### Limitation 1: Non-Git Workspaces & Subdirectory Launches
**限制一：非 `.git` 仓库下从子目录启动会话不会向上遍历父目录 `AGENTS.md`**

- **What happens / 现象与原因**:
  Most CLI agents determine the "project root boundary" by searching upward for a `.git` directory. When a workspace is a plain local directory **without `.git`** (common in local research folders, ops scripts, or cross-repo parent directories), CLI tools intentionally **stop upward traversal at the current working directory (`cwd`)** for security—otherwise launching an agent in `~/projects/subtask` could accidentally ingest untrusted files all the way up to `/` or `C:\`. Consequently, if `AGENTS.md` sits in `/workspace/AGENTS.md` (no `.git`) and you launch an agent inside `/workspace/backend/`, **`AGENTS.md` will not be loaded**.
  主流 CLI Agent 通常以 `.git` 目录作为向上寻根的安全边界。当工作区**不是 `.git` 仓库**时（例如本地研究目录、多子项目聚合目录），出于安全隔离设计，从子目录（如 `cd backend`）直接启动会话时，工具**不会向上回溯父目录加载 `AGENTS.md`**。
- **Standard Remedy / 标准解法**:
  1. **Always launch sessions from the workspace root directory** where `AGENTS.md` and `.Shared Workspace/` reside (`cd <workspace-root>` before starting the CLI, or open `<workspace-root>` as the IDE workspace folder).
     **始终从包含 `AGENTS.md` 与 `.Shared Workspace/` 的工作区根目录启动会话。**
  2. Or initialize Git at the workspace root (`git init`) if version control fits your workflow (you can add `.Shared Workspace/` to `.gitignore` if you prefer local-only agent logs, or track it to share task history across machines).
     若场景允许，可在工作区根目录执行 `git init` 建立明确寻根边界（可按需决定 `.Shared Workspace/` 是否纳入版本控制或写入 `.gitignore`）。

---

### Limitation 2: Already-Open Long Sessions Do Not Retroactively Reload Startup Files
**限制二：存量已打开的长会话不会自动重注入后续修改的启动级规则文件**

- **What happens / 现象与原因**:
   Coding agents read `AGENTS.md` / `CLAUDE.md` **at session startup** (when building the initial system/developer prompt prefix, often backed by prompt prefix caching). If you bootstrap `.Shared Workspace/` or edit `AGENTS.md` **while an agent conversation is already open**, that running session does not automatically re-read `AGENTS.md` on subsequent chat turns—nor does context auto-compaction guarantee re-reading disk-level rule updates unless triggered.
  绝大多数 Agent 仅在**新会话初始化时**读取并注入 `AGENTS.md` / `CLAUDE.md`（且常伴随 Prompt Prefix 缓存）。对于**已经打开的存量长会话**，中途新建 `.Shared Workspace/` 或修改 `AGENTS.md` 并不会自动热更新到当前对话上下文中。
- **Standard Remedy / 标准解法**:
  - Start a **fresh session** after adding or modifying `AGENTS.md` (thanks to `.Shared Workspace`, starting fresh sessions is cheap and lossless!), **or** paste the 1-sentence wake-up prompt once into the existing session.
    初始化或修改根引导文件后，直接**新开一个会话**（有了 `.Shared Workspace`，随时开新会话正是推荐姿势），或在当前存量会话中发送一次下方的**单句唤醒口令**。

---

### Limitation 3: Dot-Directory Filtering (`.Shared Workspace`) & Whitespace Path Handling
**限制三：点目录（`.Shared Workspace`）在部分搜索工具中默认跳过及空格路径细节**

- **What happens / 现象与原因**:
  1. **Hidden-directory defaults**: Because `.Shared Workspace` starts with a leading dot (`.`), CLI search tools such as `ripgrep` (`rg`), `fd`, `find` wrappers, and many built-in agent `glob`/`grep` tools **skip hidden dot-directories by default** unless `--hidden` is passed or `.Shared Workspace` is explicitly targeted as the search path.
     *Note: In daily coding, this is actually a helpful property—historical discussions in `.Shared Workspace/tasks/` will not pollute normal source-code `grep` results!*
     由于 `.Shared Workspace` 以点号（`.`）开头，`rg`、`fd` 及部分 Agent 内置全局搜索工具默认跳过隐藏目录（除非传入 `--hidden` 或显式指定该路径）。这在日常研发中反而有一个好处：任务日志中的代码片段不会污染业务源码的全局关键词检索。
  2. **Space in directory name**: Shell commands must quote the path (`".Shared Workspace/INDEX.md"`), and standard Markdown links should URL-encode the space as `%20` (`[INDEX.md](./.Shared%20Workspace/INDEX.md)`).
     目录名中间包含空格，在终端命令中需加引号包裹（`".Shared Workspace/INDEX.md"`），在 Markdown 相对链接中建议将空格编码为 `%20`。
- **Standard Remedy / 标准解法**:
  - Instruct agents (via `AGENTS.md` or wake-up prompt) to **open `.Shared Workspace/INDEX.md` directly by explicit relative path** using their file-read tool, rather than relying on blind repository-wide glob discovery.
    通过显式路径直接读取 `.Shared Workspace/INDEX.md` 与对应任务文件，而非依赖无目标的全仓模糊扫描。

---

## 3. Universal 1-Sentence Wake-Up Prompts / 标准单句唤醒口令

Whenever you are in doubt—launching from an unfamiliar tool, resuming inside an old long session, or assigning a strict read-only peer review—paste one of these single-sentence prompts:

在任何不确定是否自动加载成功的场景（新工具首次接入、存量长会话中途唤醒、或指派异构 Agent 只读交叉审查），直接粘贴以下单句口令即可 100% 确定性对齐：

### Standard Collaborative Handoff / 标准协作接力口令

- **English**:
  > `Read ".Shared Workspace/INDEX.md" first to align on current snapshot and human notes, then pick up TASK-XXX and append your verified turn log.`
- **中文**:
  > `请先读取 ".Shared Workspace/INDEX.md" 对齐全局进度与 [Human Note]，再按协议接力执行对应任务并追加本轮记录。`

### Strict Read-Only Peer Review / 异构 Agent 只读审查口令

- **English**:
  > `Read ".Shared Workspace/INDEX.md" and TASK-XXX in strict read-only audit mode: do NOT edit any project source files—verify claims independently and append your critique under Chronological Execution & Discussion Log.`
- **中文**:
  > `请以严格只读审查模式读取 ".Shared Workspace/INDEX.md" 及对应任务文档：严禁修改任何业务源码，独立核查现有结论或方案并将审查意见追加写入该任务日志。`

---

## Local session files / 本地原始会话位置

Use these patterns to verify a pointer when L3 is needed. Store the actual home-relative filename. 名称、配置和保留策略可能因客户端而异。日常交接止于 L2。

| Tool / 工具 | Typical local lookup / 常见位置 | Verification / 核对依据 |
| --- | --- | --- |
| Codex | `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl` · `~/.codex/archived_sessions/rollout-*.jsonl` | Match the ID and actual suffix, including `.zst` where present. 自定义 `CODEX_HOME` 时以实际目录为准。[Rollout source](https://github.com/openai/codex/blob/main/codex-rs/rollout/src/lib.rs) |
| Claude Code | `~/.claude/projects/<encoded-project>/<session-id>.jsonl` | Check the active profile and project directory. 以当前配置与项目目录为准。[Session storage](https://code.claude.com/docs/en/how-claude-code-works) |
| Antigravity | `~/.gemini/antigravity/brain/<id>/.system_generated/logs/transcript.jsonl` | App layout shown. IDE/CLI data roots can differ. 核对当前宿主报告的 `transcriptPath`。[Hook fields](https://antigravity.google/docs/hooks) |
| Cursor | `~/.cursor/projects/<project>/agent-transcripts/<id>/<id>.jsonl` | Common local layout when transcripts exist. 以可用的 `transcript_path` 为准。仅云端记录时留待核。[Hook support](https://cursor.com/docs/release-notes) |

## Related Documentation / 相关文档

- Synthetic end-to-end walkthrough: [`../examples/README.md`](../examples/README.md)
- Architectural trade-offs & community references: [`./LANDSCAPE_AND_REFERENCES.md`](./LANDSCAPE_AND_REFERENCES.md)
- Contributor & compatibility feedback guide: [`../CONTRIBUTING.md`](../CONTRIBUTING.md) · [简体中文贡献指南](../CONTRIBUTING.zh-CN.md)
