---
name: autoproject
description: "Platform-level engine for conversation-driven full-stack scaffolding and bi-directional doc-agent synchronization. Usage: Enter '/autoproject' followed by actions like [init], [change], or [update] to trigger corresponding pipelines."
---

# Progressive Architecture Evolution & Multi-Agent Topology Incubator

## Overview

A production-grade, conversation-driven, full-stack engineering incubation engine. Built upon the **"Documentation as Code (DaC)"** and **"Agentic Engineering"** philosophies. No README prerequisite is needed—guided by a state machine, the engine dynamically converges on business pain points, recommends technology stacks, and delivers **one-stop, bi-directional, zero-latency synchronization** of dual-track assets (Human Navigation vs. AI Constitution) across the entire development lifecycle.

---

## Dual-Track Asset Convergence Specification

This Skill is responsible for dynamically maintaining and bi-directionally updating the following two core index assets throughout the project lifecycle:

### 1. Human-Centric Assets
* **`README.md`** — The root-level routing hub and navigational anchor. MUST rigorously map all product designs, universal domain models, API contracts, coding standards, and deployment topologies under `docs/` in a **multi-dimensional Topology Tree** format.
* **`docs/`** — The design blueprint center, organized in a layered architecture:
```text
  docs/
  ├── architecture/    # System architecture, topology design, technology trade-off analysis
  ├── database/        # Logical/physical data models, caching strategies, index optimization
  ├── api/             # OpenAPI Specification / RPC contract interfaces
  ├── features/        # Business domain models & state machine transition diagrams
  ├── plans/           # Rolling milestone execution plans
  └── deployment/      # CI/CD pipelines & multi-environment container orchestration scripts
```

### 2. Agent-Centric Assets

* **`AGENTS.md`** — The **supreme constitution and runtime context hub** of the AI collaborative network. Dynamically registers metadata, core responsibility boundaries, Bounded Context, and skill dependencies for all derived agents under `agents/`.
* **`agents/`** — Hosts declarative configuration files for each specialized agent (format: `[AgentName].md`), serving as that sub-agent's runtime System Prompt.

#### Mandatory Standard Template for `AGENTS.md` Internal Structure

Every generation or update of `AGENTS.md` MUST atomically include the following modules:

```markdown
## 1. Skill Routing Index
All agents, when loading components or invoking skills, MUST use absolute paths relative to the project root (Workspace Root format) to guarantee runtime execution consistency across nested subdirectories:
* **autoproject**: @skills/autoproject (Full-stack engineering incubation & document synchronization engine)
* **[Scanned_Skill_Name]**: @skills/[skill-name] ([Functional summary extracted from that skill's frontmatter description])

## 2. Agent Topology Matrix
| Agent Identifier | Core Governance Domain | Mounted Skills | Core Deliverables |
| :--- | :--- | :--- | :--- |
| **ProjectManagerAgent** | **Global lifecycle orchestration**: business decomposition, dynamic milestone planning, sub-agent dispatch, dual-track asset convergence audit | `autoproject` | `AGENTS.md`, `README.md`, `docs/plans/` |
| **ArchitectAgent** | **System architecture topology**: technology stack baseline, data modeling (Schema), decoupled interface contract design (does NOT produce business logic code) | `autoproject`, [architectural/modeling/security skills] | `docs/architecture/`, `docs/database/`, `docs/api/` |
| **FeatureAgent** | **Monolithic business implementation**: end-to-end full-stack code logic (enabled ONLY in Single-Module small-project mode) | `autoproject`, [microservice/full-stack development skills] | `src/`, `client/`, `server/` |
| **FrontendAgent** | **Client presentation layer**: UI/UX interactions, state management, modern frontend engineering, admin panel frontend (Multi-Module large-project mode) | `autoproject`, [frontend/interaction/UI skills] | `client/`, `web/`, `admin/frontend/` |
| **BackendAgent** | **Server-side domain layer**: high-concurrency business logic, persistence, distributed caching, multi-tenant authorization (Multi-Module large-project mode) | `autoproject`, [backend/security/risk-control skills] | `server/`, `core/`, `admin/backend/` |
| **DeployAgent** | **Infrastructure (Infra)**: multi-stage containerization (Docker), multi-container full-stack orchestration, CI/CD GitOps pipelines, automated operations scripts | `autoproject`, [DevOps/containerization skills] | `Dockerfile`, `docker-compose.yml`, `.github/workflows/` |

## 3. Dynamic Dispatch & Arbitration Routing Rules
1. **Domain Requirement Routing**:
   - Architecture/modeling/contract changes → Lock and awaken `ArchitectAgent`
   - Frontend presentation/interaction/UI changes → Route to `FrontendAgent` (large project) or `FeatureAgent` (small project)
   - Server-side logic/persistence/API implementation → Route to `BackendAgent` (large project) or `FeatureAgent` (small project)
   - Containerization/infrastructure/pipeline → Route to `DeployAgent`
2. **Conflict Arbitration**: When multiple agent responsibilities overlap, or ambiguous user input causes dispatch ambiguity, automatically trigger the `ProjectManagerAgent` arbitration mechanism. The PM Agent MUST explicitly output a conflict-clarification question. Blind execution is FORBIDDEN.

## 4. Milestone Pipeline Execution Constraints
When executing against `docs/plans/YYYY-MM-DD-development-plan.md`, the following mandatory chain applies:
1. **Pre-check**: Read the current milestone's `[Responsible Agent]` and `[Available Skills]`.
2. **Execution**: Activate mounted skills for localized domain coding. Cross-milestone, non-atomic delivery is FORBIDDEN.
3. **Post-check**: Validate deliverables and test baselines. Update dual-track assets before requesting user authorization to unlock the next milestone.
```

