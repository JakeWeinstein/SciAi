# Design Review: JSON Schemas

## Overview

This document evaluates the data shapes proposed in `sciaiplan.md` for the four core JSON structures (`journal.json`, `state.json`, `config.json`) and individual entity records (Q/H/E/F markdown files with YAML frontmatter). It also addresses two structural questions: whether JSON should be the source of truth over markdown, and how entities should cross-reference each other.

Each decision point presents `sciaiplan.md`'s proposal as one alternative alongside genuine alternatives. All "Decision: [TBD]" fields are for the user to fill in.

---

## Decision Point 1: Source of Truth — JSON vs. Markdown

### Context

`sciaiplan.md` proposes JSON files (`journal.json`, `state.json`, `config.json`) as the source of truth, with human-readable markdown views (`JOURNAL.md`, `STATE.md`) generated on demand via `sci-tools.cjs render`. Individual entity records (Q001.md, H001.md, etc.) remain as markdown with YAML frontmatter. This is a departure from GSD, which uses markdown as the source of truth for state (`.planning/STATE.md`) and has no JSON state files.

This is listed as a pending decision in PROJECT.md: "JSON as source of truth (not markdown)."

### GSD Comparison

GSD uses `STATE.md` (markdown with YAML frontmatter) as the project state file, read and written by `bin/lib/state.cjs`. GSD's `ROADMAP.md`, `REQUIREMENTS.md`, and `PROJECT.md` are all markdown. The only JSON file in GSD is `config.json` (framework settings). GSD has no equivalent of `journal.json` -- its tracking is distributed across markdown files and SUMMARY.md artifacts.

**What changes from GSD and why:** SciAi centralizes entity tracking into `journal.json` because the research domain has more entity types (questions, hypotheses, experiments, findings) with richer cross-references than GSD's phases/plans. Markdown table parsing for these relationships would be fragile.

### Alternative A: JSON Source of Truth with On-Demand Markdown Views (sciaiplan.md proposal)

- `journal.json` and `state.json` are authoritative; markdown views generated via `render` command
- Entity records remain as markdown with YAML frontmatter (hybrid approach)
- Pros:
  - Programmatically robust -- no markdown table parsing
  - Atomic writes via write-to-temp-then-rename prevent corruption
  - Entity cross-references are arrays of IDs, trivially queryable
  - Token-efficient (no whitespace padding from markdown tables)
- Cons:
  - Two representations to keep in sync (JSON index + markdown entity files)
  - Developers browsing `.research/` on GitHub see stale or missing markdown views unless `render` was recently run
  - Entity records are still markdown -- so the system is hybrid, not fully JSON

### Alternative B: Markdown as Source of Truth (GSD pattern)

- State, journal, and entity records all live in markdown with YAML frontmatter
- CLI parses frontmatter for programmatic operations; markdown body for human context
- Pros:
  - Single representation -- no sync issues
  - Human-readable without any render step; GitHub/git browsing works natively
  - Proven in GSD at its scale
  - Simpler mental model: "everything is a markdown file"
- Cons:
  - Cross-reference queries require scanning multiple files and parsing frontmatter
  - Markdown table manipulation is fragile (alignment, escaping)
  - No centralized index -- listing all experiments requires directory scanning
  - GSD's scale (phases/plans) is smaller than SciAi's entity graph (Q/H/E/F with cross-links)

### Alternative C: JSON Source of Truth for Everything (no markdown entity records)

- `journal.json` contains full entity data (not just index entries), eliminating Q001.md/H001.md/etc.
- Pros:
  - Single source of truth with no sync issues
  - All queries are JSON operations -- no frontmatter parsing
  - Simplest programmatic model
- Cons:
  - `journal.json` becomes large and hard to diff in git
  - Agents reading a single experiment must load the entire journal
  - Loses the natural "one file per entity" organization that aids human navigation
  - Long-form sections (experiment method, analysis narrative) are awkward in JSON strings

**Decision: [TBD]**

---

## Decision Point 2: journal.json Structure

### Context

