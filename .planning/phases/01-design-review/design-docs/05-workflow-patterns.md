# Design Review: Workflow Patterns

## Overview

This document evaluates the workflow orchestration patterns proposed in `sciaiplan.md` -- the top-level layer that ties agents, CLI, and state machine together. Workflows are the user-facing orchestrators: they load context, spawn agents, handle checkpoints, manage state transitions, and coordinate multi-step operations across the experiment lifecycle.

This document builds on all prior locked decisions:

- **DP1-A (plan 01):** JSON source of truth with on-demand markdown views -- workflows read `journal.json` and `state.json` directly
- **DP6-A (plan 01):** Dual source with doctor validation -- workflows must update both JSON and markdown entity files through CLI
- **DP1-A (plan 02):** Group-based CLI dispatch -- workflows call `sci-tools.cjs <group> <command>`
- **DP4-B (plan 02):** JSON default + `--raw` flag -- workflows parse JSON output from CLI
- **DP1-B (plan 03):** Reduced transition map -- workflows trigger transitions within the locked state set
- **DP2-C (plan 03):** Quick experiment type with separate 4-state lifecycle
- **DP7-A (plan 03):** Dependency validation at creation + runtime + doctor
- **DP3-A (plan 04):** Strict three-layer separation (Skill -> Workflow -> Agent -> CLI)
- **DP4-C (plan 04):** GSD-matched permissions -- all agents get Write, selective additions
- **DP6-A (plan 04):** Workflow-mediated agent spawning via Agent tool, no agent-to-agent spawning

The pending PROJECT.md decision "Closely adapt GSD patterns" is addressed across all decision points as it applies to workflow orchestration.

---

## Decision Point 1: Orchestration Flow (How Workflows Coordinate Agents and CLI)

### Context

`sciaiplan.md` describes 20 workflows covering the full research lifecycle: init, resume, pause, status, help, research, discuss, hypothesize, create-experiment, design-experiment, run-experiment, analyze, interpret, close, switch, compare, borrow, writeup, quick-task, and map-codebase. Each workflow follows a pattern: load context (state, journal, experiment record), perform pre-checks, optionally spawn one or more agents, process results, update state via CLI, and present next actions.

The key orchestration question is how workflows structure their agent coordination and CLI interactions -- specifically, the balance between workflow-level logic and agent-delegated work.

### GSD Comparison

GSD has ~12 workflow files. The most complex is `plan-phase.md` (ref: `~/.claude/get-shit-done/workflows/plan-phase.md`), which orchestrates three agents in sequence: researcher -> planner -> plan-checker, with a revision loop (max 3 iterations). GSD's `execute-plan.md` (ref: `~/.claude/get-shit-done/workflows/execute-plan.md`) loads context via `gsd-tools.cjs init execute-phase`, determines checkpoint patterns (A/B/C), and spawns a single executor agent.

Key GSD orchestration patterns:
1. **Init-then-delegate:** Workflow calls `gsd-tools.cjs init <operation>` for all context, then spawns an agent with `<files_to_read>` blocks pointing to relevant paths
2. **Sequential agent chains:** planner -> checker -> revision, with the workflow managing the loop counter and checker output parsing
3. **CLI for context, agents for work:** Workflows call CLI for reads/state-checks, agents call CLI for writes/mutations
4. **Single entry point:** Each workflow is triggered by exactly one skill (slash command)

**What changes from GSD:** SciAi has more workflows (20 vs. ~12) with more varied patterns. Some are trivially thin (show-help, show-status, pause-session call CLI and display output -- no agent needed). Others are complex multi-agent orchestrations (design-experiment has discussion optionality + planner + checker + revision + rejection recovery). GSD's workflows are uniformly substantial; SciAi's span a wider complexity range.

### Alternative A: Uniform Workflow Pattern (every workflow follows the same structure)

Every workflow follows a fixed template:
```
1. Load context (CLI reads + file reads)
2. Pre-checks (state validation, prerequisite verification)
3. Spawn agent (if needed) OR execute inline
4. Process result (parse output, handle errors)
5. Update state (CLI writes)
6. Present next actions (with /clear guidance)
```

