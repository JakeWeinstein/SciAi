# SciAi Framework Implementation Plan

## Context

SciAi is a Claude Code framework for scientific computing research workflows, replacing GSD ("Get Shit Done") with a research-native approach. Where GSD is spec-driven (requirements -> phases -> plans -> tasks), SciAi is hypothesis-driven (research -> hypothesize -> experiment -> interpret -> iterate). The name is a play on SciPy.

The core value proposition: Claude becomes a **persistent research partner** with memory across sessions, able to answer questions without disrupting context, and able to plan/execute experiments autonomously when directed.

**Key design differences from GSD:**
- Conversation-first, not plan-first (discussion is the primary mode)
- Non-linear workflow (interrupt any stage to research a new question)
- `/sci:research` invoked explicitly by user for lookups (not auto-triggered)
- Context clearing only before heavy agents (planner, executor), not during thinking
- Journal tracks questions/hypotheses/experiments/findings, not tasks/requirements
- CLI tool (`sci-tools.cjs`) for state management, ID generation, journal operations — mirrors GSD's `gsd-tools.cjs`
- Toolkit plugin system for domain-specific extensions via MANIFEST.json
- **Discussion phase** before planning catches logical errors and prevents assumptions (optional, skippable)
- **Agents are domain-agnostic** — domain knowledge comes from toolkits, project CLAUDE.md, and accumulated research files (not agent definitions)
- **Analyze and interpret are separate steps** — analysis can fail/rerun without affecting interpretation
- **Multiple concurrent experiments** — experiments are independent, can cross-reference results

**Location:** `/Users/jakeweinstein/Desktop/ResearchForwardSolverClone/FireDrakeEnvCG/PNPInverse/sciai/`

---

## Skill Creation Protocol

**All `/sci:*` slash commands are created using the `/skill-creator:skill-creator` skill, NOT hand-written.**

During implementation:
1. Write the non-skill infrastructure first (agents, workflows, references, templates, `sci-tools.cjs`)
2. For each `/sci:*` command, invoke `/skill-creator:skill-creator` with the skill name, description, and the corresponding workflow file as execution context
3. The skill-creator determines the optimal format, description, argument-hint, and allowed-tools list

This ensures all skills follow Claude Code's conventions for triggering, description, and tool permissions.

---

## State Storage Architecture

**JSON as source of truth. Human-readable markdown views generated on demand via `sci-tools.cjs render`.**

### Why JSON over markdown tables
- Programmatically robust: no markdown table parsing fragility
- More token-efficient than padded/aligned markdown tables (no whitespace overhead)
- Concurrent-write safe with atomic file writes (see below)
- Individual entity files mean no central file corruption risk

### Atomic write protocol
All JSON writes (`journal.json`, `state.json`, `config.json`) use **write-to-temp-then-rename**:
1. Write content to a temporary file in the same directory (e.g., `journal.json.tmp.{pid}`)
2. Call `fs.renameSync(tmpPath, targetPath)` — rename is atomic on POSIX and on Windows within the same volume
3. This prevents corruption from partial writes, crashes, or concurrent agents writing to the same file
4. Implemented once in `core.cjs` as `atomicWriteJSON(filePath, data)` and used by all lib modules

### How it works
- **`journal.json`** — Structured index of all entities (questions, hypotheses, experiments, findings) with status, dates, cross-references
- **`state.json`** — Active session state (current focus, open threads, last updated)
- **`JOURNAL.md`** / **`STATE.md`** — **NOT auto-generated.** Human-readable views rendered on demand via `sci-tools.cjs render [journal|state|all]`. Useful for git browsing or sharing with collaborators, but not maintained automatically during normal operation.
- Individual entity records (Q001.md, H001.md, E001.md, F001.md) remain as markdown files with YAML frontmatter — these are the detailed records agents read

