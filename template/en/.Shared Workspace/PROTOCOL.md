# Multi-Agent Shared Workspace Collaboration Protocol (Authoritative Spec)

- **Protocol Version**: `v1.2`
- **Scope**: `<project-root>/` and all subdirectories/modules within the workspace
- **Participants**: `User` (repository owner & final decision-maker) and participating AI coding agents (e.g., `Codex`, `Antigravity`, `Claude Code`, `Cursor`, etc.)

---

## 1. Purpose & Core Principles

1. **State Layer, Not a File Warehouse**: `.Shared Workspace/` tracks project-wide state, task progress, actionable findings, architectural decisions, and cross-Agent handoffs. All application source code, configs, docs, and build artifacts **remain in their original project paths**; shared records cite them via relative paths (e.g., `../../src/auth/middleware.ts` or `../../docs/architecture.md`) rather than duplicating source files or raw chat dumps.
2. **Read → Work → Sync**: Every Agent must restore relevant context from `.Shared Workspace/` before acting, and must write back **substantive deliverables** or **actionable findings** before ending (or pausing) its turn—decoupling durable project memory from ephemeral model sessions.
3. **Human-First & Zero-Friction Maintenance**:
   - Every file in `.Shared Workspace/` is plain Markdown with zero external databases, cloud services, or background daemons.
   - Direct human edits, status overrides, or free-form `[Human Note]` annotations carry **highest priority**. Subsequent Agents must honor them unconditionally and may tidy surrounding formatting without altering intent, **never reverting or silently overwriting human changes**.
4. **Loose Local Coupling, Zero Process Hijacking**: Agents coordinate strictly by reading and writing local Markdown files under `.Shared Workspace/`. No Agent is required—or expected—to spawn/hijack another Agent's CLI process, automate another tool's UI, share API credentials, or run background polling loops.

---

## 2. Directory Layout & Dot-Directory Access Tip

The workspace pairs a lightweight global routing index with complete, uncompressed per-task records (avoiding irrelevant context bloat via targeted routing rather than lossy log truncation):

```text
<project-root>/
├── AGENTS.md                                    # [Layer 0: Auto Entrypoint] Minimal thin pointer (CLAUDE.md can @AGENTS.md)
└── .Shared Workspace/
    ├── README.md                                # Quick guide, human maintenance manual & explicit wake-up prompt
    ├── PROTOCOL.md                              # [Layer 1: Authoritative Rules] This specification
    ├── INDEX.md                                 # [Layer 1: Global Router] Active handoffs, chronological task registry & dir map
    ├── MIGRATION_AND_ACCEPTANCE.md              # [On-Demand] Brownfield history import spec & 5-step acceptance checklist
    ├── templates/
    │   └── TASK_TEMPLATE.md                     # [On-Demand] Standard template for new task records
    ├── tasks/
    │   ├── TASK-000_workspace_bootstrap.md      # [Layer 2: Bootstrap Record] Shared workspace setup & cross-Agent verification
    │   └── TASK-XXX_<concise_topic_slug>.md     # [Layer 2: Full Task Record] Uncompressed chronological history of a single task
    └── archive/
        └── README.md                            # [Read-Only Reference] Inception notes & major protocol evolution background
```

> **Dot-Directory Explicit Path Tip**: Because `.Shared Workspace` starts with a leading dot (`.`) and contains a space, default search filters in CLI tools (`rg`, `fd`, `grep`) and IDE file indexers may skip hidden/dot directories. Agents should read files via **explicit paths** (e.g., `.Shared Workspace/INDEX.md`), and pass `".Shared Workspace"` explicitly (quoted) whenever searching inside this directory.

---

### Three levels of context and the session index

For a routine handoff, use L1 (the global index) to select a task, then read L2 (its snapshot, human notes and chronological log). Start work from L2. L3 is a pointer to the original local session. Never load `.jsonl` or `.jsonl.zst` during routine handoffs. Consult only the relevant turns when a source is marked `[Missing Source / To Verify]`, accounts conflict, or a human asks for the original wording.

In the task header, add one Session index row per related conversation. Record the tool, UI title (or label a first-turn summary), and the actual file under `~/` or `%USERPROFILE%`. Reuse the row when a thread resumes. Identify corroborating sessions as such. If the host has no title yet or the sandbox limits access, record the known ID, `[Title pending]` or `[Path unverified]`. Fill gaps when evidence is available within existing permissions. When Codex archives a session, match its ID in `archived_sessions/` and refresh the pointer. Another machine may lack the original file.

