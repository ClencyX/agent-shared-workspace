# TASK-000: Workspace Bootstrap & Verification

- **Task ID**: `TASK-000`
- **First Created**: `YYYY-MM-DD HH:mm`
- **Current Status**: `Needs Verification`
- **Related Project Paths**: `../` (`.Shared Workspace/`), `../../AGENTS.md`

**Session index**

| Tool | UI title or first-turn summary | Local transcript path |
| --- | --- | --- |
| [Tool pending] | [Title pending] | [Path unverified, enter known ID if available] |

Reuse a row for a resumed session. Enter known metadata and leave unknown paths pending. Routine reads stop at L2.

- **Local Rules / Specs**: [PROTOCOL.md](../PROTOCOL.md) (`v1.2`)
- **Related Task IDs**: Reserved foundation task (project tasks start at `TASK-001` in strict chronological order of first creation)
- **Last Updated**: `YYYY-MM-DD HH:mm | User`

---

## 1. Current State Snapshot

> **Human Notes**:
> - *(None yet. Drop `[Human Note]` directives here anytime—every Agent treats them as highest-priority ground truth.)*

### 1.1 Goal & Scope Boundaries
- **Core Goal**: Deploy a zero-dependency, pure-Markdown `.Shared Workspace/` blackboard at `<project-root>/` so multiple AI coding agents (e.g., OpenAI Codex, Google Antigravity, Claude Code, Cursor) share durable context across sessions via the `Read → Work → Sync` loop.
- **Scope & Constraints**:
  - Coordinate strictly via local Markdown state files without moving existing project source/docs, running background daemons, or hijacking peer CLI processes;
  - Preserve all existing rules in `<project-root>/AGENTS.md` / `CLAUDE.md` without conflict.

### 1.2 Completed Deliverables & Evidence Paths
- `[Verified Fact]` Deployed core `.Shared Workspace/` files:
  - Quick guide & wake-up prompt: [README.md](../README.md)
  - Authoritative collaboration protocol (`v1.2`): [PROTOCOL.md](../PROTOCOL.md)
  - Global router & active handoff board: [INDEX.md](../INDEX.md)
  - Brownfield onboarding & 5-step acceptance checklist: [MIGRATION_AND_ACCEPTANCE.md](../MIGRATION_AND_ACCEPTANCE.md)
  - Standard single-task template: [templates/TASK_TEMPLATE.md](../templates/TASK_TEMPLATE.md)
  - Archive directory guide: [archive/README.md](../archive/README.md)

### 1.3 Key Findings, Settled Decisions & Pitfalls
- `[Verified Fact]` Core anti-conflict and anti-hallucination mechanisms established:
  1. **Chronological Numbering**: `TASK-000` is reserved for workspace setup; `TASK-001+` are ordered strictly from earliest to latest by initial creation time;
  2. **Two-Zone Write Isolation**: Top *Current State Snapshot* evolves with current reality, while bottom *Full Task Process & Discovery Log* is strictly chronological append-only without lossy truncation;
  3. **5-Tier Evidence Tags**: Mandatory separation of `[Verified Fact]`, `[Finding / Analysis]`, `[Proposed / Hypothesis]`, `[Failed Attempt / Pitfall]`, and `[Missing Source / To Verify]`.
- `[Finding / Analysis]` Documented explicit one-line wake-up prompt in [README.md](../README.md) for existing long-lived sessions or non-`.git` subdirectory launches where root `AGENTS.md` is not auto-reloaded.

### 1.4 Open Questions & Blockers
- `[Missing Source / To Verify]` Confirm that `<project-root>/AGENTS.md` (and optional `CLAUDE.md`) includes the thin pointer snippet, and populate Section 3 (*Workspace Directory Map*) of [INDEX.md](../INDEX.md) with actual project directories.

### 1.5 Next Handoff
- **Suggested Next Owner**: `User` or Primary Agent
- **Recommended Entry Steps**:
  1. Verify `<project-root>/AGENTS.md` contains the thin pointer to `.Shared Workspace/`;
  2. For **Brownfield projects**, run the migration prompt in [MIGRATION_AND_ACCEPTANCE.md](../MIGRATION_AND_ACCEPTANCE.md) to import existing tasks as `TASK-001+`; for **Greenfield projects**, create `TASK-001` when starting the first task;
  3. Complete the 5-Step Acceptance Checklist in `MIGRATION_AND_ACCEPTANCE.md` Section 4 and mark `TASK-000` as `Completed`.

---

## 2. Full Task Process & Discovery Log

### YYYY-MM-DD HH:mm | User | Initialize .Shared Workspace Structure
- **Context & Input**: Introduced the Multi-Agent Shared Workspace template to decouple project context from ephemeral single-Agent sessions.
- **Execution & Reasoning**: Placed the `.Shared Workspace/` English protocol, routing index, migration guide, task template, and `TASK-000` bootstrap record at the project root.
- **Outputs & Tagged Findings**: `[Verified Fact]` Initialized full `.Shared Workspace/` file hierarchy (`v1.2`).
- **Verification & Stopping State**: Template files are in place under `Needs Verification`, awaiting root entrypoint merge and first cross-Agent `Read → Work → Sync` verification.