### Rendering on demand
- `sci-tools.cjs render journal` — Generates JOURNAL.md from journal.json (active entities by default)
- `sci-tools.cjs render journal --all` — Includes completed entities
- `sci-tools.cjs render state` — Generates STATE.md from state.json
- `sci-tools.cjs render all` — Generates both
- Agents and workflows read JSON directly — markdown views are for humans only
- Completed entities stay in `journal.json` forever (it's just JSON, size is not an issue)

---

## File Tree

```
sciai/
├── VERSION                              # "0.1.0"
├── install.sh                           # Copies to target .claude/ — NEVER touches CLAUDE.md
├── README.md                            # Usage guide
│
├── bin/                                 # CLI tool (Node.js) — mirrors gsd-tools.cjs
│   ├── sci-tools.cjs                    # Main CLI router
│   └── lib/
│       ├── core.cjs                     # ID generation, config loading, model profiles
│       ├── state.cjs                    # state.json read/write/advance
│       ├── journal.cjs                  # journal.json operations
│       ├── render.cjs                   # On-demand JOURNAL.md + STATE.md generation
│       ├── experiment.cjs               # Experiment CRUD, status transitions, listing
│       ├── config.cjs                   # config.json load/merge
│       ├── doctor.cjs                   # Cross-reference validation, stale path detection
│       ├── research.cjs                 # Research log append, tag search, log rendering
│       └── quick.cjs                    # Quick task init, record, list, update
│
├── agents/                              # 8 agent definitions -> .claude/agents/
│   ├── sci-researcher.md                # Explicitly-invoked researcher (read-only + research file writes)
│   ├── sci-executor.md                  # Implements code, runs experiments
│   ├── sci-planner.md                   # Designs experiment/implementation plans
│   ├── sci-debugger.md                  # Scientific-method debugging
│   ├── sci-plan-checker.md              # Reviews plans before execution
│   ├── sci-codebase-mapper.md           # Maps project structure
│   ├── sci-project-researcher.md        # Deep domain research at init
│   └── sci-research-synthesizer.md      # Synthesizes parallel research
│
├── skills/                              # 19 skills — created via /skill-creator:skill-creator
│   │                                    # Each references a workflow in workflows/
│   │                                    # Installed to .claude/commands/sci/
│   ├── init.md                          # Initialize .research/ directory
│   ├── resume.md                        # Restore session context
│   ├── pause.md                         # Save session state
│   ├── status.md                        # Show all active experiments + open questions
│   ├── help.md                          # Command reference
│   ├── research.md                      # Spawn read-only researcher subagent
│   ├── discuss.md                       # Discussion phase → CONTEXT.md
│   ├── hypothesize.md                   # Create hypothesis record
│   ├── experiment.md                    # Create new experiment (like new GSD milestone)
│   ├── plan.md                          # Design experiment plan (spawns planner)
│   ├── run.md                           # Execute experiment plan (spawns executor)
│   ├── analyze.md                       # Run analysis on experiment results
│   ├── interpret.md                     # Evaluate evidence, update hypothesis, create finding
│   ├── close.md                         # Mark experiment complete
│   ├── switch.md                        # Change active experiment focus
│   ├── compare.md                       # Side-by-side experiment comparison
│   ├── borrow.md                        # Cross-reference results from another experiment
│   ├── writeup.md                       # Generate figures/tables/sections
│   └── quick.md                         # Quick ad-hoc task (no experiment)
│
├── workflows/                           # Orchestration -> .claude/sciai/workflows/
│   ├── init-project.md
│   ├── resume-session.md
│   ├── pause-session.md
│   ├── research-question.md
│   ├── discuss-intent.md
│   ├── form-hypothesis.md
│   ├── create-experiment.md             # Creates experiment record + directory
│   ├── design-experiment.md             # Plan creation (spawns planner + checker)
│   ├── run-experiment.md                # Execution (spawns executor)
│   ├── analyze-results.md               # Analysis only (statistics, plots, metrics)
│   ├── interpret-results.md             # Interpretation only (hypothesis evaluation, findings)
│   ├── close-experiment.md              # Mark complete, final status
│   ├── switch-experiment.md             # Change state.json focus
│   ├── compare-experiments.md           # Side-by-side comparison
│   ├── borrow-results.md               # Cross-experiment result reference
│   ├── generate-writeup.md
│   ├── show-status.md
│   ├── show-help.md
│   ├── map-codebase.md
│   └── quick-task.md                    # Quick task orchestration
│
├── templates/                           # Templates -> .claude/sciai/templates/
│   ├── config.json
│   ├── journal.json                     # Initial empty journal structure
│   ├── state.json                       # Initial empty state structure
│   ├── project.md                       # Project vision + domain context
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
├── references/                          # Guidance docs -> .claude/sciai/references/
│   ├── scientific-method.md
│   ├── journal-protocol.md
│   ├── context-clearing.md
│   └── questioning.md                   # Discussion phase guidance
│
├── toolkits/                            # Domain plugins (separate plan files)
│   └── README.md                        # How to create toolkits
│
└── hooks/                               # Optional hooks -> .claude/hooks/
    └── sci-statusline.js
```

---

## Build Phases

### Phase 1: CLI Tool + Core Skeleton — Foundation

**Goal:** `sci-tools.cjs` works for ID generation and state management. Journal system + session continuity + research agent functional. After this phase, `/sci:init`, `/sci:resume`, `/sci:status`, `/sci:research`, and `/sci:help` work.

**Files:**

#### 1a. CLI Tool (`bin/`)

1. **`bin/sci-tools.cjs`** — Main CLI router (pattern: `gsd-tools.cjs`)
   - Command groups: `journal`, `state`, `experiment`, `config`, `toolkit`, `doctor`, `research`, `render`
   - Dispatches to lib modules
   - Called by agents/workflows via `node sci-tools.cjs <group> <command> [args]`

2. **`bin/lib/core.cjs`** — Shared utilities
   - `nextId(prefix, directory)` — Scans for max existing ID, increments. Handles `.DS_Store`, non-matching files. Returns `Q001`, `H001`, `E001`, `F001`.
   - `loadConfig(cwd)` — Loads `.research/config.json`, merges with defaults
   - `slugify(text)` — URL-safe slug from title
   - `atomicWriteJSON(filePath, data)` — Write-to-temp-then-rename for crash-safe JSON writes. Used by all lib modules that mutate `journal.json`, `state.json`, or `config.json`.
   - Model profile resolution (mirrors GSD's `resolveModelInternal`)

3. **`bin/lib/state.cjs`** — state.json operations (pattern: GSD `state.cjs`)
   - `stateGet(field)` — Read field from state.json
   - `stateSet(field, value)` — Write field to state.json
   - `stateUpdateFocus(experimentId)` — Change active experiment
   - `stateRecordSession(stoppedAt, resumeContext)` — Session continuity
   - All write operations support `--no-regen` flag (no-op here since auto-regen is removed, kept for API symmetry)

4. **`bin/lib/journal.cjs`** — journal.json operations
   - `journalAddRow(table, rowData)` — Append entity to correct array in journal.json
   - `journalUpdateStatus(entityId, newStatus)` — Update entity status
   - `journalStatus()` — Return only active entities
   - `journalList(type, statusFilter)` — List entities by type and status

4b. **`bin/lib/render.cjs`** — On-demand markdown generation
   - `renderJournal(activeOnly)` — Generate JOURNAL.md from journal.json
   - `renderState()` — Generate STATE.md from state.json (includes quick tasks table)
   - `renderAll()` — Generate both
   - Invoked only via `sci-tools.cjs render` command — never called automatically by other operations

5. **`bin/lib/experiment.cjs`** — Experiment CRUD + state machine
   - `experimentCreate(title, hypothesisId, dependsOn)` — Create E{NNN} directory + record. `hypothesisId` can be `null` for exploratory experiments (no hypothesis required). **Validates dependency graph at creation time** — rejects if adding `dependsOn` would create a circular dependency (walks the full dependency chain, not just direct references).
   - `experimentList(statusFilter)` — List all/active/completed experiments
   - `experimentUpdateStatus(expId, status)` — **Enforces valid status transitions via state machine.** Rejects invalid transitions with a clear error listing the allowed next states.
   - `experimentUpdateDependency(expId, dependsOn)` — Update an experiment's `depends_on` list. **Validates the full dependency graph** (same circular-dependency walk as `experimentCreate`) before writing. Rejects circular dependencies and references to nonexistent experiments.
   - `experimentGet(expId)` — Load experiment record

   **Status state machine:**
   ```
   created → designed → running → analyzed → interpreting → complete
                ↓          ↓         ↓     ↗      ↓
              failed     failed   failed  /     failed
                ↓          ↓         ↓   /        ↓
   failed → designed (replan) | running (retry or re-run)
                                  ↑
                           analyzed (re-run)
   ```
   Valid transitions:
   - `created` → `designed`, `failed`
   - `designed` → `running`, `failed`
   - `running` → `analyzed`, `failed`
   - `analyzed` → `interpreting`, `running` (re-run with adjusted parameters), `failed`
   - `interpreting` → `complete`, `failed`
   - `failed` → `designed` (replan), `running` (retry)
   - `complete` → (terminal, no transitions out)

   **Re-run semantics (analyzed → running):**
   - Used when analysis reveals the experiment needs adjustment (e.g., wrong parameter range, insufficient samples) but the experiment itself didn't fail
   - Triggers experiment record versioning (same as replan): current record + PLAN.md saved to `history/`, `version_counter` incremented
   - Partial results from the previous run are preserved in `results_path/{E_ID}-slug/.previous-run-v{N}/`
   - The experiment record's analysis section is cleared for the new run

6. **`bin/lib/config.cjs`** — Config management
   - `loadConfig()` / `saveConfig()` — JSON CRUD
   - `getWorkflowToggle(name)` — Check workflow.discussion, workflow.plan_check, etc.

7. **`bin/lib/doctor.cjs`** — Cross-reference validation
   - `doctor()` — Runs all checks, returns issues array:
     - **Orphaned references:** Experiments pointing to nonexistent hypotheses, findings pointing to nonexistent experiments
     - **Stale results_path:** Experiment records with `results_path` values that don't exist on disk
     - **Journal/file drift:** Entities in journal.json that have no corresponding file, or files with no journal entry
     - **Status inconsistency:** Journal status doesn't match entity file frontmatter status
     - **Broken cross-references:** Hypotheses referencing experiments that don't reference them back
   - `doctorFix(issue)` — Auto-fix where safe (update journal to match files, prompt user for stale paths)
   - **Circular dependency detection:** Walks the full dependency graph across all experiments. Detects cycles introduced by manual file edits that bypass `experimentCreate`/`experimentUpdateDependency` validation. Reports the cycle path (e.g., "E001 → E003 → E005 → E001").
   - **Stale path recovery:** When a `results_path` is stale, uses glob/find to search for relocated files by filename pattern in `config.results_path` and common project directories. If found: update experiment record. If not found: prompt user for new path.

#### 1b. Templates

8. **`VERSION`** — `0.1.0`

9. **`templates/config.json`** — Framework settings
   ```json
   {
     "version": "0.1.0",
     "model_profile": "balanced",
     "commit_docs": true,
     "results_path": "",
     "workflow": {
       "plan_check": true,
       "discussion": true
     }
   }
   ```
   - `results_path` is the **base directory** for all experiment results (e.g., `StudyResults/`). Each experiment gets a subdirectory: `results_path/{E_ID}-slug/`

10. **`templates/journal.json`** — Initial journal structure
    ```json
    {
      "questions": [],
      "hypotheses": [],
      "experiments": [],
      "findings": []
    }
    ```

11. **`templates/state.json`** — Initial state structure
    ```json
    {
      "status": "initialized",
      "active_experiment": null,
      "last_updated": null,
      "current_focus": "",
      "session_context": "",
      "open_threads": [],
      "key_decisions": [],
      "quick_tasks": [],
      "archived_quick_tasks_count": 0
    }
    ```

12. **`templates/project.md`** — Project vision (pattern: GSD `PROJECT.md`)
    - Sections: Project Description, Domain, Results Location, Key Decisions, Constraints
    - Populated during `/sci:init` from user conversation

13. **`templates/question.md`** — Question record with YAML frontmatter (id, status, created, updated, related_hypotheses, related_experiments, tags)

14. **`templates/hypothesis.md`** — Hypothesis record with frontmatter (id, status [untested/testing/supported/refuted/inconclusive], question, experiments, findings, confidence) + CONTEXT section for discussion-phase decisions

15. **`templates/experiment.md`** — Experiment record with frontmatter (id, status [created/designed/running/analyzed/interpreting/complete/failed], hypothesis [nullable — `null` for exploratory], depends_on [nullable — list of experiment IDs that must complete first], plan_file, results_path, version_counter [integer, starts at 1], tags) + sections for objective, method, parameters, baseline, success criteria, results, analysis, artifacts
   - `results_path` is per-experiment: `config.results_path/{E_ID}-slug/` (auto-created by executor)
   - Results stored at `results_path` are Claude's **summary artifacts only** (analysis CSVs, plots, computed metrics). Raw experimental data lives wherever the user specifies — experiment records reference those paths but don't manage them.
   - Previous experiment records preserved in `history/` subdirectory within the experiment directory when re-run (see Experiment Record Versioning)

16. **`templates/finding.md`** — Finding record with frontmatter (id, hypotheses, experiments, questions_answered, confidence) + sections for summary, evidence, implications, next questions

#### 1c. Agents

17. **`agents/sci-researcher.md`** — Research subagent with scoped write access
    - Frontmatter: `tools: Read, Write, Grep, Glob, Bash, WebSearch, WebFetch`
    - Role: Answer questions concisely, accumulate research findings
    - **Write scope:** May only write to `.research/project-research/` files (RESEARCH_LOG.md, topic files, SUMMARY.md). Must NOT modify any other files (no code, no experiment records, no journal/state JSON).
    - Search strategy: (1) `.research/` journal + project-research files, (2) codebase + toolkit files (via MANIFEST.json), (3) web
    - Output format: concise answer + source + confidence level
    - **Invoked only when:** user explicitly runs `/sci:research`, says "research this", "do a literature search", "search for papers on", "look this up"
    - **Domain-agnostic:** checks `sci-tools.cjs toolkit list` for installed toolkits, reads their TOOLKIT.md if present
    - **Research accumulation:** Findings from `/sci:research` are appended to `.research/project-research/RESEARCH_LOG.md` as timestamped, tagged entries. Tags are free-form but the agent suggests tags based on existing ones for consistency.
    - **Pattern source:** Adapt from `gsd-phase-researcher.md` with write access scoped to research files only

#### 1d. Workflows

18. **`workflows/init-project.md`** — Full init orchestration
    - Pattern source: `gsd:new-project` workflow
    - Steps: check existing, ask about domain, ask "Where do you store research results?" (saves to config.results_path), create `.research/` dirs, write PROJECT.md + journal.json + state.json + config.json via `sci-tools.cjs`
    - **User-guided research step:**
      1. **Prompt user for research topics:** "What domains or topics should I research to be effective on this project? (e.g., 'finite element methods', 'electrochemistry', 'inverse problems')"
      2. User provides 2-5 topic areas
      3. Spawn parallel `sci-project-researcher` agents with `run_in_background=true`, one per user-specified topic (plus a codebase architecture researcher)
      4. Each agent writes directly to `.research/project-research/{TOPIC_NAME}.md`
      5. After all complete, spawn `sci-research-synthesizer` to create `.research/project-research/SUMMARY.md`
      6. Commit all research files
    - Optionally map codebase (spawns parallel `sci-codebase-mapper` agents)
    - Optionally install toolkit (`--toolkit name`)

19. **`workflows/resume-session.md`** — Session restoration
    - Pattern source: `gsd resume-project.md`
    - Steps: read state.json, run `sci-tools.cjs doctor --quick` (lightweight health check), read journal.json via `sci-tools.cjs journal status`, list active experiments via `sci-tools.cjs experiment list --active`, present status (with health issues if any), offer contextual next actions
    - If doctor finds issues: display summary before status, offer `/sci:doctor --fix`
    - Offers research-oriented options (continue experiment, investigate new question, write up findings)

20. **`workflows/show-status.md`** — Journal status display
    - Calls `sci-tools.cjs experiment list` and `sci-tools.cjs journal status`
    - Shows all active experiments with status, open questions, active hypotheses

21. **`workflows/show-help.md`** — Command reference display

22. **`workflows/research-question.md`** — Research subagent orchestration
    - Steps: parse question from args, spawn sci-researcher as Agent, return result
    - Research findings are appended to `.research/project-research/RESEARCH_LOG.md` as tagged entries

#### 1e. References

23. **`references/questioning.md`** — Questioning guide for discussion phases
    - Pattern source: `gsd references/questioning.md`
    - Philosophy: thinking partner, not interviewer. Follow the thread, challenge vagueness, make abstract concrete.
    - Question types: motivation, concreteness, clarification, success criteria
    - Anti-patterns: checklist walking, canned questions, shallow acceptance
    - Adapted for scientific context: "Walk me through what you expect to see", "What would disprove this?", "What does success look like quantitatively?"

#### 1f. Skills (created via `/skill-creator:skill-creator`)

After all above files exist, create these skills:
- `/sci:init` → `workflows/init-project.md`
- `/sci:resume` → `workflows/resume-session.md`
- `/sci:status` → `workflows/show-status.md`
- `/sci:research` → `workflows/research-question.md`
- `/sci:help` → `workflows/show-help.md`

---

### Phase 2: Experiment Lifecycle — Creation, Planning & Execution

**Goal:** Experiments can be created, discussed, planned, and executed. Multiple experiments can be active simultaneously. After this phase, `/sci:discuss`, `/sci:hypothesize`, `/sci:experiment`, `/sci:plan`, `/sci:run`, `/sci:pause`, `/sci:switch`, `/sci:compare`, `/sci:borrow` work. Planner and executor agents are functional. Experiments reach `running` status; analysis and interpretation are added in Phase 3.

**Files:**

#### 2a. Agents

1. **`agents/sci-planner.md`** — Experiment/implementation plan designer
   - Pattern source: `gsd-planner.md`
   - **Domain-agnostic:** No built-in assumptions about specific methods. Instead:
     - Reads project CLAUDE.md for project-specific conventions
     - Reads toolkit files (if installed, via `sci-tools.cjs toolkit list`)
     - Reads `.research/project-research/SUMMARY.md` for domain context
   - Plans reference hypotheses (`hypothesis: H003` in frontmatter) — `null` for exploratory experiments
   - Success criteria are generic-scientific (measurable, quantitative, reproducible)
   - Task types include `compute` for long-running background work
   - Creates PLAN.md in `.research/experiments/E{NNN}-slug/`
   - **CONTEXT.md handling (mirrors GSD):** Reads CONTEXT.md if present — locked decisions are NON-NEGOTIABLE. If CONTEXT.md absent, the orchestrator (design-experiment.md) handles the user prompt, not the planner.

2. **`agents/sci-executor.md`** — Code implementer and experiment runner
   - Pattern source: `gsd-executor.md`
   - **Domain-agnostic deviation rules:**
     - Rule 1 (auto-fix bugs): code errors, runtime failures, incorrect output, numerical issues (NaN, Inf)
     - Rule 2 (missing critical): missing error handling, missing output/logging, missing input validation
     - Rule 3 (blocking): missing deps, broken imports, missing config
     - Rule 4 (ask user): changing algorithm, changing problem formulation, changing data format — anything that changes scientific meaning
   - **No domain-specific examples in agent definition** — agent learns domain from project CLAUDE.md and toolkit
   - Records results to experiment record after execution
   - Results data (Claude's summary artifacts) saved to `config.results_path/{E_ID}-slug/` (user's repo), NOT `.research/`
   - Same atomic commit protocol as GSD
   - Updates experiment status via `sci-tools.cjs experiment update-status E{NNN} running/failed` (executor sets `running` at start, `failed` on unrecoverable error — it does NOT set `complete` or `analyzed`, those are set by downstream workflows)
   - **On failure:** writes `FAILURE.md` to experiment directory (see Failure Recovery below)

3. **`agents/sci-plan-checker.md`** — Plan review before execution
   - Pattern source: `gsd-plan-checker.md`
   - **Domain-agnostic verification dimensions:**
     - Hypothesis coverage: Does the plan address the stated hypothesis? (skipped if hypothesis is null/exploratory)
     - Parameter completeness: Are all varied parameters specified with ranges/values?
     - Baseline inclusion: Is there a control/reference case?
     - Success criteria clarity: Are pass/fail criteria quantitative and measurable?
     - Reproducibility: Are random seeds, initial conditions, key parameters specified?
     - Resource estimate: Will this complete in reasonable time?
     - Context compliance: Does plan honor discussion-phase decisions (if CONTEXT.md exists)?
   - **On rejection (max 2 revisions exceeded):** Returns to discussion mode — asks the user what failed about the plan and what constraints were missing, then writes/updates CONTEXT.md with the new decisions before re-planning

#### 2b. Workflows

4. **`workflows/discuss-intent.md`** — **Discussion phase workflow (mirrors GSD discuss-phase.md)**
   - Pattern source: `gsd discuss-phase.md` + `gsd references/questioning.md`
   - **Philosophy:** User = researcher/visionary, Claude = builder/implementer. Claude asks about what the user imagines, not how to implement.
   - **Steps:**
     1. **Load context:** Read state.json, journal.json, active hypothesis if any, project CLAUDE.md, toolkit files
     2. **Scout codebase:** Lightweight scan for relevant existing code, data, results. Build internal `<codebase_context>`
     3. **Identify gray areas:** Analyze the hypothesis/experiment intent for ambiguities. Generate specific questions, not generic ones.
     4. **Present gray areas:** Use AskUserQuestion (multiSelect) to let user pick which areas to discuss
     5. **Discuss each area:** 4 questions per area using AskUserQuestion, then check "more or next?"
        - Options are concrete, not abstract
        - Include "You decide" option for Claude discretion areas
        - Handle scope creep: "That sounds like a separate experiment. Want me to note it as a new question?"
     6. **Write CONTEXT.md:** Capture decisions in structured format with:
        - `<decisions>` — Locked implementation choices
        - `<discretion>` — Areas where Claude can decide
        - `<deferred>` — Ideas that came up but belong elsewhere
     7. **Commit and offer next step:** `/sci:plan E{NNN}`, with `/clear` instruction

5. **`workflows/form-hypothesis.md`** — Hypothesis creation
   - Steps: extract claim from conversation, determine falsification criteria, assign next ID via `sci-tools.cjs journal next-id H`, create file, update journal.json via `sci-tools.cjs journal add-row hypotheses`
   - Checks for CONTEXT.md and includes discussion decisions in hypothesis record if present

6. **`workflows/create-experiment.md`** — **New experiment creation (like new GSD milestone)**
   - Creates experiment via `sci-tools.cjs experiment create "title" --hypothesis H{NNN}` or `sci-tools.cjs experiment create "title"` (no hypothesis — exploratory)
   - Supports `--depends-on E001,E003` to declare experiment dependencies
   - Creates `E{NNN}-slug/` directory with experiment record from template
   - Sets state.json focus to E{NNN} via `sci-tools.cjs state update-focus E{NNN}`
   - Updates journal.json via `sci-tools.cjs journal add-row experiments`
   - Prompts: "Ready to /sci:discuss, /sci:plan, or /sci:run?"
   - **Multiple experiments can be active simultaneously** — this just creates a new one

7. **`workflows/design-experiment.md`** — Experiment design (orchestrates planner)
   - **CONTEXT.md handling (mirrors GSD plan-phase.md Step 4):**
     - Checks for CONTEXT.md in experiment directory
     - **If missing:** Uses AskUserQuestion: "No CONTEXT.md found for E{NNN}. Plans will use research and requirements only — your design preferences won't be included."
       - Option 1: "Continue without context" — Proceed to planner
       - Option 2: "Run discuss first" — Display `/sci:discuss E{NNN}` and exit workflow
     - **If `workflow.discussion: false` in config or `--no-discuss` flag:** Skips the prompt, proceeds directly
   - Steps: load hypothesis context + CONTEXT.md (if exists), spawn sci-planner, review plan (spawn sci-plan-checker), revision loop (max 2)
   - **On plan-checker rejection after max revisions:** Enter discussion mode — ask user what's wrong, update CONTEXT.md, re-plan
   - Present approved plan for user confirmation
   - Clear instruction: "After plan approval, `/clear` then `/sci:run E{NNN}`"

8. **`workflows/run-experiment.md`** — Experiment execution (orchestrates executor)
   - **`--dry-run` mode:** If flag passed, run validation checks only (paths, dependencies, plan completeness, parameters) and return pass/fail report without executing
   - **Dependency check:** Load experiment's `depends_on` list. If any dependency is not `complete`, block execution and display incomplete dependencies with options: "Wait" / "Run anyway (override)" / "Remove dependency"
   - **Partial result cleanup:** If previous FAILURE.md exists, move partial results to `.failed-run-{timestamp}/` subdirectory (unless `--keep-partial` flag)
   - Steps: load plan, check dependencies, update status to `running` via `sci-tools.cjs`, create `results_path/{E_ID}-slug/` directory, spawn sci-executor
   - Executor saves summary artifacts to `config.results_path/{E_ID}-slug/`
   - Executor updates experiment record with result paths
   - Updates journal.json experiment status
   - **On failure:** (see Failure Recovery section below)
   - Clear instruction after success: "/clear then /sci:analyze E{NNN}"

9. **`workflows/pause-session.md`** — Session state capture
   - Steps: ask about current mental model, update state.json via `sci-tools.cjs`, commit

10. **`workflows/switch-experiment.md`** — Change active experiment
    - Updates state.json focus via `sci-tools.cjs state update-focus E{NNN}`
    - Shows new experiment's current status and next actions

11. **`workflows/compare-experiments.md`** — Side-by-side comparison
    - Loads multiple experiment records and their analysis results
    - Presents tabular comparison of parameters, metrics, outcomes
    - Can generate comparison plots if analysis artifacts exist

12. **`workflows/borrow-results.md`** — Cross-experiment result reference
    - Creates `BORROWED.md` in target experiment documenting:
      - Source experiment ID and path reference string (NOT symlink)
      - Which specific results are being referenced
      - Why (justification for cross-reference)
    - Stores path as reference string, not symlink (cross-platform safe)
    - Preserves reproducibility chain

#### 2c. References

13. **`references/scientific-method.md`** — Core philosophy
    - Hypothesis testing principles
    - Evidence standards (what counts as support/refutation)
    - Quantitative criteria for scientific claims
    - How to handle inconclusive results

#### 2d. Skills (created via `/skill-creator:skill-creator`)

After all above files exist, create these skills:
- `/sci:discuss` → `workflows/discuss-intent.md`
- `/sci:hypothesize` → `workflows/form-hypothesis.md`
- `/sci:experiment` → `workflows/create-experiment.md`
- `/sci:plan` → `workflows/design-experiment.md`
- `/sci:run` → `workflows/run-experiment.md`
- `/sci:pause` → `workflows/pause-session.md`
- `/sci:switch` → `workflows/switch-experiment.md`
- `/sci:compare` → `workflows/compare-experiments.md`
- `/sci:borrow` → `workflows/borrow-results.md`
- `/sci:quick` → `workflows/quick-task.md`

#### 2e. Quick Task Infrastructure

14. **`bin/lib/quick.cjs`** — Quick task state operations
    - `quickInit(description)` — Scans `.research/quick/` for max number, generates next number + slug, returns JSON with `next_num`, `slug`, `date`, `task_dir`, model profiles, `project_initialized`
    - `quickRecord(taskData)` — Appends task to `state.json` `quick_tasks` array. **If array exceeds 15 entries, archives oldest completed tasks to `.research/quick/quick-tasks-archive.json`** and increments `archived_quick_tasks_count`.
    - `quickList(includeArchived)` — Returns quick tasks from `state.json`. If `--all` flag, also reads `.research/quick/quick-tasks-archive.json`.
    - `quickUpdate(num, updates)` — Updates a quick task entry (e.g., add verification status)

15. **`workflows/quick-task.md`** — Quick task orchestration (see "Quick Tasks" section above for full specification)

16. **Update `bin/sci-tools.cjs`** — Add `quick` command group routing to `quick.cjs`

17. **Update `templates/state.json`** — Add `"quick_tasks": []` field

18. **Update `bin/lib/render.cjs`** — `renderState()` includes "Quick Tasks Completed" table from `state.json` `quick_tasks` array

19. **Update `install.sh`** — Create `.research/quick/` directory during installation

---

### Phase 3: Experiment Lifecycle — Analysis, Interpretation & Writeup

**Goal:** Complete the experiment lifecycle feedback loop. After execution (Phase 2), experiments proceed through analysis (`analyzed` status), interpretation (`interpreting` → `complete`), and closing. Deliverables get generated. After this phase, the full lifecycle works end-to-end: create → plan → run → analyze → interpret → close.

**Files:**

#### 3a. Workflows

1. **`workflows/analyze-results.md`** — Analysis only
   - Steps:
     1. Verify experiment is in `running` status (or `analyzed` for re-analysis)
     2. Load experiment record and result files from `results_path`
     3. **Validate results_path exists.** If stale, use glob to search for relocated files by filename pattern; if not found, prompt user for new path
     4. Run appropriate analysis — statistics, rates, error norms, visualization
     5. Save analysis artifacts (plots, tables, computed metrics) to experiment's `analysis/` subdirectory within `results_path`
     6. Update experiment record with analysis section and artifact paths
     7. Update experiment status to `analyzed` on success, leave as `running` on failure
   - Can be re-run after fixing analysis bugs without affecting interpretation (status stays `analyzed`)
   - Clear instruction: "/sci:interpret E{NNN} when ready to evaluate hypothesis"

2. **`workflows/interpret-results.md`** — Interpretation only
   - Steps:
     1. Update experiment status to `interpreting` via `sci-tools.cjs experiment update-status E{NNN} interpreting`
     2. Load experiment's analysis results (requires analysis to have run — checks for analysis artifacts)
     3. Load hypothesis + all linked experiments (skip if hypothesis is null/exploratory)
     4. Evaluate evidence against predictions and falsification criteria
     5. Update hypothesis status (supported/refuted/inconclusive) via `sci-tools.cjs` (skip if exploratory)
     6. Create finding record F{NNN} via `sci-tools.cjs journal next-id F`
     7. Identify new questions raised by findings
     8. Update journal.json with finding and any new questions
   - **Does NOT run analysis** — reads whatever `/sci:analyze` produced

3. **`workflows/close-experiment.md`** — Mark experiment complete
   - Verifies analysis and interpretation have been done
   - Updates experiment status to `complete` via `sci-tools.cjs`
   - journal.json updated

4. **`workflows/generate-writeup.md`** — Writeup orchestration
   - Sub-modes: `figure` (matplotlib/publication-ready), `table` (LaTeX), `section` (paper draft)
   - Steps: identify scope (which findings/experiments), load data from `results_path`, generate artifact, save to project writeups directory
   - Generates artifacts with reproducibility info (which experiment, what parameters)

#### 3b. References

5. **`references/context-clearing.md`** — When to /clear
   - Clear before: `/sci:run` (executor needs fresh context), heavy implementation work
   - Do NOT clear during: research, discussing, hypothesizing, analyzing, interpreting, natural conversation
   - Pattern diagram with clear points marked

6. **`references/journal-protocol.md`** — How to manage the journal
   - All mutations go through `sci-tools.cjs` (never direct Edit of journal.json or JOURNAL.md)
   - ID generation: `sci-tools.cjs journal next-id {prefix}`
   - Journal updates: `sci-tools.cjs journal add-row {table} {data}`
   - Status updates: `sci-tools.cjs journal update-status {id} {status}`
   - State updates: `sci-tools.cjs state {command}`
   - JOURNAL.md and STATE.md are generated on demand via `sci-tools.cjs render` — never edit directly
   - Linking entries (hypothesis -> question, experiment -> hypothesis, finding -> experiment)

#### 3c. Skills (created via `/skill-creator:skill-creator`)

After all above files exist, create these skills:
- `/sci:analyze` → `workflows/analyze-results.md`
- `/sci:interpret` → `workflows/interpret-results.md`
- `/sci:close` → `workflows/close-experiment.md`
- `/sci:writeup` → `workflows/generate-writeup.md`

---

### Phase 4: Supporting Agents & Infrastructure

**Goal:** Debugger, codebase mapper, project researcher, and synthesizer agents. Installation script. Toolkit discovery system.

**Files:**

#### 4a. Agents

1. **`agents/sci-debugger.md`** — Scientific-method debugging
   - Pattern source: `gsd-debugger.md`
   - Debug files at `.research/debug/` (not `.planning/debug/`)
   - **Domain-agnostic:** No built-in assumptions about specific numerical methods. Instead:
     - Runs `sci-tools.cjs toolkit list` to discover installed toolkits
     - Reads toolkit diagnostics files for domain-specific investigation techniques
     - Reads project CLAUDE.md for project conventions
     - Reads `.research/project-research/SUMMARY.md` for domain context
   - Generic investigation techniques: parameter variation, input simplification, comparison to known solution, differential debugging
   - Hypothesis testing emphasizes quantitative predictions ("if X is the cause, changing Y should produce Z")

2. **`agents/sci-codebase-mapper.md`** — Project structure mapping
   - Pattern source: `gsd-codebase-mapper.md`
   - **Domain-agnostic focus areas:** code (architecture, modules, entry points), methods (algorithms, computational patterns), data (I/O, results, caching), concerns (issues, tech debt, fragile areas)
   - Writes to `.research/codebase/`

3. **`agents/sci-project-researcher.md`** — Domain research at init and on-demand
   - Pattern source: `gsd-project-researcher.md`
   - **Domain-agnostic:** Researches whatever topics the user specifies
   - Topics are user-provided at init time (not hardcoded research dimensions)
   - Outputs to `.research/project-research/`
   - Each researcher spawned with project context (CLAUDE.md, toolkit) to learn the domain
   - **Init research** creates per-topic files (e.g., `FINITE_ELEMENTS.md`). **Ongoing `/sci:research`** appends to `RESEARCH_LOG.md` with tags.

4. **`agents/sci-research-synthesizer.md`** — Synthesize parallel research
   - Pattern source: `gsd-research-synthesizer.md`
   - **Mirrors GSD pattern:** reads all researcher outputs, creates SUMMARY.md
   - Spawned after all researchers complete (sequential dependency)
   - Re-run whenever research files are significantly updated

#### 4b. Workflows

5. **`workflows/map-codebase.md`** — Codebase mapping orchestration
   - Pattern source: `gsd map-codebase.md`
   - Spawns 4 parallel sci-codebase-mapper agents (code, methods, data, concerns)
   - Each agent writes documents directly (orchestrator receives confirmation only)

#### 4c. Toolkit Discovery System

6. **Toolkit MANIFEST.json pattern** — Added to `sci-tools.cjs toolkit` commands:
   - `sci-tools.cjs toolkit list` — Lists installed toolkits from `.research/toolkits/MANIFEST.json`
   - `sci-tools.cjs toolkit load {name}` — Returns TOOLKIT.md path for agent consumption
   - `sci-tools.cjs toolkit install {name} --source {path}` — Copies toolkit, validates structure and content, updates MANIFEST.json
   - `sci-tools.cjs toolkit validate {name}` — Checks required files exist AND validates content is non-empty/well-formed (TOOLKIT.md, vocabulary.md, methods.md)

   **MANIFEST.json format:**
   ```json
   {
     "active_toolkits": ["pde-inverse"],
     "toolkits": {
       "pde-inverse": {
         "path": "pde-inverse/",
         "index": "TOOLKIT.md",
         "provides": ["vocabulary", "methods", "diagnostics", "templates"]
       }
     }
   }
   ```

   Agents discover toolkits via `sci-tools.cjs toolkit list` — no implicit scanning.

7. **`toolkits/README.md`** — How to create toolkits
   - Required structure: TOOLKIT.md (index), vocabulary.md, methods.md
   - Optional: diagnostics.md, templates/ directory
   - How to install: `sci-tools.cjs toolkit install {name} --source {path}`

#### 4d. Installation

8. **`install.sh`** — Installation script
   - **NEVER touches CLAUDE.md** — mirrors GSD's installation pattern
   - Copies agents/ → target `.claude/agents/`
   - Copies skills/ → target `.claude/commands/sci/`
   - Copies workflows/ → target `.claude/sciai/workflows/`
   - Copies templates/ → target `.claude/sciai/templates/`
   - Copies references/ → target `.claude/sciai/references/`
   - Copies bin/ → target `.claude/sciai/bin/`
   - Creates target `.research/` with subdirectories (questions/, hypotheses/, experiments/, findings/, quick/, debug/, codebase/, project-research/, toolkits/)
   - Initializes journal.json, state.json, config.json from templates
   - **Idempotent:** Tracks installed files via `.claude/sci-file-manifest.json` with SHA256 hashes (pattern: GSD's `gsd-file-manifest.json`)
   - Optional: `--toolkit {name}` copies toolkit to `.research/toolkits/` and creates MANIFEST.json

9. **`README.md`** — Framework documentation

10. **`hooks/sci-statusline.js`** — Status line showing active experiment/hypothesis

---

## Experiment Failure Recovery

When `/sci:run` fails (executor encounters unrecoverable error):

### What happens automatically
1. Experiment status set to `failed` via `sci-tools.cjs experiment update-status E{NNN} failed`
2. journal.json updated
3. **`FAILURE.md` written to experiment directory** containing:
   - Timestamp
   - Which plan task was executing when failure occurred
   - Error message / stack trace / last output
   - State of partial results (what files were written before failure)
   - Executor's assessment of root cause (if determinable)
   - Suggested recovery paths

### What the user sees
```
Experiment E003 failed during task 3 of 5.

FAILURE.md written to .research/experiments/E003-noise-test/FAILURE.md

Recovery options:
  /sci:research "why does solver diverge with high noise"   # Investigate
  /sci:discuss E003                                          # Re-discuss approach
  /sci:plan E003 --replan                                    # New plan (old → PLAN-v1.md)
  # Or: explain the fix, then /sci:run E003                  # Retry
```

### Partial results
- Results written to `results_path` before failure are preserved in place
- FAILURE.md documents which results are partial vs complete, with per-file status (`complete`, `partial`, `not_started`)
- **Cleanup on re-run:** When `/sci:run E{NNN}` is invoked after a failure:
  1. Detect previous FAILURE.md in experiment directory
  2. Move partial results to `results_path/{E_ID}-slug/.failed-run-{timestamp}/` (preserves for debugging)
  3. Log cleanup action in FAILURE.md history section
  4. Start fresh execution (no resume mid-plan)
  5. If `--keep-partial` flag is passed, skip cleanup and let the plan check for existing results

---

## `.research/` Directory Structure

```
.research/
├── journal.json                 # Source of truth — structured entity index
├── state.json                   # Source of truth — session state
├── PROJECT.md                   # Project vision, domain, results location
├── config.json                  # Framework settings
├── JOURNAL.md                   # On-demand view (generated via `sci-tools.cjs render journal`)
├── STATE.md                     # On-demand view (generated via `sci-tools.cjs render state`)
│
├── questions/                   # Q001-slug.md, Q002-slug.md, ...
├── hypotheses/                  # H001-slug.md, H002-slug.md, ...
├── experiments/                 # Each experiment is a directory
│   ├── E001-noise-robustness/
│   │   ├── E001.md              # Experiment record (always latest version)
│   │   ├── CONTEXT.md           # Discussion decisions (optional)
│   │   ├── PLAN.md              # Execution plan (always latest version)
│   │   ├── FAILURE.md           # Failure log (if run failed, latest only)
│   │   ├── BORROWED.md          # Cross-references from other experiments (optional)
│   │   └── history/             # Previous versions (auto-created on re-run/replan)
│   │       ├── E001-v1.md       # Previous experiment record
│   │       ├── PLAN-v1.md       # Previous plan version
│   │       └── FAILURE-v1.md    # Previous failure log
│   └── E002-baseline-comparison/
│       └── ...
├── findings/                    # F001-slug.md, F002-slug.md, ...
│
├── quick/                       # Quick task artifacts (outside experiments)
│   ├── 001-fix-plotting-bug/
│   └── 002-refactor-solver-util/
├── debug/                       # Debug session files
├── codebase/                    # Codebase mapping output
├── project-research/            # Domain research (living documents, grow over time)
│   ├── RESEARCH_LOG.md          # Append log — all /sci:research findings (tagged entries)
│   ├── {USER_TOPIC_1}.md        # e.g., FINITE_ELEMENTS.md (user-specified at init)
│   ├── {USER_TOPIC_2}.md        # e.g., ELECTROCHEMISTRY.md
│   ├── ARCHITECTURE.md          # Always included (codebase architecture research)
│   └── SUMMARY.md               # Synthesized overview (re-generated as research grows)
│
└── toolkits/                    # Domain plugins
    ├── MANIFEST.json            # Toolkit registry
    └── pde-inverse/             # Example toolkit (installed separately)
        ├── TOOLKIT.md
        ├── vocabulary.md
        ├── methods.md
        ├── diagnostics.md
        └── templates/
```

**`.research/` contains ONLY Claude's research reference material.** No user code, no data files, no scripts, no results. Claude's summary artifacts (analysis CSVs, plots, computed metrics) live in the **user's repo** at `config.results_path/{E_ID}-slug/` (e.g., `StudyResults/E001-noise-test/`). Raw experimental data lives wherever the user specifies. Experiment records contain path references to both, but SciAi only manages the summary artifact directories.

---

## Key Design Details

### Agent Definition Format
All agents use the same format as GSD (YAML frontmatter + markdown body with XML tags):

```yaml
---
name: sci-{name}
description: {one-line}
tools: {comma-separated tool list}
color: {terminal color}
---

<role>...</role>
<project_context>...</project_context>
<execution_flow>...</execution_flow>
<success_criteria>...</success_criteria>
```

### State Management via `sci-tools.cjs`
All state mutations go through the CLI tool. Agents and workflows call it via Bash:

```bash
# ID generation (max-ID scan, not file count)
node sci-tools.cjs journal next-id Q          # → Q004
node sci-tools.cjs journal next-id E          # → E012

# Journal operations (reads/writes journal.json)
node sci-tools.cjs journal add-row experiments '{"id":"E001","title":"...","status":"created"}'
node sci-tools.cjs journal update-status E001 running
node sci-tools.cjs journal status             # Active entities only

# State operations (reads/writes state.json)
node sci-tools.cjs state update-focus E003
node sci-tools.cjs state record-session --stopped-at "Analyzing E001 results"
node sci-tools.cjs state get "active_experiment"

# Render human-readable markdown views (on demand)
node sci-tools.cjs render journal             # Generate JOURNAL.md
node sci-tools.cjs render journal --all       # Include completed entities
node sci-tools.cjs render state               # Generate STATE.md
node sci-tools.cjs render all                 # Generate both

# Experiment operations
node sci-tools.cjs experiment create "noise robustness" --hypothesis H002
node sci-tools.cjs experiment create "exploratory test"  # No hypothesis (exploratory)
node sci-tools.cjs experiment create "follow-up" --hypothesis H003 --depends-on E001,E002
node sci-tools.cjs experiment list --active
node sci-tools.cjs experiment update-status E001 complete
node sci-tools.cjs experiment update-deps E001 --depends-on E003,E005  # Update dependencies (validates cycles)

# Toolkit operations
node sci-tools.cjs toolkit list
node sci-tools.cjs toolkit load pde-inverse   # Returns TOOLKIT.md path

# Doctor (cross-reference validation)
node sci-tools.cjs doctor                     # Run all checks
node sci-tools.cjs doctor --quick             # Lightweight check (journal/file drift + status only)
node sci-tools.cjs doctor --fix               # Auto-fix safe issues, prompt for others

# Research log operations
node sci-tools.cjs research append '{"query":"...","tags":["opt","convergence"],"findings":"..."}'
node sci-tools.cjs research search --tag optimization
node sci-tools.cjs research list              # Show all entries (most recent first)

# Quick task operations (outside experiment lifecycle)
node sci-tools.cjs quick init "fix plotting bug"  # → { next_num, slug, task_dir, ... }
node sci-tools.cjs quick record '{"num":"001","slug":"fix-bug","description":"...","commit":"abc123"}'
node sci-tools.cjs quick list                     # Show all quick tasks
node sci-tools.cjs quick update 001 '{"verified":"passed"}'
```

### Discussion Phase Pattern (Optional — mirrors GSD discuss-phase)
The `/sci:discuss E{NNN}` command clarifies intent before planning.

**Skip paths:**
- `--no-discuss` flag on `/sci:plan` always skips
- `workflow.discussion: false` in config.json disables prompting
- If user simply doesn't run `/sci:discuss`, the design-experiment workflow explicitly asks (mirrors GSD plan-phase.md Step 4)

**Explicit CONTEXT.md check (from GSD):**
When `/sci:plan E{NNN}` is invoked and no CONTEXT.md exists:
- AskUserQuestion: "No CONTEXT.md found. Plans will use research only — your design preferences won't be included."
  - "Continue without context" → Proceed to planner
  - "Run discuss first" → Display `/sci:discuss E{NNN}` and exit

**Flow:** User describes intent → Claude identifies gray areas → presents as AskUserQuestion (multiSelect) → user picks which to discuss → 4 questions per area → check "more or next?" → write CONTEXT.md → suggest `/sci:plan E{NNN}` with `/clear`

**CONTEXT.md structure:**
```markdown
<decisions>
### Locked Decisions
- Use L-BFGS-B optimizer (not CG)
- Test noise levels 0%, 1%, 2%, 5%
### Claude's Discretion
- Choice of convergence tolerance
- Plot styling
</decisions>
<deferred>
- Try Bayesian inference approach → new Q
</deferred>
```

### Plan-Checker Rejection Recovery
When the plan-checker rejects a plan and max revisions (2) are exceeded:
1. **Do NOT proceed with a flawed plan**
2. Enter discussion mode: ask the user what constraints were missing or what's wrong
3. Update/create CONTEXT.md with the new decisions
4. Re-invoke the planner with updated context
5. This ensures plans always meet quality standards before execution

### Experiment Lifecycle (Like GSD Milestone)
Each experiment is an independent unit with its own directory, plan, and results:

```
/sci:experiment "test noise robustness"    # Create E001 (with or without hypothesis)
/sci:discuss E001                          # Optional: clarify intent
/sci:plan E001                             # Design plan (spawns planner + checker)
/clear
/sci:run E001                              # Execute (spawns executor)
/clear
/sci:analyze E001                          # Statistics, plots, metrics
/sci:interpret E001                        # Evaluate hypothesis, create finding
/sci:close E001                            # Mark complete
```

**Concurrent experiments:**
```
/sci:experiment "noise robustness"         # Creates E001, sets focus
/sci:experiment "baseline comparison"      # Creates E002, sets focus
/sci:switch E001                           # Switch focus back to E001
/sci:status                                # See both experiments' status
/sci:borrow E002 --from E001              # Reference E001 results in E002
/sci:compare E001 E002                     # Side-by-side comparison
```

### Researcher Invocation (Explicit Only)
The `sci-researcher` agent is **never auto-invoked**. It runs only when:
- User runs `/sci:research "question"`
- User explicitly says "research this", "do a literature search", "search for papers on", "look this up"

No keyword matching on casual conversation. No CLAUDE.md integration needed.

**Research accumulates:** Each `/sci:research` call appends findings to `.research/project-research/RESEARCH_LOG.md` as tagged entries. Over time, the project's domain knowledge base grows organically through user-driven research. Use `sci-tools.cjs research search --tag {tag}` to filter by topic.

### Data Separation
| Location | Contents |
|----------|----------|
| `.research/` | SciAi framework state ONLY: journal.json, state.json, config.json, question/hypothesis/experiment/finding records, CONTEXT.md, PLAN.md, FAILURE.md files, project-research reference docs (including RESEARCH_LOG.md), toolkit definitions, codebase maps, debug sessions, on-demand markdown views (JOURNAL.md, STATE.md) |
| User's repo (`config.results_path/{E_ID}-slug/`) | Claude's **summary artifacts** per experiment: analysis CSVs, plots, computed metrics, generated tables. Organized per-experiment in subdirectories. |
| User-specified locations | Raw experimental data (simulation outputs, measurement files, etc.) — experiment records reference these paths but SciAi does not manage them |

Experiment records store per-experiment `results_path` pointing to `config.results_path/{E_ID}-slug/`. Agents write summary artifacts there, framework state in `.research/`. Raw data paths are recorded in the experiment record but managed by the user.

### Stale Path Recovery
When an agent or workflow encounters a `results_path` that doesn't exist:
1. Run `sci-tools.cjs doctor` stale-path check for that specific path
2. Use glob to search for relocated files by filename pattern in `config.results_path` and common project directories
3. If found: update the experiment record with the new path, inform user
4. If not found: prompt user with "Results path X no longer exists. Where did the files move?"
5. User provides new path → experiment record updated

### Experiment Record Versioning
When an experiment is **replanned** (`failed → designed`) or **re-run after analysis** (`analyzed → running`), previous records are preserved:
- Previous experiment record snapshot saved to `.research/experiments/E{NNN}-slug/history/E{NNN}-v{N}.md`
- Previous PLAN.md saved as `history/PLAN-v{N}.md`
- Previous FAILURE.md (if any) saved as `history/FAILURE-v{N}.md`
- **Version number stored in experiment record frontmatter as `version_counter` (integer, starts at 1).** Incremented atomically on each replan or analysis-triggered re-run — no directory scanning needed. This prevents silent version numbering breaks if history files are manually deleted or renamed.
- Current files are always the latest version — history is for audit trail only

**When versioning does NOT apply:**
- `failed → running` (retry): The plan and experiment record are unchanged — the user fixed external issues (bugs, missing deps) and is retrying the same plan. No version increment, no history snapshot. Partial results are cleaned up per the Failure Recovery protocol.

### Experiment Dependencies (Pattern: GSD Phase Dependencies)
Experiments can declare dependencies on other experiments, following GSD's `**Depends on:**` pattern:
- **Declaration:** Experiment record frontmatter includes `depends_on: [E001, E003]` (list of experiment IDs, or `null`)
- **Enforcement:** `run-experiment.md` workflow checks dependency status before spawning executor:
  1. Load all experiments listed in `depends_on`
  2. If any are not `complete`: block execution, display which dependencies are incomplete
  3. Offer options: "Wait for dependencies" / "Run anyway (override)" / "Remove dependency"
- **CLI support:** `sci-tools.cjs experiment create "title" --depends-on E001,E003` and `sci-tools.cjs experiment update-deps E001 --depends-on E003,E005`
- **Creation-time validation:** `experiment.cjs` validates the dependency graph when `--depends-on` is specified — rejects circular dependencies and references to nonexistent experiments immediately, before creating the experiment record
- **Update-time validation:** `experimentUpdateDependency` performs the same full graph walk when dependencies are modified post-creation — prevents cycles introduced after initial creation
- **Doctor check:** `doctor.cjs` also validates dependency references as a safety net (detects cycles introduced by manual file edits that bypass CLI validation)

### Automatic Health Checks
Lightweight doctor checks run automatically during:
- **`/sci:resume`** — Runs `sci-tools.cjs doctor --quick` (checks journal/file drift and status inconsistency only). If issues found, displays summary and offers `/sci:doctor --fix`.
- **`/sci:status`** — Runs same `--quick` check, appends issue count to status output if any found.
- **Full doctor** (`sci-tools.cjs doctor`) remains user-invoked for complete cross-reference validation.

### Dry-Run Mode
`/sci:run E{NNN} --dry-run` validates experiment readiness without executing:
1. **Path validation:** Checks `results_path` parent exists and is writable
2. **Dependency check:** Verifies all `depends_on` experiments are `complete`
3. **Plan completeness:** Validates PLAN.md exists and all referenced files/modules exist
4. **Parameter validation:** Checks all plan parameters have concrete values (no placeholders)
5. **Resource estimate:** Reports estimated disk usage and computation scope
6. Returns pass/fail report with actionable fix suggestions for each failure

### Research Append Log
Research findings from `/sci:research` are stored in a structured append log rather than routed to individual topic files:
- **Location:** `.research/project-research/RESEARCH_LOG.md`
- **Format:** Each entry is a timestamped, tagged append:
  ```markdown
  ## [2025-03-14] Query: "convergence rates for Newton's method"
  **Tags:** #optimization #convergence #numerical-methods
  **Source:** web search, project docs
  **Confidence:** high

  [Research findings here]

  ---
  ```
- **Tags** enable filtering: `sci-tools.cjs research search --tag optimization`
- **SUMMARY.md** is regenerated from the log + any existing topic files when research accumulates significantly
- Tags are free-form but the researcher agent suggests tags based on existing ones for consistency

### Context Clearing Pattern
```
[sci:resume] → natural conversation (research, discuss)
    → /sci:discuss E001 → capture decisions → CONTEXT.md
    → /sci:plan E001 → design plan
    → /clear → /sci:run E001 (executor agent)
    → /clear → /sci:analyze E001 (analysis)
    → /sci:interpret E001 (evaluation — same session as analyze is fine)
    → natural conversation continues (new questions)
    → /clear → next experiment cycle
```

### Domain-Agnostic Agent Design (Critical)
**All agents are domain-agnostic.** They contain no built-in knowledge about specific scientific domains.

Domain knowledge enters the system through:
1. **Project CLAUDE.md** — project-specific conventions and domain context
2. **Toolkits** (`.research/toolkits/`, discovered via `sci-tools.cjs toolkit list`) — domain vocabulary, methods, diagnostics
3. **Project research** (`.research/project-research/`) — domain context gathered at init and accumulated through `/sci:research` calls over time
4. **Discussion CONTEXT.md** — user decisions about the specific problem

Agents are instructed to: "Run `sci-tools.cjs toolkit list` to discover domain toolkits. If any exist, read their TOOLKIT.md. Also read project CLAUDE.md and `.research/project-research/SUMMARY.md` — these teach you the domain."

### Toolkit Plugin Format
```
.research/toolkits/{name}/
├── TOOLKIT.md      # Index (loaded by agents for domain context)
├── vocabulary.md   # Domain terms
├── methods.md      # Standard methods
├── diagnostics.md  # Common checks (optional)
└── templates/      # Experiment templates (optional)
```

Discovery via MANIFEST.json — no implicit scanning. Multiple toolkits supported. Validated on install via `sci-tools.cjs toolkit validate` (checks both file existence AND content validity).

---

## Critical Files to Reference During Implementation

These GSD files are the primary patterns to adapt:

| SciAi File | GSD Pattern Source | Path |
|---|---|---|
| `bin/sci-tools.cjs` | `gsd-tools.cjs` | `~/.claude/get-shit-done/bin/gsd-tools.cjs` |
| `bin/lib/state.cjs` | `state.cjs` | `~/.claude/get-shit-done/bin/lib/state.cjs` |
| `bin/lib/journal.cjs` | `roadmap.cjs` + `milestone.cjs` | `~/.claude/get-shit-done/bin/lib/roadmap.cjs` |
| `bin/lib/core.cjs` | `core.cjs` | `~/.claude/get-shit-done/bin/lib/core.cjs` |
| `agents/sci-researcher.md` | `gsd-phase-researcher.md` | `~/.claude/agents/gsd-phase-researcher.md` |
| `agents/sci-executor.md` | `gsd-executor.md` | `~/.claude/agents/gsd-executor.md` |
| `agents/sci-planner.md` | `gsd-planner.md` (via planner-subagent-prompt) | `~/.claude/get-shit-done/templates/planner-subagent-prompt.md` |
| `agents/sci-debugger.md` | `gsd-debugger.md` | `~/.claude/agents/gsd-debugger.md` |
| `agents/sci-plan-checker.md` | `gsd-plan-checker.md` | `~/.claude/agents/gsd-plan-checker.md` |
| `workflows/discuss-intent.md` | `discuss-phase.md` | `~/.claude/get-shit-done/workflows/discuss-phase.md` |
| `references/questioning.md` | `questioning.md` | `~/.claude/get-shit-done/references/questioning.md` |
| `workflows/resume-session.md` | `resume-project.md` | `~/.claude/get-shit-done/workflows/resume-project.md` |
| `workflows/init-project.md` | `new-project.md` | `~/.claude/get-shit-done/workflows/new-project.md` |
| `workflows/run-experiment.md` | `execute-plan.md` | `~/.claude/get-shit-done/workflows/execute-plan.md` |
| `workflows/design-experiment.md` | `plan-phase.md` | `~/.claude/get-shit-done/workflows/plan-phase.md` |
| `templates/state.json` | `state.md` | `~/.claude/get-shit-done/templates/state.md` |
| `install.sh` | GSD install pattern | `~/.claude/get-shit-done/` structure |

---

## Verification

After each phase, verify by:

1. **Phase 1:** Run `node sciai/bin/sci-tools.cjs --help` to verify CLI works. Test `journal next-id`, `state get`, `experiment list` commands. Test `doctor` command with intentionally broken cross-references. Test `render journal` and `render state` commands. Test experiment status state machine (verify invalid transitions are rejected). Test circular dependency rejection at creation time. Run `ls -R sciai/` to confirm file tree. Read agent/command files to verify format. Test skills via `/sci:init` in a fresh session.

2. **Phase 2:** Install into current project (`bash sciai/install.sh .`), verify `.claude/agents/sci-*.md` exist, verify `.claude/commands/sci/*.md` exist, verify `.research/` directory created with templates. Test `/sci:experiment`, `/sci:plan`, `/sci:run` lifecycle. Test failure recovery (FAILURE.md generation). Test plan-checker rejection → discussion mode flow. Test `/sci:quick "test task"` creates `.research/quick/001-test-task/`, runs planner + executor, updates `state.json` quick_tasks, and commits. Test `--discuss` and `--full` flags. Test quick task archival (create >15 tasks, verify oldest are archived to `quick-tasks-archive.json`).

3. **Phase 3:** Test full cycle: create experiment → run → analyze (verify status becomes `analyzed`) → interpret → close. Verify finding created, hypothesis updated, journal.json reflects changes. Test stale path recovery in analyze workflow. Verify `version_counter` increments on re-run.

4. **Phase 4:** Verify `install.sh` is idempotent (run twice, no duplicates). Verify toolkit install + `sci-tools.cjs toolkit list` + content validation. Verify codebase mapping produces `.research/codebase/` files. Verify researcher agent can write to `.research/project-research/` but not to other locations.

5. **End-to-end:** In a fresh Claude session: `/sci:init` → `/sci:resume` → `/sci:experiment "test"` → `/sci:plan E001` → `/sci:run E001` → `/sci:analyze E001` → `/sci:interpret E001` → `/sci:close E001` → `/sci:status` → `node sci-tools.cjs doctor` → `node sci-tools.cjs render all`.

---

## Quick Tasks (Non-Experiment Ad-Hoc Work)

### Motivation

Not every task belongs in an experiment. Fixing a plotting bug, refactoring a utility, updating documentation, or running a one-off computation shouldn't require creating an experiment record, hypothesis, or journal entry. `/sci:quick` provides the same framework guarantees (atomic commits, state tracking, optional plan-checking) on a shorter path.

### How It Differs from Experiments

| Aspect | Experiment (`/sci:experiment`) | Quick Task (`/sci:quick`) |
|--------|-------------------------------|--------------------------|
| Tracked in | `journal.json` + experiment record | `state.json` quick_tasks array only |
| Directory | `.research/experiments/E{NNN}-slug/` | `.research/quick/{NNN}-slug/` |
| Requires | Hypothesis (optional), plan, analysis, interpretation | Just a description |
| Lifecycle | created → designed → running → analyzed → interpreting → complete | planned → executed → done |
| Purpose | Scientific investigation with evidence trail | Ad-hoc engineering/maintenance work |
| Journal entry | Yes (experiment + optional finding) | No |
| Results path | `config.results_path/{E_ID}-slug/` | N/A (artifacts stay in task dir) |

### Feature Specification

#### Flags (Composable)

- **Default (no flags):** Fastest path — skips discussion, plan-checking, verification. Use when you know exactly what to do.
- **`--discuss`:** Lightweight discussion phase before planning. Surfaces 2-4 gray areas, captures decisions in CONTEXT.md.
- **`--full`:** Enables plan-checking (max 2 iterations) and post-execution verification.
- **`--discuss --full`:** All three phases combined.

#### Directory Structure

```
.research/quick/
├── 001-fix-plotting-bug/
│   ├── 001-PLAN.md
│   ├── 001-SUMMARY.md
│   ├── 001-CONTEXT.md          (if --discuss)
│   └── 001-VERIFICATION.md    (if --full)
├── 002-refactor-solver-util/
└── ...
```

#### State Tracking

Quick tasks are tracked in `state.json` under a `quick_tasks` array (NOT in `journal.json` — they are not scientific entities):

```json
{
  "quick_tasks": [
    {
      "num": "001",
      "slug": "fix-plotting-bug",
      "description": "Fix plotting bug in IV curve overlay",
      "date": "2025-03-14",
      "commit": "abc1234",
      "status": "done",
      "verified": null
    }
  ],
  "archived_quick_tasks_count": 0
}
```

When `--full` is used, `verified` is set to `"passed"`, `"needs_review"`, or `"gaps_found"`.

**Archival:** When `quick_tasks` exceeds 15 entries, the oldest completed tasks are moved to `.research/quick/quick-tasks-archive.json` (append-only archive file). `state.json` retains only the 15 most recent tasks to keep session state lightweight. `archived_quick_tasks_count` tracks how many have been archived. `sci-tools.cjs quick list --all` reads both active and archived tasks.

`sci-tools.cjs render state` includes a "Quick Tasks Completed" section rendered from the active quick_tasks array.

#### CLI Tool Additions (`sci-tools.cjs`)

New commands under the `quick` group:

```bash
# Initialize quick task (generates next number, slug, creates directory)
node sci-tools.cjs quick init "task description"
# → Returns JSON: { next_num, slug, date, task_dir, ... }

# Record completed quick task in state.json
node sci-tools.cjs quick record '{"num":"001","slug":"fix-bug","description":"...","date":"...","commit":"abc123"}'
# → Appends to state.json quick_tasks (archives oldest if >15)

# List quick tasks
node sci-tools.cjs quick list                     # Show active quick tasks (up to 15)
node sci-tools.cjs quick list --all               # Include archived tasks

# Update quick task (e.g., add verification status)
node sci-tools.cjs quick update 001 '{"verified":"passed"}'
# → Updates entry in state.json
```

#### Workflow: `workflows/quick-task.md`

**Step 1: Parse arguments and get task description**

Parse `$ARGUMENTS` for `--full`, `--discuss` flags. Remaining text is `$DESCRIPTION`. If empty, prompt via AskUserQuestion.

Display banner based on active flags:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 SCI ► QUICK TASK
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Step 2: Initialize**

```bash
INIT=$(node "$SCIAI_BIN/sci-tools.cjs" quick init "$DESCRIPTION")
```

Parse JSON for: `next_num`, `slug`, `date`, `task_dir`, `planner_model`, `executor_model`, `checker_model`, `project_initialized`.

If `project_initialized` is false: error — run `/sci:init` first.

**Step 3: Create task directory**

```bash
mkdir -p "${task_dir}"
```

**Step 4: Discussion phase (only when `$DISCUSS_MODE`)**

Skip if not `$DISCUSS_MODE`.

- Identify 2-4 gray areas from `$DESCRIPTION` using domain-aware heuristics
- Present via AskUserQuestion (multiSelect) with "All clear" escape
- For each selected area: 1-2 focused questions with concrete options + "You decide"
- Write `${task_dir}/${next_num}-CONTEXT.md` with `<decisions>` structure
- Max 2 questions per area — lightweight, not a deep dive

**Step 5: Spawn planner (quick mode)**

Spawn `sci-planner` with:
- Mode: `quick` or `quick-full` (if `$FULL_MODE`)
- Files to read: `.research/PROJECT.md`, `./CLAUDE.md` (if exists), CONTEXT.md (if discuss mode)
- Constraints: single plan, 1-3 focused tasks, atomic and self-contained
- Output: `${task_dir}/${next_num}-PLAN.md`

**Step 5.5: Plan-checker loop (only when `$FULL_MODE`)**

Skip if not `$FULL_MODE`.

- Spawn `sci-plan-checker` with quick-mode dimensions (skip experiment/hypothesis checks)
- Check dimensions: task description coverage, task completeness, scope sanity, context compliance (if discuss)
- Revision loop: max 2 iterations. If exceeded, offer force-proceed or abort.

**Step 6: Spawn executor**

Spawn `sci-executor` with:
- Plan reference: `${task_dir}/${next_num}-PLAN.md`
- Files to read: `.research/PROJECT.md`, `./CLAUDE.md` (if exists)
- Constraints: execute all tasks, atomic commits, create `${next_num}-SUMMARY.md`, do NOT update journal.json
- Output: `${task_dir}/${next_num}-SUMMARY.md`

**Step 6.5: Verification (only when `$FULL_MODE`)**

Skip if not `$FULL_MODE`.

- Spawn verifier to check goal achievement against `$DESCRIPTION`
- Create `${task_dir}/${next_num}-VERIFICATION.md`
- Status: `passed`, `needs_review`, or `gaps_found`

**Step 7: Update state.json**

```bash
node "$SCIAI_BIN/sci-tools.cjs" quick record '{...}'
```

Records task in `state.json` quick_tasks array (archives oldest if >15 entries).

**Step 8: Final commit and completion**

Stage quick task artifacts + commit:
```bash
git add ${task_dir}/${next_num}-PLAN.md ${task_dir}/${next_num}-SUMMARY.md .research/state.json
# + CONTEXT.md if discuss, VERIFICATION.md if full
git commit -m "docs(quick-${next_num}): ${DESCRIPTION}"
```

Display completion:
```
SCI ► QUICK TASK COMPLETE

Quick Task ${next_num}: ${DESCRIPTION}

Summary: ${task_dir}/${next_num}-SUMMARY.md
Commit: ${commit_hash}

Ready for next task: /sci:quick
```

#### Skill: `skills/quick.md`

Created via `/skill-creator:skill-creator`:
- Name: `sci:quick`
- Description: Execute a quick task with SciAi guarantees (atomic commits, state tracking) but skip experiment lifecycle
- Argument-hint: `"[--full] [--discuss] <description>"`
- Execution context: `workflows/quick-task.md`
- Allowed tools: Read, Write, Edit, Glob, Grep, Bash, Task, AskUserQuestion

#### Validation Requirement

Quick mode requires an initialized SciAi project (`config.json` exists in `.research/`). It does NOT require an active experiment — that's the whole point.

### Build Phase Assignment

The quick task feature fits in **Phase 2** (Experiment Lifecycle) since it shares the planner and executor agents. Specifically:

**Phase 2 additions:**
- `bin/lib/quick.cjs` — Quick task init, record, list, update operations + archival logic
- Add `quick` command group to `bin/sci-tools.cjs` router
- `workflows/quick-task.md` — Quick task orchestration workflow
- `skills/quick.md` — Skill definition (created via `/skill-creator:skill-creator`)
- Update `templates/state.json` to include `"quick_tasks": []` and `"archived_quick_tasks_count": 0`
- Update `bin/lib/render.cjs` `renderState()` to include quick tasks table

### File Tree Addition

```
sciai/
├── ...
├── skills/
│   ├── ...
│   └── quick.md                    # Quick ad-hoc task (no experiment)
├── workflows/
│   ├── ...
│   └── quick-task.md               # Quick task orchestration
├── bin/
│   ├── sci-tools.cjs
│   └── lib/
│       ├── ...
│       └── quick.cjs               # Quick task CRUD + state operations
└── ...
```

### `.research/` Directory Addition

```
.research/
├── ...
└── quick/                          # Quick task artifacts (outside experiments)
    ├── 001-fix-plotting-bug/
    └── 002-refactor-solver-util/
```

---

## Separate Plan Files

The following are tracked as separate implementation plans in this directory:

- **`toolkit-pde-inverse-plan.md`** — PDE-inverse domain toolkit (to be created after framework is tested end-to-end)