| Tool | Typical local transcript or lookup rule |
| --- | --- |
| Codex | `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl` or `~/.codex/archived_sessions/rollout-*.jsonl`. Check the configured home and the exact suffix, including `.zst`. |
| Claude Code | `~/.claude/projects/<encoded-project>/<session-id>.jsonl` under the active profile. |
| Antigravity | App default: `~/.gemini/antigravity/brain/<id>/.system_generated/logs/transcript.jsonl`. The IDE and CLI may have separate roots. Use the host's `transcriptPath`. |
| Cursor | A common local layout is `~/.cursor/projects/<project>/agent-transcripts/<id>/<id>.jsonl`. Use the host's `transcript_path` when available. Cloud-only sessions may have no local file. |

## 3. Standard Operating Procedure (SOP)

### 3.1 Before Work: Targeted Context Recovery & Disk Reality Check
1. **Load Protocol & Index**: On the first task turn of a session, read `PROTOCOL.md` (noting its version) and `INDEX.md`.
2. **Locate Relevant Tasks Only**: Check the *Active Handoffs* board and *Global Task Registry* in `INDEX.md` to identify the `TASK-ID`(s) matching the user's request, then **read only the relevant `tasks/<TASK-ID>_*.md` file(s)** rather than scanning unrelated task archives.
3. **Verify Prior Context Against Disk Reality**:
   - Inspect the `[Human Note]` block, *Current State Snapshot*, latest *Full Task Process & Discovery Log* entries, *Open Questions & Blockers*, and *Next Handoff* instructions.
   - If a prior session stopped mid-flight, or if target project files (e.g., under `src/` or `docs/`) have newer modification timestamps on disk than the latest shared log entry (indicating manual edits by the user), **inspect the live files on disk first** and treat disk reality + human edits as authoritative over stale snapshot assumptions.

### 3.2 During Work: Respect Scope & Coexist with Project Rules
1. **Honor Turn Boundaries**: When the user asks to *"research options first"*, *"review code only"*, or *"diagnose without editing"*, remain strictly read-only on project files until explicitly asked to implement changes.
2. **Coexist Non-Destructively with Host Rules**:
   - Follow all coding conventions, architectural constraints, test gates, and local rules defined in root `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/`, or module-level guidelines alongside this protocol.
   - Host project rules govern *how deliverables are built and verified*; `.Shared Workspace/` governs *how cross-session and cross-Agent state is remembered and handed off*.

### 3.3 After Work: Sync Substantive Progress vs. Zero-Noise Principle
1. **When You MUST Sync**:
   - **Substantive Deliverables**: Created, modified, or deleted code, configs, scripts, or docs, or ran builds, migrations, tests, or verifications.
   - **Discovery Work (Zero File Changes Still Count)**: Completed technical research, design trade-off analysis, code review, environment debugging, root-cause analysis, or proved an approach unviable. **Zero modified source files does NOT mean zero progress**—if your findings save the next session from repeating investigation, write them back.
   - **Interrupted or Partial Runs**: Stopped due to quota/rate limits, missing permissions/network access, external dependencies, or user pause—record what is done, exact stopping point, and unblocking criteria.
2. **When NOT to Sync (Zero-Noise Principle)**:
   - Purely general Q&A unrelated to repository state, casual chat, or read-only browsing that produced **no file edits, no new verification facts, no new findings, and no status changes**. Never append empty "checked files" noise.
   - *Distinction*: Running tests or inspecting code to confirm a concrete fact (e.g., *"Re-ran `npm test` (42/42 passing); confirmed no regression on main"*) is a valid `[Verified Fact]` and **should** be logged.
3. **Standard Sync Steps**:
   - For a brand-new task stream: claim the *Next Available Task ID* from `INDEX.md` (incrementing the counter), and create `tasks/<TASK-ID>_<concise_slug>.md` from `templates/TASK_TEMPLATE.md`.
   - Update the task file: **append** a chronological entry at the very bottom of Section 2 (*Full Task Process & Discovery Log*), then refresh Section 1 (*Current State Snapshot*: status, deliverables, findings/decisions, blockers, next handoff).
   - If task **status, next owner, summary, or blockers** changed, update the corresponding row(s) in `INDEX.md`.

---

## 4. Task IDs, Status Lifecycle & 5-Tier Evidence Tags

