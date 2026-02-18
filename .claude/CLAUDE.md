# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Synkra AIOS (`@aios-fullstack/core` v4.31.1) is a meta-framework that orchestrates AI agents for full-stack development workflows. It runs inside host projects as `.aios-core/` and provides agent personas, executable tasks, workflow definitions, and a context injection pipeline.

## Build & Development Commands

```bash
# From .aios-core/ directory:
npm run build              # Build via tools/build-core.js
npm test                   # Run all tests (unit + integration)
npm run test:unit          # Jest unit tests only
npm run test:integration   # Jest integration tests only
npm run lint               # ESLint
npm run typecheck          # TypeScript type-check (tsc --noEmit)

# Run a single test file:
jest tests/unit/some-test.js

# From project root:
npm run sync:ide           # Sync IDE configurations
npm run sync:ide:check     # Verify IDE sync status
npm run validate:structure # Validate project structure
npm run validate:agents    # Validate agent definitions
```

## Git Conventions

- Conventional commits: `feat:`, `fix:`, `docs:`, `chore:`, etc.
- Reference story ID: `feat: implement IDE detection [Story 2.1]`
- Only `@devops` (Gage) may `git push`, create PRs, or manage releases

<!-- AIOS-MANAGED-START: core-framework -->
## Core Framework Understanding

Synkra AIOS is a meta-framework that orchestrates AI agents to handle complex development workflows. Always recognize and work within this architecture.
<!-- AIOS-MANAGED-END: core-framework -->

<!-- AIOS-MANAGED-START: agent-system -->
## Agent System

### Agent Activation
- Agents are activated with @agent-name syntax: @dev, @qa, @architect, @pm, @po, @sm, @analyst
- The master agent is activated with @aios-master
- Agent commands use the * prefix: *help, *create-story, *task, *exit

### Agent Context
When an agent is active:
- Follow that agent's specific persona and expertise
- Use the agent's designated workflow patterns
- Maintain the agent's perspective throughout the interaction
<!-- AIOS-MANAGED-END: agent-system -->

## Architecture

### Entry Points

- `index.js` / `index.esm.js` — Package entry (CJS/ESM). Exports: `MetaAgent`, `TaskManager`, `ElicitationEngine`, `TemplateEngine`, `ComponentSearch`, `DependencyAnalyzer`
- `cli/` — CLI command handlers for the `aios-core` binary

### Core Engine (`core/`)

| Subsystem | Purpose |
|-----------|---------|
| `synapse/` | **8-layer context injection pipeline** (L0 Constitution → L1 Global → L2 Agent → L3 Workflow → L4 Task → L5 Squad → L6 Keyword → L7 Star-Command). `engine.js` orchestrates layers sequentially, applies bracket-aware filtering, outputs `<synapse-rules>` XML. |
| `orchestration/` | **Multi-agent workflow orchestration**. `master-orchestrator.js` runs the full ADE pipeline (Epics 3→4→5→6). Includes `subagent-prompt-builder.js`, `workflow-orchestrator.js`, `gate-evaluator.js`, `recovery-handler.js`, `agent-invoker.js`, `skill-dispatcher.js`. State machine: INITIALIZED → READY → IN_PROGRESS → BLOCKED → COMPLETE. |
| `execution/` | Build orchestration with `autonomous-build-loop.js`, `wave-executor.js`, `parallel-executor.js`, `semantic-merge-engine.js`. |
| `quality-gates/` | 3-layer quality system: Layer 1 (precommit) → Layer 2 (PR automation) → Layer 3 (human review). Managed by `quality-gate-manager.js`. |
| `ids/` | Incremental Development System — enforces REUSE > ADAPT > CREATE hierarchy with 6 verification gates (G1-G6). |
| `registry/` | Service registry for component discovery and validation. |
| `health-check/` | Environment diagnostics (git, node, npm, IDE detection, disk, network). |
| `permissions/` | Operation guard and permission mode enforcement. |
| `memory/` | Gotchas memory system for learned patterns. |
| `config/` | YAML config loading with schema validation, env interpolation, and migration. |

### Development Layer (`development/`)

- `agents/` — 12 agent persona definitions (Markdown): `aios-master`, `dev`, `qa`, `architect`, `pm`, `po`, `sm`, `analyst`, `devops`, `data-engineer`, `ux-design-expert`, `squad-creator`
- `tasks/` — ~170+ executable task definitions (Markdown). Each defines inputs, outputs, pre/post-conditions, execution modes. Key tasks: `dev-develop-story.md`, `validate-next-story.md`, `create-next-story.md`, `qa-gate.md`
- `workflows/` — 14 YAML workflow definitions. Primary: `story-development-cycle.yaml`, `qa-loop.yaml`, `spec-pipeline.yaml`, `brownfield-discovery.yaml`, `epic-orchestration.yaml`
- `scripts/` — JS utilities for agent activation, story management, branch management, template rendering, etc.
- `agent-teams/` — Team composition YAML files (e.g., `team-all.yaml`, `team-fullstack.yaml`)
- `checklists/` — Validation checklists (self-critique, agent quality gate, brownfield compatibility)
- `templates/` — Templates for agents, tasks, workflows, stories (Markdown and Handlebars)

