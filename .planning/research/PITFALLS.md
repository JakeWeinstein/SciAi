# Pitfalls Research

**Domain:** Claude Code framework for scientific computing research workflows (CLI tool + agents + workflows + state management)
**Researched:** 2026-03-14
**Confidence:** HIGH (based on analysis of GSD source, SciAi plan, and ecosystem research)

## Critical Pitfalls

### Pitfall 1: State Format Mismatch Between GSD and SciAi

**What goes wrong:**
GSD uses markdown (STATE.md with regex-parsed fields) as its source of truth. SciAi plans to use JSON. The plan says "closely adapt GSD patterns," but GSD's state.cjs is built around `stateExtractField()` regex parsing of markdown bold fields (`**Field:** value`). Blindly copying GSD's state management code and "converting" it to JSON will produce either (a) a half-ported hybrid that still regex-parses some things, or (b) a JSON system that doesn't actually leverage JSON's advantages (e.g., still storing flat key-value pairs when nested objects would be better).

**Why it happens:**
The plan says "mirror GSD's patterns" but GSD's patterns are fundamentally markdown-centric. The developer will constantly be deciding whether to port the pattern literally or redesign for JSON, and inconsistent decisions across modules will create a Frankenstein system.

**How to avoid:**
- Design the JSON schemas for `journal.json`, `state.json`, and `config.json` completely before writing any CLI code. These schemas are the API contract.
- Do NOT port GSD's `stateExtractField()` or any regex-based state parsing. Start fresh with `JSON.parse`/`JSON.stringify` + atomic writes.
- Port the *concepts* from GSD (state loading, field updates, session recording) but implement them as pure JSON CRUD operations.
- The design doc phase (already planned) must produce finalized JSON schemas with field types, valid values, and examples.

**Warning signs:**
- Any regex in state.cjs or journal.cjs that parses file content
- Any function that reads a `.md` file to get state (as opposed to rendering one)
- State functions that accept string field names and return string values (instead of typed JSON paths)

**Phase to address:**
Design Review (Phase 0) must finalize JSON schemas. Phase 1 (CLI Tool) must implement pure JSON operations with no markdown parsing.

---

### Pitfall 2: Experiment State Machine Becomes Unenforceable

**What goes wrong:**
The plan defines a state machine with 7 states and specific valid transitions (created -> designed -> running -> analyzed -> interpreting -> complete, plus failed recovery paths). In practice, agents and workflows will bypass `sci-tools.cjs` and directly edit experiment record files or call transitions out of order. The state machine exists in code but is routinely violated, leading to experiments in impossible states (e.g., "complete" with no analysis, "running" with no plan).

**Why it happens:**
Claude Code agents have full filesystem access. When an agent encounters an unexpected state, it often "fixes" things by directly editing files rather than going through the CLI tool. The plan has 19 skills and 20 workflows that all need to consistently use the CLI for state transitions -- any one of them doing a direct file edit breaks the invariant. Additionally, the re-run path (analyzed -> running) and retry path (failed -> running) are subtle and easily confused by agents.

**How to avoid:**
- Every agent definition must include an explicit constraint: "NEVER directly edit journal.json, state.json, or experiment record frontmatter. ALL state mutations go through `sci-tools.cjs`."
- `sci-tools.cjs experiment update-status` must validate the transition and return a clear error with the current state and valid next states when an invalid transition is attempted.
- Add a `last_transition` field to experiment records (timestamp + from_state + to_state) for audit trail.
- The `doctor` command should detect state machine violations (e.g., experiment marked "complete" but never went through "analyzed").
- Make the state machine transitions a lookup table in `experiment.cjs`, not scattered if/else logic.

**Warning signs:**
- Agent definitions that include instructions to "update the experiment status" without specifying the CLI command
- Workflow files that use `Edit` tool on experiment `.md` files for status changes
- Experiments with status "complete" but empty analysis/interpretation sections

**Phase to address:**
Phase 1 (CLI Tool) must implement strict transition validation. Phase 2 (Experiment Lifecycle) must enforce CLI-only mutations in all agent/workflow definitions. Phase 4 (doctor) must detect violations.

---

### Pitfall 3: Context Window Exhaustion from State Loading

**What goes wrong:**
Each workflow loads state.json, journal.json, the active experiment record, hypothesis records, CONTEXT.md, PLAN.md, project CLAUDE.md, toolkit files, and project-research/SUMMARY.md. With 10+ active experiments, 20+ questions, multiple hypotheses, and a growing RESEARCH_LOG.md, the context window fills before the agent does any actual work. The framework becomes unusable at modest scale (15-20 entities).

