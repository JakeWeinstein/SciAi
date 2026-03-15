# Phase 1: Design Review - Research

**Researched:** 2026-03-14
**Domain:** Architectural design documents for a Claude Code research framework
**Confidence:** HIGH

## Summary

Phase 1 produces 5 design documents that stress-test the architectural decisions in `sciaiplan.md`. This is a documentation phase, not an implementation phase -- the output is design decision records, not code. The primary input is the detailed `sciaiplan.md` (1700+ lines) which contains the proposed architecture, and the GSD framework at `~/.claude/get-shit-done/` which provides the source patterns being adapted.

Each document follows a decision-record format: open questions get context, 2-3 alternatives with trade-offs, and a "Decision: [TBD]" field. The user reviews sequentially and locks decisions in each doc before the next is produced. Later docs build on earlier decisions, so ordering matters -- the locked sequence is: JSON schemas, CLI structure, experiment state machine, agent architecture, workflow patterns (foundation up).

**Primary recommendation:** Structure each plan as a single task producing one design document, following the locked ordering. Each task reads `sciaiplan.md` + the GSD source files for its domain, identifies decision points, presents alternatives with honest trade-offs, and writes the document to a location the user can review.

<user_constraints>

## User Constraints (from CONTEXT.md)

### Locked Decisions
- Decision record style: each open question gets context, 2-3 alternatives with trade-offs, and a "Decision: [TBD]" field for the user to fill in during review
- Concise and actionable -- ~2-4 pages per doc
- Not full RFC-style; depth only where trade-offs are non-obvious
- One document at a time, sequential
- User reviews and locks decisions in each doc before the next one is produced
- Later docs build on locked decisions from earlier docs -- prevents cascading rework
- Document ordering (foundation up): 1. JSON schemas, 2. CLI structure, 3. Experiment state machine, 4. Agent architecture, 5. Workflow patterns
- Design docs reference specific GSD source files directly when adapting a pattern
- Include analysis of what changes from GSD and why
- Inline decision capture: each alternative has a "Decision: [TBD]" field, user fills in during review, the docs become the decision records
- sciaiplan.md is evaluated, not assumed correct
- Each decision point presents 2-3 alternatives with pros/cons
- Claude does NOT pre-recommend -- user picks the winner
- Equal scrutiny across all 5 documents

### Claude's Discretion
- Internal structure and section ordering within each design doc
- How to group related decision points within a document
- Which GSD files to reference for each pattern comparison

### Deferred Ideas (OUT OF SCOPE)
None -- discussion stayed within phase scope

</user_constraints>

<phase_requirements>

## Phase Requirements

| ID | Description | Research Support |
|----|-------------|-----------------|
| DSGN-01 | Design document analyzing JSON state architecture (schemas for journal.json, state.json, config.json, experiment records) with finalized schemas | sciaiplan.md State Storage Architecture section + template definitions provide the proposed schemas; GSD's `templates/` directory provides source patterns for comparison |
| DSGN-02 | Design document analyzing agent architecture (domain-agnostic design, toolkit discovery protocol, agent-workflow-CLI interaction patterns) | sciaiplan.md Agent Definition Format + all 8 agent descriptions + toolkit discovery section; GSD has no agents directory (agents are defined elsewhere) but the pattern is documented |
| DSGN-03 | Design document analyzing CLI tool structure (command routing, lib module boundaries, atomic write implementation, output format) | sciaiplan.md CLI Tool section + `bin/` file tree; GSD's `bin/lib/` provides direct comparison (core.cjs, state.cjs, etc.) |
| DSGN-04 | Design document analyzing workflow patterns (orchestration flow, context clearing points, AskUserQuestion usage, agent spawning, skill-workflow mapping) | sciaiplan.md workflows section + discussion phase pattern + plan-checker rejection recovery; GSD's `workflows/` directory (35 workflow files) provides patterns |
| DSGN-05 | Design document analyzing experiment state machine (transition table, re-run/replan semantics, versioning triggers, dependency graph validation) | sciaiplan.md experiment.cjs section + versioning section + dependency section + failure recovery; GSD's `bin/lib/phase.cjs` has analogous state management |

</phase_requirements>

## Standard Stack

This phase produces markdown design documents, not code. No libraries or packages are needed.

