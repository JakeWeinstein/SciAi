# Architecture Research

**Domain:** Claude Code extension framework for scientific research workflows
**Researched:** 2026-03-14
**Confidence:** HIGH

## Standard Architecture

### System Overview

```
+---------------------------------------------------------------+
|                    User Interface Layer                         |
|  /sci:* slash commands (skills) -- entry points for user       |
+-------+---------+---------+---------+---------+---------+------+
        |         |         |         |         |         |
+-------v---------v---------v---------v---------v---------v------+
|                    Workflow Orchestration Layer                  |
|  workflows/*.md -- multi-step orchestrations that coordinate    |
|  agents, CLI calls, user interaction, and state transitions     |
+-------+---------+---------+----------+--------+--------+------+
        |         |         |          |        |        |
+-------v---+ +---v-----+ +v--------+ |  +-----v------+ |
| Planner   | | Executor| | Debugger| |  | Researcher | |
| Agent     | | Agent   | | Agent   | |  | Agent      | |
+-----+-----+ +----+----+ +----+----+ |  +-----+------+ |
      |             |           |      |        |        |
+-----v-------------v-----------v------v--------v--------v------+
|                    CLI Tool Layer (sci-tools.cjs)               |
|  bin/sci-tools.cjs + bin/lib/*.cjs                              |
|  ALL state mutations flow through here                          |
+-------+---------+---------+---------+---------+--------+------+
        |         |         |         |         |        |
+-------v---+ +---v-----+ +v--------+ +--------v-+ +----v-----+
| journal   | | state   | | experi- | | config   | | render   |
| .json     | | .json   | | ment    | | .json    | | .cjs     |
|           | |         | | records | |          | | (on-     |
|           | |         | | (md)    | |          | | demand)  |
+-----------+ +---------+ +---------+ +----------+ +----------+
```

The architecture follows a strict layered pattern where each layer only calls down, never up:

1. **Skills** (user entry) call **Workflows**
2. **Workflows** orchestrate **Agents** and call **CLI tool**
3. **Agents** call **CLI tool** for state mutations
4. **CLI tool** reads/writes **JSON state files** and **entity records**

### Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|------------------------|
| Skills (`skills/*.md`) | User-facing entry points; parse arguments, invoke corresponding workflow | YAML frontmatter markdown files installed to `.claude/commands/sci/` |
| Workflows (`workflows/*.md`) | Multi-step orchestration; coordinate agents, CLI calls, user prompts, state transitions | Markdown instruction files with step-by-step execution flow |
| Agents (`agents/*.md`) | Specialized autonomous workers; planner designs plans, executor writes code, researcher gathers info | YAML frontmatter + XML-tagged markdown (role, project_context, execution_flow, success_criteria) |
| CLI Tool (`bin/sci-tools.cjs`) | Single point of state mutation; ID generation, JSON CRUD, experiment state machine, validation | Node.js CJS script with modular lib/ directory |
| Templates (`templates/`) | Scaffolding for new entities (experiments, hypotheses, questions, findings) | JSON and markdown files with YAML frontmatter |
| References (`references/`) | Behavioral guidance documents that agents/workflows read for protocol adherence | Markdown docs (scientific method, journal protocol, context clearing) |
| Toolkits (`toolkits/`) | Domain-specific knowledge plugins discovered via MANIFEST.json | Directory per domain with TOOLKIT.md index, vocabulary.md, methods.md |

## Recommended Project Structure