**Why it happens:**
GSD works with a linear phase structure -- at any point, there's one active phase with a handful of plans. SciAi supports multiple concurrent experiments, a growing question/hypothesis graph, and an ever-expanding research log. The plan doesn't specify what gets loaded vs. what stays on disk. Agents that "load journal.json" will load ALL entities, not just the active experiment's relevant subset.

**How to avoid:**
- `sci-tools.cjs journal status` must return only active/relevant entities, not the full journal. It already plans to do this, but the output format must be terse (IDs + titles + statuses, not full records).
- Workflows must load ONLY the current experiment's records, not all experiments. The `state.json` `active_experiment` field tells which one.
- RESEARCH_LOG.md will grow unbounded. It must never be loaded in full by any workflow. Use `sci-tools.cjs research search --tag X` to load only relevant entries.
- Toolkit files (vocabulary.md, methods.md) should be loaded only when the agent needs domain knowledge, not on every invocation.
- Set a design rule: no single workflow may load more than 5 files before starting work. If it needs more context, it should use CLI queries.

**Warning signs:**
- Workflows that start with "Read journal.json" without filtering
- Agent prompts that say "load all experiment records"
- `sci-tools.cjs journal status` returning full entity records instead of summaries
- Users reporting Claude "forgetting" instructions or producing truncated output

**Phase to address:**
Design Review must specify exactly which files each workflow loads. Phase 1 CLI outputs must be designed for minimal token consumption. Phase 2-3 workflows must use filtered queries, not raw file reads.

---

### Pitfall 4: Skill Creation via skill-creator Produces Inconsistent Skills

**What goes wrong:**
The plan requires all 19 `/sci:*` skills to be created via `/skill-creator:skill-creator`, not hand-written. In practice, the skill-creator generates skills with inconsistent argument handling, varying tool permissions, and different invocation patterns. Some skills properly reference their workflow file; others inline the logic. Some handle `$ARGUMENTS` correctly; others don't. The result is 19 skills that look different, behave differently, and are hard to debug as a set.

**Why it happens:**
`/skill-creator:skill-creator` optimizes each skill independently. It doesn't know about the other 18 skills or that they form a coherent framework. Each skill creation is a separate conversation with separate context. The skill-creator has no concept of "SciAi conventions" unless explicitly told every time.

**How to avoid:**
- Create a "SciAi skill conventions" reference document BEFORE creating any skills. This document specifies: argument format, required frontmatter fields, tool permissions pattern, workflow reference pattern, error handling pattern.
- Create the first 2-3 skills manually to establish the pattern, then use skill-creator for the rest WITH the conventions document in context.
- After all skills are created, do a consistency audit: verify all skills follow the same patterns for argument passing, workflow invocation, and error handling.
- Skills should be thin wrappers that delegate to workflows. If any skill is longer than ~30 lines, it's doing too much.

**Warning signs:**
- Skills that have different `tools:` frontmatter for similar operations
- Skills that inline workflow logic instead of referencing workflow files
- `$ARGUMENTS` handled differently across skills (some parse, some pass through)
- Skills that are significantly different lengths for similar complexity operations

**Phase to address:**
Create the conventions doc during Phase 1 or 2. Skill creation happens at the end of each phase. Consistency audit after Phase 3 when all 19 skills exist.

---

### Pitfall 5: Parallel Subagent File Conflicts During Init and Codebase Mapping

**What goes wrong:**
`init-project.md` spawns parallel `sci-project-researcher` agents (one per user-specified topic) plus a codebase researcher, all with `run_in_background=true`. These agents all write to `.research/project-research/`. Similarly, `map-codebase.md` spawns 4 parallel `sci-codebase-mapper` agents writing to `.research/codebase/`. If any two agents try to update the same file (RESEARCH_LOG.md, SUMMARY.md, or a shared index), the last writer wins and the first writer's content is silently lost.

