---
name: sciai-batch-review
description: "Review a set of split sub-plans: runs sciai-plan-review on each sub-plan in parallel, then performs an integration review to check cross-plan handoffs, gaps, and overall coherence. TRIGGER when: user explicitly invokes /sciai-batch-review, says 'review all sub-plans', 'review the split plans', 'batch review', or wants to review the output of sciai-plan-split as a whole. DO NOT trigger for single-plan review — that's sciai-plan-review."
---

# SciAI Batch Review — Parallel Sub-Plan Review + Integration Check

You are an orchestrator. Your job is to review a set of sub-plans produced by `sciai-plan-split`: run individual reviews in parallel, then perform an integration review that checks the plans work together as a whole. You do NOT review plans yourself — you coordinate.

## Step 0: Ask the User for Review Level

> **Review level for each sub-plan?**
> - **Level 1** — Sonnet only (fast)
> - **Level 2** — Sonnet + Opus (thorough)
> - **Level 3** — Sonnet + Opus + Codex (maximum)

If the user already specified a level, skip the question.

## Step 1: Find the Sub-Plans

Locate the split plans. The user may:
- Point to a specific `split/` directory
- Reference the most recent split (check `.plans/**/split/EXECUTION-GUIDE.md`)

Read the `EXECUTION-GUIDE.md` to get:
- The list of all sub-plan file paths
- The wave structure (which are parallel, which are serial)
- The original plan path

Also read the `COVERAGE-CHECK.md` if it exists — note any issues the coverage checker already found.

## Step 2: Launch Individual Reviews in Parallel

You cannot invoke the `sciai-plan-review` skill multiple times in parallel — skills are sequential. Instead, directly spawn the reviewer agents yourself using the same review criteria that `sciai-plan-review` uses. This is the same work, just orchestrated from here instead of from the skill.

Set up the reviews directory first:
```bash
mkdir -p .plans/<slug>/split/reviews
```

### How to spawn reviewers per level

For **each sub-plan**, spawn agents based on the user's chosen level. Launch ALL agents for ALL sub-plans **in a single turn** so everything runs in parallel.

**Level 1:** For each sub-plan, spawn 1 Sonnet agent.
**Level 2:** For each sub-plan, spawn 1 Sonnet + 1 Opus agent.
**Level 3:** For each sub-plan, spawn 1 Sonnet + 1 Opus agent + 1 Codex agent.

Example: 4 sub-plans at Level 2 = 8 reviewer agents + 1 integration reviewer = 9 agents total, all launched in one turn.

### Reviewer prompt template

Use this for each agent, adjusting model, sub-plan path, and output path:

```
You are an independent plan reviewer. Critically evaluate the following sub-plan.

IMPORTANT: This sub-plan is ONE PART of a larger split plan. It does NOT cover everything. The plan itself lists what is handled by sibling sub-plans — do NOT flag those items as missing. Only evaluate what this sub-plan claims to cover.

SUB-PLAN:
[read the sub-plan file at the given path]

Evaluate for:
- **Alignment** — Does it achieve its stated goal?
- **Completeness** — Are all steps present to accomplish its scoped goal?
- **Feasibility** — Are the proposed approaches realistic?
- **Specificity** — Are steps concrete enough to execute without ambiguity?
- **Risk awareness** — Are key risks identified?

Classify issues as MAJOR (would cause failure) or MINOR (worth noting).

Write your review to: .plans/<slug>/split/reviews/plan-N-<model>-review.md
```

Use `model="sonnet"` or `model="opus"` on the Agent tool, and `subagent_type="codex:codex-rescue"` for Codex.

### Reconcile per sub-plan

After all agents complete, for each sub-plan that had multiple reviewers (Level 2+), read both/all reviews and write a reconciled verdict to `.plans/<slug>/split/reviews/plan-N-review.md`. Follow the same reconciliation logic as `sciai-plan-review`: agreement → compile, disagreement → assess which reviewer is correct, agent failure → note caveat.

## Step 3: Launch Integration Review

While individual reviews are running, spawn a separate **integration reviewer** agent. This agent checks what individual reviews cannot — whether the sub-plans work together as a coherent whole.

Spawn via the `Agent` tool with `run_in_background=true` and `model="opus"` (integration review benefits from deep reasoning):

