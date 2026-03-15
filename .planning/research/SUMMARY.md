# Project Research Summary

**Project:** SciAi Framework
**Domain:** Claude Code extension framework for hypothesis-driven scientific research workflows
**Researched:** 2026-03-14
**Confidence:** HIGH

## Executive Summary

SciAi is a Claude Code extension framework that structures scientific computing research around the scientific method: questions, hypotheses, experiments, and findings. The proven approach is to closely mirror the GSD (Get Shit Done) framework's architecture -- zero npm dependencies, a single CLI tool (`sci-tools.cjs`) as the state mutation gateway, markdown agents/workflows/skills orchestrated in a layered triad, and JSON files as the source of truth with on-demand markdown rendering. This is not speculative; GSD has validated every architectural pattern SciAi needs, and SciAi adapts them for a scientific workflow context rather than a software development one.

The key architectural divergence from GSD is state storage: GSD uses markdown (STATE.md) with regex parsing; SciAi uses JSON files with atomic write-to-temp-then-rename. This is a strict improvement -- no table-parsing fragility, programmatically robust, concurrent-agent safe. But it means SciAi cannot blindly port GSD's state code; it must reimplement as pure JSON CRUD. The CLI tool (`sci-tools.cjs`) is the critical foundation: 9 lib modules, estimated 2,500-4,200 lines, enforcing the experiment state machine (7 states), validating dependency graphs, generating sequential IDs, and providing atomic writes. Everything else -- 8 agents, 20 workflows, 19 skills -- depends on this tool.

The primary risks are: (1) context window exhaustion as projects scale beyond 15-20 entities, mitigated by terse CLI outputs and filtered queries instead of raw file reads; (2) state machine bypass by agents that directly edit files, mitigated by explicit constraints in every agent definition and doctor validation; and (3) over-engineering the lifecycle such that researchers bypass it for quick tests, mitigated by allowing informal experiment paths (created -> running shortcut) and a lightweight quick task system. The gap between GSD's linear workflow and SciAi's non-linear scientific research is the deepest design challenge.

## Key Findings

### Recommended Stack

Zero external dependencies, following the GSD pattern exactly. The entire framework runs on Node.js built-ins only (`fs`, `path`, `child_process`, `os`, `crypto`). No `package.json`, no `node_modules/`, no build step. CommonJS (`.cjs`) format for universal compatibility. This is non-negotiable.

**Core technologies:**
- **Node.js 18+ with .cjs files:** CLI runtime -- zero-config execution, no ESM complexity, proven by GSD
- **JSON files with atomic writes:** Source of truth (journal.json, state.json, config.json) -- write-to-temp-then-rename prevents corruption from crashes or concurrent agents
- **Markdown + YAML frontmatter:** Entity records (Q001.md, H001.md, E001.md, F001.md) -- human-readable, agents read directly, YAML parsed with regex (no js-yaml)
- **Manual process.argv parsing:** CLI argument handling -- callers are agents, not humans; simple predictable patterns
- **node:test + node:assert:** Testing -- built-in since Node 18, zero dependencies
- **child_process.execSync('git ...'):** Git integration -- basic operations only, no git library needed

### Expected Features

**Must have (table stakes):**
- Experiment lifecycle state machine (7 states with transition enforcement)
- Session continuity (pause/resume across days/weeks via state.json)
- CLI tool for all state mutations (sci-tools.cjs with atomic writes)
- Journal system with Q/H/E/F entity model (the scientific method, digitized)
- Research agent (on-demand, user-triggered, scoped writes to project-research/ only)
- Structured experiment records with YAML frontmatter
- Analysis separate from interpretation (distinct cognitive steps, distinct states)
- Failure recovery with FAILURE.md and partial result preservation
- Project initialization with domain research (parallel agents + synthesizer)
- Idempotent installation with SHA256 manifest tracking
- On-demand markdown rendering (never auto-generated)
- Status overview (active experiments, open questions, active hypotheses)

