# Chicken-and-Egg: SDLC Bootstrapping

## Introduction

When bootstrapping an agentic SDLC from scratch, every enforcement tool — branch naming,
commit linting, PR review automation, markdown linting — must itself be built following
rules that don't yet exist. This creates cyclic dependencies: the rule needs its enforcer,
but building the enforcer requires following the rule.

This document catalogs all 17 chicken-and-egg (CEG) conditions in `agentic-devx`, explains
the two resolution strategies, and provides the exact per-issue text additions that implement
the **pure approach** (chosen for this repo).

---

## Mermaid Diagram: Issue Chain with Enforcement Gaps

Solid arrows = forward dependency (A must ship before B). Dashed arrows = enforcement gap
(B enforces a rule A was supposed to follow but couldn't, because B didn't exist yet).

```mermaid
graph TB
    I3[#3 CI + Multi-Layer Review] --> I1[#1 DevContainer + mise]
    I1 --> I4[#4 PE/CE Hook]
    I1 --> I7[#7 lefthook]
    I4 --> I5[#5 Work Tracker]
    I4 --> I6[#6 Agent Journal]
    I7 --> I12[#12 Branch Protection]
    I12 --> I10[#10 commitlint]
    I10 --> I8[#8 markdownlint]
    I8 --> I9[#9 CLAUDE.md]
    I9 --> I11[#11 Templates]
    I11 --> I13[#13 SDLC Skills]

    I7 -.->|branch naming CEG-1| I3
    I7 -.->|branch naming CEG-1| I1
    I7 -.->|branch naming CEG-1| I4
    I7 -.->|branch naming CEG-1| I5
    I7 -.->|branch naming CEG-1| I6
    I10 -.->|commit format CEG-2| I3
    I10 -.->|commit format CEG-2| I1
    I10 -.->|commit format CEG-2| I4
    I10 -.->|commit format CEG-2| I5
    I10 -.->|commit format CEG-2| I6
    I10 -.->|commit format CEG-2| I7
    I10 -.->|commit format CEG-2| I12
    I3 -.->|CEG-3 self-referential| I3
    I4 -.->|output contract CEG-8| I5
```

---

## Per-Issue Dependency Charts

Each chart shows **all connections** for the focus node (highlighted):
solid arrows in = what it depends on; solid arrows out = what it unlocks;
dashed arrows = CEG enforcement gaps (direction shows enforcer → gap issue).

---

### #3 — CI + Multi-Layer Review

No preconditions. Absorbs #2 (CI Workflow). First issue in the chain — establishes CI and
the 3-layer review framework. Self-referential bootstrap exception: creates CI but cannot
itself pass CI (CEG-3). Mitigation: `scripts/gemini-review.sh` run locally. Layer 1 (Claude
self-review) is defined here but only becomes executable after #1 installs Claude Code.
Unlocks: #1 (DevContainer + mise).

