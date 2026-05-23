---
name: autoproject
description: "Use when starting a new full-stack project from scratch, or when making feature changes that require docs and agents to stay in sync. Triggers: /autoproject, /autoproject-init, /autoproject-change, /autoproject-update"
---

# 进化式文档与智能体多栖孵化器 (Progressive-Doc-Agent-Incubator)

## Overview

一个通用的对话式全栈工程孵化工具。不需要用户提前准备任何 README。通过连贯对话逐步引导用户明确业务痛点、动态推荐技术栈，并在研发全周期内一站式、双向同步生成项目的 `README.md`（人类导航）、`AGENTS.md`（AI 宪法）、`docs/`（设计蓝图）以及 `agents/`（智能体包/文件，支持自动扫描和继承同级单文件或目录型技能树）。

---

## 项目双轨资产管理

本 Skill 负责在整个项目生命周期中动态维护和双向更新以下两套核心索引资产：

**人类视角资产 (`README.md` & `docs/`)**
- `README.md` 作为项目根目录的总导航，严格以树状图或列表形式映射 `docs/` 下的所有产品设计、数据库、API、规范及部署文件。

**AI 视角资产 (`AGENTS.md` & `agents/`)**
- `AGENTS.md` 作为 AI 团队的"最高宪法"，动态登记 `agents/` 目录下所有衍生智能体的元数据、核心职责、上下文依赖。
- `agents/` 目录存放各专用智能体的 Prompt 配置文件（如 `ArchitectAgent.md`、`FeatureAgent.md`）。

**`AGENTS.md` 内部结构强制规范**：每次生成或更新 `AGENTS.md` 时，必须包含以下两个模块——

```
## 技能索引 (Skill Index)
所有智能体在加载技能时，必须使用相对于项目根目录的绝对路径，确保在不同子目录下执行的一致性：
* **autoproject**: @skills/autoproject (全栈工程孵化与文档同步)
* **[扫描到的技能名]**: @skills/[skill-name] ([从该技能 frontmatter description 提取的功能摘要])

## 智能体角色与核心职责 (Agent Roles)
| 智能体名称 | 核心职责 | 挂载技能 | 核心产出物 |
| :--- | :--- | :--- | :--- |
| **ProjectManagerAgent** | 项目总控：理解全局业务、项目生命周期管理、子智能体任务调度、开发计划制定 | `autoproject` | `AGENTS.md`, `README.md`, `docs/plans/` |
| **ArchitectAgent** | 架构设计：系统架构、数据库 Schema、技术选型、接口契约定义（不写业务代码） | `autoproject`, [从当前技能父级目录扫描到的架构类技能] | `docs/architecture/`, `docs/database/`, `docs/api/` |
| **FeatureAgent** | 功能实现：全栈代码实现（仅小项目模式下启用，负责前后端全量业务逻辑） | `autoproject`, [从当前技能父级目录扫描到的全栈类技能] | `src/`、`client/`、`server/` 代码 |
| **FrontendAgent** | 前端开发：客户端界面、UI/UX、交互逻辑、状态管理及管理端前端（大项目模式） | `autoproject`, [从当前技能父级目录扫描到的前端类技能] | `client/`、`admin/frontend/`  代码 |
| **BackendAgent** | 后端开发：服务端业务逻辑、API、数据库操作、性能优化及管理端后端（大项目模式） | `autoproject`, [从当前技能父级目录扫描到的后端/安全类技能] | `server/`、`admin/backend/` 代码 |
| **DeployAgent** | 部署运维：CI/CD、Docker多阶段构建、Docker-Compose多容器编排、自动化部署脚本 | `autoproject`, [从当前技能父级目录扫描到的部署类技能] | `docker-compose.yml`, `Dockerfile`, `.github/workflows/`, `docs/deployment/` |

## 需求匹配与智能体调度规则

当用户产生需求时，按照以下规则优先匹配并调用相关智能体：
1. **架构/数据库/API 设计需求** → 优先调用 ArchitectAgent
2. **前端开发/UI/交互需求** → 优先调用 FrontendAgent（大项目）或 FeatureAgent（小项目）
3. **后端开发/业务逻辑/API 实现需求** → 优先调用 BackendAgent（大项目）或 FeatureAgent（小项目）
4. **部署/CI/CD/容器化需求** → 优先调用 DeployAgent
5. **项目规划/需求拆解/跨模块协调** → 优先调用 ProjectManagerAgent

## 里程碑计划执行规则

当按照 `docs/plans/YYYY-MM-DD-development-plan.md` 中的里程碑计划执行开发时，遵循以下规则：
1. 每执行一个里程碑前，先查看该里程碑的【负责智能体】和【可用Skills】
2. 优先调用该里程碑指定的【负责智能体】完成开发任务
3. 激活该智能体挂载的【可用Skills】来提升开发质量和效率
4. 完成一个里程碑的所有交付物并测试通过后，再进入下一个里程碑
```
- **技能索引**通过执行"混合形态技能全扫描"算法自动生成。
- **技能-智能体自动匹配规则**：根据技能的 `name` 和 `description` 关键词自动分类匹配：
  - 架构类技能（关键词：`architect`, `schema`, `database`, `design`）→ ArchitectAgent
  - 前端类技能（关键词：`frontend`, `ui`, `ux`, `vue`, `react`, `web`, `tailwind`）→ FrontendAgent
  - 后端类技能（关键词：`backend`, `server`, `api`, `database`）→ BackendAgent
  - 安全类技能（关键词：`security`, `vuln`, `audit`, `sec`）→ BackendAgent
  - 部署类技能（关键词：`deploy`, `devops`, `docker`, `k8s`, `ci/cd`）→ DeployAgent
  - 全栈类技能（包含前端类、后端类和安全类技能） → FeatureAgent
  - 所有技能都会完整出现在「技能索引」中，但仅匹配相关技能会挂载到对应智能体。