`sciaiplan.md` proposes `journal.json` with four top-level arrays: `questions`, `hypotheses`, `experiments`, `findings`. Each array element is a summary record (ID, status, dates, cross-reference IDs) -- the detailed content lives in the corresponding markdown entity file.

### GSD Comparison

GSD has no centralized journal. Tracking is distributed: `ROADMAP.md` lists phases/plans, each `SUMMARY.md` records completion, and `STATE.md` tracks position. Entity relationships are implicit (plans reference phases by naming convention). GSD's `bin/lib/state.cjs` reads/writes `STATE.md` frontmatter for position tracking.

**What changes:** SciAi adds a centralized index because its entity graph is richer (4 entity types with N-to-M cross-references vs. GSD's linear phase-to-plan hierarchy).

### Alternative A: Four Parallel Arrays (sciaiplan.md proposal)

```json
{
  "questions": [
    { "id": "Q001", "title": "...", "status": "open", "created": "...", "updated": "...", "related_hypotheses": ["H001"], "related_experiments": [], "tags": [] }
  ],
  "hypotheses": [
    { "id": "H001", "status": "untested", "question": "Q001", "experiments": ["E001"], "findings": [], "confidence": null }
  ],
  "experiments": [
    { "id": "E001", "title": "...", "status": "created", "hypothesis": "H001", "depends_on": [], "created": "...", "updated": "..." }
  ],
  "findings": [
    { "id": "F001", "hypotheses": ["H001"], "experiments": ["E001"], "confidence": "high" }
  ]
}
```

- Pros:
  - Clean separation by entity type
  - Easy to list/filter one type (e.g., all experiments)
  - Mirrors the conceptual model (questions, hypotheses, experiments, findings are distinct)
- Cons:
  - Cross-references are duplicated (H001 lists E001, and E001 lists H001) -- risk of desync
  - Finding an entity by ID requires knowing its type first, or scanning all four arrays
  - Adding a new entity type requires a schema change to journal.json

### Alternative B: Single Entity Array with Type Field

```json
{
  "entities": [
    { "id": "Q001", "type": "question", "title": "...", "status": "open", "refs": ["H001"], "created": "...", "tags": [] },
    { "id": "H001", "type": "hypothesis", "status": "untested", "refs": ["Q001", "E001"], "confidence": null },
    { "id": "E001", "type": "experiment", "title": "...", "status": "created", "refs": ["H001"], "depends_on": [] }
  ]
}
```

- Pros:
  - Lookup by ID is a single array scan regardless of type
  - Cross-references are unified in a single `refs` array -- no duplication of link semantics
  - Adding new entity types requires no schema change
- Cons:
  - Listing all experiments requires filtering by type
  - Type-specific fields (e.g., `confidence` on hypotheses, `depends_on` on experiments) become optional/polymorphic
  - Less self-documenting -- the four-array structure makes the domain model visible

### Alternative C: Four Arrays with a Separate Cross-Reference Index

```json
{
  "questions": [ { "id": "Q001", "title": "...", "status": "open", "created": "...", "tags": [] } ],
  "hypotheses": [ { "id": "H001", "status": "untested", "confidence": null } ],
  "experiments": [ { "id": "E001", "title": "...", "status": "created", "depends_on": [] } ],
  "findings": [ { "id": "F001", "confidence": "high" } ],
  "links": [
    { "from": "Q001", "to": "H001", "type": "motivates" },
    { "from": "H001", "to": "E001", "type": "tested_by" },
    { "from": "E001", "to": "F001", "type": "produced" }
  ]
}
```

- Pros:
  - No duplicated cross-references -- link table is the single source
  - Entity records are simpler (no reference arrays)
  - Relationships are typed and queryable independently
  - Easy to add new relationship types without changing entity schemas
- Cons:
  - Two lookups to answer "what experiments test H001?" (scan links, then look up experiments)
  - Link table grows combinatorially for heavily-linked entities
  - More complex mutation logic (add entity + add links as separate operations)
  - Less conventional -- most CLI tools embed references directly

**Decision: [TBD]**

---

## Decision Point 3: state.json Fields and Scope

### Context

`sciaiplan.md` proposes `state.json` with session state, active experiment tracking, open threads, key decisions, and quick task storage. The question is what belongs in session state vs. elsewhere.

### GSD Comparison

GSD's `STATE.md` (ref: `~/.claude/get-shit-done/templates/state.md`) tracks: current position (phase/plan), status, last activity, performance metrics, accumulated context (decisions, blockers), and session continuity. It is intentionally kept under 100 lines as a "digest, not archive."

**What changes:** SciAi's `state.json` adds `quick_tasks` (an unbounded array that grows with use), `open_threads` (conversation context), and `key_decisions` (duplicating what's in entity records and PROJECT.md). These additions risk bloating the session state file.