- Pros:
  - Predictable structure -- easy to write, review, and debug
  - New workflows follow an established pattern (reduces implementation effort)
  - Consistent user experience (every command has the same feel)
  - Simpler for GSD-adapted patterns (GSD workflows already follow this rough shape)
- Cons:
  - Trivial workflows (show-status, show-help) accumulate unnecessary boilerplate in steps they don't need
  - Complex workflows (design-experiment) must shoehorn multi-agent coordination into a single "spawn agent" step
  - The template is so general it provides little guidance on the hard parts (error handling, revision loops)
  - May lead to "template compliance" over "correct design" -- workflows fit the template rather than solving the problem

### Alternative B: Complexity-Tiered Workflows (thin vs. orchestration)

Classify workflows into two tiers:

**Tier 1 (Thin):** Direct CLI calls + output formatting. No agents. Examples: show-status, show-help, pause-session, switch-experiment.
```
1. Call CLI command(s)
2. Format and present output
3. Suggest next action
```

**Tier 2 (Orchestration):** Agent coordination, state machine transitions, revision loops. Examples: design-experiment, run-experiment, init-project, analyze-results.
```
1. Load context (CLI + file reads)
2. Pre-checks (state, dependencies, prerequisites)
3. Agent coordination (spawn, wait, process, loop)
4. State transitions (CLI writes)
5. Present result with next actions and /clear guidance
```

- Pros:
  - Thin workflows stay lean -- no unnecessary structure
  - Orchestration workflows get dedicated patterns for their complexity
  - Clear signal to implementers: "this is thin" vs. "this needs careful orchestration"
  - Matches `sciaiplan.md`'s natural structure (some workflows are 2-3 steps, others are 10+)
  - Aligns with GSD where `resume-project.md` is lighter weight than `plan-phase.md`
- Cons:
  - Two patterns to learn and maintain (though the thin pattern is trivially simple)
  - Borderline cases (form-hypothesis is mostly CLI calls but may benefit from an agent for quality generation)
  - Risk of thin workflows needing to upgrade to orchestration as features grow (e.g., pause-session later needs to snapshot more state)

### Alternative C: Event-Driven Workflow Composition

Workflows don't call each other directly, but can emit events that the skill layer routes:

```
run-experiment.md:
  1. Execute experiment
  2. On success: emit "experiment-ran" event with experiment ID
  3. Skill layer shows: "Experiment ran. /sci:analyze E{NNN}"

# No automatic chaining -- user triggers next step
```

- Pros:
  - Fully decoupled -- each workflow is independent
  - User always controls the next step (no runaway automation)
  - Simple to reason about (each workflow does one thing)
  - Matches `sciaiplan.md`'s guidance that each step ends with a "next step" suggestion
- Cons:
  - "Events" are just suggesting the next command -- not true event-driven architecture
  - No practical difference from Alternative A or B with "present next actions" as the last step
  - If real event infrastructure were needed, it would be over-engineering for a CLI framework
  - The term "event-driven" implies more infrastructure than exists

**Decision: [TBD]**

---

## Decision Point 2: Context Clearing Points (When to /clear)

### Context

`sciaiplan.md` provides specific context-clearing guidance: clear before `/sci:run` (executor needs fresh context) and heavy implementation work; do NOT clear during research, discussing, hypothesizing, analyzing, interpreting, or natural conversation. This is documented in a planned `references/context-clearing.md`.

Context clearing matters because Claude Code agents accumulate context during a session, and spawning a heavy agent (executor, planner) with stale context degrades quality. Clearing too often disrupts the user's conversational flow with their research partner.

### GSD Comparison

GSD's context clearing is implied by workflow structure rather than explicitly documented. Each workflow ends with a suggestion to `/clear` before the next major operation:

- `discuss-phase.md` (ref: step `confirm_creation`): suggests `/clear first -> fresh context window` before `/gsd:plan-phase`
- `plan-phase.md` (ref: `<offer_next>`): suggests `/clear first -> fresh context window` before `/gsd:execute-phase`
- `execute-plan.md` (ref: step `offer_next`): suggests `/clear` before next plan or next phase