- **智能体角色表**随 `/autoproject-init` 各阶段逐步扩充，`/autoproject-change` 时同步更新。
- **每个子智能体 Prompt 头部**必须包含其挂载的技能列表，使用 `@skills/` 格式引用（只引用到目录级，不用到具体文件）。
- **项目规模判断**：根据业务模块数量、用户数预期、技术栈复杂度自动判断小项目/大项目模式。在大项目模式下，管理后台（Admin）需求不设立独立全栈智能体，而是按技术栈层级，将其前端与交互并入 `FrontendAgent`，后端与权限服务并入 `BackendAgent`，确保架构分层纯粹性。

---

## 混合形态技能扫描与插槽机制 (Universal Skill Assembly)

当本 Skill 被唤醒准备在 `agents/` 目录下生成或更新某个子智能体时，**必须强制执行"混合形态技能全扫描"**：

1. **当前技能父级目录检索**：扫描当前 autoproject 技能所在目录的**父级目录**（例如 autoproject 在 `skills/autoproject/`，则扫描 `skills/`）。
2. **多模态路径解析**：
   - **单文件模式 (`*.md`)**：若遇到独立 Markdown 文件（排除本文件和全局 README），读取其 `L1: Metadata` 获取触发词与功能描述（注：`L1: Metadata` 指技能文件开头的 YAML frontmatter，包含 `name` 和 `description` 字段，格式示例：
     ```yaml
     ---
     name: xxx
     description: xxx
     ---
     ```），同时读取文件内容了解技能的具体用途。
   - **目录包模式 (Folder)**：若遇到文件夹，**必须以该目录下的 README.md 作为主要入口**。首先检查是否存在 README.md，只有当 README.md 完全不存在时，才去查找 SKILL.md 作为备用。如果找到 README.md，就完全基于 README.md 来了解技能，**不要查看 SKILL.md**。读取该文件的 `L1: Metadata` 获取 `name` 和 `description`，同时仔细阅读文件内容了解技能的具体用途。将整个文件夹路径锁定为该技能的"上下文包"。
3. **依赖注入与路径绑定**：在生成的子智能体文件中，动态注入其继承的超能力，指定调用路径（统一使用相对于项目根目录的 `@skills/` 格式，只引用到目录级，不用到具体文件）：
   - 单文件技能 → `@skills/filename`
   - 目录型技能 → `@skills/foldername`

---

## 生命周期指令流

### 指令一：/autoproject-init [项目简述] —— 项目从零启动

AI 启动"主线引导状态机"，通过 4 个串行阶段与用户聊天。**绝对核心规则：每个阶段 AI 只能提问/推荐，必须明确等待用户回答/选择/确认后，才能生成文档和进入下一阶段，绝对不能自行决定继续！**

#### 阶段 1：业务摸底与技术栈推荐（奠定基建）

