<!-- Paste or merge this thin pointer snippet at the top of <project-root>/AGENTS.md without removing existing project rules -->
<!-- If you also use Claude Code, add `@AGENTS.md` to <project-root>/CLAUDE.md so both entrypoints share one source of truth -->

# Multi-Agent Shared Workspace Entrypoint (.Shared Workspace)

This repository uses `.Shared Workspace/` as a local, pure-Markdown shared state layer across AI coding agents (e.g., OpenAI Codex, Google Antigravity, Claude Code, Cursor) and human developers. Whenever working in this repository, strictly follow the **Read → Work → Sync** loop (authoritative specification: `.Shared Workspace/PROTOCOL.md`):

1. **Read Before Work**: At the start of a session, explicitly read `.Shared Workspace/PROTOCOL.md` and `.Shared Workspace/INDEX.md`, then read only the relevant `.Shared Workspace/tasks/TASK-XXX_*.md` file(s) to recover current state, prior decisions, and open handoffs without repeating prior exploration.
2. **Sync After Work**: Before finishing (or pausing), write back **substantive deliverables** (code, config, docs, test runs) or **actionable findings** (including zero-file-change research, architectural trade-offs, code reviews, diagnostics, failed attempts/pitfalls, and blockers) to the corresponding task file, and update `.Shared Workspace/INDEX.md` whenever status, owner, or summary changes. Skip empty check-ins for pure browsing or unrelated Q&A.
3. **Boundaries & Precedence**:
   - Keep all source code, documentation, and deliverables in their original project directories; `.Shared Workspace/` stores state snapshots, chronological process logs, and relative path references only.
   - Direct human edits and `[Human Note]` directives always carry **highest priority**—never revert or silently overwrite them.
   - This entrypoint coexists non-destructively with all existing project coding standards, architecture rules, and subdirectory guidelines below.