GSD does NOT have a dedicated reference document for context clearing. The guidance is distributed across workflow completion messages. GSD also uses the Agent tool for subagent spawning, which creates a fresh context window automatically for each agent -- the `/clear` suggestion is for the orchestrator's own context between phases.

**What changes from GSD:** SciAi's conversation-first design means users spend more time in natural conversation with Claude (discussing hypotheses, interpreting results) without structured workflow commands. GSD users run `/gsd:*` commands more frequently, creating natural clearing points. SciAi must distinguish between "stay in conversation" operations (research, discuss, hypothesize) and "spawn heavy agent" operations (plan, run) -- GSD's operations are more uniformly heavy.

### Alternative A: Clear Before Heavy Agents Only (sciaiplan.md proposal)

Clear before: `/sci:run`, `/sci:plan` (when spawning planner/executor agents)
Do NOT clear during: `/sci:research`, `/sci:discuss`, `/sci:hypothesize`, `/sci:analyze`, `/sci:interpret`, natural conversation

- Each workflow that spawns a heavy agent includes `/clear` guidance in its pre-action message
- `references/context-clearing.md` documents the full policy
- Pros:
  - Preserves conversational flow -- the core value of SciAi's conversation-first design
  - Only clears when quality degradation is likely (large agent context needs)
  - Matches the user's mental model: "I'm having a conversation" vs. "I'm launching a big operation"
  - Explicit reference document prevents confusion
- Cons:
  - Users may not know which commands are "heavy" without reading the reference
  - If conversation gets very long before `/sci:run`, executor quality may degrade even with `/clear` (accumulated messages are cleared, but the workflow still loads context)
  - The distinction between "heavy" and "light" is implicit and may shift (what if `/sci:analyze` later spawns a heavy analysis agent?)

### Alternative B: Clear Between All Workflow Steps (GSD pattern)

Clear between every major workflow operation, regardless of weight:
- Every workflow completion message includes `/clear` suggestion
- User clears context between discuss -> plan, plan -> run, run -> analyze, etc.

- Pros:
  - Consistent -- user always clears between steps
  - Maximum quality for every operation (fresh context window)
  - No judgment calls about which operations are "heavy"
  - Matches GSD's proven pattern directly
- Cons:
  - Destroys SciAi's conversation-first value proposition -- users can't flow naturally from discussing to hypothesizing to researching
  - Creates friction for lightweight operations (switching experiments, checking status, researching a question)
  - `sciaiplan.md` explicitly lists conversation preservation as a key difference from GSD
  - Users will ignore the guidance for lightweight operations, making the policy inconsistent in practice

### Alternative C: Automatic Context Management via Agent Spawning

No explicit `/clear` guidance. Instead, rely on the Agent tool's built-in fresh context:
- Every workflow that needs clean context spawns an agent (even thin workflows)
- The workflow itself stays lean (just loads context and spawns)
- Agent gets fresh context automatically

- Pros:
  - No user-facing context clearing -- fully transparent
  - Every agent-based operation gets clean context by design
  - Users never need to think about context management
- Cons:
  - Thin workflows (show-status, switch-experiment) don't need agents -- spawning one adds unnecessary latency
  - The orchestrator's own context still accumulates between spawns
  - Agent spawning has overhead (model loading, context setup) that's wasted for simple operations
  - Doesn't address the case where the user has a long conversation before running a workflow

**Decision: [TBD]**

---

## Decision Point 3: AskUserQuestion Usage Patterns

### Context

`sciaiplan.md` uses AskUserQuestion throughout its workflows for structured user interaction: multiSelect for gray area selection (discuss-intent.md), confirmation for plan approval (design-experiment.md), and freeform for research topic input (init-project.md). The question is when to use structured options vs. freeform input, and how to handle the interaction flow.

### GSD Comparison

GSD uses AskUserQuestion extensively (ref: `~/.claude/get-shit-done/workflows/discuss-phase.md`, step `present_gray_areas`):