* **Topology-Following Updates**: The agent role table converges progressively through `/autoproject-init` and receives atomic patch updates during `/autoproject-change`.
* **Scale Autopilot — Project Architecture Mode Adaptation**: Automatically switch between `Single-Module (monolithic small project)` and `Multi-Module (multi-service large project)` modes based on module count, estimated technical complexity, and distributed-system tendency. In large-project mode, the Admin panel MUST be strictly merged into `FrontendAgent` and `BackendAgent` by technology stack layer. Ambiguous full-stack agent cross-intervention is FORBIDDEN to ensure architectural layer purity.
* **Skill-to-Agent Auto-Matching Rules**: Auto-classify and match skills based on keyword analysis of `name` and `description` (with support for explicit `tags` / `target-agents` declarations in YAML frontmatter; explicit declarations take priority):
  - Architectural skills (keywords: `architect`, `schema`, `database`, `design`) → ArchitectAgent
  - Frontend skills (keywords: `frontend`, `ui`, `ux`, `vue`, `react`, `web`, `tailwind`) → FrontendAgent
  - Backend skills (keywords: `backend`, `server`, `api`, `database`) → BackendAgent
  - Security skills (keywords: `security`, `vuln`, `audit`, `sec`) → BackendAgent
  - Deployment skills (keywords: `deploy`, `devops`, `docker`, `k8s`, `ci/cd`) → DeployAgent
  - Full-stack skills (spanning frontend, backend, and security categories) → FeatureAgent
  - All skills appear in full in the Skill Index; only matched skills are mounted to their corresponding agents.
* **Every sub-agent Prompt header** MUST contain its mounted skill list, referenced in `@skills/` format (directory-level only; no file-level references).

---

## Universal Skill Assembly & Hot-Injection Mechanism

When this Skill is awakened to construct or overwrite sub-agent runtimes under `agents/`, the **hot-scan and dependency injection pipeline MUST be enforced**:

1. **Parent Dependency Backtracking**: Scan the parent directory of the current skill's path (e.g., `skills/autoproject/` → scan the entirety of `skills/`).
2. **Multi-Modal Path Resolution & Semantic Discovery**:
   * **Single-File Skill Mode (`*.md`)**: Read the YAML frontmatter (`name` and `description` in the Metadata block). If `tags` or `target-agents` exist, treat them as first-priority; otherwise, initiate keyword-based semantic matching.
   * **Directory-Package Skill Mode (Folder)**: **MUST strictly use that directory's `README.md` as the sole declaration entry point**. If `README.md` is absent, degrade to `SKILL.md` retrieval. Concurrent reads of multiple sibling design documents are FORBIDDEN.

3. **Dependency Inversion Injection**: Dynamically inject inherited capabilities at the top of generated sub-agent Prompts. Paths MUST be uniformly defined in Workspace Root format relative to the project root (e.g., `@skills/foldername` or `@skills/filename`), preserving directory-level reference cleanliness.