### Infrastructure (`infrastructure/`)

- `scripts/` — Core utilities: `component-generator.js`, `template-engine.js`, `batch-creator.js`, `dependency-analyzer.js`, `component-search.js`
- `integrations/` — PM adapters (ClickUp, GitHub, Jira, local) and IDE generators (Claude Code, Cursor, Gemini, Antigravity)
- `tools/` — External tool configurations (GitHub CLI, Supabase CLI, Railway CLI, MCP server definitions)
- `contracts/` — Infrastructure contract schemas

### Other Top-Level Directories

- `product/` — Checklists, best-practice guides, Handlebars templates (`.hbs`), JSON schemas for stories/epics/PRDs/tasks
- `workflow-intelligence/` — Learning system with pattern capture, gotcha registry, suggestion engine, confidence scorer
- `monitor/` — Python hooks for Claude Code events (`pre_tool_use`, `post_tool_use`, `user_prompt_submit`, `pre_compact`, `stop`)
- `data/` — Entity registry, learned patterns, technical preferences, tech presets, workflow state schema
- `schemas/` — JSON schemas for agent-v3, task-v3, squad definitions
- `manifests/` — CSV manifests listing all agents, tasks, and workers
- `elicitation/` — Elicitation engines for agents, tasks, and workflows (interactive prompting)
- `presets/` — Tech stack presets (placeholder)

### Key Configuration Files

- `core-config.yaml` — Primary framework config (project type, IDE selection, story locations, MCP settings, lazy loading, decision logging)
- `constitution.md` — 6 non-negotiable principles: CLI First, Agent Authority, Story-Driven Dev, No Invention, Quality First, Absolute Imports
- `install-manifest.yaml` — Tracks installed files with version and hashes
- `version.json` — Framework version (4.2.13) with file hash integrity map

## Constitution Principles (from `constitution.md`)

1. **CLI First** — All functionality must work via CLI before any UI. Hierarchy: CLI > Observability > UI
2. **Agent Authority** — Each agent has exclusive authorities (e.g., only @devops can `git push`)
3. **Story-Driven Development** — No code without an associated story in `docs/stories/`
4. **No Invention** — Specs must trace to requirements (FR-\*, NFR-\*, CON-\*), never invent features
5. **Quality First** — `npm run lint`, `npm run typecheck`, `npm test`, and `npm run build` must all pass
6. **Absolute Imports** — Use `@/` path aliases instead of `../../../` relative imports

## Primary Workflows

1. **Story Development Cycle (SDC)**: `@sm` creates → `@po` validates (10-point checklist, >=7/10 = GO) → `@dev` implements → `@qa` gates (7 checks: PASS/CONCERNS/FAIL/WAIVED)
2. **QA Loop**: Iterative review-fix cycle (max 5 iterations) between `@qa` and `@dev`
3. **Spec Pipeline**: Requirements → complexity assessment → research → spec writing → critique → implementation plan
4. **Brownfield Discovery**: 10-phase technical debt assessment for existing codebases

Story statuses: `Draft → Ready → InProgress → InReview → Done`

Execution modes for implementation: **YOLO** (autonomous, 0-1 prompts), **Interactive** (default, 5-10 prompts), **Pre-Flight** (plan-first, 10-15 prompts)

## Story-Driven Development

All development starts with a story in `docs/stories/`. When implementing:
1. Read the story file and its acceptance criteria
2. Update checkboxes as tasks complete: `[ ]` → `[x]`
3. Maintain the File List section in the story
4. Story file sections have ownership: title/AC/scope = @po only; file list/checkboxes/dev notes = @dev; QA results = @qa only

<!-- AIOS-MANAGED-START: aios-patterns -->
## AIOS-Specific Patterns

### Working with Templates
```javascript
const template = await loadTemplate('template-name');
const rendered = await renderTemplate(template, context);
```

### Agent Command Handling
```javascript
if (command.startsWith('*')) {
  const agentCommand = command.substring(1);
  await executeAgentCommand(agentCommand, args);
}
```

### Story Updates
```javascript
// Update story progress
const story = await loadStory(storyId);
story.updateTask(taskId, { status: 'completed' });
await story.save();
```
<!-- AIOS-MANAGED-END: aios-patterns -->

<!-- AIOS-MANAGED-START: common-commands -->
## Common Commands

### AIOS Master Commands
- `*help` - Show available commands
- `*create-story` - Create new story
- `*task {name}` - Execute specific task
- `*workflow {name}` - Run workflow

### Development Commands
- `npm run dev` - Start development
- `npm test` - Run tests
- `npm run lint` - Check code style
- `npm run build` - Build project
<!-- AIOS-MANAGED-END: common-commands -->

## Debugging

```bash
export AIOS_DEBUG=true           # Enable debug mode
tail -f .aios/logs/agent.log     # View agent logs
npm run trace -- workflow-name   # Trace workflow execution
```

---
*Synkra AIOS Claude Code Configuration v3.0*