1. **multiSelect for topic selection:** `present_gray_areas` step uses `multiSelect: true` to let users choose which areas to discuss
2. **Single-select for decisions:** 2-4 concrete options with the recommended choice highlighted
3. **Freeform fallback:** When user selects "Other" or provides freeform text, the workflow switches to plain text conversation (ref: `discuss-phase.md` freeform_rule in questioning.md)
4. **Header constraint:** Headers limited to 12 characters (hard limit)
5. **Continuation checks:** "More questions" / "Next area" pattern after each area discussion

GSD's `references/questioning.md` (ref: `~/.claude/get-shit-done/references/questioning.md`) establishes key principles: options should be concrete not abstract, include "You decide" for Claude discretion areas, and AskUserQuestion should be paused for freeform explanations.

**What changes from GSD:** SciAi's AskUserQuestion usage is similar in structure but different in context. GSD asks about software features ("Cards vs list vs timeline?"); SciAi asks about scientific design choices ("Vary noise level or solver parameters?", "Single run or ensemble?"). The interaction patterns are the same, but the option content is domain-agnostic (populated from hypothesis, toolkit, and research context).

### Alternative A: GSD-Matched Patterns (adapt directly)

Use the same AskUserQuestion patterns as GSD with domain-agnostic option generation:

| Pattern | When | Example |
|---|---|---|
| multiSelect | Topic/area selection | "Which aspects of the experiment to discuss?" |
| Single-select (2-4 options) | Decision points | "How should dependencies be handled?" with concrete options |
| Confirmation | Pre-action gates | "Run experiment E003? Dependencies: E001 (complete), E002 (complete)" |
| Freeform fallback | User wants to explain | Switch to plain text per questioning.md freeform_rule |

- Pros:
  - Proven patterns from GSD -- no reinvention needed
  - questioning.md principles transfer directly (concrete options, freeform fallback, 12-char headers)
  - Option content comes from loaded context (hypotheses, toolkit methods, research findings) -- domain-agnostic by construction
  - The freeform rule prevents forcing structured choices when users want to think out loud
- Cons:
  - GSD's patterns are optimized for software feature decisions, which tend to have 2-3 clear alternatives; scientific design decisions may have more nuanced option spaces
  - 12-character header limit may be restrictive for scientific terminology (but abbreviation works)
  - No guidance on when to use AskUserQuestion vs. when to just ask a plain question (GSD relies on the discuss-phase workflow for most user interaction)

### Alternative B: Expanded Pattern Set with Scientific Additions

Add SciAi-specific AskUserQuestion patterns beyond GSD's set:

| Pattern | When | Example |
|---|---|---|
| (All GSD patterns from Alternative A) | Same as above | Same as above |
| Parameter range selection | Experiment design | "Noise levels: [0.01, 0.05, 0.1] or [0.001 to 0.1 log-spaced]?" |
| Confidence assessment | Interpretation | "How confident in this finding? High / Medium / Low / Inconclusive" |
| Recovery path selection | Failure recovery | "E003 failed. Replan / Retry / Research the issue / Abandon?" |

- Pros:
  - Captures research-specific interaction patterns that GSD doesn't need
  - Recovery path selection formalizes `sciaiplan.md`'s failure recovery options
  - Confidence assessment ties into the finding record's `confidence` field
  - Parameter range selection helps the planner understand user intent
- Cons:
  - More patterns to document and maintain
  - Parameter range selection may be over-structured (users might prefer freeform: "vary noise from 0.01 to 0.1")
  - Confidence assessment could feel clinical rather than conversational
  - These patterns emerge naturally from the domain without needing formal AskUserQuestion templates -- a good agent will ask these questions regardless

### Alternative C: Minimal AskUserQuestion (prefer conversational flow)

Use AskUserQuestion only for critical gates (pre-action confirmations, blocking decisions). All exploratory interaction uses plain text conversation.

- AskUserQuestion for: "Run experiment E003?", "Approve plan?", "How to handle failure?"
- Plain text for: discussing hypotheses, exploring design choices, interpreting results
- Pros:
  - Preserves SciAi's conversation-first philosophy more naturally
  - Users aren't forced into structured choices during exploratory thinking
  - Simpler implementation -- fewer AskUserQuestion call sites
  - Matches how scientists actually discuss: open-ended conversation, not multiple choice