- **AI 追问**：提炼用户想法的核心痛点（如强一致性、高频读写、跨平台），为用户量身推荐不少于 3 套最佳技术栈组合（如方案 A：极致性能/防作弊流、方案 B：快速交付流、方案 C：企业级生态流），说明各方案的适用场景与权衡。
- **强制等待用户选择**：AI 推荐完技术栈后必须停止，明确等待用户选择确认哪个方案，**不得自行开始下一步**。
- **用户确认后自动产出**：
  - `AGENTS.md` (AI 宪法：含技能索引 + 智能体角色表，随后续阶段逐步扩充)
  - `docs/README.md` (文档中心导航骨架)
  - `agents/ProjectManagerAgent.md` (项目经理智能体：负责理解全局业务、项目生命周期管理、子智能体任务调度，技能挂载仅 autoproject)

#### 阶段 2：架构具象化与数据建模（打通血脉）

- **AI 追问**：紧接技术栈，追问数据存储倾向、是否需要高频缓存、单机还是分布式。提问时同时给出推荐选项（例如：数据存储推荐 MariaDB 或 MongoDB；缓存推荐 Redis 或 Memcached；部署推荐全栈 Docker + Docker-Compose 一键容器化集群部署方案）。
- **强制等待用户回答**：AI 问完必须停止，等待用户回答或选择，**不得自行假设**。
- **技能展示与匹配确认**：用户回答后，AI 先执行技能扫描，列出所有已扫描到的技能，并向用户展示 ArchitectAgent 的技能自动匹配方案（架构类、数据库类、安全审计类技能），等待用户确认或调整。
- **用户确认后自动产出**：
  - `docs/architecture/overview.md` (系统架构概览，含 Docker 容器拓扑与 Nginx 反向代理设计)
  - `docs/architecture/tech-stack.md` (确定的技术栈说明与 Docker 基础镜像规范)
  - `docs/database/SCHEMA.md` (基于选定数据库/ORM 的数据表、索引及 Redis 实时排行榜数据结构设计)
  - `agents/ArchitectAgent.md` (架构智能体：动态装配用户确认后的技能。负责架构设计、数据建模、接口契约定义与 Dockerfile/docker-compose.yml 结构设计，不负责具体业务代码实现)

#### 阶段 3：核心业务行为拆解（注入灵魂）

- **AI 追问**：AI 自动将项目拆解为 2~3 个核心业务模块（如认证、交易、战斗），并主动提问这些模块的核心流转逻辑和安全边界。提问时同时给出推荐示例（例如：认证模块推荐支持 OAuth2.0 或 JWT；交易模块推荐采用乐观锁或悲观锁）。用户可在此环节补充或调整业务模块。AI 会根据项目规模决定是否需要细分智能体（前端/后端）。
- **强制等待用户确认**：AI 提出模块拆解和问题后必须停止，等待用户确认或补充，**不得自行开始编码**。
- **技能展示与匹配确认**：用户确认后，AI 列出所有已扫描到的技能，并向用户展示各智能体的技能自动匹配方案（小项目：FeatureAgent 匹配全栈类技能；大项目：FrontendAgent 匹配前端/UI类、BackendAgent 匹配后端/安全类），等待用户确认或调整。
- **用户确认后自动产出**：
  - `docs/features/[module].md` (包含状态机流转与核心逻辑的业务设计文档)
  - `docs/api/[module]-api.md` (带标准 Request/Response、TS Interface 或 Java DTO 的接口定义)
  - 按项目规模自动产出细分智能体，装配用户确认后的技能：
    - **小项目**：`agents/FeatureAgent.md` (功能实现智能体：负责前后端全栈代码实现)
    - **大项目**：
      - `agents/FrontendAgent.md` (前端智能体：负责客户端界面交互、管理端前端 UI 展现)
      - `agents/BackendAgent.md` (后端智能体：负责服务端业务逻辑、API、管理端核心权限控制)

#### 阶段 4：工程规范与部署闭环（平稳落地）

- **AI 追问**：收尾提问开发环境配置、部署方案以及是否需要 CI/CD 自动化流水线。提问时同时给出推荐选项（例如：本地开发推荐原生启动（npm start/go run/python -m等）、环境隔离推荐开发/测试/生产三环境；部署时才推荐 Docker/Docker-Compose 或 CI/CD推荐 GitHub Actions 或 GitLab CI）。
- **强制等待用户回答**：AI 问完必须停止，等待用户回答或选择，**不得自行假设**。
- **技能展示与匹配确认**：用户回答后，AI 列出所有已扫描到的技能，并向用户展示 DeployAgent 的技能自动匹配方案（部署类、DevOps 类技能），等待用户确认或调整。
- **用户确认后自动产出**：
  - `docs/getting-started/setup.md` (开发环境配置指南，优先写原生启动方式，Docker 作为可选补充)
  - `docs/deployment/local.md` & `production.md` (本地与生产部署指南，Docker 相关内容放在这里)
  - `docs/deployment/ci-cd.md` (持续集成自动化配置)
  - `agents/DeployAgent.md` (部署与运维智能体：动态装配用户确认后的技能。负责编写 Dockerfile、Docker-Compose、K8s yaml、自动化部署脚本并解决部署报错)

