---
phase: 1
slug: design-review
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-03-14
---

# Phase 1 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | N/A — design review phase produces documents, not code |
| **Config file** | N/A |
| **Quick run command** | N/A |
| **Full suite command** | N/A |
| **Estimated runtime** | N/A |

---

## Sampling Rate

- **After every task commit:** User reviews and locks decisions in the produced design document
- **After every plan wave:** N/A — sequential document production
- **Before `/gsd:verify-work`:** All 5 documents reviewed, all decision fields resolved by user
- **Max feedback latency:** N/A — human review cycle

---

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|-----------|-------------------|-------------|--------|
| 01-01-XX | 01 | 1 | DSGN-01 | manual-only | N/A — human review of document completeness | N/A | ⬜ pending |
| 01-02-XX | 02 | 1 | DSGN-02 | manual-only | N/A — human review of document completeness | N/A | ⬜ pending |
| 01-03-XX | 03 | 1 | DSGN-03 | manual-only | N/A — human review of document completeness | N/A | ⬜ pending |
| 01-04-XX | 04 | 1 | DSGN-04 | manual-only | N/A — human review of document completeness | N/A | ⬜ pending |
| 01-05-XX | 05 | 1 | DSGN-05 | manual-only | N/A — human review of document completeness | N/A | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

*Existing infrastructure covers all phase requirements.*

No test infrastructure needed — this is a documentation phase producing design decision records, not code.

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| JSON schemas fully specified with types, valid values, examples | DSGN-01 | Design document — no code to test | Review document for completeness of all schema fields |
| Agent architecture defines domain-agnostic design, toolkit discovery, interaction patterns | DSGN-02 | Design document — no code to test | Verify layer boundaries and protocol definitions are clear |
| CLI tool structure specifies routing, module boundaries, atomic writes, output format | DSGN-03 | Design document — no code to test | Verify all CLI concerns addressed with concrete patterns |
| Workflow patterns define orchestration flow, context clearing, AskUserQuestion, agent spawning | DSGN-04 | Design document — no code to test | Verify orchestration rules are unambiguous |
| Experiment state machine has complete transition table, re-run/replan, versioning | DSGN-05 | Design document — no code to test | Verify transition table is complete and shortcut question resolved |

---

## Validation Sign-Off

- [ ] All tasks have manual verification criteria defined
- [ ] Each design document has clear completeness checklist
- [ ] Wave 0 covers all MISSING references
- [ ] No watch-mode flags
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
