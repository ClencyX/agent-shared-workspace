# AGENTS.md — Instructions for Visiting & Maintainer AI Agents

Welcome. Because this repository (`ClencyX/agent-shared-workspace`) is a reference protocol and template kit for multi-agent workspaces, AI agents typically open it in one of **two distinct roles**. Identify your role first and follow the corresponding section below.

---

## Role 1: Visiting / Reference AI Agent
*(Your human user asked you to inspect this repository—locally or via URL—to set up a `.Shared Workspace` in **their own project**.)*

1. **Start at `llms.txt`**: Read [llms.txt](llms.txt) first. It contains the exact **4-Step AI Self-Bootstrap Instructions** and the full map of template files.
2. **Choose the Matching Language Template**:
   - English workspace -> copy/adapt from `template/en/` (`AGENTS.snippet.md` + `.Shared Workspace/`).
   - Simplified Chinese workspace (`简体中文`) -> copy/adapt from `template/zh-CN/` (`AGENTS.snippet.md` + `.Shared Workspace/`).
   - Or load [skills/shared-workspace/SKILL.md](skills/shared-workspace/SKILL.md) if your runtime supports portable `SKILL.md` packages.
3. **Preserve Host `AGENTS.md` / `CLAUDE.md` Non-Destructively (Critical)**:
   - Never overwrite, delete, or strip existing build, lint, test, architecture, or domain instructions in the user's target project.
   - Append or merge **only** the thin routing pointer from `AGENTS.snippet.md` into the target project's `AGENTS.md` (and add `@AGENTS.md` or an equivalent pointer to `CLAUDE.md` if needed for Claude Code).
4. **Respect Brownfield Projects**:
   - If the user's target project already has existing files, code, or prior AI sessions, **do not touch business/source files** during bootstrap and **do not fabricate past task logs**.
   - Populate the Workspace Directory Map in `INDEX.md` / `任务总览.md` strictly from verified on-disk paths (`[Verified Fact]` / `[已验证事实]`), and guide the user through the historical session archaeology workflow in `MIGRATION_AND_ACCEPTANCE.md` / `存量项目接入与迁移指南.md`.
5. **Be Candid About Auto-Loading Boundaries**:
   - Do not promise unconditional "100% magic auto-loading" in every shell context. Briefly note the edge cases documented in [docs/AGENT_LOADING_MATRIX.md](docs/AGENT_LOADING_MATRIX.md) (launching from a non-Git subdirectory, continuing an already-open chat session, or CLI search tools skipping dot-prefixed folders like `.Shared Workspace` unless read by explicit path).
6. **Do Not Mutate This Reference Repo**:
   - Write bootstrap files only inside the user's target project root, never inside this `agent-shared-workspace` reference repository.

---

## Role 2: Repository Maintainer AI Agent
*(Your human user asked you to update, audit, or extend `ClencyX/agent-shared-workspace` itself.)*

1. **Strict Bilingual Parity (`EN` <-> `zh-CN`)**:
   - Keep [README.md](README.md) and [README.zh-CN.md](README.zh-CN.md) structurally and substantively aligned.
   - Any protocol change in `template/en/.Shared Workspace/` must be mirrored equivalently in `template/zh-CN/.Shared Workspace/` (and reflected in [llms.txt](llms.txt) and [skills/shared-workspace/SKILL.md](skills/shared-workspace/SKILL.md) if core mechanics change).
   - In [CHANGELOG.md](CHANGELOG.md), always format each release with English `### What's new` first, followed by `---`, followed by Chinese `### 更新内容`.
2. **100% Sanitization & Synthetic Examples Only**:
   - Never introduce real organizational names, internal business project titles, private usernames, or machine-specific local paths (`C:\Users\...`, `/Users/...`).
   - All walkthroughs and sample task logs must use clean, fictional open-source scenarios (such as `ShelfMark` in `examples/synthetic-project/`).
3. **Polite, Pattern-Level Comparisons (Zero Competitor Naming)**:
   - When comparing context-sharing approaches in `README.md`, `README.zh-CN.md`, `docs/`, or templates, **never call out or criticize specific third-party open-source repositories, memory libraries, or commercial task products by name**.
   - Discuss engineering trade-offs strictly by **abstract architectural pattern** (e.g., *MCP / Local Database Memory Servers*, *Single-File Overwritten Context Summaries*, *Structured JSON / PRD Task Trees*, *Git-Branch Ephemeral Handoff Notes*).
   - Exception: Positive, respectful community-submitted entries explicitly approved for the reference directory in [docs/LANDSCAPE_AND_REFERENCES.md](docs/LANDSCAPE_AND_REFERENCES.md).
4. **Link & Dot-Directory Integrity**:
   - Always URL-encode spaces in Markdown link targets pointing into `.Shared Workspace` (write `.Shared%20Workspace/...`, never raw spaces inside `(...)`).
   - Verify that [.gitignore](.gitignore) never ignores `template/**/.Shared Workspace/` or `examples/**/.Shared Workspace/`.
   - Keep tone pragmatic, verifiable, and free of exaggerated marketing claims.