**Should have (differentiators):**
- Hypothesis-driven workflow structure (question -> hypothesis -> experiment -> finding)
- Discussion phase with CONTEXT.md (prevents expensive planning failures)
- Plan-checker with rejection recovery (max 2 revisions, then fallback to discussion)
- Multiple concurrent experiments with switch/compare/borrow
- Experiment record versioning (history/ directory, no silent overwrites)
- Toolkit plugin system for domain knowledge (MANIFEST.json discovery)
- Scientific-method debugging (form hypotheses about causes, test systematically)
- Quick task system for work that does not fit the experiment lifecycle
- Research accumulation log with tag-based search
- Dry-run mode for experiment validation without execution

**Defer (v2+):**
- Toolkit marketplace/registry (zero users means zero toolkit authors)
- Web UI or dashboard (CLI-only is the right scope)
- Automated hypothesis generation (undermines scientific rigor)
- Real-time collaboration (single-user tool, collaboration via git)
- Raw data management (reference paths, do not manage data)
- Resume mid-experiment on failure (clean re-runs are simpler and more reproducible)

### Architecture Approach

Strict layered architecture: Skills (user entry) -> Workflows (orchestration) -> Agents (execution) -> CLI tool (state gateway) -> JSON/markdown files. Each layer only calls down, never up. The CLI tool is the single point of state mutation -- agents and workflows never directly edit JSON state files. This is the critical architectural invariant inherited from GSD.