```
sciai/
├── VERSION                          # Semantic version string
├── install.sh                       # Idempotent installer (never touches CLAUDE.md)
├── README.md                        # Usage guide
│
├── bin/                             # CLI tool -- ALL state mutations
│   ├── sci-tools.cjs                # Main router (dispatches to lib/)
│   └── lib/
│       ├── core.cjs                 # Shared: ID gen, config load, slugify, atomicWriteJSON
│       ├── state.cjs                # state.json CRUD + session continuity
│       ├── journal.cjs              # journal.json operations (add-row, update-status, list)
│       ├── render.cjs               # On-demand JOURNAL.md + STATE.md generation
│       ├── experiment.cjs           # Experiment CRUD + status state machine + dependency validation
│       ├── config.cjs               # config.json load/save/merge
│       ├── doctor.cjs               # Cross-reference validation + stale path recovery
│       ├── research.cjs             # Research log append/search/list
│       └── quick.cjs                # Quick task init/record/list/update + archival
│
├── agents/                          # 8 agent definitions
│   ├── sci-researcher.md            # Read-only researcher (scoped writes to project-research/ only)
│   ├── sci-executor.md              # Code implementer + experiment runner
│   ├── sci-planner.md               # Experiment/implementation plan designer
│   ├── sci-debugger.md              # Scientific-method debugging
│   ├── sci-plan-checker.md          # Plan review before execution
│   ├── sci-codebase-mapper.md       # Project structure mapping
│   ├── sci-project-researcher.md    # Deep domain research at init
│   └── sci-research-synthesizer.md  # Synthesizes parallel research outputs
│
├── skills/                          # 19 slash commands -> .claude/commands/sci/
│   ├── init.md                      # /sci:init
│   ├── resume.md                    # /sci:resume
│   ├── status.md                    # /sci:status
│   ├── help.md                      # /sci:help
│   ├── research.md                  # /sci:research
│   ├── discuss.md                   # /sci:discuss
│   ├── hypothesize.md               # /sci:hypothesize
│   ├── experiment.md                # /sci:experiment
│   ├── plan.md                      # /sci:plan
│   ├── run.md                       # /sci:run
│   ├── analyze.md                   # /sci:analyze
│   ├── interpret.md                 # /sci:interpret
│   ├── close.md                     # /sci:close
│   ├── pause.md                     # /sci:pause
│   ├── switch.md                    # /sci:switch
│   ├── compare.md                   # /sci:compare
│   ├── borrow.md                    # /sci:borrow
│   ├── writeup.md                   # /sci:writeup
│   └── quick.md                     # /sci:quick
│
├── workflows/                       # 20 orchestrations -> .claude/sciai/workflows/
│   ├── init-project.md
│   ├── resume-session.md
│   ├── pause-session.md
│   ├── show-status.md
│   ├── show-help.md
│   ├── research-question.md
│   ├── discuss-intent.md
│   ├── form-hypothesis.md
│   ├── create-experiment.md
│   ├── design-experiment.md
│   ├── run-experiment.md
│   ├── analyze-results.md
│   ├── interpret-results.md
│   ├── close-experiment.md
│   ├── switch-experiment.md
│   ├── compare-experiments.md
│   ├── borrow-results.md
│   ├── generate-writeup.md
│   ├── map-codebase.md
│   └── quick-task.md
│
├── templates/                       # Entity scaffolding -> .claude/sciai/templates/
│   ├── config.json
│   ├── journal.json
│   ├── state.json
│   ├── project.md
│   ├── question.md
│   ├── hypothesis.md
│   ├── experiment.md
│   ├── finding.md
│   └── codebase/
│       ├── stack.md
│       ├── architecture.md
│       ├── conventions.md
│       └── methods.md
│
├── references/                      # Behavioral guidance -> .claude/sciai/references/
│   ├── scientific-method.md
│   ├── journal-protocol.md
│   ├── context-clearing.md
│   └── questioning.md
│
├── toolkits/                        # Domain plugins (separate repos/plans)
│   └── README.md
│
└── hooks/                           # Optional Claude hooks
    └── sci-statusline.js
```

### Structure Rationale

- **bin/:** Single CLI entry point with modular lib/ prevents state mutation scatter. Every agent and workflow calls `sci-tools.cjs` -- no direct file edits of JSON state. This is the critical architectural invariant inherited from GSD.
- **agents/:** Domain-agnostic worker definitions. Domain knowledge enters via toolkits, CLAUDE.md, and project-research files -- never baked into agent definitions.
- **skills/:** Thin entry points created via `/skill-creator:skill-creator`. Each skill is a 1:1 mapping to a workflow. Skills handle argument parsing and invocation only.
- **workflows/:** The orchestration brain. Workflows coordinate multi-step processes (spawn agents, call CLI, prompt user, manage state transitions). This is where the experiment lifecycle logic lives.
- **templates/:** Scaffolding ensures consistent entity structure. JSON templates for state files; markdown with YAML frontmatter for entity records.
- **references/:** Protocol documents that agents read to maintain behavioral consistency. Keeps agent definitions clean while providing detailed guidance.
- **toolkits/:** Plugin system for domain knowledge. Discovered via MANIFEST.json, never implicitly scanned. Keeps the framework domain-agnostic.

## Architectural Patterns

### Pattern 1: CLI-as-State-Gateway