**Why it happens:**
The plan gives each topic researcher its own output file (e.g., `FINITE_ELEMENTS.md`), which prevents direct file conflicts. But RESEARCH_LOG.md is a shared append log. If two researchers finish simultaneously and both try to append, one append is lost. Atomic writes protect against corruption but NOT against lost updates (write-to-temp-then-rename replaces the entire file, so the second rename overwrites the first's content).

**How to avoid:**
- Parallel researchers must NEVER write to shared files. Each researcher writes ONLY to its own `{TOPIC_NAME}.md` file.
- RESEARCH_LOG.md appends must go through `sci-tools.cjs research append`, which should use file locking (advisory lock via `flock` or a lockfile) or append-only writes (`fs.appendFileSync` instead of read-modify-write).
- The synthesizer runs AFTER all researchers complete (sequential dependency) -- this is already planned and is correct.
- For codebase mapping, each mapper gets a dedicated output file (code.md, methods.md, data.md, concerns.md) -- verify these don't overlap.

**Warning signs:**
- RESEARCH_LOG.md with fewer entries than expected after parallel research
- Two researchers referencing each other's topics (indicating they read stale shared state)
- `sci-tools.cjs research append` using `atomicWriteJSON` (read-modify-write) instead of `fs.appendFileSync`

**Phase to address:**
Phase 1 (CLI Tool) must implement append-safe research log operations. Phase 4 (Supporting Agents) must verify parallel agent output isolation during codebase mapping.

---

### Pitfall 6: results_path Separation Creates Orphaned Data

**What goes wrong:**
Experiment results live in `config.results_path/{E_ID}-slug/` (user's repo), while experiment records live in `.research/experiments/{E_ID}-slug/`. This split means: (a) deleting or moving the user repo breaks all result references, (b) git operations on the user repo don't know about `.research/` state, (c) the `borrow-results.md` workflow stores path references that break if either directory moves, (d) renaming/reorganizing the results directory silently invalidates experiment records.

**Why it happens:**
The separation is architecturally correct (framework state vs. user data), but it creates a coupling that is invisible at the filesystem level. There's no symlink, no lock file, no manifest linking the two locations. The only connection is a string path in experiment record frontmatter.

**How to avoid:**
- The `doctor` command's stale path detection (already planned) is the primary mitigation. It must run automatically during `/sci:resume` and `/sci:status`.
- `config.results_path` should be set during `/sci:init` and stored as a relative path (relative to project root), not absolute. Absolute paths break when projects move.
- Experiment records should store `results_path` as relative to `config.results_path`, not as an absolute path.
- Consider adding a `.sciai-experiment` marker file to each `{E_ID}-slug/` results directory, containing the experiment ID. This allows `doctor` to find relocated directories by searching for these markers.

**Warning signs:**
- `results_path` stored as absolute paths in experiment records
- Users reporting "results not found" after moving their project
- `doctor` finding stale paths frequently

**Phase to address:**
Phase 1 (CLI Tool, config and experiment modules) must enforce relative paths. Phase 4 (doctor) must implement stale path recovery.

---

### Pitfall 7: Over-Engineering the Lifecycle for How Scientists Actually Work

**What goes wrong:**
The plan defines a rigid lifecycle: discuss -> hypothesize -> experiment -> plan -> run -> analyze -> interpret -> close. Real scientific computing work is messier: researchers run quick tests without hypotheses, analyze results mid-experiment, abandon experiments without closing them, re-run with tweaked parameters without formal replanning, and interleave multiple experiments without explicit "switch" commands. The framework becomes a burden rather than a tool -- users bypass it because it demands too much ceremony.

**Why it happens:**
GSD's linear workflow (requirements -> phases -> plans -> tasks -> verify) fits software development well because software has clear "done" states. Scientific research is non-linear by nature. The plan acknowledges this ("conversation-first, not plan-first") but then defines a strict state machine that contradicts it.

**How to avoid:**
- Make every lifecycle step optional except `experiment create`. Users should be able to go from create directly to run (skipping discuss, hypothesize, plan) for quick experiments.
- The quick task system (already planned) is the escape valve -- make sure it's genuinely lightweight (no ceremony).
- Allow "informal" experiments: create with minimal metadata, fill in hypothesis/plan later if the experiment proves interesting.
- The state machine should have a shortcut: `created -> running` (skip designed) for informal experiments.
- Don't nag users about incomplete metadata. The framework tracks it; the user decides when to formalize.

**Warning signs:**
- Users creating quick tasks for work that should be experiments (because experiments feel too heavy)
- Experiments stuck in "created" status indefinitely (users bypassed the framework)
- Users directly running code instead of using `/sci:run` because the pre-flight checks are too onerous

**Phase to address:**
Design Review must validate the state machine allows informal paths. Phase 2 (Experiment Lifecycle) must implement the `created -> running` shortcut. Phase 3 must not add mandatory pre-conditions that block lightweight usage.

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Inline JSON parsing in agents (instead of CLI queries) | Faster agent development | Bypasses validation, breaks state machine guarantees | Never -- all reads should go through CLI |
| Hard-coded paths in workflows | Works for initial development | Breaks when installed to different projects | Only during initial development of Phase 1, must be parameterized before Phase 2 |
| Skipping `atomicWriteJSON` for "simple" writes | Slightly simpler code | File corruption during concurrent agent execution | Never -- even simple writes can race with parallel agents |
| Storing full experiment records in journal.json | Easier status display | journal.json grows unbounded, slow to parse, context-heavy | Never -- journal.json should be an index (ID + title + status), not a full record store |
| Using `fs.writeFileSync` for RESEARCH_LOG.md appends | Simpler than proper append | Lost updates when parallel researchers write | Never -- use `fs.appendFileSync` or a lockfile |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| Claude Code slash commands | Assuming `$ARGUMENTS` is always present and well-formed | Always handle empty/missing `$ARGUMENTS` gracefully; parse before use |
| Claude Code agent spawning (`Agent` tool) | Returning too much data from subagent, filling parent's context | Subagents should return structured, minimal results (IDs, statuses, one-line summaries) |
| `run_in_background` subagents | Assuming they complete in order or can communicate with each other | Each background agent is isolated; coordinate only through filesystem; wait for all before proceeding |
| Claude Code `AskUserQuestion` | Using free-text input when structured options would prevent invalid input | Use `multiSelect` or `select` with pre-defined options wherever possible |
| `sci-tools.cjs` from agent context | Assuming the working directory is the project root | Always resolve paths relative to `.research/` config, not `process.cwd()` |
| Toolkit MANIFEST.json | Assuming toolkits are always installed; crashing when none exist | Always check for MANIFEST.json existence first; return empty list gracefully |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Loading full journal.json on every CLI invocation | Slow CLI responses, context bloat in agents | Lazy-load only requested sections; cache parsed JSON in memory during single CLI invocation | >50 entities in journal |
| RESEARCH_LOG.md as single append file | Slow search, huge context when loaded | Split by month or topic after reaching ~100 entries; search via CLI, never load raw | >100 research entries |
| Doctor running full validation on every resume | 2-5 second delay on session start | Use `--quick` mode (already planned) for resume; full doctor only on explicit request | >20 experiments with cross-references |
| Version history accumulation | Experiment directories with dozens of history files | Archive old history periodically; history is append-only so this is safe | >5 re-runs of single experiment |
| Rendering JOURNAL.md with all entities | Huge markdown file, expensive to generate | Default to active-only rendering (already planned); `--all` only on explicit request | >100 total entities |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Requiring `/clear` between lifecycle steps | Users forget, context bleeds between steps, agents behave unpredictably | Make context clearing automatic within workflows that spawn heavy agents; don't rely on users remembering |
| Experiment IDs as the only identifier (E001, E002) | Users can't remember which experiment is which after 5+ experiments | Always display ID + title together (e.g., "E003: noise robustness"); CLI output should include title |
| Silent state transitions | User doesn't know the experiment status changed | Always echo the transition: "E001: running -> analyzed" with a one-line summary of what happened |
| Discussion phase as a blocking wall | Users who just want to run a quick test feel interrogated | Make discussion genuinely optional and quick to skip (one-keystroke, not multi-step) |
| Jargon-heavy status displays | Status shows "interpreting" but user thinks in terms of "did it work?" | Add plain-English descriptions alongside status: "interpreting (evaluating whether results support your hypothesis)" |

## "Looks Done But Isn't" Checklist

- [ ] **CLI Tool:** All commands return structured JSON (not console.log strings) -- verify every command outputs parseable JSON that agents can consume
- [ ] **Experiment Creation:** `depends_on` circular dependency check actually walks the full graph, not just direct references -- test with A->B->C->A
- [ ] **Atomic Writes:** Every JSON write in every lib module uses `atomicWriteJSON`, not raw `fs.writeFileSync` -- grep for `writeFileSync` to verify
- [ ] **Agent Write Scoping:** `sci-researcher` can ONLY write to `.research/project-research/` -- verify it cannot modify experiment records, journal.json, or state.json
- [ ] **State Machine:** Invalid transitions return useful errors (not just "invalid") -- test every invalid transition pair
- [ ] **Skill Arguments:** All 19 skills handle missing `$ARGUMENTS` without crashing -- test each with no arguments
- [ ] **Relative Paths:** `results_path` is stored relative to project root, not absolute -- check after `/sci:init`
- [ ] **Doctor Completeness:** Doctor detects ALL failure modes listed in its spec (orphaned refs, stale paths, journal/file drift, status inconsistency, broken cross-refs, circular deps) -- test each
- [ ] **Quick Task Archival:** Archive trigger at 15 entries actually works and archived tasks are retrievable via `--all` flag
- [ ] **Install Idempotency:** Running `install.sh` twice doesn't duplicate files or corrupt state -- test reinstall over existing installation

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| State machine violation (experiment in impossible state) | LOW | Run `sci-tools.cjs doctor --fix`; manually set correct status via `experiment update-status`; verify with doctor |
| journal.json corruption (partial write) | LOW | Delete journal.json; rebuild from individual entity files in questions/, hypotheses/, experiments/, findings/ directories; doctor can automate this |
| results_path broken (data moved) | MEDIUM | Run `sci-tools.cjs doctor` to detect; use glob search for relocated files; update experiment records with new paths |
| Parallel agent lost writes (RESEARCH_LOG) | LOW | Re-run the researcher that lost its output; check individual topic files (those are safe from parallel conflicts) |
| Skill inconsistency across 19 commands | HIGH | Must manually audit and rewrite inconsistent skills; no automated fix; prevention is far cheaper |
| Context window exhaustion mid-workflow | MEDIUM | Reduce loaded context (use CLI queries instead of raw file reads); split workflow into smaller steps with `/clear` between them |
| Over-engineered lifecycle rejection by users | HIGH | Requires state machine redesign to add informal paths; add `created -> running` shortcut; reduce mandatory ceremony; may require reworking multiple workflows |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| State Format Mismatch (GSD markdown vs SciAi JSON) | Design Review (Phase 0) | JSON schemas finalized; no regex parsing in any lib module |
| State Machine Unenforceable | Phase 1 (CLI) + Phase 2 (Agents) | Invalid transition test suite passes; grep for direct file edits in agent/workflow definitions returns zero matches |
| Context Window Exhaustion | Design Review + Phase 1 | Each workflow's file load list documented and under 5 files; CLI outputs are terse summaries |
| Skill Inconsistency | Phase 1 (conventions doc) + Post-Phase 3 (audit) | All 19 skills follow documented conventions; uniform argument handling and tool permissions |
| Parallel Agent File Conflicts | Phase 1 (CLI append operations) + Phase 4 (parallel agents) | RESEARCH_LOG.md uses append-safe writes; parallel test with 3+ agents produces expected entry count |
| results_path Orphaned Data | Phase 1 (relative paths) + Phase 4 (doctor) | Paths stored as relative; doctor detects and recovers stale paths; marker files in results directories |
| Over-Engineered Lifecycle | Design Review (state machine) + Phase 2 (implementation) | `created -> running` shortcut exists; quick tasks are genuinely lightweight; no mandatory discussion before run |

## Sources

- GSD source code analysis: `~/.claude/get-shit-done/bin/lib/state.cjs` (markdown regex parsing pattern), `gsd-tools.cjs` (CLI structure)
- [Claude Code Subagents: Common Mistakes & Best Practices](https://claudekit.cc/blog/vc-04-subagents-from-basic-to-deep-dive-i-misunderstood)
- [Claude Code Sub-Agents: Parallel vs Sequential Patterns](https://claudefa.st/blog/guide/agents/sub-agent-best-practices)
- [Node.js writeFile corrupts data with high frequency requests](https://github.com/nodejs/help/issues/2346)
- [Non-atomic writes to .claude.json cause file corruption](https://github.com/anthropics/claude-code/issues/29250)
- [npm write-file-atomic](https://github.com/npm/write-file-atomic)
- [Why do Multi-Agent LLM Systems Fail](https://galileo.ai/blog/multi-agent-llm-systems-fail)
- [State Management in Agentic Workflows](https://agentsarcade.com/blog/state-management-in-agentic-workflows)
- [Claude Code Skills vs Slash Commands 2026](https://yingtu.ai/en/blog/claude-code-skills-vs-slash-commands)
- [How to Use Claude Code Skills Without These 3 Common Mistakes](https://www.mindstudio.ai/blog/claude-code-skills-common-mistakes-guide)
- SciAi implementation plan: `sciaiplan.md` (state machine definition, parallel agent patterns, data separation architecture)

---
*Pitfalls research for: SciAi Claude Code framework for scientific computing research workflows*
*Researched: 2026-03-14*
