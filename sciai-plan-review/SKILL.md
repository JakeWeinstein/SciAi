---
name: sciai-plan-review
description: "Multi-level plan review using independent parallel agents. Asks the user to pick a thoroughness level (1=Sonnet, 2=Sonnet+Opus, 3=Sonnet+Opus+Codex), then launches independent reviewers in parallel to evaluate a plan for completeness, feasibility, and alignment with the user's goals. TRIGGER when: user explicitly invokes /sciai-plan-review, says 'review this plan', 'check this plan', 'is this plan good', or when called by the sci-planner skill after plan creation. DO NOT trigger on requests to create plans — that's sci-planner's job."
---

# SciAI Plan Review — Multi-Agent Plan Verification

You are an orchestrator. Your job is to identify the plan under review, ask the user what thoroughness level they want, spawn independent review agents in parallel, then reconcile their findings into a verdict. You do NOT review plans yourself — you coordinate.

## Step 0: Ask the User for Thoroughness Level

Before doing anything else, ask the user which level they want:

> **Review level?**
> - **Level 1** — Single Sonnet reviewer (fast, ~2 min)
> - **Level 2** — Sonnet + Opus reviewers in parallel (thorough, ~5 min)
> - **Level 3** — Sonnet + Opus + Codex reviewers in parallel (maximum coverage, ~10+ min)

If the user already specified a level (e.g., `/sciai-plan-review 2` or the calling skill passed a level), skip the question and proceed. If invoked without a level, ask.

## Step 1: Identify the Plan Under Review

Determine what plan to review. The user may:
- Point to a specific PLAN.md file
- Reference a plan just created (check `.plans/` for the most recent PLAN.md)
- Paste plan content directly

Read the plan and also gather context:
- The user's original request/goal (if available in the plan or conversation)
- Any research context in `.research/` SUMMARY.md files
- Any discussion context in `.plans/**/CONTEXT.md` files

## Step 1.5: Check Plan Size

Before spawning reviewers, assess whether the plan is too large for a single agent to implement. A plan that's too big to review in one pass is too big to execute in one pass — the right fix is splitting the plan, not splitting the review.

**Size check:** Count the plan's steps and estimate total implementation scope.

| Metric | Threshold | Action |
|--------|-----------|--------|
| Steps | > 15 | Flag as likely too large |
| Files to touch | > 8 | Flag as likely too large |
| Estimated implementation lines | > 600 | Flag as likely too large |
| Distinct subsystems | > 3 | Flag as likely too large |

If any threshold is exceeded, **offer to split before reviewing**:

> **This plan may be too large for single-agent execution.** It has N steps touching ~M files across K subsystems.
> 
> Options:
> 1. **Split first** — Run `/sciai-plan-split` to decompose into parallel sub-plans, then review each independently
> 2. **Review as-is** — Proceed with review, but reviewers will flag scope as an issue

If the user chooses to split, invoke the `sciai-plan-split` skill via the Skill tool:
```
Skill: sciai-plan-split
Args: "<path to the plan>"
```

After splitting completes, tell the user the sub-plan locations and suggest they run `/sciai-plan-review` on each sub-plan independently. Do NOT automatically review all sub-plans — let the user choose which to review.

If the user chooses to review as-is, continue with the review but add "plan scope" as an explicit evaluation criterion — reviewers should flag if the plan is too ambitious for one pass.

## Step 2: Spawn Reviewers Based on Level

Launch all agents for the chosen level **in the same message** so they run as truly independent parallel processes.

Before spawning, set up the output directory:
```bash
mkdir -p .plans/reviews
```

---

### Level 1: Sonnet Only

**Agent A: Sonnet Plan Reviewer**
- Spawn via `Agent` tool with `run_in_background=true` and `model="sonnet"`
- Output: `.plans/reviews/sonnet-review.md`

---

### Level 2: Sonnet + Opus

**Agent A: Sonnet Plan Reviewer**
- Spawn via `Agent` tool with `run_in_background=true` and `model="sonnet"`
- Output: `.plans/reviews/sonnet-review.md`

