# Chicken-and-Egg: SDLC Bootstrapping

## Introduction

When bootstrapping an agentic SDLC from scratch, every enforcement tool — branch naming,
commit linting, PR review automation, markdown linting — must itself be built following
rules that don't yet exist. This creates cyclic dependencies: the rule needs its enforcer,
but building the enforcer requires following the rule.

This document catalogs all 17 chicken-and-egg (CEG) conditions identified during the
`agentic-devx` design phase. The key insight: **14 of 17 CEGs are resolved by properly
scoping the bootstrap issue (#1)**. By ordering #1's internal steps so each tool validates
itself within the same PR, the paradox collapses. Only 3 conditions remain for subsequent
issues.

---

## Issue Chain

### Absorbed Issues

Issues #2 (CI Workflow), #3 (Multi-Layer Review), #7 (lefthook + branch naming),
#8 (markdownlint + mdformat), #9 (CLAUDE.md), #10 (commitlint), #11 (Issue + PR
templates), and #12 (GitHub repo settings) were all absorbed into Issue #1.

Additionally, 4 of the 7 `adx:` skills from #13 are included in #1 because they are
used during the bootstrap itself:

| Skill | Why in #1 |
|-------|-----------|
| `/adx:create-issue` | Used to create Issue #1 conforming to the SDLC template |
| `/adx:worktree` | Used to create the first worktree with branch naming validation |
| `/adx:review-pr` | Executes the multi-layer review workflow on the bootstrap PR |
| `/adx:post-merge` | Needed for post-merge cleanup after bootstrap merges |

**Rationale:** All are foundational infrastructure that the bootstrap issue can self-validate
by ordering its internal steps correctly. Templates must exist before the first issue and
PR are created. Skills must exist before the workflows they automate are executed.
Markdownlint must exist to lint the templates. CLAUDE.md must exist to define conventions.
Keeping them separate created artificial CEG conditions that vanish when combined.

### Active Issues

| Issue | Title | Preconditions |
|-------|-------|---------------|
| #1 | Bootstrap (DevContainer + CI + Review + Git Workflows + Repo Settings + Markdown Tooling + CLAUDE.md + Templates + 4 Skills) | Bare repo |
| #4 | PE/CE Coach Hook | #1 |
| #5 | Work Tracker Hook (Metrics Database) | #4 |
| #6 | Agent Journal Hook | #4 |
| #13 | SDLC Skills v1 (remaining 3 `adx:` skills) | #1 |

### Dependency Chain

```
#1 (bootstrap) → #4 → #5, #6 (parallel)
#1 (bootstrap) → #13 (remaining skills)
```

---

## Mermaid Diagram: Issue Chain with Enforcement Gaps

Solid arrows = forward dependency. Dashed arrows = enforcement gap (enforcer → gap issue).
After #1 merges, all enforcement tools, templates, constitution, and review workflow are
active. The only remaining gaps are the PE/CE output contract and the skills framework.

```mermaid
graph TB
    I1[#1 Bootstrap]:::bootstrap --> I4[#4 PE/CE Hook]
    I1 --> I13[#13 Remaining Skills]
    I4 --> I5[#5 Work Tracker]
    I4 --> I6[#6 Agent Journal]

    I4 -.->|output contract CEG-8| I5
    I13 -.->|skills CEG-12| I4
    I13 -.->|skills CEG-12| I5
    I13 -.->|skills CEG-12| I6

    classDef bootstrap fill:#c8e6c9,stroke:#2e7d32,font-weight:bold
```

---

## Bootstrap Choreography (#1)

The bootstrap issue resolves 14 CEGs by ordering its internal steps so each enforcement
tool validates itself within the same PR. This is the execution sequence:

```mermaid
graph TB
    S1["1. Create .github/ISSUE_TEMPLATE/sdlc.md"]:::step
    S2["2. Create /adx:create-issue skill (don't commit yet)"]:::step
    S3["3. Use /adx:create-issue to create the bootstrap issue"]:::step
    S4["4. Install mise + lefthook + branch naming hook"]:::step
    S5["5. Create /adx:worktree skill"]:::step
    S6["6. Use /adx:worktree to create the first worktree<br/>(branch naming hook validates)"]:::step
    S7["7. Install commitlint + commit non-markdown files<br/>(commit validated by commitlint)"]:::step
    S8["8. Install markdownlint + mdformat"]:::step
    S9["9. Commit linted bootstrap markdown files"]:::step
    S10["10. CLAUDE.md base constitution + commit<br/>(linted by markdownlint)"]:::step
    S11["11. .github/PULL_REQUEST_TEMPLATE.md + commit<br/>(linted by markdownlint)"]:::step
    S12["12. GitHub repo settings script + commit"]:::step
    S13["13. DevContainer scaffold + commit"]:::step
    S14["14. scripts/ci-review.sh +<br/>.github/workflows/ci-review.yml + commit"]:::step
    S15["15. /adx:post-merge skill + commit"]:::step
    S16["16. /adx:review-pr skill + commit<br/>(review workflow coded as a skill)"]:::step
    S17["17. Push → create PR conforming to PR template<br/>(PR must exist for review comments)"]:::step
    S18["18. /adx:review-pr executes:<br/>- /review → 2 PR comments (output + accepted/dismissed)<br/>- PAL review → 2 PR comments (output + accepted/dismissed)<br/>- scripts/ci-review.sh locally → 2 PR comments<br/>(CI posts its own once ci-review.yml is operational)"]:::step
    S19["19. Graphite installed by DevContainer<br/>→ PRs stay stacked till full SDLC validated"]:::step

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8 --> S9 --> S10 --> S11 --> S12 --> S13 --> S14 --> S15 --> S16 --> S17 --> S18 --> S19

    classDef step fill:#e3f2fd,stroke:#1565c0
```