- Cons:
  - Loss of the multiSelect gray area pattern that GSD uses effectively in discuss-phase
  - Freeform conversations are harder for downstream agents to parse (decisions are buried in conversation, not captured in structured selections)
  - CONTEXT.md decisions may be less precise without structured selection
  - GSD's structured approach is battle-tested; removing it risks less captured context

**Decision: [TBD]**

---

## Decision Point 4: Agent Spawning Rules Within Workflows

### Context

`sciaiplan.md` describes workflows that spawn agents for substantial work (planning, execution, research, debugging) and workflows that handle operations inline (status display, session pause, experiment switching). The locked decision from plan 04 (DP6-A) establishes that only workflows spawn agents, never agent-to-agent.

The question here is more granular: within a workflow, what criteria determine whether to spawn an agent or handle the work inline? Some borderline cases exist: form-hypothesis.md could be a CLI-only operation (generate ID, write template file) or could benefit from an agent (better hypothesis articulation). analyze-results.md could be a thin orchestrator around an executor agent or could do analysis inline.

### GSD Comparison

GSD spawns agents for:
- **Research:** `plan-phase.md` spawns `gsd-phase-researcher` (substantial work: web search, codebase analysis, document production)
- **Planning:** `plan-phase.md` spawns `gsd-planner` (substantial work: task decomposition, dependency analysis, frontmatter construction)
- **Verification:** `plan-phase.md` spawns `gsd-plan-checker` (moderate work: multi-dimensional plan review)
- **Execution:** `execute-plan.md` spawns `gsd-executor` (substantial work: code implementation, testing, committing)

GSD does NOT spawn agents for:
- `resume-project.md` -- reads state, presents status, offers options (all inline)
- `discuss-phase.md` -- interactive conversation with user (runs in main context, not subagent)

**The implicit GSD rule:** Spawn an agent when the work requires a focused role (researcher, planner, executor, checker) with role-specific instructions that benefit from a fresh context window. Handle inline when the work is state management, user interaction, or simple CLI coordination.

**What changes from GSD:** SciAi has more candidate operations for agent spawning. `analyze-results.md` involves data analysis that may benefit from a focused agent. `interpret-results.md` involves scientific reasoning that may benefit from toolkit context. `form-hypothesis.md` involves articulating a falsifiable claim. GSD doesn't have equivalents to these -- they're research-domain operations.

### Alternative A: Spawn for Focused Roles Only (GSD-adapted rule)

Spawn agents when:
1. The work requires a specific role definition with role-specific instructions (planner, executor, researcher, debugger, plan-checker)
2. The work benefits from a fresh context window (heavy processing, focused task)
3. The work should NOT have access to the full conversation history (isolation for quality)

Handle inline when:
1. The work is user interaction (discuss, hypothesize, interpret)
2. The work is state management (pause, switch, status)
3. The work is primarily CLI calls with formatting (show-help, compare)

Borderline cases resolved:
- `form-hypothesis.md`: **inline** -- primarily user interaction + CLI call
- `analyze-results.md`: **spawn executor** -- data analysis is focused work
- `interpret-results.md`: **inline** -- interpretation involves user dialog about evidence
- `close-experiment.md`: **inline** -- CLI calls + validation
- `generate-writeup.md`: **spawn executor** -- document generation is focused work

- Pros:
  - Clear rule: "has a named agent role?" -> spawn; "user interaction or CLI plumbing?" -> inline
  - Matches GSD's proven heuristic
  - Minimizes agent spawning overhead for lightweight operations
  - User interaction stays in main context where conversation history is available
- Cons:
  - `analyze-results.md` reusing the executor agent for analysis blurs the executor's role (it's designed for code implementation, not data analysis)
  - No dedicated analysis agent in the 8-agent lineup -- the closest is the executor
  - If interpretation later needs heavy reasoning, the inline decision may need revisiting

### Alternative B: Spawn for All Non-Trivial Work (aggressive spawning)

Spawn agents for any workflow step that produces a substantive artifact or requires domain reasoning:
- Planning, execution, research, debugging (same as Alternative A)
- Analysis (spawn executor or a dedicated analysis-executor)
- Interpretation (spawn a dedicated interpreter agent)
- Hypothesis formation (spawn researcher for articulation assistance)
- Writeup generation (spawn a dedicated writer agent)

