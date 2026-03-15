---
phase: 01-design-review
plan: 02
subsystem: cli
tags: [cli, command-routing, atomic-writes, node-cjs, id-generation]

# Dependency graph
requires:
  - phase: 01-design-review (plan 01)
    provides: Locked JSON schema decisions (DP1-A through DP7-A) that CLI must read/write
provides:
  - CLI command routing pattern (group-based dispatch)
  - Lib module boundary definitions (9 modules with clear ownership)
  - Atomic write strategy (temp-then-rename for JSON safety)
  - Output format conventions (JSON default + --raw flag)
  - Error handling conventions (binary exit codes)
  - ID generation strategy (max-scan of directory)
affects: [03-state-machine, 04-agent-architecture, 05-integration-points]

# Tech tracking
tech-stack:
  added: []
  patterns: [group-based-cli-dispatch, atomic-write-json, dual-mode-output]

key-files:
  created:
    - .planning/phases/01-design-review/design-docs/02-cli-structure.md
  modified: []

key-decisions:
  - "DP1: Group-based dispatch (Alt A) -- consistent command structure, one module per group"
  - "DP2: Nine lib modules as proposed (Alt A) -- one module per domain concern"
  - "DP3: Write-to-temp-then-rename (Alt A) -- atomic writes for JSON source of truth"
  - "DP4: JSON default with --raw flag (Alt B) -- GSD-proven dual-mode output pattern"
  - "DP5: Simple binary exit codes (Alt A) -- GSD pattern simplicity over semantic codes"
  - "DP6: Max-scan of directory (Alt A) -- stateless, self-healing ID generation"

patterns-established:
  - "Group-based CLI dispatch: all commands follow <group> <subcommand> pattern"
  - "Atomic JSON writes: temp-then-rename for all JSON mutations"
  - "Dual-mode output: JSON default + --raw flag for bash consumption"

requirements-completed: [DSGN-03]

# Metrics
duration: 8min
completed: 2026-03-14
---

# Phase 1 Plan 02: CLI Structure Summary

**CLI structure design with 6 locked decisions: group-based dispatch, 9 lib modules, atomic temp-then-rename writes, JSON+raw dual output, binary exit codes, directory max-scan IDs**

## Performance

- **Duration:** 8 min (across two sessions with checkpoint)
- **Started:** 2026-03-14
- **Completed:** 2026-03-14
- **Tasks:** 2
- **Files modified:** 1

## Accomplishments
- Produced CLI structure design document evaluating sciaiplan.md proposals against GSD patterns
- All 6 decision points reviewed and locked by user
- Each decision includes GSD comparison, 2-3 alternatives with pros/cons, and connection to locked JSON schema decisions

## Task Commits

Each task was committed atomically:

1. **Task 1: Write CLI Structure Design Document** - `66d23db` (feat)
2. **Task 2: User Review and Decision Locking** - `9ea1a30` (docs)

## Files Created/Modified
- `.planning/phases/01-design-review/design-docs/02-cli-structure.md` - CLI structure design document with 6 decision points covering command routing, module boundaries, atomic writes, output format, error handling, and ID generation

## Decisions Made

1. **Command routing: Group-based dispatch (A)** -- All commands follow `<group> <subcommand>` pattern for consistency and self-documentation. Trades verbosity for utility commands against namespace clarity.
2. **Lib modules: Nine as proposed (A)** -- One module per domain concern (core, state, journal, render, experiment, config, doctor, research, quick). Accepted risk of thin modules (research, quick) for clear ownership.
3. **Atomic writes: Temp-then-rename (A)** -- POSIX-atomic rename after temp file write. Critical for JSON source of truth (DP1-A) where partial writes produce unrecoverable invalid JSON. Deferred advisory locking to post-v0.1.0.
4. **Output format: JSON default + --raw (B)** -- Adopted GSD's dual-mode pattern. JSON for programmatic consumers, --raw for bash variable assignment. Large payload temp file support included.
5. **Error handling: Binary exit codes (A)** -- Simple 0/1 exit codes matching GSD pattern. Richer error space (state machine violations, dependency cycles) handled through error message content, not exit code semantics.
6. **ID generation: Directory max-scan (A)** -- Stateless scan of filesystem for max existing ID. Self-healing, no counter file to corrupt. Accepted minor race condition risk (concurrent agents) as workflow layer prevents concurrent mutations.

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness
- CLI structure decisions locked and ready to inform state machine design (plan 03)
- Key constraint for plan 03: experiment state machine lives in `experiment.cjs`, uses `atomicWriteJSON` for all state transitions
- Key constraint for plan 04: agents call CLI via group-based commands, parse JSON output or use --raw

## Self-Check: PASSED

- FOUND: `.planning/phases/01-design-review/design-docs/02-cli-structure.md`
- FOUND: `.planning/phases/01-design-review/01-02-SUMMARY.md`
- FOUND: commit `66d23db` (Task 1)
- FOUND: commit `9ea1a30` (Task 2)

---
*Phase: 01-design-review*
*Completed: 2026-03-14*
