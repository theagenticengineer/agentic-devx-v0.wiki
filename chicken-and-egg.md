# Chicken-and-Egg: SDLC Bootstrapping

## Introduction

When bootstrapping an agentic SDLC from scratch, every enforcement tool — branch naming,
commit linting, PR review automation, markdown linting — must itself be built following
rules that don't yet exist. This creates cyclic dependencies: the rule needs its enforcer,
but building the enforcer requires following the rule.

This document catalogs all 17 chicken-and-egg (CEG) conditions identified during the
`agentic-devx` design phase. The key insight: **12 of 17 CEGs are resolved by properly
scoping the bootstrap issue (#1)**. By ordering #1's internal steps so each tool validates
itself within the same PR, the paradox collapses. Only 5 conditions remain for subsequent
issues.

---

## Issue Chain

### Absorbed Issues

Issues #2 (CI Workflow), #3 (Multi-Layer Review), #7 (lefthook + branch naming),
#10 (commitlint), and #12 (GitHub repo settings) were all absorbed into Issue #1.

**Rationale:** All are foundational infrastructure that the bootstrap issue can self-validate
by ordering its internal steps correctly. Keeping them separate created artificial CEG
conditions that vanish when combined.

### Active Issues

| Issue | Title | Preconditions |
|-------|-------|---------------|
| #1 | Bootstrap (DevContainer + CI + Review + Git Workflows + Repo Settings) | Bare repo |
| #4 | PE/CE Coach Hook | #1 |
| #5 | Work Tracker Hook (Metrics Database) | #4 |
| #6 | Agent Journal Hook | #4 |
| #8 | Markdown tooling (markdownlint + mdformat) | #1 |
| #9 | CLAUDE.md base constitution | #8 |
| #11 | Issue + PR templates | #9 |
| #13 | SDLC Skills v1 (`adx:` prefix) | #11 |

### Dependency Chain

```
#1 (bootstrap) → #4 → #5, #6 (parallel)
#1 (bootstrap) → #8 → #9 → #11 → #13
```

---

## Mermaid Diagram: Issue Chain with Enforcement Gaps

Solid arrows = forward dependency. Dashed arrows = enforcement gap (enforcer → gap issue).
After #1 merges, branch naming, commit format, CI, review, and branch protection are all
active. The only remaining gaps are documentation and templates.

```mermaid
graph TB
    I1[#1 Bootstrap]:::bootstrap --> I4[#4 PE/CE Hook]
    I1 --> I8[#8 markdownlint]
    I4 --> I5[#5 Work Tracker]
    I4 --> I6[#6 Agent Journal]
    I8 --> I9[#9 CLAUDE.md]
    I9 --> I11[#11 Templates]
    I11 --> I13[#13 SDLC Skills]

    I4 -.->|output contract CEG-8| I5
    I9 -.->|constitution CEG-17| I4
    I9 -.->|constitution CEG-17| I5
    I9 -.->|constitution CEG-17| I6
    I9 -.->|constitution CEG-17| I8
    I11 -.->|templates CEG-14| I4
    I11 -.->|templates CEG-14| I5
    I11 -.->|templates CEG-14| I6
    I11 -.->|templates CEG-14| I8
    I11 -.->|templates CEG-14| I9

    classDef bootstrap fill:#c8e6c9,stroke:#2e7d32,font-weight:bold
```

---

## Bootstrap Choreography (#1)

The bootstrap issue resolves 12 CEGs by ordering its internal steps so each enforcement
tool validates itself within the same PR. This is the execution sequence:

```mermaid
graph TB
    S1["1. Install mise + lefthook + branch naming hook"]:::step
    S2["2. git checkout -b feat/issue-1-bootstrap<br/>(validated by branch naming hook)"]:::step
    S3["3. Install commitlint + commit tools<br/>(commit validated by commitlint)"]:::step
    S4["4. GitHub repo settings script + commit<br/>(passes commitlint)"]:::step
    S5["5. DevContainer scaffold + commit<br/>(passes commitlint)"]:::step
    S6["6. scripts/ci-review.sh +<br/>.github/workflows/ci-review.yml + commit<br/>(passes commitlint)"]:::step
    S7["7. Multi-layer review:<br/>- /review (Claude self-review)<br/>- PAL cross-model review<br/>- scripts/ci-review.sh locally<br/>All results posted as PR comments"]:::step
    S8["8. Graphite installed by DevContainer<br/>→ can stack PRs from first PR"]:::step

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8

    classDef step fill:#e3f2fd,stroke:#1565c0
```

**Key properties:**
- Branch naming hook validates its own branch (step 2)
- Commitlint validates its own commit (step 3)
- CI review script reviews its own PR (step 7)
- Branch protection activates after merge — all subsequent PRs are protected
- Graphite is available from the first PR onward
- PRs stay stacked until the full SDLC is validated

**Acceptance Criteria for #1:**
- Layer 1: `/review` self-review output posted as PR comment
- Layer 2: PAL cross-model review output posted as PR comment
- Layer 3: `scripts/ci-review.sh` output posted as PR comment
- All acceptance/dismissal reasons posted as PR comments

---

## Per-Issue Dependency Charts

Each chart shows **all connections** for the focus node (highlighted):
solid arrows in = what it depends on; solid arrows out = what it unlocks;
dashed arrows = CEG enforcement gaps (direction shows enforcer → gap issue).

---

### #1 — Bootstrap

No preconditions. Absorbs #2, #3, #7, #10, #12. Self-validates all enforcement tools
via internal step ordering. Unlocks: #4 (PE/CE Hook), #8 (markdownlint). After this PR
merges, branch naming, commit format, branch protection, CI, and multi-layer review are
all active.

```mermaid
graph TB
    I1[#1 Bootstrap]:::focus --> I4[#4 PE/CE Hook]
    I1 --> I8[#8 markdownlint]
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #2 — ~~closed — absorbed into #1~~

Issue #2 (CI Workflow) was absorbed into Issue #1 (Bootstrap).

---

### #3 — ~~closed — absorbed into #1~~

Issue #3 (Multi-Layer Review) was absorbed into Issue #1 (Bootstrap). The CI review script
(`scripts/ci-review.sh`) and multi-layer review framework are deliverables of #1.

---

### #7 — ~~closed — absorbed into #1~~

Issue #7 (lefthook + branch naming) was absorbed into Issue #1 (Bootstrap). lefthook is
installed via mise as part of the DevContainer setup. Branch naming hook is validated in
the same PR that introduces it.

---

### #10 — ~~closed — absorbed into #1~~

Issue #10 (commitlint / conventional commits) was absorbed into Issue #1 (Bootstrap).
commitlint is installed via mise/Node and validated in the same PR that introduces it.

---

### #12 — ~~closed — absorbed into #1~~

Issue #12 (GitHub repo settings) was absorbed into Issue #1 (Bootstrap). Repo settings
(`scripts/repo-setup.sh`) are applied as part of the bootstrap. Branch protection
activates after #1 merges.

---

### #4 — PE/CE Hook

Depends on: #1 (Bootstrap — Claude Code installed, all enforcement active). Unlocks: #5,
#6. Creates CEG-8: defines the output contract #5 depends on. Receives CEG-17 (CLAUDE.md
not yet established) and CEG-14 (templates not yet available).

```mermaid
graph TB
    I1[#1 Bootstrap] --> I4[#4 PE/CE Hook]:::focus
    I4 --> I5[#5 Work Tracker]
    I4 --> I6[#6 Agent Journal]
    I4 -.->|output contract CEG-8| I5
    I9[#9 CLAUDE.md] -.->|constitution CEG-17| I4
    I11[#11 Templates] -.->|templates CEG-14| I4
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #5 — Work Tracker

Depends on: #4. No successors. Receives CEG-8 (output contract) and CEG-15 (PE/CE format).

```mermaid
graph TB
    I4[#4 PE/CE Hook] --> I5[#5 Work Tracker]:::focus
    I4 -.->|output contract CEG-8| I5
    I9[#9 CLAUDE.md] -.->|constitution CEG-17| I5
    I11[#11 Templates] -.->|templates CEG-14| I5
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #6 — Agent Journal

Depends on: #4. No successors. Receives CEG-17 and CEG-14.

```mermaid
graph TB
    I4[#4 PE/CE Hook] --> I6[#6 Agent Journal]:::focus
    I9[#9 CLAUDE.md] -.->|constitution CEG-17| I6
    I11[#11 Templates] -.->|templates CEG-14| I6
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #8 — markdownlint

Depends on: #1 (Bootstrap). Unlocks: #9. No CEG arrows — all tool enforcement is active.
Receives CEG-17 (constitution) and CEG-14 (templates).

```mermaid
graph TB
    I1[#1 Bootstrap] --> I8[#8 markdownlint]:::focus
    I8 --> I9[#9 CLAUDE.md]
    I9[#9 CLAUDE.md] -.->|constitution CEG-17| I8
    I11[#11 Templates] -.->|templates CEG-14| I8
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #9 — CLAUDE.md

Depends on: #8. Unlocks: #11. Resolves CEG-17 — the constitution is established.
Receives CEG-14 (templates not yet available).

```mermaid
graph TB
    I8[#8 markdownlint] --> I9[#9 CLAUDE.md]:::focus
    I9 --> I11[#11 Templates]
    I11[#11 Templates] -.->|templates CEG-14| I9
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #11 — Templates

Depends on: #9. Unlocks: #13. Resolves CEG-14 — templates are available. No remaining
CEG arrows. Fully enforced from day one.

```mermaid
graph TB
    I9[#9 CLAUDE.md] --> I11[#11 Templates]:::focus
    I11 --> I13[#13 SDLC Skills]
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #13 — SDLC Skills

Depends on: #11. No successors, no CEG arrows. The repo is fully operational at this
point — all 7 `adx:` skills available, every rule enforced, every template in place.

```mermaid
graph TB
    I11[#11 Templates] --> I13[#13 SDLC Skills]:::focus
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

## CEG Condition Table

All 17 conditions identified during design. 12 are resolved by the bootstrap issue (#1)
through internal step ordering. 5 remain as documentation/template gaps in subsequent
issues.

| ID | Description | Severity | Affected Issues | Enforcer Issue | Status |
|----|-------------|----------|-----------------|----------------|--------|
| CEG-1 | Branch naming convention not enforced | Medium | — | #1 (bootstrap) | **Resolved** — hook validates its own branch in #1 |
| CEG-2 | Commit message format not enforced | High | — | #1 (bootstrap) | **Resolved** — commitlint validates its own commit in #1 |
| CEG-3 | CI PR cannot be reviewed by CI it creates | High | — | #1 (bootstrap) | **Resolved** — `scripts/ci-review.sh` runs locally |
| CEG-4 | ~~Gemini review self-referential~~ | — | — | — | **Resolved** — merged into CEG-3 |
| CEG-5 | Review procedure absent when CI shipped | Medium | — | #1 (bootstrap) | **Resolved** — CI and review ship together in #1 |
| CEG-6 | Hook identity ambiguity: git hook vs Claude Code hook | Medium | — | #1 (bootstrap) | **Resolved** — both hook systems installed in #1, identity clear |
| CEG-7 | Hook coexistence: Claude Code hook must survive lefthook | Medium | — | #1 (bootstrap) | **Resolved** — coexistence validated in same PR |
| CEG-8 | PE/CE output contract undefined when metrics schema is authored | High | #5 | #4 (PE/CE hook) | **Active** |
| CEG-9 | Hook mechanism undefined | Low | — | #1 (bootstrap) | **Resolved** — hooks are part of #1 |
| CEG-10 | CLAUDE.md not lintable until markdownlint | — | — | — | **Resolved** — #8 before #9 |
| CEG-11 | Retroactive markdown cleanup | — | — | — | **Resolved** — #8 before #9 |
| CEG-12 | Skills framework unavailable when hooks are authored | Low | #4–#6 | #13 (SDLC skills) | **Active** |
| CEG-13 | Branch protection not active during repo setup | Medium | — | #1 (bootstrap) | **Resolved** — protection activates after #1 merges |
| CEG-14 | PR/issue templates unavailable for early issues | Low | #4–#9 | #11 (templates) | **Active** |
| CEG-15 | Work tracker schema needs PE/CE output format | High | #5 | #4 (PE/CE hook) | **Active** |
| CEG-16 | Agent journal hook needs lefthook git lifecycle | Medium | — | #1 (bootstrap) | **Resolved** — lefthook is part of #1 |
| CEG-17 | CLAUDE.md constitution not established during early issues | High | #4–#8 | #9 (CLAUDE.md) | **Active** |

**Summary:** 12 resolved, 5 active.

---

## Remaining CEG Mitigations

The 5 active CEGs affect issues #4–#9 and are mitigated by the pure approach: encoding
the unenforced rules directly into the affected issue as Deliverables or Acceptance
Criteria.

---

### Issue #4 — PE/CE Coaching Hook

**Add to Deliverables (CEG-8, CEG-15):**

```
- Define and document the PE/CE score output contract consumed by Issue #5's metrics schema:
  `pe_score` (int 0–100), `ce_score` (int 0–100), `pe_recommendations` (text),
  `ce_recommendations` (text), `lessons_learned` (JSON array of strings).
```

---

### Issues #4, #5, #6 — Hooks (CEG-17)

CLAUDE.md (#9) does not exist when hooks are authored. Process rules (self-dependency
extraction, one PR per issue, model routing, evidence-backed dismissals) are not yet
codified. Mitigation: these rules are encoded in each issue's specification as authored
by the human operator.

---

### Issues #4–#9 — All pre-template issues (CEG-14)

Issue and PR templates (#11) do not exist yet. Mitigation: PR descriptions follow the
structure that will later be formalized in the PR template. No corrective action needed
once templates ship — earlier PRs are historical.

---

## Resolution Strategy Comparison

| Aspect | CLAUDE.md Approach | Pure Approach |
|--------|-------------------|---------------|
| **Source of truth** | `CLAUDE.md` seed file | GitHub issues themselves |
| **First PR conformance** | Partial (CLAUDE.md exists but CI doesn't) | Full (AC covers self-enforcement) |
| **Self-referential issues** | CLAUDE.md linted retroactively at #8 | No retroactive fixes needed |
| **Complexity** | Low initial setup | Higher per-issue authoring |
| **Agent-friendliness** | Agent reads CLAUDE.md as constitution | Agent reads issue body as task spec |
| **Audit trail** | Commit history on CLAUDE.md | Issue edit history + wiki |
| **Chosen for agentic-devx** | No | **Yes** |

The pure approach was chosen for `agentic-devx` because GitHub issues are already the primary
orchestration layer. Making issues self-contained maximizes agent autonomy: an agent reading
only the issue body has everything it needs to execute correctly, including rules not yet
machine-enforced.

The bootstrap choreography (Issue #1) is the critical innovation: by ordering internal steps
so each tool validates itself, 12 of 17 CEG conditions are resolved without any per-issue
additions or seed files. The remaining 5 are documentation gaps (constitution, templates)
that cannot be resolved earlier because the content depends on the tools being operational
first.