- Pros:
  - Every substantive operation gets fresh context and focused role instructions
  - Maximum quality for each operation (isolated, role-specific)
  - Clear rule: "produces an artifact?" -> spawn
- Cons:
  - Many more agent spawns = higher latency and token cost
  - Requires more agent definitions (analysis agent, interpreter agent, writer agent) beyond the 8 in sciaiplan.md
  - Hypothesis formation as an agent spawn removes it from the user conversation -- but users want to discuss hypotheses interactively
  - Interpretation as an agent spawn loses the conversation context that informs interpretation
  - Over-spawning fragments the user experience (too many "spawning agent..." transitions)

### Alternative C: Dynamic Spawning Based on Complexity Assessment

Workflows assess operation complexity at runtime and decide whether to spawn:

```
If (estimated tokens > threshold OR domain knowledge required):
  Spawn agent with fresh context
Else:
  Handle inline in workflow
```

- Threshold could be based on: number of files to process, experiment complexity, analysis size
- Pros:
  - Adaptive -- simple experiments get fast inline handling, complex ones get dedicated agents
  - Reduces unnecessary spawning for trivial operations
  - Could optimize token usage by avoiding agent overhead for small tasks
- Cons:
  - Complexity assessment adds its own overhead and logic
  - Thresholds are hard to calibrate correctly
  - Non-deterministic behavior (same operation may spawn or not depending on context) confuses users
  - Debugging issues across spawn/inline paths is harder
  - Over-engineering for v0.1.0 -- static rules are simpler and sufficient

**Decision: [TBD]**

---

## Decision Point 5: Skill-Workflow Mapping

### Context

`sciaiplan.md` proposes a roughly 1:1 mapping between skills (slash commands) and workflows: `/sci:init` -> `init-project.md`, `/sci:run` -> `run-experiment.md`, etc. There are 19 skills and 20 workflows (map-codebase.md is invoked from init-project.md, not directly from a skill). The question is whether this 1:1 pattern is correct, or whether some skills should map to multiple workflows or share workflows.

### GSD Comparison

GSD's skill-to-workflow mapping is predominantly 1:1:
- `/gsd:new-project` -> `new-project.md`
- `/gsd:discuss-phase` -> `discuss-phase.md`
- `/gsd:plan-phase` -> `plan-phase.md`
- `/gsd:execute-phase` -> `execute-plan.md`
- `/gsd:resume` -> `resume-project.md`

GSD has a few skills that don't map to workflow files (they're handled inline in the skill definition or by simple tool calls), but the dominant pattern is 1:1.

**What changes from GSD:** SciAi has nearly twice as many workflows. Some are very thin (show-help.md is essentially a formatted print statement). The 1:1 mapping means 20 workflow files to maintain, some of which may be under 20 lines.

### Alternative A: 1:1 Skill-Workflow Mapping (sciaiplan.md proposal)

Every skill has its own workflow file. 19 skills, 20 workflow files (map-codebase called from init, not a skill).

- Pros:
  - Simple mental model: every skill has one workflow, every workflow does one thing
  - Easy to find the code for any command (grep for the skill name)
  - Workflow files can be read independently -- no shared logic to trace
  - Matches GSD's pattern
  - Each workflow can evolve independently without affecting others
- Cons:
  - Thin workflows (show-help, show-status, pause-session) are trivially small files that add maintenance surface
  - 20 files is a lot to maintain (GSD has ~12)
  - Some workflows share patterns (init-project and create-experiment both set up directories and initialize entities)
  - No code reuse between similar workflows

### Alternative B: Grouped Workflows (one workflow handles related commands)

Group related commands into shared workflows with internal routing:

```
session.md:       /sci:init, /sci:resume, /sci:pause, /sci:status, /sci:help
experiment.md:    /sci:experiment, /sci:plan, /sci:run, /sci:analyze, /sci:interpret, /sci:close
research.md:      /sci:research, /sci:hypothesize, /sci:discuss
utility.md:       /sci:switch, /sci:compare, /sci:borrow, /sci:writeup, /sci:quick
```

