# Design Review: Experiment State Machine

## Overview

This document evaluates the experiment lifecycle state machine proposed in `sciaiplan.md`. The state machine is the core domain logic governing how experiments flow from creation through completion (or failure and recovery). It determines which transitions are valid, when versioning occurs, how dependencies are validated, and whether shortcuts through the lifecycle are permitted.

This document builds on locked decisions from plans 01 and 02:

- **DP5-A (plan 01):** Full experiment frontmatter including `status`, `version_counter` (integer), `depends_on` (nullable list), and nullable `hypothesis`
- **DP6-A (plan 01):** Dual source with doctor validation -- status lives in both journal.json and markdown frontmatter, kept in sync via CLI, validated by doctor
- **DP2-A (plan 02):** Nine lib modules -- `experiment.cjs` owns experiment CRUD and state machine logic
- **DP3-A (plan 02):** Atomic temp-then-rename writes -- all status transitions write atomically to prevent corruption
- **DP5-A (plan 02):** Binary exit codes -- invalid transitions return exit 1 with error message listing valid next states

The state machine is enforced by `experiment.cjs`'s `experimentUpdateStatus(expId, status)` function, called by CLI commands and workflows. Agents and workflows (plans 04-05) will depend on these transition rules.

---

## Decision Point 1: Complete Transition Table

### Context

`sciaiplan.md` proposes 7 states (`created`, `designed`, `running`, `analyzed`, `interpreting`, `complete`, `failed`) with the following transitions:

```
created    -> designed, failed
designed   -> running, failed
running    -> analyzed, failed
analyzed   -> interpreting, running (re-run), failed
interpreting -> complete, failed
failed     -> designed (replan), running (retry)
complete   -> (terminal)
```

The question is whether this transition set is correct and complete. Every state except `complete` can transition to `failed`, and `failed` has two recovery paths. The `analyzed -> running` re-run path creates a loop in the otherwise linear progression.

### GSD Comparison

GSD's `phase.cjs` does not implement an explicit state machine. Phase lifecycle is implicit: phases progress from "not started" to "in progress" to "complete" based on plan/summary file counts. `cmdPhaseComplete` (lines 701-890) marks a phase done by updating ROADMAP.md checkboxes and progress tables, then finding the next phase. There is no `VALID_TRANSITIONS` map, no rejected transitions, and no failure/recovery states.

GSD's `state.cjs` `cmdStateAdvancePlan` (lines 210-237) advances the plan counter and detects the last-plan edge case, but this is linear progression (plan N to plan N+1), not a general state machine.

**What changes from GSD:** SciAi needs an explicit state machine because experiments have non-linear lifecycle paths (failure recovery, re-runs, replanning) that GSD's linear phase progression does not support. GSD phases never fail and never loop back -- they simply complete or haven't started yet.

### Alternative A: Full Transition Map as Proposed (sciaiplan.md)

```javascript
const VALID_TRANSITIONS = {
  created:      ['designed', 'failed'],
  designed:     ['running', 'failed'],
  running:      ['analyzed', 'failed'],
  analyzed:     ['interpreting', 'running', 'failed'],
  interpreting: ['complete', 'failed'],
  failed:       ['designed', 'running'],
  complete:     []
};
```

- Pros:
  - Every non-terminal state can fail -- realistic for research workflows where issues can arise at any stage
  - Recovery paths from `failed` match two distinct recovery intents: replan (rethink approach) vs. retry (fix external issues)
  - The `analyzed -> running` re-run path handles the common case of "analysis revealed the experiment needs adjustment"
  - 7 states and 14 transitions -- manageable complexity
- Cons:
  - `created -> failed` seems unusual -- what would fail before any design or execution happens? (Edge case: created experiment references nonexistent dependencies discovered post-creation)
  - No `created -> running` shortcut for simple experiments (see Decision Point 2)
  - `failed -> running` (retry) and `analyzed -> running` (re-run) arrive at the same state via different semantic paths -- the transition map alone doesn't capture the semantic difference (versioning vs. no versioning)

### Alternative B: Reduced Transition Map (remove low-value transitions)