### Alternative A: Broad state.json (sciaiplan.md proposal)

```json
{
  "status": "initialized",
  "active_experiment": null,
  "last_updated": null,
  "current_focus": "",
  "session_context": "",
  "open_threads": [],
  "key_decisions": [],
  "quick_tasks": [],
  "archived_quick_tasks_count": 0
}
```

- Pros:
  - Single file for all session state -- workflows read one file
  - Quick tasks are immediately visible in state
  - Key decisions provide fast context without reading entity files
- Cons:
  - `quick_tasks` array grows unbounded until archival threshold (15 entries) -- adds noise to session state
  - `key_decisions` duplicates information from entity frontmatter and PROJECT.md
  - `open_threads` is vague -- unclear what constitutes a "thread" vs. general session context
  - Violates GSD's "under 100 lines" state principle (when serialized with quick tasks)

### Alternative B: Minimal state.json (session state only)

```json
{
  "status": "initialized",
  "active_experiment": null,
  "last_updated": null,
  "current_focus": "",
  "session_context": "",
  "stopped_at": ""
}
```

- Quick tasks tracked in their own file (`.research/quick/quick-tasks.json`)
- Key decisions live in PROJECT.md and entity frontmatter (no duplication)
- Open threads captured in `session_context` as free text
- Pros:
  - Small, fast to read, focused on session restoration
  - No duplication of decision/task data
  - Follows GSD's "digest, not archive" principle
  - Quick tasks can grow without affecting session state reads
- Cons:
  - Two files to read for full context (state.json + quick-tasks.json)
  - Workflows that show quick tasks need an additional file read

### Alternative C: Moderate state.json with Quick Tasks Separated

```json
{
  "status": "initialized",
  "active_experiment": null,
  "last_updated": null,
  "current_focus": "",
  "session_context": "",
  "stopped_at": "",
  "open_threads": [],
  "key_decisions": []
}
```

- Quick tasks in separate file; `open_threads` and `key_decisions` kept in state
- Pros:
  - Balances context availability with file size
  - Quick tasks don't bloat state
- Cons:
  - Still duplicates key decisions
  - `open_threads` semantics remain unclear

**Decision: [TBD]**

---

## Decision Point 4: config.json Scope

### Context

`sciaiplan.md` proposes a minimal config.json with version, model profile, commit_docs, results_path, and workflow toggles. The question is what should be configurable vs. hardcoded.

### GSD Comparison

GSD's `config.json` (ref: `~/.claude/get-shit-done/templates/config.json`) is significantly richer: mode, granularity, parallelization settings, gate toggles (confirm_project, confirm_phases, etc.), safety settings, and workflow toggles. GSD's `core.cjs` `loadConfig()` function (ref: `~/.claude/get-shit-done/bin/lib/core.cjs` lines 68-130) provides defaults for all fields and handles migration of deprecated keys.

**What changes:** SciAi's proposed config is much simpler. This may be appropriate (fewer moving parts in a research framework) or it may be too minimal (no safety gates, no granularity control).

### Alternative A: Minimal Config (sciaiplan.md proposal)

```json
{
  "version": "0.1.0",
  "model_profile": "balanced",
  "commit_docs": true,
  "results_path": "",
  "workflow": {
    "plan_check": true,
    "discussion": true
  }
}
```

- Pros:
  - Simple -- only settings that directly affect research workflow
  - Less surface area to misconfigure
  - `results_path` is research-specific and important