4 workflow files instead of 20, with internal dispatch based on skill arguments.

- Pros:
  - Fewer files to maintain (4 vs. 20)
  - Related workflows can share context-loading logic
  - The experiment lifecycle is visible in one file (create -> plan -> run -> analyze -> interpret -> close)
  - Shared patterns (error handling, state checking) are naturally co-located
- Cons:
  - Large files (experiment.md would be 500+ lines)
  - Harder to find the code for a specific command (must navigate within the file)
  - One broken workflow can affect all commands in the group
  - Violates GSD's pattern of separate, focused workflow files
  - Internal routing adds complexity (must parse which subcommand was invoked)
  - Harder for agents to read (loading experiment.md for just /sci:close wastes context tokens)

### Alternative C: 1:1 with Shared Utility Module

Keep 1:1 mapping but extract common patterns into a shared utility file:

```
workflows/
  _shared.md          # Common patterns (context loading, state checking, next-action display)
  init-project.md     # References _shared.md patterns
  run-experiment.md   # References _shared.md patterns
  show-status.md      # References _shared.md patterns
  ...
```

- Pros:
  - Each skill still has its own file (easy to find)
  - Common patterns are documented once (DRY)
  - Thin workflows can reference shared patterns instead of reimplementing them
  - Evolves naturally -- extract to _shared.md when patterns repeat
