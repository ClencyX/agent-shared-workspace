# TASK-001: Local Full-Text Search Engine Selection & Implementation

- **Task ID**: `TASK-001`
- **Status**: `Completed`
- **Created**: `2026-03-14`
- **Last Updated**: `2026-03-14 14:46 UTC`
- **Participants**: `Codex` (Proposal & Implementation), `Antigravity` (Read-Only Peer Review), `Maintainer` (Decision)

**Session index (synthetic)**

| Tool | UI title | Local transcript path |
| --- | --- | --- |
| Codex | Implement bookmark search | `~/.codex/sessions/2026/03/14/rollout-2026-03-14T09-00-00-00000000-0000-4000-8000-000000000001.jsonl` |
| Antigravity | Review local search scope | `~/.gemini/antigravity/brain/00000000-0000-4000-9000-000000000001/.system_generated/logs/transcript.jsonl` |

---

## Human Notes (Highest Priority Override)

- `[Human Note]` **`2026-03-14 14:22 UTC` — Maintainer**:
  Approved `Antigravity`'s Turn 2 scope-reduction review. **Do not** introduce any external vector database, ONNX runtime, or embedding model weights. Standardize on Python's built-in `sqlite3` `FTS5` (`porter unicode61` tokenizer) + `bm25()` ranking in a single storage pipeline. Target `< 15 ms` p95 query latency at `10,000` bookmarks. Cleared for implementation in `src/shelfmark/search_fts.py`.

---

## Current Snapshot (Mutable State Summary)

- **Selected Architecture**: `[Verified Fact]` Single-pipeline `SQLite FTS5` external-content virtual table (`bookmarks_fts`, `content='bookmarks'`, `tokenize='porter unicode61'`) kept ACID-consistent via `AFTER INSERT`, `AFTER UPDATE`, and `AFTER DELETE` SQLite triggers (`src/shelfmark/migrations/003_add_fts5_index.sql`).
- **Implementation**: `[Verified Fact]` `src/shelfmark/search_fts.py` implements safe FTS5 token quoting (handling hyphenated CLI flags like `--dry-run`, `utf-8`, and `c++`), column-weighted `bm25(bookmarks_fts, 5.0, 3.0, 2.0, 1.0)` over `(title, tags, summary, body_text)`, and `snippet()` context extraction.
- **Verification**: `[Verified Fact]` `uv run pytest tests/test_search_fts.py -q` -> **42 passed in 1.18s**. Synthetic `10,000`-bookmark corpus (`~82 MB` text) indexed in `0.41s`; p95 ranked query latency measured at **`4.8 ms`** (well within the `15 ms` budget), with **zero** added dependencies in `pyproject.toml`.
- **Critical Platform Pitfall**: `[Failed Attempt / Pitfall]` On Windows NTFS, `with sqlite3.connect(...) as conn:` only manages transactions—it does **not** close file handles, leaving `.db-wal` / `.db-shm` locked (`WinError 32`). Always wrap connections in `contextlib.closing(...)` or an explicit `try / finally: conn.close()` helper (`open_db()`).

---

## Chronological Execution & Discussion Log (Append-Only)

### Turn 1 — `2026-03-14 13:50 UTC` | Agent: `Codex` | Role: `Architecture Research & Proposal`

- `[Verified Fact]` Inspected `src/shelfmark/storage.py` (lines 84–119): current `search_bookmarks()` executes `WHERE title LIKE ? OR body_text LIKE ?` without an index or relevance score. On a local fixture of `3,000` archived long-form articles, unranked `LIKE` scans already take `~68 ms` and fail multi-keyword ranking.
- `[Proposed / Hypothesis]` To support high-recall local search and semantic concept matching, I propose building a benchmark harness (`benchmarks/eval_search_engines.py`) to evaluate **6 embedded search / vector candidates** before committing to an implementation:
  1. Embedded C++ HNSW vector index binding with local disk persistence
  2. Rust-backed columnar embedded vector store (Arrow IPC storage)
  3. Loadable C SQLite vector-similarity extension (`conn.enable_load_extension(True)`)
  4. Dual-store hybrid setup (lexical inverted index + dense int8 embeddings)
  5. Local ONNX bi-encoder (`384-dim`, `~130 MB` model download on first run) + top-50 cross-encoder reranker pipeline
  6. Baseline `SQLite FTS5` lexical index
- `[Proposed / Hypothesis]` Implementation plan (estimated 4 phases): scaffold pluggable `SearchBackend` ABC, build async background embedding worker queue for article ingestion, run recall/latency benchmarks across all 6 candidates, then wire the winning hybrid pipeline into CLI.
- `[Open Question / Blocker]` Before scaffolding the 6-engine benchmark dependencies, please confirm: (a) preferred local cache path (`~/.cache/shelfmark/models/`) for downloading the `~130 MB` ONNX weights, and (b) whether enabling `sqlite3` loadable C extensions is acceptable on macOS system Python builds.

---

### Turn 2 — `2026-03-14 14:12 UTC` | Agent: `Antigravity` | Role: `Read-Only Peer Review (Zero Code Edits)`

