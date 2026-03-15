---
phase: 01-design-review
plan: 03
subsystem: design
tags: [state-machine, experiment-lifecycle, transitions, versioning, dependencies]

# Dependency graph
requires:
  - phase: 01-design-review (plan 02)
    provides: CLI structure decisions (lib module boundaries, command routing, atomic writes)
  - phase: 01-design-review (plan 01)
    provides: JSON schema decisions (experiment frontmatter, journal structure)
provides:
  - Locked experiment state machine transition table
  - Re-run, replan, and retry semantics with versioning behavior
  - Dependency validation strategy (creation-time + runtime + doctor)
  - Circular dependency detection algorithm (DFS with path tracking)
  - Quick experiment type as separate lifecycle for trivial experiments
  - Terminal state behavior (complete is final)
affects: [01-04 agent-architecture, 01-05 workflow-patterns, 02 cli-tool, 04 experiment-lifecycle]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Explicit VALID_TRANSITIONS map in experiment.cjs for state machine enforcement"
    - "DFS with path tracking for cycle detection (reports exact cycle path)"
    - "Dual lifecycle: standard (7 states) and quick (4 states) experiment types"
    - "Version counter in frontmatter (integer) with doctor validation"
    - "Attempt counter for retry tracking (separate from version counter)"

key-files:
  created:
    - .planning/phases/01-design-review/design-docs/03-experiment-state-machine.md
  modified: []

key-decisions:
  - "DP1-B: Reduced transition map -- remove created->failed (use delete instead) and interpreting->failed"
  - "DP2-C: Quick experiment type with separate 4-state lifecycle (created->running->analyzed->complete)"
  - "DP3-A: Re-run creates new version with full history snapshot"
  - "DP4-A: Replan with full version snapshot (PLAN.md + FAILURE.md + record to history/)"
  - "DP5-B: Retry with attempt counter (no version increment, but tracked)"
  - "DP6-A: Integer version_counter in frontmatter (O(1) lookup, atomic increment)"
  - "DP7-A: Validate dependencies at creation-time, runtime, and doctor (defense in depth)"
  - "DP8-B: DFS with path tracking for cycle detection (reports exact cycle path)"
  - "DP9-A: Complete is terminal -- revisit via new linked experiment, not reopening"

patterns-established:
  - "State machine as explicit transition map: VALID_TRANSITIONS constant checked before any status update"
  - "Version counter tracks plan iterations; attempt counter tracks execution retries"
  - "Quick experiment type: lightweight lifecycle for trivial experiments without full design phase"

requirements-completed: [DSGN-05]

# Metrics
duration: 8min
completed: 2026-03-15
---

# Phase 1 Plan 3: Experiment State Machine Summary

**Experiment lifecycle state machine with 9 locked decisions covering transitions, versioning, retry/replan/re-run semantics, dependency validation, and quick experiment type**

## Performance

- **Duration:** ~8 min (continuation from checkpoint)
- **Started:** 2026-03-15T20:26:20Z
- **Completed:** 2026-03-15T20:27:00Z
- **Tasks:** 2
- **Files modified:** 1

## Accomplishments
- Produced comprehensive experiment state machine design document with 9 decision points, each with GSD comparison and 3 alternatives
- User reviewed and locked all 9 decisions covering the full experiment lifecycle
- Resolved the created-to-running shortcut question (ROADMAP success criterion) with quick experiment type approach
- Established versioning model: version_counter for plan iterations + attempt_counter for retries

## Task Commits

Each task was committed atomically:

1. **Task 1: Write Experiment State Machine Design Document** - `e7b366a` (feat)
2. **Task 2: User Review and Decision Locking** - user decisions filled in, verified 0 TBD markers remain (no code changes needed)

## Files Created/Modified
- `.planning/phases/01-design-review/design-docs/03-experiment-state-machine.md` - Experiment state machine design document with 9 decision points covering transitions, versioning, dependencies, and lifecycle variants

## Decisions Made

1. **DP1-B: Reduced transition map** - Remove `created->failed` (delete is better) and `interpreting->failed` (interpretation is judgment, not operation). Keeps uniform "every active state can fail" for remaining operational states.
2. **DP2-C: Quick experiment type** - Separate 4-state lifecycle (`created->running->analyzed->complete`) for trivial experiments. Declared at creation time via `experiment_type` field. Avoids runtime skip decisions.
3. **DP3-A: Re-run creates new version** - Full audit trail with history snapshot on `analyzed->running`. Same plan preserved, version_counter incremented.
4. **DP4-A: Replan with full version snapshot** - Record + PLAN.md + FAILURE.md saved to history on `failed->designed`. Consistent with re-run versioning.
5. **DP5-B: Retry with attempt counter** - No version increment on `failed->running`, but `attempt_counter` tracks execution attempts separately from plan versions.
6. **DP6-A: Integer counter in frontmatter** - O(1) lookup, atomic increment alongside status change. Doctor validates counter matches history file count.
7. **DP7-A: Validate at creation and runtime** - Three-layer defense in depth: creation-time cycle detection, runtime completion checks, doctor full graph validation.
8. **DP8-B: DFS with path tracking** - Reports exact cycle path (e.g., "E001 -> E003 -> E005 -> E001") for actionable diagnostics. O(V+E) complexity sufficient for SciAi scale.
9. **DP9-A: Complete is terminal** - No outgoing transitions from complete. Revisit via new linked experiment. Follows scientific convention of concluded experiments.

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered
None

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- State machine decisions are locked and ready to inform agent architecture design (plan 04)
- Quick experiment type (DP2-C) adds `experiment_type` field -- plan 04 agent architecture must account for dual lifecycle paths
- Attempt counter (DP5-B) adds `attempt_counter` field -- not in locked DP5-A frontmatter, needs schema amendment in implementation
- All 3 design documents (JSON schemas, CLI structure, experiment state machine) are complete; 2 remain (agent architecture, workflow patterns)

---
*Phase: 01-design-review*
*Completed: 2026-03-15*
