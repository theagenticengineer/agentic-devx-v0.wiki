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
    I1[#1 CI Workflow] --> I2[#2 DevContainer]
    I2 --> I3[#3 3-Layer Review]
    I2 --> I4[#4 PE/CE Hook]
    I4 --> I5[#5 Work Tracker]
    I4 --> I6[#6 Agent Journal]
    I3 --> I7[#7 lefthook]
    I7 --> I12[#12 Branch Protection]
    I12 --> I10[#10 commitlint]
    I10 --> I8[#8 markdownlint]
    I8 --> I9[#9 CLAUDE.md]
    I8 --> I11[#11 Templates]
    I9 --> I13[#13 SDLC Skills]

    I7 -.->|branch naming CEG-1| I1
    I7 -.->|branch naming CEG-1| I2
    I7 -.->|branch naming CEG-1| I3
    I7 -.->|branch naming CEG-1| I4
    I7 -.->|branch naming CEG-1| I5
    I7 -.->|branch naming CEG-1| I6
    I10 -.->|commit format CEG-2| I1
    I10 -.->|commit format CEG-2| I2
    I10 -.->|commit format CEG-2| I3
    I10 -.->|commit format CEG-2| I4
    I10 -.->|commit format CEG-2| I5
    I10 -.->|commit format CEG-2| I6
    I10 -.->|commit format CEG-2| I7
    I10 -.->|commit format CEG-2| I12
    I1 -.->|CEG-3 self-referential| I1
    I3 -.->|Claude self-review CEG-5| I1
    I3 -.->|Claude self-review CEG-5| I2
    I4 -.->|output contract CEG-8| I5
```

---

## Per-Issue Dependency Charts

Each chart shows **all connections** for the focus node (highlighted):
solid arrows in = what it depends on; solid arrows out = what it unlocks;
dashed arrows = CEG enforcement gaps (direction shows enforcer → gap issue).

---

### #1 — CI Workflow

No preconditions. Unlocks: #2 (DevContainer). Self-referential bootstrap exception: creates
CI but cannot itself pass CI. Mitigation: `scripts/gemini-review.sh` run locally. Three
enforcers arrive later with CEG gaps pointing back here.

```mermaid
graph TB
    I1[#1 CI Workflow]:::focus --> I2[#2 DevContainer]
    I1 -.->|CEG-3 self-referential| I1
    I3[#3 3-Layer Review] -.->|Claude self-review CEG-5| I1
    I7[#7 lefthook] -.->|branch naming CEG-1| I1
    I10[#10 commitlint] -.->|commit format CEG-2| I1
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #2 — DevContainer

Depends on: #1 (CI Workflow). CI exists — this PR gets real Gemini review from day one.
Unlocks both the review track (#3) and the hooks track (#4). Receives CEG-1, CEG-2, CEG-5
from later enforcers.

```mermaid
graph TB
    I1[#1 CI Workflow] --> I2[#2 DevContainer]:::focus
    I2 --> I3[#3 3-Layer Review]
    I2 --> I4[#4 PE/CE Hook]
    I3[#3 3-Layer Review] -.->|Claude self-review CEG-5| I2
    I7[#7 lefthook] -.->|branch naming CEG-1| I2
    I10[#10 commitlint] -.->|commit format CEG-2| I2
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #3 — 3-Layer Review

Depends on: #2. Unlocks: #7. Creates CEG-5 pointing back at #1 and #2.
Receives CEG-1 (#7) and CEG-2 (#10) — shipped before branch naming and commit format
were enforced.

```mermaid
graph TB
    I2[#2 DevContainer] --> I3[#3 3-Layer Review]:::focus
    I3 --> I7[#7 lefthook]
    I3 -.->|Claude self-review CEG-5| I1[#1 CI Workflow]
    I3 -.->|Claude self-review CEG-5| I2
    I7[#7 lefthook] -.->|branch naming CEG-1| I3
    I10[#10 commitlint] -.->|commit format CEG-2| I3
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #4 — PE/CE Hook

Depends on: #2 (DevContainer, parallel track). Unlocks: #5, #6. Creates CEG-8: defines
the output contract #5 depends on. Receives CEG-1 (#7) and CEG-2 (#10).

```mermaid
graph TB
    I2[#2 DevContainer] --> I4[#4 PE/CE Hook]:::focus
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

Depends on: #3. Unlocks: #12. Creates CEG-1 pointing back at all six earlier issues.
Receives CEG-2 (#10) — shipped before commit format was enforced.

```mermaid
graph TB
    I3[#3 3-Layer Review] --> I7[#7 lefthook]:::focus
    I7 --> I12[#12 Branch Protection]
    I7 -.->|branch naming CEG-1| I1[#1 CI Workflow]
    I7 -.->|branch naming CEG-1| I2[#2 DevContainer]
    I7 -.->|branch naming CEG-1| I3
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

Depends on: #12. Unlocks: #8. Creates CEG-2 pointing back at all eight earlier issues —
the largest enforcement fan-out in the chain. No inbound CEG arrows.

```mermaid
graph TB
    I12[#12 Branch Protection] --> I10[#10 commitlint]:::focus
    I10 --> I8[#8 markdownlint]
    I10 -.->|commit format CEG-2| I1[#1 CI Workflow]
    I10 -.->|commit format CEG-2| I2[#2 DevContainer]
    I10 -.->|commit format CEG-2| I3[#3 3-Layer Review]
    I10 -.->|commit format CEG-2| I4[#4 PE/CE Hook]
    I10 -.->|commit format CEG-2| I5[#5 Work Tracker]
    I10 -.->|commit format CEG-2| I6[#6 Agent Journal]
    I10 -.->|commit format CEG-2| I7[#7 lefthook]
    I10 -.->|commit format CEG-2| I12
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #8 — markdownlint

Depends on: #10. Unlocks: #9, #11. No CEG arrows in or out — every issue from here onward
is fully protected.

```mermaid
graph TB
    I10[#10 commitlint] --> I8[#8 markdownlint]:::focus
    I8 --> I9[#9 CLAUDE.md]
    I8 --> I11[#11 Templates]
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #9 — CLAUDE.md

Depends on: #8. Unlocks: #13. No CEG arrows in or out — the constitution arrives after
all enforcement is already active. It documents what exists, not what is intended.

```mermaid
graph TB
    I8[#8 markdownlint] --> I9[#9 CLAUDE.md]:::focus
    I9 --> I13[#13 SDLC Skills]
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #11 — Templates

Depends on: #8. No successors, no CEG arrows. Fully enforced from day one.

```mermaid
graph TB
    I8[#8 markdownlint] --> I11[#11 Templates]:::focus
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

### #13 — SDLC Skills

Depends on: #9. No successors, no CEG arrows. The repo is fully operational at this
point — all 7 `adx:` skills available, every rule enforced.

```mermaid
graph TB
    I9[#9 CLAUDE.md] --> I13[#13 SDLC Skills]:::focus
    classDef focus fill:#ffec99,stroke:#d4a800,font-weight:bold
```

---

## CEG Condition Table

All 17 conditions. Severity: **High** (violates structural integrity), **Medium** (degrades
quality), **Low** (cosmetic/process).

| ID | Description | Severity | Affected Issues | Enforcer Issue | Fix |
|----|-------------|----------|-----------------|----------------|-----|
| CEG-1 | Branch naming convention not enforced during early issues | Medium | #1–#6 | #7 (lefthook) | B |
| CEG-2 | Commit message format not enforced during setup | High | #1–#7, #12 | #10 (commitlint) | C |
| CEG-3 | CI Workflow PR cannot be reviewed by CI it creates — self-referential bootstrap exception | High | #1 | #1 (itself) | G |
| CEG-4 | ~~Gemini review self-referential~~ — merged into CEG-3 (same issue, same PR) | — | — | — | merged |
| CEG-5 | Claude self-review hook absent for earliest PRs | Medium | #1–#2 | #3 (Claude hook) | — |
| CEG-6 | Hook identity ambiguity: raw git hook vs Claude Code hook | Medium | #3 | #7 (lefthook) | E |
| CEG-7 | Hook coexistence: Claude Code hook must survive lefthook install | Medium | #7 | #7 (itself) | E |
| CEG-8 | PE/CE output contract undefined when metrics schema is authored | High | #4–#5 | #4 (PE/CE hook) | F |
| CEG-9 | Hook mechanism for #1 undefined (no hook system yet) | Low | #1 | #7 (lefthook) | — |
| CEG-10 | ~~CLAUDE.md not lintable until markdownlint~~ — resolved by reordering (#8 before #9) | — | — | — | resolved |
| CEG-11 | ~~Retroactive markdown cleanup~~ — resolved by reordering | — | — | — | resolved |
| CEG-12 | Skills framework unavailable when first hooks/skills are authored | Low | #3–#6 | #13 (SDLC skills) | — |
| CEG-13 | Branch protection not active during repo setup | Medium | #1–#7 | #12 (branch protection) | — |
| CEG-14 | PR/issue templates unavailable for early issues | Low | #1–#10 | #11 (templates) | — |
| CEG-15 | Work tracker schema needs PE/CE output format before PE/CE exists | High | #5 | #4 (PE/CE hook) | F |
| CEG-16 | Agent journal hook needs lefthook git lifecycle before lefthook exists | Medium | #6 | #7 (lefthook) | — |
| CEG-17 | CLAUDE.md constitution not established during early issues | High | #1–#8 | #9 (CLAUDE.md) | — |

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

### Issue #1 — CI Workflow

**Add to Deliverables:**

```
- Gemini review logic extracted to `scripts/gemini-review.sh` — callable locally and from CI.
  Agents run this script directly before submitting the PR as the layer-2 review substitute.
- Note: Hook mechanism (CEG-9) does not apply — no hook system exists yet.
  Hooks begin in #3 (Claude Code hook) and are formalized in #7 (lefthook).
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

### Issue #2 — DevContainer

**Add to Acceptance Criteria:**

```
- [ ] Branch name follows `type/issue-N-short-description` format
      (self-enforced; automated enforcement arrives in #7)
- [ ] All commits follow `type(#N): message` format
      (self-enforced; automated enforcement arrives in #10)
- [ ] CI Gemini review passes (CI exists from #1 — first PR with real remote review)
```

---

### Issue #3 — Claude Self-Review Hook

**Add to Deliverables:**

```
- Claude self-review is implemented as a **Claude Code hook** (`.claude/hooks/`) — not a raw
  git hook. It is independent of lefthook and survives lefthook installation in #7.
```

**Add to Acceptance Criteria:**

```
- [ ] Branch name follows `type/issue-N-short-description` format
      (self-enforced; automated enforcement arrives in #7)
- [ ] All commits follow `type(#N): message` format
      (self-enforced; automated enforcement arrives in #10)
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
- Verify the existing Claude Code self-review hook (from #3) continues to fire after lefthook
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
