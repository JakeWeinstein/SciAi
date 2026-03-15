# SciAi Framework

## What This Is

SciAi is a Claude Code framework for scientific computing research workflows, replacing GSD's spec-driven approach with a hypothesis-driven one (research → hypothesize → experiment → interpret → iterate). It makes Claude a persistent research partner with memory across sessions, able to answer domain questions without disrupting context and plan/execute experiments autonomously when directed. Built in the current directory (`/Users/jakeweinstein/Desktop/SciAi/`), closely adapting GSD's proven patterns for the research domain.

## Core Value

Claude becomes a persistent, hypothesis-driven research partner — the full experiment lifecycle (create → plan → run → analyze → interpret → close) must work end-to-end with state that survives across sessions.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] CLI tool (`sci-tools.cjs`) with ID generation, state management, journal operations, experiment CRUD, toolkit discovery, doctor validation, research log, quick tasks, and on-demand markdown rendering
- [ ] JSON-as-source-of-truth state architecture with atomic writes and on-demand markdown views
- [ ] 8 domain-agnostic agents (researcher, executor, planner, debugger, plan-checker, codebase-mapper, project-researcher, research-synthesizer)
- [ ] 19 slash command skills (`/sci:*`) created via `/skill-creator:skill-creator`
- [ ] 20 workflow orchestrations covering init, experiment lifecycle, analysis, interpretation, writeup, session management, quick tasks, and codebase mapping
- [ ] Template system (config, journal, state, project, question, hypothesis, experiment, finding)
- [ ] Reference docs (scientific method, journal protocol, context clearing, questioning)
- [ ] Toolkit plugin system with MANIFEST.json discovery, install, validation
- [ ] Installation script (`install.sh`) — idempotent, never touches CLAUDE.md
- [ ] Experiment lifecycle state machine with dependency graph validation and circular dependency rejection
- [ ] Experiment record versioning (replan/re-run preserves history)
- [ ] Failure recovery with FAILURE.md, partial result preservation, and cleanup on re-run
- [ ] Quick task system for ad-hoc work outside the experiment lifecycle
- [ ] Discussion phase (optional) producing CONTEXT.md with locked decisions
- [ ] Research accumulation via append log with tagging and search

### Out of Scope

- Domain-specific toolkit content (e.g., PDE-inverse toolkit) — separate plan file, built after framework is tested end-to-end
- Auto-invocation of researcher agent — explicitly user-triggered only
- Auto-generated JOURNAL.md/STATE.md — rendered on demand only
- Mobile or web UI — CLI-only framework

## Context

- **Pattern source:** GSD ("Get Shit Done") framework at `~/.claude/get-shit-done/` — closely adapting its proven patterns (agents, workflows, CLI tool, state management, atomic commits) for research workflows
- **Key differences from GSD:** conversation-first (not plan-first), non-linear workflow, journal tracks questions/hypotheses/experiments/findings (not tasks/requirements), analyze and interpret are separate steps, multiple concurrent experiments, domain knowledge via toolkits (not hardcoded in agents)
- **Detailed implementation plan:** `sciaiplan.md` in project root — contains full file tree, phase breakdown, design decisions, and GSD-to-SciAi mapping table
- **Design review phase first:** Before any implementation, produce a thorough design document analyzing JSON vs markdown state, agent architecture, CLI structure, and workflow patterns — stress-testing all major decisions

## Constraints

- **Pattern fidelity:** Closely adapt GSD patterns — don't reinvent what GSD already solved
- **Domain agnosticism:** All agents must be domain-agnostic; domain knowledge enters via toolkits, project CLAUDE.md, and accumulated research
- **Skill creation:** All `/sci:*` skills created via `/skill-creator:skill-creator`, not hand-written
- **State separation:** `.research/` for framework state only; results in user's repo at `config.results_path/{E_ID}-slug/`
- **CLI tool:** All state mutations go through `sci-tools.cjs` — no direct file edits of JSON state

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| JSON as source of truth (not markdown) | Programmatically robust, no table parsing fragility, concurrent-write safe with atomic writes | ✓ Confirmed — dual source with doctor validation (01-01 DP1-A, DP6-A) |
| Domain-agnostic agents + toolkit plugins | Agents stay generic; domain knowledge from toolkits, CLAUDE.md, research files | ✓ Confirmed — four-channel discovery + MANIFEST.json registry (01-04 DP1-C, DP2-A) |
| Closely adapt GSD patterns | GSD patterns are proven; minimize risk by adapting rather than redesigning | ✓ Confirmed with selective adaptations — all 5 design docs include GSD comparison sections identifying direct transfers vs. research-domain divergences |
| Build in current directory | Simpler development setup, dedicated repo | ✓ Good |
| Design doc before implementation | Stress-test all major decisions before committing to code | ✓ Good |
| Per-subsystem implementation phases | ~5-7 phases after design review, one per major subsystem | — Pending |

---
*Last updated: 2026-03-15 after design review phase completion*
