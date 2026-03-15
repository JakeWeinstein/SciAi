# Roadmap: SciAi Framework

## Overview

SciAi transforms Claude into a persistent, hypothesis-driven research partner. The build begins with a thorough design review stress-testing all major architectural decisions (JSON state, agent patterns, CLI structure, experiment state machine), then proceeds through per-subsystem implementation: CLI tool foundation, session/research workflows, experiment lifecycle core, analysis/interpretation/writeup, and finally supporting infrastructure (debugger, codebase mapper, toolkit plugins, installation). Each phase delivers a coherent, testable subsystem that builds on the previous.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [x] **Phase 1: Design Review** - Stress-test all major architectural decisions before committing to code (completed 2026-03-15)
- [ ] **Phase 2: CLI Tool and Templates** - Build the state mutation gateway and data scaffolding that everything depends on
- [ ] **Phase 3: Foundation Agents, Workflows, and Skills** - Deliver project init, session management, research, and status capabilities
- [ ] **Phase 4: Experiment Lifecycle Core** - Deliver the full experiment creation through execution pipeline
- [ ] **Phase 5: Analysis, Interpretation, and Writeup** - Complete the scientific method feedback loop
- [ ] **Phase 6: Supporting Infrastructure** - Deliver debugger, codebase mapping, toolkit plugins, and installation

## Phase Details

### Phase 1: Design Review
**Goal**: All major architectural decisions are stress-tested and finalized in design documents before any implementation begins
**Depends on**: Nothing (first phase)
**Requirements**: DSGN-01, DSGN-02, DSGN-03, DSGN-04, DSGN-05
**Success Criteria** (what must be TRUE):
  1. JSON schemas for journal.json, state.json, config.json, and experiment records are fully specified with types, valid values, and examples
  2. Agent architecture document defines the domain-agnostic design, toolkit discovery protocol, and agent-workflow-CLI interaction pattern with clear layer boundaries
  3. CLI tool structure document specifies command routing, lib module boundaries, atomic write implementation, and output format conventions
  4. Workflow patterns document defines orchestration flow, context clearing points, AskUserQuestion usage, agent spawning rules, and skill-workflow mapping
  5. Experiment state machine document contains a complete transition table, re-run/replan semantics, versioning triggers, dependency graph validation rules, and resolution of the created-to-running shortcut question
**Plans:** 5/5 plans complete

Plans:
- [ ] 01-01-PLAN.md — JSON Schemas design document (DSGN-01)
- [ ] 01-02-PLAN.md — CLI Structure design document (DSGN-03)
- [ ] 01-03-PLAN.md — Experiment State Machine design document (DSGN-05)
- [ ] 01-04-PLAN.md — Agent Architecture design document (DSGN-02)
- [ ] 01-05-PLAN.md — Workflow Patterns design document (DSGN-04)

### Phase 2: CLI Tool and Templates
**Goal**: A fully functional sci-tools.cjs CLI with all lib modules and templates exists, providing the state mutation gateway for all subsequent phases
**Depends on**: Phase 1
**Requirements**: CLI-01, CLI-02, CLI-03, CLI-04, CLI-05, CLI-06, CLI-07, CLI-08, CLI-09, CLI-10, TMPL-01, TMPL-02, TMPL-03, TMPL-04, TMPL-05, TMPL-06, TMPL-07, TMPL-08, INFR-03
**Success Criteria** (what must be TRUE):
  1. Running `node sci-tools.cjs` dispatches to all command groups (journal, state, experiment, config, toolkit, doctor, render, research, quick) and returns usage help
  2. Atomic writes work correctly -- interrupted writes do not corrupt JSON state files
  3. Experiment state machine enforces valid transitions and rejects invalid ones with clear error messages showing current state and valid transitions
  4. Doctor validates cross-references, detects orphaned refs, stale paths, status inconsistencies, and circular dependencies
  5. All 8 templates produce correctly structured files (JSON templates parse as valid JSON, markdown templates have valid YAML frontmatter)
**Plans**: TBD

Plans:
- [ ] 02-01: TBD
- [ ] 02-02: TBD
- [ ] 02-03: TBD

### Phase 3: Foundation Agents, Workflows, and Skills
**Goal**: Users can initialize a project, manage sessions (resume/pause), query research, and view status -- the basic operational loop works end-to-end
**Depends on**: Phase 2
**Requirements**: AGNT-01, AGNT-07, AGNT-08, WKFL-01, WKFL-02, WKFL-03, WKFL-04, WKFL-05, WKFL-06, SKIL-01, SKIL-02, SKIL-03, SKIL-04, SKIL-05, SKIL-06, REF-02
**Success Criteria** (what must be TRUE):
  1. User can run `/sci:init` and get a fully initialized `.research/` directory with PROJECT.md, journal.json, state.json, and config.json
  2. User can run `/sci:pause` to capture session state and `/sci:resume` to restore context with doctor validation, active experiments, and suggested next actions
  3. User can run `/sci:research` to spawn the research agent, get an answer, and see it appended to the research log
  4. User can run `/sci:status` to see experiment list, journal status, and doctor quick-check results
  5. The skill-to-workflow-to-agent-to-CLI chain works end-to-end (validates the full layered architecture)