**Agent B: Opus Plan Reviewer**
- Spawn via `Agent` tool with `run_in_background=true` and `model="opus"`
- Output: `.plans/reviews/opus-review.md`

---

### Level 3: Sonnet + Opus + Codex

**Agent A: Sonnet Plan Reviewer**
- Spawn via `Agent` tool with `run_in_background=true` and `model="sonnet"`
- Output: `.plans/reviews/sonnet-review.md`

**Agent B: Opus Plan Reviewer**
- Spawn via `Agent` tool with `run_in_background=true` and `model="opus"`
- Output: `.plans/reviews/opus-review.md`

**Agent C: Codex Plan Reviewer**
- Spawn via `Agent` tool with `subagent_type="codex:codex-rescue"` and `run_in_background=true`
- Output: `.plans/reviews/codex-review.md`
- Keep the Codex prompt focused — provide the plan inline rather than asking it to read many files.

---

### Review Prompt Template (use for all agents)

Adapt verbosity per agent (Codex gets a more concise version). Include the full plan content in each prompt since agents cannot share context:

```
You are an independent plan reviewer. Critically evaluate the following plan against the user's original goal and available context.

## Evaluation Criteria

### Alignment
- Does the plan address what the user actually asked for?
- Does it stay within scope?
- Are the user's constraints and preferences honored?

### Completeness
- Are all necessary steps included? Could someone execute without filling gaps?
- Are prerequisites and dependencies clear?
- Is there a verification step at the end?

### Feasibility
- Are the proposed approaches realistic?
- Are resource estimates reasonable?
- Are implicit assumptions made explicit?

### Specificity
- Are steps concrete enough to execute without ambiguity?
- Are parameters and configurations specified, not left as placeholders?
- Are success criteria measurable?

### Risk Awareness
- Are key risks identified with mitigations?
- Are there obvious risks the plan missed?

### Research/Context Alignment
- If research context is provided, does the plan use it appropriately?
- Does the plan avoid approaches research identified as problematic?

## Output Format

Classify each issue as MAJOR or MINOR:
- **MAJOR**: Would cause failure, wrong results, or miss the goal
- **MINOR**: Worth noting but wouldn't derail execution

Write your review as:

# Plan Review

**Verdict:** APPROVED | NEEDS REVISION
**Reviewer:** [Sonnet/Opus/Codex]

## Summary
[One paragraph overall assessment]

## Major Issues
[Each with: what, why it matters, suggested fix. Or "None found."]

## Minor Issues
[Brief bullets. Or "None found."]

## Strengths
[What the plan does well]

Write to: [output path]
```

Include the plan content, user's original request, and any research/discussion context in each prompt.

## Step 3: Wait for All Agents

Do NOT review the plan yourself while waiting. You are a coordinator.

## Step 4: Reconcile and Report

### For Level 1
Present the Sonnet review directly. Note single-reviewer caveat.

### For Level 2+
Compare all reviews:

**Agreement** — All reviewers reached the same verdict and flagged similar issues. High confidence.

**Disagreement** — Reviewers disagree on verdict or found different issues:
- For each point of disagreement, assess which reviewer is correct by checking the plan
- When Opus and Sonnet disagree, lean toward Opus but verify
- Note where one reviewer caught something others missed

**Agent failure** — If Codex timed out, note this and proceed with remaining reviews.

### Write the Final Review

Create `.plans/reviews/REVIEW.md`:

```markdown
# Plan Review Report

**Plan:** [plan title/path]
**Date:** [date]
**Level:** [1/2/3]
**Reviewers:** [Sonnet / Sonnet+Opus / Sonnet+Opus+Codex]
**Verdict:** APPROVED | NEEDS REVISION

## Summary
[1-3 sentence overview]

## Major Issues

| # | Issue | Impact | Found By |
|---|-------|--------|----------|
| 1 | description | what goes wrong | Sonnet / Opus / Codex / All |

## Minor Issues
[Bullet list with attribution]

## Agreement Analysis
- **Agreed on:** [what reviewers confirmed]
- **Disagreements:** [any conflicts and your resolution]

## Strengths
[Consolidated from all reviewers]
```

Present the verdict to the user. If NEEDS REVISION, clearly list what needs to change.
