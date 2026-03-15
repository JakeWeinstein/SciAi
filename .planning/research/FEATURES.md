# Feature Landscape

**Domain:** Hypothesis-driven scientific research workflow framework (Claude Code extension)
**Researched:** 2026-03-14

## Table Stakes

Features users expect from a scientific research workflow framework built on Claude Code. Missing any of these and the framework feels broken or incomplete compared to what researchers already have with ad-hoc approaches.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| **Experiment lifecycle state machine** | Core value prop -- without create/plan/run/analyze/interpret/close, there is no framework, just chat. Researchers need structured progression through stages. MLflow, Weights & Biases, and every experiment tracker has lifecycle management. | High | Status transitions (created -> designed -> running -> analyzed -> interpreting -> complete/failed) with valid transition enforcement. 7 states, defined transition table. Adapted from GSD milestone lifecycle but with more granular states for analysis vs. interpretation. |
| **Session continuity (pause/resume)** | Researchers work across days/weeks. Without state that survives `/clear` and session boundaries, Claude forgets everything and the "persistent partner" promise is hollow. This is what separates a framework from raw Claude Code. | Medium | state.json captures active experiment, focus, open threads, session context. Resume reads it back + runs lightweight doctor check. Direct adaptation of GSD's STATE.md pattern via JSON. |
| **Experiment records with structured metadata** | Every experiment needs an auditable record: what was tried, what parameters, what results, what conclusion. Without this, research is not reproducible. ELNs (LabArchives, Benchling, eLabFTW) all center on structured experiment records. | Medium | YAML frontmatter + markdown body. Cross-references to hypotheses, findings. Per-experiment directory with PLAN.md, results paths. Templates ensure consistency. |
| **CLI tool for state management (sci-tools.cjs)** | All state mutations must be atomic and programmatically reliable. Direct file editing by agents is fragile -- GSD proved this pattern works with gsd-tools.cjs. The CLI is the backbone that every agent and workflow depends on. | High | Mirrors gsd-tools.cjs architecture. Atomic JSON writes (write-to-temp-then-rename). Command groups: journal, state, experiment, config, toolkit, doctor, research, render, quick. |
| **Journal system (Q/H/E/F entities)** | The scientific method has a natural entity structure. Researchers need to track what questions they asked (Q), what they hypothesized (H), what they tested (E), and what they found (F). This is the lab notebook, digitized and cross-referenced. | Medium | journal.json as source of truth with four entity arrays. On-demand JOURNAL.md rendering for human readability. Cross-references between entity types. |
| **Research agent (on-demand)** | Researchers constantly need to look things up -- methods, prior work, API details, numerical techniques. Having to leave the framework to research breaks flow. Google's AI co-scientist and FutureHouse's PaperQA demonstrate this as expected capability. | Medium | Explicitly user-triggered (never auto-invoked). Scoped write access to project-research/ only. Searches codebase, toolkit files, web. Findings appended to RESEARCH_LOG.md with tags. |
| **Analysis separate from interpretation** | In scientific computing, analysis (compute statistics, generate plots, run convergence checks) and interpretation (evaluate hypothesis against evidence) are fundamentally different cognitive steps. Conflating them means analysis bugs force re-interpretation, and vice versa. | Low | Two separate workflows (analyze-results.md, interpret-results.md) and status transitions (running -> analyzed -> interpreting -> complete). Analysis can fail/re-run without affecting interpretation. |
| **Failure recovery with FAILURE.md** | Experiments fail -- simulations diverge, solvers error out, dependencies break. Without structured failure records (what task failed, partial results status, suggested recovery), the researcher reconstructs from scratch. Provenance tracking research emphasizes failure documentation. | Medium | FAILURE.md captures error context, partial result inventory (complete/partial/not_started per file), recovery paths. Partial results preserved in .failed-run-{timestamp}/ on re-run. Previous FAILURE.md versioned to history/. |
| **Results data separation** | Framework state (.research/) must be separate from experimental results (user's repo). Mixing them creates confusion about what is framework metadata vs. research output. ELNs separate notebook entries from raw data; SciAi should too. | Low | .research/ for framework state only. config.results_path/{E_ID}-slug/ for Claude's summary artifacts (plots, CSVs, metrics). Raw data paths referenced but not managed. |
| **Project initialization with domain research** | First session must bootstrap domain understanding. Without this, Claude starts every project cold with no context about the researcher's field, codebase, or methods. GSD's parallel project-researcher pattern is proven. | Medium | /sci:init spawns parallel project-researcher agents per user-specified topic (e.g., "finite elements", "electrochemistry"), synthesizes into SUMMARY.md. Plus optional codebase mapping. |
| **Idempotent installation** | Framework must install cleanly, upgrade safely, and never corrupt user's CLAUDE.md or existing research state. GSD's install.sh with SHA256 manifest tracking sets the standard. | Medium | install.sh copies agents, skills, workflows, templates, references, bin to .claude/ directories. Creates .research/ with subdirectories. SHA256 file manifest for upgrade safety. Never touches CLAUDE.md. |
| **Status overview** | Researchers need a dashboard view: what experiments are active, their status, open questions, active hypotheses. Every project management and experiment tracking tool has this. | Low | /sci:status calls journal status + experiment list. Lightweight doctor check appended (issue count if any found). |
| **Writeup generation** | Computational researchers need publication-ready outputs: figures, tables, paper sections. Without this, results sit as raw data and the last mile to publication is manual. OpenAI's Prism targets this same need. | Medium | Sub-modes: figure (matplotlib/publication-ready), table (LaTeX), section (paper draft). Includes reproducibility info (which experiment, what parameters). Saves to project writeups directory. |
| **On-demand markdown rendering** | Humans and git need readable state files, but auto-generating them on every mutation wastes tokens, creates merge conflicts, and adds latency. Render-on-demand is the right tradeoff. | Low | sci-tools.cjs render journal/state/all. JOURNAL.md and STATE.md generated from JSON on command. Never auto-generated. |
| **Atomic state writes** | Framework state must not corrupt on crash or concurrent agent writes. JSON files + temp-then-rename is the proven pattern from GSD. | Low | atomicWriteJSON in core.cjs. Write to temp file with PID in name, then fs.renameSync (atomic on POSIX). Used by all lib modules. |

## Differentiators

Features that set SciAi apart from ad-hoc Claude usage, generic workflow tools (Nextflow, Galaxy, AiiDA), existing ELN platforms, and ML experiment trackers (MLflow, W&B). Not expected, but provide significant value.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| **Hypothesis-driven workflow structure** | Unlike GSD (requirements -> phases -> tasks), MLflow (log metrics), or ELNs (freeform notes), SciAi structures work around the scientific method: question -> hypothesis -> experiment -> finding. This is the core differentiator -- it maps to how scientists actually think. No existing Claude Code framework does this. MIT's SciAgents and Google's AI co-scientist hint at this direction, but SciAi embeds it as the structural foundation. | High | Requires the full entity model (Q/H/E/F), cross-references, hypothesis status tracking (untested/testing/supported/refuted/inconclusive), confidence levels on findings, and falsification criteria on hypotheses. |
| **Discussion phase with CONTEXT.md** | Before planning an experiment, a structured discussion captures gray areas, locks decisions, and separates "Claude's discretion" from "user's requirements." Prevents the planner from making wrong assumptions about experimental design. No other research tool does pre-planning structured discussion. Adapted from GSD's proven discuss-phase pattern. | Medium | Gray area identification, AskUserQuestion-based discussion (multiSelect for area picking, 4 questions per area), CONTEXT.md with decisions/discretion/deferred sections. Planner treats locked decisions as non-negotiable. Scope creep handled: "That sounds like a separate experiment." |
| **Multiple concurrent experiments** | Real research involves running several experiments in parallel, not completing one before starting another. Being able to create E001-E005 simultaneously and switch focus matches how researchers actually work. MLflow supports this; most ELNs do not structure it well. | Medium | state.json tracks active_experiment but all experiments exist independently. /sci:switch changes focus. /sci:status shows all. /sci:compare does side-by-side analysis. |
| **Cross-experiment operations (borrow/compare)** | Researchers constantly reference results across experiments. /sci:borrow creates documented cross-references with provenance (not symlinks -- cross-platform safe). /sci:compare does side-by-side parameter/metric analysis. This maintains reproducibility while enabling the interconnected nature of real research. | Medium | BORROWED.md documents source experiment, specific results referenced, justification. Path references (not symlinks). Compare workflow loads multiple experiment records and analysis artifacts, generates tabular output. |
| **Experiment dependencies with cycle detection** | Some experiments logically depend on others (E003 uses E001's baseline). Declaring dependencies and blocking execution until prerequisites complete prevents wasted compute runs. Full dependency graph validation rejects circular dependencies at creation time, update time, and via doctor safety net. | Medium | depends_on list in experiment frontmatter. Creation-time and update-time validation walks full dependency chain. Doctor also validates (catches manual file edits). Run-time blocks with options: Wait / Run anyway (override) / Remove dependency. |
| **Experiment record versioning** | When replanning or re-running after analysis, previous records are preserved in history/. This audit trail is critical for understanding how experimental design evolved -- a key gap in most experiment trackers. No version is ever silently overwritten. | Medium | history/ subdirectory with E{NNN}-v{N}.md, PLAN-v{N}.md, FAILURE-v{N}.md. version_counter in frontmatter (integer, incremented atomically -- no directory scanning). Retry with same plan does NOT version (important distinction). |
| **Toolkit plugin system** | Domain knowledge should not be hardcoded in agents. A PDE researcher and a genomics researcher need different vocabulary, methods, and diagnostics. Toolkits provide extensibility without modifying the framework. No other Claude Code extension has a domain plugin system. | Medium | MANIFEST.json discovery. Required files: TOOLKIT.md (index), vocabulary.md, methods.md. Optional: diagnostics.md, templates/. Agents discover via sci-tools.cjs toolkit list -- no implicit scanning. Install/validate/load commands. |
| **Domain-agnostic agents** | All 8 agents (researcher, executor, planner, debugger, plan-checker, codebase-mapper, project-researcher, research-synthesizer) work for any scientific domain. Domain specificity enters through toolkits, project CLAUDE.md, and accumulated research -- not agent definitions. Framework works for PDE solvers, bioinformatics, materials science, or any computational field without modification. | High | Requires careful agent design: generic investigation techniques (parameter variation, input simplification, comparison to known solution), no domain-specific examples in agent markdown, toolkit discovery protocol in each agent. |
| **Research accumulation log** | Every /sci:research call appends to RESEARCH_LOG.md with tags. Over time, the project builds an organic knowledge base that grows with the research. Tag-based search lets researchers find prior research without re-doing web searches. This is a living document, not a one-time dump. | Low | Append-only log with timestamps and free-form tags. sci-tools.cjs research search --tag {tag} for filtering. Agent suggests tags based on existing ones for consistency. sci-tools.cjs research list shows all entries (most recent first). |
| **Quick task system** | Not everything fits the experiment lifecycle. Quick bug fixes, utility refactors, plotting tweaks -- these need tracking without full experiment ceremony. Adapted from GSD's proven quick task pattern with composable flags. | Medium | Separate tracking (quick_tasks in state.json). Auto-archival when array exceeds 15 entries (to quick-tasks-archive.json). Composable flags: --discuss (lightweight discussion), --full (plan-checking + verification). |
| **Doctor validation** | Framework state can drift: orphaned references, stale paths, journal/file inconsistencies, circular dependencies introduced by manual edits. Automated validation catches these before they cause downstream failures. Stale path recovery uses glob to find relocated files. | Medium | Checks: orphaned references, stale results_path, journal/file drift, status inconsistency, broken cross-references, circular dependencies. Auto-fix for safe issues, prompt for ambiguous ones. --quick mode for resume/status integration. |
| **Plan-checker with rejection recovery** | Before execution, plans are reviewed for hypothesis coverage, parameter completeness, baseline inclusion, success criteria clarity, reproducibility, and CONTEXT.md compliance. If the checker rejects after max 2 revisions, the workflow falls back to discussion mode -- never proceeds with a flawed plan. This prevents expensive failed runs. | Medium | sci-plan-checker agent with domain-agnostic verification dimensions. Max 2 revision iterations. On exhaustion: enter discussion -> ask user what's wrong -> update CONTEXT.md -> re-plan with new constraints. |
| **Scientific-method debugging** | When experiments fail, debugging should follow the scientific method: form hypotheses about the cause, make quantitative predictions ("if X is the cause, changing Y should produce Z"), test them systematically. This is more rigorous than generic debugging. | Medium | sci-debugger agent uses generic techniques (parameter variation, input simplification, comparison to known solution, differential debugging). Reads toolkit diagnostics.md for domain-specific approaches. Debug files at .research/debug/. |
| **Dry-run mode** | /sci:run --dry-run validates paths, dependencies, plan completeness, and parameters without executing. Catches configuration errors before committing expensive compute resources (simulations can run for hours/days). | Low | Validation-only pass in run-experiment.md workflow. Checks: results_path exists, dependencies complete, plan has all required sections, parameters specified. Returns pass/fail report. |

## Anti-Features

Features to explicitly NOT build. These are traps that seem useful but would undermine the framework's core design, create maintenance burden, or expand scope beyond what a v0.1.0 framework should attempt.

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| **Auto-invocation of researcher agent** | Triggering research on keyword detection in casual conversation would be disruptive, expensive (subagent spawns), and unpredictable. GSD explicitly rejected auto-triggering patterns. The agentic AI literature shows that autonomous triggering without user intent creates trust issues. | User explicitly invokes /sci:research or says "research this." No keyword matching on conversation. No CLAUDE.md integration for auto-detection. |
| **Auto-generated JOURNAL.md/STATE.md** | Auto-regenerating markdown views on every state change wastes tokens, creates merge conflicts, and adds latency to every operation. GSD learned this the hard way -- auto-regen was removed in favor of on-demand. | Render on demand via sci-tools.cjs render. JSON is the source of truth. Markdown views are for humans browsing git or sharing with collaborators. |
| **Web UI or dashboard** | Building a web frontend would 10x the scope, require a server, and distract from the core CLI workflow. The value is in Claude Code integration, not a separate app. ELNs like Benchling and LabArchives already own the web UI space. | CLI-only. /sci:status provides the dashboard view. sci-tools.cjs render generates browsable markdown for git/sharing. |
| **Domain-specific agent definitions** | Hardcoding PDE solver knowledge, chemistry knowledge, or any domain-specific content into agents creates maintenance burden and limits the framework to one domain. Every new domain would need agent variants. | Domain-agnostic agents + toolkit plugin system. Domain knowledge enters via toolkits (TOOLKIT.md, vocabulary.md, methods.md, diagnostics.md), project CLAUDE.md, and accumulated research files. |
| **Automatic experiment execution on plan approval** | Running experiments immediately after planning skips the crucial /clear step (executor needs fresh context with minimal prior conversation) and removes the user's ability to review and modify the plan before committing compute time. | Explicit /clear then /sci:run E{NNN} after plan approval. User stays in control of when compute resources are used. |
| **Raw data management** | SciAi should NOT manage raw experimental data (simulation outputs, measurement files, large datasets). This is a workflow framework, not a data management system. Trying to be both creates scope creep and competes with established tools (DVC, git-lfs, S3, institutional data stores). Scientific datasets are often GB+ and binary. | Store path references in experiment records. User manages their own data. SciAi only manages summary artifacts (analysis CSVs, plots, metrics) in results_path. Recommend DVC or git-lfs if user needs data versioning. |
| **Git-based data versioning** | Tempting to version experimental data in git, but scientific datasets are often large (GB+) and binary. This would bloat the repo, slow every git operation, and create merge nightmares. | Reference paths to data in experiment records. Framework stays agnostic to data storage backend. |
| **Real-time collaboration** | Multi-user simultaneous editing of experiment records is an entirely different problem (OT/CRDT, server, auth, conflict resolution). SciAi is a single-researcher-with-AI-partner tool. | Single-user CLI workflow. Collaboration happens through git (commit, push, share). On-demand markdown renders are shareable artifacts. |
| **Automated hypothesis generation** | AI-generated hypotheses without researcher input undermines scientific rigor. The researcher should formulate hypotheses; Claude helps refine, test, and evaluate them. Google's AI co-scientist generates hypotheses, but in a fully autonomous context -- SciAi is a partner tool. | /sci:hypothesize captures the researcher's hypothesis. Claude helps with falsification criteria, experimental design, and evaluation -- not hypothesis invention. |
| **Resume mid-experiment on failure** | Attempting to resume from the exact task where an experiment failed creates complex state management (which tasks completed? what side effects? what partial state?). Clean re-runs are simpler, more reliable, and more reproducible. | On failure: FAILURE.md documents what happened. On re-run: move partial results to .failed-run-{timestamp}/, start fresh. User can pass --keep-partial to preserve partial results. |
| **Plugin marketplace / registry** | Building toolkit discovery, rating, and distribution infrastructure is massive scope creep for a v0.1.0 framework. Zero users means zero toolkit authors. | Toolkits are local directories with known structure. Install via sci-tools.cjs toolkit install --source {path}. Document format in toolkits/README.md. Build marketplace only if/when toolkit ecosystem develops. |
| **Symlinks for cross-experiment references** | Not cross-platform safe (Windows). Fragile when files move. | Path reference strings in BORROWED.md with documented source, specific results, and justification. |
| **Interactive CLI prompts (readline)** | Callers are Claude Code agents reading stdout, not humans typing at a terminal. Interactive prompts would hang agents. | AskUserQuestion in workflows for user interaction. CLI tool outputs JSON to stdout for agent consumption. |
| **package.json / npm init** | Adds unnecessary tooling ceremony. Zero-dependency .cjs files execute directly with Node.js. npm adds a build step, lockfile maintenance, and dependency management overhead for no benefit. | Direct .cjs file execution: `node sci-tools.cjs <command>`. Zero external dependencies. |
| **Database for state** | SQLite, Postgres, etc. are overkill for experiment tracking at this scale (dozens of experiments, not millions of rows). Adds binary dependency, setup complexity, and migration burden. | JSON files with atomic writes. Simple, portable, human-readable, git-friendly. |

## Feature Dependencies

```
CLI Tool (sci-tools.cjs) --> Everything else (all features depend on the CLI)
  |
  +-> core.cjs (atomicWriteJSON, nextId, slugify, loadConfig, output)
  |     |
  |     +-> state.cjs --> Session Continuity (pause/resume)
  |     |              --> Quick Task System
  |     |
  |     +-> journal.cjs --> Journal System (Q/H/E/F entities)
  |     |
  |     +-> config.cjs --> Configuration Management
  |     |
  |     +-> experiment.cjs --> Experiment Lifecycle
  |     |     |                  |
  |     |     |                  +-> Analysis Workflow (needs results from run)
  |     |     |                  +-> Interpretation Workflow (needs analysis)
  |     |     |                  +-> Failure Recovery (needs run to fail)
  |     |     |                  +-> Experiment Dependencies (needs multiple experiments)
  |     |     |                  +-> Experiment Versioning (needs replan/re-run)
  |     |     |                  +-> Cross-Experiment Ops (needs multiple completed experiments)
  |     |     |
  |     |     +-> Discussion Phase (CONTEXT.md) --> Plan-Checker --> Experiment Planning
  |     |
  |     +-> render.cjs --> On-demand Markdown Views (depends on journal + state)
  |     |
  |     +-> doctor.cjs --> Validation (depends on all entity types existing)
  |     |
  |     +-> research.cjs --> Research Accumulation Log
  |     |
  |     +-> quick.cjs --> Quick Task System (depends on state)
  |
  +-> Agents (all depend on CLI tool being functional)
  |     +-> sci-researcher --> Research Agent
  |     +-> sci-planner --> Experiment Planning
  |     +-> sci-executor --> Experiment Execution
  |     +-> sci-plan-checker --> Plan Review
  |     +-> sci-debugger --> Scientific Debugging
  |     +-> sci-codebase-mapper --> Codebase Mapping
  |     +-> sci-project-researcher --> Init Research
  |     +-> sci-research-synthesizer --> Research Synthesis
  |
  +-> Toolkit System (MANIFEST.json) --> Domain-Agnostic Agents
  |
  +-> Writeup Generation (depends on completed experiments with analysis)
  |
  +-> Installation Script (packages and deploys everything)
```

**Critical path:** core.cjs -> state/journal/experiment libs -> Experiment Lifecycle (create/plan/run) -> Analysis/Interpretation -> Writeup

**Can be built in parallel with lifecycle:** Discussion Phase, Research Agent, Quick Tasks, Toolkit System, Codebase Mapping

**Must come after lifecycle works end-to-end:** Doctor Validation, Cross-Experiment Ops, Experiment Dependencies, Writeup Generation

## MVP Recommendation

Prioritize these for first usable version (aligns with sciaiplan.md Phase 1 + Phase 2):

1. **CLI Tool with core state management** (table stakes) -- foundation for everything; nothing works without sci-tools.cjs
2. **Journal system with Q/H/E/F entity model** (table stakes) -- the scientific method structure that defines SciAi
3. **Session continuity (pause/resume/status)** (table stakes) -- the persistent partner promise
4. **Research agent** (table stakes) -- domain knowledge bootstrapping at init and on-demand lookups
5. **Experiment lifecycle through execution** (table stakes) -- create/discuss/plan/run must work end-to-end
6. **Discussion phase with CONTEXT.md** (differentiator) -- prevents expensive planning failures, high ROI relative to complexity
7. **Failure recovery with FAILURE.md** (table stakes) -- experiments will fail, recovery must be structured

Defer to post-MVP:
- **Writeup generation:** Valuable but not blocking the core research loop. Researchers can generate outputs manually until this ships. Build after analysis/interpretation works.
- **Toolkit plugin system:** Framework works without it (agents are domain-agnostic by default, reading project CLAUDE.md). Build after the lifecycle is validated end-to-end with at least one real research project.
- **Doctor validation:** Nice safety net but not critical for first use. Manual consistency checks work initially. Build when state drift becomes a real problem.
- **Experiment dependencies:** Most first-time users run experiments sequentially anyway. Add when concurrent experiments are validated to work properly.
- **Cross-experiment ops (borrow/compare):** Valuable but requires multiple completed experiments to be useful. Natural second iteration feature after the single-experiment lifecycle is solid.
- **Codebase mapper:** Useful context but not essential for experiment lifecycle. Can be added alongside toolkit system.
- **Quick task system:** Convenience feature. Researchers can do ad-hoc work without framework tracking initially.

## GSD Patterns to Adapt

These GSD features have proven their value and should be closely adapted (not reinvented) for SciAi:

| GSD Feature | SciAi Adaptation | Adaptation Notes |
|-------------|-----------------|------------------|
| gsd-tools.cjs (CLI state management) | sci-tools.cjs | Same atomic write pattern, same ID generation approach. Add experiment-specific command groups (experiment, toolkit, research). |
| STATE.md + session tracking | state.json + on-demand STATE.md | JSON source of truth instead of markdown (more robust, no table parsing). Same session continuity concept (pause captures context, resume restores it). |
| Milestone lifecycle (phases) | Experiment lifecycle (states) | GSD milestone phases -> SciAi experiment status states. More granular: running -> analyzed -> interpreting instead of GSD's single "executing" phase. |
| discuss-phase.md + CONTEXT.md | discuss-intent.md + CONTEXT.md | Nearly identical pattern. Gray area identification, AskUserQuestion flow, locked decisions/discretion/deferred sections. Scientific framing ("What would disprove this?") instead of product framing ("What should it look like?"). |
| Plan-checker agent | sci-plan-checker | Same max-2-revisions pattern. Verification dimensions adapted for scientific rigor (hypothesis coverage, reproducibility, baselines, quantitative success criteria). Same rejection-to-discussion fallback. |
| Planner + Executor agents | sci-planner + sci-executor | Same spawn pattern with context clearing. Executor deviation rules adapted: auto-fix numerical bugs (NaN, Inf), ask about algorithm/formulation changes (anything that changes scientific meaning). |
| Quick task system | Quick task system | Direct adaptation. Same --discuss and --full composable flags. Same archival pattern (15 entry threshold). |
| Project research (parallel agents + synthesizer) | Init research (parallel agents + synthesizer) | Same parallel spawn pattern with run_in_background. Key difference: user specifies research topics instead of framework determining them (domain-agnostic). |
| Codebase mapping (4 parallel mappers) | Codebase mapping (4 parallel mappers) | Same pattern: code, methods, data, concerns. Output to .research/codebase/ instead of .planning/codebase/. |
| install.sh with file manifest | install.sh with file manifest | Same SHA256 tracking, same "never touch CLAUDE.md" rule. Different target directories (.research/ instead of .planning/). |
| Debugger agent | sci-debugger | Scientific-method debugging approach instead of generic. Debug files at .research/debug/. Generic techniques + toolkit-provided diagnostics. |
| help.md workflow | show-help.md workflow | Same pattern: display command reference. Different commands listed. |

## Sources

- SciAi implementation plan (`sciaiplan.md`) -- directly inspected (HIGH confidence)
- GSD framework patterns (`~/.claude/get-shit-done/`) -- directly inspected (HIGH confidence)
- [Elicit - AI for scientific research](https://elicit.com/)
- [Agentic AI for Scientific Discovery survey](https://arxiv.org/html/2503.08979v1)
- [Google AI Co-Scientist](https://research.google/blog/accelerating-scientific-breakthroughs-with-an-ai-co-scientist/)
- [FutureHouse / PaperQA at MIT](https://news.mit.edu/2025/futurehouse-accelerates-scientific-discovery-with-ai-0630)
- [OpenAI Prism for scientific writing](https://openai.com/index/introducing-prism/)
- [MLflow + DVC for reproducible ML](https://towardsdatascience.com/use-mlflow-and-dvc-for-open-source-reproducible-machine-learning-2ab8c0678a94/)
- [Best ML experiment tracking tools (Neptune.ai)](https://neptune.ai/blog/best-ml-experiment-tracking-tools)
- [Provenance Analytics for Scientific Workflows (ACM)](https://dl.acm.org/doi/10.1145/3184900)
- [Best ELN software features (Research.com)](https://research.com/software/best-eln-software)
- [MIT SciAgents multi-agent framework](https://arxiv.org/html/2503.08979v1)
- [Scientific Workflow Automation Tools (DIP AI)](https://www.dip-ai.com/use-cases/en/the-best-scientific-workflow-automation)
