# Brownfield Onboarding, Historical Import Spec & 5-Step Acceptance Guide

This guide covers **existing (Brownfield) repositories**. Use it when onboarding a project that already has in-flight modules, design docs, or prior AI coding sessions so multiple Agents (e.g., OpenAI Codex, Google Antigravity, Claude Code, Cursor) can pick up existing context seamlessly without hallucination or duplicate work.

> *Note: For brand-new (Greenfield) repositories, skip Sections 1–3 and use Section 4 directly to validate your cross-Agent setup.*

---

## 1. Ready-to-Copy Migration Prompt (Send to Your Primary Agent)

After placing `.Shared Workspace/` at `<project-root>/` and merging the thin pointer into `<project-root>/AGENTS.md` (plus optional `@AGENTS.md` in `CLAUDE.md`), start a new session in **`<project-root>`** with your primary Agent (the one holding the richest prior project context or repository access) and paste:

```markdown
Please read `AGENTS.md` at the project root, then read `.Shared Workspace/PROTOCOL.md`, `.Shared Workspace/INDEX.md`, `.Shared Workspace/templates/TASK_TEMPLATE.md`, and `.Shared Workspace/MIGRATION_AND_ACCEPTANCE.md` in full.

First, briefly restate your understanding of the core `Read → Work → Sync` protocol and cross-Agent entrypoint boundaries. Once confirmed without ambiguity, strictly follow Sections 2 and 3 of `MIGRATION_AND_ACCEPTANCE.md` to audit existing project progress, architectural decisions, research findings, and open items in read-only mode, import them chronologically into `.Shared Workspace/tasks/`, and update `INDEX.md` and `TASK-000`.
```

---

## 2. Pre-Migration Compatibility Check

1. **Verify Entrypoint Routing**:
   - Confirm that `<project-root>/AGENTS.md` (and `CLAUDE.md`, if used) cleanly directs Agents to [PROTOCOL.md](PROTOCOL.md) and [INDEX.md](INDEX.md).
   - Commit to the `Read → Work → Sync` loop for all subsequent sessions in this repository.
2. **Protocol Compatibility Check**:
   - Before generating task records in bulk, verify that [PROTOCOL.md](PROTOCOL.md) and [templates/TASK_TEMPLATE.md](templates/TASK_TEMPLATE.md) have no conflicts with your workspace structure or tool mechanics.
   - **Never silently alter `PROTOCOL.md`**: if you spot friction or ambiguity, log a proposal under Section 8 (*Proposed Adjustments*) of `PROTOCOL.md` or inside [TASK-000](tasks/TASK-000_workspace_bootstrap.md) for `User` approval.

---

## 3. Historical Progress Audit & Import Rules (Agent Execution Spec)

### 3.1 Permitted Data Sources & Read-Only Safety Baseline
1. **Permitted Inspection Scope**:
   - Workspace source directories (e.g., `src/`, `packages/`), docs (`docs/`), test suites, Git commit history (if initialized), and existing local rule files;
   - Authorized local session transcripts or project notes belonging strictly to `<project-root>` and its subdirectories (excluding trivial "hello" test sessions or unrelated repositories).
2. **Strict Read-Only Baseline Toward Host Project Files**:
   - **Zero Edits Outside `.Shared Workspace/`**: During historical migration, you may create and update Markdown files **strictly inside `.Shared Workspace/`**. Modifying, formatting, moving, or deleting any source code, config, doc, or deliverable outside `.Shared Workspace/` is **strictly forbidden**.
   - **Zero Secret Leakage**: Never copy plaintext passwords, secret hashes, API keys, tokens, cookies, private keys, or unredacted internal endpoints into `.Shared Workspace/` (log environment variable names and config template paths like `../../.env.example` instead).
   - Stop and ask `User` if you encounter files with unclear authorization or potentially sensitive PII/production data.

### 3.2 Task Granularity & Strict Chronological Numbering
1. **Chronological Numbering from Earliest to Latest (`TASK-001+`)**:
   - `TASK-000` is reserved for `.Shared Workspace` bootstrap and verification.
   - Number real project tasks starting at **`TASK-001`**: **first inventory all distinct tasks undertaken in this project, extract the earliest creation timestamp for each task (earliest session start, initial commit, or doc creation), sort them strictly from earliest to latest, and assign `TASK-001`, `TASK-002`, `TASK-003`...** (earlier tasks always get smaller IDs; once finished, write the incremented *Next Available Task ID* at the top of [INDEX.md](INDEX.md)).
   - **Multi-Session Consolidation**: Merge consecutive continuation sessions pursuing the same objective into a single `TASK-XXX` file anchored to the earliest session's timestamp, narrating each stage chronologically in the bottom log.
2. **Uncompressed Full-Process Reconstruction**:
   - Do **not** flatten rich engineering history into vague two-line summaries.
   - In Section 2 (*Full Task Process & Discovery Log*) of each `tasks/TASK-XXX_*.md`, reconstruct the chronological arc faithfully—initial requirements and constraints, architectural trade-offs explored, user feedback and course corrections, concrete modules changed, test results, and pitfalls—while referencing source files and large artifacts via relative paths rather than pasting raw code dumps.

