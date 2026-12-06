# Project Task Index & Global Router

- **Maintenance Rule**: Every Agent **must read this file before starting work** to locate relevant tasks, and must update corresponding rows whenever task status, key summary, or next owner changes. Full specification: [PROTOCOL.md](PROTOCOL.md).
- **Chronological Numbering Rule**: `TASK-000` is permanently reserved for `.Shared Workspace` bootstrap and cross-Agent verification. All project tasks starting from `TASK-001` are numbered **strictly in chronological order from earliest to latest by initial task/session creation time (earlier tasks get smaller numbers)**.
- **Next Available Task ID**: `TASK-001` *(Claim this ID when creating a new task and increment this counter immediately)*
- **Last Global Index Update**: `YYYY-MM-DD HH:mm | <Agent / User>`

---

## 1. Active Handoffs & Priority Focus Board

> Scan this board first at the start of every session to spot tasks awaiting handoff, cross-Agent verification, or `User` decisions. Tasks reaching `Completed` or `On Hold` may be removed from this active board while remaining permanently in the Global Task Registry below.

| Priority | Task ID | Next Owner / Decision Maker | Current Action Item & Handoff Context | Link |
| :--- | :--- | :--- | :--- | :--- |
| **High** | `TASK-000` | `User` / Primary Agent | `.Shared Workspace` structure and `v1.0` protocol initialized. Greenfield projects can start `TASK-001` directly; brownfield projects should follow [MIGRATION_AND_ACCEPTANCE.md](MIGRATION_AND_ACCEPTANCE.md) to import history and run the 5-step acceptance check. | [TASK-000](tasks/TASK-000_workspace_bootstrap.md) |

---

## 2. Global Task Registry

> **Valid Statuses**: `Pending` · `In Progress` · `Needs Verification` · `Blocked` · `Ongoing` · `Completed` · `On Hold`

| Task ID | First Created | Task Title & Record | Related Paths / Entrypoints | Status | Last Updated | Progress Summary & Next Step |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TASK-000` | `YYYY-MM-DD HH:mm` | [Workspace Bootstrap & Verification](tasks/TASK-000_workspace_bootstrap.md) | `.Shared Workspace/`, `AGENTS.md` | `Needs Verification` | `YYYY-MM-DD HH:mm \| User` | Initialized `.Shared Workspace` directory layout and `PROTOCOL.md` (`v1.0`). Pending root entrypoint check and cross-Agent `Read → Work → Sync` verification. |

---

## 3. Workspace Directory Map (Structural Reference)

Objective map of key directories under `<project-root>/` and any local instruction files for quick cross-Agent routing (populate according to your repository layout):

| Relative Path (from Project Root) | Module / Directory Responsibility | Local Rules / Specs (if any) |
| :--- | :--- | :--- |
| `src/` | *(Example: Core application source code—replace with actual project directories)* | — |
| `docs/` | *(Example: Architecture specifications, API contracts, and user guides)* | — |
| `scripts/` | *(Example: Build, migration, and developer automation scripts)* | — |