```javascript
const VALID_TRANSITIONS = {
  created:      ['designed'],
  designed:     ['running', 'failed'],
  running:      ['analyzed', 'failed'],
  analyzed:     ['interpreting', 'running', 'failed'],
  interpreting: ['complete', 'failed'],
  failed:       ['designed', 'running'],
  complete:     []
};
```

- Remove `created -> failed` (nothing to fail at creation time -- use `delete` instead)
- Remove `interpreting -> failed` (interpretation is a judgment, not an operation that can fail -- if wrong, re-analyze)
- Pros:
  - Fewer transitions = simpler mental model
  - Each remaining transition has a clear, justifiable use case
  - `created -> failed` is better handled by deleting the experiment record
- Cons:
  - Loses the ability to mark an experiment as failed at any stage (less uniform)
  - If interpretation genuinely fails (e.g., insufficient data to make a judgment), there's no path to `failed` from `interpreting` -- must go to `complete` with an inconclusive finding, or the model must be rethought
  - Breaking the "every active state can fail" invariant creates special cases in error handling code

### Alternative C: Expanded Transition Map (add direct shortcuts)

```javascript
const VALID_TRANSITIONS = {
  created:      ['designed', 'running', 'failed'],
  designed:     ['running', 'failed'],
  running:      ['analyzed', 'failed'],
  analyzed:     ['interpreting', 'running', 'failed'],
  interpreting: ['complete', 'failed'],
  failed:       ['designed', 'running'],
  complete:     ['designed']  // reopen
};
```

- Add `created -> running` (skip design for simple experiments)
- Add `complete -> designed` (reopen a completed experiment for new version)
- Pros:
  - `created -> running` handles trivial experiments (see Decision Point 2 for full discussion)
  - `complete -> designed` enables iterating on completed experiments without marking them as "failed" first
  - Maximum flexibility for research workflows that don't follow the linear path
- Cons:
  - More transitions = more edge cases in versioning, dependency checking, and workflow logic
  - `complete -> designed` undermines the meaning of "complete" as terminal (see Decision Point 8)
  - Risk of experiments bypassing important steps (skipping design, reopening completed work)
  - Workflows (plan 05) must handle more paths, increasing orchestration complexity

**Decision: [TBD]**

---

## Decision Point 2: The Created-to-Running Shortcut

### Context

`sciaiplan.md` requires experiments to pass through `designed` before `running`: `created -> designed -> running`. The `designed` state means a PLAN.md has been produced (via `/sci:plan`), reviewed by the plan-checker agent, and approved. This ensures every experiment has a documented plan before execution.

However, some experiments are trivial: "run this script with these parameters and see what happens." Requiring a full plan-design-check cycle for a 10-minute experiment adds friction. The ROADMAP success criteria explicitly requires "resolution of the created-to-running shortcut question."

### GSD Comparison

GSD requires every plan to be reviewed by a plan-checker before execution (see `workflows/execute-plan.md` and `references/plan-checker.md`). There is no skip mechanism. However, GSD's plan granularity is configurable: `config.granularity` can be set to `"minimal"` (1-2 sentences per task), `"standard"` (default), or `"detailed"` (exhaustive). This allows lightweight plans without bypassing the planning step entirely.

**What changes:** SciAi could adopt GSD's granularity approach (lightweight plans instead of skipping plans) or add the shortcut. The trade-off is between process consistency and usability for trivial experiments.

### Alternative A: No Shortcut -- Always Require Design (sciaiplan.md proposal)

- Every experiment goes through `created -> designed -> running`
- Simple experiments get lightweight plans (minimal PLAN.md with just parameters and a run command)
- Pros:
  - Uniform lifecycle -- every experiment has a plan, no special cases
  - Plans serve as documentation even for trivial experiments (what was run and why)
  - Plan-checker catches issues before execution (wrong parameters, missing dependencies)
  - Simpler state machine (no `created -> running` edge case)
  - History is always complete (every version has a PLAN.md in history/)
- Cons:
  - Friction for trivial experiments ("just run this script")
  - Lightweight plans may degenerate into boilerplate that nobody reads
  - The plan-checker adds latency for experiments where the "plan" is obvious
  - Users may work around the friction by creating experiments outside the framework

### Alternative B: Allow Created-to-Running Shortcut with Auto-Generated Plan

