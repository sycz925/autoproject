# Autoproject

Autoproject is a Progressive Architecture Evolution & Multi-Agent Topology Incubator. Built upon the **"Documentation as Code (DaC)"** and **"Agentic Engineering"** philosophies, it guides you from zero through coherent conversation—clarifying business requirements, recommending technology stacks, and automatically generating and synchronizing human-readable project documentation and AI agent configurations across the entire project lifecycle.

## Quickstart

Install Autoproject for your coding agent: [Claude Code](#claude-code), [Codex CLI](#codex-cli), [Codex App](#codex-app), [Gemini CLI](#gemini-cli), [OpenCode](#opencode), [Cursor](#cursor), [GitHub Copilot CLI](#github-copilot-cli).

> 中文用户请参阅 [README.zh-CN.md](README.zh-CN.md)

## How it works

From the moment you launch your coding agent, Autoproject does not jump straight into writing code. It steps back and guides you through 5 serial phases to crystallize your ideas:

1. **Domain Diagnosis & Technology Stack Selection** — Extract core pain points (concurrency, data consistency, real-time demands). Dynamically output 3 differentiated, production-oriented technology stack topology combinations, articulating the architectural trade-offs of each.
2. **System Architecture Topology & Data Modeling** — Determine data persistence strategy (SQL vs NoSQL), multi-tier caching topology, and network contract patterns. Produce architecture documents and database Schema.
3. **Bounded Context Delineation & API Contract Declaration** — Abstract the business into 2–3 core Bounded Contexts, defining transition logic and API contracts for each.
4. **Engineering Standards & GitOps Closed Loop** — Configure local native development topology (Native Startup First) and multi-environment isolation (Dev / Staging / Prod). Plan deployment and CI/CD pipelines.
5. **Rolling Milestone Planning** — Output a complete multi-phase development plan in a single pass, clearly defining each Milestone's [Core Objective], [Entry/Exit Criteria (UAT Criteria)], [Responsible Agent], and [Mounted Skills].

After each phase, Autoproject automatically produces the corresponding documents and agent configurations. You just answer questions—the docs and AI team are ready in sync.

**Fallback Mechanism**: If you respond ambiguously (e.g., "whatever you think," "either is fine"), the AI outputs a single recommended default option based on best practices and requests confirmation again—no infinite looping.

Mid-project, use `/autoproject-change` to automatically synchronize `README.md`, `AGENTS.md`, design documents, and agent configurations when requirements change, ensuring the human navigation and AI constitution are always aligned.

## Installation

### Claude Code

Install via the Claude official plugin marketplace:

```
/plugin install autoproject@https://github.com/sycz925/autoproject
```

Or manually place the skill in Claude Code's skills directory:

```bash
mkdir -p ~/.claude/skills/autoproject
cp SKILL.md ~/.claude/skills/autoproject/
```

### Codex CLI

Install via Codex plugin marketplace:

```
/plugins
```
Search for `autoproject`, select Install.

Or copy manually:

```bash
mkdir -p ~/.agents/skills/autoproject
cp SKILL.md ~/.agents/skills/autoproject/
```

### Codex App

In Codex App: Plugins → search `autoproject` → click `+` to install.

### Gemini CLI

```bash
gemini extensions install https://github.com/sycz925/autoproject
```
Update:
```bash
gemini extensions update autoproject
```

### OpenCode

Add the plugin in `opencode.json`:

```json
{
  "plugin": ["autoproject@git+https://github.com/sycz925/autoproject.git"]
}
```

Refer to [.opencode/INSTALL.md](.opencode/INSTALL.md) for first-time setup.

### Cursor

In Cursor Agent chat:

```
/add-plugin autoproject
```

Or search for `autoproject` in the plugin marketplace.

### GitHub Copilot CLI

```bash
copilot plugin marketplace add sycz925/autoproject-marketplace
copilot plugin install autoproject@autoproject-marketplace
```

## The Basic Workflow

### 1. `/autoproject` Intelligent Routing

Automatically determines project state: empty projects follow init, existing projects follow change. One command entry covers the entire lifecycle.

### 2. `/autoproject-init` Project from Zero

Five-phase progressive incubation, AI-driven cadence. **🛑 ABSOLUTE IRON LAW: In each phase, the AI may ONLY ask questions and make recommendations. After outputting recommendations, it MUST STOP IMMEDIATELY! It MUST NOT generate any documents. It MUST NOT advance to the next phase. It MUST explicitly wait for the user's answer/selection/confirmation before continuing!!!**

| Phase | Topic | Automated Deliverables |
| :--- | :--- | :--- |
| Phase 1 | Business pain points, tech stack selection | `AGENTS.md` (with PM role & basic skill index), `docs/README.md` (document index skeleton), `agents/ProjectManagerAgent.md` (lifecycle controller) |
| Phase 2 | Data storage, caching, topology | `docs/architecture/overview.md` (network topology, Nginx reverse proxy, container isolation), `docs/architecture/tech-stack.md`, `docs/database/SCHEMA.md` (DDL, indexes, cache eviction), `agents/ArchitectAgent.md` (dynamic skill assembly) |
| Phase 3 | Core modules, API contracts | `docs/features/[module].md` (domain model & state machine diagrams), `docs/api/[module]-api.md` (OpenAPI-compliant), `agents/FeatureAgent.md` (small) or `agents/FrontendAgent.md`+`agents/BackendAgent.md` (large) |
| Phase 4 | Packaging, environments, CI/CD | `docs/getting-started/setup.md` (native startup baseline), `docs/deployment/local.md` & `production.md`, `docs/deployment/ci-cd.md`, `agents/DeployAgent.md` (hot skill mounting) |
| Phase 5 | Align business understanding, lock milestones, produce development plan | `docs/plans/YYYY-MM-DD-development-plan.md` (each milestone includes [Core Objective], [Entry/Exit Criteria], [Responsible Agent], and [Mounted Skills]) |

### 3. `/autoproject-change [Change Description]` Declarative Change & Topology Dynamic Reshaping

**🛑 Zero-File-Touch Before Consent: FORBIDDEN to modify ANY workspace assets before obtaining explicit user authorization!**

When requirements change:
- **Impact Analysis View**: The AI first generates a highly structured impact analysis dashboard with substance-level detail—NOT just metadata:
  - **File Mutation Map**: paths to be modified/created/deleted
  - **Per-File Content Patch Preview (MANDATORY)**: for EVERY file in the File Mutation Map, the AI MUST show a localized content-level Diff preview—the actual sections, paragraphs, tables, or code blocks being added, modified, or removed. This is NOT optional. The user cannot meaningfully approve a change without seeing what concrete content will change inside each file.
  - **Agent Dynamic Patch**: responsibility micro-adjustments and new skill mounting plans, including specific role descriptions or skill mounting lists being updated
  - **Side Effects**: potentially broken backward compatibility or technology stack drift
- **🛑 STOP IMMEDIATELY! WAIT FOR USER CONFIRMATION!**: After presenting the impact analysis with per-file content patches, the AI MUST stop all operations and wait for explicit "confirm execution" from the user.
- Only after explicit user confirmation may atomic asset overwrites be dispatched.

### 4. `/autoproject-update [Module Name]` Reverse Contract Synchronization & Document Audit

**🛑 Anti-Bloat & Anti-Diff Rule: FORBIDDEN to dump verbose full-code Diffs directly in the console!**

After a sub-agent completes coding:
- **Change Semantic Summary**: Architecture-oriented change sets—contract deviations (e.g., API `/api/v1/user` added `status` field), physical model deviations (e.g., `SCHEMA.md` needs index `idx_user_status`)
- **Precise Localized Patch Preview**: Display ONLY the localized Markdown Diff of affected sections
- **🛑 STOP IMMEDIATELY! WAIT FOR USER CONFIRMATION!**: After presenting the summary and Patch preview, the AI MUST stop all operations and wait for explicit user confirmation.
- Precisely rewrite design documents upon confirmation. Full-document overwrites causing LLM hallucination-induced pollution are STRICTLY FORBIDDEN.
- **Mandatory immutable audit stamp** appended to affected documents:
  > 🔄 **[Agent Synchronization Audit]**: Automated contract synchronization executed by `[AgentName]` at `YYYY-MM-DD` due to code refactoring in module `[ModuleName]`.

## What's Inside

### Dual-Track Asset Convergence Specification

| Asset | Role | Content |
| :--- | :--- | :--- |
| `README.md` + `docs/` | Human-Centric Assets | Root routing hub & navigational anchor, mapping all product designs, domain models, API contracts, coding standards, and deployment topologies via the Topology Tree |
| `AGENTS.md` + `agents/` | Agent-Centric Assets | Supreme constitution & runtime context hub, dynamically registering metadata, responsibility boundaries, Bounded Context, and skill dependencies for all derived agents |

**docs/ Layered Architecture**:
```text
docs/
├── architecture/    # System architecture, topology design, technology trade-off analysis
├── database/        # Logical/physical data models, caching strategies, index optimization
├── api/             # OpenAPI Specification / RPC contract interfaces
├── features/        # Business domain models & state machine transition diagrams
├── plans/           # Rolling milestone execution plans
└── deployment/      # CI/CD pipelines & multi-environment container orchestration scripts
```

### Agent Topology Matrix

| Agent | Core Governance Domain | Mounted Skills | Core Deliverables |
| :--- | :--- | :--- | :--- |
| **ProjectManagerAgent** | Global lifecycle orchestration: business decomposition, dynamic milestone planning, sub-agent dispatch, dual-track asset convergence audit | `autoproject` | `AGENTS.md`, `README.md`, `docs/plans/` |
| **ArchitectAgent** | System architecture topology: technology stack baseline, data modeling (Schema), decoupled interface contract design (does NOT produce business logic code) | `autoproject`, [architecture/modeling/security skills] | `docs/architecture/`, `docs/database/`, `docs/api/` |
| **FeatureAgent** | Monolithic business implementation: end-to-end full-stack code logic (enabled ONLY in Single-Module small-project mode) | `autoproject`, [microservice/full-stack skills] | `src/`, `client/`, `server/` |
| **FrontendAgent** | Client presentation layer: UI/UX interactions, state management, modern frontend engineering, admin panel frontend (Multi-Module large-project mode) | `autoproject`, [frontend/interaction/UI skills] | `client/`, `web/`, `admin/frontend/` |
| **BackendAgent** | Server-side domain layer: high-concurrency business logic, persistence, distributed caching, multi-tenant authorization (Multi-Module large-project mode) | `autoproject`, [backend/security/risk-control skills] | `server/`, `core/`, `admin/backend/` |
| **DeployAgent** | Infrastructure (Infra): multi-stage containerization (Docker), multi-container full-stack orchestration, CI/CD GitOps pipelines, automated operations scripts | `autoproject`, [DevOps/containerization skills] | `Dockerfile`, `docker-compose.yml`, `.github/workflows/` |

### Dynamic Dispatch & Arbitration Routing Rules

1. **Domain Requirement Routing**:
   - Architecture/modeling/contract changes → Lock and awaken `ArchitectAgent`
   - Frontend presentation/interaction/UI changes → Route to `FrontendAgent` (large) or `FeatureAgent` (small)
   - Server-side logic/persistence/API implementation → Route to `BackendAgent` (large) or `FeatureAgent` (small)
   - Containerization/infrastructure/pipeline → Route to `DeployAgent`
2. **Conflict Arbitration**: When multiple agent responsibilities overlap, or ambiguous user input causes dispatch ambiguity, automatically trigger the `ProjectManagerAgent` arbitration mechanism. The PM Agent MUST explicitly output a conflict-clarification question. Blind execution is FORBIDDEN.

### Milestone Pipeline Execution Constraints

When executing against `docs/plans/YYYY-MM-DD-development-plan.md`, the following mandatory chain applies:
1. **Pre-check**: Read the current milestone's `[Responsible Agent]` and `[Available Skills]`
2. **Execution**: Activate mounted skills for localized domain coding. Cross-milestone, non-atomic delivery is FORBIDDEN.
3. **Post-check**: Validate deliverables and test baselines. Update dual-track assets before requesting user authorization to unlock the next milestone.

### Skill Scanning & Hot-Injection Mechanism

When generating sub-agents, Autoproject enforces a hot-scan and dependency injection pipeline:

1. **Parent Dependency Backtracking**: Scan the parent directory (e.g., `skills/autoproject/` → scan entire `skills/`)
2. **Multi-Modal Path Resolution**:
   - **Single-File Skill (`*.md`)**: Read YAML frontmatter (`name`, `description`). If `tags` or `target-agents` exist, treat as first-priority (explicit declaration preferred); otherwise, keyword-based semantic matching.
   - **Directory-Package Skill (Folder)**: MUST strictly use `README.md` as the sole declaration entry. Degrade to `SKILL.md` only if `README.md` is absent. Concurrent reads of sibling design documents are FORBIDDEN.
3. **Dependency Inversion Injection**: Dynamically inject inherited capabilities at sub-agent Prompt headers using Workspace Root format (`@skills/foldername` or `@skills/filename`)

### Skill-to-Agent Auto-Matching Rules

Classify and match skills by keyword analysis of `name` and `description` (with `tags` / `target-agents` explicit declarations taking priority):

- Architectural skills (keywords: `architect`, `schema`, `database`, `design`) → ArchitectAgent
- Frontend skills (keywords: `frontend`, `ui`, `ux`, `vue`, `react`, `web`, `tailwind`) → FrontendAgent
- Backend skills (keywords: `backend`, `server`, `api`, `database`) → BackendAgent
- Security skills (keywords: `security`, `vuln`, `audit`, `sec`) → BackendAgent
- Deployment skills (keywords: `deploy`, `devops`, `docker`, `k8s`, `ci/cd`) → DeployAgent
- Full-stack skills (spanning frontend, backend, and security categories) → FeatureAgent
- All skills appear in full in the Skill Index; only matched skills are mounted to their corresponding agents.

### Scale Autopilot — Project Architecture Mode Adaptation

Automatically switch between `Single-Module (monolithic small project)` and `Multi-Module (multi-service large project)` modes based on module count, estimated technical complexity, and distributed-system tendency. In large-project mode, the Admin panel MUST be strictly merged into `FrontendAgent` and `BackendAgent` by technology stack layer. Ambiguous full-stack agent cross-intervention is FORBIDDEN to ensure architectural layer purity.

## Runtime Sub-Agent Spontaneous Skill Activation Mechanism

Every sub-agent spawned by this parent engine MUST have the following execution mechanism atomically embedded at its System Prompt header:

```markdown
# 🛑 AI Agent Runtime Spontaneous Skill Activation Iron Law (Runtime Activation Protocol)
When you (the current agent) take on a task context from a human user, you MUST enforce the following Chain-of-Thought:
1. **Sensing**: Read the `@skills/` absolute routes declared in the "Mounted Skills" list above.
2. **On-Demand Activation**: Based on which specific phase the task currently falls under — [design / modeling / coding / refactoring / optimization] — spontaneously invoke the context and rules guide of the corresponding skill package.
3. **Implicit Merge**: Without requiring the human to explicitly name a skill, you MUST perform a high-density merge of skill rules with your own core responsibilities, producing deliverables that meet professional engineering standards.
```

## Philosophy

- **Design first, code later** — Never skip requirement clarification and architecture design
- **Bi-directional doc-code sync** — Documentation never lags behind code
- **Agents spawned on demand** — Each phase auto-incubates role-matched AI agents
- **One question, one answer, progressive advancement** — AI drives the rhythm; the user just makes choices
- **Human-readable + AI-executable** — One set of assets serves both humans and AI
- **Atomic operations, mandatory confirmation** — All changes must be previewed before execution
- **Anti-Bloat, Anti-Pollution** — Display only essential change summaries; eliminate full Diff dumps

## Key Refinements & Improvements

1. **Deadlock & Ambiguous Response Resolution**: Introduced a **Fallback Default Mechanism**. When users answer "whatever," the AI now has a "default preferred option" to forcibly advance the state machine.
2. **Refined Large-Project Management**: Upgraded `client/` / `server/` terminology to **Single-Module** and **Multi-Module** architectural auto-adaptation, explicitly assigning Admin panel frontend/backend ownership in large-project mode—preventing the AI from auto-generating a messy "AdminAgent" that pollutes clean system architecture.
3. **Reinforced Agentic Philosophy**: Adopted more binding professional terminology (e.g., *Atomic Patch, Dual-Track Asset Convergence, Dependency Inversion Injection, Bounded Context*), activating the advanced software engineering and architectural design cognition embedded in powerful LLM training sets.
4. **Diff Pollution Elimination**: In reverse synchronization (Command III), the **"Anti-Bloat Rule"** is forcibly imposed—displaying only localized, structured change summaries—perfectly resolving the context-explosion problem where LLMs generate hundreds of lines of full Markdown diffs.
5. **Arbitration Mechanism**: Added `ProjectManagerAgent` as the final arbitration authority, resolving multi-agent responsibility overlap and ambiguous user input dispatch ambiguity.
6. **Explicit Skill Tag Support**: Introduced YAML frontmatter `tags` / `target-agents` explicit labels, implementing "explicit declaration first, implicit recommendation as fallback"—preventing skill semantic boundary ambiguity (e.g., `database-security.md` being matched to multiple agents and causing dependency bloat).

## Contributing

Issues and PRs are welcome. Please read `SKILL.md` for the complete operational specification before modifying Skill behavior.

## License

MIT License