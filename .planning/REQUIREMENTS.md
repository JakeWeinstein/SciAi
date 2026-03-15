# Requirements: SciAi Framework

**Defined:** 2026-03-14
**Core Value:** Claude becomes a persistent, hypothesis-driven research partner — the full experiment lifecycle must work end-to-end with state that survives across sessions.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Design Review

- [x] **DSGN-01**: Design document analyzing JSON state architecture (schemas for journal.json, state.json, config.json, experiment records) with finalized schemas
- [x] **DSGN-02**: Design document analyzing agent architecture (domain-agnostic design, toolkit discovery protocol, agent-workflow-CLI interaction patterns)
- [x] **DSGN-03**: Design document analyzing CLI tool structure (command routing, lib module boundaries, atomic write implementation, output format)
- [x] **DSGN-04**: Design document analyzing workflow patterns (orchestration flow, context clearing points, AskUserQuestion usage, agent spawning, skill-workflow mapping)
- [x] **DSGN-05**: Design document analyzing experiment state machine (transition table, re-run/replan semantics, versioning triggers, dependency graph validation)

### CLI Tool

- [ ] **CLI-01**: `sci-tools.cjs` main router dispatches to command groups (journal, state, experiment, config, toolkit, doctor, research, render, quick)
- [ ] **CLI-02**: `core.cjs` provides atomicWriteJSON (write-to-temp-then-rename), nextId (max-ID scan), slugify, loadConfig, model profile resolution
- [ ] **CLI-03**: `state.cjs` provides stateGet, stateSet, stateUpdateFocus, stateRecordSession operations on state.json
- [ ] **CLI-04**: `journal.cjs` provides journalAddRow, journalUpdateStatus, journalStatus, journalList operations on journal.json
- [ ] **CLI-05**: `experiment.cjs` provides experimentCreate (with optional hypothesis and depends-on), experimentList, experimentUpdateStatus (enforces state machine), experimentUpdateDependency (validates cycles), experimentGet
- [ ] **CLI-06**: `config.cjs` provides loadConfig, saveConfig, getWorkflowToggle
- [ ] **CLI-07**: `render.cjs` provides renderJournal (active-only or all), renderState (includes quick tasks), renderAll — on-demand markdown generation from JSON
- [ ] **CLI-08**: `doctor.cjs` provides cross-reference validation (orphaned refs, stale paths, journal/file drift, status inconsistency, broken cross-refs, circular dependencies) with auto-fix and --quick mode
- [ ] **CLI-09**: `research.cjs` provides research append (timestamped, tagged entries), search by tag, list entries
- [ ] **CLI-10**: `quick.cjs` provides quickInit, quickRecord (with archival at 15 entries), quickList (with --all for archived), quickUpdate

### Templates

- [ ] **TMPL-01**: `config.json` template with version, model_profile, commit_docs, results_path, workflow toggles
- [ ] **TMPL-02**: `journal.json` template with empty questions/hypotheses/experiments/findings arrays
- [ ] **TMPL-03**: `state.json` template with status, active_experiment, last_updated, current_focus, session_context, open_threads, key_decisions, quick_tasks, archived_quick_tasks_count
- [ ] **TMPL-04**: `project.md` template with Project Description, Domain, Results Location, Key Decisions, Constraints
- [ ] **TMPL-05**: `question.md` template with YAML frontmatter (id, status, created, updated, related_hypotheses, related_experiments, tags)
- [ ] **TMPL-06**: `hypothesis.md` template with frontmatter (id, status [untested/testing/supported/refuted/inconclusive], question, experiments, findings, confidence) + CONTEXT section
- [ ] **TMPL-07**: `experiment.md` template with frontmatter (id, status, hypothesis [nullable], depends_on [nullable], plan_file, results_path, version_counter, tags) + sections for objective, method, parameters, baseline, success criteria, results, analysis, artifacts
- [ ] **TMPL-08**: `finding.md` template with frontmatter (id, hypotheses, experiments, questions_answered, confidence) + sections for summary, evidence, implications, next questions

### Agents