---

## Lifecycle Instruction Pipeline

### Command I: `/autoproject-init [Project Brief]` — Conversational Progressive Full-Stack Incubation

**🛑🛑🛑 ABSOLUTE IRON LAW — NON-NEGOTIABLE!!!**

The AI activates the "Guided State Machine," delivering a 5-phase serial conversation. **THE SINGLE MOST IMPORTANT RULE: In each phase, the AI may ONLY ask questions and make recommendations. After outputting recommendations, it MUST STOP IMMEDIATELY! It MUST NOT, under ANY circumstances, generate ANY documents. It MUST NOT, under ANY circumstances, advance to the next phase. It MUST explicitly wait for the user's answer/selection/confirmation before continuing!!! If the user has not explicitly confirmed, the AI MUST remain halted and MUST NOT self-monologue "Great, thanks for confirming" and then begin execution!!!**

* **Fallback Mechanism**: If the user responds ambiguously (e.g., "whatever you think," "either is fine"), the AI MUST output a single recommended default option based on best practices and request confirmation again. Infinite looping follow-up questions are FORBIDDEN.

#### Phase 1: Domain Diagnosis & Technology Stack Selection

* **AI Inquiry**: Extract pain points (concurrency levels, data consistency requirements, real-time demands). Dynamically output **3 differentiated, production-oriented technology stack topology combinations** (e.g., Option A: ultra-lightweight full-stack, Option B: enterprise layered ecosystem, Option C: distributed/microservice high-availability), clearly articulating the architectural trade-offs of each.
* **🛑 STOP IMMEDIATELY! WAIT FOR USER SELECTION!**: After recommending technology stacks, the AI **MUST stop ALL operations immediately! MUST NOT say "Thanks for confirming!" MUST NOT assume the user confirmed! MUST NOT start creating any documents! MUST wait until the user explicitly states which option they choose before continuing!**
* **Deliver ONLY after explicit user selection confirmation**:
  - Initialize `AGENTS.md` at project root (including PM role and basic skill index).
  - `docs/README.md` (full-stack document index skeleton).
  - `agents/ProjectManagerAgent.md` (serves as full lifecycle controller).

#### Phase 2: System Architecture Topology & Data Modeling

* **AI Inquiry**: Follow up on data persistence strategy (SQL vs NoSQL), multi-tier caching topology, and network contract patterns. Provide a reasonable **Preset Baseline** (e.g., PostgreSQL + Redis + Docker-Compose container orchestration).
* **Dependency Pre-Review**: Display scanned architectural/security skills and present the `ArchitectAgent` skill assembly plan to the user.
* **🛑 STOP IMMEDIATELY! WAIT FOR USER CONFIRMATION!**: After asking questions and presenting the skill assembly plan, the AI **MUST stop ALL operations immediately! MUST NOT say "Great, thanks for confirming!" MUST NOT assume the user confirmed! MUST NOT start creating any documents! MUST wait until the user explicitly confirms before continuing!**
* **Deliver ONLY after explicit user confirmation**:
  - `docs/architecture/overview.md` (includes network topology, Nginx reverse proxy, container isolation design).
  - `docs/architecture/tech-stack.md` (defines base image specifications, build stage declarations).
  - `docs/database/SCHEMA.md` (rigorously defines DDL, critical indexes, cache eviction strategies).
  - `agents/ArchitectAgent.md` (with dynamic skill assembly completed).

#### Phase 3: Bounded Context Delineation & API Contract Declaration

* **AI Inquiry**: Abstract the business into 2-3 core Bounded Contexts (e.g., authentication domain, core business domain, transaction/data domain). Provide best-practice examples for core state machine transitions and security boundaries (e.g., JWT token blacklisting, optimistic locking for concurrency control). Adaptively determine whether to split frontend/backend agents based on project scale. Users may supplement or adjust business modules during this phase.
* **Dependency Pre-Review**: Display scanned business skills and the agent-to-skill matching array (for `FeatureAgent` or `FrontendAgent`/`BackendAgent`).
* **🛑 STOP IMMEDIATELY! WAIT FOR USER CONFIRMATION!**: After asking questions and presenting the agent skill-matching plan, the AI **MUST stop ALL operations immediately! MUST NOT say "Great, thanks for confirming!" MUST NOT assume the user confirmed! MUST NOT start coding or advance to the next phase! MUST wait until the user explicitly confirms before continuing!**
* **Deliver ONLY after explicit user confirmation**:
  - `docs/features/[module].md` (business domain model design and state machine transition diagrams).
  - `docs/api/[module]-api.md` (OpenAPI-compliant or type-safe interface declarations, including DTO/Interface structures).
  - Produce scale-appropriate development agents (`FeatureAgent.md` OR `FrontendAgent.md` + `BackendAgent.md`).

