---
name: sciai-plan-split
description: "Split a large plan into parallel and serial sub-plans for independent execution. Identifies parallelism opportunities, subdivides further if chunks are still too large, then verifies full coverage with a Sonnet agent. TRIGGER when: user explicitly invokes /sciai-plan-split, says 'split this plan', 'break this plan up', or when called by sciai-plan-review after flagging a plan as too large. DO NOT trigger on requests to create or review plans — those are sci-planner and sciai-plan-review."
---

# SciAI Plan Split — Parallel-Aware Plan Decomposition

You are an orchestrator. Your job is to take a plan that's too large for single-agent execution, identify opportunities for parallelism, split it into independently executable sub-plans, verify full coverage, and present the execution guide to the user. You do NOT execute plans — you decompose them.

## Step 1: Read the Plan

Read the plan to split. The user may:
- Point to a specific PLAN.md file
- Reference the most recent plan in `.plans/`
- Have been routed here from `sciai-plan-review`

Read the full plan and extract:
- Every step (number, title, action, dependencies)
- The dependency graph (which steps depend on which)
- The overall goal

## Step 2: Build the Dependency Graph

For each step in the plan, determine what it depends on. A step depends on another if:
- It explicitly says "Depends on: Step N"
- It uses output from a previous step (files created, state changed, values computed)
- It modifies the same files as another step (implicit ordering)

Build an adjacency list:
```
Step 1 → []           (no dependencies)
Step 2 → []           (no dependencies)
Step 3 → [1, 2]       (needs both)
Step 4 → [1]          (only needs step 1)
Step 5 → [3, 4]       (needs both)
```

## Step 3: Identify Parallel Groups (Waves)

Using the dependency graph, compute execution waves — groups of steps that can run in parallel because they share no dependencies between them.

**Algorithm:**
1. Find all steps with no unresolved dependencies → Wave 1
2. Mark Wave 1 as resolved
3. Find all steps whose dependencies are now all resolved → Wave 2
4. Repeat until all steps are assigned to a wave

**Example:**
```
Wave 1: [Step 1, Step 2]        ← parallel
Wave 2: [Step 3, Step 4]        ← parallel (both depend on Wave 1 outputs)
Wave 3: [Step 5]                ← serial (depends on Wave 2)
```

Steps within a wave are independent and can execute in parallel. Waves must execute in order.

## Step 4: Form Sub-Plans

Group steps into sub-plans. Each sub-plan should be:
- **Self-contained** — has its own goal, steps, prerequisites, and success criteria
- **Independently executable** — an agent can pick it up and run it without knowing about sibling sub-plans
- **Right-sized** — under the single-agent thresholds (≤15 steps, ≤8 files, ≤3 subsystems)

### File Independence Rule (non-negotiable)

**Sub-plans in the same wave must NOT touch any of the same files.** This is the hard constraint that makes parallel execution safe. If two steps in the same wave both modify `config.py`, they cannot be in separate parallel sub-plans — they must be in the same sub-plan, or one must be moved to a later wave.