- Add `created -> running` transition
- When invoked, auto-generate a minimal PLAN.md from experiment metadata (title, parameters, hypothesis)
- Set status directly to `running`, skip plan-checker
- Pros:
  - Reduces friction for trivial experiments to near-zero
  - Auto-generated plan still documents what was run (not a complete bypass)
  - Users can opt into the full path (`/sci:plan`) or the shortcut (`/sci:run --skip-plan`)
  - The plan-checker is valuable but not always necessary
- Cons:
  - Two paths to `running` = more complexity in workflows and versioning
  - Auto-generated plans may be insufficient for reproducibility
  - Removes the plan-checker safety net for shortcut experiments
  - `--skip-plan` flag creates a decision at every run (cognitive load)
  - Versioning logic must handle experiments that never had a "real" plan

### Alternative C: Quick Experiment Type (separate lifecycle)

- Introduce an `experiment_type` field in frontmatter: `"standard"` (full lifecycle) or `"quick"` (shortened)
- Quick experiments: `created -> running -> analyzed -> complete` (no `designed`, no `interpreting`)
- Standard experiments: full lifecycle as proposed
- Pros:
  - Clear separation -- the type is declared at creation, not per-transition
  - Quick type has its own simpler lifecycle (no runtime decisions about skipping)
  - Mirrors the quick task system's philosophy (lightweight path for small work)
- Cons:
  - Two state machines to implement and maintain
  - An experiment created as "quick" can't be upgraded to "standard" if it turns out to be complex
  - Blurs the line between quick tasks and quick experiments (SciAi already has quick tasks for ad-hoc work)
  - More schema complexity (new `experiment_type` field not in locked DP5-A frontmatter)

**Decision: [TBD]**

---

## Decision Point 3: Re-Run Semantics (analyzed -> running)

### Context

`sciaiplan.md` defines re-run as: when analysis reveals the experiment needs adjustment (wrong parameter range, insufficient samples), the experiment transitions from `analyzed` back to `running`. This triggers versioning: current record + PLAN.md saved to `history/`, `version_counter` incremented, analysis section cleared.

The question is what exactly constitutes a re-run vs. a replan, and what gets versioned.

### GSD Comparison

GSD has no concept of re-running a plan. Plans execute once; if they fail, the executor handles failure within the plan's tasks (retry within task, or document failure in SUMMARY.md). There is no `analyzed -> running` loop-back. GSD's plans are not versioned -- each execution produces a SUMMARY.md that records what happened.

**What changes:** SciAi's research domain requires iteration -- experiments frequently need adjustment after initial analysis. GSD's one-shot execution model doesn't apply.

### Alternative A: Re-Run Creates New Version (sciaiplan.md proposal)

- `analyzed -> running`: save current record + PLAN.md to `history/`, increment `version_counter`, clear analysis section
- The PLAN.md is preserved but unchanged -- the re-run uses the same plan with adjusted parameters
- Previous results preserved in `results_path/{E_ID}-slug/.previous-run-v{N}/`
- Pros:
  - Full audit trail -- every version of the experiment is recoverable
  - Clear separation between runs (each version is a snapshot)
  - `version_counter` in frontmatter always reflects how many times this experiment has been run
- Cons:
  - Overhead for minor adjustments (changing one parameter creates a full version snapshot)
  - "Same plan with adjusted parameters" is ambiguous -- if parameters change, hasn't the plan changed?
  - The PLAN.md is saved to history unchanged, but the actual execution differs (different parameters) -- this could be confusing

### Alternative B: Re-Run with Parameter Delta (no full version snapshot)

- `analyzed -> running`: record the parameter changes in a `run_history` array in frontmatter, clear analysis section
- No full snapshot to `history/` -- the experiment record accumulates a history of parameter adjustments
- `version_counter` still increments, but only the delta is recorded
- Pros:
  - Lightweight -- no file copying, just frontmatter updates
  - Parameter history is visible in one place (the experiment record itself)
  - Less filesystem clutter for experiments with many re-runs
- Cons:
  - Cannot reconstruct previous full experiment state (only have the deltas)
  - Frontmatter grows with each re-run (violates the "concise frontmatter" principle)
  - Loses the ability to diff full experiment records across versions
  - More complex frontmatter schema (new `run_history` array not in locked DP5-A)