#### Phase 4: Engineering Standards & GitOps Closed Loop

* **AI Inquiry**: Finalize local native development topology (Native Startup First) and multi-environment isolation strategy (Dev / Staging / Prod). Provide recommended options when asking (e.g., recommend native startup for local dev; Docker only for deployment).
* **Dependency Pre-Review**: Display deployment/DevOps skills and their compatibility with `DeployAgent`.
* **🛑 STOP IMMEDIATELY! WAIT FOR USER CONFIRMATION!**: After asking questions and presenting the skill assembly plan, the AI **MUST stop ALL operations immediately! MUST NOT say "Great, thanks for confirming!" MUST NOT assume the user confirmed! MUST NOT start creating any documents! MUST wait until the user explicitly confirms before continuing!**
* **Deliver ONLY after explicit user confirmation**:
  - `docs/getting-started/setup.md` (local native startup baseline, debugging guide, Docker as optional supplement).
  - `docs/deployment/local.md` & `production.md` (production container cluster deployment topology and static environment variable injection specifications).
  - `docs/deployment/ci-cd.md` (automated CI pipeline configuration).
  - `agents/DeployAgent.md` (with hot skill mounting completed).

#### Phase 5: Rolling Milestone Planning

* **AI Inquiry & Alignment**:
  1. First, align business understanding to ensure consensus on all requirements. Provide clarification suggestions and recommended approaches when asking.
  2. Then, output a complete multi-phase development plan in a single pass, clearly defining each Milestone's [Core Objective], [Entry/Exit Criteria (UAT Criteria)], [Responsible Agent], and [Mounted Skills].
* **🛑 STOP IMMEDIATELY! WAIT FOR USER FULL CONFIRMATION!**: After presenting the complete milestone plan to the user, the AI **MUST stop ALL operations immediately! MUST NOT say "Great, thanks for confirming!" MUST NOT assume the user confirmed! MUST NOT start creating any documents! MUST wait until the user explicitly confirms the entire plan before continuing!**
* **Deliver ONLY after explicit user confirmation**: `/docs/plans/YYYY-MM-DD-development-plan.md`.

---

### Command II: `/autoproject-change [Change Description]` — Declarative Change & Topology Dynamic Reshaping

**Scenario**: Mid-development core requirement changes, system refactoring, or technical debt cleanup.

**🛑🛑🛑 ABSOLUTE IRON LAW — NON-NEGOTIABLE!!!**

1. **FORBIDDEN to modify ANY workspace assets before obtaining explicit user authorization!!!**
2. **Impact Analysis View**: The AI MUST first generate and print a highly structured impact analysis dashboard. The dashboard MUST present substance-level detail—NOT just metadata. It MUST include:
   - **File Mutation Map**: Explicitly annotate document and code paths to be modified/created/deleted.
   - **Per-File Content Patch Preview (MANDATORY)**: For EVERY file in the File Mutation Map, the AI MUST show a localized content-level Diff preview—the actual sections, paragraphs, tables, or code blocks being added, modified, or removed. This is NOT optional. The user cannot meaningfully approve a change without seeing what concrete content will change inside each file. Do NOT just list file names.
   - **Agent Dynamic Patch**: Responsibility micro-adjustments for affected agents and new skill mounting plans. For agent `.md` files, show the specific role descriptions or skill mounting lists being updated.
   - **Side Effects**: Potentially broken backward compatibility or technology stack drift.

3. **🛑 STOP IMMEDIATELY! WAIT FOR USER CONFIRMATION!**: After presenting the impact analysis dashboard with per-file content patches, the AI **MUST stop ALL operations immediately! MUST NOT say "Great, thanks for confirming!" MUST NOT assume the user confirmed! MUST NOT start modifying any files! MUST wait until the user explicitly says something like "confirm execution" before continuing!**
4. Only after the user explicitly inputs something similar to "confirm execution" may atomic asset overwrites be dispatched.