- Cons:
  - Shared utility file becomes a dependency for all workflows -- changes to it affect everything
  - Workflow files are markdown instructions, not code -- "referencing" shared patterns is imprecise (it's prose, not imports)
  - GSD doesn't have a shared workflow utility file (each workflow is self-contained)
  - Risk of the shared file growing into an unwieldy "commons" module

**Decision: [TBD]**

---

## Decision Point 6: Discussion Phase Optionality

### Context

`sciaiplan.md` proposes a discussion phase (`/sci:discuss`) before experiment planning, mirroring GSD's `/gsd:discuss-phase`. The discussion captures user intent, identifies gray areas, and produces a CONTEXT.md with locked decisions. This is explicitly optional in `sciaiplan.md`: controllable via `config.workflow.discussion: true/false` and a `--no-discuss` flag on `/sci:plan`.

The question is how the discussion phase interacts with the planning workflow and what happens when it's skipped.

### GSD Comparison

GSD's discussion phase (`discuss-phase.md`, ref: `~/.claude/get-shit-done/workflows/discuss-phase.md`) is optional:
- `plan-phase.md` (step 4) checks for CONTEXT.md existence
- If missing: AskUserQuestion with options "Continue without context" or "Run discuss-phase first"
- If exists: loads it and passes to all downstream agents
- No `--no-discuss` flag in GSD -- the optionality is handled by whether the user ran discuss-phase before plan-phase

GSD's `discuss-phase.md` process:
1. Initialize from roadmap
2. Check for existing context
3. Load prior decisions from earlier phases
4. Scout codebase for relevant patterns
5. Analyze phase for gray areas
6. Present gray areas with AskUserQuestion (multiSelect)
7. Discuss each selected area (4 questions per area, then "more or next?")
8. Write CONTEXT.md
9. Commit and suggest next step

**What changes from GSD:** SciAi applies the discussion phase at the experiment level (not the phase level). An experiment's CONTEXT.md captures design decisions for that specific experiment. GSD's CONTEXT.md captures decisions for an entire implementation phase containing multiple plans. SciAi's discussion is more focused (one experiment vs. multiple plans) but more frequent (potentially every experiment).

### Alternative A: Config Toggle + Flag + Prompt (sciaiplan.md proposal)

Three mechanisms for optionality:
1. **Config toggle:** `config.workflow.discussion: false` disables the discussion prompt globally
2. **Flag:** `--no-discuss` on `/sci:plan` skips discussion for a single invocation
3. **Prompt:** If neither toggle nor flag, `design-experiment.md` checks for CONTEXT.md and prompts "Continue without context?" or "Run discuss first?"

- Pros:
  - Maximum flexibility -- users can control at global, per-invocation, and per-experiment levels
  - The prompt (option 3) is the GSD pattern -- proven and natural
  - Config toggle handles the case where a team always skips discussion
  - `--no-discuss` flag handles quick experiments where discussion is overhead
- Cons:
  - Three mechanisms is complex -- users may not know which one is controlling behavior
  - Config toggle + flag + prompt interact in potentially confusing ways (if config says false, does --discuss override?)
  - GSD manages with just the prompt mechanism (no config toggle or flag) and it works fine
  - The config toggle is rarely needed -- most users will decide per-experiment

### Alternative B: Prompt Only (GSD pattern)

Single mechanism: `design-experiment.md` checks for CONTEXT.md. If missing, prompts. If present, uses it. No config toggle, no flag.

- Pros:
  - Simplest -- one mechanism, always the same behavior
  - Proven in GSD
  - No config surface area to maintain
  - User always gets the choice at the relevant moment (when planning, not during config setup)
  - Avoids configuration interaction bugs
- Cons:
  - Users who always skip discussion must dismiss the prompt every time (minor friction)
  - No way to enforce discussion for a team (config toggle is useful for research teams that want mandatory discussion)
  - Loses the `--no-discuss` convenience for scripted/automated workflows

### Alternative C: Smart Default with Explicit Override

The workflow checks experiment type (DP2-C: standard vs. quick) and defaults differently:
- **Standard experiments:** Discussion prompt shown (like GSD)
- **Quick experiments:** Discussion skipped by default (quick experiments are inherently low-ceremony)
- **Override:** `--discuss` flag forces discussion for quick experiments; `--no-discuss` skips for standard

- Pros:
  - Quick experiments get fast treatment automatically (no prompt)
  - Standard experiments get the discussion prompt (important for well-designed research)
  - Experiment type (already decided in DP2-C) determines behavior -- consistent with the dual lifecycle
  - Overrides exist for edge cases
- Cons:
  - Couples discussion optionality to experiment type -- what if a user wants quick experiments with discussion?
  - Two override flags (--discuss, --no-discuss) is more surface area than needed
  - The distinction may not align with user intent: "quick" means "short lifecycle," not necessarily "no discussion"
  - Adds complexity compared to the simple prompt pattern

**Decision: [TBD]**

---

## Pending PROJECT.md Decisions Addressed

| Pending Decision | Addressed In |
|---|---|
| Closely adapt GSD patterns (as applied to workflow orchestration) | All decision points include GSD Comparison sections analyzing what to adapt vs. change |

The other two pending decisions ("JSON as source of truth" resolved in plan 01 DP1-A, "Domain-agnostic agents + toolkit plugins" resolved in plan 04 DP1-C and DP2-A) are already resolved. This document completes the GSD pattern adaptation assessment across all 5 design documents.

---

## GSD Source Files Referenced

| File | Referenced In | Purpose |
|---|---|---|
| `~/.claude/get-shit-done/workflows/discuss-phase.md` | Decision Points 1, 3, 6 | Discussion orchestration: gray area identification, AskUserQuestion multiSelect, CONTEXT.md production, freeform fallback rule |
| `~/.claude/get-shit-done/workflows/plan-phase.md` | Decision Points 1, 4, 6 | Planning orchestration: sequential researcher -> planner -> checker chain, revision loop, CONTEXT.md check, agent spawning pattern |
| `~/.claude/get-shit-done/workflows/execute-plan.md` | Decision Points 1, 2, 4 | Execution orchestration: init context loading, checkpoint patterns (A/B/C), single executor agent spawn, /clear suggestion in offer_next |
| `~/.claude/get-shit-done/workflows/resume-project.md` | Decision Points 1, 2 | Session restoration: inline state reading (no agent spawn), incomplete work detection, contextual next actions |
| `~/.claude/get-shit-done/references/questioning.md` | Decision Point 3 | User interaction principles: concrete options, freeform fallback, 12-char header limit, anti-patterns for questioning |

Note: GSD's workflow patterns are the baseline for all 6 decision points. SciAi's 20 workflows span a wider complexity range than GSD's ~12, and the conversation-first design creates different context clearing and user interaction needs. The key adaptation question throughout is: where does GSD's pattern transfer directly, and where does the research domain require divergence?