- Cons:
  - No safety gates (GSD has `always_confirm_destructive`, `always_confirm_external_services`)
  - No granularity/depth control for plan detail level
  - No parallelization settings (if supporting concurrent experiment execution)
  - No model overrides per agent role

### Alternative B: GSD-Adapted Config (full feature parity)

```json
{
  "version": "0.1.0",
  "model_profile": "balanced",
  "commit_docs": true,
  "results_path": "",
  "workflow": {
    "plan_check": true,
    "discussion": true,
    "auto_advance": false
  },
  "safety": {
    "confirm_destructive": true,
    "confirm_external_services": true
  },
  "model_overrides": null
}
```

- Pros:
  - Safety gates prevent accidental destructive operations
  - Model overrides allow per-agent tuning (e.g., cheaper model for codebase mapping)
  - Follows GSD's proven config pattern more closely
- Cons:
  - More settings to document and maintain
  - Some GSD settings (parallelization, granularity) may not apply to research workflows
  - Risk of feature creep in v0.1.0

### Alternative C: Minimal + Extensible (start lean, grow by need)

```json
{
  "version": "0.1.0",
  "model_profile": "balanced",
  "commit_docs": true,
  "results_path": "",
  "workflow": {
    "plan_check": true,
    "discussion": true
  }
}
```

Same as Alternative A but with documented extension points: `loadConfig()` merges user config with defaults (as GSD does), so new fields can be added in later phases without breaking existing configs. Safety gates, model overrides, etc. are deferred to when they're needed.

- Pros:
  - Ship fast with minimal config
  - Extension mechanism is ready (just add defaults in `loadConfig()`)
  - Avoids speculative features
- Cons:
  - Users who want safety gates must wait
  - Risk of needing breaking config changes later if extension points aren't designed well

**Decision: [TBD]**

---

## Decision Point 5: Experiment Record Frontmatter Schema

### Context

`sciaiplan.md` proposes experiment records as markdown files with YAML frontmatter containing: `id`, `status`, `hypothesis` (nullable), `depends_on` (nullable list), `plan_file`, `results_path`, `version_counter` (integer), and `tags`. Key design choices include: nullable hypothesis (for exploratory experiments), a `depends_on` list for experiment dependencies, and a `version_counter` integer that increments on replan/re-run.

### GSD Comparison

GSD has no direct equivalent of experiment records. The closest analogy is plan files (`XX-YY-PLAN.md`) which have frontmatter specifying phase, plan number, type, wave, and dependencies. GSD tracks versioning through SUMMARY.md files, not through version counters in plan frontmatter. GSD's dependency model is simpler: plans depend on other plans within a phase via `depends_on` in frontmatter, validated at plan time.

**What changes:** SciAi adds richer frontmatter because experiments have a more complex lifecycle than GSD plans (nullable hypothesis, re-run semantics, dependency graphs across experiments rather than within a single phase).

### Alternative A: Full Frontmatter (sciaiplan.md proposal)

```yaml
---
id: E001
status: created
hypothesis: H001    # nullable -- null for exploratory
depends_on:         # nullable -- list of experiment IDs
  - E003
plan_file: PLAN.md
results_path: StudyResults/E001-noise-test/
version_counter: 1  # increments on replan/re-run
tags: [noise, robustness]
created: 2026-03-14
updated: 2026-03-14
---
```

- Pros:
  - All experiment metadata in one place
  - `version_counter` is simple (integer increment)
  - `depends_on` enables dependency graph validation at creation and run time
  - Nullable hypothesis supports both hypothesis-driven and exploratory experiments
- Cons:
  - `version_counter` can desync from actual history directory contents if files are manually edited
  - `results_path` in frontmatter duplicates information derivable from config (`config.results_path/{E_ID}-slug/`)
  - `plan_file` is always `PLAN.md` by convention -- storing it is redundant

### Alternative B: Derived Fields Removed

```yaml
---
id: E001
status: created
hypothesis: H001
depends_on:
  - E003
version_counter: 1
tags: [noise, robustness]
created: 2026-03-14
updated: 2026-03-14
---
```

