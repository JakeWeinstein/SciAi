---
phase: quick
plan: 1
type: execute
wave: 1
depends_on: []
files_modified:
  - docs/sciai-workflows.tex
  - docs/sciai-workflows.pdf
autonomous: true
requirements: []
must_haves:
  truths:
    - "Document compiles to PDF without errors"
    - "All 5 design areas are represented with flowcharts"
    - "Experiment state machine transitions are visually mapped"
    - "Agent-workflow-CLI layer architecture is diagrammed"
    - "Entity relationship graph (Q/H/E/F) is visualized"
  artifacts:
    - path: "docs/sciai-workflows.tex"
      provides: "Complete LaTeX source with TikZ flowcharts"
    - path: "docs/sciai-workflows.pdf"
      provides: "Compiled PDF document"
  key_links: []
---

<objective>
Create a LaTeX document with TikZ flowcharts that visually maps all major SciAi project workflows, making the architecture and data flows simple to understand at a glance.

Purpose: Provide a clear visual reference for the entire SciAi framework -- its data model, CLI structure, experiment lifecycle, agent architecture, and workflow orchestration patterns -- all derived from the 5 locked design documents in Phase 1.

Output: `docs/sciai-workflows.tex` and compiled `docs/sciai-workflows.pdf`
</objective>

<execution_context>
@/Users/jakeweinstein/.claude/get-shit-done/workflows/execute-plan.md
@/Users/jakeweinstein/.claude/get-shit-done/templates/summary.md
</execution_context>

<context>
@.planning/phases/01-design-review/design-docs/01-json-schemas.md
@.planning/phases/01-design-review/design-docs/02-cli-structure.md
@.planning/phases/01-design-review/design-docs/03-experiment-state-machine.md
@.planning/phases/01-design-review/design-docs/04-agent-architecture.md
@.planning/phases/01-design-review/design-docs/05-workflow-patterns.md
@.planning/ROADMAP.md
</context>

<tasks>

<task type="auto">
  <name>Task 1: Create LaTeX document with all flowcharts and diagrams</name>
  <files>docs/sciai-workflows.tex</files>
  <action>
Create `docs/` directory if it does not exist, then create `docs/sciai-workflows.tex` -- a complete LaTeX document using TikZ for all diagrams.

**Document structure (sections):**

1. **Title Page** -- "SciAi Framework: Architecture and Workflow Reference" with date and brief abstract

2. **Section 1: Data Model and Entity Relationships** (from 01-json-schemas.md)
   - TikZ diagram: Entity relationship graph showing Q (Question), H (Hypothesis), E (Experiment), F (Finding) as nodes with labeled directed edges showing relationships (Q motivates H, H tested_by E, E produces F, F answers Q)
   - TikZ diagram: Data source architecture showing the dual-source pattern -- journal.json (index) and markdown entity files (detail) with doctor validation connecting them
   - Brief text annotations explaining: JSON source of truth (DP1-A), four parallel arrays (DP2-A), bidirectional ID arrays (DP7-A)

3. **Section 2: CLI Tool Structure** (from 02-cli-structure.md)
   - TikZ diagram: Command routing flowchart showing `sci-tools.cjs` -> group dispatch -> 9 command groups (journal, state, experiment, config, toolkit, doctor, render, research, quick) -> corresponding lib modules
   - TikZ diagram: Atomic write flow -- write data -> temp file -> rename -> target file (with error path)
   - Brief annotations: group-based dispatch (DP1-A), 9 lib modules (DP2-A), atomic temp-then-rename (DP3-A), JSON default + --raw output (DP4-B)

4. **Section 3: Experiment State Machine** (from 03-experiment-state-machine.md)
   - TikZ diagram: **Full state machine** for standard experiments (7 states) -- this is the most important diagram. Show states as rounded rectangles: created -> designed -> running -> analyzed -> interpreting -> complete. Show failed state with recovery paths (failed -> designed for replan, failed -> running for retry). Show the re-run loop (analyzed -> running). Use color coding: green for terminal (complete), red for failed, blue for active states.
   - TikZ diagram: Quick experiment lifecycle (4 states) -- created -> running -> analyzed -> complete. Simpler, shown side-by-side or below the standard lifecycle.
   - TikZ diagram: Versioning trigger map -- show which transitions trigger version_counter increment (replan and re-run) vs which do not (retry uses attempt_counter only)
   - Annotations: reduced transition map (DP1-B), quick experiment type (DP2-C), re-run creates new version (DP3-A), replan with full snapshot (DP4-A), retry with attempt counter (DP5-B)

5. **Section 4: Agent Architecture** (from 04-agent-architecture.md)
   - TikZ diagram: **Layer architecture** -- four horizontal layers: User (top) -> Skills (slash commands) -> Workflows (orchestrators) -> Agents (subagents) -> CLI (sci-tools.cjs) -> Filesystem (.research/). Show the strict downward flow with labeled arrows.
   - TikZ diagram: Agent permission matrix as a styled table -- rows are the 8 agents (sci-researcher, sci-executor, sci-planner, sci-debugger, sci-plan-checker, sci-codebase-mapper, sci-project-researcher, sci-research-synthesizer), columns are tool permissions (Read, Write, Edit, Bash, Grep, Glob, WebSearch, WebFetch), with checkmarks for granted permissions
   - TikZ diagram: Four-channel domain knowledge discovery -- show CLAUDE.md, Toolkits (MANIFEST.json), Research files, and Codebase context all flowing into agents
   - Annotations: strict three-layer separation (DP3-A), GSD-matched permissions (DP4-C), workflow-mediated spawning (DP6-A), four-channel discovery (DP1-C)

