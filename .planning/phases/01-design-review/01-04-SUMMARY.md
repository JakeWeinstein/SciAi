---
phase: 01-design-review
plan: 04
subsystem: design
tags: [agents, domain-agnostic, toolkits, permissions, spawning, architecture]

# Dependency graph
requires:
  - phase: 01-design-review (plans 01-03)
    provides: locked decisions for JSON schemas, CLI structure, experiment state machine
provides:
  - Agent architecture design document with 6 locked decision points
  - Domain knowledge discovery pattern (four-channel)
  - Toolkit discovery protocol (MANIFEST.json registry)
  - Agent-workflow-CLI layer boundaries
  - Agent tool permission model
  - Write scope enforcement strategy
  - Agent spawning mechanism
affects: [01-design-review plan 05 (workflow patterns)]

# Tech tracking
tech-stack:
  added: []
  patterns: [four-channel-discovery, manifest-registry, three-layer-separation, instruction-based-scope]

key-files:
  created:
    - .planning/phases/01-design-review/design-docs/04-agent-architecture.md
  modified: []

key-decisions:
  - "DP1-C: Four-channel discovery -- CLAUDE.md + toolkits + research files + codebase context"
  - "DP2-A: MANIFEST.json registry for toolkit discovery with active_toolkits and provides metadata"
  - "DP3-A: Strict three-layer separation (Skill -> Workflow -> Agent -> CLI), matching GSD pattern"
  - "DP4-C: GSD-matched permissions -- all agents get Write, Edit and WebSearch added selectively"
  - "DP5-A: Instruction-based write scope restriction for researcher (no tooling enforcement)"
  - "DP6-A: Workflow-mediated agent spawning via Agent tool, agents never spawn other agents"

patterns-established:
  - "Four-channel discovery: CLAUDE.md + toolkits + research + codebase context for domain knowledge"
  - "MANIFEST.json registry: centralized toolkit metadata with active/inactive and provides arrays"
  - "Three-layer separation: workflows orchestrate agents, agents call CLI, no agent-to-agent spawning"
  - "GSD-matched permissions: all agents share Read/Write/Bash/Grep/Glob baseline"
  - "Instruction-based scope: write restrictions via agent role instructions, not tooling constraints"

requirements-completed: [DSGN-02]

# Metrics
duration: 5min
completed: 2026-03-15
---

# Phase 1 Plan 4: Agent Architecture Summary

**Six-decision agent architecture covering four-channel domain discovery, MANIFEST.json toolkit registry, strict three-layer separation, GSD-matched permissions, instruction-based write scope, and workflow-mediated spawning**

## Performance

- **Duration:** ~5 min (continuation from checkpoint)
- **Started:** 2026-03-15T20:47:12Z
- **Completed:** 2026-03-15T20:48:00Z
- **Tasks:** 2
- **Files modified:** 1

## Accomplishments
- Produced agent architecture design document with 6 decision points, each with 3 alternatives, GSD comparisons, and trade-off analysis
- All 6 decisions locked by user review: four-channel discovery (C), MANIFEST.json registry (A), strict three-layer separation (A), GSD-matched permissions (C), instruction-based scope (A), workflow-mediated spawning (A)
- Resolved pending PROJECT.md decision "Domain-agnostic agents + toolkit plugins" via DP1 and DP2
- Addressed "Closely adapt GSD patterns" via GSD Comparison sections in all 6 decision points

## Task Commits

Each task was committed atomically:

1. **Task 1: Write Agent Architecture Design Document** - `afc44fa` (feat)
2. **Task 2: User Review and Decision Locking** - `9af1e88` (docs)

## Files Created/Modified
- `.planning/phases/01-design-review/design-docs/04-agent-architecture.md` - Agent architecture design document with 6 locked decision points

## Decisions Made

1. **DP1-C: Four-Channel Discovery** - Agents discover domain knowledge through CLAUDE.md, toolkit files, research files, AND codebase context (.research/codebase/). Extends sciaiplan.md's three-channel proposal with codebase mapper output as an explicit fourth channel.

2. **DP2-A: MANIFEST.json Registry** - Toolkit discovery uses a centralized MANIFEST.json with active_toolkits array and provides metadata. CLI-mediated via `sci-tools.cjs toolkit list/load`. Follows sciaiplan.md's proposal over GSD's directory convention.

3. **DP3-A: Strict Three-Layer Separation** - Skill -> Workflow -> Agent -> CLI. Workflows orchestrate agents, agents call CLI for state mutations. No workflow-to-workflow chaining, no agent-to-agent spawning. Matches GSD's proven pattern.

4. **DP4-C: GSD-Matched Permissions** - All agents get Write access (Read, Write, Bash, Grep, Glob baseline). Edit added for executor and debugger. WebSearch/WebFetch added for researchers. Matches GSD's pattern where agents self-restrict by role instructions.

5. **DP5-A: Instruction-Based Write Scope** - Researcher agent's write scope (.research/project-research/ only) enforced by role instructions, not tooling. Follows GSD's proven approach where researchers self-restrict reliably.

6. **DP6-A: Workflow-Mediated Spawning** - Agents spawned exclusively by workflows via Agent tool. No agent-to-agent spawning. Workflows manage lifecycle, error handling, and context passing. Matches GSD's clean orchestrator pattern.

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness
- Agent architecture decisions locked, ready to inform plan 05 (Workflow Patterns)
- Key inputs for plan 05: three-layer interaction pattern (DP3-A), workflow-mediated spawning (DP6-A), GSD-matched permissions (DP4-C)
- Pending PROJECT.md decision "Domain-agnostic agents + toolkit plugins" resolved

---
*Phase: 01-design-review*
*Completed: 2026-03-15*