### Core Tools
| Tool | Purpose | Why |
|------|---------|-----|
| `sciaiplan.md` | Primary input -- the design being reviewed | Contains all proposed architecture decisions (1700+ lines) |
| GSD framework (`~/.claude/get-shit-done/`) | Source patterns being adapted | Direct comparison reference for each design doc |
| PROJECT.md | Project context and key decisions | 3 pending decisions to be resolved through this process |

### GSD Source Files by Design Document

| Design Doc | Relevant GSD Files |
|------------|-------------------|
| DSGN-01 (JSON schemas) | `templates/config.json`, `templates/state.md` (state template), `bin/lib/core.cjs` (atomicWriteJSON equivalent) |
| DSGN-02 (Agent architecture) | Agent definition format in sciaiplan.md, GSD agent spawning patterns in `workflows/execute-plan.md` |
| DSGN-03 (CLI structure) | `bin/gsd-tools.cjs` (router), `bin/lib/core.cjs`, `bin/lib/state.cjs`, `bin/lib/phase.cjs`, `bin/lib/milestone.cjs` |
| DSGN-04 (Workflow patterns) | `workflows/discuss-phase.md`, `workflows/plan-phase.md`, `workflows/execute-plan.md`, `workflows/resume-project.md`, `references/questioning.md` |
| DSGN-05 (State machine) | `bin/lib/phase.cjs` (phase state management), `bin/lib/state.cjs` (state transitions) |

## Architecture Patterns

### Design Document Structure (per CONTEXT.md constraints)
```
design-docs/
├── 01-json-schemas.md           # DSGN-01: Data shapes first
├── 02-cli-structure.md          # DSGN-03: The layer that mutates data
├── 03-experiment-state-machine.md  # DSGN-05: Core domain logic
├── 04-agent-architecture.md     # DSGN-02: The layer that uses CLI + state machine
└── 05-workflow-patterns.md      # DSGN-04: Orchestration that ties agents together
```

### Decision Record Format (locked by user)
Each document should follow this internal structure:
```markdown
# Design Review: [Topic]

## Overview
[Brief context on what this document covers and why these decisions matter]

## Decision Point 1: [Name]
### Context
[What problem this decision addresses, what sciaiplan.md proposes]

### GSD Comparison
[What GSD does for this, reference specific file, what changes and why]

### Alternative A: [Name]
- Pros: [...]
- Cons: [...]
- **Decision: [TBD]**

### Alternative B: [Name]
- Pros: [...]
- Cons: [...]
- **Decision: [TBD]**

### Alternative C: [Name] (if applicable)
- Pros: [...]
- Cons: [...]
- **Decision: [TBD]**

## Decision Point 2: [Name]
...
```

### Sequential Dependency Chain
Documents MUST be produced and reviewed in order because later docs depend on earlier decisions:
1. **JSON schemas** -- defines data shapes that CLI must read/write
2. **CLI structure** -- defines the tool interface that agents and workflows call
3. **Experiment state machine** -- defines core domain logic the CLI enforces
4. **Agent architecture** -- defines consumers of CLI + state machine
5. **Workflow patterns** -- defines orchestration of agents + CLI

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Decision tracking | Separate decision log | Inline decisions in design docs | User locked this -- docs ARE the decision records |
| Change tracking from GSD | Freeform notes | Structured "GSD Comparison" sections | Provides traceability to adaptation source |
| Schema specification | Prose descriptions | Concrete JSON examples with types and valid values | Schemas need to be unambiguous for implementation |

## Common Pitfalls

### Pitfall 1: Recommending Instead of Presenting
**What goes wrong:** Claude pre-selects the "best" option instead of presenting alternatives neutrally
**Why it happens:** Claude's natural tendency toward helpfulness leads to opinionated recommendations
**How to avoid:** User explicitly locked: "Claude does NOT pre-recommend -- user picks the winner." Present all alternatives with equal depth and honest trade-offs.
**Warning signs:** Language like "recommended", "preferred", "the best approach is"