**What:** All state mutations (journal.json, state.json, config.json, experiment status transitions) flow through `sci-tools.cjs`. Agents and workflows never directly edit JSON state files.
**When to use:** Always. This is the foundational architectural invariant.
**Trade-offs:** Adds a subprocess call for every state change (minor latency). Gains: atomic writes via write-to-temp-then-rename, state machine enforcement, circular dependency rejection, consistent ID generation (max-scan, not file-count).

**Example:**
```bash
# Agent calls CLI for state mutation -- never writes journal.json directly
node sci-tools.cjs experiment update-status E001 running
node sci-tools.cjs journal add-row experiments '{"id":"E001","title":"...","status":"created"}'
node sci-tools.cjs state update-focus E003
```

### Pattern 2: Skill-Workflow-Agent Triad

**What:** Every user action follows: Skill (entry point) -> Workflow (orchestration) -> Agent(s) (execution). Skills are thin (argument parsing + workflow invocation). Workflows are the coordination layer. Agents are autonomous workers with scoped capabilities.
**When to use:** Every user-facing command.
**Trade-offs:** More files (skill + workflow + agent vs monolithic command). Gains: clean separation of concerns, ability to compose agents into different workflows, testable orchestration.

**GSD evidence (HIGH confidence):** GSD uses this exact pattern. `/gsd:new-project` skill calls `new-project.md` workflow, which spawns `gsd-project-researcher` and `gsd-research-synthesizer` agents. SciAi mirrors this with `/sci:init` -> `init-project.md` -> `sci-project-researcher` + `sci-research-synthesizer`.

### Pattern 3: JSON-as-Source-of-Truth with On-Demand Markdown

**What:** `journal.json` and `state.json` are the authoritative data stores. Human-readable `JOURNAL.md` and `STATE.md` are generated on demand via `sci-tools.cjs render`, never auto-maintained. Entity records (Q001.md, H001.md, E001.md, F001.md) remain as markdown with YAML frontmatter -- agents read these directly.
**When to use:** All framework state. Entity records stay markdown because agents need to read rich context (method descriptions, analysis narratives).
**Trade-offs:** Two representations to keep in sync (but render is one-way from JSON, so drift only happens if someone manually edits JSON). Gains: no markdown table parsing fragility, atomic writes, programmatic robustness, more token-efficient than padded markdown tables.

### Pattern 4: Experiment Status State Machine

**What:** Experiment status transitions are enforced by `experiment.cjs`. Invalid transitions are rejected with clear error messages listing allowed next states.
**When to use:** Every experiment status change.

**State machine:**
```
created -> designed -> running -> analyzed -> interpreting -> complete
              |          |         |     ^        |
              v          v         v     |        v
           failed     failed    failed   |     failed
              |          |         |     |        |
              v          v         |     |        |
           designed   running -----+-----+     designed (replan)
           (replan)   (retry)   (re-run)
```

**Trade-offs:** Rigid -- can't skip steps. Gains: prevents data corruption (e.g., interpreting before analyzing), provides clear "next action" guidance, supports versioning on re-run/replan.

### Pattern 5: Domain Knowledge via Plugins (Not Hardcoded)

**What:** All agents are domain-agnostic. Domain knowledge enters through four channels: (1) project CLAUDE.md, (2) toolkits via MANIFEST.json discovery, (3) project-research/ accumulated docs, (4) per-experiment CONTEXT.md from discussion phase.
**When to use:** Always. Never put domain-specific knowledge in agent definitions.
**Trade-offs:** Agents are less capable out-of-the-box (require toolkit installation for domain expertise). Gains: framework works for any scientific domain without modification, toolkit ecosystem can grow independently.

## Data Flow

### Experiment Lifecycle Flow