### Alternative C: Re-Run is a New Experiment (linked to original)

- `analyzed -> running` is NOT a valid transition
- Instead: create a new experiment (E002) linked to the original (E001) via `follows: E001` in frontmatter
- The new experiment inherits the plan and adjusts parameters
- Pros:
  - Each experiment record is immutable after analysis -- cleaner data model
  - Relationships between experiment iterations are explicit in the entity graph
  - No complex versioning logic in `experiment.cjs`
  - Aligns with the scientific practice of treating each run as a distinct experiment
- Cons:
  - Proliferates experiment records for what is conceptually one experiment with iterations
  - Adds a `follows` field not in locked DP5-A frontmatter
  - Harder to see the full history of one "logical experiment" (must follow the chain)
  - Increases journal.json size with many small linked experiments

**Decision: [TBD]**

---

## Decision Point 4: Replan Semantics (failed -> designed)

### Context

`sciaiplan.md` defines replan as: when an experiment fails and the approach needs rethinking, the experiment transitions from `failed` to `designed`. This triggers versioning: current record + PLAN.md + FAILURE.md saved to `history/`, `version_counter` incremented, a new PLAN.md is produced via `/sci:plan --replan`.

### GSD Comparison

GSD has no replan concept. If a GSD plan's execution fails (e.g., pre-commit hook failure), the executor fixes the issue and creates a new commit -- there is no "go back to planning" transition. GSD's plans are immutable once written.

**What changes:** SciAi experiments can fail in ways that require fundamental rethinking (wrong algorithm, incorrect assumptions), not just bug fixes. The replan path enables this without abandoning the experiment.

### Alternative A: Replan with Full Version Snapshot (sciaiplan.md proposal)

- `failed -> designed`: save current record + PLAN.md + FAILURE.md to `history/`, increment `version_counter`
- User runs `/sci:plan E{NNN} --replan` to produce a new PLAN.md
- The new plan can reference the failure analysis from FAILURE.md
- Pros:
  - Complete audit trail (every failed attempt preserved)
  - FAILURE.md provides context for the new plan
  - Version counter tracks total iterations including failures
  - Same versioning mechanism as re-run (consistent)
- Cons:
  - History directory can accumulate many versions for persistently failing experiments
  - The `designed` status after replan is indistinguishable from `designed` after initial planning (no way to know from status alone that this is a replanned experiment)

### Alternative B: Replan Creates a New Plan Version Only

- `failed -> designed`: save only PLAN.md and FAILURE.md to `history/`, increment `version_counter`
- Experiment record is updated in-place (status changed, analysis/results cleared)
- Pros:
  - Less file copying (experiment record not snapshot)
  - The experiment record always reflects the current state
- Cons:
  - Cannot reconstruct the full experiment state at the time of failure
  - Inconsistent with Alternative A's re-run behavior (if selected) which snapshots everything

### Alternative C: Replan as New Experiment (failed experiment stays failed)