6. **Section 5: Workflow Orchestration Patterns** (from 05-workflow-patterns.md)
   - TikZ diagram: **Tier classification** -- two-column layout showing Tier 1 (thin) workflows on the left (show-status, show-help, pause-session, switch-experiment, etc.) and Tier 2 (orchestration) workflows on the right (init-project, design-experiment, run-experiment, analyze-results, etc.)
   - TikZ diagram: **Orchestration workflow template** -- flowchart showing the Tier 2 pattern: Load context -> Pre-checks -> Spawn agent(s) -> Process result -> Update state via CLI -> Present next actions + /clear guidance
   - TikZ diagram: **Full experiment lifecycle flow** -- the end-to-end user journey: /sci:init -> /sci:experiment -> /sci:discuss (optional) -> /sci:plan -> /sci:run -> /sci:analyze -> /sci:interpret -> /sci:close, with branching for failure recovery (replan/retry) and optional paths
   - Annotations: complexity-tiered workflows (DP1-B), clear before heavy agents only (DP2-A), GSD-matched AskUserQuestion patterns (DP3-A), 1:1 with shared utility (DP5-C)

7. **Section 6: System Overview** (synthesis)
   - TikZ diagram: **Full system architecture** -- a single comprehensive diagram tying together: the user at top, slash commands, workflow layer, agent layer, CLI tool, and filesystem (.research/ directory with journal.json, state.json, config.json, entity files, toolkits). Show data flow arrows connecting all layers.

**LaTeX requirements:**
- Use `\documentclass[11pt,a4paper]{article}`
- Packages: `tikz`, `tikz-cd` (if needed), `geometry` (margins), `hyperref`, `xcolor`, `enumitem`, `booktabs` (for tables), `float`
- TikZ libraries: `arrows.meta`, `positioning`, `shapes.geometric`, `fit`, `backgrounds`, `calc`
- Use a consistent color palette throughout: define custom colors for states (e.g., `sciblue`, `scigreen`, `scired`, `scigray`)
- Each diagram should have a `\caption` and `\label` within a `figure` environment
- Use `[H]` float specifier to keep diagrams near their text
- Each section should have a brief introductory paragraph before the diagrams explaining what the reader is looking at
- Font: keep default Computer Modern; use `\small` or `\footnotesize` in diagrams if needed for readability
- Target approximately 15-20 pages total
  </action>
  <verify>
    <automated>cd /Users/jakeweinstein/Desktop/SciAi && test -f docs/sciai-workflows.tex && echo "LaTeX source exists" && grep -c "\\\\begin{tikzpicture}" docs/sciai-workflows.tex</automated>
  </verify>
  <done>LaTeX source file exists with at least 10 TikZ diagrams covering all 5 design areas plus the system overview</done>
</task>

<task type="auto">
  <name>Task 2: Compile LaTeX to PDF and verify output</name>
  <files>docs/sciai-workflows.pdf</files>
  <action>
Compile the LaTeX document to PDF:

1. Check that `pdflatex` is available (it should be on macOS with a TeX distribution). If not available, check for `latexmk` or `xelatex` as alternatives.
2. Run compilation from the `docs/` directory: `cd docs && pdflatex -interaction=nonstopmode sciai-workflows.tex`
3. Run a second pass for cross-references and labels: `pdflatex -interaction=nonstopmode sciai-workflows.tex`
4. Check the log file for errors. If there are TikZ errors, fix them in the .tex source and recompile.
5. Verify the PDF was produced and is non-empty.

If `pdflatex` is not installed, document this clearly and leave the .tex file as the deliverable with a note about compilation requirements.
  </action>
  <verify>
    <automated>cd /Users/jakeweinstein/Desktop/SciAi && test -f docs/sciai-workflows.pdf && echo "PDF exists, size: $(wc -c < docs/sciai-workflows.pdf) bytes" || echo "PDF not generated - check if pdflatex is installed"</automated>
  </verify>
  <done>PDF compiles without errors and contains all sections with rendered TikZ diagrams, OR the .tex file is complete with clear compilation instructions if pdflatex is not available</done>
</task>

</tasks>

<verification>
- LaTeX source contains sections for all 5 design areas plus system overview
- At least 10 TikZ diagrams are present (entity relationships, data architecture, CLI routing, state machine standard, state machine quick, versioning, layer architecture, agent permissions, workflow tiers, experiment lifecycle flow, system overview)
- The experiment state machine diagram accurately reflects the locked transition map from DP1-B (plan 03)
- Agent permissions table matches the locked DP4-C decisions (plan 04)
- Layer architecture shows the strict Skill -> Workflow -> Agent -> CLI flow from DP3-A (plan 04)
- PDF compiles (if pdflatex available)
</verification>

<success_criteria>
A complete LaTeX document exists at `docs/sciai-workflows.tex` with TikZ flowcharts covering all major SciAi workflows. The document makes the project architecture visually clear -- someone reading only this document would understand the data model, CLI structure, experiment lifecycle, agent architecture, and workflow patterns.
</success_criteria>

<output>
After completion, create `.planning/quick/1-create-latex-document-with-flowcharts-ma/1-SUMMARY.md`
</output>