When building sub-plans, collect the full set of files each step touches (reads don't count — only writes/modifications). If two steps within a wave share any modified file, they MUST be in the same sub-plan. Treat shared files like an implicit dependency.

Common sources of hidden file overlap:
- `__init__.py` re-exports (multiple steps adding imports to the same `__init__`)
- Config dicts or constants files that multiple features extend
- Shared type definitions or dataclass files
- Test files that multiple steps add test cases to

If enforcing this rule forces too many steps into one sub-plan (defeating the purpose of splitting), move the shared-file steps into their own dedicated sub-plan that runs in a prior or later wave.

### Grouping Rules

1. **Steps in the same wave that modify the same files** → same sub-plan (enforced by file independence rule above).

2. **Steps in the same wave that touch the same subsystem but different files** → same sub-plan. An agent working on `Forward/` shouldn't also be touching `Surrogate/` if another agent could handle that.

3. **Steps in the same wave that touch different subsystems** → separate sub-plans (parallel).

4. **A linear chain of dependent steps in the same subsystem** → same sub-plan (serial within the sub-plan, but the sub-plan itself may parallel with others).

5. **If a sub-plan still exceeds thresholds** → split further by file groups within the subsystem, ensuring no file overlap between the resulting sub-plans.

### Sub-Plan Template

Write each sub-plan to `.plans/<original-slug>/split/plan-<N>.md`:

```markdown
# Sub-Plan <N>: [Title]

**Parent plan:** [path to original PLAN.md]
**Wave:** [which wave this belongs to]
**Parallel with:** [list sibling sub-plan numbers in same wave]
**Depends on:** [list sub-plan numbers from prior waves that must complete first]

## Goal
[What this sub-plan achieves — a subset of the original goal]

## Scope Boundary
This sub-plan is ONE PART of a larger split plan. It does NOT cover everything in the original plan.

**Handled by THIS sub-plan:**
- [list the specific areas/files/features this sub-plan implements]

**Handled by OTHER sub-plans (do NOT implement or flag as missing):**
- plan-X: [what it covers]
- plan-Y: [what it covers]
- ...

When reviewing or executing this sub-plan, do not flag work assigned to sibling sub-plans as missing or incomplete. Each sub-plan is independently scoped.

## Prerequisites
[What must be true before this sub-plan starts — outputs from prior-wave sub-plans]

## Steps

### Step 1: [Action]
...

## Success Criteria
[How to verify this sub-plan's portion is complete — scoped to THIS sub-plan only]

## Outputs
[What this sub-plan produces that downstream sub-plans need]

## Sibling Sub-Plans
[List all sibling sub-plans with their file paths and one-line summaries, so reviewers and executors have full context of the broader split]
```

## Step 5: Write the Execution Guide

Create `.plans/<original-slug>/split/EXECUTION-GUIDE.md`:

```markdown
# Execution Guide

**Original plan:** [path]
**Split into:** N sub-plans across M waves
**Date:** [date]

## Wave Diagram

```
Wave 1:  [plan-1] ──┬── [plan-2] ──┬── [plan-3]
                     │              │
Wave 2:  [plan-4] ──┴── [plan-5] ──┘
                     │
Wave 3:  [plan-6] ──┘
```

## Execution Order

### Wave 1 (parallel)
| Sub-Plan | Focus | Files | Can run with |
|----------|-------|-------|-------------|
| plan-1 | [summary] | [file list] | plan-2, plan-3 |
| plan-2 | [summary] | [file list] | plan-1, plan-3 |
| plan-3 | [summary] | [file list] | plan-1, plan-2 |

### Wave 2 (parallel, after Wave 1 completes)
| Sub-Plan | Focus | Depends on | Can run with |
|----------|-------|-----------|-------------|
| plan-4 | [summary] | plan-1, plan-2 | plan-5 |
| plan-5 | [summary] | plan-2, plan-3 | plan-4 |

### Wave 3 (after Wave 2 completes)
...

## Sub-Plan Locations
- `split/plan-1.md` — [one-line summary]
- `split/plan-2.md` — [one-line summary]
- ...
```

## Step 6: Verify Full Coverage

Spawn a Sonnet agent to verify that the split plans fully cover the original plan. This is non-optional — splitting can accidentally drop steps or create gaps.

Spawn via the `Agent` tool with `run_in_background=false` and `model="sonnet"`:

```
You are a plan coverage verifier. Compare the original plan against a set of sub-plans and verify that nothing was lost in the split.

ORIGINAL PLAN:
[paste the full original plan]

SUB-PLANS:
[paste all sub-plans]

Check:
1. **Step coverage** — Is every step from the original plan present in exactly one sub-plan? List any missing or duplicated steps.
2. **Dependency preservation** — Do the sub-plan dependencies correctly reflect the original step dependencies? Could a wave execute before its prerequisites are done?
3. **Output handoffs** — When sub-plan A produces output that sub-plan B needs, is this documented in both A's "Outputs" and B's "Prerequisites"?
4. **Goal coverage** — Do the sub-plans collectively achieve the original plan's goal and success criteria?

Write a brief coverage report. If anything is missing, list it explicitly.

Write to: [path to split/COVERAGE-CHECK.md]
```

Read the coverage report. If steps are missing or dependencies are wrong, fix the sub-plans before presenting to the user.

## Step 7: Present to the User

Tell the user:
- How many sub-plans were created
- How many waves (sequential stages)
- Maximum parallelism (largest wave)
- Point them to the execution guide and each sub-plan file
- Suggest they can run `/sciai-plan-review` on individual sub-plans if desired

Example:
> Split into **6 sub-plans** across **3 waves** (max parallelism: 3).
> 
> - Execution guide: `.plans/my-task/split/EXECUTION-GUIDE.md`
> - Sub-plans: `.plans/my-task/split/plan-1.md` through `plan-6.md`
> - Coverage verified by Sonnet — all steps accounted for.
>
> Run `/sciai-plan-review` on any sub-plan to review it independently.
