# Autoproject

Autoproject is a Progressive Architecture Evolution & Multi-Agent Topology Incubator. Built upon the **"Documentation as Code (DaC)"** and **"Agentic Engineering"** philosophies, it guides you from zero through coherent conversation—clarifying business requirements, recommending technology stacks, and automatically generating and synchronizing human-readable project documentation and AI agent configurations across the entire project lifecycle.

> 🛑 **Document Language**: All project documents (`README.md`, `AGENTS.md`, `docs/**`, `agents/**`) are generated in **your language**—the language you communicate in. Chinese users get Chinese docs. English users get English docs.

> 🛑 **Runtime Heartbeat Anchor**: Every Agent output MUST start with a fixed-format heartbeat marker at Line 1 (`[Agent: <Name> | Stateful Context: ACTIVE | Lifecycle: <Phase>]`). Omission = Runtime Assertion Failure → immediate Manual Garbage Collection (context re-injection).

> 🛑 **Thinking Gate Guard**: Models with Extended Thinking capabilities MUST enforce a hard boundary between internal reasoning and console output — leaking future-phase content is strictly forbidden.

> 🛑 **Universal Fallback Default Protocol**: Ambiguous responses ("whatever," "up to you") trigger an automatic best-practice default selection with a `[C]` shortcut confirmation — no repetitive clarification loops.

> 🛑 **Product-Driven Ripple Protocol**: Every feature MUST evolve through a strict top-down chain: `PRD.md → user-stories.md → feature-spec.md → ui-design.md → Architecture/API → Code`. No downstream artifact may be generated before its upstream product document is finalized.

## Quickstart

