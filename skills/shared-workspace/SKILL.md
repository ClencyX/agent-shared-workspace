---
name: shared-workspace
description: Initialize, read, and synchronize a local Markdown-based .Shared Workspace blackboard so multiple AI coding agents (Codex, Antigravity, Claude Code, Cursor) decouple project context from ephemeral model sessions.
---

# Shared Workspace Skill (`.Shared Workspace`)

Use this skill to set up or operate a local, zero-dependency `.Shared Workspace/` Markdown blackboard that lets multiple AI coding agents (OpenAI Codex, Google Antigravity, Claude Code, Cursor, etc.) and humans share durable state across ephemeral sessions.

---

## 1. When to Trigger

Activate this skill when:
1. **Workspace Present**: The target project root contains a `.Shared Workspace/` directory (containing either `PROTOCOL.md` + `INDEX.md` or `协作协议.md` + `任务总览.md`).
2. **Bootstrap Requested**: The user asks to initialize a multi-agent shared workspace, set up cross-agent memory/handoffs, or decouple project context from single-agent chat sessions.
3. **Brownfield Migration**: The user asks to audit and import existing repository progress or prior agent sessions into `.Shared Workspace/tasks/`.

---

## 2. Non-Destructive Initialization (Bootstrap Workflow)

When asked to initialize `.Shared Workspace/` in a host repository (`<project-root>`):

1. **Choose Language Variant**:
   - Match the repository's primary documentation language (or ask the user if unclear):
     - **English (`en`)**: `PROTOCOL.md`, `INDEX.md`, `MIGRATION_AND_ACCEPTANCE.md`, `templates/TASK_TEMPLATE.md`, `tasks/TASK-000_workspace_bootstrap.md`, `archive/README.md`.
     - **Chinese (`zh-CN`)**: `协作协议.md`, `任务总览.md`, `存量项目接入与迁移指南.md`, `templates/任务模板.md`, `tasks/TASK-000_共享工作空间初始化与联调.md`, `archive/归档说明.md`.
   - If the `agent-shared-workspace` template pack (`template/en/` or `template/zh-CN/`) is available locally, copy `.Shared Workspace/` directly into `<project-root>/.Shared Workspace/` and stamp `YYYY-MM-DD HH:mm` placeholders with the current local time.

2. **Preserve Host `AGENTS.md` / `CLAUDE.md` Without Conflict**:
   - **NEVER overwrite or delete existing rules** in `<project-root>/AGENTS.md` or `CLAUDE.md`.
   - If `<project-root>/AGENTS.md` already exists, prepend or append the thin pointer block (`AGENTS.snippet.md`) separated by `---`, keeping every existing project rule intact. If it does not exist, create `AGENTS.md` with the thin pointer snippet.
   - If the project uses Claude Code (`CLAUDE.md` exists or requested), add `@AGENTS.md` (or merge the thin pointer snippet) non-destructively so `AGENTS.md` remains the single entrypoint pointer.

3. **Populate Workspace Directory Map & Leave Source Files Untouched**:
   - Fill in Section 3 (*Workspace Directory Map* / *工作区目录地图*) of `INDEX.md` / `任务总览.md` with the actual top-level directories under `<project-root>/` (e.g., `src/`, `docs/`, `scripts/`).
   - **Never move or reorganize host project files**—all code and deliverables stay in their original directories.
   - For brownfield repositories with prior history, guide the user through `MIGRATION_AND_ACCEPTANCE.md` / `存量项目接入与迁移指南.md` (strictly read-only outside `.Shared Workspace/`).

---

## 3. Daily Execution Loop (`Read → Work → Sync`)

### Step 1: Read (Targeted Context Recovery)
- **Use Explicit Paths**: Because `.Shared Workspace` starts with `.` and contains a space, search tools (`rg`, `fd`) often skip it by default. Always read `.Shared Workspace/PROTOCOL.md` + `.Shared Workspace/INDEX.md` (or `协作协议.md` + `任务总览.md`) directly via explicit paths.
- **Route Selectively**: Identify the matching `TASK-XXX` from `INDEX.md` / `任务总览.md` and read **only** the relevant `.Shared Workspace/tasks/TASK-XXX_*.md` file(s).
- **Honor Human Priority & Disk Reality**:
  - Direct user edits and `[Human Note]` / `【人工批注】` directives carry **highest priority**—never revert or silently overwrite them.
  - If target files on disk (e.g., under `src/` or `docs/`) were modified more recently than the latest task log timestamp, inspect live disk files first rather than relying on stale snapshot assumptions.

