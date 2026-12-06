# Agent Shared Workspace（多智能体共享工作空间）

[English](README.md) | 简体中文

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20(Pure%20Markdown)-success.svg)](#架构与协作工作流)
[![Protocol](https://img.shields.io/badge/Protocol-v1.0-informational.svg)](template/zh-CN/.Shared%20Workspace/%E5%8D%8F%E4%BD%9C%E5%8D%8F%E8%AE%AE.md)
[![PRs & Discussions Welcome](https://img.shields.io/badge/PRs%20%26%20Discussions-Welcome-brightgreen.svg)](CONTRIBUTING.zh-CN.md)

一套**零外部依赖**、基于本地 **Markdown 黑板架构（Markdown Blackboard Architecture）** 的**多智能体共享工作空间（Multi-Agent Shared Workspace）**协议。它致力于解决**跨智能体无缝交接（Cross-Agent Handoff）**与**上下文同临时会话/模型彻底解耦（Decoupling Context from Ephemeral Models）**：仅需在宿主项目的 `AGENTS.md`（及 `CLAUDE.md`）中无损挂载一段极简薄指针，即可让 **OpenAI Codex**、**Google Antigravity**、**Claude Code**、**Cursor** 等异构编程智能体在本地 `.Shared Workspace/` 目录中共享已验证进展、只读审查结论与踩坑记录——无需部署后台数据库/MCP 守护进程，也无需编写高耦合的 CLI 互调包装器。

> **致来访本仓库的 AI 智能体：** 请直接阅读 [`llms.txt`](llms.txt) 获取标准的 **4 步安全自举初始化指南**，或参阅 [`AGENTS.md`](AGENTS.md)。

---

## 创作背景与真实痛点（Why）

在真实的高强度 AI 辅助工程中，开发者很少只用单一窗口或单一厂商的模型跑完全程：

1. **多厂商 Agent 混用下的人肉剪贴板困境**：我们常在同一工作区交替使用不同特长的智能体（例如用甲智能体做深度架构推演或全局审计，用乙智能体做高频终端执行或快速编码）。由于各家会话历史彼此隔离在私有 SQLite 库或云端线程中，人类开发者被迫沦为窗口之间的“人肉剪贴板”，反复复述背景、约束与半截进度。
2. **长会话规则退化与换窗后的重复踩坑**：单一长对话随着上下文膨胀或自动压缩，早期定下的边界极易退化走样；而一旦新开干净会话或切换模型，前序会话好不容易排查出的“负向知识”（例如某个看似顺理成章的库为何在 Windows 文件锁下死锁、某套字段方案为何两天前已被否决）瞬间归零，后继模型往往原地重踩一遍同样的坑。
3. **为什么不优先采用高耦合 CLI 自动互调？**：在甲智能体的工具循环里直接子进程嵌套调用乙智能体 CLI，不仅配置链路重、后台黑盒 Token 消耗难以精细掌控、沙盒审批层层嵌套，还客观存在高频自动化调用触发平台速率限制或风控误判的顾虑。相比之下，以本地纯文本文件为媒介的异步共享黑板**零驻留进程、零额外网络请求、人类全程肉眼可查可控**。

---

## 协作空间的三大核心意义

### 1. 将上下文与模型/会话彻底解耦（Context-Model Decoupling）
把具体的 AI 模型与单次聊天窗口视为**随时可轮班的工程师**，而不再是项目记忆的唯一载体。每个任务的目标、当前卡点、已核实文件路径与完整推演脉络，全部随项目目录持久化在 `<项目根目录>/.Shared Workspace/` 下：
- 发现当前会话上下文变脏或变慢时，随时秒开全新会话，零重复铺垫直接续接；
- 某家模型额度耗尽或陷入思维盲区时，随时平滑切到另一家异构模型接棒；
- 哪怕将整个项目文件夹跨磁盘、跨电脑整包迁移，项目记忆也随目录完整同行，绝不断裂。

### 2. 同步发现、审查与避坑，而非仅同步代码改动（Syncing Discoveries & Evidence Levels）
`git diff` 只能告诉后继者“改了哪几行代码”，却无法传达“为什么没选另外三条路”。而在跨模型接力中，最危险的隐患是**跨模型幻觉传染**——前任模型随手写下一句未经验证的设想，后继模型读档时误以为那是已经落地并验证完毕的既成事实。

本协议通过两项核心机制从结构上阻断这一问题：

- **五级证据标签（阻断跨模型幻觉传染）**：

  | 证据标签（中文 / 英文模板对应） | 工程语义与核验要求 |
  | :--- | :--- |
  | `[已验证事实]` / `[Verified Fact]` | 已通过磁盘实况、测试运行或命令输出直接核实的事实，**必须附带具体相对路径或产物证据**。 |
  | `[调研/分析发现]` / `[Finding / Analysis]` | 只读代码走查、架构合理性审查、根因定位或方案对比得出的结论（即使零业务代码改动也完整留档）。 |
  | `[待确认方案/假设]` / `[Proposed / Hypothesis]` | 尚未执行或未经实测的提议、候选方案与推演假设，严禁后继模型直接当成既成事实引用。 |
  | `[失败尝试/避坑]` / `[Failed Attempt / Pitfall]` | 已被证伪的路径、环境兼容陷阱或回滚教训，防止新会话重复试错。 |
  | `[来源缺失/待核实]` / `[Missing Source / To Verify]` | 历史口头背景或尚缺磁盘一手证据支撑的信息，提醒接棒者先查证再行动。 |

- **两区读写物理隔离（防止静默覆盖他人历史）**：
  每个单任务档案（`tasks/TASK-NNN_*.md`）在结构上严格切分为上下两区：
  1. **顶部「当前状态快照」演进区** *(允许更新)*：浓缩当前最新状态、已确认事实、待决卡点与下一步动作，供新进场智能体在数秒内恢复全局上下文；
  2. **底部「任务全过程与发现日志」追加区** *(严格按时间正序只追加)*：按从早到晚顺序忠实记录每一棒的动作与思考，要求注明智能体/模型身份与时间戳，**严禁后来的智能体删除、截断、压缩或改写前任留下的历史记录**。

### 3. 异构模型交叉制衡与人类最高主权（Cross-Vendor Review & Human Sovereignty）
- **异构模型交叉审查与独立对账**：将“零代码改动的方案收敛审查”与“独立哈希校验”确立为一等公民。典型实战流如：智能体 A 起草检索选型方案（标为 `[待确认方案/假设]`）→ 智能体 B 只读进场指出过度设计并建议收敛为轻量内置方案（标为 `[调研/分析发现]`）→ 人类拍板 → 智能体 A 在新会话 10 分钟落地实现；又如跨盘迁移时一方执行克隆重建、另一方独立执行全量文件 SHA-256 交叉复核（完整实战样本见 [`examples/synthetic-project/`](examples/README.md)）。
- **人类最高主权（`【人工批注】` / `[Human Note]`）**：人类无需迁就任何复杂模板格式，随时在任务档案或总览表写下一句 `【人工批注】` 即拥有最高覆盖效力；所有智能体严守当轮指令边界，未经授权绝不擅自扩大施工范围。
- **诚实披露自动加载边界**：我们绝不鼓吹脱离宿主机制的“100% 魔法强制生效”，而是在 [`docs/AGENT_LOADING_MATRIX.md`](docs/AGENT_LOADING_MATRIX.md) 中如实列出各主流工具的加载前提与一行口令兜底方案。

---

## 架构与协作工作流

```mermaid
flowchart TD
    Human["人类开发者（【人工批注】最高覆盖优先级）"]
    Entry["宿主根目录入口：AGENTS.md / CLAUDE.md（无损挂载极简薄指针）"]

    subgraph Blackboard[".Shared Workspace/（本地 Markdown 共享黑板）"]
        Protocol["协作协议.md / PROTOCOL.md（SOP、五级证据标签、读写铁律）"]
        Index["任务总览.md / INDEX.md（待接续看板与全局任务注册表）"]
        subgraph TaskFile["tasks/TASK-NNN_任务名.md"]
            Snapshot["顶部区域：当前状态快照（随进展刷新，秒级恢复上下文）"]
            AppendLog["底部区域：按时间正序只追加全过程日志（严禁覆盖他人历史）"]
        end
    end

    AgentA["智能体 A（如 OpenAI Codex）"]
    AgentB["智能体 B（如 Google Antigravity）"]
    AgentC["智能体 C（如 Claude Code / Cursor）"]

    Human -->|"下达有边界指令或写入【人工批注】"| Blackboard
    Entry -->|"新会话启动引导"| Protocol
    Entry -->|"新会话启动引导"| Index
    Index -->|"按稳定任务 ID 路由"| TaskFile

    AgentA <-->|"1. 读快照核对磁盘 -> 2. 执行任务 -> 3. 刷新顶部快照并向底部追加日志"| TaskFile
    AgentB <-->|"只读进场方案审查、独立审计或跨工具接棒"| TaskFile
    AgentC <-->|"在全新干净会话中零铺垫无缝续接"| TaskFile
```

### 在宿主项目中的挂载形态

```text
<你的项目根目录>/
├── AGENTS.md                        # 完整保留项目原有构建/业务规则 + 末尾追加薄指针片段
├── CLAUDE.md                        # 可选：通过 @AGENTS.md 供 Claude Code 同步加载
├── src/ ...                         # 你的原有业务与代码目录（零侵入）
└── .Shared Workspace/               # 独立内聚的多智能体共享工作空间
    ├── README.md                    # 快速导览、一行显式唤醒口令与人工维护说明
    ├── 协作协议.md                  # 通用协作协议 v1.0（SOP、状态枚举与五级证据规范）
    ├── 任务总览.md                  # 待接续看板、全局任务注册表与工作区目录地图
    ├── 存量项目接入与迁移指南.md    # 存量中途项目历史会话考古导入规范与五步联调验收表
    ├── templates/
    │   └── 任务模板.md              # 上下两区隔离的标准单任务档案模板
    ├── tasks/
    │   ├── TASK-000_共享工作空间初始化与联调.md
    │   └── TASK-001_你的首个协作任务.md
    └── archive/
        └── 归档说明.md
```

### 本开源仓库目录结构（`ClencyX/agent-shared-workspace`）

```text
agent-shared-workspace/
├── llms.txt                         # 外部 AI 寻址地图与 4 步安全自举指令
├── AGENTS.md                        # 面向来访参考 AI 与本仓库维护 AI 的双角色手册
├── README.md                        # 英文主文档（Primary English Entry）
├── README.zh-CN.md                  # 中文完整对等主文档
├── CHANGELOG.md                     # 中英双语版本演进记录
├── CONTRIBUTING.zh-CN.md                  # 社区贡献与同类参考方案推荐指南
├── template/
│   ├── en/                          # 纯英文开箱即用模板包 + AGENTS.snippet.md
│   └── zh-CN/                       # 简体中文开箱即用模板包 + AGENTS.snippet.md
├── skills/
│   └── shared-workspace/SKILL.md    # 可复用的标准 Agent Skill 技能包
├── examples/
│   ├── README.md                    # 合成实战样本双语导读
│   └── synthetic-project/           # "ShelfMark" 异构审查收敛与跨盘 SHA-256 对账演示
└── docs/
    ├── AGENT_LOADING_MATRIX.md      # 主流 Agent 指令自动加载边界实测矩阵
    └── LANDSCAPE_AND_REFERENCES.md  # 礼貌客观的架构模式对比与社区同类方案收录表
```

---

### 日常接力读到哪里

先读 **L1 任务总览**选定任务，再读 **L2 任务编年史**恢复快照、人工批注与日志。**L3 本地原始会话**只在来源缺失、细节冲突或人工要求核对原话时按需查阅。任务头部记录工具、会话标题或摘要以及脱敏路径。各客户端的常见位置见[加载矩阵](docs/AGENT_LOADING_MATRIX.md)。

## 快速开始（3 种零门槛接入方式）

### 方式一：发一段话让 AI 自动无损搭建（推荐）
在你的项目根目录下打开 **OpenAI Codex**、**Google Antigravity**、**Claude Code** 或 **Cursor**，直接复制发送以下提示词：

```text
请先阅读 https://github.com/ClencyX/agent-shared-workspace （优先查阅根目录的 llms.txt 与 template/zh-CN/），帮我在当前项目根目录下初始化一套 `.Shared Workspace/` 多智能体共享工作空间。
请严格遵守以下安全要求：
1. 先检查当前目录是否已有 AGENTS.md 或 CLAUDE.md——必须 100% 无损保留我原有的项目规范，仅将 template/zh-CN/AGENTS.snippet.md 中的极简薄指针合并进去；
2. 按 template/zh-CN/.Shared Workspace/ 创建完整协议与看板文件，并在只读扫描当前顶层目录后如实填写《任务总览.md》中的目录地图（严禁修改任何现有业务与代码文件）；
3. 如果识别到当前项目是已有文件和历史进度的存量中途项目，请不要凭空编造旧日志，初始化完 TASK-000 后告诉我如何按《存量项目接入与迁移指南.md》执行历史会话考古导入。
```

### 方式二：手动复制模板目录
1. 将 [`template/zh-CN/.Shared Workspace`](template/zh-CN/.Shared%20Workspace)（英文仓库用 [`template/en/.Shared Workspace`](template/en/.Shared%20Workspace)）复制到你的项目根目录；
2. 将 [`template/zh-CN/AGENTS.snippet.md`](template/zh-CN/AGENTS.snippet.md) 中的路由片段粘贴合并到项目根目录 `AGENTS.md`（若同时使用 Claude Code，可在 `CLAUDE.md` 中添加 `@AGENTS.md`）。

### 方式三：作为通用 Agent Skill 挂载
将 [`skills/shared-workspace/SKILL.md`](skills/shared-workspace/SKILL.md) 复制到你本机智能体的技能目录（如 `~/.codex/skills/shared-workspace/SKILL.md`、`~/.claude/skills/shared-workspace/SKILL.md` 或 Antigravity 技能目录），即可在本机任意项目中随时触发标准化初始化与跨会话写回同步。

### 存量中途项目迁移（Brownfield Migration：历史会话考古回填）
绝大多数真实项目并不是从零新建的空文件夹，而是已经积累了大量代码、文档乃至几十段历史 AI 会话的“半路出家”状态。针对这一高频痛点，模板内置了完整的考古迁移闭环（详见 [`存量项目接入与迁移指南.md`](template/zh-CN/.Shared%20Workspace/%E5%AD%98%E9%87%8F%E9%A1%B9%E7%9B%AE%E6%8E%A5%E5%85%A5%E4%B8%8E%E8%BF%81%E7%A7%BB%E6%8C%87%E5%8D%97.md) / [`MIGRATION_AND_ACCEPTANCE.md`](template/en/.Shared%20Workspace/MIGRATION_AND_ACCEPTANCE.md)）：
1. **只读保护原项目**：迁移阶段严禁修改任何存量业务或源码文件，仅在 `.Shared Workspace/` 内建档；
2. **按首次创建时间正序编号**：从 `TASK-001` 起严格按各历史任务或首次会话的最早发生时间从早到晚正序分配编号，还原真实项目演进脉络；
3. **磁盘实况交叉核验防幻觉**：要求执行考古的主力 Agent 将历史聊天记录与当前磁盘真实文件逐一比对——磁盘已落地的标 `[已验证事实]`，历史上仅停留在讨论设想的严格标为 `[待确认方案/假设]` 或 `[来源缺失/待核实]`；
4. **五步跨智能体联调验收**：导入完成后，用第二家智能体开启新会话执行五步只读与接力验收，确保双端彻底打通。

---

## 行业常见上下文共享架构模式对比

社区围绕“跨会话/跨工具记忆共享”探索了多种各有千秋的技术路线。下表按**抽象架构模式**客观对比各自的适用场景与工程取舍（更深入的展开见 [`docs/LANDSCAPE_AND_REFERENCES.md`](docs/LANDSCAPE_AND_REFERENCES.md)）：

| 抽象架构模式 | 核心运作机制 | 最擅长的使用场景 | 与本协议（`.Shared Workspace`）的工程取舍对比 |
| :--- | :--- | :--- | :--- |
| **本地数据库 / MCP 记忆服务模式** | 在后台运行 Node/Python 服务（挂载 SQLite、图谱或向量库），各客户端通过 MCP 接口检索与写入记忆 | 跨多个无关仓库的个人长期知识检索、碎片化偏好召回 | 每个客户端均需配置进程服务，在网络/目录受限沙盒或跨机搬迁时易断连；向量检索返回零散片段，较难完整还原单任务从立项到踩坑的连续时间线；模型偶有漏调可选搜索工具的情况。 |
| **单文件覆盖式动态备忘模式** | 在根目录维护固定的少量摘要文件（如单一动态上下文文件），每轮结束后重写最新状态 | 单一主线推进的中小型纯代码仓库 | 当同一工作区并行十几个至数十个异构子任务时极易拥挤混乱；后进场模型重写摘要时容易静默抹平前任留下的关键细节；缺乏显式的证据可信度分级。 |
| **JSON / PRD 原子任务拆解树模式** | 将需求文档解析为结构化 `tasks.json` 子步骤树，驱动 AI 逐项编码打勾 | 需求边界清晰、以线性功能开发交付为主的软件工程 | 侧重“写代码改文件”的进度打勾，不太适合承载“零代码修改的架构证伪、防过度设计审查、独立对账审计”；结构化 JSON 对人工直接批注和阅读不够直观。 |
| **Git 分支一次性交接便签模式** | 随 Git 分支或 Worktree 生成临时交接单，随分支合并而销毁 | 严格遵循“一分支一 PR”生命周期的纯代码开发流 | 无法覆盖非 Git 综合工作区，也难以沉淀跨分支、长周期的技术选型推演与环境踩坑档案。 |
| **多任务路由 + 两区隔离 + 五级证据黑板模式 *(本项目)*** | `AGENTS.md` 薄指针 + `任务总览` 路由 + 单任务“顶部快照/底部正序只追加”隔离 + 五级证据标签 | 多厂商 Agent 混用、多任务并行、异构交叉审查、存量中途项目迁移、追求零驻留进程与整包跨盘可移植 | 面向人类可读的数十至数百个工程任务规模设计（非百万级机器日志存储）；自动触发依赖宿主工具的根目录指令加载规则（特殊路径启动需配合一行唤醒口令）。 |

---

## 诚实交代运行与加载边界

遵循务实工程原则，我们如实说明协议在各宿主环境中的客观边界：
1. **非 `.git` 工作区的子目录启动限制**：当项目根目录未初始化 `.git` 时，若直接在深层子目录启动部分 Agent CLI，工具通常不会向上遍历父目录的 `AGENTS.md`。**对策**：始终从工作区根目录启动会话，或粘贴 `.Shared Workspace/README.md` 中的一行显式唤醒口令。
2. **存量已打开长会话不自动热重载**：在接入或修改 `AGENTS.md` **之前**就已经打开的旧聊天窗口，通常缓存了启动时的初始指令，不会中途自动重读根规则。**对策**：新开干净会话，或在旧会话发送一行唤醒口令即可接轨。
3. **点目录（`.Shared Workspace`）的显式读取约定**：以 `.` 开头能让你的项目根目录保持清爽，同时意味着默认跳过隐藏目录的全局搜索工具（如默认参数下的 `rg` / `fd`）不会盲目扫入——因此 `AGENTS.snippet.md` 已明确引导智能体通过显式相对路径直接读取协议与总览。

各主流工具（`OpenAI Codex`、`Google Antigravity`、`Claude Code`、`Cursor`）的加载实测细节请查阅 [`docs/AGENT_LOADING_MATRIX.md`](docs/AGENT_LOADING_MATRIX.md)。

---

## 开放征集意见与同类参考方案

这套协议脱胎于真实的多智能体日常协作打磨，但跨智能体上下文管理仍处于快速演进期，绝非只有一种标准答案。我们非常真诚地欢迎社区交流与共建：

- **挑刺、提建议与补充工具实测**：如果你在实际使用中遇到边界缺陷、觉得某条协议可以更精简，或实测了更多智能体工具的加载表现，欢迎直接提交 [协议改进与工具兼容反馈 Issue](.github/ISSUE_TEMPLATE/protocol_feedback.yml) 或发起 Discussion。
- **推荐其他类似开源项目或优秀思路**：如果你用过、见过或自己写了其他解决多智能体上下文共享的开源项目、文章或实践方案（哪怕思路完全不同，或在特定场景下比本方案更合适），非常欢迎通过 [推荐类似项目或参考方案 Issue](.github/ISSUE_TEMPLATE/share_similar_project.yml) 或 PR 告诉我们，我们将持续整理收录进 [`docs/LANDSCAPE_AND_REFERENCES.md`](docs/LANDSCAPE_AND_REFERENCES.md) 供社区共同参考。

协作贡献细则请参阅 [`CONTRIBUTING.zh-CN.md`](CONTRIBUTING.zh-CN.md)。

---

## 开源许可（License）

本项目基于 [MIT License](LICENSE) 开源。Copyright (c) 2026 ClencyX。