```mermaid
graph TB
    I3[#3 CI + Multi-Layer Review]:::focus --> I1[#1 DevContainer + mise]
    I3 -.->|CEG-3 self-referential| I3
    I7[#7 lefthook] -.->|branch naming CEG-1| I3
    I10[#10 commitlint] -.->|commit format CEG-2| I3
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #2 — ~~closed — merged into #3~~

Issue #2 (CI Workflow) was merged into Issue #3 (Multi-Layer Review) to form a single
combined PR: **CI + Multi-Layer Review**. No separate chart — see #3.

---

### #1 — DevContainer + mise

Depends on: #3 (CI + Multi-Layer Review — must pass through the review framework #3
establishes). Unlocks: #4 (PE/CE Hook), #7 (lefthook). Activates Layer 1 (Claude
self-review) by installing Claude Code. Receives CEG-1 (#7) and CEG-2 (#10) — shipped
before branch naming and commit format were enforced.

```mermaid
graph TB
    I3[#3 CI + Multi-Layer Review] --> I1[#1 DevContainer + mise]:::focus
    I1 --> I4[#4 PE/CE Hook]
    I1 --> I7[#7 lefthook]
    I7[#7 lefthook] -.->|branch naming CEG-1| I1
    I10[#10 commitlint] -.->|commit format CEG-2| I1
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #4 — PE/CE Hook

Depends on: #1 (DevContainer + mise — Claude Code installed). Unlocks: #5, #6. Creates
CEG-8: defines the output contract #5 depends on. Receives CEG-1 (#7) and CEG-2 (#10).

```mermaid
graph TB
    I1[#1 DevContainer + mise] --> I4[#4 PE/CE Hook]:::focus
    I4 --> I5[#5 Work Tracker]
    I4 --> I6[#6 Agent Journal]
    I4 -.->|output contract CEG-8| I5
    I7[#7 lefthook] -.->|branch naming CEG-1| I4
    I10[#10 commitlint] -.->|commit format CEG-2| I4
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #5 — Work Tracker

Depends on: #4. No successors. Receives three inbound CEG arrows — the most of any
leaf node.

```mermaid
graph TB
    I4[#4 PE/CE Hook] --> I5[#5 Work Tracker]:::focus
    I4 -.->|output contract CEG-8| I5
    I7[#7 lefthook] -.->|branch naming CEG-1| I5
    I10[#10 commitlint] -.->|commit format CEG-2| I5
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #6 — Agent Journal

Depends on: #4. No successors. Receives CEG-1 (#7) and CEG-2 (#10).

```mermaid
graph TB
    I4[#4 PE/CE Hook] --> I6[#6 Agent Journal]:::focus
    I7[#7 lefthook] -.->|branch naming CEG-1| I6
    I10[#10 commitlint] -.->|commit format CEG-2| I6
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #7 — lefthook

Depends on: #1 (DevContainer + mise). Unlocks: #12. Creates CEG-1 pointing back at all
earlier issues (#3, #1) and the parallel branch (#4, #5, #6). Receives CEG-2 (#10) —
shipped before commit format was enforced.

```mermaid
graph TB
    I1[#1 DevContainer + mise] --> I7[#7 lefthook]:::focus
    I7 --> I12[#12 Branch Protection]
    I7 -.->|branch naming CEG-1| I3[#3 CI + Multi-Layer Review]
    I7 -.->|branch naming CEG-1| I1
    I7 -.->|branch naming CEG-1| I4[#4 PE/CE Hook]
    I7 -.->|branch naming CEG-1| I5[#5 Work Tracker]
    I7 -.->|branch naming CEG-1| I6[#6 Agent Journal]
    I10[#10 commitlint] -.->|commit format CEG-2| I7
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #12 — Branch Protection

Depends on: #7. Unlocks: #10. Receives CEG-2 (#10) — the one irreducible bootstrap
exception: this PR cannot itself be protected by branch protection.

```mermaid
graph TB
    I7[#7 lefthook] --> I12[#12 Branch Protection]:::focus
    I12 --> I10[#10 commitlint]
    I10[#10 commitlint] -.->|commit format CEG-2| I12
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #10 — commitlint

Depends on: #12. Unlocks: #8. Creates CEG-2 pointing back at all earlier issues —
the largest enforcement fan-out in the chain. No inbound CEG arrows.

```mermaid
graph TB
    I12[#12 Branch Protection] --> I10[#10 commitlint]:::focus
    I10 --> I8[#8 markdownlint]
    I10 -.->|commit format CEG-2| I3[#3 CI + Multi-Layer Review]
    I10 -.->|commit format CEG-2| I1[#1 DevContainer + mise]
    I10 -.->|commit format CEG-2| I4[#4 PE/CE Hook]
    I10 -.->|commit format CEG-2| I5[#5 Work Tracker]
    I10 -.->|commit format CEG-2| I6[#6 Agent Journal]
    I10 -.->|commit format CEG-2| I7[#7 lefthook]
    I10 -.->|commit format CEG-2| I12
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #8 — markdownlint

Depends on: #10. Unlocks: #9. No CEG arrows in or out — every issue from here onward
is fully protected.

```mermaid
graph TB
    I10[#10 commitlint] --> I8[#8 markdownlint]:::focus
    I8 --> I9[#9 CLAUDE.md]
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #9 — CLAUDE.md

Depends on: #8. Unlocks: #11. No CEG arrows in or out — the constitution arrives after
all enforcement is already active. It documents what exists, not what is intended.

```mermaid
graph TB
    I8[#8 markdownlint] --> I9[#9 CLAUDE.md]:::focus
    I9 --> I11[#11 Templates]
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #11 — Templates

Depends on: #9. Unlocks: #13. No CEG arrows. Fully enforced from day one.

```mermaid
graph TB
    I9[#9 CLAUDE.md] --> I11[#11 Templates]:::focus
    I11 --> I13[#13 SDLC Skills]
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #13 — SDLC Skills

Depends on: #11. No successors, no CEG arrows. The repo is fully operational at this
point — all 7 `adx:` skills available, every rule enforced.

```mermaid
graph TB
    I11[#11 Templates] --> I13[#13 SDLC Skills]:::focus
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

## CEG Condition Table

All 17 conditions. Severity: **High** (violates structural integrity), **Medium** (degrades
quality), **Low** (cosmetic/process).

| ID | Description | Severity | Affected Issues | Enforcer Issue | Fix |
|----|-------------|----------|-----------------|----------------|-----|
| CEG-1 | Branch naming convention not enforced during early issues | Medium | #3, #1, #4–#6 | #7 (lefthook) | B |
| CEG-2 | Commit message format not enforced during setup | High | #3, #1, #4–#7, #12 | #10 (commitlint) | C |
| CEG-3 | CI + Review PR cannot be reviewed by CI it creates — self-referential bootstrap exception | High | #3 | #3 (itself) | G |
| CEG-4 | ~~Gemini review self-referential~~ — merged into CEG-3 (same issue, same PR) | — | — | — | merged |
| CEG-5 | ~~3-layer review procedure absent when CI shipped~~ — resolved by absorption (#3 ships both CI and review simultaneously) | — | — | — | resolved |
| CEG-6 | Hook identity ambiguity: raw git hook vs Claude Code hook | Medium | #1 | #7 (lefthook) | E |
| CEG-7 | Hook coexistence: Claude Code hook must survive lefthook install | Medium | #7 | #7 (itself) | E |
| CEG-8 | PE/CE output contract undefined when metrics schema is authored | High | #4–#5 | #4 (PE/CE hook) | F |
| CEG-9 | Hook mechanism undefined at #3 (no hook system yet) | Low | #3 | #7 (lefthook) | — |
| CEG-10 | ~~CLAUDE.md not lintable until markdownlint~~ — resolved by reordering (#8 before #9) | — | — | — | resolved |
| CEG-11 | ~~Retroactive markdown cleanup~~ — resolved by reordering | — | — | — | resolved |
| CEG-12 | Skills framework unavailable when first hooks/skills are authored | Low | #1, #4–#6 | #13 (SDLC skills) | — |
| CEG-13 | Branch protection not active during repo setup | Medium | #3, #1, #4–#7 | #12 (branch protection) | — |
| CEG-14 | PR/issue templates unavailable for early issues | Low | #3, #1, #4–#10 | #11 (templates) | — |
| CEG-15 | Work tracker schema needs PE/CE output format before PE/CE exists | High | #5 | #4 (PE/CE hook) | F |
| CEG-16 | Agent journal hook needs lefthook git lifecycle before lefthook exists | Medium | #6 | #7 (lefthook) | — |
| CEG-17 | CLAUDE.md constitution not established during early issues | High | #3, #1, #4–#8 | #9 (CLAUDE.md) | — |

**Fix key:**
- **B** — Self-enforced branch naming AC
- **C** — Self-enforced commit format AC
- **E** — Claude Code hook identity/coexistence Deliverable
- **F** — PE/CE output contract Deliverable
- **G** — Manual human review AC (no CI bootstrap constraint)

---

## Pure Approach: Per-Issue Additions

The pure approach encodes every unenforced rule directly into the affected issue as a
Deliverable item or Acceptance Criterion. Issues become self-contained constitutions.
No external seed file (e.g., CLAUDE.md) is required.

Below is the exact text to add to each issue. These are ready for human review before
being applied.

---

### Issue #2 — ~~closed — merged into #3~~

No per-issue additions needed. Deliverables absorbed into Issue #3.

---

### Issue #3 — CI + Multi-Layer Review

**Add to Deliverables:**

```
- Gemini review logic extracted to `scripts/gemini-review.sh` — callable locally and from CI.
  Agents run this script directly before submitting the PR as the layer-2 review substitute.
- Multi-layer review procedure established: Layer 1 (Claude self-review via `/review`),
  Layer 2 (PAL cross-model review), Layer 3 (Gemini CI review). Layer 1 is defined here
  but only becomes executable after #1 installs Claude Code. Layers 2 and 3 are active
  from this PR onward.
- Note: Hook mechanism (CEG-9) does not apply — no hook system exists yet.
  Hooks begin in #1 (Claude Code hook) and are formalized in #7 (lefthook).
```

**Add to Acceptance Criteria:**

```
- [ ] Branch name follows `type/issue-N-short-description` format
      (self-enforced; automated enforcement arrives in #7)
- [ ] All commits follow `type(#N): message` format
      (self-enforced; automated enforcement arrives in #10)
- [ ] `scripts/gemini-review.sh` run locally before PR submission
      (no CI yet — self-referential bootstrap exception; CEG-3)
- [ ] PR reviewed manually by a human as supplement to local Gemini review
```

---

### Issue #1 — DevContainer + mise

**Add to Deliverables:**

```
- Claude self-review is implemented as a **Claude Code hook** (`.claude/hooks/`) — not a raw
  git hook. It is independent of lefthook and survives lefthook installation in #7.
- Layer 1 (Claude self-review) becomes active from this PR onward — Claude Code is now
  installed and the review framework from #3 is executable.
```

**Add to Acceptance Criteria:**

```
- [ ] Branch name follows `type/issue-N-short-description` format
      (self-enforced; automated enforcement arrives in #7)
- [ ] All commits follow `type(#N): message` format
      (self-enforced; automated enforcement arrives in #10)
- [ ] Layer 1: `/review` self-review output posted as PR comment
- [ ] Layer 2: PAL cross-model review output posted as PR comment
- [ ] Layer 3: CI Gemini review passes
```

---

### Issue #4 — PE/CE Coaching Hook

**Add to Deliverables:**

```
- Define and document the PE/CE score output contract consumed by Issue #5's metrics schema:
  `pe_score` (int 0–100), `ce_score` (int 0–100), `pe_recommendations` (text),
  `ce_recommendations` (text), `lessons_learned` (JSON array of strings).
```

**Add to Acceptance Criteria:**

```
- [ ] Branch name follows `type/issue-N-short-description` format
      (self-enforced; automated enforcement arrives in #7)
- [ ] All commits follow `type(#N): message` format
      (self-enforced; automated enforcement arrives in #10)
```

---

### Issue #5 — Work Tracker / Metrics DB

**Add to Acceptance Criteria:**

```
- [ ] All commits follow `type(#N): message` format
      (self-enforced; automated enforcement arrives in #10)
```

---

### Issue #6 — Agent Journal

**Add to Acceptance Criteria:**

```
- [ ] All commits follow `type(#N): message` format
      (self-enforced; automated enforcement arrives in #10)
```

---

### Issue #7 — lefthook

**Add to Deliverables:**

```
- Verify the existing Claude Code self-review hook (from #1) continues to fire after lefthook
  is installed. Document execution order: Claude Code hooks (agent layer) and lefthook hooks
  (git layer) run independently and complement each other.
```

**Add to Acceptance Criteria:**

```
- [ ] All commits follow `type(#N): message` format
      (self-enforced; automated enforcement arrives in #10)
```

---

### Issue #8 — markdownlint

**Add to Acceptance Criteria:**

```
- [ ] All commits follow `type(#N): message` format
      (self-enforced; automated enforcement arrives in #10)
```

---

### Issue #9 — CLAUDE.md Base Constitution

**Add to Acceptance Criteria:**

```
- [ ] All commits follow `type(#N): message` format
      (self-enforced; automated enforcement arrives in #10)
```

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
