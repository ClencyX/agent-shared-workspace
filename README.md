# Agent Shared Workspace

English | [简体中文](README.zh-CN.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20(Pure%20Markdown)-success.svg)](#architecture--workflow)
[![Protocol](https://img.shields.io/badge/Protocol-v1.0-informational.svg)](template/en/.Shared%20Workspace/PROTOCOL.md)
[![PRs & Discussions Welcome](https://img.shields.io/badge/PRs%20%26%20Discussions-Welcome-brightgreen.svg)](CONTRIBUTING.md)

A zero-dependency **Multi-Agent Shared Workspace** protocol built on a local **Markdown Blackboard Architecture** (`.Shared Workspace/`). Designed for reliable **Cross-Agent Handoff** and **Decoupling Context from Ephemeral Models**, it mounts non-destructively via thin pointers in `AGENTS.md` and `CLAUDE.md` so heterogeneous coding agents—such as **OpenAI Codex**, **Google Antigravity**, **Claude Code**, and **Cursor**—can share verified state, read-only review findings, and dead-end pitfalls on disk without background daemons or CLI wrapper coupling.

> **For AI Agents visiting this repository:** Read [`llms.txt`](llms.txt) for structured 4-step self-bootstrap instructions, or see [`AGENTS.md`](AGENTS.md).

---

## Why / Creation Motivation

Modern AI-assisted engineering rarely happens inside one single chat window or one vendor's model:

1. **The Human Clipboard Bottleneck in Multi-Vendor Workflows**: Developers frequently combine different agents for what each does best—for instance, pairing one agent's deep codebase reasoning or audit discipline with another agent's fast terminal execution or UI iteration. Because session histories are siloed inside proprietary local databases or cloud threads, the human developer ends up acting as a manual copy-paste router across windows.
2. **Rule Drift & Repeated Pitfalls Across Long or Fresh Sessions**: As a single thread grows long, context compaction blurs earlier constraints; starting a clean thread or switching models wipes out *negative knowledge* (why a seemingly obvious library deadlocked on Windows, or why a schema change was rejected two days ago), causing the next session to step into the exact same trap.
3. **Why Not Tightly Coupled CLI-to-CLI Auto-Invocation First?**: Having Agent A spawn Agent B's CLI in a hidden subprocess loop introduces heavy configuration coupling, opaque background token burn, nested sandbox/approval friction, and legitimate concerns around platform rate-limiting or automated-abuse false positives. A passive, file-based blackboard on local disk achieves clean asynchronous collaboration with zero daemons, zero extra API plumbing, and complete human transparency.

---

## Core Significance

### 1. Context-Model Decoupling
Treat AI models and chat sessions as **interchangeable shift engineers**, not sole custodians of project memory. Every task's objective, active blockers, verified file paths, and chronological reasoning live inside `<project-root>/.Shared Workspace/`.
- Start a brand-new session at any time when context gets noisy—zero re-explanation required.
- Switch freely across vendors mid-task if one model hits quota limits or stalls on a blind spot.
- Relocate the entire workspace folder across drives or machines without breaking project memory, because state travels with the directory itself.

### 2. Syncing Discoveries & Evidence Levels, Not Just Git Diffs
`git log` and `git diff` record *what code changed*, not *what was investigated, debated, or falsified*. In multi-agent handoffs, the most dangerous failure mode is **cross-model hallucination contagion**: Agent A jots down a speculative design idea, and Agent B reads it in the next session assuming it is already implemented and verified.

Agent Shared Workspace solves both problems structurally:

- **Five-Level Evidence Tags (Blocking Hallucination Contagion)**:

  | Evidence Tag | Meaning & Verification Requirement |
  | :--- | :--- |
  | `[Verified Fact]` | Directly confirmed on disk, by test execution, or command output. Must cite concrete relative paths or artifacts. |
  | `[Finding / Analysis]` | Conclusions from read-only code audits, architecture reviews, or root-cause analysis (even with zero source code edits). |
  | `[Proposed / Hypothesis]` | Unexecuted plans, candidate designs, or assumptions awaiting human sign-off or empirical testing. |
  | `[Failed Attempt / Pitfall]` | Ruled-out approaches, environment locks, or edge-case traps documented so future sessions never repeat them. |
  | `[Missing Source / To Verify]` | Historical context or external claims whose primary on-disk evidence has not yet been verified. |

- **Two-Zone Read/Write Isolation (Preventing Silent Overwrites)**:
  Every task file (`tasks/TASK-NNN_*.md`) is split into two strict zones:
  1. **Top Zone — `Current State Snapshot`** *(Mutable)*: Concise summary of current status, confirmed facts, open blockers, and next actions for sub-10-second context recovery.
  2. **Bottom Zone — `Chronological Append-Only Process & Discovery Log`** *(Immutable History)*: Ordered strictly from oldest to newest. Incoming agents **append** their turn at the bottom with agent/model attribution and timestamp, and are forbidden from truncating, compressing, or rewriting prior turns from other agents.

### 3. Cross-Vendor Review & Human Sovereignty
- **Heterogeneous Checks & Balances**: Zero-code investigation and critique are first-class deliverables. Agent A can draft an architecture proposal (`[Proposed / Hypothesis]`), Agent B can enter read-only to challenge scope creep (`[Finding / Analysis]`), and Agent A can later implement the narrowed plan—or Agent B can run an independent SHA-256 integrity audit after Agent A migrates files. (See the full walkthrough in [`examples/synthetic-project/`](examples/README.md).)
- **Supreme Human Authority (`[Human Note]`)**: Humans never need to format protocol boilerplate. Dropping a one-line `[Human Note]` anywhere in a task file or `INDEX.md` overrides conflicting agent proposals immediately, and agents strictly respect user-assigned task boundaries without unprompted scope expansion.
- **Candid Auto-Loading Boundaries**: Rather than claiming magical "100% automatic enforcement" in every terminal edge case, this repository documents exact host loading behaviors and simple fallbacks in [`docs/AGENT_LOADING_MATRIX.md`](docs/AGENT_LOADING_MATRIX.md).

---

## Architecture & Workflow

```mermaid
flowchart TD
    Human["Human Developer ([Human Note] Highest Priority)"]
    Entry["Host Root Entry: AGENTS.md / CLAUDE.md (Non-Destructive Thin Pointer)"]

    subgraph Blackboard[".Shared Workspace/ (Local Markdown Blackboard)"]
        Protocol["PROTOCOL.md (Rules, 5 Evidence Tags, SOP)"]
        Index["INDEX.md (Active Handoff Board & Task Registry)"]
        subgraph TaskFile["tasks/TASK-NNN_topic.md"]
            Snapshot["Top Zone: Current State Snapshot (Mutable Quick Recovery)"]
            AppendLog["Bottom Zone: Chronological Append-Only Log (Never Overwrite History)"]
        end
    end

    AgentA["Agent A (e.g., OpenAI Codex)"]
    AgentB["Agent B (e.g., Google Antigravity)"]
    AgentC["Agent C (e.g., Claude Code / Cursor)"]

    Human -->|"Assigns bounded task or writes [Human Note]"| Blackboard
    Entry -->|"Routes startup session"| Protocol
    Entry -->|"Routes startup session"| Index
    Index -->|"Locates target TASK-NNN"| TaskFile

    AgentA <-->|"1. Read Snapshot + Disk -> 2. Work -> 3. Update Top & Append Bottom"| TaskFile
    AgentB <-->|"Read-only review, audit, or cross-session handoff"| TaskFile
    AgentC <-->|"Seamless continuation in fresh session"| TaskFile
```

### How It Mounts Inside Your Project

```text
<your-project-root>/
├── AGENTS.md                        # Existing project rules kept intact + thin pointer snippet
├── CLAUDE.md                        # Optional: @AGENTS.md import for Claude Code
├── src/ ...                         # Your project files (untouched by protocol structure)
└── .Shared Workspace/               # Self-contained cross-agent blackboard
    ├── README.md                    # Human quick guide & 1-line session wake-up prompt
    ├── PROTOCOL.md                  # Collaboration SOP, status enum & 5 evidence levels
    ├── INDEX.md                     # Global task registry, active handoff board & directory map
    ├── MIGRATION_AND_ACCEPTANCE.md  # Brownfield session archaeology & 5-step acceptance check
    ├── templates/
    │   └── TASK_TEMPLATE.md         # Standard two-zone task record template
    ├── tasks/
    │   ├── TASK-000_workspace_bootstrap.md
    │   └── TASK-001_your_first_task.md
    └── archive/
        └── README.md
```

### Repository Layout (`ClencyX/agent-shared-workspace`)

```text
agent-shared-workspace/
├── llms.txt                         # AI-first discovery & 4-step self-bootstrap map
├── AGENTS.md                        # Guide for visiting AIs & repo maintainer AIs
├── README.md                        # Primary English documentation
├── README.zh-CN.md                  # Full Simplified Chinese documentation
├── CHANGELOG.md                     # Bilingual release history
├── CONTRIBUTING.md                  # Contribution & reference-sharing guide
├── CONTRIBUTING.zh-CN.md            # Simplified Chinese contribution guide
├── template/
│   ├── en/                          # Ready-to-use English template + AGENTS.snippet.md
│   └── zh-CN/                       # Ready-to-use Chinese template + AGENTS.snippet.md
├── skills/
│   └── shared-workspace/SKILL.md    # Portable Agent Skill package
├── examples/
│   ├── README.md                    # Bilingual guide to synthetic walkthroughs
│   └── synthetic-project/           # "ShelfMark" 4-turn cross-agent review & SHA-256 audit demo
└── docs/
    ├── AGENT_LOADING_MATRIX.md      # Empirical instruction loading boundaries across agents
    └── LANDSCAPE_AND_REFERENCES.md  # Respectful pattern comparison & community reference index
```

---

### How far to read during a handoff

Use **L1, the global index**, to select a task. Read **L2, its task chronicle**, for the current snapshot, human notes and log. Access **L3, the local original session**, only for missing evidence, conflicting accounts or a human request for exact wording. The task header records the tool, title or summary, and home-relative path. See the [loading matrix](docs/AGENT_LOADING_MATRIX.md) for common locations.

## Quickstart (3 Zero-Friction Ways)

### Option 1: One-Prompt AI Bootstrap (Recommended)
Paste the prompt below into **OpenAI Codex**, **Google Antigravity**, **Claude Code**, or **Cursor** opened at your project root:

```text
Please read https://github.com/ClencyX/agent-shared-workspace (start with llms.txt and template/en/) and initialize a `.Shared Workspace/` collaboration layer in my current project root.
Important rules:
1. Inspect my existing AGENTS.md / CLAUDE.md first—preserve 100% of my existing project rules and merge only the minimal thin pointer from AGENTS.snippet.md.
2. Scaffold `.Shared Workspace/` from `template/en/.Shared Workspace/` and populate the Workspace Directory Map in INDEX.md using verified on-disk directories without modifying any source code.
3. If this is an ongoing project with existing files or history, summarize how we can run the brownfield migration workflow in MIGRATION_AND_ACCEPTANCE.md next.
```

### Option 2: Copy Template Manually
1. Copy [`template/en/.Shared Workspace`](template/en/.Shared%20Workspace) (or [`template/zh-CN/.Shared Workspace`](template/zh-CN/.Shared%20Workspace) for Chinese workspaces) into your project root.
2. Append the routing snippet from [`template/en/AGENTS.snippet.md`](template/en/AGENTS.snippet.md) to your root `AGENTS.md` (and add `@AGENTS.md` to `CLAUDE.md` if you use Claude Code).

### Option 3: Install as a Portable Agent Skill
Copy [`skills/shared-workspace/SKILL.md`](skills/shared-workspace/SKILL.md) into your agent's local skills directory (for example, `~/.codex/skills/shared-workspace/SKILL.md`, `~/.claude/skills/shared-workspace/SKILL.md`, or your Antigravity skills folder) to invoke workspace initialization and handoff sync across any repository on your machine.

### Brownfield Migration (Importing Ongoing Mid-Flight Projects)
Most real projects do not start from an empty folder—you likely already have months of code, docs, and scattered chat threads. Instead of starting from a blank slate or guessing past context:
1. Scaffold `.Shared Workspace/` first (`TASK-000`), keeping all existing project files **strictly read-only**.
2. Use the ready-to-copy archaeology prompt in [`template/en/.Shared Workspace/MIGRATION_AND_ACCEPTANCE.md`](template/en/.Shared%20Workspace/MIGRATION_AND_ACCEPTANCE.md) (Chinese: [`存量项目接入与迁移指南.md`](template/zh-CN/.Shared%20Workspace/%E5%AD%98%E9%87%8F%E9%A1%B9%E7%9B%AE%E6%8E%A5%E5%85%A5%E4%B8%8E%E8%BF%81%E7%A7%BB%E6%8C%87%E5%8D%97.md)) to let your primary agent reconstruct historical tasks (`TASK-001`, `TASK-002`, ... ordered strictly by earliest session/file creation timestamp).
3. Enforce evidence hygiene during backfill: cross-check historical chat claims against current disk state so completed deliverables are marked `[Verified Fact]` while unverified historical discussions are quarantined as `[Proposed / Hypothesis]` or `[Missing Source / To Verify]`.
4. Run the **5-Step Cross-Agent Acceptance Checklist** included in the guide to verify seamless read/write handoff with a second agent.

---

## Pattern Comparison (Architectural Trade-Offs)

Different context-sharing architectures serve different engineering needs. Here is a respectful, pattern-level comparison of common approaches in the ecosystem (see [`docs/LANDSCAPE_AND_REFERENCES.md`](docs/LANDSCAPE_AND_REFERENCES.md) for deeper analysis):

| Architectural Pattern | Typical Mechanism | Where It Shines | Trade-Offs vs. `.Shared Workspace` |
| :--- | :--- | :--- | :--- |
| **MCP / Local Database Memory Servers** | Background Node/Python daemon backed by SQLite, graph, or vector search exposed via MCP tools | Cross-repository semantic recall and personal knowledge graphs across many unrelated projects | Requires per-client server config; fragile inside network/filesystem sandboxes; vector/keyword snippets often lose chronological task narrative; agents sometimes skip optional tool calls. |
| **Single-File Overwritten Context Summaries** | Fixed root files (e.g., a single active-context Markdown file) rewritten after each turn | Small, single-track codebases with one active feature at a time | Breaks down when 10–30 heterogeneous tasks run in one workspace; later agents frequently overwrite or compress nuances left by earlier agents; lacks explicit evidence grading. |
| **Structured JSON / PRD Task Trees** | Machine-parsed `tasks.json` or spec trees breaking a PRD into checkable coding subtasks | Linear feature implementation from a well-defined software specification | Optimized for code-writing checklists rather than zero-code audits, root-cause investigations, or cross-vendor design pushback; less ergonomic for casual human reading/notes. |
| **Git-Branch Ephemeral Handoff Notes** | Short-lived handoff notes tied strictly to Git branches, PRs, or worktrees | Pure Git feature-branch workflows with strict 1-branch-per-PR lifecycles | Does not cover non-Git workspaces, mixed research/documentation directories, or long-horizon cross-branch architectural discoveries and pitfall logs. |
| **Multi-Task Markdown Blackboard *(This Repo)*** | Thin `AGENTS.md` pointer + `INDEX.md` task router + two-zone `TASK-NNN` files + 5 evidence levels | Multi-vendor agent teams, parallel tasks, read-only cross-reviews, brownfield workspaces, zero-daemon portability | Plain-file scale (best for dozens to low hundreds of structured tasks per workspace rather than millions of raw telemetry events); relies on host instruction loading or a 1-line wake-up prompt. |

---

## Honest Operational Boundaries

We prefer documenting real operational boundaries upfront rather than promising magic:
1. **Non-Git Subdirectory Startup**: When a workspace is not a `.git` repository (or when launching an agent CLI directly inside a deep subfolder), several agents do not traverse upward to load the parent `AGENTS.md`. **Fix**: Launch sessions at `<project-root>`, or paste the 1-line wake-up prompt in `.Shared Workspace/README.md`.
2. **Pre-Existing Long Sessions**: Chat threads opened *before* `AGENTS.md` was created or updated generally cache their startup system prompt and will not auto-reload new root instructions mid-conversation. **Fix**: Start a new session, or send one explicit wake-up message.
3. **Dot-Prefixed Folder Visibility (`.Shared Workspace`)**: The leading dot keeps your workspace root visually tidy, which means default file-tree globs (`rg`, `fd`) that skip hidden directories won't index it accidentally—agents should read `.Shared Workspace/PROTOCOL.md` and `.Shared Workspace/INDEX.md` via explicit relative paths as instructed in `AGENTS.snippet.md`.

Full tool-by-tool behavior (`OpenAI Codex`, `Google Antigravity`, `Claude Code`, `Cursor`) is documented in [`docs/AGENT_LOADING_MATRIX.md`](docs/AGENT_LOADING_MATRIX.md).

---

## Open Call for Feedback & Similar Approaches

This protocol grew out of daily multi-agent engineering practice, and it is far from the only way to tackle cross-agent context continuity. We warmly welcome community input:

- **Critique & Edge Cases**: Found a scenario where task logs grow unwieldy, an evidence tag feels ambiguous, or a new coding agent handles `AGENTS.md` differently? Open an Issue via [Protocol Critique & Tool Compatibility](.github/ISSUE_TEMPLATE/protocol_feedback.yml) or start a GitHub Discussion.
- **Share Similar Projects & Prior Art**: Know another open-source project, blog post, or workflow tackling multi-agent context sharing—even if it takes a completely different architectural path or outperforms this protocol in specific scenarios? Please share it via [Share a Similar Project or Reference Approach](.github/ISSUE_TEMPLATE/share_similar_project.yml) or a PR so we can curate it openly in [`docs/LANDSCAPE_AND_REFERENCES.md`](docs/LANDSCAPE_AND_REFERENCES.md).

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for details.

---

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 ClencyX.
