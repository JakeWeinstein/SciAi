# Design Review: Agent Architecture

## Overview

This document evaluates the agent architecture proposed in `sciaiplan.md` -- the layer that consumes the CLI tool and operates within the state machine. Agents are the primary actors in SciAi: they research questions, plan experiments, execute code, debug failures, and synthesize findings. Their architecture determines how domain knowledge enters the system, how agents interact with each other and the CLI, what permissions constrain their actions, and how they are spawned.

This document builds on all prior locked decisions:

- **DP1-A (plan 01):** JSON source of truth with on-demand markdown views -- agents read `journal.json` and entity markdown files
- **DP2-A (plan 01):** Four parallel arrays in journal.json -- agents query by entity type
- **DP6-A (plan 01):** Dual source with doctor validation -- agents may read both JSON and markdown
- **DP7-A (plan 01):** Bidirectional ID arrays -- agents see full relationship context in entity frontmatter
- **DP1-A (plan 02):** Group-based CLI dispatch -- agents call `sci-tools.cjs <group> <command>`
- **DP2-A (plan 02):** Nine lib modules -- agents interact with specific modules via CLI commands
- **DP4-B (plan 02):** JSON default + `--raw` flag -- agents parse JSON output from CLI calls
- **DP5-A (plan 02):** Binary exit codes -- agents check `$?` for success/failure
- **DP1-B (plan 03):** Reduced transition map -- agents trigger transitions within the locked state set
- **DP2-C (plan 03):** Quick experiment type -- agents must handle dual lifecycle (standard 7-state, quick 4-state)
- **DP7-A (plan 03):** Dependency validation at creation + runtime -- agents respect dependency constraints

The pending PROJECT.md decision "Domain-agnostic agents + toolkit plugins" is directly addressed in Decision Point 1.

---

## Decision Point 1: Domain-Agnostic Agent Design (How Agents Discover Domain Knowledge)

### Context

`sciaiplan.md` proposes that all 8 agents are domain-agnostic: no built-in assumptions about specific numerical methods, problem formulations, or scientific domains. Instead, domain knowledge enters via three channels: (1) toolkit files discovered through `sci-tools.cjs toolkit list`, (2) project CLAUDE.md for project-specific conventions, and (3) accumulated research files in `.research/project-research/`.

This resolves the pending PROJECT.md decision: "Domain-agnostic agents + toolkit plugins."

### GSD Comparison

GSD agents (ref: `~/.claude/agents/gsd-executor.md`, `gsd-planner.md`, `gsd-phase-researcher.md`) are already domain-agnostic in practice -- they contain no project-specific knowledge. Instead, GSD agents discover project context through:

1. **`./CLAUDE.md`** -- project instructions read at agent startup (ref: `gsd-executor.md` lines 28-30, `<project_context>` section)
2. **`.claude/skills/` directory** -- agents check for project skills and load `SKILL.md` indexes (ref: `gsd-executor.md` lines 32-39)
3. **RESEARCH.md** -- the phase researcher produces a research document that the planner consumes (ref: `gsd-phase-researcher.md` lines 17-19)
4. **CONTEXT.md** -- user decisions from the discussion phase (ref: `gsd-planner.md` lines 30-31)

GSD has no toolkit system -- domain knowledge is entirely in `CLAUDE.md`, skills, and research. GSD also has no `MANIFEST.json` discovery mechanism; skills are found by directory listing.