```
User: /sci:experiment "noise robustness"
  |
  v
[create-experiment.md workflow]
  |-- sci-tools.cjs journal next-id E          --> E001
  |-- sci-tools.cjs experiment create "..."    --> .research/experiments/E001-noise-robustness/
  |-- sci-tools.cjs journal add-row experiments
  |-- sci-tools.cjs state update-focus E001
  v
User: /sci:discuss E001
  |
  v
[discuss-intent.md workflow]
  |-- Reads: state.json, journal.json, hypothesis, CLAUDE.md, toolkit
  |-- AskUserQuestion (gray areas)
  |-- Writes: E001 directory/CONTEXT.md
  v
User: /sci:plan E001
  |
  v
[design-experiment.md workflow]
  |-- Checks CONTEXT.md existence (prompts if missing)
  |-- Spawns sci-planner agent
  |   |-- Reads: CONTEXT.md, hypothesis, CLAUDE.md, toolkit, project-research/SUMMARY.md
  |   |-- Writes: E001 directory/PLAN.md
  |-- Spawns sci-plan-checker agent (max 2 revisions)
  |-- sci-tools.cjs experiment update-status E001 designed
  v
User: /clear then /sci:run E001
  |
  v
[run-experiment.md workflow]
  |-- Checks dependencies (depends_on experiments must be complete)
  |-- Cleans up previous FAILURE.md if exists
  |-- sci-tools.cjs experiment update-status E001 running
  |-- Creates results_path/{E001}-slug/ directory
  |-- Spawns sci-executor agent
  |   |-- Reads: PLAN.md, CLAUDE.md, toolkit
  |   |-- Writes: code files, result artifacts to results_path
  |   |-- Updates experiment record with result paths
  |-- On failure: writes FAILURE.md, sets status to failed
  v
User: /sci:analyze E001
  |
  v
[analyze-results.md workflow]
  |-- Validates results_path exists (stale path recovery if needed)
  |-- Runs analysis: statistics, plots, metrics
  |-- Saves analysis artifacts to results_path/analysis/
  |-- Updates experiment record with analysis section
  |-- sci-tools.cjs experiment update-status E001 analyzed
  v
User: /sci:interpret E001
  |
  v
[interpret-results.md workflow]
  |-- sci-tools.cjs experiment update-status E001 interpreting
  |-- Loads analysis results + hypothesis + linked experiments
  |-- Evaluates evidence against predictions
  |-- Updates hypothesis status (supported/refuted/inconclusive)
  |-- Creates finding record F001 via sci-tools.cjs
  |-- sci-tools.cjs experiment update-status (done by close)
  v
User: /sci:close E001
  |
  v
[close-experiment.md workflow]
  |-- Verifies analysis + interpretation complete
  |-- sci-tools.cjs experiment update-status E001 complete
```

### State Management Flow

```
                  +------------------+
                  | sci-tools.cjs    |
                  | (CLI gateway)    |
                  +--------+---------+
                           |
            +--------------+--------------+
            |              |              |
      +-----v-----+  +----v----+  +------v------+
      | journal    |  | state   |  | experiment  |
      | .cjs       |  | .cjs    |  | .cjs        |
      +-----+------+  +----+----+  +------+------+
            |              |              |
            v              v              v
      atomicWriteJSON  atomicWriteJSON  atomicWriteJSON
      (core.cjs)       (core.cjs)      (core.cjs)
            |              |              |
            v              v              v
      journal.json    state.json    E001.md (frontmatter)
```

All write operations use the atomic write protocol: write to temp file, then `fs.renameSync` (POSIX atomic). This prevents corruption from partial writes, crashes, or concurrent agents.

### Data Separation (Three Locations)

```
.research/                          # Framework state ONLY
  journal.json, state.json            -- structured state
  experiments/E001-slug/E001.md       -- experiment records
  questions/, hypotheses/, findings/  -- entity records
  project-research/                   -- domain knowledge base

config.results_path/{E001}-slug/    # Claude's summary artifacts (user's repo)
  analysis/, plots/, metrics/         -- per-experiment output

User-specified locations              # Raw experimental data
  (referenced by path in experiment records, not managed by SciAi)
```

### Key Data Flows

1. **Init flow:** User provides domain topics -> parallel `sci-project-researcher` agents write topic files -> `sci-research-synthesizer` creates SUMMARY.md -> domain knowledge available for all subsequent agents.

2. **Research accumulation flow:** `/sci:research "query"` -> `sci-researcher` agent searches (local files, codebase, web) -> appends tagged entry to `RESEARCH_LOG.md` via `sci-tools.cjs research append` -> domain knowledge grows over time.

3. **Session continuity flow:** `/sci:pause` saves context to state.json -> next session `/sci:resume` reads state.json + runs `doctor --quick` -> presents status + health issues + contextual next actions.

4. **Cross-experiment flow:** `/sci:borrow E002 --from E001` creates BORROWED.md in E002 with path references (not symlinks) to E001 results. `/sci:compare E001 E002` loads both records for tabular comparison.

## Scaling Considerations

This is a single-user CLI framework, not a multi-user service. "Scaling" here means: how does the architecture handle growing project complexity?

