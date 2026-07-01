# Autoproject

Autoproject 是一个渐进式架构进化与多智能体拓扑孵化器。遵循 **"Documentation as Code (DaC)"** 与 **"Agentic Engineering"** 哲学，通过连贯对话引导你从零开始明确业务需求、推荐技术栈，并在项目全周期内自动同步生成人类可读的项目文档和 AI 智能体配置。

> 🛑 **文档语言**：所有项目文档（`README.md`、`AGENTS.md`、`docs/**`、`agents/**`）均使用**你正在交流的语言**生成。中文用户得到中文文档，英文用户得到英文文档。

> 🛑 **运行期心跳锚定（Runtime Heartbeat Anchor）**：每次智能体输出必须以 Line 1 固定格式心跳标记开头（`[Agent: <名称> | Stateful Context: ACTIVE | Lifecycle: <阶段>]`）。遗漏 = 运行期断言失败 → 立即手动垃圾回收（上下文重注入）。

> 🛑 **思考门禁（Thinking Gate Guard）**：具备深度思考能力的模型必须在内部推理链与控制台输出之间强制执行硬边界——严禁泄露未来阶段的内容。

> 🛑 **通用模糊应答降级协议（Universal Fallback Default Protocol）**：模糊应答（"随便"、"你看着办"）触发自动最佳实践默认选择，并附带 `[C]` 快捷确认符——禁止重复追问循环。

## 快速开始

