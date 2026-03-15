---
phase: 01-design-review
plan: 01
subsystem: data-architecture
tags: [json-schema, state-management, journal, config, experiment-records]

# Dependency graph
requires:
  - phase: none
    provides: first plan in first phase
provides:
  - "Locked JSON schema decisions for journal.json, state.json, config.json, and experiment records"
  - "Source-of-truth architecture decision (JSON with markdown views)"
  - "Cross-referencing strategy (bidirectional ID arrays)"
affects: [01-02-PLAN, 01-03-PLAN, 01-04-PLAN, 01-05-PLAN, phase-2]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "JSON source of truth with on-demand markdown views"
    - "Four parallel arrays in journal.json (questions, hypotheses, experiments, findings)"
    - "Dual-source with doctor validation for JSON index + markdown entity files"
    - "Bidirectional ID arrays for entity cross-references"
    - "Atomic write pattern (write-to-temp-then-rename) for JSON files"

key-files:
  created:
    - ".planning/phases/01-design-review/design-docs/01-json-schemas.md"
  modified: []

key-decisions:
  - "Source of truth: JSON with on-demand markdown views (DP1-A)"
  - "Journal structure: four parallel arrays by entity type (DP2-A)"
  - "State scope: moderate state.json with quick tasks in separate file (DP3-C)"
  - "Config scope: minimal + extensible with loadConfig() defaults pattern (DP4-C)"
  - "Experiment frontmatter: full schema with nullable hypothesis, depends_on, version_counter (DP5-A)"
  - "JSON-markdown relationship: dual source with doctor validation (DP6-A)"
  - "Cross-referencing: bidirectional ID arrays in entities (DP7-A)"

patterns-established:
  - "Design document format: context, GSD comparison, 2-3 alternatives with pros/cons, locked decision"
  - "Pending PROJECT.md decisions resolved through design documents"

requirements-completed: [DSGN-01]

# Metrics
duration: 15min
completed: 2026-03-15
---

# Phase 1 Plan 01: JSON Schemas Summary

**JSON state architecture with 7 locked decisions: JSON source of truth, four-array journal, moderate state, extensible config, full experiment frontmatter, dual-source with doctor validation, bidirectional cross-refs**

## Performance

- **Duration:** ~15 min (across two agent sessions with checkpoint)
- **Started:** 2026-03-15T03:58:00Z (approx)
- **Completed:** 2026-03-15T04:13:29Z
- **Tasks:** 2
- **Files modified:** 1

## Accomplishments
- Produced comprehensive JSON schemas design document with 7 decision points covering all core data structures
- Each decision point included sciaiplan.md proposal as one alternative alongside 2 genuine alternatives with honest trade-offs
- All GSD comparisons reference specific source files (state.md template, config.json template, core.cjs loadConfig)
- User reviewed and locked all 7 decisions, enabling CLI structure design (plan 02) to proceed

## Task Commits

Each task was committed atomically:

1. **Task 1: Write JSON Schemas Design Document** - `9957df0` (feat)
2. **Task 2: User Review and Decision Locking** - `385e25d` (docs)

## Files Created/Modified
- `.planning/phases/01-design-review/design-docs/01-json-schemas.md` - Design document with 7 locked decision points for JSON state architecture

## Decisions Made

Seven architectural decisions locked by user review:

1. **DP1 (Source of Truth):** Alternative A - JSON source of truth with on-demand markdown views. Entity records remain as markdown with YAML frontmatter (hybrid approach).
2. **DP2 (Journal Structure):** Alternative A - Four parallel arrays (questions, hypotheses, experiments, findings) with cross-reference IDs embedded in each record.
3. **DP3 (State Scope):** Alternative C - Moderate state.json keeping open_threads and key_decisions, with quick_tasks separated to their own file.
4. **DP4 (Config Scope):** Alternative C - Minimal config with documented extension points via loadConfig() defaults pattern. Safety gates and model overrides deferred.
5. **DP5 (Experiment Frontmatter):** Alternative A - Full schema with nullable hypothesis, depends_on list, version_counter, results_path, plan_file, tags, and timestamps.
6. **DP6 (JSON-Markdown Relationship):** Alternative A - Dual source with doctor validation. journal.json contains summary records, markdown files contain full content, doctor.cjs validates consistency.
7. **DP7 (Cross-Referencing):** Alternative A - Bidirectional ID arrays embedded in entities. Doctor validates symmetric links.

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered
None.

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- All JSON data shape decisions are locked and documented
- Plan 01-02 (CLI Structure design document) can proceed using these decisions as input
- The "JSON as source of truth" and "Closely adapt GSD patterns" pending PROJECT.md decisions are now resolved (for data shapes)

## Self-Check: PASSED

- FOUND: `.planning/phases/01-design-review/01-01-SUMMARY.md`
- FOUND: `.planning/phases/01-design-review/design-docs/01-json-schemas.md`
- FOUND: commit `9957df0` (Task 1)
- FOUND: commit `385e25d` (Task 2)
- PASS: all decisions locked (0 TBD remaining)

---
*Phase: 01-design-review*
*Completed: 2026-03-15*
