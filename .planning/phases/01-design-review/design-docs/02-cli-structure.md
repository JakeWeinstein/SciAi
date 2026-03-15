# Design Review: CLI Structure

## Overview

This document evaluates the CLI tool design proposed in `sciaiplan.md` for `sci-tools.cjs` -- the mutation gateway through which all state changes flow. It covers command routing, lib module boundaries, atomic write implementation, output format, error handling, and ID generation. Each decision builds on the locked JSON schema decisions from plan 01:

- **DP1-A:** JSON source of truth with on-demand markdown views
- **DP2-A:** Four parallel arrays in journal.json (questions, hypotheses, experiments, findings)
- **DP3-C:** Moderate state.json with quick tasks separated
- **DP4-C:** Minimal config + extensible via loadConfig() defaults
- **DP5-A:** Full experiment frontmatter (nullable hypothesis, depends_on, version_counter)
- **DP6-A:** Dual source with doctor validation (journal.json + markdown entity files)
- **DP7-A:** Bidirectional ID arrays in entities

Since the CLI reads and writes these decided data shapes, its structure must align with them. The CLI also serves as the interface between agents/workflows and the filesystem -- getting its boundaries right is prerequisite to designing the state machine (plan 03) and agent architecture (plan 04).

---

## Decision Point 1: Command Routing Pattern

### Context

`sciaiplan.md` proposes group-based command dispatch: `sci-tools.cjs <group> <command> [args]` with 8 groups (`journal`, `state`, `experiment`, `config`, `toolkit`, `doctor`, `research`, `render`). Each group maps to a lib module. Agents and workflows call commands like `node sci-tools.cjs journal add-row hypotheses '{...}'`.

### GSD Comparison

GSD's `gsd-tools.cjs` (lines 143-592) uses a hybrid approach: some commands are group-based (`state load`, `state json`, `state advance-plan`, `phase add`, `roadmap analyze`, `verify plan-structure`) while others are flat (`commit`, `resolve-model`, `generate-slug`, `current-timestamp`). The router is a single `switch` statement on `args[0]`, with nested `if/else` chains for subcommands within each group (e.g., `state` has 13 subcommands at lines 179-247).

GSD also has compound `init` commands (`init execute-phase`, `init plan-phase`, etc.) that aggregate multiple operations into a single call -- reducing the number of CLI invocations workflows need to make.

**What changes from GSD:** SciAi's proposed groups are more uniform (all group-based) and domain-specific (`journal`, `experiment`, `doctor` replace GSD's `phase`, `roadmap`, `milestone`). SciAi drops GSD's flat utility commands and compound `init` pattern.

### Alternative A: Group-Based Dispatch (sciaiplan.md proposal)

All commands are `<group> <subcommand>`:
```
sci-tools.cjs journal add-row hypotheses '{...}'
sci-tools.cjs experiment create "title" --hypothesis H001
sci-tools.cjs state update-focus E001
sci-tools.cjs doctor run
sci-tools.cjs render journal --all
```

- Pros:
  - Consistent pattern -- every command follows the same structure
  - Self-documenting -- group names reveal available domains
  - Easy to add new commands within a group without polluting the top-level namespace
  - Maps cleanly to lib modules (one module per group)
- Cons:
  - Some operations don't fit cleanly into a group (e.g., `generate-slug`, `next-id` -- are these `core` commands?)
  - More verbose for simple utility operations (`sci-tools.cjs core generate-slug "My Title"` vs. `sci-tools.cjs generate-slug "My Title"`)
  - Loses GSD's compound `init` pattern which reduces workflow boilerplate

### Alternative B: Hybrid Flat + Group (GSD pattern)

Group-based for domain operations, flat for utilities and compound commands:
```
sci-tools.cjs journal add-row hypotheses '{...}'
sci-tools.cjs experiment create "title" --hypothesis H001
sci-tools.cjs generate-slug "My Title"
sci-tools.cjs next-id Q
sci-tools.cjs init run-experiment E001
```

- Pros:
  - Utility commands stay concise (no forced grouping)
  - Compound `init` commands reduce workflow boilerplate (one call loads all context for a workflow)
  - Proven at GSD's scale (50+ command files reference gsd-tools.cjs)
  - Natural evolution path -- start flat, group when namespace gets crowded