### Pitfall 2: Treating sciaiplan.md as Ground Truth
**What goes wrong:** Design docs merely document what sciaiplan.md says without critically evaluating it
**Why it happens:** The plan is extensive and detailed, creating an anchoring bias
**How to avoid:** User emphasized: "We are assessing the feasibility of the design decisions in sciaiplan.md, we are not taking it as ground truth." Each decision point should present sciaiplan.md's proposal as one alternative among 2-3.
**Warning signs:** Decision points with only one option (the plan's proposal) and no genuine alternatives

### Pitfall 3: Document Length Creep
**What goes wrong:** Documents balloon past the 2-4 page target, becoming unfocused
**Why it happens:** Trying to be comprehensive about every possible edge case
**How to avoid:** Depth only where trade-offs are non-obvious. If a decision is straightforward with an obvious best choice, it needs less space. Reserve depth for genuinely contested points.
**Warning signs:** Documents exceeding ~4 pages, sections on non-controversial decisions

### Pitfall 4: Cascading Rework from Out-of-Order Production
**What goes wrong:** Producing a later document before earlier decisions are locked, then needing to rewrite when earlier decisions change
**Why it happens:** Temptation to parallelize document production
**How to avoid:** Strictly sequential production. Each document is reviewed and locked before the next begins.
**Warning signs:** References to "pending" decisions from earlier documents

### Pitfall 5: Missing the Three Pending PROJECT.md Decisions
**What goes wrong:** The 3 decisions marked "pending design review" in PROJECT.md are not explicitly addressed
**Why it happens:** They're in PROJECT.md, not sciaiplan.md, so they might be overlooked
**How to avoid:** Ensure these 3 decisions are resolved through the design review process:
  1. JSON as source of truth (not markdown) -- should be addressed in DSGN-01
  2. Domain-agnostic agents + toolkit plugins -- should be addressed in DSGN-02
  3. Closely adapt GSD patterns -- should be addressed across all 5 docs
**Warning signs:** Design docs don't reference these pending decisions

### Pitfall 6: Shallow GSD Comparisons
**What goes wrong:** GSD references are vague ("similar to GSD") instead of specific
**Why it happens:** Not reading the actual GSD source files
**How to avoid:** Reference specific GSD files and describe exactly what changes and why. The user locked: "Design docs reference specific GSD source files directly when adapting a pattern."
**Warning signs:** GSD references without file paths, generic claims about "GSD patterns"

## Decision Points by Document

### DSGN-01: JSON Schemas
Key decision points to identify in sciaiplan.md:
- journal.json structure (4 arrays vs. alternative structures)
- state.json fields (what belongs in session state vs. elsewhere)
- config.json scope (what's configurable vs. hardcoded)
- Experiment record frontmatter schema (nullable hypothesis, depends_on list, version_counter)
- Relationship between JSON records and markdown entity files (Q/H/E/F .md files)
- Entity cross-referencing approach (IDs in arrays vs. separate link tables)

### DSGN-02: Agent Architecture (depends on DSGN-01 + DSGN-03 + DSGN-05 decisions)
Key decision points:
- Domain-agnostic agent design (how agents discover domain knowledge)
- Toolkit discovery protocol (MANIFEST.json approach vs. alternatives)
- Agent-workflow-CLI interaction pattern (layers and boundaries)
- Agent tool permissions (which tools each agent gets)
- Write scope enforcement (especially for researcher agent)
- Agent spawning mechanism (Agent tool vs. other approaches)

### DSGN-03: CLI Structure (depends on DSGN-01 decisions)
Key decision points:
- Command routing pattern (group-based dispatch vs. flat commands)
- Lib module boundaries (how to divide responsibilities across .cjs files)
- Atomic write implementation (temp-then-rename vs. alternatives)
- Output format conventions (JSON stdout vs. human-readable vs. both)
- Error handling and reporting (exit codes, error messages)
- ID generation strategy (max-scan vs. counter vs. UUID)

### DSGN-04: Workflow Patterns (depends on DSGN-02 + DSGN-03 + DSGN-05 decisions)
Key decision points:
- Orchestration flow (how workflows coordinate agents and CLI calls)
- Context clearing points (when to /clear and when not to)
- AskUserQuestion usage patterns (multiSelect, confirmation, freeform)
- Agent spawning rules (when to spawn vs. inline)
- Skill-workflow mapping (1:1 vs. more complex mappings)
- Discussion phase optionality (config toggle, --no-discuss flag, explicit prompt)

### DSGN-05: Experiment State Machine (depends on DSGN-01 + DSGN-03 decisions)
Key decision points:
- Complete transition table (which states can transition to which)
- The created-to-running shortcut question (skip designed for simple experiments?)
- Re-run semantics (analyzed -> running: when and how)
- Replan semantics (failed -> designed: versioning behavior)
- Retry semantics (failed -> running: no version increment)
- Version_counter approach (integer in frontmatter vs. directory scanning)
- Dependency graph validation (creation-time vs. runtime vs. both)
- Circular dependency detection algorithm
- Terminal state (can complete ever transition back?)

## Code Examples

Not applicable -- this phase produces design documents, not code. The "code examples" for this phase are the decision record format and document structure templates shown in the Architecture Patterns section above.

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| ADR (Architecture Decision Records) | Inline decision records in design docs | User decision for this project | Simpler -- no separate log, docs ARE records |
| Full RFC process | Concise decision records (2-4 pages) | User decision for this project | Faster iteration, less ceremony |
| Single monolithic design doc | 5 focused documents in dependency order | User decision for this project | Sequential review prevents cascading rework |

## Open Questions

1. **Output location for design documents**
   - What we know: Documents should be reviewable by the user
   - What's unclear: Should they go in `.planning/phases/01-design-review/design-docs/` or in the project root or in `.research/`?
   - Recommendation: Place in `.planning/phases/01-design-review/design-docs/` since they're planning artifacts. The planner should decide the exact path.

2. **How the user "locks" decisions**
   - What we know: User fills in "[TBD]" fields during review. The doc becomes the decision record.
   - What's unclear: Is locking just the user saying "approved" in conversation, or does something need to be checked into the doc?
   - Recommendation: The plan should include a review step after each document where the user's decisions are captured. The planner can structure this as a task checkpoint.

3. **How to handle the created-to-running shortcut question**
   - What we know: sciaiplan.md's state machine requires `created -> designed -> running`. The ROADMAP success criteria explicitly say "resolution of the created-to-running shortcut question."
   - What's unclear: This is a genuine design decision -- should simple experiments skip the "designed" state?
   - Recommendation: This is exactly the kind of decision point DSGN-05 should present with alternatives. The document should present both options with trade-offs.

## Validation Architecture

### Test Framework
| Property | Value |
|----------|-------|
| Framework | N/A -- design review phase produces documents, not code |
| Config file | N/A |
| Quick run command | N/A |
| Full suite command | N/A |

### Phase Requirements -> Test Map
| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| DSGN-01 | JSON schemas fully specified with types, valid values, examples | manual-only | N/A -- human review of document completeness | N/A |
| DSGN-02 | Agent architecture defines domain-agnostic design, toolkit discovery, interaction patterns | manual-only | N/A -- human review of document completeness | N/A |
| DSGN-03 | CLI tool structure specifies routing, module boundaries, atomic writes, output format | manual-only | N/A -- human review of document completeness | N/A |
| DSGN-04 | Workflow patterns define orchestration flow, context clearing, AskUserQuestion, agent spawning | manual-only | N/A -- human review of document completeness | N/A |
| DSGN-05 | Experiment state machine has complete transition table, re-run/replan semantics, versioning | manual-only | N/A -- human review of document completeness | N/A |

**Justification for manual-only:** All requirements are design documents reviewed by the user. There is no code to test. Validation is the user's review and decision-locking process.

### Sampling Rate
- **Per task commit:** User reviews and locks decisions in the produced design document
- **Per wave merge:** N/A -- sequential document production, not parallelizable
- **Phase gate:** All 5 documents reviewed, all [TBD] fields filled in by user

### Wave 0 Gaps
None -- no test infrastructure needed for a documentation phase.

## Sources

### Primary (HIGH confidence)
- `sciaiplan.md` (project root) -- 1700+ line implementation plan, primary input for all 5 design docs
- `~/.claude/get-shit-done/` -- GSD framework source (bin/lib/, workflows/, templates/, references/)
- `.planning/phases/01-design-review/01-CONTEXT.md` -- user decisions locking document format, ordering, and review process
- `.planning/REQUIREMENTS.md` -- DSGN-01 through DSGN-05 acceptance criteria
- `.planning/PROJECT.md` -- 3 pending decisions to resolve through design review

### Secondary (MEDIUM confidence)
- `.planning/ROADMAP.md` -- success criteria for Phase 1 (especially the created-to-running shortcut question)

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- no libraries needed, just markdown documents
- Architecture: HIGH -- user locked the format, ordering, and review process explicitly
- Pitfalls: HIGH -- derived directly from user constraints and the nature of design review work

**Research date:** 2026-03-14
**Valid until:** Indefinite -- design review process decisions are project-specific and won't change with external ecosystem shifts