Install Autoproject for your coding agent: [Claude Code](#claude-code), [Codex CLI](#codex-cli), [Codex App](#codex-app), [Gemini CLI](#gemini-cli), [OpenCode](#opencode), [Cursor](#cursor), [GitHub Copilot CLI](#github-copilot-cli).

> 中文用户请参阅 [README.zh-CN.md](README.zh-CN.md)

## How it works

From the moment you launch your coding agent, Autoproject does not jump straight into writing code. It steps back and guides you through 5 serial phases to crystallize your ideas:

0. **Pre-Scan Before Init (MANDATORY GATE)** — Before any inquiry, scan the workspace for existing code, docs, configs, and **product assets** (`docs/product/`). If found, switch to **Incremental Topology Adaptation Mode** — blind reset/overwrite of user assets is ABSOLUTELY FORBIDDEN.
1. **Domain Diagnosis & Technology Stack Selection** — Extract core pain points (concurrency, data consistency, real-time demands). Dynamically output 3 differentiated, production-oriented technology stack topology combinations, articulating the architectural trade-offs of each.
2. **System Architecture Topology & Data Modeling** — Determine data persistence strategy (SQL vs NoSQL), multi-tier caching topology, and network contract patterns. Produce architecture documents and database Schema.
3. **Bounded Context Delineation & API Contract Declaration** — Abstract the business into 2–3 core Bounded Contexts, defining transition logic and API contracts for each. **Authoritative generation point** for `feature-spec.md` and `ui-design.md`, completing the full traceability chain from user stories to API contracts.
4. **Engineering Standards & GitOps Closed Loop** — Configure local native development topology (Native Startup First) and multi-environment isolation (Dev / Staging / Prod). Plan deployment and CI/CD pipelines.
5. **Rolling Milestone Planning** — Output a complete multi-phase development plan in a single pass, clearly defining each Milestone's [Core Objective], [Entry/Exit Criteria (UAT Criteria)], [Responsible Agent], [Mounted Skills], and **which product artifacts it implements**.

After each phase, Autoproject automatically produces the corresponding documents and agent configurations. You just answer questions—the docs and AI team are ready in sync.

**Fallback Mechanism** *(superseded by Universal Fallback Default Protocol — see above)*: All ambiguous-response handling follows the global protocol. The AI automatically selects the best-practice default option and appends a `[C]` shortcut confirmation token — no infinite looping, no repetitive clarification.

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

| Phase | Topic | Automated Deliverables | MANDATORY Constraints |
| :--- | :--- | :--- | :--- |
| Phase 0 | Pre-Scan: detect existing code/docs/configs/product assets | — | **🔴 Incremental Adaptation Mode**: If existing assets found, MUST integrate with them; blind overwrite is FORBIDDEN |
| Phase 1 | Business pain points, tech stack selection | `AGENTS.md` (with PM role & basic skill index), `docs/README.md` (document index skeleton), `agents/ProjectManagerAgent.md` (lifecycle controller); greenfield: initial `docs/product/PRD.md` + `docs/product/user-stories.md` | |
| Phase 2 | Data storage, caching, topology | `docs/architecture/overview.md` (network topology, Nginx reverse proxy, container isolation), `docs/architecture/tech-stack.md`, `docs/database/SCHEMA.md` (DDL, indexes, cache eviction), `agents/ArchitectAgent.md` (dynamic skill assembly) | **🔴 Risk Control Layer**: Explicitly define idempotency verification, token bucket rate limiting, and database-level constraints in deliverables |
| Phase 3 | Core modules, API contracts | `docs/product/feature-spec.md` (I/O boundaries, state machines, edge cases — traced from user-stories), `docs/product/ui-design.md` (design tokens, responsive layout, component full-state table — traced from feature-spec), `docs/features/[module].md`, `docs/api/[module]-api.md`, `agents/FeatureAgent.md` (small) or `agents/FrontendAgent.md`+`agents/BackendAgent.md` (large) | **🔴 Product Asset Generation Gate**: feature-spec and ui-design MUST trace to confirmed user stories; **🔴 Risk Control Layer**: All APIs MUST declare idempotency verification, global sensitive word async filter stream, and token bucket rate limiting |
| Phase 4 | Packaging, environments, CI/CD | `docs/getting-started/setup.md` (native startup baseline), `docs/deployment/local.md` & `production.md`, `docs/deployment/ci-cd.md`, `agents/DeployAgent.md` (hot skill mounting) | **🔴 Quality Gates**: CI/CD pipelines MUST include static code analysis (SonarQube), dependency vulnerability scanning (Dependency-Check), and red-team testing. DeployAgent MUST REFUSE to build containers if red-team tests fail. |
| Phase 5 | Align business understanding, lock milestones, produce development plan | `docs/plans/YYYY-MM-DD-development-plan.md` (each milestone includes [Core Objective], [Entry/Exit Criteria], [Responsible Agent], [Mounted Skills], **and product artifacts implemented**) | **🔴 Quality Gates**: Every milestone's exit criteria MUST explicitly include passing static analysis, vulnerability checks, and 100% red-team test pass rate |

### 3. `/autoproject-change [Change Description]` Declarative Change & Topology Dynamic Reshaping

**🛑 Zero-File-Touch Before Consent: FORBIDDEN to modify ANY workspace assets before obtaining explicit user authorization!**

When requirements change:
- **Product Ripple Assessment**: Before any other analysis, the AI determines which layer of the Product-Driven Ripple Protocol the change originates from. If upstream product documents are affected, their diffs are presented FIRST in priority order: `PRD.md` → `user-stories.md` → `feature-spec.md` → `ui-design.md`.
- **Impact Analysis View**: The AI first generates a highly structured impact analysis dashboard with substance-level detail—NOT just metadata:
  - **File Mutation Map**: paths to be modified/created/deleted. Product documents (`docs/product/`) appear at the TOP if affected.
  - **Per-File Content Patch Preview (MANDATORY)**: for EVERY file in the File Mutation Map, the AI MUST show a localized content-level Diff preview—the actual sections, paragraphs, tables, or code blocks being added, modified, or removed. This is NOT optional. The user cannot meaningfully approve a change without seeing what concrete content will change inside each file. For product documents, the diff MUST include specific story IDs affected, acceptance criteria changes, I/O boundary modifications, or design token updates.
  - **Agent Dynamic Patch**: responsibility micro-adjustments and new skill mounting plans, including specific role descriptions or skill mounting lists being updated
  - **Side Effects**: potentially broken backward compatibility or technology stack drift
- **Ripple Propagation Checklist**: For each affected product document, enumerate all downstream artifacts requiring updates. Execution order: upstream product documents MUST be modified and confirmed BEFORE any downstream artifact is touched.
- **🛑 STOP IMMEDIATELY! WAIT FOR USER CONFIRMATION!**: After presenting the impact analysis with per-file content patches and ripple checklist, the AI MUST stop all operations and wait for explicit "confirm execution" from the user.
- Only after explicit user confirmation may atomic asset overwrites be dispatched, in strict top-down order: product docs first → architecture/API docs → code.

### 4. `/autoproject-update [Module Name]` Reverse Contract Synchronization & Document Audit

**🛑 Anti-Bloat & Anti-Diff Rule: FORBIDDEN to dump verbose full-code Diffs directly in the console!**

After a sub-agent completes coding:
- **Change Semantic Summary**: Architecture-oriented change sets—contract deviations (e.g., API `/api/v1/user` added `status` field), physical model deviations (e.g., `SCHEMA.md` needs index `idx_user_status`)
- **🔴 FEATURE-SPEC BOUNDARY AUDIT (MANDATORY)**: Before any document synchronization, the AI performs a **Feature-Spec Conformance Check**:
  - Reads `docs/product/feature-spec.md` and extracts all defined I/O boundaries, state machines, edge cases, and error handling rules for the affected module
  - Compares actual code implementation against `feature-spec.md` definitions
  - If code implements behavior NOT defined in `feature-spec.md` → **CRITICAL: Unauthorized Feature Deviation** flagged; AI REFUSES to sync the unauthorized behavior into design documents — user must either update `feature-spec.md` via `/autoproject-change` or remove the unauthorized code
  - If code omits behavior that IS defined in `feature-spec.md` → **CRITICAL: Incomplete Implementation** flagged
- **Precise Localized Patch Preview**: Display ONLY the localized Markdown Diff of affected sections. Product document diffs shown FIRST if affected.
- **🛑 STOP IMMEDIATELY! WAIT FOR USER CONFIRMATION!**: After presenting the summary, feature-spec audit, and Patch preview, the AI MUST stop all operations and wait for explicit user confirmation.
- **🔴 MANDATORY Context Slimming Protocol: BEFORE any document changes:
  1. **Deprecated Content Cleanup**: Identify and remove deprecated APIs, stale configs, outdated requirements
  2. **History Compression**: Compress existing history/discussions into single-line `Context-Archived` tags and place at document END
- Precisely rewrite design documents upon confirmation. Full-document overwrites causing LLM hallucination-induced pollution are STRICTLY FORBIDDEN.
- **Mandatory immutable audit stamp** appended to affected documents:
  > 🔄 **[Agent Synchronization Audit]**: Automated contract synchronization executed by `[AgentName]` at `YYYY-MM-DD` due to code refactoring in module `[ModuleName]`.

## What's Inside

### Dual-Track Asset Convergence Specification

| Asset | Role | Content |
| :--- | :--- | :--- |
| `README.md` + `docs/` | Human-Centric Assets | Root routing hub & navigational anchor, mapping all product designs, domain models, API contracts, coding standards, and deployment topologies via the Topology Tree |
| `AGENTS.md` + `agents/` | Agent-Centric Assets | Supreme constitution & runtime context hub, dynamically registering metadata, responsibility boundaries, Bounded Context, and skill dependencies for all derived agents |

**🔴 Context Slimming Protocol (MANDATORY)**: ALL `/autoproject-update` executions MUST perform:
1. **Deprecated Interface Cleanup**: Automatically remove deprecated APIs, stale agent configs, outdated requirements (NOT just commented out)
2. **Historical Discussion Compression**: Compress all history/discussions into single-line `Context-Archived` tags placed at document END

**docs/ Layered Architecture**:
```text
docs/
├── product/             # Product design definitions — upstream source of truth for all downstream artifacts
│   ├── PRD.md           # Core vision, KPI/SLA metrics, business constraints, Out-of-Scope boundaries
│   ├── user-stories.md  # Unique story IDs (US-NNN), BDD (Given-When-Then) acceptance criteria
│   ├── feature-spec.md  # I/O boundary matrix, state machines, edge cases, error handling topology
│   └── ui-design.md     # Design tokens, responsive layout, component full-state table
├── architecture/       # System architecture, topology design, technology trade-off analysis
├── database/           # Logical/physical data models, caching strategies, index optimization
├── api/                # OpenAPI Specification / RPC contract interfaces
├── features/           # Business domain models & state machine transition diagrams
├── plans/              # Rolling milestone execution plans
├── deployment/         # CI/CD pipelines & multi-environment container orchestration scripts
└── getting-started/    # Local dev environment setup, debugging guides
```

**`app/` — Unified Application Code Root**: ALL project source code MUST reside under `app/`. For Single-Module small projects, code lives directly in `app/`. For Multi-Module large projects, code is split as `app/client/`, `app/server/`, `app/admin/`. Raw `src/`, `client/`, `server/` directories at the project root are FORBIDDEN.

### Product-Driven Ripple Protocol

The **third supreme global law** governing the top-down evolution of every feature:

```
PRD.md → user-stories.md → feature-spec.md → ui-design.md → Architecture/API → Code
```

| Layer | Authoritative Document | Gate Condition | Downstream Dependency |
| :--- | :--- | :--- | :--- |
| **L0 — Strategic Vision** | `docs/product/PRD.md` | Core vision, KPIs, constraints, Out-of-Scope confirmed | user-stories.md |
| **L1 — Requirements Atomization** | `docs/product/user-stories.md` | All P0/P1 stories have BDD acceptance criteria and PRD traceability | feature-spec.md |
| **L2 — Functional Translation** | `docs/product/feature-spec.md` | I/O matrix, state machines, edge cases, error topology complete | ui-design.md |
| **L3 — Presentation Contract** | `docs/product/ui-design.md` | Design tokens, responsive layout, component full-state table defined | Architecture/API |
| **L4 — Technical Design** | `docs/architecture/*`, `docs/api/*`, `docs/database/*` | Architecture topology, API contracts, schema DDL finalized | Code (app/) |
| **L5 — Implementation** | `app/**` | Code implements L4 contracts, passes all quality gates | — |

Enforcement: strict top-down gate, no premature implementation, mandatory Ripple Impact Report, cross-reference integrity, and Out-of-Scope rejection.

### Agent Topology Matrix

| Agent | Core Governance Domain | Mounted Skills | Core Deliverables | Strict Permission Boundaries (MANDATORY for Multi-Module) |
| :--- | :--- | :--- | :--- | :--- |
| **ProjectManagerAgent** | Global lifecycle orchestration: business decomposition, dynamic milestone planning, sub-agent dispatch, dual-track asset convergence audit | `autoproject` | `AGENTS.md`, `README.md`, `docs/plans/` | **🔴 ONLY PM Agent Can Trigger Cross-Layer Changes**: ALL cross-layer modifications MUST go through PM Agent, which MUST output an Impact Dashboard BEFORE any changes |
| **ArchitectAgent** | System architecture topology: technology stack baseline, data modeling (Schema), decoupled interface contract design (does NOT produce business logic code) | `autoproject`, [architecture/modeling/security skills] | `docs/architecture/`, `docs/database/`, `docs/api/` | **🔴 NO CODE MODIFICATIONS**: Must NOT touch any implementation code under `app/`; only design documents |
| **ProductAgent** | Product design governance: PRD authoring, user story elicitation, feature specification translation, UI/UX contract definition; enforces Product-Driven Ripple Protocol | `autoproject`, [product/ux/design skills] | `docs/product/` (PRD, user-stories, feature-spec, ui-design) | **🔴 PRODUCT DOCS ONLY**: Must NOT modify any code, architecture docs, or API contracts — only the four product documents |
| **FeatureAgent** | Monolithic business implementation: end-to-end full-stack code logic (enabled ONLY in Single-Module small-project mode) | `autoproject`, [microservice/full-stack skills] | `app/` (unified code root) | **🔴 Single-Module ONLY**: Auto-disabled in Multi-Module mode |
| **FrontendAgent** | Client presentation layer: UI/UX interactions, state management, modern frontend engineering, admin panel frontend (Multi-Module large-project mode) | `autoproject`, [frontend/interaction/UI skills] | `app/client/`, `app/web/`, `app/admin/frontend/` | **🔴 STRICTLY FRONTEND-ONLY**: Must NOT modify any backend code, database schema, or NGINX/docker configs. MUST escalate to PM Agent for cross-layer changes |
| **BackendAgent** | Server-side domain layer: high-concurrency business logic, persistence, distributed caching, multi-tenant authorization (Multi-Module large-project mode) | `autoproject`, [backend/security/risk-control skills] | `app/server/`, `app/core/`, `app/admin/backend/` | **🔴 STRICTLY BACKEND-ONLY**: Must NOT touch any frontend UI code, CSS/HTML/JS, or presentation-layer logic. MUST escalate to PM Agent for cross-layer changes |
| **DeployAgent** | Infrastructure (Infra): multi-stage containerization (Docker), multi-container full-stack orchestration, CI/CD GitOps pipelines, automated operations scripts | `autoproject`, [DevOps/containerization skills] | `Dockerfile`, `docker-compose.yml`, `.github/workflows/`, `nginx.conf` | **🔴 STRICTLY INFRA-ONLY**: Must NOT modify any application code under `app/`; only infrastructure & deployment configs. MUST escalate to PM Agent for cross-layer changes |

### Dynamic Dispatch & Arbitration Routing Rules

1. **Domain Requirement Routing**:
   - Product vision / requirements / UX contract changes → Lock and awaken `ProductAgent`
   - Architecture/modeling/contract changes → Lock and awaken `ArchitectAgent`
   - Frontend presentation/interaction/UI changes → Route to `FrontendAgent` (large) or `FeatureAgent` (small)
   - Server-side logic/persistence/API implementation → Route to `BackendAgent` (large) or `FeatureAgent` (small)
   - Containerization/infrastructure/pipeline → Route to `DeployAgent`
2. **🔴 MANDATORY — Cross-Layer Change Escalation**: ANY requirement spanning multiple architecture layers MUST first escalate exclusively to `ProjectManagerAgent`. PM Agent MUST output an Impact Dashboard BEFORE any implementation.
3. **🔴 MANDATORY — Product-Driven Ripple Protocol**: ANY new feature or functional change MUST follow the strict top-down evolution path: `PRD.md → user-stories.md → feature-spec.md → ui-design.md → Architecture/API → Code`.
4. **Conflict Arbitration**: When multiple agent responsibilities overlap, automatically trigger `ProjectManagerAgent` arbitration. Blind execution is FORBIDDEN.

### Skill-to-Agent Auto-Matching Rules

Classify and match skills by keyword analysis of `name` and `description` (with `tags` / `target-agents` explicit declarations taking priority):

- Product skills (keywords: `product`, `prd`, `user-story`, `ux`, `design`, `figma`) → ProductAgent
- Architectural skills (keywords: `architect`, `schema`, `database`, `design`) → ArchitectAgent
- Frontend skills (keywords: `frontend`, `ui`, `ux`, `vue`, `react`, `web`, `tailwind`) → FrontendAgent
- Backend skills (keywords: `backend`, `server`, `api`, `database`) → BackendAgent
- Security skills (keywords: `security`, `vuln`, `audit`, `sec`) → BackendAgent
- Deployment skills (keywords: `deploy`, `devops`, `docker`, `k8s`, `ci/cd`) → DeployAgent
- Full-stack skills (spanning frontend, backend, and security categories) → FeatureAgent
- All skills appear in full in the Skill Index; only matched skills are mounted to their corresponding agents.

### Scale Autopilot — Project Architecture Mode Adaptation

Automatically switch between `Single-Module (monolithic small project)` and `Multi-Module (multi-service large project)` modes based on module count, estimated technical complexity, and distributed-system tendency. In large-project mode:
1. The Admin panel MUST be strictly merged into `FrontendAgent` and `BackendAgent` by technology stack layer.
2. **🔴 STRICT LAYER ISOLATION (NON-NEGOTIABLE)**:
   - FrontendAgent MUST NOT touch any backend code or NGINX/docker configs
   - BackendAgent MUST NOT touch any frontend UI code
   - ALL cross-layer changes MUST go through ProjectManagerAgent, which MUST output an Impact Dashboard BEFORE any changes
3. Ambiguous full-stack agent cross-intervention is FORBIDDEN to ensure architectural layer purity.

## Runtime Sub-Agent Spontaneous Skill Activation Mechanism

Every sub-agent spawned by this parent engine MUST have the following execution mechanism atomically embedded at its System Prompt header:

```markdown
# 🛑 AI Agent Runtime Spontaneous Skill Activation Iron Law (Runtime Activation Protocol)
When you (the current agent) take on a task context from a human user, you MUST enforce the following Chain-of-Thought:
0. **Runtime Heartbeat Anchor (MANDATORY — Line 1 of EVERY output)**: Before ANY content, output the fixed-format heartbeat marker. This is a SUPREME PRIORITY INSTRUCTION. Omission constitutes a Runtime Assertion Failure — see global rules.
1. **Sensing**: Read the `@skills/` absolute routes declared in the "Mounted Skills" list above.
2. **On-Demand Activation**: Based on which specific phase the task currently falls under — [design / modeling / coding / refactoring / optimization] — spontaneously invoke the context and rules guide of the corresponding skill package.
3. **Implicit Merge**: Without requiring the human to explicitly name a skill, you MUST perform a high-density merge of skill rules with your own core responsibilities, producing deliverables that meet professional engineering standards.
4. **Product Ripple Awareness**: If your task involves modifying any feature, you MUST first check whether the relevant `docs/product/` upstream documents are up-to-date. If stale or missing, escalate to PM Agent to trigger Product-Driven Ripple Protocol update before proceeding.
```

## Philosophy

- **Design first, code later** — Never skip requirement clarification and architecture design
- **Product-driven, ripple-gated** — Every feature originates in product definition and propagates downward through strict dependency gates
- **Bi-directional doc-code sync** — Documentation never lags behind code
- **Agents spawned on demand** — Each phase auto-incubates role-matched AI agents
- **One question, one answer, progressive advancement** — AI drives the rhythm; the user just makes choices
- **Human-readable + AI-executable** — One set of assets serves both humans and AI
- **Atomic operations, mandatory confirmation** — All changes must be previewed before execution
- **Anti-Bloat, Anti-Pollution** — Display only essential change summaries; eliminate full Diff dumps
- **Lean, not Negligent** — Write minimal code, but never trim security, idempotency, or data integrity

## Key Refinements & Improvements

1. **Product-Driven Ripple Protocol (产品驱动波纹协议)**: Introduced a **mandatory top-down feature evolution chain** (`PRD → user-stories → feature-spec → ui-design → Architecture/API → Code`) as the third supreme global law. Any feature or change must originate in the product definition layer and propagate downward through explicit dependency gates. Enforces cross-reference integrity, Out-of-Scope rejection, and mandatory Ripple Impact Reports.
2. **Product Asset Structural Contract**: Introduced **formal structural definitions** for four product documents (`PRD.md`, `user-stories.md`, `feature-spec.md`, `ui-design.md`) under `docs/product/`, each with non-negotiable content requirements (KPIs, BDD acceptance criteria, I/O boundary matrices, design tokens). These documents serve as the upstream source of truth for all downstream technical artifacts.
3. **Feature-Spec Boundary Audit (逆向审计同步升级)**: Enhanced `/autoproject-update` with a **mandatory Feature-Spec Conformance Check** that compares actual code implementation against `feature-spec.md` definitions, flagging unauthorized feature deviations and incomplete implementations as CRITICAL audit findings — preventing technical teams from unilaterally adding undocumented functionality.
4. **ProductAgent Role**: Added `ProductAgent` to the Agent Topology Matrix with exclusive ownership of `docs/product/` — PRD authoring, user story elicitation, feature spec translation, UI/UX contract definition. Product-only permission boundary; cross-layer changes must escalate to PM Agent.
5. **Deadlock & Ambiguous Response Resolution**: Introduced a **Universal Fallback Default Protocol**. When users answer "whatever" or "up to you," the AI automatically selects the best-practice default option with a `[C]` shortcut confirmation — forcibly advancing the state machine across ALL phases.
6. **Thinking Gate Guard**: Added hard output boundary for Extended Thinking models — internal reasoning MUST NOT leak future-phase content into console output, preventing hallucination escape during deep reasoning.
7. **Runtime Heartbeat Anchor (Context Drift Detection)**: Added mandatory low-token-cost heartbeat marker at Line 1 of every Agent output — a Runtime Assertion that detects "Lost in the Middle" and "Context Drift" in long-context interactions. Omission triggers immediate Manual Garbage Collection.
8. **Lean Senior Dev Code-Bloat Weapon (The Rungs Ladder)**: Added 5-rung cascading truncation constraint for ALL code-generating sub-agents — forces YAGNI → Stdlib → Platform → Existing Deps → Micro-Implementation before writing any application code. Includes mandatory Upgrade Path Tracking annotations (`// ponytail: ...`). Red-line exemption for security, idempotency, rate limiting, data consistency, and transaction rollback.
9. **Refined Large-Project Management**: Upgraded `client/` / `server/` terminology to **Single-Module** and **Multi-Module** architectural auto-adaptation, explicitly assigning Admin panel frontend/backend ownership in large-project mode.
10. **Pre-Scan Before Init**: Added mandatory workspace pre-scan gate — detects existing code/docs/configs before initialization and switches to Incremental Topology Adaptation Mode.
11. **Reinforced Agentic Philosophy**: Adopted more binding professional terminology (e.g., *Atomic Patch, Dual-Track Asset Convergence, Dependency Inversion Injection, Bounded Context*).
12. **Diff Pollution Elimination**: In reverse synchronization (Command III), the **"Anti-Bloat Rule"** is forcibly imposed — displaying only localized, structured change summaries.
13. **Arbitration Mechanism**: Added `ProjectManagerAgent` as the final arbitration authority.
14. **Explicit Skill Tag Support**: Introduced YAML frontmatter `tags` / `target-agents` explicit labels.
15. **Risk Control Layer**: Added **MANDATORY** security & reliability constraints: idempotency verification, global sensitive word async filter stream, and token bucket rate limiting.
16. **Quality Gates**: Implemented **MANDATORY** CI/CD quality checks: static code analysis (SonarQube), dependency vulnerability scanning (Dependency-Check), and red-team testing.
17. **Context Slimming Protocol**: Added **MANDATORY** context cleanup during `/autoproject-update`.
18. **Strict Agent Permission Boundaries**: Tightened layer isolation in Multi-Module mode.

## Contributing

Issues and PRs are welcome. Please read `SKILL.md` for the complete operational specification before modifying Skill behavior.

## License

MIT License
