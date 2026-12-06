# AGENTS.md — ShelfMark Engineering Guidelines

`ShelfMark` is an offline-first desktop CLI and local web reader for archiving bookmarks and full-text article snapshots into a single portable SQLite database.

## 1. Build, Lint & Test Rules (Host Project Standards)

- **Runtime**: Python `>= 3.11` managed via `uv` (virtual environment in `.venv/`).
- **Zero-Network Core Principle**: Core archiving and search operations must run 100% offline using only standard library modules and pure-Python dependencies locked in `uv.lock`. Do not add runtime network fetches or heavy native ML wheels without explicit maintainer approval.
- **Commands**:
  - Sync environment: `uv sync --frozen`
  - Run test suite: `uv run pytest -q`
  - Run linter & type checks: `uv run ruff check src/ tests/`
- **Repository Layout**:
  - `src/shelfmark/storage.py` — SQLite schema migrations and ACID repository layer
  - `src/shelfmark/extractor.py` — Offline HTML readability & metadata sanitizer
  - `src/shelfmark/search_fts.py` — Local full-text indexing and ranked retrieval
  - `tests/` — Deterministic `pytest` suite (must pass offline in `< 5s`)

---

## 2. Multi-Agent Shared Workspace (`.Shared Workspace`)

This workspace uses `.Shared Workspace/` for cross-session and cross-agent coordination (`Codex`, `Antigravity`, `Claude Code`, `Cursor`, etc.). **Before investigating, planning, or editing files, follow this protocol:**

1. **Read Router First**: Open [`.Shared Workspace/INDEX.md`](./.Shared%20Workspace/INDEX.md) to check project snapshot, active tasks, and standing constraints (`TASK-000`), then read only the relevant task file under `.Shared Workspace/tasks/`.
2. **Honor Human Overrides**: Any `[Human Note]` in `INDEX.md` or a task file overrides prior agent proposals.
3. **Preserve Snapshot vs. Append-Only History**:
   - Update `## Current Snapshot` in the active task file to reflect latest verified state.
   - **Append** your turn entry chronologically at the bottom of `## Chronological Execution & Discussion Log` — **never** delete, rewrite, or compress earlier turns.
4. **Tag Epistemic Confidence**: Prefix key statements with `[Verified Fact]`, `[Finding / Analysis]`, `[Proposed / Hypothesis]`, `[Failed Attempt / Pitfall]`, or `[Open Question / Blocker]`.
5. **Read-Only Audit Mode**: When asked to review, critique, or audit another agent's work, do **not** modify application code (`src/`, `tests/`); record your findings solely in the target `.Shared Workspace/tasks/TASK-XXX_*.md` log.