**Major components:**
1. **bin/sci-tools.cjs + lib/*.cjs** -- CLI router with 9 modular lib files (core, state, journal, render, experiment, config, doctor, research, quick); estimated 2,500-4,200 total lines
2. **8 agents** -- domain-agnostic workers (researcher, executor, planner, debugger, plan-checker, codebase-mapper, project-researcher, research-synthesizer)
3. **19 skills + 20 workflows** -- thin skill entry points mapping 1:1 to workflow orchestrations
4. **Templates + references** -- entity scaffolding (JSON + YAML frontmatter markdown) and behavioral guidance documents (scientific method, journal protocol, context clearing)
5. **Toolkit system** -- domain knowledge plugins discovered via MANIFEST.json; keeps agents domain-agnostic
6. **Three data locations** -- `.research/` (framework state), `config.results_path/` (result artifacts), user paths (raw data, referenced not managed)

### Critical Pitfalls

1. **State format mismatch (GSD markdown vs SciAi JSON)** -- Do NOT port GSD's regex-based state parsing. Design JSON schemas completely before writing CLI code. Implement pure JSON CRUD; port concepts, not code. Phase 0 (Design Review) must finalize schemas.
2. **State machine bypass by agents** -- Every agent definition must explicitly prohibit direct file edits of state files. CLI must return clear errors with current state and valid transitions. Doctor must detect violations. A `last_transition` audit field catches manual edits.
3. **Context window exhaustion** -- No workflow should load more than 5 files before starting work. CLI outputs must be terse summaries (IDs + titles + statuses). RESEARCH_LOG.md must never be loaded in full -- use tag-based search via CLI.
4. **Parallel agent file conflicts** -- Parallel researchers must never write to shared files; each gets its own output file. RESEARCH_LOG.md appends must use `fs.appendFileSync` (not read-modify-write). Synthesizer runs only after all researchers complete.
5. **Over-engineered lifecycle** -- Allow `created -> running` shortcut for informal experiments. Make discussion genuinely optional (one-keystroke skip). Quick tasks must be genuinely lightweight. Do not nag about incomplete metadata.

## Implications for Roadmap

Based on research, suggested phase structure:

### Phase 1: Design Review + CLI Tool + Core Foundation

**Rationale:** JSON schemas are the API contract for every lib module -- getting them wrong means rewriting everything. The CLI tool is the dependency for every agent, workflow, and skill. Building them together in one phase ensures schemas are validated by implementation immediately. The researcher agent and init workflow are included to validate the full skill->workflow->agent->CLI chain end-to-end.
**Delivers:** Finalized JSON schemas, functional sci-tools.cjs with all 9 lib modules, templates, references, researcher agent, init/resume/status/help/research workflows and skills.
**Addresses:** CLI tool (table stakes), session continuity (table stakes), journal system (table stakes), research agent (table stakes), atomic writes (table stakes), project initialization (table stakes), on-demand markdown rendering (table stakes).
**Avoids:** State format mismatch (schemas designed before code), context exhaustion (terse CLI outputs from the start), parallel agent conflicts (append-safe research log).

### Phase 2: Experiment Lifecycle Core

**Rationale:** The experiment lifecycle is the core value proposition. Requires Phase 1's CLI tool. Planner, executor, and plan-checker agents need state management. Quick tasks share planner/executor agents so they belong here.
**Delivers:** Full experiment creation -> discussion -> planning -> plan-checking -> execution chain. Multiple concurrent experiments. Failure recovery with FAILURE.md. Quick task system. Experiment record versioning.
**Addresses:** Experiment lifecycle state machine (table stakes), discussion phase (differentiator), plan-checker (differentiator), failure recovery (table stakes), quick tasks (differentiator), experiment versioning (differentiator).
**Avoids:** State machine bypass (enforce CLI-only mutations in all agent/workflow definitions), over-engineered lifecycle (implement created -> running shortcut), skill inconsistency (create conventions doc before building skills).

### Phase 3: Analysis, Interpretation, and Writeup

**Rationale:** Cannot analyze or interpret without experiments that have been run. This completes the full experiment lifecycle feedback loop and enables hypothesis evaluation -- the scientific method's payoff.
**Delivers:** Analysis workflow, interpretation workflow, close workflow, finding creation, hypothesis status updates (supported/refuted/inconclusive), writeup generation (figure/table/section sub-modes).
**Addresses:** Analysis separate from interpretation (table stakes), writeup generation (table stakes), hypothesis-driven workflow completion (differentiator).
**Avoids:** Context exhaustion (load only target experiment's artifacts, not all experiments).

### Phase 4: Supporting Infrastructure + Installation

**Rationale:** Debugger, codebase mapper, and toolkit system are not on the critical experiment lifecycle path. Installation script needs all files to exist. Partially parallelizable with Phases 2-3.
**Delivers:** sci-debugger agent, sci-codebase-mapper agent, toolkit discovery system (MANIFEST.json), install.sh with SHA256 manifest, statusline hook, comprehensive doctor validation.
**Addresses:** Scientific-method debugging (differentiator), toolkit plugins (differentiator), idempotent installation (table stakes), codebase mapping (differentiator), doctor validation (differentiator).
**Avoids:** results_path orphaned data (doctor stale path recovery), parallel conflicts (verify mapper output isolation).

### Phase Ordering Rationale

- **Dependency-driven:** Each phase produces components required by subsequent phases. CLI tool -> experiment agents -> analysis workflows -> supporting infrastructure.
- **Value delivery:** Phase 1+2 together deliver a minimally usable research framework. Phase 3 completes the scientific method loop. Phase 4 adds polish and extensibility.
- **Risk front-loading:** The hardest pitfalls (state format mismatch, state machine enforcement, context exhaustion) are addressed in Phases 1-2 before the system gets complex.
- **GSD pattern alignment:** This mirrors GSD's own build order (CLI tool first, then lifecycle, then supporting tools), which is proven to work.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 1:** JSON schema design for journal.json, state.json, config.json needs formal specification. The YAML frontmatter regex parser should be copied from GSD's frontmatter.cjs with minimal modification -- but verify it handles SciAi's entity types.
- **Phase 2:** Experiment state machine transitions and the plan-checker rejection-to-discussion fallback are the most complex orchestrations. The discuss-intent workflow adapts GSD's discuss-phase but needs scientific framing. Needs `/gsd:research-phase`.
- **Phase 3:** Interpretation workflow (evaluating evidence against hypotheses, updating hypothesis status) has no direct GSD analog. This is novel logic. Needs `/gsd:research-phase`.

Phases with standard patterns (skip research-phase):
- **Phase 4:** Debugger, codebase mapper, and install.sh all closely mirror existing GSD implementations. Toolkit system is straightforward MANIFEST.json discovery. Standard patterns throughout.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Fully determined by GSD constraint (zero dependencies, CJS, Node.js built-ins). No decisions to make. Verified against user's Node.js 25.6.1. |
| Features | HIGH | Feature landscape mapped against MLflow, W&B, ELNs, Elicit, Google AI co-scientist, FutureHouse PaperQA. Table stakes vs differentiators vs anti-features clearly separated with rationale. |
| Architecture | HIGH | Direct adaptation of GSD's proven layered architecture with source code inspection. JSON-over-markdown is a strict improvement with clear implementation path. |
| Pitfalls | HIGH | Seven pitfalls from GSD source analysis, Claude Code subagent research, and Node.js concurrent write failure documentation. All have concrete prevention strategies and phase assignments. |

**Overall confidence:** HIGH

### Gaps to Address

- **JSON schema specification:** The exact structure of journal.json, state.json, and config.json needs formal definition before Phase 1 implementation. The plan describes fields but not the complete schema with types, valid values, and examples. This is the single most important design artifact.
- **State machine flexibility:** Design Review must decide whether `created -> running` (skip planning) is allowed and what downstream assumptions it breaks (e.g., analysis expecting PLAN.md). The plan says strict lifecycle; pitfalls research says this frustrates users. Needs resolution.
- **Context budget per workflow:** No workflow has a documented file load list or token budget. This should be specified during Phase 1-2 design to prevent context exhaustion at scale (15+ entities).
- **Parallel agent safety:** `fs.appendFileSync` vs lockfile for RESEARCH_LOG.md concurrent writes needs implementation-time testing to verify correctness under real parallel agent conditions.
- **Skill creation consistency:** Need a "SciAi skill conventions" document before using `/skill-creator:skill-creator` for the 19 skills. This document does not exist yet and should be created early in Phase 1 or 2.
- **Toolkit API stability:** The toolkit MANIFEST.json format and discovery protocol need specification before any toolkit is built, even though toolkits are Phase 4.

## Sources

### Primary (HIGH confidence)
- GSD framework source code at `~/.claude/get-shit-done/` -- directly inspected (CLI tool, all lib modules, agents, workflows, skills, templates)
- SciAi implementation plan (`sciaiplan.md`) -- directly inspected (architecture, state machine, build phases, entity model, GSD-to-SciAi mapping)
- SciAi project definition (`.planning/PROJECT.md`) -- directly inspected
- Node.js 18+ built-in module documentation -- verified via training data (stable APIs)

### Secondary (MEDIUM confidence)
- [Agentic AI for Scientific Discovery survey](https://arxiv.org/html/2503.08979v1)
- [Google AI Co-Scientist](https://research.google/blog/accelerating-scientific-breakthroughs-with-an-ai-co-scientist/)
- [FutureHouse / PaperQA at MIT](https://news.mit.edu/2025/futurehouse-accelerates-scientific-discovery-with-ai-0630)
- [Claude Code Subagents: Common Mistakes](https://claudekit.cc/blog/vc-04-subagents-from-basic-to-deep-dive-i-misunderstood)
- [Claude Code Sub-Agents: Parallel vs Sequential](https://claudefa.st/blog/guide/agents/sub-agent-best-practices)
- [Node.js writeFile corruption with concurrent writes](https://github.com/nodejs/help/issues/2346)
- [Non-atomic writes to .claude.json cause corruption](https://github.com/anthropics/claude-code/issues/29250)
- [Why Multi-Agent LLM Systems Fail](https://galileo.ai/blog/multi-agent-llm-systems-fail)
- [State Management in Agentic Workflows](https://agentsarcade.com/blog/state-management-in-agentic-workflows)
- [MLflow + DVC for reproducible ML](https://towardsdatascience.com/use-mlflow-and-dvc-for-open-source-reproducible-machine-learning-2ab8c0678a94/)
- [Best ML experiment tracking tools](https://neptune.ai/blog/best-ml-experiment-tracking-tools)
- [Best ELN software features](https://research.com/software/best-eln-software)

### Tertiary (LOW confidence)
- [OpenAI Prism for scientific writing](https://openai.com/index/introducing-prism/) -- product comparison, not architectural guidance
- [Scientific Workflow Automation Tools](https://www.dip-ai.com/use-cases/en/the-best-scientific-workflow-automation) -- feature landscape reference only

---
*Research completed: 2026-03-14*
*Ready for roadmap: yes*
