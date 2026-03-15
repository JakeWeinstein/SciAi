---
phase: 01-design-review
plan: 05
subsystem: design
tags: [workflows, orchestration, context-clearing, agent-spawning, skill-mapping, discussion-phase]

# Dependency graph
requires:
  - phase: 01-design-review (plans 01-04)
    provides: locked decisions for JSON schemas, CLI structure, experiment state machine, agent architecture
provides:
  - workflow orchestration design document with 6 locked decision points
  - all 3 pending PROJECT.md decisions resolved
  - complete design review phase -- all architectural decisions locked for implementation
affects: [02-cli-tool, 03-agents, 04-workflows, 05-skills]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - complexity-tiered workflows (thin vs orchestration)
    - clear-before-heavy-agents context management
    - GSD-matched AskUserQuestion patterns
    - 1:1 skill-workflow mapping with shared utility module
    - config toggle + flag + prompt for discussion optionality

key-files:
  created:
    - .planning/phases/01-design-review/design-docs/05-workflow-patterns.md
  modified:
    - .planning/PROJECT.md

key-decisions:
  - "Complexity-tiered workflows: thin (direct CLI) vs orchestration (agent coordination) -- DP1-B"
  - "Clear before heavy agents only, preserve conversational flow -- DP2-A"
  - "GSD-matched AskUserQuestion patterns with domain-agnostic option content -- DP3-A"
  - "Agent spawning for focused roles only, deferred for further discussion -- DP4 deferred"
  - "1:1 skill-workflow mapping with shared utility module for common patterns -- DP5-C"
  - "Discussion optionality via config toggle + flag + prompt (three mechanisms) -- DP6-A"
  - "All 3 pending PROJECT.md decisions resolved: JSON source of truth, domain-agnostic agents, GSD pattern adaptation"

patterns-established:
  - "Design document format: overview with locked decision references, GSD comparison sections, 2-3 alternatives per decision point"
  - "Decision locking workflow: write doc -> user review -> fill TBD -> commit -> update PROJECT.md"

requirements-completed: [DSGN-04]

# Metrics
duration: 1min
completed: 2026-03-15
---

# Phase 1 Plan 5: Workflow Patterns Summary

**Workflow orchestration design with 6 decision points covering tiered complexity, context clearing, AskUserQuestion patterns, agent spawning, skill mapping, and discussion optionality -- completing all 5 design documents and resolving all pending PROJECT.md decisions**

## Performance

- **Duration:** 1 min (continuation from checkpoint -- Task 1 completed by prior agent)
- **Started:** 2026-03-15T21:18:31Z
- **Completed:** 2026-03-15T21:19:07Z
- **Tasks:** 2
- **Files modified:** 2

## Accomplishments
- Workflow Patterns design document produced with 6 decision points, all locked by user
- All 3 pending PROJECT.md decisions resolved across the 5 design documents (JSON source of truth, domain-agnostic agents, GSD pattern adaptation)
- Design review phase complete -- all architectural decisions locked for implementation planning

## Task Commits

Each task was committed atomically:

1. **Task 1: Write Workflow Patterns Design Document** - `06197fe` (feat)
2. **Task 2: User Review and Decision Locking** - `9eb3afd` (docs)

## Files Created/Modified
- `.planning/phases/01-design-review/design-docs/05-workflow-patterns.md` - Workflow orchestration design document with 6 decision points
- `.planning/PROJECT.md` - Updated 3 pending decisions from "Pending (design review)" to confirmed with outcomes

## Decisions Made

### Workflow Patterns Decisions (user-locked)
- **DP1-B:** Complexity-tiered workflows -- thin workflows (show-status, pause) use direct CLI calls; orchestration workflows (design-experiment, run-experiment) use full agent coordination pattern
- **DP2-A:** Clear before heavy agents only -- preserve conversational flow during research/discuss/hypothesize/analyze/interpret; clear before /sci:run and /sci:plan
- **DP3-A:** GSD-matched AskUserQuestion patterns -- multiSelect for topic selection, single-select for decisions, confirmation for pre-action gates, freeform fallback per questioning.md
- **DP4:** Agent spawning rules -- deferred for further discussion (user requested "Lets talk more about this")
- **DP5-C:** 1:1 skill-workflow mapping with shared utility module -- each skill has its own workflow file, common patterns extracted to _shared.md
- **DP6-A:** Discussion optionality via three mechanisms -- config toggle, --no-discuss flag, and CONTEXT.md existence prompt

### PROJECT.md Decisions Resolved
- JSON as source of truth: confirmed with dual source + doctor validation (01-01)
- Domain-agnostic agents + toolkit plugins: confirmed with four-channel discovery + MANIFEST.json (01-04)
- GSD pattern adaptation: confirmed with selective divergences across all 5 design documents

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

DP4 (Agent Spawning Rules) was not locked to a specific alternative -- user wrote "Lets talk more about this" instead of selecting A, B, or C. This is documented as a deferred decision rather than a blocker, since the user explicitly approved the document with this annotation.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness
- All 5 design documents complete with locked decisions
- All 3 pending PROJECT.md decisions resolved
- DP4 (agent spawning rules) needs further discussion before implementation -- can be resolved during implementation planning
- Ready for implementation phase planning (Phase 2+)

---
*Phase: 01-design-review*
*Completed: 2026-03-15*