为你的编程智能体装上 Autoproject：[Claude Code](#claude-code)、[Codex CLI](#codex-cli)、[Codex App](#codex-app)、[Gemini CLI](#gemini-cli)、[OpenCode](#opencode)、[Cursor](#cursor)、[GitHub Copilot CLI](#github-copilot-cli)。

## 工作原理

从你启动编程智能体的那一刻起，Autoproject 不会直接跳进去写代码。它会先退一步，通过 5 个串行阶段引导你把想法说清楚：

0. **初始化前预扫描（强制门禁）** — 在任何提问之前，扫描工作区中既有的代码、文档和配置。若发现既有资产，立即切换至**增量拓扑适配模式**——严禁盲目重置或覆盖用户资产。
1. **领域诊断与技术栈决策** — 提炼核心痛点（并发量、数据一致性、实时性要求），动态输出 3 套面向生产的差异化技术栈拓扑组合，明晰各方案的架构权衡（Trade-offs）
2. **系统架构拓扑与数据建模** — 确定数据持久化策略（SQL vs NoSQL）、多级缓存拓扑、网络契约形态，产出架构文档和数据库 Schema
3. **业务边界划定与接口契约声明** — 将业务高度抽象为 2~3 个核心限界上下文（如认证域、业务主领域、交易/数据域），逐个定义流转逻辑和 API 契约
4. **工程规范与 GitOps 闭环** — 配置本地原生开发拓扑（Native Startup First）与多环境隔离策略（Dev / Staging / Prod），规划部署方案和 CI/CD 流水线
5. **滚动里程碑制定** — 一次性输出多阶段开发计划，明确定义每个 Milestone 的【核心目标】、【准入/准出条件（UAT Criteria）】、【负责智能体】与【挂载技能】

每个阶段聊完后，Autoproject 在后台自动产出对应的文档和智能体配置。你只需要回答问题，文档和 AI 团队就同步就绪了。

**Fallback 兜底机制** *（已被通用模糊应答降级协议取代——见上方全局规则）*：所有模糊应答处理遵循全局协议。AI 自动选择最佳实践默认方案并附带 `[C]` 快捷确认符——禁止无限循环追问，避免死锁。

项目进入中期后，使用 `/autoproject-change` 即可在需求变更时自动同步 `README.md`、`AGENTS.md`、设计文档和智能体配置，确保人类导航和 AI 宪法永远一致。

## 安装

### Claude Code

通过 Claude 官方插件市场安装：

```
/plugin install autoproject@https://github.com/sycz925/autoproject
```

或手动将 skill 放入 Claude Code 的 skills 目录：

```bash
mkdir -p ~/.claude/skills/autoproject
cp SKILL.md ~/.claude/skills/autoproject/
```

### Codex CLI

通过 Codex 插件市场安装：

```
/plugins
```
搜索 `autoproject`，选择 Install。

或手动复制：

```bash
mkdir -p ~/.agents/skills/autoproject
cp SKILL.md ~/.agents/skills/autoproject/
```

### Codex App

在 Codex App 中点击 Plugins → 搜索 `autoproject` → 点击 `+` 安装。

### Gemini CLI

```bash
gemini extensions install https://github.com/sycz925/autoproject
```
更新：
```bash
gemini extensions update autoproject
```

### OpenCode

在 `opencode.json` 中添加插件：

```json
{
  "plugin": ["autoproject@git+https://github.com/sycz925/autoproject.git"]
}
```

首次安装请参考 [.opencode/INSTALL.md](.opencode/INSTALL.md)。

### Cursor

在 Cursor Agent 聊天中：

```
/add-plugin autoproject
```

或在插件市场搜索 `autoproject`。

### GitHub Copilot CLI

```bash
copilot plugin marketplace add sycz925/autoproject-marketplace
copilot plugin install autoproject@autoproject-marketplace
```

## 基础工作流

### 1. `/autoproject` 智能路由

根据项目状态自动判断：空项目走 init，已有项目走 change。一个命令入口覆盖全生命周期。

### 2. `/autoproject-init` 项目从零启动

五阶段渐进式孵化，AI 负责带节奏。**🛑 绝对铁则：每一阶段 AI 只能提问/推荐，在输出完推荐内容后必须立刻停止！绝对绝对不能生成任何文档，绝对绝对不能进入下一阶段，必须明确等待用户回答/选择/确认之后才能继续！！！**

| 阶段 | 对话主题 | 自动化产出 | 强制约束 (MANDATORY) |
| :--- | :--- | :--- | :--- |
| 阶段 0 | 预扫描：检测既有代码/文档/配置 | — | **🔴 增量适配模式**：若发现既有资产，必须与其整合；严禁盲目覆写 |
| 阶段 1 | 业务痛点、技术栈选择 | `AGENTS.md`（含 PM 角色与基础技能索引）、`docs/README.md`（全栈文档索引骨架）、`agents/ProjectManagerAgent.md`（全生命周期总控） | |
| 阶段 2 | 数据存储、缓存、拓扑 | `docs/architecture/overview.md`（含网络拓扑、Nginx 反向代理、容器隔离设计）、`docs/architecture/tech-stack.md`、`docs/database/SCHEMA.md`（严格定义 DDL、关键索引、缓存淘汰策略）、`agents/ArchitectAgent.md`（完成动态技能装配） | **🔴 风控层 (Risk Control Layer)**: 在交付物中必须明确定义幂等性校验、令牌桶限流策略及数据库级风控约束 |
| 阶段 3 | 核心模块、API 契约 | `docs/features/[module].md`（业务领域模型设计与状态机转移图）、`docs/api/[module]-api.md`（符合 OpenAPI 标准的接口声明）、`agents/FeatureAgent.md`（小项目）或 `agents/FrontendAgent.md`+`agents/BackendAgent.md`（大项目） | **🔴 风控层 (Risk Control Layer)**: 所有 API 必须声明幂等性校验、全局敏感词异步解耦过滤流、令牌桶限流策略 |
| 阶段 4 | 打包、环境、CI/CD | `docs/getting-started/setup.md`（本地原生启动基线）、`docs/deployment/local.md` & `production.md`、`docs/deployment/ci-cd.md`、`agents/DeployAgent.md`（完成热技能挂载） | **🔴 质量门禁 (Quality Gates)**: CI/CD 流水线必须包含静态代码分析 (SonarQube)、依赖漏洞扫描 (Dependency-Check)、红队测试。DeployAgent 必须**拒绝**构建容器，若红队测试失败 |
| 阶段 5 | 对齐业务理解、锁定里程碑、制定开发计划 | `docs/plans/YYYY-MM-DD-development-plan.md`（每个里程碑包含【核心目标】、【准入/准出条件】、【负责智能体】和【挂载技能】） | **🔴 质量门禁 (Quality Gates)**: 每个里程碑的准出条件必须明确包含通过静态分析、漏洞检查和 100% 红队测试通过率 |

### 3. `/autoproject-change [变更描述]` 声明式变更与拓扑动态重塑

**🛑 绝对原子化强制规则（Zero-File-Touch Before Consent）：禁止在获取用户明确授权前修改任何工作区资产！**

需求变更时自动同步：
- **变更计划预览看板（Impact Analysis View）**：AI 首先生成高度结构化的影响分析看板，必须包含实质性内容细节——不能只是元数据！包含：
  - **File Mutation Map**：明确标注拟修改/新建/删除的文档与代码路径
  - **逐文件内容补丁预览（Per-File Content Patch Preview，必须执行）**：对 File Mutation Map 中的每个文件，AI 必须展示局部内容级 Diff 预览——实际将被增、改、删的章节、段落、表格或代码块。这不是可选项！用户看不到每个文件里具体会改什么内容，就无法做出有意义的确认。禁止只列文件名！
  - **Agent Dynamic Patch**：受影响智能体的职责微调说明与新技能挂载方案，对智能体 `.md` 文件要展示具体被更新的角色描述或技能挂载列表
  - **Side Effects**：可能破坏的向后兼容性（Backward Compatibility）或技术选型漂移
- **🛑 立刻停止！等待用户确认！**：AI 展示完含逐文件内容补丁的变更计划预览看板后，必须立刻停止所有操作！不能说"好的，感谢确认"！不能假设用户确认了！不能开始修改任何文件！必须等待用户明确说"确认执行"之类的话之后，才能继续！
- 只有在用户明确输入类似"确认执行"后，方可原子化（Atomic）下发资产覆写

### 4. `/autoproject-update [模块名]` 反向契约同步与文档审计

**🛑 绝对强制规则（Anti-Bloat & Anti-Diff Rule）：禁止直接在控制台倾倒全量冗长的代码 Diff！**

子智能体完成编码后，强制对比代码与文档差异：
- **变更语义摘要展示**：优先展示面向架构的变更集——契约偏离项（如 API `/api/v1/user` 追加了 `status` 字段）、物理模型偏离项（如 `SCHEMA.md` 需追加索引 `idx_user_status`）
- **精准局部 Patch 预览**：仅展示目标设计文档受影响章节的局部 Markdown Diff 看板
- **🛑 立刻停止！等待用户确认！**：AI 展示完变更摘要和局部 Patch 预览后，必须立刻停止所有操作！不能说"好的，感谢确认"！等待用户明确确认之后，才能继续！
- **🔴 强制执行上下文瘦身协议 (Context Slimming Protocol)**: 在进行任何文档变更之前，必须先执行：
  1. **废弃接口清理**: 识别并移除废弃的 API 定义、过期的智能体配置、过时的需求（不能仅注释掉）
  2. **历史讨论压缩**: 将所有现有的历史讨论、之前的变更审计追踪压缩为单行 `Context-Archived` 标签，并放在文档末尾
- 用户确认后才精准改写设计文档，坚决杜绝全量覆写导致大模型幻觉带来的文档污染
- **强制追加不可篡改审计戳**：在受影响文档尾部追加如下标记：
  > 🔄 **[Agent Synchronization Audit]**: Automated contract synchronization executed by `[AgentName]` at `YYYY-MM-DD` due to code refactoring in module `[ModuleName]`.

## 内部机制全览

### 双轨资产收敛规范

本 Skill 负责在整个项目生命周期中动态维护和双向更新以下两套核心索引资产：

| 资产 | 定位 | 内容 |
| :--- | :--- | :--- |
| `README.md` + `docs/` | 人类视角资产（Human-Centric Assets） | `README.md` 作为根目录总路由与导航锚点，严格以多维拓扑树（Topology Tree）形式映射 `docs/` 下的所有产品设计、通用域模型、API 契约、编码规范及部署拓扑 |
| `AGENTS.md` + `agents/` | AI 视角资产（Agent-Centric Assets） | `AGENTS.md` 作为 AI 协同网络的最高宪法与 runtime 上下文中心，动态登记 `agents/` 目录下所有衍生智能体的元数据、核心职责边界、边界上下文（Bounded Context）以及技能依赖 |

**🔴 上下文瘦身协议 (Context Slimming Protocol, MANDATORY)**：所有 `/autoproject-update` 执行都必须执行：
1. **废弃接口清理**: 自动识别并移除废弃的 API 定义、过期的智能体配置、过时的需求（不能仅注释掉）
2. **历史讨论压缩**: 将所有历史讨论、变更历史压缩为单行 `Context-Archived` 标签，放在文档末尾

**docs/ 分层架构组织**：
```text
docs/
├── architecture/       # 系统架构、拓扑设计、技术选型权衡 (Trade-offs)
├── database/           # 逻辑/物理数据模型、缓存策略、索引优化
├── api/                # OpenAPI Specification / RPC 契约接口
├── features/           # 业务领域模型 (Domain Models) 与状态机流转图
├── plans/              # 滚动式里程碑执行计划 (Rolling Milestone Plans)
├── deployment/         # CI/CD 流水线与多环境容器编排脚本
└── getting-started/    # 本地开发环境搭建、调试指南
```

**`app/` — 统一应用代码根目录**：所有项目源代码必须放在 `app/` 下。单体小项目代码直接放在 `app/` 中，多服务大项目拆分为 `app/client/`、`app/server/`、`app/admin/`。禁止在项目根目录出现裸的 `src/`、`client/`、`server/` 目录。*

### 智能体拓扑矩阵

| 智能体标识 | 核心治理域 (Core Domain) | 挂载底层技能 (Mounted Skills) | 核心交付物 (Core Deliverables) | 严格权限边界 (MANDATORY for Multi-Module) |
| :--- | :--- | :--- | :--- | :--- |
| **ProjectManagerAgent** | 全局生命周期编排：业务解耦、动态里程碑规划、子智能体调度、双轨资产收敛审计 | `autoproject` | `AGENTS.md`, `README.md`, `docs/plans/` | **🔴 只有 PM 智能体能触发跨层变更**: 所有跨层修改必须经过 PM 智能体，且 PM 必须在变更执行前输出 Impact Dashboard |
| **ArchitectAgent** | 系统架构拓扑：技术栈基线、数据建模(Schema)、解耦接口契约设计（不产生业务逻辑代码） | `autoproject`, [架构/建模/安全类技能] | `docs/architecture/`, `docs/database/`, `docs/api/` | **🔴 禁止修改代码**: 绝对不能触碰 `app/` 下的任何实现代码，只能处理设计文档 |
| **FeatureAgent** | 单体业务实现：端到端全栈代码逻辑（仅在 Single-Module 小项目模式下启用） | `autoproject`, [微服务/全栈开发类技能] | `app/`（统一代码根目录） | **🔴 仅适用于 Single-Module 模式**: 在 Multi-Module 模式下自动禁用 |
| **FrontendAgent** | 客户端表现层：UI/UX 交互、状态管理、现代前端工程化、管理后台前端（Multi-Module 大项目模式） | `autoproject`, [前端/交互/UI类技能] | `app/client/`, `app/web/`, `app/admin/frontend/` | **🔴 严格仅处理前端**: 绝对不能修改任何后端代码、数据库架构或 NGINX/Docker 配置，必须通过 PM 智能体上报跨层变更 |
| **BackendAgent** | 服务端领域层：高并发业务逻辑、持久化、分布式缓存、多租户权限控制（Multi-Module 大项目模式） | `autoproject`, [后端/安全/风控类技能] | `app/server/`, `app/core/`, `app/admin/backend/` | **🔴 严格仅处理后端**: 绝对不能触碰任何前端 UI 代码、CSS/HTML/JS 或表现层逻辑，必须通过 PM 智能体上报跨层变更 |
| **DeployAgent** | 基础设施(Infra)：多阶段容器化(Docker)、多容器全栈编排、CI/CD GitOps 流水线、自动化运维脚本 | `autoproject`, [DevOps/容器化类技能] | `Dockerfile`, `docker-compose.yml`, `.github/workflows/`, `nginx.conf` | **🔴 严格仅处理基础设施**: 绝对不能修改 `app/` 下的任何应用代码，只能处理基础设施和部署配置，必须通过 PM 智能体上报跨层变更 |

### 动态调度与仲裁路由规则

1. **域需求流转（Domain Requirement Routing）**：
   - 架构/建模/契约变更 → 锁死并唤醒 `ArchitectAgent`
   - 前端表现/交互/UI 变更 → 路由至 `FrontendAgent`（大项目）或 `FeatureAgent`（小项目）
   - 服务端逻辑/持久层/API 实现 → 路由至 `BackendAgent`（大项目）或 `FeatureAgent`（小项目）
   - 容器化/基础设施/流水线 → 路由至 `DeployAgent`
2. **🔴 强制跨层变更上报**: 任何跨越多个架构层的需求（如前端+后端变更、API+部署变更）必须首先独家上报至 `ProjectManagerAgent`。PM 智能体必须：
   - 在任何实现前立即输出高度结构化的 Impact Dashboard
   - 明确列出受影响的智能体、文件和潜在的副作用
   - 停止执行并等待用户确认后再向专业智能体派发
3. **冲突仲裁（Conflict Arbitration）**：当多智能体职责产生重叠，或用户输入模糊导致调度歧义时，自动触发 `ProjectManagerAgent` 仲裁机制，由 PM Agent 显式输出冲突澄清提问，禁止盲目执行。

### 里程碑计划流水线执行约束

基于 `docs/plans/YYYY-MM-DD-development-plan.md` 执行时，强制执行以下链条：
1. **Pre-check**：读取当前里程碑的 `[负责智能体]` 与 `[可用 Skills]`
2. **Execution**：激活挂载技能进行局部域编码，禁止跨里程碑进行非原子化交付
3. **Post-check**：验证交付物与测试基线，更新双轨资产后，方可向用户请求解锁下一里程碑

### 技能扫描与热插槽机制

Autoproject 在生成子智能体时，自动强制执行热扫描与依赖注入流程：

1. **父级依赖回溯**：扫描当前技能所在路径的父级目录（例如 `skills/autoproject/` → 扫描 `skills/` 全量内容）
2. **多模态路径解析与语义发现**：
   - **单文件技能模式 (`*.md`)**：读取 YAML frontmatter（`name` 和 `description`），若存在 `tags` 或 `target-agents`，以此为第一优先级（显式声明优先）；若无，则启动关键词语义匹配
   - **目录型技能包模式 (Folder)**：必须严格以该目录下的 `README.md` 作为唯一声明入口，缺失时降级检索 `SKILL.md`，禁止并发读取同级多个设计文档
3. **依赖倒置注入 (Dependency Injection)**：在生成的子智能体 Prompt 顶部，动态注入继承的超能力，路径统一为相对于项目根目录的 Workspace 格式（如 `@skills/foldername` 或 `@skills/filename`）

### 技能-智能体自动匹配规则

根据技能的 `name` 和 `description` 关键词自动分类匹配（同时支持 YAML frontmatter 的显式 `tags` / `target-agents` 声明，显式声明优先）：

- 架构类技能（关键词：`architect`, `schema`, `database`, `design`）→ ArchitectAgent
- 前端类技能（关键词：`frontend`, `ui`, `ux`, `vue`, `react`, `web`, `tailwind`）→ FrontendAgent
- 后端类技能（关键词：`backend`, `server`, `api`, `database`）→ BackendAgent
- 安全类技能（关键词：`security`, `vuln`, `audit`, `sec`）→ BackendAgent
- 部署类技能（关键词：`deploy`, `devops`, `docker`, `k8s`, `ci/cd`）→ DeployAgent
- 全栈类技能（包含前端类、后端类和安全类技能）→ FeatureAgent
- 所有技能都会完整出现在「技能索引」中，但仅匹配相关技能会挂载到对应智能体

### 项目架构模式自适应（Scale Autopilot）

根据模块数量、预估技术复杂度与分布式倾向，自动切换 `Single-Module (单体小项目)` 与 `Multi-Module (多服务大项目)` 模式。

大项目模式下：
1. 管理后台（Admin）严格按技术栈层级并入 `FrontendAgent` 与 `BackendAgent`
2. **🔴 严格层级隔离 (MANDATORY, NON-NEGOTIABLE)**:
   - FrontendAgent 绝对不能触碰任何后端代码或 NGINX/Docker 配置
   - BackendAgent 绝对不能触碰任何前端 UI 代码
   - 所有跨层变更必须经过 ProjectManagerAgent，且 PM 必须在变更前输出 Impact Dashboard
3. 禁止模糊的全栈智能体横向插手，确保分层纯粹性。

## 运行期子智能体技能自发激活机制

所有被本母体引擎孵化/生成的子智能体，其 System Prompt（`.md` 文件）头部必须原子化内嵌如下执行机制：

```markdown
# 🛑 AI 智能体运行期技能自发激活铁律 (Runtime Activation Protocol)
当你（当前智能体）承接人类用户的任务上下文时，必须强制执行以下思考链 (Chain-of-Thought)：
1. **技能感知 (Sensing)**：读取上方「挂载技能 (Mounted Skills)」列表中声明的 `@skills/` 绝对路由。
2. **按需激活 (On-Demand Activation)**：根据任务当前处于【设计/建模/编码/重构/调优】的哪一个具体阶段，自发调取对应技能包的上下文与规则指南。
3. **隐式合流 (Implicit Merge)**：无需人类明确指定技能名称，必须做到将技能规则与你自身的核心职责进行高密度合流，输出符合专业工程标准的交付物。
```

## 哲学

- **先设计，后编码** — 不跳过需求澄清和架构设计阶段
- **文档与代码双向同步** — 文档绝不落后于代码
- **智能体按需繁殖** — 每个阶段自动孵化对应角色的 AI 智能体
- **一问一答，渐进式推进** — AI 引导节奏，用户只需做选择题
- **人类可读 + AI 可执行** — 同一套资产同时服务人类和 AI
- **原子化操作，强制确认** — 所有变更必须先预览后执行
- **反臃肿（Anti-Bloat），反污染** — 只展示必要的变更摘要，杜绝全量 Diff
- **精益而不懈怠（Lean, not Negligent）** — 写最少的代码，但绝不裁剪安全、幂等性或数据完整性

## 重构亮点与改进

1. **解决死锁与模糊应答**：引入了**通用模糊应答降级协议（Universal Fallback Default Protocol）**。大模型最怕用户回答"随便"、"都可以"，现在会在所有阶段自动选择基于最佳实践的默认方案并附带 `[C]` 快捷确认符，强制推进状态机
2. **思考门禁（Thinking Gate Guard）**：为具备深度思考能力的模型添加硬输出边界——内部推理严禁泄露未来阶段内容到控制台输出，防止深度推理时的幻觉逃逸
3. **运行期心跳锚定（上下文失焦检测）**：在每次智能体输出的 Line 1 引入强制低 Token 成本心跳标记——一项运行期断言，用于检测长上下文交互中的"Lost in the Middle"和"Context Drift"现象。遗漏即触发立即手动垃圾回收
4. **精益资深开发防御机制（Lean Senior Dev Code-Bloat Weapon）**：引入**资深懒人阶梯（The Rungs Ladder）**——对所有代码生成型子智能体强制执行的 5 阶梯级联截断约束。编写应用代码前强制遍历：YAGNI → Stdlib → 平台 → 已有依赖 → 极简实现，并附带强制的升级路径溯源注释（`// ponytail: ...`）。安全、幂等性、限流、数据一致性、事务回滚作为红线绝对免于裁剪
2. **精细化大项目管理**：将原有的 `client/` / `server/` 术语升级为 **Single-Module** 与 **Multi-Module** 架构自适应，并明确指出大项目模式下管理后台（Admin）的前后端归属，杜绝了 AI 自动生成一个混乱的"AdminAgent"来把干净的系统架构搞脏
3. **初始化前预扫描（Pre-Scan Before Init）**：新增强制工作区预扫描门禁——初始化前检测既有代码/文档/配置，若存在则切换至增量拓扑适配模式，防止盲目破坏用户资产
3. **强化 Agentic 哲学**：使用了更具约束力的专业词汇（如：*原子化 Patch、双轨资产收敛、依赖倒置注入、限界上下文*），这些词汇能有效激活大模型底层训练集中的高级软件工程与架构设计认知
4. **杜绝 Diff 污染**：在反向更新（指令三）中，强制限定了 **"Anti-Bloat（反臃肿）规则"**，只展示局部结构化变更摘要，完美解决了实际开发中大模型生成几百行 Markdown 全量对比导致上下文爆掉的问题
5. **仲裁机制**：新增 `ProjectManagerAgent` 终审仲裁机制，解决多智能体职责重叠或用户输入模糊导致的调度歧义问题
6. **显式技能标签支持**：引入 YAML frontmatter 的 `tags` / `target-agents` 显式标签，实现"显式声明优先，隐式推荐兜底"，避免技能语义边界模糊（如 `database-security.md` 被同时匹配到多个智能体导致依赖膨胀）
7. **🔴 风控层 (Risk Control Layer)**：添加了**强制**的安全与可靠性约束：幂等性校验、全局敏感词异步解耦过滤流、令牌桶限流策略，在架构（阶段 2）和 API 契约（阶段 3）级别强制执行
8. **🔴 质量门禁 (Quality Gates)**：实现了**强制**的 CI/CD 质量检查：静态代码分析 (SonarQube)、依赖漏洞扫描 (Dependency-Check)、红队测试。DeployAgent 必须**拒绝**构建容器，如果红队测试失败
9. **🔴 上下文瘦身协议 (Context Slimming Protocol)**：在 `/autoproject-update` 中添加了**强制**的上下文清理：废弃接口清理 + 历史讨论压缩为单行 `Context-Archived` 标签——防止因上下文膨胀导致大模型幻觉
10. **🔴 严格的智能体权限边界**：强化了 Multi-Module 模式下的层级隔离：FrontendAgent/BackendAgent/DeployAgent 严格限制在各自域内；所有跨层变更必须经过 ProjectManagerAgent，并在执行前输出 Impact Dashboard
11. **精益资深开发防御机制（Lean Senior Dev Code-Bloat Weapon）**：引入**资深懒人阶梯（The Rungs Ladder）**——对所有代码生成型子智能体强制执行的 5 阶梯级联截断约束（YAGNI → Stdlib → 平台 → 已有依赖 → 极简实现），附带强制不可删除的 `// ponytail: [...] | Upgrade Trigger: [...]` 溯源注释。安全、幂等性、限流、数据一致性、事务回滚作为红线绝对免于裁剪。

## 参与贡献

欢迎提交 Issue 和 PR。修改 Skill 行为前请先阅读 `SKILL.md` 中的完整运行规范。

## 许可证

MIT License