| Scale | Architecture Adjustments |
|-------|--------------------------|
| 1-10 experiments | No issues. JSON state files are tiny. |
| 10-50 experiments | journal.json grows but remains manageable (just JSON arrays). `doctor` checks may take a few seconds. Quick task archival keeps state.json lean. |
| 50+ experiments | Consider: `sci-tools.cjs journal status` should filter efficiently (it already returns active-only by default). RESEARCH_LOG.md may get long -- tag-based search via `research search --tag` keeps it usable. |
| Multiple toolkits | MANIFEST.json scales fine. Agents read toolkit TOOLKIT.md on demand, not all at once. |

### Scaling Priorities

1. **First bottleneck:** Context window saturation. With many experiments, `/sci:resume` could try to load too much. Mitigation: resume shows only active experiments (not all), doctor runs `--quick` (not full), state.json tracks focus.
2. **Second bottleneck:** RESEARCH_LOG.md growing unbounded. Mitigation: tag-based search means agents don't need to read the whole log. SUMMARY.md is the curated view.

## Anti-Patterns

### Anti-Pattern 1: Direct JSON Editing

**What people do:** Agent or workflow writes directly to `journal.json` or `state.json` using Write/Edit tools instead of calling `sci-tools.cjs`.
**Why it's wrong:** Bypasses atomic writes, state machine validation, ID uniqueness checks, and dependency cycle rejection. Can corrupt state.
**Do this instead:** Always call `node sci-tools.cjs <group> <command>` via Bash tool. This is the single most important architectural rule.

### Anti-Pattern 2: Domain Knowledge in Agent Definitions

**What people do:** Hardcode scientific domain terms, methods, or diagnostics into agent markdown files (e.g., "use Newton's method" in sci-planner.md).
**Why it's wrong:** Locks the framework to one domain. Agents become useless for different scientific fields.
**Do this instead:** Keep agents domain-agnostic. Domain knowledge enters through: project CLAUDE.md, toolkits (MANIFEST.json discovery), project-research/ files, and CONTEXT.md from discussion phase.

### Anti-Pattern 3: Auto-Generating Markdown Views

**What people do:** Automatically regenerate JOURNAL.md and STATE.md after every state mutation.
**Why it's wrong:** Wastes tokens on rendering nobody reads during normal operation. Creates merge conflicts in git. Adds latency to every state change.
**Do this instead:** Render on demand only via `sci-tools.cjs render`. JOURNAL.md/STATE.md are for humans (git browsing, sharing), not for agents (agents read JSON directly).

### Anti-Pattern 4: Monolithic Workflow Files

**What people do:** Put agent logic directly in workflow files instead of spawning separate agent definitions.
**Why it's wrong:** Agents can't be reused across workflows. Quick tasks and experiments share planner/executor -- if logic is in the workflow, it gets duplicated.
**Do this instead:** Workflows orchestrate (spawn agents, manage state transitions, handle user interaction). Agents execute (plan, code, debug, research). Keep them separate.

### Anti-Pattern 5: Skipping the Discussion Phase Without Explicit Override