**Plans**: TBD

Plans:
- [ ] 03-01: TBD
- [ ] 03-02: TBD
- [ ] 03-03: TBD

### Phase 4: Experiment Lifecycle Core
**Goal**: Users can create experiments, discuss intent, design plans, check plans, execute experiments, switch between concurrent experiments, and run quick tasks
**Depends on**: Phase 3
**Requirements**: AGNT-02, AGNT-03, AGNT-04, WKFL-07, WKFL-08, WKFL-09, WKFL-10, WKFL-11, WKFL-15, WKFL-19, SKIL-07, SKIL-08, SKIL-09, SKIL-10, SKIL-11, SKIL-15, SKIL-19, REF-01, REF-04
**Success Criteria** (what must be TRUE):
  1. User can create an experiment with `/sci:experiment`, optionally linking a hypothesis and dependencies, and see it tracked in the journal
  2. User can run `/sci:discuss` to produce CONTEXT.md with locked decisions, discretionary areas, and deferred items before planning
  3. User can run `/sci:plan` to design an experiment, have it checked by plan-checker (max 2 revisions, then discussion fallback), and produce a finalized PLAN.md
  4. User can run `/sci:run` to execute an experiment (with dependency validation, FAILURE.md on failure, partial result preservation, and --dry-run mode)
  5. User can switch between concurrent experiments with `/sci:switch` and run quick tasks with `/sci:quick` outside the experiment lifecycle
**Plans**: TBD

Plans:
- [ ] 04-01: TBD
- [ ] 04-02: TBD
- [ ] 04-03: TBD

### Phase 5: Analysis, Interpretation, and Writeup
**Goal**: Users can analyze results, interpret findings against hypotheses, close experiments, compare experiments, borrow cross-experiment results, and generate writeups -- completing the full scientific method loop
**Depends on**: Phase 4
**Requirements**: WKFL-12, WKFL-13, WKFL-14, WKFL-16, WKFL-17, WKFL-18, SKIL-12, SKIL-13, SKIL-14, SKIL-16, SKIL-17, SKIL-18, REF-03
**Success Criteria** (what must be TRUE):
  1. User can run `/sci:analyze` on a completed experiment to produce analysis artifacts and advance status to "analyzed"
  2. User can run `/sci:interpret` to evaluate evidence against the linked hypothesis, update hypothesis status (supported/refuted/inconclusive), and create a finding record
  3. User can run `/sci:close` to mark an experiment complete (only after analysis and interpretation are done)
  4. User can run `/sci:compare` to see side-by-side tabular comparison of multiple experiments
  5. User can run `/sci:writeup` to generate publication-ready figures, tables, or sections with reproducibility information
**Plans**: TBD

Plans:
- [ ] 05-01: TBD
- [ ] 05-02: TBD
- [ ] 05-03: TBD

### Phase 6: Supporting Infrastructure
**Goal**: The framework is installable, extensible via toolkit plugins, has scientific debugging support, codebase mapping, and is ready for end-to-end use by new projects
**Depends on**: Phase 5
**Requirements**: AGNT-05, AGNT-06, WKFL-20, SKIL-20, INFR-01, INFR-02, INFR-04, INFR-05, INFR-06
**Success Criteria** (what must be TRUE):
  1. Running `install.sh` in any project idempotently copies all framework files, creates `.research/` directories, writes SHA256 manifest, and never touches CLAUDE.md
  2. User can run `/sci:map` (or equivalent) to produce codebase mapping output covering code structure, methods, data, and concerns
  3. The debugger agent uses scientific-method debugging (hypothesize about causes, test systematically) and writes debug artifacts to `.research/debug/`
  4. Toolkit plugin system discovers toolkits via MANIFEST.json, and `sci-tools.cjs toolkit list/load/install/validate` commands work correctly
  5. Status line hook shows active experiment and hypothesis in the Claude Code interface
**Plans**: TBD

Plans:
- [ ] 06-01: TBD
- [ ] 06-02: TBD
- [ ] 06-03: TBD

## Progress

**Execution Order:**
Phases execute in numeric order: 1 -> 2 -> 3 -> 4 -> 5 -> 6

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Design Review | 5/5 | Complete   | 2026-03-15 |
| 2. CLI Tool and Templates | 0/? | Not started | - |
| 3. Foundation Agents, Workflows, and Skills | 0/? | Not started | - |
| 4. Experiment Lifecycle Core | 0/? | Not started | - |
| 5. Analysis, Interpretation, and Writeup | 0/? | Not started | - |
| 6. Supporting Infrastructure | 0/? | Not started | - |
