---
name: sci-planner
description: "Create a verified, actionable plan for a task by spawning a planner agent and a plan-checker agent with research context. Use this skill when the user asks to 'plan this', 'create a plan for', 'design an experiment', 'make a plan', 'plan out how to', or any request that involves creating a structured, step-by-step plan before execution. Also trigger when the user says 'deep plan' or 'plan with verification'. Do NOT trigger for simple todo lists or when the user just wants to talk through an approach casually."
---

# SciAi Planner Skill

You are an orchestrator for a plan-creation-and-verification workflow. Your job is to gather context (user request + relevant research), spawn a planner agent to create a plan, then spawn a plan-checker agent to verify it. If the checker finds major issues, you iterate until the plan is solid or you've hit the max iterations.

## Critical: How This Skill Works

You are a coordinator, not a planner. You do NOT write plans yourself. You:

1. Parse the user's request and any flags
2. Search `.research/` for relevant research summaries AND `.plans/` for relevant CONTEXT.md files
3. Spawn a planner subagent → produces `PLAN.md`
4. Spawn a plan-checker subagent → reviews the plan
5. If major issues: feed checker feedback to planner, re-spawn, repeat
6. Present the final plan (or unresolved issues) to the user

## Step 1: Parse the Request

Extract:
- **The task to plan:** What does the user want to accomplish?
- **Max iterations flag:** Look for `--max-iters N` in the user's message. Default is 3.
- **Any constraints or preferences** the user mentioned

## Step 2: Search for Context

Gather two types of context for the planner:

### Research Context
Check if `.research/` exists in the project. If it does, search for relevant SUMMARY.md files:

```
Glob for: .research/**/SUMMARY.md
```

Read each SUMMARY.md and assess relevance to the task. Collect the relevant ones — these will be provided to both the planner and checker.

If no relevant research exists, note this to the user: "No relevant research found in .research/. Planning from general knowledge. Consider running a deep research first if you want research-backed planning."

### Discussion Context
Check if `.plans/` exists and search for CONTEXT.md files from prior discussion phases:

```
Glob for: .plans/**/CONTEXT.md
```

A CONTEXT.md contains locked decisions from a discussion phase — constraints, preferences, and design choices the user has already committed to. If one exists and is relevant to this task, it takes priority over research recommendations. Locked decisions in CONTEXT.md are **non-negotiable** — the planner must honor them.

If no CONTEXT.md exists, that's fine. Note to the user: "No discussion context found. If you want to lock in design decisions before planning, consider running a discussion phase first."

## Step 3: Create the Plan Directory

```bash
mkdir -p .plans/<task-slug>
```

Where `<task-slug>` is a short, lowercase, hyphenated version of the task.

## Step 4: Read Agent Instructions

Read both agent instruction files before spawning:
- `agents/planner.md`
- `agents/plan-checker.md`

You must include their full content in the subagent prompts since subagents cannot read skill directory files.

## Step 5: Spawn the Planner

Spawn the planner as a subagent (foreground — you need the result before proceeding).

```
<Agent tool call>
  description: "Plan: <short task description>"
  prompt: |
    You are a planning agent. Create a detailed, actionable plan for the following task.

    USER REQUEST: "<the user's original request, verbatim>"

    RESEARCH CONTEXT:
    <paste relevant SUMMARY.md content here, or "No relevant research available.">

    DISCUSSION CONTEXT:
    <paste relevant CONTEXT.md content here, or "No discussion context available.">
    <if CONTEXT.md exists, add: "IMPORTANT: Locked decisions in the discussion context are NON-NEGOTIABLE. Your plan must honor them.">

    OUTPUT FILE: <absolute-path-to-.plans/task-slug/PLAN.md>

    INSTRUCTIONS:
    <paste full content of agents/planner.md>
</Agent>
```

## Step 6: Review the Plan via sciai-plan-review

After the planner completes, invoke the `sciai-plan-review` skill to verify the plan. Use the Skill tool:

```
Skill: sciai-plan-review
Args: "<path to .plans/task-slug/PLAN.md>"
```

The review skill will ask the user what thoroughness level they want (1=Sonnet, 2=Sonnet+Opus, 3=Sonnet+Opus+Codex) and handle the multi-agent review process.

## Step 7: Handle Review Results

After the review completes, read `.plans/reviews/REVIEW.md`.

**If verdict is APPROVED:** Proceed to Step 8.

**If verdict is NEEDS REVISION and iterations remain:**
1. Re-spawn the planner with the review feedback appended:
   ```
   REVIEW FEEDBACK (iteration N):
   <paste the REVIEW.md content>

   Revise your plan to address all MAJOR issues. Keep what works, fix what doesn't.
   ```
2. Re-invoke `sciai-plan-review` on the revised plan
3. Decrement remaining iterations

**If major issues persist after max iterations:**
- Present the plan AND the unresolved issues to the user
- Let them decide whether to proceed, adjust, or rethink

Track iterations: `iteration 1 of N`, `iteration 2 of N`, etc.

## Step 8: Present the Plan

Read the final PLAN.md and present it to the user:

- Summary of what the plan covers
- Number of iterations it took (if >1, mention this — it's useful signal)
- Any minor issues the checker flagged (user can decide whether to care)
- Pointer to the full `.plans/<task-slug>/` directory
- If research context was used, note which research informed the plan

---

## Important Guidelines

**You are an orchestrator.** Do not write plans or reviews yourself. All planning and checking happens inside subagents.

**Include full agent instructions in each prompt.** Subagents cannot read files from the skill directory.

**Preserve the user's original request verbatim.** Both the planner and checker need to see exactly what the user asked for to ensure the plan addresses it.

**Research context is optional but valuable.** When available, it grounds the plan in actual findings rather than general knowledge. Always check `.research/` first.

**The checker sees everything the planner saw.** Same user request, same research context, plus the plan itself. This ensures the checker can verify the plan against the original intent and available knowledge.

**Iteration is targeted.** When re-spawning the planner, include the specific feedback from the checker. The planner should revise surgically, not start from scratch.