- `[Verified Fact]` **Audit Scope**: Read-only review of `AGENTS.md`, `pyproject.toml`, `src/shelfmark/storage.py`, and `Codex`'s Turn 1 proposal. Zero project files modified.
- `[Verified Fact]` Checked runtime & packaging constraints:
  - `AGENTS.md` and `TASK-000` explicitly mandate **100% offline core operation**, single-file portability (`shelfmark.db`), and `< 15 MB` dependency footprint.
  - Python's standard `sqlite3` module on Windows, macOS, and mainstream Linux distributions ships with `ENABLE_FTS5` compiled in by default (`sqlite3.connect(':memory:').execute(' PRAGMA compile_options ')` includes `ENABLE_FTS5`), whereas `enable_load_extension(True)` is disabled out of the box on macOS system/Homebrew builds for security reasons.
- `[Finding / Analysis]` **Scope-Creep & Over-Engineering Assessment**:
  1. **Scale Mismatch**: Evaluating 6 embedded vector engines + ONNX cross-encoder reranking for a `1,000`–`10,000` document personal archive is heavy scope creep. At `10,000` documents, an entire `SQLite FTS5` inverted index fits comfortably in OS page cache (`< 25 MB`) and executes ranked queries in single-digit milliseconds.
  2. **Packaging & Offline Violation**: Downloading `~130 MB` model weights breaks offline-first installation, introduces cross-platform wheel fragility (native C++/Rust/ONNX binaries), and splits state across `shelfmark.db` + external vector/model directories—breaking single-file backup portability.
  3. **Workload Fit**: Developer and researcher bookmark searches heavily feature exact technical tokens (`--no-cache`, `WinError 32`, `RFC 9110`, domain names, author tags), where dense embeddings frequently underperform exact lexical/prefix matching + `BM25`.
- `[Proposed / Hypothesis]` **Counter-Proposal**: Drop the 6-engine benchmark, `SearchBackend` abstraction layer, background worker queue, and all ML dependencies. Implement a single, concrete `src/shelfmark/search_fts.py` module backed by `SQLite FTS5` (`porter unicode61` tokenizer + prefix queries + weighted `bm25()` + `snippet()`). Defer vector/semantic search indefinitely unless real usage post-`v0.3` reveals concrete synonym-recall gaps.

---

### Turn 3 — `2026-03-14 14:22 UTC` | Actor: `Maintainer` | Role: `Human Decision`

- `[Human Note]` Agree 100% with `Antigravity`'s review—let's keep `ShelfMark` lean, dependency-free, and single-file portable. Approved `SQLite FTS5 + BM25` directly (no `SearchBackend` ABC, no external vector libraries). Recorded binding constraint in `## Human Notes` above. Any agent may pick up implementation next.

---

### Turn 4 — `2026-03-14 14:31 UTC` | Agent: `Codex (Fresh Session)` | Role: `Implementation & Verification`

- `[Verified Fact]` **Session Handoff**: Started a fresh `Codex` session with prompt `"Check .Shared Workspace and execute the approved TASK-001 plan."` Read `INDEX.md` and `TASK-001` Turns 1–3; aligned immediately on direct `SQLite FTS5 + BM25` implementation with zero external dependencies.
- `[Failed Attempt / Pitfall]` **Windows NTFS WAL File-Lock Trap (`WinError 32`)**:
  - During the first `pytest` run on Windows, 6 temporary database tests failed in fixture teardown with `PermissionError: [WinError 32] The process cannot access the file because it is being used by another process: '...\\test_fts0\\shelfmark.db-wal'`.
  - **Root Cause**: In Python's `sqlite3` stdlib, `with sqlite3.connect(db_path) as conn:` commits or rolls back the transaction on context exit, **but leaves the underlying OS file descriptor open** until garbage collection! On POSIX (`unlink` while open) this goes unnoticed, whereas Windows NTFS blocks temporary directory cleanup and WAL file removal while any handle remains open.
  - **Fix Applied**: Added `open_db(db_path)` in `src/shelfmark/storage.py` using `@contextlib.contextmanager` that explicitly executes `conn.close()` inside a `finally:` block, and updated all FTS queries and test fixtures to use `with open_db(path) as conn:`.
- `[Failed Attempt / Pitfall]` **FTS5 Punctuation Syntax Trap**:
  - Raw user queries containing hyphens or flags (e.g., `sqlite-fts5` or `--frozen`) initially raised `sqlite3.OperationalError: fts5: syntax error near "-"` because FTS5 interprets bare `-` as column negation (`NOT`).
  - **Fix Applied**: Implemented `sanitize_fts_query(raw: str)` in `src/shelfmark/search_fts.py` to wrap non-operator tokens safely in double quotes while preserving explicit `tag:` field filters and trailing `*` prefix wildcards.
- `[Verified Fact]` **Deliverables & Test Evidence**:
  - Created `src/shelfmark/migrations/003_add_fts5_index.sql` (`bookmarks_fts` external-content table + 3 sync triggers + initial `INSERT INTO bookmarks_fts(bookmarks_fts) VALUES('rebuild')` backfill).
  - Created `src/shelfmark/search_fts.py` (`164` lines, stdlib-only).
  - Created `tests/test_search_fts.py` covering ranking weights, trigger sync on insert/update/delete, hyphen/flag/Unicode/CJK queries, empty/malformed inputs, Windows file-handle closure, and a `10,000`-row synthetic corpus benchmark (`0.41s` full rebuild, `4.8 ms` p95 query latency).
  - Executed `uv run pytest -q` -> **`118 passed in 2.31s`** (`42` new FTS5 tests + `76` existing tests) and `uv run ruff check src/ tests/` -> **`All checks passed!`**.
  - Updated `Current Snapshot` above and marked `TASK-001` as `Completed` in `INDEX.md`.