- `failed -> designed` is NOT a valid transition
- Instead: create a new experiment linked to the failed one via `supersedes: E001`
- The failed experiment stays permanently in `failed` status with its FAILURE.md
- Pros:
  - Failed experiments are permanent records -- valuable for research (knowing what didn't work)
  - Each attempt is a distinct experiment with its own clean lifecycle
  - No versioning logic needed at all
  - Simpler state machine (no recovery paths from `failed`)
- Cons:
  - Experiment count grows with each failure-replan cycle
  - Must follow `supersedes` chain to understand the full history
  - The `failed` state becomes truly terminal (same concerns as `complete` terminality)
  - Adds `supersedes` field not in locked DP5-A frontmatter

**Decision: [TBD]**

---

## Decision Point 5: Retry Semantics (failed -> running)

### Context

`sciaiplan.md` distinguishes retry from replan: retry (`failed -> running`) means the user fixed external issues (bugs in code, missing dependencies, environment problems) and wants to re-execute the same plan without changes. No version increment occurs, no history snapshot is taken, and partial results are cleaned up per the Failure Recovery protocol.

### GSD Comparison

GSD's executor handles retry implicitly: if a task fails due to a pre-commit hook, the executor fixes the issue and creates a new commit. There is no explicit "retry" transition -- the executor simply continues. This works because GSD tasks are small and sequential within a single agent session.

**What changes:** SciAi experiments are larger (may span hours or days), so "fix and continue" is not always possible. A full retry from the beginning is sometimes the right approach.

### Alternative A: Retry Without Versioning (sciaiplan.md proposal)

- `failed -> running`: no version increment, no history snapshot
- Partial results cleaned up (moved to `.failed-run-{timestamp}/`)
- Same plan, same parameters, same experiment record (only status changes)
- Pros:
  - Semantically correct: if nothing about the experiment changed, the version shouldn't increment
  - Clean retry: partial results from the failed run don't contaminate the new run
  - Simple implementation: just update status, no file copying
- Cons:
  - No record of how many times a retry was attempted (could be useful for debugging persistent failures)
  - Partial result cleanup is destructive (moved, not copied) -- if the user wanted to inspect partial results alongside new results, they must look in `.failed-run-{timestamp}/`
  - The transition `failed -> running` is the same as retry, but the intent is different from re-run (`analyzed -> running`) -- the state machine doesn't encode this semantic difference

### Alternative B: Retry With Attempt Counter (no version increment, but tracked)

- `failed -> running`: no version increment, but increment an `attempt_counter` field in frontmatter
- `version_counter` reflects plan changes; `attempt_counter` reflects execution attempts
- Pros:
  - Distinguishes between plan iterations (versions) and execution attempts
  - Useful diagnostic: "this experiment has been attempted 5 times on version 2 of the plan"
  - No history snapshot (lightweight, same as Alternative A otherwise)
- Cons:
  - Adds a new `attempt_counter` field not in locked DP5-A frontmatter
  - Two counters in frontmatter may confuse users (version vs. attempt)
  - Most experiments will have `attempt_counter: 1` -- the field is noise for the common case

### Alternative C: Retry as Implicit (no explicit transition)

- Remove `failed -> running` from the transition map
- Instead: `failed -> designed` (replan) is the only recovery path
- For a "retry," the user replans with the same plan (no changes) -- this is functionally identical but uses the replan path
- Pros:
  - Simpler transition map (only one recovery path from `failed`)
  - Every recovery creates a version snapshot -- complete audit trail
  - No semantic ambiguity between retry and replan
- Cons:
  - Unnecessary overhead for simple retries (full version snapshot for no plan changes)
  - Forces users through the plan step even when the plan is unchanged
  - Conflates "rethink the approach" with "fix the environment and try again"

**Decision: [TBD]**

---

## Decision Point 6: Version Counter Approach

### Context

`sciaiplan.md` proposes `version_counter` as an integer in experiment frontmatter (locked in DP5-A), starting at 1 and incrementing on each replan or analysis-triggered re-run. The alternative is deriving the version from the `history/` directory contents.

### GSD Comparison

GSD tracks versions through SUMMARY.md files (each completed plan has one), not through counters. Plan "versions" are implicit: there is no mechanism to re-execute a plan with a new version. GSD's state progression is monotonic (plan 1, plan 2, ..., plan N) with no revisiting.

**What changes:** SciAi experiments revisit states (re-run, replan), creating a need to track "which iteration are we on." GSD's monotonic model has no equivalent need.

### Alternative A: Integer Counter in Frontmatter (sciaiplan.md proposal)

- `version_counter: 1` in experiment frontmatter, incremented atomically by `experiment.cjs`
- Version number is always correct because it's updated as part of the same atomic write as the status transition
- Pros:
  - O(1) version lookup -- just read the frontmatter
  - Atomic increment alongside status change prevents desync
  - Survives history directory deletion or corruption (counter is in the record, not derived from files)
  - Simple implementation: `record.version_counter += 1` before `atomicWriteJSON`
- Cons:
  - Can desync from history directory contents if experiment records are manually edited
  - Cannot tell from the counter alone what each version changed (need to inspect history files)
  - Doctor validation should check that `version_counter - 1` matches the count of history files

### Alternative B: Directory Scan of History (derive version from filesystem)

- No `version_counter` in frontmatter
- Version determined by counting `E{NNN}-v*.md` files in `history/` directory + 1
- Pros:
  - Always accurate if the filesystem is the source of truth
  - No field to maintain or potentially desync
  - Simpler frontmatter (one fewer field)
- Cons:
  - O(n) directory scan on every version check (negligible performance cost, but principle matters)
  - If history directory is deleted or files are manually removed, version information is lost
  - Cannot determine version without filesystem access (reading only frontmatter is insufficient)
  - Race condition: two processes scanning simultaneously could get the same version number

### Alternative C: Both (counter + directory scan validation)

- `version_counter` in frontmatter as primary (fast reads)
- Doctor validation compares counter against actual history file count
- On mismatch, doctor can auto-fix by resetting counter to match filesystem
- Pros:
  - Fast reads via counter, filesystem as backup validation
  - Doctor catches manual edits that create drift
  - Best of both worlds for correctness
- Cons:
  - Two sources that must agree (the classic dual-source problem already present in DP6-A)
  - Doctor fix direction is ambiguous: should counter match files, or should missing files be flagged?
  - Over-engineering for a counter that increments rarely

**Decision: [TBD]**

---

## Decision Point 7: Dependency Graph Validation

### Context

`sciaiplan.md` proposes validating experiment dependencies at two points: creation time (when `--depends-on` is specified) and runtime (when `/sci:run` checks that all dependencies are `complete`). Additionally, `doctor.cjs` performs a full graph walk as a safety net.

The locked decisions affect this: DP5-A specifies `depends_on` as a nullable list in frontmatter, and DP7-A specifies bidirectional ID arrays. The CLI (DP1-A plan 02) uses group-based dispatch, so dependency operations go through `sci-tools.cjs experiment update-deps`.

### GSD Comparison

GSD's dependency model is simpler: plans declare `depends_on` in frontmatter (other plan IDs within the same phase), and the executor checks dependencies before executing a plan. There is no circular dependency detection in GSD because plan dependencies are within a single phase and typically linear (plan 02 depends on plan 01). GSD's `verify.cjs` checks plan structure but not dependency graphs.

**What changes:** SciAi's dependency graph crosses experiment boundaries and can be cyclic (E001 depends on E003, E003 depends on E005, E005 depends on E001). GSD's intra-phase, linear dependencies don't require cycle detection.

### Alternative A: Validate at Creation and Runtime (sciaiplan.md proposal)

- **Creation-time:** When `experimentCreate` or `experimentUpdateDependency` is called with `depends_on`, walk the full dependency graph and reject cycles
- **Runtime:** When `/sci:run` is invoked, check that all dependencies are `complete` (not just that they exist)
- **Doctor:** Full graph validation as safety net for manual edits
- Pros:
  - Early rejection prevents creating experiments with impossible dependency requirements
  - Runtime check prevents executing before dependencies are met
  - Doctor catches issues from manual file edits that bypass CLI
  - Three layers of validation = defense in depth
- Cons:
  - Creation-time graph walk is O(V+E) for every new experiment (V = experiments, E = dependency edges)
  - Runtime check is redundant if dependencies haven't changed since creation
  - Three validation points means three places to keep the algorithm consistent

### Alternative B: Validate at Runtime Only (lazy validation)

- **Creation-time:** Accept any `depends_on` list, only validate that referenced experiments exist (no graph walk)
- **Runtime:** Full dependency validation (existence + completion status + cycle detection)
- **Doctor:** Full graph validation
- Pros:
  - Faster experiment creation (no graph walk)
  - Dependencies can be added before all experiments in the chain exist (forward references)
  - Cycles are caught before execution, when they actually matter
- Cons:
  - Users discover cycles late (at run time, not creation time) -- frustrating if the cycle is deep
  - Forward references to nonexistent experiments are allowed, which could be confusing
  - Two-tier validation (runtime + doctor) instead of three-tier

### Alternative C: Validate at Creation Only (eager validation, trust at runtime)

- **Creation-time:** Full graph walk and cycle detection
- **Runtime:** Check dependency completion status only (no re-validation of graph structure)
- **Doctor:** Full graph validation
- Pros:
  - Cycles are caught early (at creation)
  - Runtime is fast (just status checks, no graph walk)
  - If the graph was valid at creation and only CLI-mediated changes are allowed, it stays valid
- Cons:
  - Manual edits can introduce cycles between creation and runtime
  - If dependencies are updated post-creation (via `experimentUpdateDependency`), the creation-time validation is no longer sufficient -- the update function must also validate
  - "Trust at runtime" assumes no non-CLI mutations, which doctor exists to catch

**Decision: [TBD]**

---

## Decision Point 8: Circular Dependency Detection Algorithm

### Context

`sciaiplan.md` specifies that circular dependencies are detected by "walking the full dependency chain" but does not specify the algorithm. For the scale of SciAi experiments (likely tens to low hundreds), any graph algorithm works. The question is implementation simplicity vs. diagnostic quality.

### GSD Comparison

GSD does not perform cycle detection. Its dependency model (plan N depends on plan N-1 within a phase) is structurally acyclic by the naming convention.

### Alternative A: DFS with Visited Set (simple detection)

```javascript
function hasCycle(expId, dependsOn, allExperiments) {
  const visited = new Set();
  const stack = [...dependsOn];
  while (stack.length > 0) {
    const current = stack.pop();
    if (current === expId) return true;
    if (visited.has(current)) continue;
    visited.add(current);
    const exp = allExperiments.find(e => e.id === current);
    if (exp && exp.depends_on) stack.push(...exp.depends_on);
  }
  return false;
}
```

- Pros:
  - Simple iterative implementation (no recursion limits)
  - O(V+E) time, O(V) space -- optimal
  - Easy to understand and maintain
- Cons:
  - Returns only `true`/`false` -- does not report the cycle path
  - User gets "circular dependency detected" without knowing which experiments form the cycle
  - Hard to debug for complex dependency chains

### Alternative B: DFS with Path Tracking (detection + cycle path reporting)

```javascript
function findCycle(expId, dependsOn, allExperiments) {
  const path = [expId];
  function walk(current) {
    if (current === expId) return path.concat(expId);
    if (path.includes(current)) return null; // visited but not a cycle back to expId
    path.push(current);
    const exp = allExperiments.find(e => e.id === current);
    if (exp && exp.depends_on) {
      for (const dep of exp.depends_on) {
        const cycle = walk(dep);
        if (cycle) return cycle;
      }
    }
    path.pop();
    return null;
  }
  for (const dep of dependsOn) {
    const cycle = walk(dep);
    if (cycle) return cycle; // e.g., ["E001", "E003", "E005", "E001"]
  }
  return null;
}
```

- Pros:
  - Reports the exact cycle path (e.g., "E001 -> E003 -> E005 -> E001")
  - Diagnostic message is actionable -- user knows which dependency to remove
  - Same O(V+E) complexity as Alternative A
- Cons:
  - Slightly more complex implementation (recursive with path tracking)
  - `path.includes(current)` is O(V) per check, making worst case O(V^2) -- but V is small for SciAi
  - Recursive implementation could hit stack limits for very deep chains (unlikely at SciAi's scale)

### Alternative C: Topological Sort (detection + full ordering)

- Run Kahn's algorithm (BFS topological sort) on the full dependency graph
- If the sort doesn't include all nodes, the remaining nodes form cycles
- Pros:
  - Detects ALL cycles in the graph simultaneously (not just cycles involving the new experiment)
  - Produces a valid execution order as a byproduct (useful for planning parallel experiment execution)
  - Well-known algorithm with standard implementations
- Cons:
  - Validates the entire graph, not just the subgraph affected by the new experiment -- wasteful for single-experiment creation
  - Does not directly report cycle paths (only which nodes are in cycles)
  - More complex implementation for a v0.1.0 tool
  - The execution order byproduct is useful only if SciAi supports automated multi-experiment scheduling (not planned for v0.1.0)

**Decision: [TBD]**

---

## Decision Point 9: Terminal State Behavior

### Context

`sciaiplan.md` defines `complete` as a terminal state with no outgoing transitions. Once an experiment reaches `complete`, it stays there permanently. The question is whether this is correct, or whether completed experiments should be reopenable.

### GSD Comparison

GSD's `cmdPhaseComplete` (phase.cjs lines 701-890) treats phase completion as permanent: it marks the ROADMAP.md checkbox, updates the progress table, and advances to the next phase. There is no "reopen phase" function. However, GSD has no mechanism to prevent a user from manually unchecking the ROADMAP.md checkbox.

**What changes:** In research, completed experiments may need revisiting -- new evidence may challenge findings, or a reviewer may request additional analysis. The question is whether this is common enough to warrant a transition, or whether creating a new follow-up experiment is sufficient.

### Alternative A: Complete is Terminal (sciaiplan.md proposal)

- `complete` has no outgoing transitions
- To revisit a completed experiment, create a new experiment linked via `depends_on` or hypothesis cross-references
- Pros:
  - Clean finality -- completed experiments are permanent records
  - Findings and hypothesis updates from completed experiments are stable (no risk of reopening invalidating downstream decisions)
  - Simpler state machine (no cycles involving `complete`)
  - Follows the scientific convention that published/concluded experiments are not reopened -- new experiments are designed instead
- Cons:
  - Cannot reanalyze a completed experiment without creating a new one (even if the data is the same)
  - Experiment count grows if minor revisits require new experiments
  - Users may resort to manual status edits to reopen experiments (bypassing the state machine)

### Alternative B: Complete Can Reopen to Designed

- `complete -> designed` transition (reopening)
- Triggers full version snapshot (same as replan)
- Pros:
  - Handles the "reviewer requested more analysis" case naturally
  - Keeps the experiment count manageable (no proliferation from minor revisits)
  - Version history tracks the reopen event
- Cons:
  - Findings created from the first completion may become invalid if the reopened experiment reaches a different conclusion
  - Hypothesis status updates from the first completion may need to be reverted -- complex downstream effects
  - Creates a non-obvious lifecycle: an experiment can be "complete" multiple times in its history
  - Blurs the meaning of `complete` -- it's no longer a guarantee that the experiment is finished

### Alternative C: Complete Can Reopen to Analyzed (reanalyze only, no re-run)

- `complete -> analyzed` transition (reanalyze without re-running)
- Does not trigger versioning (no new data, just new analysis of existing data)
- Pros:
  - Narrower than Alternative B -- only allows reanalysis, not full restart
  - Handles the common case ("we need to look at this data differently") without the full reopen overhead
  - Existing results are preserved (no re-execution)
- Cons:
  - If reanalysis reveals the experiment needs re-running, must go `complete -> analyzed -> running` (two transitions)
  - Finding/hypothesis updates from the first completion still face the same invalidation issue as Alternative B
  - A "completed but reopened for analysis" experiment has ambiguous status for external consumers

**Decision: [TBD]**

---

## Pending PROJECT.md Decisions Addressed

| Pending Decision | Addressed In |
|---|---|
| Closely adapt GSD patterns (as applied to state machine) | All decision points include GSD Comparison sections analyzing what to adapt vs. change |

The remaining pending decisions ("JSON as source of truth" was resolved in plan 01, "Domain-agnostic agents + toolkit plugins" will be addressed in plan 04 Agent Architecture).

---

## GSD Source Files Referenced

| File | Referenced In | Purpose |
|---|---|---|
| `~/.claude/get-shit-done/bin/lib/phase.cjs` (lines 701-890) | Decision Points 1, 9 | `cmdPhaseComplete`: phase completion as terminal transition, next-phase advancement, ROADMAP/STATE updates |
| `~/.claude/get-shit-done/bin/lib/state.cjs` (lines 210-237) | Decision Point 1 | `cmdStateAdvancePlan`: linear plan progression (plan N to N+1), last-plan edge case detection |
| `~/.claude/get-shit-done/bin/lib/phase.cjs` (lines 1-85) | Decision Point 7 | `cmdPhasesList`: directory scanning for phase/plan enumeration (no dependency validation) |

Note: GSD has no explicit state machine, no `VALID_TRANSITIONS` map, no cycle detection, and no failure recovery states. Its lifecycle model is linear (phases progress from not-started to in-progress to complete). SciAi's state machine is new infrastructure motivated by the non-linear nature of research workflows.