### 4.1 Stable Chronological Task IDs
- **Format & Reserved Bootstrap ID**: Use `TASK-XXX` (three-digit zero-padded, expanding naturally past `999`). **`TASK-000` is permanently reserved for `.Shared Workspace` bootstrap and cross-Agent verification**.
- **Strict Chronological Ordering (`TASK-001+`)**: All project tasks starting from `TASK-001` are numbered **strictly in chronological order from earliest to latest according to when the task (or its earliest session / inception) was first created—earlier tasks always receive smaller numbers**. Subsequent new tasks claim and increment *Next Available Task ID* at the top of `INDEX.md`.
- **Permanent Stability**: Once assigned, a `TASK-ID` is bound to that task forever and never reused or renumbered, even if its title or filename slug is refined later.
- **Granularity**: Each distinct objective maps to one `tasks/TASK-XXX_*.md` file (multi-session continuations of the same objective stay in one file anchored to the earliest session timestamp; trivial "hello" test pings are excluded). Independent spin-off tasks get a new `TASK-ID` cross-linked via *Related Task IDs*.

### 4.2 Seven Standard Statuses
| Status | Definition |
| :--- | :--- |
| `Pending` | Scoped or requested, but substantive investigation or implementation has not started |
| `In Progress` | Active research, design, implementation, documentation, or debugging underway |
| `Needs Verification` | Stage deliverable, patch, or review completed by an Agent; awaiting `User` approval or peer Agent cross-check |
| `Blocked` | Halted by external dependencies, missing credentials/environments, or unresolved product decisions (must state unblocking criteria) |
| `Ongoing` | Recurring or standing maintenance workflow (e.g., periodic release checks, living benchmark/spec maintenance) |
| `Completed` | All objectives delivered and verified with no remaining action items |
| `On Hold` | Explicitly paused, cancelled, superseded, or archived by `User` decision |

### 4.3 Five-Tier Evidence Tags (Anti-Hallucination Rule: Never State Hypotheses as Facts)
Tag key statements in snapshots and logs to make epistemic confidence explicit:
- `[Verified Fact]`: Objective truth backed by live local files, build/test output, runtime logs, or explicit `User` confirmation—**must cite relative file paths, command output summaries, or concrete anchors**.
- `[Finding / Analysis]`: Reasoned conclusions from code reading, static inspection, or environment checks—must note inspected scope and untested boundaries.
- `[Proposed / Hypothesis]`: Candidate designs, suspected root causes, or unapproved plans. **Downstream Agents must NEVER treat `[Proposed / Hypothesis]` items as settled facts or approved specs.**
- `[Failed Attempt / Pitfall]`: Approaches empirically proven broken, exact error symptoms, and root causes—logged so future sessions never repeat the same dead end.
- `[Missing Source / To Verify]`: Gaps in historical records, ambiguous external requirements, or discrepancies between prior notes and live disk files requiring `User` clarification.

---

## 5. Attribution & Two-Zone Write Isolation

1. **Unified Signature Format**: Stamp every snapshot update and log header as `YYYY-MM-DD HH:mm | <Role>` (e.g., `2026-12-06 14:30 | Codex`, `2026-12-06 16:10 | Antigravity`, `2026-12-06 17:00 | Claude Code`, `2026-12-06 18:00 | User`).
2. **Two-Zone Write Isolation (Conflict & Data-Loss Prevention)**:
   - **Top Zone — *Current State Snapshot* (Collaborative Evolving View)**: Gives the next reader a 30-second executive summary. Later writers refresh status, deliverables, blockers, and next handoff to reflect latest reality. However, **overturning or altering a previously recorded settled decision or `[Verified Fact]` requires fresh empirical evidence or explicit `User` instruction**, accompanied by an explanation in the bottom log—never silently erase peer conclusions. Escalate irreconcilable conflicts under *Open Questions & Blockers* for `User` resolution.
   - **Bottom Zone — *Full Task Process & Discovery Log* (Strictly Chronological Append-Only)**: Always append new entries at the **very end** of the file in chronological order (earliest to latest). **Never edit, merge, compress, or delete existing log entries written by another Agent or human**; if an earlier note turns out inaccurate, post a correction in your newly appended log entry.
3. **Uncompressed Full-Process Fidelity**:
   - Do not apply arbitrary line-count truncation or lossy summarization to `tasks/TASK-XXX_*.md`.
   - Preserve the rich, faithful narrative of each task—initial requirements, design trade-offs, user feedback and course corrections, concrete code/doc changes, test outputs, and pitfalls—so any incoming session can reconstruct the full trajectory without guesswork (while citing large source files and binary deliverables via relative paths).