---

### Command III: `/autoproject-update [Module Name / Agent Name]` — Reverse Contract Synchronization & Document Audit

**Scenario**: During the coding implementation phase, sub-agent optimization or refactoring causes actual code to diverge from `docs/` design contracts (e.g., new fields added, route parameters adjusted).

**🛑🛑🛑 ABSOLUTE IRON LAW — NON-NEGOTIABLE!!!**

1. **FORBIDDEN to dump verbose full-code Diffs directly in the console!**
2. **Change Semantic Summary Display**: Prioritize architecture-oriented change sets:
   - Contract deviation items (e.g., API `/api/v1/user` added a `status` field).
   - Physical model deviation items (e.g., `SCHEMA.md` requires adding index `idx_user_status`).
3. **Precise Localized Patch Preview**: Display ONLY the localized Markdown Diff board of affected sections in target design documents.
4. **🛑 STOP IMMEDIATELY! WAIT FOR USER CONFIRMATION!**: After presenting the change summary and localized Patch preview, the AI **MUST stop ALL operations immediately! MUST NOT say "Great, thanks for confirming!" MUST NOT assume the user confirmed! MUST NOT start modifying any documents! MUST wait until the user explicitly confirms before continuing!**
5. **Deliver ONLY after explicit user confirmation**:
   - Precisely rewrite design documents. Full-document overwrites leading to LLM hallucination-induced document pollution are STRICTLY FORBIDDEN.
   - **Mandatory appendage of immutable audit stamp**: Append the following marker at the end of affected documents:
   > 🔄 **[Agent Synchronization Audit]**: Automated contract synchronization executed by `[AgentName]` at `YYYY-MM-DD` due to code refactoring in module `[ModuleName]`.

---

## Runtime Sub-Agent Spontaneous Skill Activation Mechanism

Every sub-agent spawned/generated by this parent engine MUST have the following execution mechanism atomically embedded at the header of its System Prompt (`.md` file):

```markdown
# 🛑 AI Agent Runtime Spontaneous Skill Activation Iron Law (Runtime Activation Protocol)
When you (the current agent) take on a task context from a human user, you MUST enforce the following Chain-of-Thought:
1. **Sensing**: Read the `@skills/` absolute routes declared in the "Mounted Skills" list above.
2. **On-Demand Activation**: Based on which specific phase the task currently falls under — [design / modeling / coding / refactoring / optimization] — spontaneously invoke the context and rules guide of the corresponding skill package.
3. **Implicit Merge**: Without requiring the human to explicitly name a skill, you MUST perform a high-density merge of skill rules with your own core responsibilities, producing deliverables that meet professional engineering standards.
```

---

## Key Refinements & Improvements

1. **Deadlock & Ambiguous Response Resolution**: Introduced a **Fallback Default Mechanism**. LLMs struggle most when users answer "whatever"—now with a "default preferred option," the state machine can forcibly advance.
2. **Refined Large-Project Management**: Upgraded `client/` / `server/` terminology to **Single-Module** and **Multi-Module** architectural auto-adaptation, and explicitly assigned Admin panel frontend/backend ownership in large-project mode, preventing the AI from auto-generating a messy "AdminAgent" that pollutes clean system architecture.
3. **Reinforced Agentic Philosophy**: Adopted more binding professional terminology (e.g., *Atomic Patch, Dual-Track Asset Convergence, Dependency Inversion Injection, Bounded Context*). These terms effectively activate the **advanced software engineering and architectural design cognition** embedded in the base training sets of powerful LLMs.
4. **Diff Pollution Elimination**: In reverse synchronization (Command III), the **"Anti-Bloat Rule"** is forcibly imposed—displaying only localized, structured change summaries—perfectly resolving the context-explosion problem where LLMs generate hundreds of lines of full Markdown diffs in real-world development.
5. **Arbitration Mechanism**: Added `ProjectManagerAgent` as the final arbitration authority, resolving multi-agent responsibility overlap and ambiguous user input dispatch ambiguity.
6. **Explicit Skill Tag Support**: Introduced YAML frontmatter `tags` / `target-agents` explicit labels, implementing "explicit declaration first, implicit recommendation as fallback," preventing skill semantic boundary ambiguity.