- Cons:
  - Less consistent -- callers must know which commands are grouped and which are flat
  - Top-level namespace grows as features are added
  - Compound `init` commands couple the CLI to specific workflow patterns

### Alternative C: Fully Flat with Namespaced Commands

All commands at top level using hyphenated names:
```
sci-tools.cjs journal-add-row hypotheses '{...}'
sci-tools.cjs experiment-create "title" --hypothesis H001
sci-tools.cjs state-update-focus E001
sci-tools.cjs generate-slug "My Title"
```

- Pros:
  - Simplest router -- single switch statement, no nesting
  - Tab-completion works without intermediate group level
  - Easy to discover all commands with `--help`
- Cons:
  - Namespace pollution -- all commands compete for unique prefixes
  - Harder to discover related commands (no grouping structure)
  - Long command names for domain operations
  - Does not match GSD's established pattern at all

**Decision: [TBD]**

---

## Decision Point 2: Lib Module Boundaries

### Context

`sciaiplan.md` proposes 9 lib modules: `core.cjs`, `state.cjs`, `journal.cjs`, `render.cjs`, `experiment.cjs`, `config.cjs`, `doctor.cjs`, `research.cjs`, `quick.cjs`. Each corresponds roughly to a command group.

The key question is responsibility separation -- particularly where experiment state machine logic lives (in `experiment.cjs` or split across `journal.cjs` + `experiment.cjs`?), and whether `research.cjs` and `quick.cjs` warrant their own modules or belong in existing ones.

### GSD Comparison

GSD has 9 lib modules: `core.cjs`, `state.cjs`, `phase.cjs`, `roadmap.cjs`, `verify.cjs`, `config.cjs`, `template.cjs`, `milestone.cjs`, `commands.cjs`, `init.cjs`, `frontmatter.cjs` (11 total). Each module is cohesive around a single concern:

- `core.cjs` (lines 1-492): Shared utilities only -- no domain logic. Provides `loadConfig`, `output`, `error`, `findPhaseInternal`, `resolveModelInternal`, `generateSlugInternal`. Notably, GSD's core does NOT do `atomicWriteJSON` since GSD writes markdown, not JSON.
- `state.cjs` (lines 1-722): All STATE.md read/write/progression operations. Includes frontmatter sync, field extraction, session recording. Self-contained -- does not call other lib modules except `core.cjs` and `frontmatter.cjs`.
- `phase.cjs` (lines 1-902): Phase CRUD, query, lifecycle, plan indexing. The heaviest module.
- `commands.cjs`: Grab-bag for operations that don't fit elsewhere (`generate-slug`, `list-todos`, `commit`, `progress`).

