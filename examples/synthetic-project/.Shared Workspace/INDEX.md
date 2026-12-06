# `.Shared Workspace` — Global Task Index (`ShelfMark`)

> **Protocol Quick Reference**
> - **Authority**: `[Human Note]` > `[Verified Fact]` > `[Finding / Analysis]` > `[Proposed / Hypothesis]`.
> - **Discipline**: Read this index first -> open the target `tasks/TASK-XXX_*.md` -> keep `Current Snapshot` crisp and `Chronological Execution & Discussion Log` strictly append-only.
> - **Epistemic Tags**: `[Verified Fact]` | `[Finding / Analysis]` | `[Proposed / Hypothesis]` | `[Failed Attempt / Pitfall]` | `[Open Question / Blocker]`

---

## Project Snapshot

- **Project**: `ShelfMark` (`v0.3.0-dev`) — Offline bookmark & readable article archive utility
- **Active Workspace Root**: `D:\Workspaces\shelfmark` *(relocated from `C:\Workspaces\shelfmark` on 2026-03-18; verified in `TASK-002`)*
- **Environment**: Python `3.12.8` (`.venv` managed by `uv`), SQLite `3.45.3` with `FTS5` enabled
- **Verification Baseline**: `[Verified Fact]` `118 passed` via `uv run pytest -q` (`src/shelfmark/search_fts.py` included)

---

## Task Routing Board

| Task ID | Title | Status | Active Owner / Last Actor | Location |
| :--- | :--- | :--- | :--- | :--- |
| `TASK-000` | Workspace Governance & Architecture Standing Baseline | `Standing` | Maintainer + All Agents | [Inline Baseline](#task-000-workspace-governance--architecture-standing-baseline) |
| `TASK-001` | Local Full-Text Search Engine Selection & Implementation | `Completed` | `Codex` (Reviewed by `Antigravity`) | [`tasks/TASK-001_local_search_engine_selection.md`](./tasks/TASK-001_local_search_engine_selection.md) |
| `TASK-002` | Cross-Drive Workspace Relocation & SHA-256 Integrity Audit | `Completed` | `Codex` (Executed by `Antigravity`) | [`tasks/TASK-002_workspace_relocation_audit.md`](./tasks/TASK-002_workspace_relocation_audit.md) |

---

## TASK-000: Workspace Governance & Architecture Standing Baseline

- `[Human Note]` **(2026-03-10 — Maintainer)**: `ShelfMark` must remain single-file portable (`shelfmark.db`) and installable offline in under 3 seconds from wheel cache. Any proposal introducing external daemons, background servers, or > 15 MB binary dependencies requires explicit maintainer sign-off before scaffolding code.
- `[Verified Fact]` Database schema migrations live in `src/shelfmark/migrations/` as numbered `.sql` files applied inside a single `BEGIN IMMEDIATE` transaction.
- `[Verified Fact]` Target archive scale for `v0.3`–`v1.0` is `1,000` to `10,000` saved bookmarks (`~40 MB`–`250 MB` uncompressed article text).