**What changes from GSD:** SciAi adds the toolkit layer as a structured way to deliver domain-specific vocabulary, methods, diagnostics, and templates. This is new infrastructure that GSD does not need (GSD targets software engineering, which is the agent's native domain). SciAi targets scientific computing domains (PDE solvers, electrochemistry, etc.) that Claude cannot reason about without explicit domain context.

### Alternative A: Three-Channel Discovery (sciaiplan.md proposal)

Agents discover domain knowledge through three channels, checked in order:
1. **Project CLAUDE.md** -- project conventions, always read first
2. **Toolkit files** -- structured domain knowledge discovered via `sci-tools.cjs toolkit list` + `toolkit load {name}`, provides TOOLKIT.md (index), vocabulary.md, methods.md, diagnostics.md
3. **Research files** -- accumulated `.research/project-research/SUMMARY.md` and `RESEARCH_LOG.md` from prior `/sci:research` calls

- Pros:
  - Clean separation: project conventions (CLAUDE.md), structured domain knowledge (toolkits), accumulated research (research files)
  - Toolkits are portable and reusable across projects (install the same PDE toolkit in multiple repos)
  - CLI-mediated discovery (`toolkit list`) means agents don't scan the filesystem speculatively
  - Each channel is optional -- agents work without toolkits (just less domain-aware)
  - Addresses the "how do agents learn about PDE solvers?" question explicitly
- Cons:
  - Three knowledge sources to read on every agent spawn -- context cost scales with toolkit size
  - Toolkit structure (TOOLKIT.md, vocabulary.md, methods.md) is rigid -- domains that don't fit this structure need workarounds
  - Research files grow unbounded -- `RESEARCH_LOG.md` may become too large for agent context windows
  - No prioritization mechanism -- if CLAUDE.md, toolkit, and research conflict, which wins?

### Alternative B: Two-Channel Discovery (CLAUDE.md + Research Files Only)

Remove the toolkit layer entirely. Domain knowledge enters through:
1. **Project CLAUDE.md** -- project conventions AND domain-specific vocabulary/methods (embedded directly)
2. **Research files** -- accumulated research from `/sci:research` calls

- Pros:
  - Simpler architecture -- no toolkit system to build, install, validate, or discover
  - CLAUDE.md is already the established pattern in GSD and Claude Code generally
  - Domain knowledge can be added incrementally to CLAUDE.md as the project evolves
  - Fewer moving parts for v0.1.0 -- toolkit system can be added later if needed
  - No `sci-tools.cjs toolkit *` commands needed -- reduces CLI surface area
- Cons:
  - CLAUDE.md becomes bloated for knowledge-heavy domains (PDE methods vocabulary alone could be hundreds of lines)
  - Domain knowledge is not reusable across projects (each project maintains its own CLAUDE.md)
  - No structured format for domain knowledge -- CLAUDE.md is freeform, agents must interpret it
  - Research files are append-only logs, not curated references -- domain fundamentals get buried in session-specific findings
  - Loses the "install a toolkit" user experience that makes domain onboarding explicit

### Alternative C: Four-Channel Discovery (Add Codebase Context)

Extend sciaiplan.md's three channels with a fourth:
1. **Project CLAUDE.md** -- project conventions
2. **Toolkit files** -- structured domain knowledge
3. **Research files** -- accumulated findings
4. **Codebase context** -- `.research/codebase/` files from `sci-codebase-mapper` (architecture.md, methods.md, conventions.md, stack.md)

- Pros:
  - Agents have full context: project rules, domain knowledge, research findings, AND codebase structure
  - Codebase mapper output is specifically designed for agent consumption (concise summaries)
  - The executor and debugger agents benefit most from codebase context (knowing where code lives)
  - `.research/codebase/` files are already in sciaiplan.md's file tree -- this just makes them an explicit discovery channel
- Cons:
  - Four knowledge sources per agent spawn is a significant context cost
  - Codebase context may be stale if the codebase changes without re-mapping
  - Not all agents need codebase context (researcher, plan-checker don't interact with code directly)
  - Adds complexity without clear benefit over agents reading codebase files on demand (which they already can via Read/Grep/Glob tools)
  - GSD agents access the codebase directly via tools rather than through pre-computed summaries

**Decision: [TBD]**

---

## Decision Point 2: Toolkit Discovery Protocol

### Context

`sciaiplan.md` proposes a MANIFEST.json-based toolkit discovery system: agents call `sci-tools.cjs toolkit list` to discover installed toolkits, then `toolkit load {name}` to get the TOOLKIT.md path. Toolkits are installed via `toolkit install {name} --source {path}`, validated via `toolkit validate {name}`, and registered in `.research/toolkits/MANIFEST.json`.

This decision point is only relevant if Decision Point 1 selects an alternative that includes toolkits (A or C). If Alternative B (no toolkits) is selected, this decision point is moot.

### GSD Comparison

GSD has no toolkit system. The closest analogue is GSD's skill discovery: agents check `.claude/skills/` for subdirectories, read `SKILL.md` index files (ref: `gsd-executor.md` lines 32-39), and load specific `rules/*.md` files as needed. This is directory-based discovery (list + read), not registry-based (MANIFEST.json lookup).

GSD's `install.sh` tracks installed files via `.claude/gsd-file-manifest.json` with SHA256 hashes (ref: `sciaiplan.md` line 707) -- this is file-level tracking for idempotent installation, not a runtime discovery mechanism.

**What changes from GSD:** SciAi's MANIFEST.json centralizes toolkit metadata in a single file rather than relying on directory structure. This adds a registry layer that GSD's skill system does not have.

### Alternative A: MANIFEST.json Registry (sciaiplan.md proposal)

```json
{
  "active_toolkits": ["pde-inverse"],
  "toolkits": {
    "pde-inverse": {
      "path": "pde-inverse/",
      "index": "TOOLKIT.md",
      "provides": ["vocabulary", "methods", "diagnostics", "templates"]
    }
  }
}
```

- Discovery: `sci-tools.cjs toolkit list` reads MANIFEST.json, returns active toolkits
- Loading: `sci-tools.cjs toolkit load {name}` returns the path to TOOLKIT.md
- Install: copies toolkit directory, validates structure, updates MANIFEST.json
- Pros:
  - Centralized registry -- single source of truth for what's installed
  - `provides` array lets agents know what knowledge types are available without reading files
  - `active_toolkits` enables enabling/disabling toolkits without uninstalling
  - CLI-mediated discovery prevents agents from scanning `.research/toolkits/` directly
  - Validation on install ensures toolkit structure is correct before agents try to use it
- Cons:
  - MANIFEST.json can desync from actual toolkit directories (toolkit deleted but registry not updated)
  - Another file that doctor must validate for consistency
  - Registry adds indirection -- agents could just read `TOOLKIT.md` files directly from known paths
  - The `provides` array is metadata that must be maintained alongside actual files
  - Over-engineering for projects with 0-2 toolkits (which is the expected norm)

### Alternative B: Directory Convention Discovery (GSD skill pattern)

No MANIFEST.json. Agents discover toolkits by listing `.research/toolkits/*/TOOLKIT.md`:

```bash
# Agent discovery
ls .research/toolkits/*/TOOLKIT.md 2>/dev/null
```

- Pros:
  - Simpler -- no registry file to maintain or validate
  - Filesystem IS the registry -- no desync possible
  - Follows GSD's skill discovery pattern (directory listing, not registry lookup)
  - Installation is just copying a directory -- no registration step
  - Doctor doesn't need to validate a registry file
- Cons:
  - No `active_toolkits` concept -- all installed toolkits are always active
  - No `provides` metadata -- agents must read TOOLKIT.md to discover what's available
  - Directory listing is marginally slower than JSON lookup (irrelevant at SciAi's scale)
  - No CLI validation on install -- malformed toolkits are discovered at use time, not install time
  - Harder to list toolkits in a single CLI command without a dedicated implementation

### Alternative C: CLI-Registered Discovery with Lightweight Config

Toolkits registered in `config.json` (not a separate MANIFEST.json):

```json
{
  "version": "0.1.0",
  "toolkits": ["pde-inverse"],
  ...
}
```

- `sci-tools.cjs toolkit list` reads `config.json` and resolves paths by convention (`.research/toolkits/{name}/TOOLKIT.md`)
- Pros:
  - No additional file -- uses existing config.json (locked DP4-C, minimal + extensible)
  - Simple array -- just toolkit names, paths derived by convention
  - Enabling/disabling is editing config.json (which is already the configuration file)
  - Fewer files for doctor to validate
- Cons:
  - Mixes framework configuration (model_profile, workflow toggles) with runtime discovery (installed toolkits)
  - config.json was designed as minimal (DP4-C) -- adding toolkit tracking expands its scope
  - No `provides` metadata -- same limitation as Alternative B
  - Convention-based path resolution is fragile if toolkit directories are renamed

**Decision: [TBD]**

---

## Decision Point 3: Agent-Workflow-CLI Interaction Pattern (Layer Boundaries)

### Context

`sciaiplan.md` proposes a three-layer architecture: **workflows** orchestrate **agents**, and **agents** call the **CLI** for state mutations. The interaction pattern is:

```
User ─→ Skill (slash command) ─→ Workflow (orchestrator) ─→ Agent (subagent) ─→ CLI (sci-tools.cjs)
```

Key design questions: Who can call the CLI directly? Can workflows call the CLI without spawning agents? Can agents call other agents? Do workflows interact with each other?

### GSD Comparison

GSD's layer boundaries (ref: `~/.claude/get-shit-done/workflows/execute-plan.md`, `plan-phase.md`):

1. **Skills** trigger workflows (e.g., `/gsd:execute-phase` triggers `execute-plan.md`)
2. **Workflows** orchestrate agents AND call CLI directly:
   - `plan-phase.md` calls `gsd-tools.cjs init plan-phase` directly (line 18), then spawns researcher, planner, and checker agents
   - `execute-plan.md` calls `gsd-tools.cjs init execute-phase` directly (line 18), loads state, then spawns the executor agent
3. **Agents** call CLI via Bash tool (e.g., `gsd-tools.cjs state advance-plan`, `gsd-tools.cjs commit`)
4. **Agents do NOT spawn other agents** -- only workflows spawn agents (the orchestrator pattern)
5. **Workflows do NOT call other workflows** -- each workflow is self-contained, triggered by a skill

Notable: GSD's `execute-plan.md` is technically both a workflow AND an agent definition (it's loaded as the executor agent's skill). The boundary between "workflow" and "agent" in GSD is blurred for the executor.

**What changes from GSD:** SciAi has more agents (8 vs. GSD's ~12) with more complex interaction patterns. The researcher agent is invoked independently (not just within a planning workflow). The executor sets status but does NOT set `analyzed` or `complete` -- downstream workflows handle that. This implies workflow-to-workflow chaining that GSD does not do.

### Alternative A: Strict Three-Layer Separation (sciaiplan.md proposal)

```
Skill → Workflow → Agent → CLI
```

- Workflows orchestrate agents and handle pre/post agent work (loading context, checking prerequisites)
- Agents call CLI for state mutations and use tools (Read, Write, Bash, etc.) for their work
- Only workflows spawn agents (agents never spawn agents)
- Workflows call CLI directly for lightweight operations (status checks, state reads) without spawning agents
- Pros:
  - Clear responsibility: workflows = orchestration, agents = execution, CLI = state mutation
  - Single entry point for each operation (skill → workflow)
  - Agents are reusable -- the same agent can be spawned by different workflows
  - Workflows can coordinate multiple agents sequentially (planner → checker → revision loop)
  - Matches GSD's proven pattern closely
- Cons:
  - Some operations require a workflow + agent when a direct CLI call would suffice (overhead for simple operations)
  - Workflow-to-workflow chaining (e.g., run-experiment → analyze-results → interpret-results) must be triggered by the user, not automated
  - The researcher agent is spawned by `research-question.md` workflow, which is thin (just "parse question, spawn agent, return result") -- the workflow adds minimal value
  - No agent-to-agent communication except through shared state (files, journal.json)

### Alternative B: Two-Layer with Agent Orchestration (agents can spawn agents)

```
Skill → Agent → Agent → CLI
         ↓
        CLI
```

- Remove the workflow layer -- agents can spawn sub-agents directly via the Agent tool
- A "workflow agent" (e.g., sci-planner) can spawn the plan-checker as a sub-agent for review
- Pros:
  - Fewer files (no separate workflow directory) -- agents are self-contained
  - Agent-to-agent communication is natural (parent agent has sub-agent's output)
  - Simpler mental model: "agents do things, including coordinating other agents"
  - Reduces the thin-workflow problem (no `research-question.md` that just spawns an agent)
- Cons:
  - Agents become larger and more complex (orchestration logic embedded in agent definitions)
  - Harder to change orchestration patterns without modifying agent definitions
  - Agent definition files grow large (GSD's executor agent skill file is already substantial)
  - Testing orchestration requires spawning agents, not just running workflows
  - Deviates significantly from GSD's pattern (workflows are the orchestrators, not agents)
  - Nested agent spawning can create deep call chains that are hard to debug

### Alternative C: Hybrid with Workflow-to-Workflow Chaining

```
Skill → Workflow → Agent → CLI
              ↓
         Workflow → Agent → CLI
```

- Same as Alternative A, but workflows can trigger other workflows for multi-step operations
- Example: `run-experiment.md` can trigger `analyze-results.md` on completion
- The triggering is explicit (workflow calls another workflow's entry point), not implicit
- Pros:
  - Enables automated lifecycle progression (run → analyze → interpret) without user intervention
  - Each workflow remains focused on one step
  - User can still invoke individual steps manually
  - Clean separation of concerns within each workflow
- Cons:
  - Workflow chaining creates implicit execution paths that are hard to trace
  - Error handling across chained workflows is complex (what if analyze fails after run succeeded?)
  - State machine (plan 03) already controls valid transitions -- workflow chaining must respect it
  - Risk of runaway chains (run → analyze → interpret → close, all without user review)
  - GSD does not do workflow chaining -- each execution is a discrete user-triggered action
  - Context clearing between chained workflows is ambiguous (clear between or keep context?)

**Decision: [TBD]**

---

## Decision Point 4: Agent Tool Permissions

### Context

`sciaiplan.md` specifies tool lists per agent in frontmatter (e.g., `tools: Read, Write, Grep, Glob, Bash, WebSearch, WebFetch` for the researcher). Different agents need different tool sets: the researcher needs WebSearch but should not modify code; the executor needs Write/Edit but should not search the web; the plan-checker needs Read but should not modify files.

### GSD Comparison

GSD agent tool permissions (from agent frontmatter):

| Agent | Tools |
|---|---|
| `gsd-executor` | Read, Write, Edit, Bash, Grep, Glob |
| `gsd-phase-researcher` | Read, Write, Bash, Grep, Glob, WebSearch, WebFetch, mcp__context7__* |
| `gsd-planner` | Read, Write, Bash, Glob, Grep, WebFetch, mcp__context7__* |
| `gsd-plan-checker` | Read, Write, Bash, Glob, Grep, WebFetch |
| `gsd-debugger` | Read, Write, Edit, Bash, Grep, Glob |
| `gsd-codebase-mapper` | Read, Write, Bash, Glob, Grep |

Key observations:
- All GSD agents have Read, Write, Bash, Grep, Glob -- a shared baseline
- Write is given to all agents (even plan-checker), but agents self-restrict where they write
- WebSearch/WebFetch are given to researchers and planners but not executors
- Edit is given only to executor and debugger (the agents that modify existing code)
- MCP tools (context7) are given to researchers and planners for documentation lookup

**What changes from GSD:** SciAi's researcher agent has a critical write-scope restriction (only `.research/project-research/` files) that GSD enforces by convention, not tooling. SciAi's plan-checker is intended as read-only but GSD's plan-checker has Write access.

### Alternative A: Role-Based Permission Sets (sciaiplan.md proposal)

| Agent | Tools | Rationale |
|---|---|---|
| sci-researcher | Read, Write, Grep, Glob, Bash, WebSearch, WebFetch | Write scoped to research files by instruction |
| sci-executor | Read, Write, Edit, Bash, Grep, Glob | Code modification, no web (reproducibility) |
| sci-planner | Read, Write, Bash, Glob, Grep | Write for PLAN.md, no web (uses research files) |
| sci-debugger | Read, Write, Edit, Bash, Grep, Glob | Same as executor (debugging modifies code) |
| sci-plan-checker | Read, Bash, Grep, Glob | Read-only review, Bash for CLI queries |
| sci-codebase-mapper | Read, Write, Bash, Glob, Grep | Write for codebase docs |
| sci-project-researcher | Read, Write, Bash, Grep, Glob, WebSearch, WebFetch | Same as researcher |
| sci-research-synthesizer | Read, Write, Bash, Grep, Glob | Reads research, writes SUMMARY.md |

- Pros:
  - Each agent gets only the tools it needs -- principle of least privilege
  - Plan-checker losing Write enforces true read-only review (cannot "fix" plans itself)
  - Executor loses WebSearch -- forces it to work with what the planner provided (reproducibility)
  - Role-based sets are easy to audit and explain
- Cons:
  - Write scope for researcher is enforced by instruction, not tooling -- Claude Code does not support per-path Write restrictions in agent frontmatter
  - Plan-checker without Write cannot produce structured output files (must return output to the spawning workflow via stdout)
  - Removing WebSearch from executor prevents it from looking up error messages during debugging (but sci-debugger has no web either -- is this intentional?)
  - Adding MCP tools (context7) might benefit planner and researcher, as GSD does

### Alternative B: Uniform Baseline with Additive Specialization

All agents share a baseline: `Read, Bash, Grep, Glob`. Specialized tools are added per role:

| Agent | Baseline + Added Tools |
|---|---|
| sci-researcher | + Write, WebSearch, WebFetch |
| sci-executor | + Write, Edit |
| sci-planner | + Write |
| sci-debugger | + Write, Edit |
| sci-plan-checker | (baseline only) |
| sci-codebase-mapper | + Write |
| sci-project-researcher | + Write, WebSearch, WebFetch |
| sci-research-synthesizer | + Write |

- Pros:
  - Simpler mental model: "everyone reads, specialists write or search"
  - Easy to explain the permission model (baseline + additions)
  - Plan-checker as truly minimal (Read, Bash, Grep, Glob) -- can query CLI but not write
  - Clear escalation path: if an agent needs new tools, add them explicitly
- Cons:
  - Identical in practice to Alternative A for most agents -- the framing is different but tool lists are similar
  - Missing Bash from some agents might be useful (all GSD agents have Bash)
  - The "uniform baseline" concept doesn't add much value when tool lists differ by 1-2 tools

### Alternative C: GSD-Matched Permissions (all agents get Write)

Match GSD's pattern: give all agents Write access (and Bash, Read, Grep, Glob as baseline). Add Edit, WebSearch, WebFetch selectively.

| Agent | Tools | Difference from GSD |
|---|---|---|
| sci-researcher | Read, Write, Bash, Grep, Glob, WebSearch, WebFetch | + WebSearch (GSD researcher has this) |
| sci-executor | Read, Write, Edit, Bash, Grep, Glob | Matches gsd-executor |
| sci-planner | Read, Write, Bash, Glob, Grep | Matches gsd-planner (minus MCP) |
| sci-debugger | Read, Write, Edit, Bash, Grep, Glob | Matches gsd-debugger |
| sci-plan-checker | Read, Write, Bash, Glob, Grep | Matches gsd-plan-checker |
| sci-codebase-mapper | Read, Write, Bash, Glob, Grep | Matches gsd-codebase-mapper |
| sci-project-researcher | Read, Write, Bash, Grep, Glob, WebSearch, WebFetch | Matches gsd-project-researcher |
| sci-research-synthesizer | Read, Write, Bash, Grep, Glob | Matches gsd-research-synthesizer |

- Pros:
  - Proven in GSD -- no unexpected tool-access issues during agent execution
  - Plan-checker with Write can produce structured review output files (as GSD does)
  - Agents self-restrict based on their role instructions, not tool limitations
  - Simpler agent definitions (fewer tool-permission decisions to make)
  - Maximizes agent capability without tooling constraints
- Cons:
  - Write access for plan-checker means it could modify plans instead of just reviewing them (instruction-based restriction only)
  - No principle of least privilege -- all agents can write anywhere
  - SciAi's researcher write-scope restriction (`only .research/project-research/`) is harder to enforce when Write is unrestricted
  - If an agent misbehaves, the blast radius is larger with more tools available

**Decision: [TBD]**

---

## Decision Point 5: Write Scope Enforcement for the Researcher Agent

### Context

`sciaiplan.md` specifies that the researcher agent "may only write to `.research/project-research/` files (RESEARCH_LOG.md, topic files, SUMMARY.md). Must NOT modify any other files (no code, no experiment records, no journal/state JSON)." This is critical because the researcher is invoked frequently (every `/sci:research` call) and has WebSearch access -- a misconfigured researcher could modify experiment records or code.

### GSD Comparison

GSD's `gsd-phase-researcher.md` has `tools: Read, Write, Bash, Grep, Glob, WebSearch, WebFetch` -- full Write access with no path restriction in tooling. The write scope is enforced entirely by the agent's role instructions: "You produce a single RESEARCH.md" (ref: line 17). GSD's researcher writes to a single known location (`.planning/phases/XX-name/01-RESEARCH.md`) and has never been observed writing elsewhere.

**What changes from GSD:** SciAi's researcher writes to a growing set of files (RESEARCH_LOG.md, per-topic files, SUMMARY.md) in a directory that also contains other research artifacts. The scope is broader than GSD's "one file" and more likely to drift.

### Alternative A: Instruction-Based Scope Restriction (sciaiplan.md implied)

The agent's `<role>` section explicitly states the write scope. No tooling enforcement.

```markdown
<role>
...
**Write scope:** May only write to `.research/project-research/` files.
Must NOT modify: code files, experiment records, journal.json, state.json, config.json.
...
</role>
```

- Pros:
  - Simple -- no additional tooling needed
  - Proven pattern in GSD (researchers self-restrict reliably)
  - Agent can handle edge cases intelligently (e.g., creating a new topic file in the correct directory)
  - No need for path-checking middleware in the CLI
- Cons:
  - Relies entirely on the model following instructions -- no hard enforcement
  - If the agent context is large and the write-scope instruction is far from the Write tool call, it may be overlooked
  - No audit trail of scope violations (violations are silent unless caught by doctor)
  - Doctor (DP6-A plan 01) validates journal/file consistency but not "who wrote what"

### Alternative B: CLI-Mediated Writes Only (researcher uses CLI for all writes)

The researcher agent does NOT use the Write tool for research file writes. Instead, it calls the CLI:

```bash
node sci-tools.cjs research append '{"query":"...","tags":["opt"],"findings":"..."}'
```

The `research.cjs` lib module enforces the write path (always `.research/project-research/RESEARCH_LOG.md`).

- Pros:
  - Write scope enforced by the CLI, not agent instructions
  - All research writes go through `research.cjs` -- single point of enforcement
  - Audit trail: all research entries have consistent structure (timestamp, tags, findings)
  - Aligns with DP1-A plan 02 (group-based dispatch) -- research is a CLI group
- Cons:
  - CLI cannot handle all researcher write operations: initial topic files (`FINITE_ELEMENTS.md`) at init time are not append-log entries -- they're full documents
  - Research synthesis (SUMMARY.md) is a complex document, not a CLI-appendable entry
  - Restricting Write tool entirely means the researcher can't create ad-hoc files (what if research needs a scratch file?)
  - Adds research-specific CLI commands for operations that are naturally file writes
  - Over-constrains the researcher for marginal safety benefit (GSD's instruction-based approach works)

### Alternative C: Scoped Write with Doctor Validation

The agent has Write access (same as Alternative A) but doctor includes a "write scope audit" check:

```bash
node sci-tools.cjs doctor --write-audit
```

This check scans git history for commits by researcher agent (identifiable by commit message convention) and flags any writes outside `.research/project-research/`.

- Pros:
  - Agent flexibility is preserved (Write tool available for all legitimate writes)
  - Doctor catches violations after the fact -- provides audit trail
  - Aligns with the existing doctor validation pattern (DP6-A, plan 01)
  - Post-hoc validation is cheaper than per-write enforcement
- Cons:
  - Violations are caught after the fact, not prevented -- damage may already be done
  - Requires a commit message convention that identifies researcher commits (adds coupling)
  - Git history scanning is expensive for large repos
  - Doctor is a health check tool, not a security enforcement tool -- mixing concerns
  - May give false security -- "doctor will catch it" reduces attention to instruction quality

**Decision: [TBD]**

---

## Decision Point 6: Agent Spawning Mechanism

### Context

`sciaiplan.md` proposes that agents are spawned using Claude Code's `Agent` tool, which creates a subagent with its own context window, specified tools, and a prompt. The spawning workflow provides the agent with relevant context (experiment records, plans, research) and receives the agent's output when it completes.

### GSD Comparison

GSD spawns agents exclusively through the `Agent` tool in workflows (ref: `~/.claude/get-shit-done/workflows/plan-phase.md`). The orchestrator workflow:

1. Prepares context (reads state, config, existing artifacts)
2. Constructs a prompt with `<files_to_read>` blocks for the agent to load
3. Spawns the agent via `Agent` tool with the agent definition file as the skill
4. Receives the agent's output (structured result or file paths)
5. Processes the output (checks for success, handles errors, continues to next step)

GSD spawns some agents in parallel using `run_in_background=true` (ref: `sciaiplan.md` line 346 describing init-project.md, which spawns parallel project researchers). The synthesizer agent runs after all parallel researchers complete.

GSD agents never spawn other agents -- the workflow is always the orchestrator. This is enforced by not giving agents the `Agent` tool.

**What changes from GSD:** SciAi's agent interactions are more varied: some agents are spawned independently (researcher via `/sci:research`), some are in sequential chains (planner → plan-checker → revision), some are parallel (project researchers at init). The spawning patterns are identical to GSD's.

### Alternative A: Workflow-Mediated Agent Spawning (sciaiplan.md proposal / GSD pattern)

Workflows spawn agents via the `Agent` tool. Agents never spawn other agents. The workflow manages the lifecycle:

```
Workflow spawns Agent → Agent executes → Agent returns output → Workflow processes output
```

For parallel agents:
```
Workflow spawns Agent1 (background) → Workflow spawns Agent2 (background) → ... → Wait for all → Spawn synthesizer
```

- Pros:
  - Proven pattern in GSD across all 12 agent types
  - Clear control flow -- workflows are the single point of orchestration
  - Error handling is centralized in the workflow (not distributed across agents)
  - Agent definitions stay focused on their task (no spawning logic)
  - Parallel spawning via `run_in_background` is already supported
- Cons:
  - Workflows become complex for multi-agent chains (planner → checker → revision → re-plan)
  - Every new agent interaction pattern requires a workflow update
  - The researcher workflow is trivially thin (just spawns agent and returns output)
  - No direct agent-to-agent communication -- must go through files or workflow mediation

### Alternative B: Agent-to-Agent Spawning (agents can use Agent tool)

Give certain agents the `Agent` tool, allowing them to spawn sub-agents:

- The planner agent could spawn the plan-checker directly for inline review
- The executor agent could spawn the debugger on failure
- The init workflow's research orchestration could live in a "research coordinator" agent

- Pros:
  - Fewer workflow files needed (orchestration lives in agents)
  - More natural flow for tightly coupled agents (planner ↔ checker)
  - Reduces workflow complexity for multi-step operations
  - Agent has full context of its work when spawning a sub-agent (better than workflow reconstructing context)
- Cons:
  - Deep nesting: agent → agent → agent creates hard-to-debug execution paths
  - Context window cost: each nested agent consumes a separate context window
  - Deviates from GSD's proven pattern significantly
  - Agent definitions become orchestrators, blurring the line with workflows
  - Error handling in nested agents is complex (which level handles the failure?)
  - Testing requires spawning real agents (cannot unit test orchestration logic)

### Alternative C: Hybrid (Workflows for orchestration, limited Agent-to-Agent for tight coupling)

Workflows handle primary orchestration. The planner agent (only) gets the Agent tool to spawn the plan-checker for inline review, since this is a tightly coupled interaction.

- Pros:
  - Keeps most interactions in the proven workflow-mediated pattern
  - The planner ↔ checker interaction is the strongest case for agent-to-agent (tight review loop)
  - Limits blast radius of agent-to-agent spawning to one known case
- Cons:
  - Inconsistent pattern: "usually workflows spawn, but sometimes agents do too"
  - The planner agent becomes more complex (must handle checker output and revision logic)
  - If another agent pair develops tight coupling later, the pattern must be extended
  - Still deviates from GSD's clean separation

**Decision: [TBD]**

---

## Pending PROJECT.md Decisions Addressed

| Pending Decision | Addressed In |
|---|---|
| Domain-agnostic agents + toolkit plugins | Decision Point 1 (domain-agnostic design) + Decision Point 2 (toolkit discovery) |
| Closely adapt GSD patterns (as applied to agent architecture) | All decision points include GSD Comparison sections analyzing what to adapt vs. change |

---

## GSD Source Files Referenced

| File | Referenced In | Purpose |
|---|---|---|
| `~/.claude/agents/gsd-executor.md` (lines 1-50) | Decision Points 1, 3, 4 | Agent frontmatter format, project_context section, tool permissions, skill reference |
| `~/.claude/agents/gsd-phase-researcher.md` (lines 1-50) | Decision Points 1, 4, 5 | Researcher tool permissions, write scope by instruction, role definition |
| `~/.claude/agents/gsd-planner.md` (lines 1-50) | Decision Points 1, 3, 4 | Planner tool permissions, CONTEXT.md handling, core responsibilities |
| `~/.claude/agents/gsd-plan-checker.md` | Decision Point 4 | Plan-checker with Write access (GSD gives Write to all agents) |
| `~/.claude/agents/gsd-debugger.md` | Decision Point 4 | Debugger tool permissions (Read, Write, Edit, Bash) |
| `~/.claude/agents/gsd-codebase-mapper.md` | Decision Point 4 | Codebase mapper tool permissions |
| `~/.claude/get-shit-done/workflows/plan-phase.md` (lines 1-80) | Decision Points 3, 6 | Workflow-mediated agent spawning pattern, init context loading, agent orchestration |
| `~/.claude/get-shit-done/workflows/execute-plan.md` (lines 1-60) | Decision Points 3, 6 | Executor spawning pattern, workflow-as-agent-skill blurring |

Note: GSD has no toolkit system, no MANIFEST.json, and no per-path write restrictions. SciAi's toolkit discovery (Decision Point 2) and write scope enforcement (Decision Point 5) are new infrastructure not adapted from GSD. GSD's agent architecture pattern (workflow-mediated spawning with instruction-based scope) is the baseline being evaluated for adaptation.