- `results_path` derived from `config.results_path + "/" + id + "-" + slug`
- `plan_file` always `PLAN.md` by convention (not stored)
- Pros:
  - No redundant fields that can desync
  - Simpler frontmatter
- Cons:
  - Requires config access to resolve results path (can't determine from record alone)
  - If convention changes, all code that assumes `PLAN.md` must be updated
  - Loses flexibility for custom results paths per experiment

### Alternative C: Version Counter Replaced by History Directory Scan

```yaml
---
id: E001
status: created
hypothesis: H001
depends_on:
  - E003
results_path: StudyResults/E001-noise-test/
tags: [noise, robustness]
created: 2026-03-14
updated: 2026-03-14
---
```

- Version determined by scanning `history/` directory (count of `E001-v*.md` files + 1)
- Pros:
  - Version is always accurate (derived from filesystem, not a counter that can desync)
  - One less field to maintain
- Cons:
  - Directory scan on every version check (minor performance cost)
  - If history directory is deleted or corrupted, version information is lost
  - Harder to determine version without filesystem access (e.g., reading only the frontmatter)

**Decision: [TBD]**

---

## Decision Point 6: Relationship Between JSON Records and Markdown Entity Files

### Context

`sciaiplan.md` proposes a hybrid model: `journal.json` serves as a centralized index (ID, status, cross-references for each entity), while individual markdown files (Q001.md, H001.md, E001.md, F001.md) contain detailed content (narrative, method descriptions, analysis). The CLI reads/writes `journal.json` for listing and status operations; agents read markdown files for detailed context.

This creates a dual-source situation: entity status exists in both `journal.json` and the markdown file's frontmatter. `sciaiplan.md`'s `doctor.cjs` includes "status inconsistency" detection for exactly this problem.

### GSD Comparison

GSD avoids this dual-source problem by having no centralized index. Each artifact (PLAN.md, SUMMARY.md) is self-contained. `STATE.md` tracks position but doesn't duplicate per-artifact status. The trade-off is that listing all plans requires directory scanning and frontmatter parsing.

**What changes:** SciAi introduces the dual-source pattern because research workflows need fast entity listing and cross-reference queries that directory scanning can't efficiently provide. The cost is a sync invariant that must be maintained.

### Alternative A: Dual Source with Doctor Validation (sciaiplan.md proposal)

- `journal.json` contains summary records (ID, status, cross-refs)
- Markdown files contain full records (frontmatter mirrors journal entry + detailed content)
- `doctor.cjs` validates consistency between the two
- Status updates go through CLI (updates both simultaneously)
- Pros:
  - Fast listing/filtering via `journal.json` without scanning files
  - Rich content in markdown files for agents and humans
  - Doctor catches drift from manual edits
- Cons:
  - Every status update must write two files atomically (or risk inconsistency)
  - Manual edits to markdown frontmatter create drift that only doctor catches
  - More complex mutation logic in every CLI command

### Alternative B: JSON Index as Single Source (markdown files have no frontmatter status)

- `journal.json` is the only source for status and cross-references
- Markdown files contain content only (no YAML frontmatter, or frontmatter with only `id` for identification)
- Pros:
  - Single source of truth for status -- no sync issues
  - Simpler CLI logic (only write `journal.json` for status changes)
  - Doctor validation for status consistency becomes unnecessary
- Cons:
  - Reading a markdown file alone doesn't tell you its status
  - Breaks convention that YAML frontmatter contains metadata (agents expect this)
  - Harder to reconstruct journal.json if it's lost (no redundancy)

### Alternative C: Markdown as Source, JSON as Cache

- Markdown frontmatter is authoritative
- `journal.json` is a generated cache (rebuilt by scanning markdown files)
- `sci-tools.cjs journal rebuild` regenerates the cache
- Pros:
  - Markdown files are self-contained and authoritative
  - Manual edits to markdown are the correct way to update status
  - `journal.json` loss is recoverable (just rebuild)
- Cons:
  - Every "fast" query still depends on the cache being current
  - Cache invalidation is the classic hard problem -- when to rebuild?
  - Write operations must update both (same dual-write issue) or accept stale cache

**Decision: [TBD]**

---

## Decision Point 7: Entity Cross-Referencing Approach

### Context

SciAi entities form a graph: questions motivate hypotheses, hypotheses are tested by experiments, experiments produce findings, findings may answer questions or spawn new ones. `sciaiplan.md` proposes bidirectional ID arrays embedded in each entity (e.g., H001 has `experiments: ["E001"]` and E001 has `hypothesis: "H001"`).

### GSD Comparison

GSD's cross-referencing is minimal and unidirectional: plans reference a phase by naming convention (`01-02-PLAN.md` is phase 01, plan 02), and `depends_on` in plan frontmatter references other plans. There is no bidirectional linking or link validation. GSD's `doctor.cjs` (if it exists) does not validate cross-references between artifacts.

**What changes:** SciAi has a richer entity graph requiring bidirectional navigation (e.g., "show all experiments testing H001" and "show which hypothesis E001 tests"). This requires either bidirectional references (with sync cost) or a query mechanism.

### Alternative A: Bidirectional ID Arrays in Entities (sciaiplan.md proposal)

- Each entity stores references to related entities of each type
- Example: H001 has `experiments: ["E001", "E002"]`; E001 has `hypothesis: "H001"`
- Pros:
  - Reading one entity gives full relationship context
  - No separate lookup needed -- agents see all links immediately
  - Intuitive for humans reading frontmatter
- Cons:
  - Bidirectional references must be kept in sync (add experiment to hypothesis AND hypothesis to experiment)
  - Doctor validation needed to detect asymmetric links
  - N-to-M relationships (findings linking to multiple hypotheses and experiments) create many sync points

### Alternative B: Unidirectional References (child points to parent)

- Only "child" entities reference "parents": experiments reference hypotheses, findings reference experiments
- To find "all experiments for H001," query journal.json filtering experiments by `hypothesis == "H001"`
- Pros:
  - Single direction of reference -- no sync issues
  - Adding an experiment only updates the experiment record (not the hypothesis too)
  - Simpler mutation logic
- Cons:
  - Reverse lookups require scanning (or an index like journal.json)
  - Reading a hypothesis alone doesn't show which experiments test it
  - Less informative frontmatter for human readers

### Alternative C: Separate Link Table in journal.json

- Entity records contain no cross-references
- All relationships stored in a `links` array in journal.json (see Decision Point 2, Alternative C)
- Pros:
  - Single source for all relationships
  - No sync between entity records
  - Typed relationships ("motivates", "tested_by", "produced") enable richer queries
- Cons:
  - Entity records lack relationship context when read in isolation
  - Every relationship query requires reading journal.json
  - More complex data model for a v0.1.0 tool

**Decision: [TBD]**

---

## Pending PROJECT.md Decisions Addressed

| Pending Decision | Addressed In |
|---|---|
| JSON as source of truth (not markdown) | Decision Point 1 |
| Closely adapt GSD patterns (as applied to data shapes) | All decision points include GSD Comparison sections analyzing what to adapt vs. change |

The third pending decision ("Domain-agnostic agents + toolkit plugins") is out of scope for this document and will be addressed in DSGN-02 (Agent Architecture).

---

## GSD Source Files Referenced

| File | Referenced In | Purpose |
|---|---|---|
| `~/.claude/get-shit-done/templates/state.md` | Decision Points 1, 3 | GSD state template (markdown source of truth pattern) |
| `~/.claude/get-shit-done/templates/config.json` | Decision Point 4 | GSD config structure and scope |
| `~/.claude/get-shit-done/bin/lib/core.cjs` (lines 68-130) | Decision Points 1, 4 | `loadConfig()` with defaults, migration, and field resolution |
| `~/.claude/get-shit-done/bin/lib/core.cjs` (output helpers) | Decision Point 1 | File write patterns (no atomicWriteJSON in GSD -- it writes markdown) |

Note: GSD does not implement `atomicWriteJSON` (write-to-temp-then-rename). GSD writes markdown state files directly via `fs.writeFileSync`. The atomic write pattern proposed in `sciaiplan.md` is new infrastructure, not adapted from GSD.