- [ ] **AGNT-01**: `sci-researcher.md` — on-demand research subagent with scoped write access to `.research/project-research/` only, search strategy (local → codebase → web), domain-agnostic with toolkit discovery
- [ ] **AGNT-02**: `sci-planner.md` — experiment/implementation plan designer, reads CONTEXT.md (locked decisions non-negotiable), references hypotheses, domain-agnostic with toolkit discovery
- [ ] **AGNT-03**: `sci-executor.md` — code implementer and experiment runner, domain-agnostic deviation rules (auto-fix bugs, ask about algorithm changes), atomic commits, FAILURE.md on failure
- [ ] **AGNT-04**: `sci-plan-checker.md` — plan review with domain-agnostic verification dimensions (hypothesis coverage, parameter completeness, baseline, success criteria, reproducibility, resource estimate, context compliance), max 2 revisions then discussion fallback
- [ ] **AGNT-05**: `sci-debugger.md` — scientific-method debugging with generic investigation techniques, toolkit diagnostics discovery, debug files at `.research/debug/`
- [ ] **AGNT-06**: `sci-codebase-mapper.md` — project structure mapping with domain-agnostic focus areas (code, methods, data, concerns), writes to `.research/codebase/`
- [ ] **AGNT-07**: `sci-project-researcher.md` — domain research at init, user-specified topics, outputs to `.research/project-research/`
- [ ] **AGNT-08**: `sci-research-synthesizer.md` — synthesizes parallel research outputs into SUMMARY.md

### Workflows

- [ ] **WKFL-01**: `init-project.md` — full init orchestration (check existing, ask domain, ask results location, create .research/, write PROJECT.md + journal.json + state.json + config.json, user-guided research, optional codebase mapping)
- [ ] **WKFL-02**: `resume-session.md` — session restoration (read state.json, run doctor --quick, read journal status, list active experiments, present contextual next actions)
- [ ] **WKFL-03**: `pause-session.md` — session state capture (ask about mental model, update state.json, commit)
- [ ] **WKFL-04**: `show-status.md` — journal status display (experiment list + journal status + doctor --quick)
- [ ] **WKFL-05**: `show-help.md` — command reference display
- [ ] **WKFL-06**: `research-question.md` — research subagent orchestration (parse question, spawn sci-researcher, return result, append to RESEARCH_LOG.md)
- [ ] **WKFL-07**: `discuss-intent.md` — discussion phase (load context, scout codebase, identify gray areas, AskUserQuestion flow, write CONTEXT.md with decisions/discretion/deferred)
- [ ] **WKFL-08**: `form-hypothesis.md` — hypothesis creation (extract claim, determine falsification criteria, assign ID, create file, update journal)
- [ ] **WKFL-09**: `create-experiment.md` — experiment creation (CLI create, directory setup, state focus update, journal update)
- [ ] **WKFL-10**: `design-experiment.md` — experiment design (CONTEXT.md check, spawn planner, spawn plan-checker, revision loop, discussion fallback on rejection)
- [ ] **WKFL-11**: `run-experiment.md` — experiment execution (dependency check, partial result cleanup, status update, spawn executor, --dry-run mode)
- [ ] **WKFL-12**: `analyze-results.md` — analysis only (validate results_path, run analysis, save artifacts, update record, set status to analyzed)
- [ ] **WKFL-13**: `interpret-results.md` — interpretation only (load analysis, load hypothesis + linked experiments, evaluate evidence, update hypothesis status, create finding, identify new questions)
- [ ] **WKFL-14**: `close-experiment.md` — mark complete (verify analysis + interpretation done, update status, update journal)
- [ ] **WKFL-15**: `switch-experiment.md` — change active experiment (update state focus, show new experiment status)
- [ ] **WKFL-16**: `compare-experiments.md` — side-by-side comparison (load multiple records + analysis, tabular comparison, optional comparison plots)
- [ ] **WKFL-17**: `borrow-results.md` — cross-experiment reference (create BORROWED.md with source, specific results, justification — path reference, not symlink)
- [ ] **WKFL-18**: `generate-writeup.md` — writeup orchestration (sub-modes: figure, table, section, includes reproducibility info)
- [ ] **WKFL-19**: `quick-task.md` — quick task orchestration (parse flags, init, optional discuss, spawn planner, optional plan-check, spawn executor, optional verify, update state, commit)
- [ ] **WKFL-20**: `map-codebase.md` — codebase mapping (spawn 4 parallel mappers: code, methods, data, concerns)

### Skills