**What changes:** SciAi adds `journal.cjs` (no GSD equivalent -- GSD has no centralized index), `experiment.cjs` (combines aspects of GSD's `phase.cjs` lifecycle with domain-specific state machine), `render.cjs` (new -- GSD doesn't generate markdown views), `doctor.cjs` (new -- GSD's `verify.cjs` does structural validation but not cross-reference consistency), `research.cjs` and `quick.cjs` (no GSD equivalents).

### Alternative A: Nine Modules as Proposed (sciaiplan.md)

```
core.cjs       -- nextId, loadConfig, slugify, atomicWriteJSON, model profiles
state.cjs      -- state.json read/write/session
journal.cjs    -- journal.json CRUD (add-row, update-status, list, status)
render.cjs     -- JOURNAL.md + STATE.md generation from JSON
experiment.cjs -- experiment CRUD + status state machine + dependency graph
config.cjs     -- config.json load/merge/save
doctor.cjs     -- cross-reference validation, stale paths, drift detection
research.cjs   -- research log append, tag search, rendering
quick.cjs      -- quick task init, record, list, archive
```

- Pros:
  - One module per domain concern -- clear ownership
  - Module names directly communicate responsibility
  - Each module can be understood in isolation
- Cons:
  - `journal.cjs` and `experiment.cjs` have overlapping concerns: both mutate journal.json (experiments are entries in journal.json's `experiments` array). Who owns `journal.json` writes?
  - `research.cjs` is thin -- append to a log file and search tags could live in `journal.cjs`
  - `quick.cjs` is thin -- quick task CRUD could live in `state.cjs` (where GSD would put it) since quick tasks are session-adjacent
  - 9 modules is 50% more than necessary if some are under 50 lines

### Alternative B: Consolidated Modules (fewer, thicker)

```
core.cjs       -- nextId, loadConfig, slugify, atomicWriteJSON, model profiles
state.cjs      -- state.json read/write/session + quick task operations
journal.cjs    -- journal.json CRUD + research log operations
experiment.cjs -- experiment CRUD + status state machine + dependency graph + render
config.cjs     -- config.json load/merge/save
doctor.cjs     -- cross-reference validation, stale paths, drift detection
```

- `render.cjs` merged into the modules that own the data (`journal.cjs` renders JOURNAL.md, `state.cjs` renders STATE.md)
- `quick.cjs` merged into `state.cjs` (quick tasks are session state per DP3-C, which separated them from state.json but they're still state-adjacent)
- `research.cjs` merged into `journal.cjs` (research log is a journal-adjacent index)
- Pros:
  - 6 modules -- each substantial enough to justify its own file
  - Clearer ownership: `journal.cjs` owns all journal.json mutations, `state.cjs` owns all session state
  - Fewer cross-module dependencies
  - Follows GSD's pattern where `commands.cjs` absorbs small utilities
- Cons:
  - `journal.cjs` becomes large (CRUD + research log + journal rendering)
  - `experiment.cjs` becomes large (CRUD + state machine + dependency graph + experiment rendering)
  - Harder to find specific functionality within larger files
  - Research and quick task concerns are buried within larger modules

### Alternative C: Split by Data Ownership (strict single-writer)

```
core.cjs       -- nextId, loadConfig, slugify, atomicWriteJSON, model profiles
state.cjs      -- ONLY state.json read/write (including quick tasks per DP3-C's separate file)
journal.cjs    -- ONLY journal.json read/write (all four arrays)
entity.cjs     -- markdown entity file CRUD (Q/H/E/F .md files)
experiment.cjs -- experiment lifecycle orchestration (calls journal.cjs + entity.cjs)
render.cjs     -- all markdown rendering (JOURNAL.md, STATE.md)
config.cjs     -- config.json load/merge/save
doctor.cjs     -- cross-reference validation across all data sources
research.cjs   -- research log (separate from journal)
```

- `journal.cjs` is the single writer for journal.json -- experiment.cjs calls it for updates
- `entity.cjs` is the single writer for markdown files -- experiment.cjs calls it for file creation/updates
- Pros:
  - Strict single-writer prevents conflicting mutations to the same file
  - Aligns with DP6-A (dual source): journal.cjs owns the JSON index, entity.cjs owns the markdown files
  - Doctor only needs to read, not write, simplifying its module
  - experiment.cjs becomes an orchestrator, not a data accessor
- Cons:
  - More modules (9) with more inter-module dependencies
  - experiment.cjs must coordinate journal.cjs + entity.cjs for every operation (two calls per mutation)
  - Adds `entity.cjs` which has no GSD equivalent (GSD doesn't have a centralized entity file manager)
  - Over-engineering for v0.1.0 -- single-writer discipline can be enforced by convention without a separate module

**Decision: [TBD]**

---

## Decision Point 3: Atomic Write Implementation

### Context

`sciaiplan.md` proposes `atomicWriteJSON(filePath, data)` in `core.cjs` using write-to-temp-then-rename: write to `{file}.tmp.{pid}`, then `fs.renameSync(tmp, target)`. This prevents corruption from partial writes or crashes. All JSON mutations (`journal.json`, `state.json`, `config.json`) go through this function.

This is new infrastructure -- not adapted from GSD.

### GSD Comparison

GSD uses `fs.writeFileSync` directly for all writes (STATE.md, ROADMAP.md, REQUIREMENTS.md, config.json). GSD's `state.cjs` `writeStateMd` function (line 679) calls `fs.writeFileSync(statePath, synced, 'utf-8')` with no atomic protection. GSD has never experienced corruption from this approach in practice, but GSD writes markdown (which is more tolerant of partial writes) and GSD does not have concurrent agent writes to the same file.

**What changes:** SciAi's JSON-as-source-of-truth decision (DP1-A) makes atomic writes more important. A partial JSON write produces invalid JSON (no recovery), while a partial markdown write usually produces recoverable content. Additionally, SciAi supports multiple concurrent experiments, raising the possibility of concurrent agent writes to `journal.json`.

### Alternative A: Write-to-Temp-Then-Rename (sciaiplan.md proposal)

```javascript
function atomicWriteJSON(filePath, data) {
  const tmp = `${filePath}.tmp.${process.pid}`;
  fs.writeFileSync(tmp, JSON.stringify(data, null, 2), 'utf-8');
  fs.renameSync(tmp, filePath);
}
```

- Pros:
  - `rename` is atomic on POSIX (single inode update)
  - No window where the file is partially written
  - Standard pattern used by databases, package managers, and editors
  - Process ID in temp name prevents collisions between concurrent processes
- Cons:
  - Not truly atomic on Windows across volumes (rename requires same filesystem)
  - Does not protect against concurrent *reads* of the same file during write
  - Does not protect against two processes writing simultaneously (last rename wins, first process's changes lost)
  - Leaves orphaned `.tmp` files if process crashes between write and rename

### Alternative B: Direct writeFileSync (GSD pattern)

```javascript
function writeJSON(filePath, data) {
  fs.writeFileSync(filePath, JSON.stringify(data, null, 2), 'utf-8');
}
```

- Pros:
  - Simpler -- no temp files, no rename
  - Proven in GSD (no reported corruption)
  - No orphaned temp files
  - No rename edge cases on Windows
- Cons:
  - Partial write on crash/kill produces invalid JSON (unrecoverable without backup)
  - SciAi's JSON source of truth (DP1-A) makes this riskier than GSD's markdown writes
  - No protection against concurrent writes (same as Alternative A, but also corrupts on partial write)

### Alternative C: Atomic Write with Advisory Locking

```javascript
function atomicWriteJSON(filePath, data) {
  const lockFile = `${filePath}.lock`;
  const fd = fs.openSync(lockFile, 'wx');  // fails if lock exists
  try {
    const tmp = `${filePath}.tmp.${process.pid}`;
    fs.writeFileSync(tmp, JSON.stringify(data, null, 2), 'utf-8');
    fs.renameSync(tmp, filePath);
  } finally {
    fs.closeSync(fd);
    fs.unlinkSync(lockFile);
  }
}
```

- Pros:
  - Atomic rename PLUS mutual exclusion between concurrent writers
  - Detects concurrent write attempts (second process gets EEXIST on lock)
  - Prevents lost updates from concurrent agents
- Cons:
  - Stale locks on crash (lock file not cleaned up) -- needs `lockfile-with-timeout` logic
  - More complex error handling (lock acquisition failure, lock cleanup)
  - May be over-engineering for v0.1.0 -- concurrent journal.json writes require two agents to be mutating journal state simultaneously, which the workflow layer should prevent
  - `fs.openSync(path, 'wx')` is advisory only -- doesn't prevent `writeFileSync` from bypassing the lock

**Decision: [TBD]**

---

## Decision Point 4: Output Format Conventions

### Context

`sciaiplan.md` does not explicitly specify the output format for CLI commands. The implicit convention (from usage examples) is JSON stdout for programmatic consumers (agents, workflows) and human-readable for user-facing commands (`status`, `render`).

### GSD Comparison

GSD's `core.cjs` `output()` function (lines 35-51) standardizes all output:
- Default: JSON to stdout via `process.stdout.write(JSON.stringify(result, null, 2))`
- `--raw` flag: raw string output for bash consumption (e.g., `gsd-tools.cjs generate-slug "text" --raw` outputs just the slug)
- Large payloads (>50KB): writes to a temp file and outputs `@file:/path` for the caller to read
- Errors: `process.stderr.write('Error: ' + message)` with `process.exit(1)`

This dual-mode pattern (JSON default + `--raw` option) appears throughout GSD's codebase. Callers use `--raw` when they need a single value for bash variable assignment.

**What changes:** SciAi's agents consume CLI output programmatically (JSON parsing), while users interact through slash commands (human-readable). The question is whether to adopt GSD's `--raw` dual-mode or define separate conventions.

### Alternative A: JSON-Only Output (always JSON, no --raw)

```javascript
function output(result) {
  process.stdout.write(JSON.stringify(result, null, 2));
  process.exit(0);
}
```

- Agents/workflows parse JSON response for all commands
- Human-readable formatting happens in the skill/workflow layer, not the CLI
- Pros:
  - Simpler CLI -- one output mode
  - Consistent for all consumers -- no ambiguity about what format to expect
  - JSON is more structured than raw strings -- callers can extract specific fields
- Cons:
  - Verbose for simple operations (getting a slug returns `{"slug": "my-title"}` instead of `my-title`)
  - Bash variable assignment requires `jq` or JSON parsing: `SLUG=$(node sci-tools.cjs generate-slug "text" | jq -r '.slug')`
  - GSD's --raw mode exists for a reason -- many callers only need a single value

### Alternative B: JSON Default with --raw Flag (GSD pattern)

```javascript
function output(result, raw, rawValue) {
  if (raw && rawValue !== undefined) {
    process.stdout.write(String(rawValue));
  } else {
    process.stdout.write(JSON.stringify(result, null, 2));
  }
  process.exit(0);
}
```

- Dual mode: JSON for structured consumption, `--raw` for bash one-liners
- Pros:
  - Proven in GSD across 50+ callers
  - `--raw` makes bash scripting natural: `SLUG=$(node sci-tools.cjs generate-slug "text" --raw)`
  - No dependency on `jq` for simple value extraction
  - Large payload temp file support for agent context loading
- Cons:
  - Every command must define both a JSON result and a raw value
  - Two code paths to maintain and test
  - Callers must remember to pass `--raw` for bash usage

### Alternative C: JSON Default with Human-Readable Stderr

```javascript
function output(result) {
  process.stdout.write(JSON.stringify(result, null, 2));
  // Human-readable summary on stderr (visible in terminal, not captured by $(...)
  process.stderr.write(formatHuman(result));
  process.exit(0);
}
```

- stdout is always JSON (for programmatic consumption)
- stderr shows a human-readable summary (visible when run interactively)
- Pros:
  - Single stdout format -- no mode switching
  - Humans see readable output in terminal without `--raw`
  - Standard Unix convention (stdout for data, stderr for messages)
- Cons:
  - Errors also go to stderr -- need to distinguish error messages from human-readable summaries
  - Clutters stderr with non-error output (may confuse error monitoring)
  - Unconventional for CLI tools -- most tools use stderr only for errors
  - Not how GSD works -- diverges without clear benefit

**Decision: [TBD]**

---

## Decision Point 5: Error Handling and Exit Codes

### Context

`sciaiplan.md` does not specify error handling conventions for the CLI. The implicit pattern is that invalid operations (e.g., invalid state transitions, circular dependencies) return error messages. The question is how errors are reported and what exit codes mean.

### GSD Comparison

GSD's error handling is minimal but consistent:
- `core.cjs` `error()` function (line 53): `process.stderr.write('Error: ' + message); process.exit(1)`
- All errors exit with code 1 -- no distinction between "not found", "invalid input", "internal error"
- Success always exits with code 0
- Commands that find nothing return success with an empty/null result (e.g., `findPhaseInternal` returns `null`, not an error)
- No structured error objects -- just string messages on stderr

Callers in GSD workflows check for errors by checking exit code (non-zero = error) and parsing stderr. The simplicity works because GSD's error space is small.

**What changes:** SciAi has a richer error space: invalid state transitions (state machine), circular dependencies (graph validation), cross-reference inconsistencies (doctor), authentication failures (toolkit operations). A single exit code may be insufficient.

### Alternative A: Simple Binary Exit Codes (GSD pattern)

- Exit 0 = success, Exit 1 = error
- Error message on stderr as plain string
- Pros:
  - Simple -- callers check `$?` and parse stderr
  - Proven in GSD
  - No additional error parsing infrastructure needed
- Cons:
  - Cannot distinguish recoverable from fatal errors programmatically
  - Callers that need to handle specific error types must parse error message strings
  - State machine rejection ("cannot transition from X to Y") looks the same as "file not found"

### Alternative B: Semantic Exit Codes

- Exit 0 = success
- Exit 1 = general error
- Exit 2 = invalid input (bad arguments, invalid ID format)
- Exit 3 = invalid state (state machine violation, dependency cycle)
- Exit 4 = not found (entity, file, path does not exist)
- Pros:
  - Callers can switch on exit code for different error handling
  - State machine rejections distinguishable from input errors
  - Standard practice in many CLI tools (curl, git use multiple exit codes)
- Cons:
  - More complex for callers -- must handle multiple exit codes
  - Exit code meanings must be documented and memorized
  - Agent workflows may not benefit (they parse JSON output, not exit codes)
  - Risk of exit code proliferation as new error types emerge

### Alternative C: Structured JSON Errors with Binary Exit Code

- Exit 0 = success (JSON result on stdout)
- Exit 1 = error (JSON error on stdout)
- Error format: `{"error": true, "code": "INVALID_TRANSITION", "message": "...", "context": {...}}`
- Pros:
  - Rich error information for programmatic consumers
  - Error type distinguishable without string parsing
  - Context field can include state machine state, available transitions, etc.
  - Simple exit code for bash scripts (just 0 vs 1)
- Cons:
  - Errors on stdout (not stderr) -- breaks Unix convention
  - Callers must parse JSON to distinguish success from error (can't rely on exit code + stderr alone)
  - More complex error construction in every command
  - GSD's approach works fine -- this may be over-engineering

**Decision: [TBD]**

---

## Decision Point 6: ID Generation Strategy

### Context

`sciaiplan.md` proposes `nextId(prefix, directory)` in `core.cjs` which scans a directory for existing files matching the prefix pattern, finds the maximum numeric ID, and returns the next sequential ID (e.g., `Q001`, `H001`, `E001`, `F001`). This is analogous to how GSD generates plan IDs (by counting existing plan files).

The locked decisions affect this: DP2-A (four parallel arrays in journal.json) means entity IDs must be unique within their type array. DP7-A (bidirectional ID arrays) means IDs are referenced across entity types.

### GSD Comparison

GSD does not have a centralized `nextId` function. Plan IDs are derived from the plan file count in a phase directory (e.g., if 3 plans exist, next is `04`). Phase IDs are sequential integers. GSD has no entity-level ID generation because its entities (plans, phases) are identified by naming convention, not generated IDs.

**What changes:** SciAi needs a proper ID generation function because entities are created dynamically (users create questions, hypotheses, experiments at any time) rather than through a planning process. The ID must be globally unique within its type (no two experiments share an ID) and stable (referenced in cross-links per DP7-A).

### Alternative A: Max-Scan of Directory (sciaiplan.md proposal)

```javascript
function nextId(prefix, directory) {
  const files = fs.readdirSync(directory)
    .filter(f => f.match(new RegExp(`^${prefix}\\d{3}`)));
  const maxNum = files.reduce((max, f) => {
    const num = parseInt(f.match(/\d{3}/)[0], 10);
    return num > max ? num : max;
  }, 0);
  return `${prefix}${String(maxNum + 1).padStart(3, '0')}`;
}
```

- Scans `.research/experiments/`, `.research/questions/`, etc. for existing files
- Pros:
  - Simple, stateless -- no counter file to maintain or corrupt
  - Handles gaps correctly (if E002 is deleted, next is still E004 after E003)
  - Self-healing -- can recover from any filesystem state
  - Works even if journal.json is corrupt or missing
- Cons:
  - Directory scan on every ID generation (minor performance cost, negligible for SciAi's scale)
  - Vulnerable to race condition: two concurrent processes scan, both get E004, both try to create E004
  - Depends on file naming convention matching the ID pattern exactly
  - If files are moved/renamed, max-scan may produce duplicates

### Alternative B: Counter in journal.json

```javascript
function nextId(prefix, journal) {
  const key = `next_${prefix.toLowerCase()}_id`;
  const current = journal[key] || 1;
  journal[key] = current + 1;
  atomicWriteJSON(journalPath, journal);
  return `${prefix}${String(current).padStart(3, '0')}`;
}
```

- Stores next ID counter per type in journal.json: `{"next_q_id": 4, "next_h_id": 2, ...}`
- Pros:
  - No directory scanning -- O(1) ID generation
  - Counter is always correct (monotonically increasing)
  - No dependency on file naming conventions
- Cons:
  - Counter can desync from reality if journal.json is edited manually or restored from backup
  - ID gaps from deleted entities are permanent (counter never goes backward)
  - Adds mutable state to journal.json that wasn't in the decided schema (DP2-A)
  - Atomic write of journal.json needed just for ID generation -- heavier than necessary

### Alternative C: Max-Scan of journal.json Arrays

```javascript
function nextId(prefix, journal) {
  const typeMap = { Q: 'questions', H: 'hypotheses', E: 'experiments', F: 'findings' };
  const array = journal[typeMap[prefix]] || [];
  const maxNum = array.reduce((max, entry) => {
    const num = parseInt(entry.id.slice(1), 10);
    return num > max ? num : max;
  }, 0);
  return `${prefix}${String(maxNum + 1).padStart(3, '0')}`;
}
```

- Scans the relevant array in journal.json for the max existing ID
- Pros:
  - Uses the decided journal.json structure (DP2-A) -- no directory scanning
  - Faster than directory scan (journal.json is already loaded for most operations)
  - No additional state to maintain (no counter)
  - Handles gaps correctly
- Cons:
  - Depends on journal.json being correct and complete (if an entity exists on disk but not in journal.json, could generate a duplicate)
  - Doctor validation (DP6-A) catches journal/file drift -- but ID collision could happen before doctor runs
  - Slightly couples ID generation to journal.json structure

**Decision: [TBD]**

---

## Pending PROJECT.md Decisions Addressed

| Pending Decision | Addressed In |
|---|---|
| Closely adapt GSD patterns (as applied to CLI structure) | All decision points include GSD Comparison sections analyzing what to adapt vs. change |

The remaining pending decisions ("JSON as source of truth" was resolved in plan 01, "Domain-agnostic agents + toolkit plugins" is out of scope for this document and will be addressed in DSGN-02 Agent Architecture).

---

## GSD Source Files Referenced

| File | Referenced In | Purpose |
|---|---|---|
| `~/.claude/get-shit-done/bin/gsd-tools.cjs` (lines 143-592) | Decision Point 1 | Main CLI router: hybrid flat + group-based dispatch pattern, switch statement routing |
| `~/.claude/get-shit-done/bin/lib/core.cjs` (lines 35-56) | Decision Points 3, 4 | `output()` with JSON default + `--raw` flag + large payload temp file; `error()` with stderr + exit(1) |
| `~/.claude/get-shit-done/bin/lib/core.cjs` (lines 68-130) | Decision Point 2 | `loadConfig()` with defaults, migration, and field resolution |
| `~/.claude/get-shit-done/bin/lib/state.cjs` (lines 679-682) | Decision Point 3 | `writeStateMd()` using direct `fs.writeFileSync` (no atomic write) |
| `~/.claude/get-shit-done/bin/lib/state.cjs` (lines 210-237) | Decision Point 5 | `cmdStateAdvancePlan()` showing error handling pattern (output error JSON, don't exit) |
| `~/.claude/get-shit-done/bin/lib/phase.cjs` (lines 1-902) | Decision Point 2 | Phase lifecycle module -- heaviest GSD module, demonstrates module size in practice |
| `~/.claude/get-shit-done/bin/lib/milestone.cjs` (lines 11-77) | Decision Point 2 | `cmdRequirementsMarkComplete` showing focused module scope |

Note: GSD does not implement `atomicWriteJSON` -- it writes markdown files directly via `fs.writeFileSync`. The atomic write pattern proposed in `sciaiplan.md` is new infrastructure motivated by the JSON source of truth decision (DP1-A).
