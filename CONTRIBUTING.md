# Contributing to `agent-shared-workspace`

English | [简体中文](CONTRIBUTING.zh-CN.md)

Thank you for checking out `agent-shared-workspace`! Our goal is to refine a minimal, zero-dependency, human-auditable protocol for cross-session and multi-agent engineering collaboration—and to learn openly from the broader developer community.

---

## Three Ways You Are Warmly Invited to Contribute

### 1. Protocol Improvements, Templates & Real-World Agent Compatibility Feedback

- Tested `.Shared Workspace` with another coding agent, IDE, or CLI version? Help us keep [`docs/AGENT_LOADING_MATRIX.md`](./docs/AGENT_LOADING_MATRIX.md) accurate and honest—especially regarding **where auto-loading fails** or subtle edge cases!
- Found a failure mode where an agent ignored `[Human Note]`, compressed an append-only log, or misapplied epistemic tags? Open a [**Protocol Critique & Tool Compatibility Issue**](./.github/ISSUE_TEMPLATE/protocol_feedback.yml) so we can tighten the template wording together.

### 2. Share Similar Projects, Prior Art & Alternative Approaches *(No "Not-Invented-Here"!)*

- We explicitly embrace an **open, non-siloed philosophy**: we do **not** claim `.Shared Workspace` is the only or best solution for every workflow.
- Built, used, or read about another great open-source project, specification, or workflow for cross-agent memory, handoffs, or task coordination—even one that takes the exact opposite architectural trade-off? Please share it via our low-friction [**Share a Similar Project Issue Template**](./.github/ISSUE_TEMPLATE/share_similar_project.yml) or send a PR to the community table in [`docs/LANDSCAPE_AND_REFERENCES.md`](./docs/LANDSCAPE_AND_REFERENCES.md)!

### 3. Translations, Synthetic Examples & Optional Bootstrap Helpers

- **Translations**: Translations of templates or documentation into additional languages (Japanese, Spanish, Korean, German, etc.).
- **Optional Bootstrap Helpers**: Lightweight, dependency-free one-liners (POSIX `sh`, PowerShell, Python stdlib, or editor snippets) that scaffold `.Shared Workspace/` into a project without polluting the core zero-dependency Markdown design.
- **Synthetic Walkthroughs**: Clean, 100% fictional/sanitized multi-agent task logs illustrating high-value workflows (e.g., security review, flaky-test bisection, schema migration).

---

## Contribution Ground Rules

1. **Keep the Core Zero-Dependency**: Core templates must remain plain, readable Markdown that works without installing any runtime, daemon, or package.
2. **Respectful & Constructive Ecosystem Tone**: When discussing architectural trade-offs or community projects, always remain objective, respectful, and generous—highlight where alternative approaches shine rather than disparaging other tools.
3. **100% Sanitized Examples**: Never include private company names, internal project codenames, personal file-system usernames, tokens, or proprietary business logic in example logs or issue reports.
4. **License**: By contributing to `ClencyX/agent-shared-workspace`, you agree that your contributions will be licensed under the repository's **MIT License**.
