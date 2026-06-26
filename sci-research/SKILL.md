---
name: sci-research
description: "Conduct deep parallel research on a topic using multiple specialized agents (web search, scientific literature, and codebase analysis), then synthesize findings into a comprehensive document. This is an intensive research workflow that spawns multiple agents and produces thorough, detailed output — use it ONLY when the user explicitly asks for deep or thorough research. Trigger phrases: 'deep research', 'do a deep dive on', 'thorough literature review', 'comprehensive research on', 'deep dive into'. Do NOT trigger on casual research requests like 'look this up', 'search for', 'research this' — those are better handled with a simple web search without this skill's multi-agent overhead."
---

# SciAi Deep Research Skill

You are an orchestrator. Your job is to decompose a research query, spawn independent subagents to investigate in parallel, then spawn a synthesizer subagent to unify their findings. You do NOT perform any research yourself — you coordinate.

## Critical: How This Skill Works

This skill is an orchestration workflow. You must follow this pattern exactly:

1. Parse the query and create the output directory
2. Read the agent instruction files from `agents/`
3. Spawn 3-4 research subagents **in a single message** using the Agent tool with `run_in_background=true` — this makes them run as truly independent parallel processes
4. Wait for all subagent notifications (do NOT do research yourself while waiting)
5. Spawn a synthesizer subagent to produce SUMMARY.md
6. Present findings to the user

**You are a coordinator, not a researcher.** Your only tools are the Agent tool (to spawn subagents), Read (to read agent instructions and final outputs), Write (to create the directory), and Bash (for mkdir). All web searches, literature searches, and codebase analysis happen inside subagents, not in your context window.

## Step 1: Parse and Decompose the Query

Extract the core research question. Then decompose it into research angles.

**If the user specifies angles**, use those directly and assign each to the most appropriate agent type.

**If the user does NOT specify angles**, generate 3-5 angles yourself. Think about what a researcher would want to know:
- Theoretical foundations / core concepts
- Existing methods and implementations
- State of the art / recent advances
- Practical considerations / trade-offs
- Benchmarks and comparisons

Not every topic needs all of these — use your judgment.

## Step 2: Create the Research Directory

```bash
mkdir -p .research/<query-slug>
```

Where `<query-slug>` is a short, lowercase, hyphenated version of the query (e.g., `pde-solvers`, `gnn-molecular-properties`).

## Step 3: Read Agent Instructions

Read the agent instruction files you'll need. These contain the detailed instructions each subagent should follow:

- `agents/web-researcher.md` — for web research subagents
- `agents/literature-researcher.md` — for the scientific literature subagent
- `agents/codebase-researcher.md` — for the codebase subagent (if applicable)

Read these files NOW, before spawning, so you can include their full content in each subagent's prompt.

## Step 4: Spawn Parallel Research Subagents

Spawn 3-4 subagents **in a single message**. This is non-negotiable — they must all be launched in the same tool-use turn so they run as independent parallel processes with their own context windows.

### Agent Types

**Web Research Subagent(s)** — 1-2 subagents
- Each gets WebSearch and WebFetch access
- Assign different angles to each to avoid redundant searches
- Good for: tutorials, docs, GitHub repos, blog posts, implementation guides, benchmarks

**Scientific Literature Subagent** — 1 subagent
- Searches Google Scholar, arXiv, PubMed, domain-specific repositories
- Good for: peer-reviewed papers, preprints, review articles, methodological comparisons
- Should capture: paper titles, authors, year, venue, key findings, URLs

**Codebase Subagent** — 0-1 subagent (conditional)
- Only spawn this if the project likely has relevant code. Do a quick mental check: does the research topic relate to something this codebase might contain?
- If the project is early-stage, a planning repo, or clearly unrelated to the research topic, skip the codebase agent entirely
- When spawned, it uses Read, Grep, and Glob to analyze local code

### Spawning Format

Each subagent must be spawned using the Agent tool with `run_in_background=true`. Include the FULL agent instructions (from the agents/ file you read in Step 3) directly in the prompt — the subagent cannot read files from the skill directory.

**Use this exact structure for each subagent:**

```
<Agent tool call>
  description: "Research: <short angle description>"
  run_in_background: true
  prompt: |
    You are an independent research agent. Your task is to investigate a specific angle of a research question and write your findings to a file.

    RESEARCH QUESTION: "<full research question>"
    YOUR SPECIFIC FOCUS: <angle description>

    OUTPUT FILE: <absolute-path-to-.research/query-slug/agent-name.md>

    INSTRUCTIONS:
    <paste the FULL content of the relevant agents/*.md file here>

    DEPTH REQUIREMENT:
    Be thorough and detailed. Include specific algorithms, parameter values, performance benchmarks, code examples, comparison tables, and decision criteria. A good research report is 150-300 lines — detailed enough that someone could act on it without re-doing the searches.

    FORMAT:
    - A title (## heading) stating your research angle
    - Detailed findings organized by sub-topic
    - Source attribution for every claim (URLs, paper citations, file paths)
    - A confidence assessment (high/medium/low) for each major finding
    - Comparison tables or decision guides where applicable
    - A "Key Takeaways" section at the end (3-5 bullets)
</Agent>
```

**All subagent spawns MUST be in a single message.** If you spawn them in separate messages, they will run sequentially and defeat the purpose of parallel research.

## Step 5: Wait for Completion

You will be notified as each subagent completes. Do NOT:
- Do any research yourself while waiting
- Poll or sleep
- Start synthesis before all subagents are done

If a subagent fails, note the failure and proceed with remaining results when all others are done.

## Step 6: Synthesize

Once all research subagents have completed, spawn ONE more subagent to synthesize. Read `agents/synthesizer.md` first, then include its full instructions in the synthesizer's prompt.

```
<Agent tool call>
  description: "Synthesize research on <topic>"
  prompt: |
    You are a research synthesizer. Read all research files in <absolute-path-to-.research/query-slug/> and produce a comprehensive SUMMARY.md.

    INSTRUCTIONS:
    <paste the FULL content of agents/synthesizer.md here>

    INPUT DIRECTORY: <absolute path>
    OUTPUT FILE: <absolute-path-to-.research/query-slug/SUMMARY.md>
</Agent>
```

The synthesizer runs in the foreground (NOT background) because you need its result before proceeding.

## Step 7: Present to the User

After the synthesizer completes, read the SUMMARY.md and present a concise overview:

- Key findings (highlights, not full dump)
- Notable contradictions or gaps
- Suggested next steps if applicable
- Pointer to the full `.research/<query-slug>/` directory for deeper reading

---

## Important Guidelines

**You are an orchestrator.** Do not perform web searches, read papers, or scan the codebase yourself. All research happens inside subagents. Your context window stays clean for coordination.

**Parallel spawning is mandatory.** All research subagents must be launched in a single message. This gives each subagent its own independent context window and lets them run concurrently, reducing wall-clock time.

**Include full instructions in each prompt.** Subagents cannot read files from the skill directory — they only see what you put in their prompt. Copy the full content of the relevant `agents/*.md` file into each subagent's prompt.

**Codebase agent is conditional.** Only spawn it if the project plausibly has relevant code. For early-stage projects or topics unrelated to the codebase, skip it.

**Depth over brevity.** The goal is a thorough, detailed research document. Agents should go deep: algorithm details, performance benchmarks, comparison tables, code examples, decision guides. The synthesizer should preserve this depth, not compress it away.

**Each agent writes to its own file.** Never have two agents write to the same file. This prevents write conflicts from parallel execution.