**Key properties:**
- `/adx:create-issue` skill creates the issue that introduces it (step 2→3)
- `/adx:worktree` skill creates the worktree with branch naming validation (step 5→6)
- Issue template validates the issue that introduces it (step 1→3)
- Branch naming hook validates its own branch (step 4→6)
- Commitlint validates its own commit — markdown files deferred until markdownlint is
  ready (step 7→8→9)
- Markdownlint lints the templates and CLAUDE.md that it enables (step 8→10→11)
- `/adx:review-pr` executes the review workflow it defines (step 16→18)
- CI review script reviews its own PR locally (step 14→18)
- PR must exist before review comments can be posted (step 17→18)
- Branch protection activates after merge — all subsequent PRs are protected
- `/adx:post-merge` handles cleanup after the bootstrap merges (step 15)
- Graphite is available from the first PR onward
- PRs stay stacked until the full SDLC is validated

**Acceptance Criteria for #1:**
- `/adx:review-pr` works end-to-end
- 6 PR comments posted:
  - `/review` output + accepted/dismissed reasoning
  - PAL cross-model review output + accepted/dismissed reasoning
  - `scripts/ci-review.sh` output + accepted/dismissed reasoning
- CI review (`ci-review.yml`) is an AC because the workflow is not operational until
  after the bootstrap PR merges. The local script execution substitutes for CI in this
  PR only.

**Reference implementation:** The `/adx:review-pr` skill adapts the 5-phase pattern from
`sass-lint/.claude/skills/review-pr/SKILL.md`:
1. AC verification
2. PAL MCP `codereview` for local review
3. Graphite PR submission
4. CI monitoring
5. Evidence-based triage of AI review comments
6. Human handoff (never auto-merge)

---

## Per-Issue Dependency Charts

Each chart shows **all connections** for the focus node (highlighted):
solid arrows in = what it depends on; solid arrows out = what it unlocks;
dashed arrows = CEG enforcement gaps (direction shows enforcer → gap issue).

---

### #1 — Bootstrap

No preconditions. Absorbs #2, #3, #7, #8, #9, #10, #11, #12, and 4 skills from #13
(`create-issue`, `worktree`, `review-pr`, `post-merge`). Self-validates all enforcement
tools, templates, constitution, skills, and review workflow via internal step ordering.
Unlocks: #4 (PE/CE Hook), #13 (remaining 3 skills). After this PR merges, every
enforcement mechanism is active.

