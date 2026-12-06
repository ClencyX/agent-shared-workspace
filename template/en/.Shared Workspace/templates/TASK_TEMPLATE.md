# TASK-XXX: <Concise Task Title>

- **Task ID**: `TASK-XXX`
- **First Created**: `YYYY-MM-DD HH:mm` *(Timestamp of earliest session start or task inception)*
- **Current Status**: `In Progress` *(Valid: Pending / In Progress / Needs Verification / Blocked / Ongoing / Completed / On Hold)*
- **Related Project Paths**: `../../src/<module>/`, `../../docs/<spec>.md`

**Session index**

| Tool | UI title or first-turn summary | Local transcript path |
| --- | --- | --- |
| [Tool pending] | [Title pending] | [Path unverified, enter known ID if available] |

Reuse a row for a resumed session. Enter known metadata and leave unknown paths pending. Routine reads stop at L2.

- **Local Rules / Specs**: `None` *(If applicable, e.g., `../../packages/web/AGENTS.md`)*
- **Related Task IDs**: `None` *(Upstream/downstream task links, e.g., `TASK-001`)*
- **Last Updated**: `YYYY-MM-DD HH:mm | <Codex / Antigravity / Claude Code / Cursor / User>`

---

## 1. Current State Snapshot

> **Human Notes** (Direct instructions from `User` stay at the very top and always carry **highest priority**):
> - *(None)*

### 1.1 Goal & Scope Boundaries
- **Core Goal**: State in 1–3 sentences what problem this task solves and what deliverable is expected.
- **Scope & Constraints**: Clarify what is explicitly **out of scope** for the current stage, plus environment or safety rules (e.g., *"Read-only design review—do not edit source files yet"*, *"No new runtime dependencies"*, *"Do not overwrite manual config tweaks"*).

### 1.2 Completed Deliverables & Evidence Paths
- `[Verified Fact]` Concise summary of completed work and test/verification status → Evidence: `../../src/...`

### 1.3 Key Findings, Settled Decisions & Pitfalls
- `[Verified Fact]` Settled architectural choices, API contracts, or explicit `User` preferences (cite rationale so future sessions do not relitigate).
- `[Finding / Analysis]` Valuable zero-file-change insights from code inspection or debugging (state inspected scope and untested boundaries).
- `[Failed Attempt / Pitfall]` Approaches empirically proven unviable, exact errors, and root causes so peer Agents avoid repeating dead ends.
- `[Proposed / Hypothesis]` Unapproved candidate designs or unverified hypotheses (**downstream Agents must NOT execute these as settled facts**).

### 1.4 Open Questions & Blockers
- `[Missing Source / To Verify]` External dependencies, missing context, or trade-offs awaiting `User` decision (write *"None"* if unblocked).

### 1.5 Next Handoff
- **Suggested Next Owner**: `<Any Agent / Specific Agent / Awaiting User Decision>`
- **Recommended Entry Steps**:
  1. Exact file(s) to inspect first, precondition to check, or concrete change to execute next;
  2. Acceptance / verification criteria for the next milestone.

---

## 2. Full Task Process & Discovery Log

> **Chronological Append-Only Zone (Always append at the very bottom)**: Do **not** truncate or lossily compress this log. Record the complete, faithful trajectory of the task in chronological order—requirements, trade-offs, user feedback and corrections, concrete edits, verification outputs, and pitfalls. Append a new section `### YYYY-MM-DD HH:mm | <Role> | <Concise Action Summary>` at the bottom after each session. **Never edit, compress, or delete prior entries written by others**; post corrections in a newly appended entry if needed.

### YYYY-MM-DD HH:mm | <Agent / User> | <Stage or Turn Summary>
- **Context & Input**: User request, constraints, or feedback for this turn.
- **Execution & Reasoning**: Files inspected, options weighed, diagnostic steps, or changes implemented.
- **Outputs & Tagged Findings**: Created/modified relative file paths, or key findings and pitfalls tagged with the 5-tier evidence labels.
- **Verification & Stopping State**: Tests/builds/checks executed, remaining untested boundaries, and exact stopping point.
