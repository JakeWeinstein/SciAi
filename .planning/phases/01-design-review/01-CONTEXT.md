# Phase 1: Design Review - Context

**Gathered:** 2026-03-14
**Status:** Ready for planning

<domain>
## Phase Boundary

Produce 5 design documents that critically assess the architectural decisions in sciaiplan.md, present alternatives with trade-offs, and capture the user's final decisions. sciaiplan.md is the starting point — not ground truth. Each document resolves open questions for its domain so implementation can proceed with confidence.

</domain>

<decisions>
## Implementation Decisions

### Document format
- Decision record style: each open question gets context, 2-3 alternatives with trade-offs, and a "Decision: [TBD]" field for the user to fill in during review
- Concise and actionable — ~2-4 pages per doc
- Not full RFC-style; depth only where trade-offs are non-obvious

### Review process
- One document at a time, sequential
- User reviews and locks decisions in each doc before the next one is produced
- Later docs build on locked decisions from earlier docs — prevents cascading rework

### Document ordering (foundation up)
1. JSON schemas (data shapes first)
2. CLI structure (the layer that mutates data)
3. Experiment state machine (core domain logic)
4. Agent architecture (the layer that uses CLI + state machine)
5. Workflow patterns (orchestration that ties agents together)

### GSD references
- Design docs reference specific GSD source files directly when adapting a pattern
- Include analysis of what changes from GSD and why
- Provides traceability to the adaptation source

### Decision capture
- Inline in each doc: each alternative has a "Decision: [TBD]" field
- User fills in decisions during review — the doc becomes the decision record
- No separate decision log needed; the docs ARE the records

### Approach to sciaiplan.md
- sciaiplan.md is evaluated, not assumed correct
- Each decision point presents 2-3 alternatives with pros/cons
- Claude does NOT pre-recommend — user picks the winner
- Equal scrutiny across all 5 documents (no area is more uncertain than others)

### Claude's Discretion
- Internal structure and section ordering within each design doc
- How to group related decision points within a document
- Which GSD files to reference for each pattern comparison

</decisions>

<specifics>
## Specific Ideas

- User emphasized: "We are assessing the feasibility of the design decisions in sciaiplan.md, we are not taking it as ground truth"
- The 3 decisions marked "pending design review" in PROJECT.md (JSON state, domain-agnostic agents, GSD pattern adaptation) should be resolved through this process

</specifics>

<code_context>
## Existing Code Insights

### Reusable Assets
- `sciaiplan.md`: Extensive design document with file tree, architecture decisions, state storage design, agent definitions, workflow specs — the primary input for all 5 design docs
- `toolkit-pde-inverse-plan.md`: Domain toolkit plan (out of scope for Phase 1 but context for agent domain-agnosticism decisions)

### Established Patterns
- GSD framework at `~/.claude/get-shit-done/`: The source patterns being adapted (agents, workflows, CLI tool, state management, atomic commits)

### Integration Points
- PROJECT.md Key Decisions table: 3 entries pending design review confirmation
- REQUIREMENTS.md: DSGN-01 through DSGN-05 define the acceptance criteria for each design doc

</code_context>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope

</deferred>

---

*Phase: 01-design-review*
*Context gathered: 2026-03-14*
