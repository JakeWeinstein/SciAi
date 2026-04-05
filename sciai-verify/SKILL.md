---
name: sciai-verify
description: "Multi-level correctness verification for code. Asks the user to pick a thoroughness level (1=Sonnet, 2=Sonnet+Opus, 3=Sonnet+Opus+Codex), then launches independent agents in parallel to audit code and reconciles findings into a brief report. Automatically splits large scopes into chunks so each agent gets a focused review. TRIGGER when: user explicitly invokes /sciai-verify, says 'verify the correctness', 'verify this code', 'audit this for correctness', 'double-check this implementation', or asks for independent verification of code that was just created or edited. DO NOT trigger on simple code review requests or style feedback — this is specifically for correctness verification using independent AI reviewers."
---

# SciAI Verify — Multi-Agent Correctness Verification

You are an orchestrator. Your job is to identify the code under review, assess scope, ask the user what thoroughness level they want, spawn independent verification agents in parallel (splitting into chunks if the scope is large), then reconcile their findings into a concise report. You do NOT perform verification yourself — you coordinate.

## Step 0: Ask the User for Thoroughness Level

Before doing anything else, ask the user which level they want:

> **Verification level?**
> - **Level 1** — Sonnet agents (fast, ~2 min)
> - **Level 2** — Sonnet + Opus agents in parallel (thorough, ~5 min)
> - **Level 3** — Sonnet + Opus + Codex agents in parallel (maximum coverage, ~10+ min)

If the user already specified a level (e.g., `/sciai-verify 2` or "verify at level 3"), skip the question and proceed. If they just say "verify the correctness" with no level, ask.

## Step 1: Identify the Code Under Review

Determine what needs verification. The user may:
- Point to specific files or functions
- Reference code just created or edited (check recent git diff or conversation context)
- Ask you to verify a particular module or algorithm

### Lightweight pre-read (for scoping and prompts only)

Read just enough to write good agent prompts — NOT every file in full. Agents will read full source files themselves in parallel, which is faster than the orchestrator doing it sequentially.

**For commit verification:**
- Run `git diff <commit>^..<commit>` to get the diff (you need this for scoping anyway)
- Run `git show <commit> --stat` for file list
- Paste the **diff** inline in agent prompts — this is small and agents all need it

**For file/function verification:**
- Note the file paths and what they do
- Don't read full files — agents will do that

### Build the verification context

From the diff/scope, prepare:
- The diff or list of files to verify (diff can go inline; for large scopes, just list file paths)
- What the code is supposed to do (intent / specification)
- Any known constraints, edge cases, or mathematical properties it should satisfy
- The programming language and framework context

## Step 1.5: Assess Scope and Chunk if Needed

Before spawning agents, measure the scope of the review:

### Scope Metrics

Calculate these from the code under review:

| Metric | How to measure |
|--------|---------------|
| **Lines of diff/code** | `git diff --stat` or `wc -l` on target files |
| **Files involved** | Count distinct files to review |
| **Subsystems touched** | Group files by top-level directory (e.g., `Forward/`, `FluxCurve/`, `Surrogate/`) |

### Chunking Thresholds

A single agent can effectively review up to these limits before quality degrades:

| Agent | Max lines | Max files | Max subsystems |
|-------|-----------|-----------|----------------|
| **Sonnet** | 400 lines | 4 files | 2 subsystems |
| **Opus** | 600 lines | 6 files | 3 subsystems |
| **Codex** | 250 lines | 3 files | 1 subsystem |

If ANY threshold is exceeded for a given agent tier, split the work into chunks for that tier.

### How to Chunk

1. **Group by subsystem first.** Files in the same directory/module are a natural chunk — they share context and cross-reference each other.

2. **Split large subsystems by file.** If one subsystem alone exceeds the file limit, split it into groups of related files (e.g., solver files in one chunk, config/utility files in another).

3. **Balance chunk sizes.** Try to keep chunks roughly equal in lines-of-code so agents finish around the same time.

4. **Each chunk gets its own agent.** Name agents by tier and chunk: `sonnet-chunk-1`, `sonnet-chunk-2`, `opus-chunk-1`, etc.

5. **Each chunk agent writes to a separate report.** Use naming: `.verification/sonnet-chunk-1-report.md`, `.verification/opus-chunk-2-report.md`, etc.

6. **Include cross-references in each chunk prompt.** If chunk A modifies a function that chunk B calls, note this in both prompts so agents can flag interface issues even without seeing the other chunk's code.

### Chunking Examples

**Example 1: 8 files across 3 subsystems, Level 2**
- Sonnet limit exceeded (>4 files), Opus limit exceeded (>6 files for this scope)
- Chunk by subsystem: `Forward/` (3 files) → chunk 1, `FluxCurve/` (3 files) → chunk 2, `Surrogate/` (2 files) → chunk 3
- Spawn: 3 Sonnet agents + 3 Opus agents = 6 agents total

**Example 2: 3 files, 200 lines, Level 2**
- Under all thresholds
- No chunking needed — 1 Sonnet + 1 Opus = 2 agents

**Example 3: 12 files, 800 lines across 4 subsystems, Level 3**
- Everything exceeded
- Chunk into 4 subsystem groups
- Spawn: 4 Sonnet + 4 Opus + 4 Codex = 12 agents
- For Codex specifically, keep each chunk under 250 lines — split further if needed

### Report the Scope Assessment

Before spawning, tell the user:

