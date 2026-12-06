# .Shared Workspace Quick Guide & Human Maintenance Manual

Welcome to **`.Shared Workspace`**—a local, zero-dependency Markdown blackboard that serves as the shared memory and handoff hub across multiple AI coding agents (such as **OpenAI Codex**, **Google Antigravity**, **Claude Code**, **Cursor**, etc.) while remaining 100% readable and editable by humans.

---

## 1. Core Files Overview

| File / Directory | Purpose | Typical Readers & Writers |
| :--- | :--- | :--- |
| [PROTOCOL.md](PROTOCOL.md) | **Authoritative Collaboration Protocol** (`Read → Work → Sync` loop, chronological IDs, status enum, 5-tier evidence tags, Two-Zone write isolation, security boundaries, and protocol evolution) | Mandatory for all Agents; editable by `User` or approved Agents |
| [INDEX.md](INDEX.md) | **Global Task Router & Active Handoff Board** (stable Task IDs, statuses, next owners, summaries, and workspace directory map) | Read by every Agent before work; updated when task status/summary changes; editable by `User` anytime |
| [MIGRATION_AND_ACCEPTANCE.md](MIGRATION_AND_ACCEPTANCE.md) | **Brownfield Onboarding, Historical Import Spec, Ready-to-Use Migration Prompt & 5-Step Acceptance Checklist** | Used once when onboarding an existing project and verifying cross-Agent handoffs |
| [templates/TASK_TEMPLATE.md](templates/TASK_TEMPLATE.md) | **Standard Single-Task File Template** | Copied by Agents or `User` when creating a new task file |
| `tasks/` | **Full-Context Per-Task Records** (top *Current State Snapshot* + bottom chronological append-only *Full Task Process & Discovery Log*, kept uncompressed; `TASK-000` is reserved for bootstrap, `TASK-001+` are strictly ordered chronologically by earliest creation time) | Read/written on demand for relevant tasks only |
| `archive/` | **Workspace Inception & Major Protocol Evolution Background** (see [archive/README.md](archive/README.md)) | Not loaded during daily tasks; consulted on demand for historical context |

---

## 2. Daily Workflow

### 2.1 Standard New Sessions (Recommended)
Once the thin pointer from `AGENTS.snippet.md` is merged into `<project-root>/AGENTS.md` (and optionally referenced via `@AGENTS.md` in `CLAUDE.md`), starting a new session or opening your IDE workspace at **`<project-root>`** automatically informs every Agent about `.Shared Workspace/`. You can assign tasks naturally without re-explaining prior sessions:
- *"Continue refactoring the authentication middleware—check where the previous session stopped."*
- *"Review the proposed caching design for concurrency edge cases and log your findings first without changing code."*
- *"Diagnose why the integration test suite fails locally."*

Each Agent automatically executes: **Read `INDEX.md` & target `TASK-XXX` file → Verify current disk state & perform work → Sync substantive outputs or findings back to `.Shared Workspace/`**.

### 2.2 Explicit One-Line Wake-Up Prompt (Existing Sessions / Non-`.git` Subdirectories)
An Agent may **not** automatically reload root `AGENTS.md` in two common cases:
1. You continue chatting inside a **long-lived existing session** that started before `.Shared Workspace/` was added;
2. `<project-root>` has no root `.git` directory (or hosts multiple sub-repos), and you launched the Agent directly inside a subdirectory (e.g., `packages/web/` or `docs/`).

In either case, paste this single line to connect the session immediately:

```text
Please read .Shared Workspace/PROTOCOL.md and .Shared Workspace/INDEX.md at the project root first, restore the latest state of relevant tasks before handling this request, and sync your outputs or findings afterward per the protocol.
```

---

## 3. Frictionless Human Maintenance (Zero Formatting Burden)

Because `.Shared Workspace/` is pure local Markdown—with no database, daemon, or proprietary CLI—you stay in full control:

1. **Edit Directly in Any Editor**: Open [INDEX.md](INDEX.md) or any file under `tasks/` in VS Code, Cursor, JetBrains IDEs, Obsidian, or Vim to change task statuses, reprioritize items, or edit checklists directly.
2. **Drop Free-Form `[Human Note]` Directives (Highest Priority)**: Whenever you do not want to bother with template formatting, simply drop a line at the top (or anywhere visible) in a task file:
   > `[Human Note 2026-XX-XX] Reprioritize this to High and reuse the existing HTTP client instead of adding a new dependency.`
   
   The next Agent reading that task file will treat `[Human Note]` as **highest-priority ground truth** and neatly incorporate it into the state snapshot without altering your intent.
3. **Evolve the Protocol Anytime**: Edit [PROTOCOL.md](PROTOCOL.md) directly, or tell any Agent in chat: *"Update `.Shared Workspace/PROTOCOL.md` so that..."*—every other Agent will automatically pick up the updated rule on its next session.