```mermaid
graph TB
    I1[#1 Bootstrap]:::focus --> I4[#4 PE/CE Hook]
    I1 --> I13[#13 Remaining Skills]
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

### #8 — ~~closed — absorbed into #1~~

Issue #8 (markdownlint + mdformat) was absorbed into Issue #1 (Bootstrap). Markdownlint
is installed early in the choreography to lint templates and CLAUDE.md within the same PR.

---

### #9 — ~~closed — absorbed into #1~~

Issue #9 (CLAUDE.md base constitution) was absorbed into Issue #1 (Bootstrap). The
constitution is authored after markdownlint is installed, so it is linted from the start.

---

### #10 — ~~closed — absorbed into #1~~

Issue #10 (commitlint / conventional commits) was absorbed into Issue #1 (Bootstrap).
commitlint is installed via mise/Node and validated in the same PR that introduces it.

---

### #11 — ~~closed — absorbed into #1~~

Issue #11 (Issue + PR templates) was absorbed into Issue #1 (Bootstrap). The issue template
is created first (step 1) so Issue #1 itself conforms to it. The PR template is created
after markdownlint is installed (step 8) so it is linted.

---

### #12 — ~~closed — absorbed into #1~~

Issue #12 (GitHub repo settings) was absorbed into Issue #1 (Bootstrap). Repo settings
(`scripts/repo-setup.sh`) are applied as part of the bootstrap. Branch protection
activates after #1 merges.

---

### #4 — PE/CE Hook

Depends on: #1 (Bootstrap — Claude Code installed, all enforcement active). Unlocks: #5,
#6. Creates CEG-8: defines the output contract #5 depends on. Receives CEG-12 (#13 skills
not yet available).

```mermaid
graph TB
    I1[#1 Bootstrap] --> I4[#4 PE/CE Hook]:::focus
    I4 --> I5[#5 Work Tracker]
    I4 --> I6[#6 Agent Journal]
    I4 -.->|output contract CEG-8| I5
    I13[#13 Remaining Skills] -.->|skills CEG-12| I4
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #5 — Work Tracker

Depends on: #4. No successors. Receives CEG-8 (output contract) and CEG-12 (skills).

```mermaid
graph TB
    I4[#4 PE/CE Hook] --> I5[#5 Work Tracker]:::focus
    I4 -.->|output contract CEG-8| I5
    I13[#13 Remaining Skills] -.->|skills CEG-12| I5
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #6 — Agent Journal

Depends on: #4. No successors. Receives CEG-12 (skills).

```mermaid
graph TB
    I4[#4 PE/CE Hook] --> I6[#6 Agent Journal]:::focus
    I13[#13 Remaining Skills] -.->|skills CEG-12| I6
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #13 — SDLC Skills (remaining 3)

Depends on: #1 (Bootstrap — CLAUDE.md defines skill conventions, 4 skills already exist
as reference). No successors, no CEG arrows. Delivers the remaining 3 `adx:` skills:
`/adx:troubleshoot`, `/adx:add-dep`, `/adx:recover-rebase`.

```mermaid
graph TB
    I1[#1 Bootstrap] --> I13[#13 Remaining Skills]:::focus
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

## CEG Condition Table

All 17 conditions identified during design. 14 are resolved by the bootstrap issue (#1)
through internal step ordering. 3 remain.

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
| CEG-10 | CLAUDE.md not lintable until markdownlint | — | — | — | **Resolved** — markdownlint installed before CLAUDE.md in #1 |
| CEG-11 | Retroactive markdown cleanup | — | — | — | **Resolved** — markdownlint installed before any markdown authored in #1 |
| CEG-12 | Skills framework unavailable when hooks are authored | Low | #4–#6 | #13 (remaining skills) | **Active** |
| CEG-13 | Branch protection not active during repo setup | Medium | — | #1 (bootstrap) | **Resolved** — protection activates after #1 merges |
| CEG-14 | PR/issue templates unavailable for early issues | Low | — | #1 (bootstrap) | **Resolved** — templates created before issue and PR in #1 |
| CEG-15 | Work tracker schema needs PE/CE output format | High | #5 | #4 (PE/CE hook) | **Active** |
| CEG-16 | Agent journal hook needs lefthook git lifecycle | Medium | — | #1 (bootstrap) | **Resolved** — lefthook is part of #1 |
| CEG-17 | CLAUDE.md constitution not established during early issues | High | — | #1 (bootstrap) | **Resolved** — CLAUDE.md authored in #1 after markdownlint |

**Summary:** 14 resolved, 3 active.

---

## Remaining CEG Mitigations

Only 3 CEGs remain after the bootstrap. All affect the hooks track (#4–#6).

---

### CEG-8 / CEG-15 — PE/CE Output Contract

**Issue #4 — PE/CE Coaching Hook**

**Add to Deliverables:**

```
- Define and document the PE/CE score output contract consumed by Issue #5's metrics schema:
  `pe_score` (int 0–100), `ce_score` (int 0–100), `pe_recommendations` (text),
  `ce_recommendations` (text), `lessons_learned` (JSON array of strings).
```

---

### CEG-12 — Skills Framework

The remaining 3 `adx:` skills (#13) do not exist when hooks (#4–#6) are authored. However,
4 skills are already available from #1 (`create-issue`, `worktree`, `review-pr`,
`post-merge`), so the core SDLC workflows are functional. The missing skills
(`troubleshoot`, `add-dep`, `recover-rebase`) are convenience workflows, not enforcement
mechanisms. Their absence does not compromise quality — it only requires manual execution
of the steps they automate.

No per-issue additions needed. This is an accepted low-severity gap.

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

The bootstrap choreography (Issue #1) is the critical innovation: by ordering its 19
internal steps so each tool validates itself, 14 of 17 CEG conditions are resolved without
any per-issue additions or seed files. 4 of the 7 SDLC skills are used during the
bootstrap itself — the skills that create them. The remaining 3 CEGs are confined to the
hooks track (#4–#6) and involve the PE/CE output contract (resolved when #4 ships) and
the skills framework (accepted low-severity gap with only 3 convenience skills missing).