- [ ] **SKIL-01**: `/sci:init` skill created via skill-creator → `workflows/init-project.md`
- [ ] **SKIL-02**: `/sci:resume` skill → `workflows/resume-session.md`
- [ ] **SKIL-03**: `/sci:pause` skill → `workflows/pause-session.md`
- [ ] **SKIL-04**: `/sci:status` skill → `workflows/show-status.md`
- [ ] **SKIL-05**: `/sci:help` skill → `workflows/show-help.md`
- [ ] **SKIL-06**: `/sci:research` skill → `workflows/research-question.md`
- [ ] **SKIL-07**: `/sci:discuss` skill → `workflows/discuss-intent.md`
- [ ] **SKIL-08**: `/sci:hypothesize` skill → `workflows/form-hypothesis.md`
- [ ] **SKIL-09**: `/sci:experiment` skill → `workflows/create-experiment.md`
- [ ] **SKIL-10**: `/sci:plan` skill → `workflows/design-experiment.md`
- [ ] **SKIL-11**: `/sci:run` skill → `workflows/run-experiment.md`
- [ ] **SKIL-12**: `/sci:analyze` skill → `workflows/analyze-results.md`
- [ ] **SKIL-13**: `/sci:interpret` skill → `workflows/interpret-results.md`
- [ ] **SKIL-14**: `/sci:close` skill → `workflows/close-experiment.md`
- [ ] **SKIL-15**: `/sci:switch` skill → `workflows/switch-experiment.md`
- [ ] **SKIL-16**: `/sci:compare` skill → `workflows/compare-experiments.md`
- [ ] **SKIL-17**: `/sci:borrow` skill → `workflows/borrow-results.md`
- [ ] **SKIL-18**: `/sci:writeup` skill → `workflows/generate-writeup.md`
- [ ] **SKIL-19**: `/sci:quick` skill → `workflows/quick-task.md`

### References

- [ ] **REF-01**: `scientific-method.md` — hypothesis testing principles, evidence standards, quantitative criteria, handling inconclusive results
- [ ] **REF-02**: `journal-protocol.md` — all mutations via sci-tools.cjs, ID generation, journal/state operations, linking entries, never edit JSON/markdown views directly
- [ ] **REF-03**: `context-clearing.md` — when to /clear (before run, heavy implementation), when NOT to (research, discuss, analyze, interpret)
- [ ] **REF-04**: `questioning.md` — discussion phase guidance adapted for scientific context

### Infrastructure

- [ ] **INFR-01**: `install.sh` — idempotent installation (copies agents, skills, workflows, templates, references, bin to .claude/ directories; creates .research/ with subdirectories; SHA256 file manifest; never touches CLAUDE.md)
- [ ] **INFR-02**: `README.md` — framework documentation
- [ ] **INFR-03**: `VERSION` file — `0.1.0`
- [ ] **INFR-04**: `hooks/sci-statusline.js` — status line showing active experiment/hypothesis
- [ ] **INFR-05**: Toolkit plugin system — MANIFEST.json discovery, `sci-tools.cjs toolkit list/load/install/validate`, toolkit directory structure (TOOLKIT.md, vocabulary.md, methods.md, optional diagnostics.md + templates/)
- [ ] **INFR-06**: `toolkits/README.md` — how to create toolkits

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Domain Toolkits

- **TKIT-01**: PDE-inverse domain toolkit (separate plan file: `toolkit-pde-inverse-plan.md`)

## Out of Scope

