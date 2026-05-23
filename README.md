# Autoproject

Autoproject 是一个进化式文档与智能体多栖孵化器。通过连贯对话引导你从零开始明确业务需求、推荐技术栈，并在项目全周期内自动同步生成人类可读的项目文档和 AI 智能体配置。

## Quickstart

为你的编程智能体装上 Autoproject：[Claude Code](#claude-code)、[Codex CLI](#codex-cli)、[Codex App](#codex-app)、[Gemini CLI](#gemini-cli)、[OpenCode](#opencode)、[Cursor](#cursor)、[GitHub Copilot CLI](#github-copilot-cli)。

## How it works

从你启动编程智能体的那一刻起，Autoproject 不会直接跳进去写代码。它会先退一步，通过 5 个串行阶段引导你把想法说清楚：

1. **业务摸底** — 提炼核心痛点，推荐不少于 3 套技术栈方案，说明各方案适用场景与权衡
2. **架构建模** — 确定数据存储、缓存策略、部署拓扑，产出架构文档和数据库 Schema
3. **业务拆解** — 将项目拆为 2~3 个核心模块（你可补充或调整），逐个定义流转逻辑和 API 契约
4. **工程落地** — 配置开发环境（原生启动优先，Docker 作为可选补充），规划部署方案和 CI/CD 流水线
5. **需求拆解与开发计划** — 对齐业务理解，锁定里程碑计划，制定清晰、循序渐进的开发计划（包含每个阶段的【开发目标】、【交付物】、【负责智能体】和【可用Skills】

每个阶段聊完后，Autoproject 在后台自动产出对应的文档和智能体配置。你只需要回答问题，文档和 AI 团队就同步就绪了。

项目进入中期后，使用 `/autoproject-change` 即可在需求变更时自动同步 `README.md`、`AGENTS.md`、设计文档和智能体配置，确保人类导航和 AI 宪法永远一致。

## Installation

### Claude Code

通过 Claude 官方插件市场安装：

```
/plugin install autoproject@https://github.com/YOUR_USER/YOUR_REPO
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
gemini extensions install https://github.com/YOUR_USER/YOUR_REPO
```
更新：
```bash
gemini extensions update autoproject
```

### OpenCode

在 `opencode.json` 中添加插件：

```json
{
  "plugin": ["autoproject@git+https://github.com/YOUR_USER/YOUR_REPO.git"]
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
copilot plugin marketplace add YOUR_USER/YOUR_REPO-marketplace
copilot plugin install autoproject@autoproject-marketplace
```

## The Basic Workflow

### 1. `/autoproject` 智能路由

根据项目状态自动判断：空项目走 init，已有项目走 change。一个命令入口覆盖全生命周期。

### 2. `/autoproject-init` 项目从零启动

五阶段渐进式孵化，AI 负责带节奏，每阶段一问一答：

| 阶段 | 对话主题 | 自动化产出 |
| :--- | :--- | :--- |
| 阶段 1 | 业务痛点、技术栈选择 | `AGENTS.md`、`docs/README.md`、`agents/ProjectManagerAgent.md` |
| 阶段 2 | 数据存储、缓存、拓扑 | `docs/architecture/`、`docs/database/SCHEMA.md`、`agents/ArchitectAgent.md` |
| 阶段 3 | 核心模块、API 契约 | `docs/features/`、`docs/api/`、`agents/FeatureAgent.md`（小项目）或 `agents/FrontendAgent.md`+`agents/BackendAgent.md`（大项目） |
| 阶段 4 | 打包、环境、CI/CD | `docs/deployment/`、`docs/getting-started/`、`agents/DeployAgent.md` |
| 阶段 5 | 对齐业务理解、锁定里程碑、制定开发计划 | `docs/plans/YYYY-MM-DD-development-plan.md`（每个阶段包含【开发目标】、【交付物】、【负责智能体】和【可用Skills】） |

### 3. `/autoproject-change [变更描述]` 细节改变同步

需求变更时自动同步：
- `README.md` — 追加新功能文档路径
- `AGENTS.md` — 更新智能体职责和技能索引
- `docs/features/` — 孵化新文档骨架
- `agents/` — 繁殖或更新智能体

### 4. `/autoproject-update [模块名]` 代码反向更新文档

子智能体完成编码后，强制对比代码与文档差异，先展示结构化变更摘要而非全量 Diff，等待用户确认后再反向同步 `docs/` 下的设计文档并留审计日志。

## What's Inside

### 双轨资产体系

| 资产 | 定位 | 内容 |
| :--- | :--- | :--- |
| `README.md` + `docs/` | 人类导航 | 项目总导航、架构设计、数据库 Schema、API 定义、部署指南 |
| `AGENTS.md` + `agents/` | AI 宪法 | 技能索引、智能体角色表、各子智能体 Prompt 配置 |

### 智能体矩阵

| 智能体 | 职责 | 自动匹配的技能类型 | 阶段产出 |
| :--- | :--- | :--- | :--- |
| **ProjectManagerAgent** | 全局业务理解、项目管理、子智能体任务调度、开发计划制定 | 仅 autoproject | 阶段 1、阶段 5 |
| **ArchitectAgent** | 架构设计、数据库建模、API 契约定义（不写业务代码） | 架构类、数据库类 | 阶段 2 |
| **FeatureAgent** | 全栈功能实现（仅小项目模式下启用，负责前后端全量业务逻辑） | 全栈类、通用开发类 | 阶段 3 |
| **FrontendAgent** | 前端开发：客户端界面、UI/UX、交互逻辑、状态管理及管理端前端（大项目模式） | 前端类、UI/UX 类（包含 tailwind 相关技能） | 阶段 3 |
| **BackendAgent** | 后端开发：服务端业务逻辑、API、数据库操作、性能优化及管理端后端（大项目模式） | 后端类、安全类、数据库类 | 阶段 3 |
| **DeployAgent** | CI/CD 编排、Docker 多阶段构建、Docker-Compose 多容器编排、自动化部署脚本 | 部署类、DevOps 类 | 阶段 4 |

### 技能扫描与装配

Autoproject 在生成子智能体时，自动扫描当前技能所在目录的父级目录（例如 autoproject 在 `skills/autoproject/` 则扫描 `skills/`），将匹配的技能装配到对应智能体上。支持单文件技能（`*.md`）和目录包技能（优先读取 `README.md`，不存在时才读取 `SKILL.md`）。

**大项目架构分层原则**：管理后台需求不设立独立全栈智能体，而是按技术栈层级，将其前端与交互并入 `FrontendAgent`，后端与权限服务并入 `BackendAgent`，确保架构分层纯粹性。

## Philosophy

- **先设计，后编码** — 不跳过需求澄清和架构设计阶段
- **文档与代码双向同步** — 文档绝不落后于代码
- **智能体按需繁殖** — 每个阶段自动孵化对应角色的 AI 智能体
- **一问一答，渐进式推进** — AI 引导节奏，用户只需做选择题
- **人类可读 + AI 可执行** — 同一套资产同时服务人类和 AI

## Contributing

欢迎提交 Issue 和 PR。修改 Skill 行为前请先阅读 `SKILL.md` 中的完整运行规范。

## License

MIT License