**What people do:** Silently proceed to planning without checking for CONTEXT.md.
**Why it's wrong:** Plans miss user intent, leading to plan-checker rejections and wasted iteration cycles.
**Do this instead:** `design-experiment.md` explicitly checks for CONTEXT.md and prompts the user if missing (mirrors GSD's plan-phase.md Step 4). Can be disabled with `--no-discuss` flag or `workflow.discussion: false` config.

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| Claude Code (host) | Framework installed to `.claude/` dirs; Claude reads agent/workflow/reference files natively | Skills via `.claude/commands/sci/`, agents via `.claude/agents/` |
| Git | Atomic commits via executor; all planning docs committed; results artifacts committed to user repo | Same protocol as GSD -- `git add` specific files, meaningful commit messages |
| Node.js runtime | `sci-tools.cjs` called via `node` in Bash | Requires Node.js available in user's environment |
| Web search | `sci-researcher` agent uses WebSearch/WebFetch tools | Only when user explicitly invokes `/sci:research` |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| Skill -> Workflow | Skill file references workflow path; Claude reads workflow and executes | One-to-one mapping; skills are thin wrappers |
| Workflow -> Agent | `Task` tool spawns agent with specific context and instructions | Agents run as subagents with scoped tool access |
| Workflow -> CLI | `Bash` tool runs `node sci-tools.cjs <command>` | JSON output parsed by workflow |
| Agent -> CLI | `Bash` tool runs `node sci-tools.cjs <command>` | Agents must use CLI for all state mutations |
| Agent -> Entity Records | `Read` tool reads .md files with YAML frontmatter | Agents read entity records directly for rich context |
| Agent -> Toolkit | `sci-tools.cjs toolkit list` discovers, then `Read` loads TOOLKIT.md | Explicit discovery via MANIFEST.json, not implicit scanning |
| Framework -> User Repo | Results written to `config.results_path/{E_ID}-slug/` | Clear separation: .research/ = framework, results_path = user's repo |

## Build Order (Dependency Analysis)

The following build order is dictated by component dependencies:

### Phase 1: Foundation (no dependencies)
**Build:** `bin/sci-tools.cjs` + all `bin/lib/*.cjs` (core, state, journal, render, experiment, config, doctor, research) + templates + references (questioning.md, journal-protocol.md) + `sci-researcher.md` agent + foundation workflows (init, resume, status, help, research-question) + corresponding skills

**Why first:** Everything depends on the CLI tool. Agents need it for state mutations. Workflows need it for orchestration. Cannot build anything else without it. The researcher agent and init workflow are included because they validate the full skill->workflow->agent->CLI chain end-to-end.

**Validates:** CLI works, state management works, agent spawning works, skill->workflow chain works.

### Phase 2: Experiment Lifecycle Core (depends on Phase 1)
**Build:** `sci-planner.md`, `sci-executor.md`, `sci-plan-checker.md` agents + experiment lifecycle workflows (discuss, hypothesize, create-experiment, design-experiment, run-experiment, pause, switch, compare, borrow) + quick task infrastructure (quick.cjs, quick-task.md) + corresponding skills + `references/scientific-method.md`

**Why second:** The experiment lifecycle is the core value proposition. Planner and executor need the CLI tool (Phase 1). Quick tasks share planner/executor agents so they belong here. After this phase, experiments can be created, planned, and executed (but not analyzed/interpreted).

**Validates:** Full experiment creation->planning->execution chain, multiple concurrent experiments, dependency enforcement, failure recovery with FAILURE.md, quick task lifecycle.

### Phase 3: Analysis and Interpretation Loop (depends on Phase 2)
**Build:** Analysis/interpretation/close/writeup workflows + corresponding skills + `references/context-clearing.md`

**Why third:** Cannot analyze or interpret without experiments that have been run (Phase 2). This completes the experiment lifecycle feedback loop. After this phase, the full lifecycle works end-to-end.

**Validates:** Full lifecycle: create->plan->run->analyze->interpret->close. Finding creation, hypothesis status updates, experiment record versioning on re-run.

### Phase 4: Supporting Infrastructure (depends on Phase 1, parallel-safe with 2-3)
**Build:** `sci-debugger.md`, `sci-codebase-mapper.md`, `sci-project-researcher.md`, `sci-research-synthesizer.md` agents + `map-codebase.md` workflow + toolkit discovery system (toolkit commands in CLI) + `install.sh` + `hooks/sci-statusline.js` + `README.md`

**Why last:** Supporting agents (debugger, mapper) are not on the critical path. Installation script needs all files to exist first. Toolkit system is an extension mechanism, not core functionality.

**Validates:** Installation idempotency, toolkit install/list/validate, codebase mapping, researcher scoping (writes only to project-research/).

### Critical Dependency Chain

```
Phase 1: CLI + State + Templates + Researcher + Init
    |
    v
Phase 2: Planner + Executor + Experiment Lifecycle + Quick Tasks
    |
    v
Phase 3: Analysis + Interpretation + Writeup (completes lifecycle)
    |
Phase 4: Debugger + Mapper + Toolkit + Install (can parallel with 2-3)
```

**Phase 4 is partially parallelizable** with Phases 2-3 because the supporting agents and install script don't depend on the experiment lifecycle workflows. However, `install.sh` should be built last since it needs to know the complete file manifest.

## Sources

- GSD framework at `~/.claude/get-shit-done/` -- direct examination of file structure, CLI tool (gsd-tools.cjs), agents, workflows, skills, and templates (HIGH confidence)
- SciAi implementation plan at `/Users/jakeweinstein/Desktop/SciAi/sciaiplan.md` -- detailed design document with full file tree, build phases, state machine, and GSD-to-SciAi mapping (HIGH confidence)
- SciAi project definition at `/Users/jakeweinstein/Desktop/SciAi/.planning/PROJECT.md` (HIGH confidence)

---
*Architecture research for: Claude Code scientific research framework (SciAi)*
*Researched: 2026-03-14*