| Feature | Reason |
|---------|--------|
| Auto-invocation of researcher agent | Disruptive, expensive, unpredictable — user explicitly triggers |
| Auto-generated JOURNAL.md/STATE.md | Wastes tokens, creates merge conflicts — render on demand |
| Web UI or dashboard | 10x scope — CLI-only framework |
| Domain-specific agent definitions | Creates maintenance burden — use toolkit plugins instead |
| Raw data management | Workflow framework, not data management — reference paths only |
| Git-based data versioning | Scientific datasets are large/binary — reference paths only |
| Real-time collaboration | Different problem (OT/CRDT) — single-researcher tool |
| Automated hypothesis generation | Undermines scientific rigor — researcher formulates, Claude helps |
| Resume mid-experiment on failure | Complex state — clean re-runs are simpler and more reproducible |
| Plugin marketplace/registry | Massive scope creep for v0.1.0 — local directories only |
| Symlinks for cross-references | Not cross-platform safe — path reference strings instead |
| Interactive CLI prompts | Agents read stdout — AskUserQuestion for user interaction |
| package.json / npm init | Unnecessary ceremony — zero-dependency .cjs files |
| Database for state | Overkill at this scale — JSON with atomic writes |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| DSGN-01 | Phase 1 | Complete |
| DSGN-02 | Phase 1 | Complete |
| DSGN-03 | Phase 1 | Complete |
| DSGN-04 | Phase 1 | Complete |
| DSGN-05 | Phase 1 | Complete |
| CLI-01 | Phase 2 | Pending |
| CLI-02 | Phase 2 | Pending |
| CLI-03 | Phase 2 | Pending |
| CLI-04 | Phase 2 | Pending |
| CLI-05 | Phase 2 | Pending |
| CLI-06 | Phase 2 | Pending |
| CLI-07 | Phase 2 | Pending |
| CLI-08 | Phase 2 | Pending |
| CLI-09 | Phase 2 | Pending |
| CLI-10 | Phase 2 | Pending |
| TMPL-01 | Phase 2 | Pending |
| TMPL-02 | Phase 2 | Pending |
| TMPL-03 | Phase 2 | Pending |
| TMPL-04 | Phase 2 | Pending |
| TMPL-05 | Phase 2 | Pending |
| TMPL-06 | Phase 2 | Pending |
| TMPL-07 | Phase 2 | Pending |
| TMPL-08 | Phase 2 | Pending |
| AGNT-01 | Phase 3 | Pending |
| AGNT-02 | Phase 4 | Pending |
| AGNT-03 | Phase 4 | Pending |
| AGNT-04 | Phase 4 | Pending |
| AGNT-05 | Phase 6 | Pending |
| AGNT-06 | Phase 6 | Pending |
| AGNT-07 | Phase 3 | Pending |
| AGNT-08 | Phase 3 | Pending |
| WKFL-01 | Phase 3 | Pending |
| WKFL-02 | Phase 3 | Pending |
| WKFL-03 | Phase 3 | Pending |
| WKFL-04 | Phase 3 | Pending |
| WKFL-05 | Phase 3 | Pending |
| WKFL-06 | Phase 3 | Pending |
| WKFL-07 | Phase 4 | Pending |
| WKFL-08 | Phase 4 | Pending |
| WKFL-09 | Phase 4 | Pending |
| WKFL-10 | Phase 4 | Pending |
| WKFL-11 | Phase 4 | Pending |
| WKFL-12 | Phase 5 | Pending |
| WKFL-13 | Phase 5 | Pending |
| WKFL-14 | Phase 5 | Pending |
| WKFL-15 | Phase 4 | Pending |
| WKFL-16 | Phase 5 | Pending |
| WKFL-17 | Phase 5 | Pending |
| WKFL-18 | Phase 5 | Pending |
| WKFL-19 | Phase 4 | Pending |
| WKFL-20 | Phase 6 | Pending |
| SKIL-01 | Phase 3 | Pending |
| SKIL-02 | Phase 3 | Pending |
| SKIL-03 | Phase 3 | Pending |
| SKIL-04 | Phase 3 | Pending |
| SKIL-05 | Phase 3 | Pending |
| SKIL-06 | Phase 3 | Pending |
| SKIL-07 | Phase 4 | Pending |
| SKIL-08 | Phase 4 | Pending |
| SKIL-09 | Phase 4 | Pending |
| SKIL-10 | Phase 4 | Pending |
| SKIL-11 | Phase 4 | Pending |
| SKIL-12 | Phase 5 | Pending |
| SKIL-13 | Phase 5 | Pending |
| SKIL-14 | Phase 5 | Pending |
| SKIL-15 | Phase 4 | Pending |
| SKIL-16 | Phase 5 | Pending |
| SKIL-17 | Phase 5 | Pending |
| SKIL-18 | Phase 5 | Pending |
| SKIL-19 | Phase 4 | Pending |
| SKIL-20 | Phase 6 | Pending |
| REF-01 | Phase 4 | Pending |
| REF-02 | Phase 3 | Pending |
| REF-03 | Phase 5 | Pending |
| REF-04 | Phase 4 | Pending |
| INFR-01 | Phase 6 | Pending |
| INFR-02 | Phase 6 | Pending |
| INFR-03 | Phase 2 | Pending |
| INFR-04 | Phase 6 | Pending |
| INFR-05 | Phase 6 | Pending |
| INFR-06 | Phase 6 | Pending |

**Coverage:**
- v1 requirements: 80 total
- Mapped to phases: 80
- Unmapped: 0 ✓

---
*Requirements defined: 2026-03-14*
*Last updated: 2026-03-14 after initial definition*