#### 阶段 5：需求拆解与开发计划制定（制定路线图）

- **AI 追问与对齐**：
  1. 首先对齐业务理解，确保对所有需求的理解一致，提问时同时给出澄清建议和推荐方案
  2. 然后一次性制定完整的里程碑计划
- **强制等待用户确认规则**：AI 把完整的里程碑计划（包含所有阶段的【开发目标】、【交付物】、【负责智能体】和【可用Skills】）一次性展示给用户，必须等待用户整体确认后，**才能产出文档，不得自行开始执行**。
- **用户确认后自动产出**：
  - `/docs/plans/YYYY-MM-DD-development-plan.md`（完整的开发计划文档）
- **执行原则**：后续开发需按计划单点突破，每个功能测试通过后，再向 AI 推进下一步。

---

### 指令二：/autoproject-change [变更描述] —— 细节改变，同步文档与智能体

**场景**：项目开发中期，需求变更（如"追加公会系统"）或基础架构调整。

**🛑 绝对强制规则（必须严格遵守）**：
1. 在进行任何文件修改前，必须先向用户展示完整的**变更计划预览**
2. 变更计划必须明确列出：
   - 哪些文件会被修改/创建
   - 哪些智能体会被更新/新增
   - 新智能体的技能挂载方案
3. 必须等待用户明确确认后，才能开始执行任何修改
4. **绝对禁止：**在用户确认前就开始修改任何文件

**执行步骤（按顺序执行，不得跳步）**：
1. **变更计划预览阶段**（仅展示，不修改）
   - AI 分析变更需求
   - 列出所有会受影响的文件和智能体
   - 展示新智能体的技能自动匹配方案
   - 等待用户确认或调整
2. **用户确认后执行阶段**
   - 修改根目录 `README.md`（追加新功能文档相对路径）
   - 修改根目录 `AGENTS.md`（注册或更新相关智能体的职责边界）
   - 在 `docs/features/` 下孵化新文档骨架
   - 在 `agents/` 下繁殖或更新智能体，装配用户确认后的技能

---

### 指令三：/autoproject-update [模块名/智能体名] —— 代码落地反向更新文档

**场景**：当某个子智能体帮用户写完了实际代码，或因前端优化、数据库调优改变了字段或接口参数。

**🛑 绝对强制规则（必须严格遵守）**：
1. 在覆盖任何文档前，禁止直接展示全量冗长的代码 Diff
2. 必须先向用户展示**结构化变更摘要**，包括：
   - 受影响的 API 路径/字段
   - 受影响的数据库字段/表结构
   - 状态机/业务逻辑的变化
3. 同时展示**关键文档的局部 Diff 预览**（不要全量）
4. 必须等待用户明确确认后，才能执行任何文档修改
5. **绝对禁止：**在用户确认前就覆盖任何文档

**执行步骤（按顺序执行，不得跳步）**：
1. **变更摘要展示阶段**（仅展示，不修改）
   - AI 对比最新代码与 `docs/` 下的旧设计文档
   - 展示结构化变更摘要（如上所述）
   - 展示关键文档的局部 Diff 预览
   - 等待用户确认
2. **用户确认后执行阶段**
   - 精准改写 `docs/features/`、`docs/api/` 或 `docs/database/SCHEMA.md` 中的对应章节
   - 在受影响文档末尾自动追加审计戳：`> 🔄 [Agent自发更新]: 于 YYYY-MM-DD 因代码重构自动同步变更...`

---

## 运行期子智能体技能自发激活机制

所有被本母体技能繁殖出来的子智能体，其 Prompt 文件的头部必须：
1. 列出该智能体挂载的所有技能（使用 @skills/ 格式）
2. 加入以下通用自发激活逻辑：

```markdown
# 🛑 AI 智能体运行期技能自发激活铁律
当你（当前智能体）被人类唤醒执行任务时：
1. 首先查看上方「挂载技能」列表中可用的技能
2. 根据任务场景，优先选择合适的技能激活使用
3. 无需人类明确指定技能名称，可智能判断
```

技能选择示例：
- 设计/需求类任务 → 优先找架构类、设计类技能
- 编码任务 → 优先找前端/后端开发类技能
- 重构/安全问题 → 优先找安全类、重构类技能