**Session lookup boundary (protocol v1.0)**

For a routine handoff, use L1 (the global index) to select a task, then read L2 (its snapshot, human notes and chronological log). Start work from L2. L3 is a pointer to the original local session. Never load `.jsonl` or `.jsonl.zst` during routine handoffs. Consult only the relevant turns when a source is marked `[Missing Source / To Verify]`, accounts conflict, or a human asks for the original wording.

In the task header, add one Session index row per related conversation. Record the tool, UI title (or label a first-turn summary), and the actual file under `~/` or `%USERPROFILE%`. Reuse the row when a thread resumes. Identify corroborating sessions as such. If the host has no title yet or the sandbox limits access, record the known ID, `[Title pending]` or `[Path unverified]`. Fill gaps when evidence is available within existing permissions. When Codex archives a session, match its ID in `archived_sessions/` and refresh the pointer. Another machine may lack the original file.

### Step 2: Work (Respect Scope & Host Conventions)
- Respect turn boundaries: if the user asks for research, code review, or diagnosis only, keep host source files strictly read-only.
- Follow all host repository coding standards, test requirements, and local rules alongside `.Shared Workspace/` rules.

### Step 3: Sync (Two-Zone Isolation & 5-Tier Evidence Tagging)
1. **Decide Whether to Sync**:
   - **MUST Sync**: Any code/config/doc change, build/test verification, **or zero-file-change discovery** (research trade-offs, code review findings, root-cause diagnostics, failed attempts/pitfalls, mid-flight interruptions/blockers).
   - **Zero-Noise Rule (Skip Sync)**: Purely casual Q&A or browsing that produced zero file changes, zero new verification facts, zero findings, and zero status changes.
2. **Enforce Chronological `TASK-ID`s**:
   - `TASK-000` is reserved for workspace bootstrap.
   - `TASK-001+` are numbered strictly in chronological order of initial creation (claim and increment *Next Available Task ID* / *下一个可用任务编号* in `INDEX.md` / `任务总览.md`).
3. **Maintain Two-Zone Write Isolation in `tasks/TASK-XXX_*.md`**:
   - **Bottom Zone (*Full Task Process & Discovery Log* / *任务全过程与发现日志*)**: Strictly **append-only** at the very end of the file in chronological order (`### YYYY-MM-DD HH:mm | <AgentName> | <Summary>`). Do **not** edit, compress, truncate, or delete prior entries written by humans or other Agents.
   - **Top Zone (*Current State Snapshot* / *当前状态快照*)**: Refresh current status (`Pending` / `In Progress` / `Needs Verification` / `Blocked` / `Ongoing` / `Completed` / `On Hold`, or `待启动` / `进行中` / `待核验` / `阻塞` / `持续维护` / `已完成` / `已搁置`), completed paths, blockers, and *Next Handoff*. Never overturn settled decisions without fresh empirical evidence or explicit user direction.
   - Update `INDEX.md` / `任务总览.md` whenever status, next owner, or summary changes.
4. **Tag Claims with the 5-Tier Evidence System (Never State Hypotheses as Facts)**:
   - `[Verified Fact]` / `[已验证事实]` — Backed by live files, test/build outputs, or user confirmation (cite relative paths like `../../src/...`).
   - `[Finding / Analysis]` / `[调研/分析发现]` — Reasoned code/env inspection conclusions (note checked scope & untested limits).
   - `[Proposed / Hypothesis]` / `[待确认方案/假设]` — Unapproved options or hypotheses (downstream Agents must not execute as settled fact).
   - `[Failed Attempt / Pitfall]` / `[失败尝试/避坑]` — Proven dead ends and error root causes to prevent repeat mistakes.
   - `[Missing Source / To Verify]` / `[来源缺失/待核实]` — Historical gaps or ambiguities needing user confirmation.
5. **Redact Secrets**: Never write API keys, tokens, passwords, private keys, or unredacted PII into `.Shared Workspace/`.
