# Contributing to `agent-shared-workspace` / 社区贡献指南

Thank you for checking out `agent-shared-workspace`! Our goal is to refine a minimal, zero-dependency, human-auditable protocol for cross-session and multi-agent engineering collaboration—and to learn openly from the broader developer community.

感谢关注 `agent-shared-workspace`！本项目旨在打磨一套极简、零依赖、人类可读可审计的多智能体共享工作空间协议，并始终秉持开放心态与全球开发者交流互鉴。

---

## Three Ways You Are Warmly Invited to Contribute / 最欢迎的三类社区贡献

### 1. Protocol Improvements, Templates & Real-World Agent Compatibility Feedback
**一、协议与模板改进、新 Agent 工具加载实测反馈**

- Tested `.Shared Workspace` with another coding agent, IDE, or CLI version? Help us keep [`docs/AGENT_LOADING_MATRIX.md`](./docs/AGENT_LOADING_MATRIX.md) accurate and honest—especially regarding **where auto-loading fails** or subtle edge cases!
  如果你在更多编程 Agent、IDE 插件或不同操作系统上实测了根目录引导加载表现（尤其是发现了新的自动加载失效边界或绕行技巧），非常欢迎补充到 [`docs/AGENT_LOADING_MATRIX.md`](./docs/AGENT_LOADING_MATRIX.md)。
- Found a failure mode where an agent ignored `[Human Note]`, compressed an append-only log, or misapplied epistemic tags? Open a [**Protocol Critique & Tool Compatibility Issue**](./.github/ISSUE_TEMPLATE/protocol_feedback.yml) so we can tighten the template wording together.
  如果你在实际使用中遇到了协议失效边界（例如某模型误改历史记录、忽略证据标签或 Token 消耗过高），欢迎通过 [**协议改进与工具兼容反馈模板**](./.github/ISSUE_TEMPLATE/protocol_feedback.yml) 提出批评与改进建议。

### 2. Share Similar Projects, Prior Art & Alternative Approaches *(No "Not-Invented-Here"!)*
**二、分享其他类似项目、先驱思路或对比参考（不闭门造车！）**

- We explicitly embrace an **open, non-siloed philosophy**: we do **not** claim `.Shared Workspace` is the only or best solution for every workflow.
  我们明确坚持**“不闭门造车”的开放态度**：绝不宣称本协议在所有场景下都是唯一或最优解。
- Built, used, or read about another great open-source project, specification, or workflow for cross-agent memory, handoffs, or task coordination—even one that takes the exact opposite architectural trade-off? Please share it via our low-friction [**Share a Similar Project Issue Template**](./.github/ISSUE_TEMPLATE/share_similar_project.yml) or send a PR to the community table in [`docs/LANDSCAPE_AND_REFERENCES.md`](./docs/LANDSCAPE_AND_REFERENCES.md)!
  无论你是同类开源工具的开发者，还是用过其他优秀的跨 Agent 记忆服务、任务树工具或交接实践（哪怕它在某些维度优于本方案），都热烈欢迎通过 [**推荐类似项目或参考方案模板**](./.github/ISSUE_TEMPLATE/share_similar_project.yml) 分享，或直接 PR 收录至 [`docs/LANDSCAPE_AND_REFERENCES.md`](./docs/LANDSCAPE_AND_REFERENCES.md) 的社区共享名录中！

### 3. Translations, Synthetic Examples & Optional Bootstrap Helpers
**三、多语言本地化、脱敏实战样本或轻量辅助初始化脚本**

- **Translations**: Translations of templates or documentation into additional languages (Japanese, Spanish, Korean, German, etc.).
  **多语言支持**：协议模板与说明文档的多语言翻译或表达润色。
- **Optional Bootstrap Helpers**: Lightweight, dependency-free one-liners (POSIX `sh`, PowerShell, Python stdlib, or editor snippets) that scaffold `.Shared Workspace/` into a project without polluting the core zero-dependency Markdown design.
  **可选初始化脚本**：不引入第三方依赖的轻量脚手架脚本（如 `sh` / PowerShell / Python 标准库初始化命令、编辑器代码片段），在保持核心协议 100% 纯 Markdown 零依赖的前提下提升开箱体验。
- **Synthetic Walkthroughs**: Clean, 100% fictional/sanitized multi-agent task logs illustrating high-value workflows (e.g., security review, flaky-test bisection, schema migration).
  **脱敏实战演练样本**：100% 虚构或完全脱敏的高价值多智能体协作案例（如安全审计、偶发测试排障、数据库迁移复核等）。

---

## Contribution Ground Rules / 提交贡献基本准则

1. **Keep the Core Zero-Dependency**: Core templates must remain plain, readable Markdown that works without installing any runtime, daemon, or package.
   **保持核心零依赖**：核心模板必须始终保持纯文本 Markdown，不强绑任何特定运行时、数据库或后台进程。
2. **Respectful & Constructive Ecosystem Tone**: When discussing architectural trade-offs or community projects, always remain objective, respectful, and generous—highlight where alternative approaches shine rather than disparaging other tools.
   **保持温和尊重的社区讨论氛围**：探讨不同技术路线或收录社区项目时，坚持客观、友善、建设性的工程讨论，重在分析各自适用的场景边界，绝不贬低任何第三方方案。
3. **100% Sanitized Examples**: Never include private company names, internal project codenames, personal file-system usernames, tokens, or proprietary business logic in example logs or issue reports.
   **确保样本彻底脱敏**：提交示例或复现日志前，请确保不含任何真实机构名称、内部业务词汇、个人系统用户名或敏感路径。
4. **License**: By contributing to `ClencyX/agent-shared-workspace`, you agree that your contributions will be licensed under the repository's **MIT License**.
   **开源许可**：向本仓库提交的所有贡献默认遵循仓库统一的 **MIT License**。