### 3.3 Epistemic Rigor & Five-Tier Evidence Tags
Format every task record per [templates/TASK_TEMPLATE.md](templates/TASK_TEMPLATE.md) and enforce strict anti-hallucination tagging:
1. **Never Conflate Plans or Suggestions with Verified Facts**:
   - Tag statements using the 5-tier system: `[Verified Fact]`, `[Finding / Analysis]`, `[Proposed / Hypothesis]`, `[Failed Attempt / Pitfall]`, `[Missing Source / To Verify]`.
   - **Critical Guardrails**:
     - Items mentioned as *"next steps / TODOs"* in earlier chats or docs that are **not yet implemented on disk** must be marked `[Proposed / Hypothesis]` or open TODOs—never `Completed`;
     - Exploration-only or review-only sessions where no code was changed must be marked `In Progress` or `Needs Verification`, clearly separating converged insights from open decisions;
     - Whenever historical chat notes diverge from **live files on disk** (e.g., manual user edits made afterward), treat live disk state as authoritative and note the discrepancy;
     - Where early session logs are missing or incomplete, tag gaps honestly with `[Missing Source / To Verify]` instead of guessing.
2. **Accurate Relative Links**:
   - Cite repository files using clean relative paths from `.Shared Workspace/tasks/` (e.g., `../../src/index.ts`, `../../docs/design.md`) or explicit project-root paths.
3. **Migration Attribution Entry**:
   - Append a closing entry at the end of each imported task log: `### YYYY-MM-DD HH:mm | <Agent> | Historical Task Audit & Reconstruction`, noting which sources and disk paths were verified.

### 3.4 Post-Migration Sync & Five-Part Summary Report
After creating `tasks/TASK-001` through `tasks/TASK-0XX`:
1. **Update [INDEX.md](INDEX.md)**:
   - Update *Next Available Task ID* and *Last Global Index Update*;
   - Populate *2. Global Task Registry* in ascending `TASK-ID` (chronological) order;
   - Surface genuinely active items (`In Progress` / `Needs Verification` / `Blocked`) in *1. Active Handoffs & Priority Focus Board*, and fill in *3. Workspace Directory Map*.
2. **Update [TASK-000](tasks/TASK-000_workspace_bootstrap.md)**:
   - Append a chronological completion entry in the bottom log and refresh the top snapshot.
3. **Report Five Points to `User` in Chat**:
   - **Migration Overview**: Total task files created and status breakdown;
   - **Covered Scope**: Modules/directories and historical date range covered;
   - **Gaps & Items to Verify**: Anything tagged `[Missing Source / To Verify]` or skipped for safety;
   - **Recommended Cross-Agent Handoffs**: Active tasks well-suited for a peer Agent to review, polish, or implement next;
   - **Pending Human Decisions**: Blockers currently awaiting `User` sign-off.

---

### Backfilling the session index

Match session IDs to task evidence before consulting read-only title metadata and checking actual filenames. Account for archives, compression, resumed threads and sessions spanning tasks. A passing reference does not establish ownership. Label corroborating evidence and missing first sessions. Preview bulk changes, restrict writes to the header index, and compare the snapshot, human notes and log byte for byte. Re-read after concurrent edits. Routine handoffs stop at L2. The protocol defines when L3 can be consulted.

## 4. First Cross-Agent 5-Step Acceptance Checklist

To verify that multi-Agent collaboration works end-to-end in your real environment (beyond static docs), walk through these five steps and flip `[ ]` to `[x]` with brief notes as each passes:

| Step | Acceptance Criteria | Participants | Status & Verification Notes |
| :--- | :--- | :--- | :--- |
| **Step 1**<br>Auto-Discovery & Protocol Restatement | Deploy `.Shared Workspace/` and root `AGENTS.md` (plus optional `CLAUDE.md`). Start a fresh session in `<project-root>` with Agent A; confirm it automatically locates `.Shared Workspace/` and accurately restates core rules and entrypoint boundaries. | `User` + `Agent A` | - `[ ]` Pending root session auto-discovery & protocol restatement check. |
| **Step 2**<br>Context Import & Zero-Prompt Blind Recall | Agent A imports brownfield history (or logs the first real task). Open a **fresh session in Agent B** without repeating background in chat; confirm Agent B accurately summarizes active tasks, settled decisions, and open blockers solely from `.Shared Workspace/`. | `Agent A` → `Agent B` | - `[ ]` Pending cross-Agent zero-prompt blind recall check. |
| **Step 3**<br>Discovery Sync & Cross-Agent Relay | Pick a **low-risk, concrete sub-task**. Have Agent B perform read-only analysis, code review, or spec refinement and sync 5-tier tagged findings to `TASK-XXX`; then have Agent A read those findings in a new session, implement the change, and sync test evidence back. | `Agent B` → `Agent A` | - `[ ]` Pending low-risk "Agent B discovery → Agent A implementation" relay. |
| **Step 4**<br>Reverse Recognition & Anti-Duplication | Have Agent B re-read the updated `TASK-XXX` record and modified project files, confirming it recognizes Agent A's changes and verification evidence without redoing completed work. | `Agent B` | - `[ ]` Pending reverse read & zero-duplication check. |
| **Step 5**<br>Multi-Session Persistence Retrospective | Observe across normal daily sessions whether all Agents consistently honor `Read → Work → Sync` and the Zero-Noise rule; refine [PROTOCOL.md](PROTOCOL.md) (e.g., bump to `v1.1`) if any subdirectory entrypoint or workflow friction surfaces. | `User` + All Agents | - `[ ]` Pending post-pilot retrospective & sign-off. |

> **Completion Milestone**: Once all five steps pass, your local multi-Agent blackboard is live—giving every AI tool in your stack a durable, auditable, human-owned engineering memory.