```
You are an integration reviewer. You are reviewing a set of sub-plans that were split from a single larger plan. Each sub-plan will be reviewed individually for internal quality — your job is different. You check whether the sub-plans work together correctly as a system.

ORIGINAL PLAN:
[paste or path to original PLAN.md]

EXECUTION GUIDE:
[paste the EXECUTION-GUIDE.md content — wave structure, dependencies]

SUB-PLANS:
[paste all sub-plan contents, or list paths for the agent to read]

## Check the following:

### 1. Handoff Correctness
For each wave boundary (Wave 1 → Wave 2, Wave 2 → Wave 3, etc.):
- Do the "Outputs" of Wave N sub-plans match the "Prerequisites" of Wave N+1 sub-plans?
- Are output formats specified clearly enough that the downstream sub-plan can consume them?
- Are there any outputs that no downstream sub-plan consumes (orphaned work)?
- Are there any prerequisites that no upstream sub-plan produces (missing dependency)?

### 2. File Independence Verification
For sub-plans within the same wave (parallel execution):
- Do any two sub-plans modify the same file? (This is a CRITICAL issue — would cause merge conflicts)
- Do any two sub-plans modify different parts of the same module that could have implicit coupling?

### 3. Gap Detection
- Are there any steps from the original plan that aren't covered by any sub-plan?
- Are there integration tasks (wiring modules together, updating shared configs, running integration tests) that no sub-plan owns?
- After all sub-plans execute, would the original plan's success criteria be met?

### 4. Ordering Risks
- Could any Wave 2+ sub-plan accidentally start before its real dependencies are met? (e.g., it lists plan-1 as a dependency but actually also needs plan-2's output)
- Are there hidden ordering requirements not captured in the wave structure?

### 5. Shared State
- Do any sub-plans read or depend on shared mutable state (global config, database, cache files) that another parallel sub-plan also modifies?
- Are there race conditions possible if parallel sub-plans run simultaneously?

## Output Format

Write to: .plans/<slug>/split/reviews/INTEGRATION-REVIEW.md

# Integration Review

**Date:** [date]
**Sub-plans reviewed:** [count]
**Waves:** [count]
**Verdict:** PASS | ISSUES FOUND

## Handoff Issues
[list any broken handoffs between waves, or "None found"]

## File Independence Issues
[list any shared-file conflicts in parallel sub-plans, or "None found"]

## Coverage Gaps
[list any steps or integration work not covered, or "None found"]

## Ordering Risks
[list any hidden dependencies, or "None found"]

## Shared State Risks
[list any race conditions or shared mutable state issues, or "None found"]

## Assessment
[Overall: are these sub-plans safe to execute as structured?]
```

## Step 4: Collect All Results

Wait for all agents to complete. Then read:
- Each individual sub-plan review: `.plans/<slug>/split/reviews/plan-N-review.md`
- The integration review: `.plans/<slug>/split/reviews/INTEGRATION-REVIEW.md`

## Step 5: Compile the Batch Report

Create `.plans/<slug>/split/reviews/BATCH-REPORT.md`:

```markdown
# Batch Review Report

**Original plan:** [path]
**Sub-plans reviewed:** N
**Review level:** [1/2/3]
**Date:** [date]

## Overall Verdict: [APPROVED / ISSUES FOUND]

## Individual Sub-Plan Verdicts

| Sub-Plan | Focus | Verdict | Major Issues | Minor Issues |
|----------|-------|---------|-------------|-------------|
| plan-1 | [summary] | APPROVED / NEEDS REVISION | 0 | 2 |
| plan-2 | [summary] | APPROVED | 0 | 0 |
| ... | | | | |

## Integration Review

**Verdict:** [PASS / ISSUES FOUND]

| Category | Status | Details |
|----------|--------|---------|
| Handoffs | OK / ISSUE | [brief] |
| File independence | OK / ISSUE | [brief] |
| Coverage gaps | OK / ISSUE | [brief] |
| Ordering risks | OK / ISSUE | [brief] |
| Shared state | OK / ISSUE | [brief] |

## Action Items

[Consolidated list of everything that needs fixing before execution, prioritized:
1. Integration issues (blocking — affects multiple sub-plans)
2. Individual MAJOR issues (blocking — affects one sub-plan)
3. Individual MINOR issues (non-blocking)]

## Execution Readiness

[Can the user proceed with execution? If some sub-plans are approved but others need revision, note which waves can start and which are blocked.]
```

Present the batch report to the user. Highlight any integration issues first — those are the ones individual reviews can't catch.