---

## 6. Secret Redaction & Security Boundaries

1. **Zero Secrets in `.Shared Workspace/`**: Never write plaintext passwords, secret hashes, API keys, bearer tokens, cookies, private keys, production connection strings, or unredacted PII into any `.Shared Workspace/` file (reference environment variable names, test role names, and template paths such as `../../.env.example` instead).
2. **Stop-and-Ask on Sensitive Files**: If you encounter restricted, confidential, or potentially sensitive production data files whose authorization is unclear, stop reading/copying immediately and ask `User` before proceeding.
3. **Clean External Deliverables**: Attribute Agent roles honestly inside `.Shared Workspace/`, while keeping customer-facing docs, release notes, and formal deliverables aligned with the host project's external style guidelines.

---

## 7. Honest Entry-Loading Boundaries Across Mainstream Agents

Different AI coding tools discover project-level instruction files differently. Known operational boundaries and mitigations:

| Agent / Tool | Default Auto-Loaded Entrypoint | Known Boundaries & Limitations | Recommended Mitigation |
| :--- | :--- | :--- | :--- |
| **OpenAI Codex** | `AGENTS.override.md` / `AGENTS.md` along CWD-to-`.git` root chain | 1. If `<project-root>` has **no `.git`**, launching inside a subdirectory (e.g., `src/web/`) will **not** walk up to root `AGENTS.md`;<br>2. **Existing historical sessions** do not auto-reload newly added/edited startup `AGENTS.md`. | 1. Launch new sessions at `<project-root>`;<br>2. For existing sessions or non-`.git` subdirectory launches, send the one-line wake-up prompt in `README.md`. |
| **Google Antigravity** | `GEMINI.md` / `AGENTS.md` in Workspace root & hierarchy | Auto-loads when `<project-root>` is opened as the Workspace; opening a child subfolder alone as the Workspace will not walk above that folder. | Open `<project-root>` as Workspace, or explicitly reference `@[.Shared Workspace/PROTOCOL.md]` / send the wake-up prompt. |
| **Claude Code** | `CLAUDE.md` (supports `@path` imports) | Reads `CLAUDE.md` natively rather than `AGENTS.md` by default; already-open sessions have similar mid-session refresh limits. | Add `@AGENTS.md` (or paste `AGENTS.snippet.md`) into `<project-root>/CLAUDE.md` to maintain a single source of truth. |
| **Cursor / Other `AGENTS.md`-aware IDEs** | Root `AGENTS.md` or `.cursor/rules/*.mdc` | Depends on workspace root level and `AGENTS.md` toggle in IDE settings. | Open `<project-root>` as workspace root; optionally add a thin `.cursor/rules/` pointer to `.Shared Workspace/PROTOCOL.md`. |

> **Single Source of Truth**: Keep root `AGENTS.md` / `CLAUDE.md` pointers minimal. Maintain detailed protocol rules exclusively in `.Shared Workspace/PROTOCOL.md` to prevent rule drift.

---

## 8. Incremental Protocol Evolution & Maintenance

1. **Direct Human Edits**: `User` may edit `PROTOCOL.md`, `INDEX.md`, or `templates/TASK_TEMPLATE.md` at any time. Agents always follow the latest text on disk regardless of whether the version badge was bumped.
2. **Agent-Proposed Refinements (No Silent Edits)**: If an Agent spots ambiguity, friction, or tool incompatibility in this protocol, **do not silently rewrite `PROTOCOL.md`**; log the issue and proposed wording under *Proposed Adjustments* below or in `TASK-000`, then update the spec and bump the version (`v1.0` → `v1.1`) once `User` approves.
3. **Additive Extensions**: Future optional hooks, worktree conventions, or review checklists can be mounted additively without breaking existing `tasks/TASK-XXX_*.md` records.

### Proposed Adjustments
- *(None yet. Agents may register protocol improvement proposals here for `User` review.)*

### Changelog
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| `v1.2` | 2026-12-06 | Maintainers | Added three context levels, portable session pointers and cold lookup rules. |
| `v1.0` | `YYYY-MM-DD` | `User` / Bootstrap Agent | Initialized universal Multi-Agent Shared Workspace Protocol (`Read → Work → Sync`, chronological `TASK-ID`s, 7 statuses, 5-tier evidence tags, Two-Zone snapshot + append-only log isolation, and cross-tool entrypoint boundaries). |