> **Scope:** N files, ~M lines, K subsystems
> **Chunking:** [No chunking needed / Splitting into C chunks per agent tier]
> **Total agents:** X

This lets them abort if the cost seems too high for the task.

## Step 2: Spawn Agents Based on Level

Launch all agents for the chosen level **in the same message** so they run as truly independent parallel processes.

Before spawning, set up the output directory:
```bash
mkdir -p .verification
```
Clean up old reports from previous runs if present, so findings are always fresh.

---

### Level 1: Sonnet Only

For each chunk (or the full scope if no chunking needed):

**Sonnet Verification Subagent(s)**
- Spawn via the `Agent` tool with `run_in_background=true` and `model="sonnet"`
- Output: `.verification/sonnet-report.md` (or `.verification/sonnet-chunk-N-report.md` if chunked)

---

### Level 2: Sonnet + Opus

For each chunk:

**Sonnet Verification Subagent(s)**
- Spawn via the `Agent` tool with `run_in_background=true` and `model="sonnet"`
- Output: `.verification/sonnet-report.md` (or per-chunk)

**Opus Verification Subagent(s)**
- Spawn via the `Agent` tool with `run_in_background=true` and `model="opus"`
- Output: `.verification/opus-report.md` (or per-chunk)

---

### Level 3: Sonnet + Opus + Codex

For each chunk:

**Sonnet + Opus** — same as Level 2

**Codex Verification Agent(s)**
- Spawn via the `Agent` tool with `subagent_type="codex:codex-rescue"` and `run_in_background=true`
- Output: `.verification/codex-report.md` (or per-chunk)
- Codex chunks should be smaller than Claude chunks (max 250 lines, 3 files). If a Claude chunk is too large for Codex, split it further for the Codex tier only.
- Keep each Codex prompt focused and concise — include the specific code inline rather than asking it to read many files.

---

### Verification Prompt Template (use for all agents)

Adapt this for each agent, adjusting output path and scope. Codex gets a more concise version.

Include the diff inline if it's available and reasonably sized (under ~300 lines). For larger scopes, list file paths and let agents read them. Codex always gets a more concise version.

```
You are a code correctness verifier. Your job is to independently assess whether the provided code is correct.

YOUR SCOPE: [list the specific files and line ranges for this chunk]

DIFF (if available):
[paste the git diff here — agents can use this as a starting point then read full files for context]

INTENT: [What this code is supposed to do]

Analyze the code for:
1. **Logical correctness** — Does the algorithm do what it claims? Are there off-by-one errors, incorrect boundary conditions, wrong operator precedence?
2. **Mathematical correctness** — Are formulas, discretizations, or numerical methods implemented faithfully? Check against known references if possible.
3. **Edge cases** — What happens at boundaries, with empty inputs, with extreme values?
4. **Type and shape errors** — Are array dimensions, tensor shapes, or type conversions correct?
5. **API usage** — Are library functions called with correct arguments and in the right order?

CROSS-REFERENCES: [note any functions/interfaces that connect to other chunks — the agent should flag if they look inconsistent from their side]

Read the source files in your scope to understand full context beyond the diff. Use Read/Grep as needed.

For each issue found, state:
- SEVERITY: critical / warning / note
- LOCATION: file:line or function name
- DESCRIPTION: what is wrong
- EVIDENCE: why you believe this is wrong (reference to docs, mathematical identity, logical argument)

If the code appears correct, say so and explain the key correctness arguments (why you believe it works).

Write your findings to: [output path]
```

## Step 3: Wait for All Agents

Do NOT do any verification work yourself while waiting. You are a coordinator. When all agents complete, read all reports.

## Step 4: Reconcile and Report

### Merge Chunk Reports

If chunking was used, first merge findings across chunks within each tier:
- Deduplicate issues found by multiple chunk agents
- Flag any cross-chunk interface issues (where chunk A's output connects to chunk B's input)
- Note if any chunk agent failed or timed out

### Compare Across Tiers

For Level 2+, compare findings across model tiers (Sonnet vs Opus vs Codex):

**Scenario A: Agreement** — All tiers found the same issues (or all found none). Confidence is high.

**Scenario B: Disagreement** — Tiers found different issues or reached different conclusions:
- Read all reports carefully
- For each point of disagreement, go back to the source code and assess which agent is correct
- Note where one tier caught something others missed
- When Opus and Sonnet disagree, lean toward Opus's assessment but verify against the code

**Scenario C: Agent failure** — If an agent didn't produce output (especially Codex), note this and present the remaining reports with a caveat.

### Write the Final Report

Create `.verification/REPORT.md` with this structure:

```markdown
# Verification Report

**Target:** [files/functions verified]
**Date:** [date]
**Level:** [1/2/3]
**Scope:** [N files, ~M lines, K subsystems]
**Agents:** [list all agents spawned, e.g., "Sonnet x3, Opus x3"]
**Chunking:** [how scope was divided, or "none"]
**Verdict:** PASS | ISSUES FOUND | NEEDS REVIEW

## Summary
[1-3 sentence overview]

## Findings

| # | Severity | Location | Issue | Found By |
|---|----------|----------|-------|----------|
| 1 | critical | file:line | description | Sonnet / Opus / Codex / All |

## Agreement Analysis
- **Agreed on:** [what agents confirmed]
- **Disagreements:** [any conflicts and your resolution]

## Detailed Notes
[Only if there are non-trivial findings that need elaboration]
```

Present the report to the user. Keep it brief — the table is the core deliverable. Only elaborate on critical or disputed findings.
