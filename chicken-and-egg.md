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
graph LR
    I1[#1 DevContainer] --> I2[#2 Gemini Review]
    I2 --> I3[#3 Claude Hook]
    I3 --> I4[#4 PE/CE Hook]
    I4 --> I5[#5 Work Tracker]
    I5 --> I6[#6 Agent Journal]
    I6 --> I7[#7 lefthook]
    I7 --> I8[#8 markdownlint]
    I8 --> I9[#9 CLAUDE.md]
    I9 --> I10[#10 commitlint]
    I10 --> I11[#11 Templates]
    I11 --> I12[#12 Branch Protection]
    I12 --> I13[#13 SDLC Skills]

    I7 -.->|enforces branch naming CEG-1| I1
    I7 -.->|enforces branch naming CEG-1| I2
    I7 -.->|enforces branch naming CEG-1| I3
    I7 -.->|enforces branch naming CEG-1| I4
    I7 -.->|enforces branch naming CEG-1| I5
    I7 -.->|enforces branch naming CEG-1| I6
    I10 -.->|enforces commit format CEG-2| I1
    I10 -.->|enforces commit format CEG-2| I2
    I10 -.->|enforces commit format CEG-2| I3
    I10 -.->|enforces commit format CEG-2| I4
    I10 -.->|enforces commit format CEG-2| I5
    I10 -.->|enforces commit format CEG-2| I6
    I10 -.->|enforces commit format CEG-2| I7
    I10 -.->|enforces commit format CEG-2| I8
    I10 -.->|enforces commit format CEG-2| I9
    I2 -.->|automated review CEG-3| I1
    I3 -.->|Claude self-review CEG-5| I1
    I3 -.->|Claude self-review CEG-5| I2
    I8 -.->|markdown lint CEG-10| I1
    I8 -.->|markdown lint CEG-10| I9
    I4 -.->|output contract CEG-8| I5
```

---

## CEG Condition Table

All 17 conditions. Severity: **High** (violates structural integrity), **Medium** (degrades
quality), **Low** (cosmetic/process).

| ID | Description | Severity | Affected Issues | Enforcer Issue | Fix |
|----|-------------|----------|-----------------|----------------|-----|
| CEG-1 | Branch naming convention not enforced during early issues | Medium | #1–#6 | #7 (lefthook) | B |
| CEG-2 | Commit message format not enforced during setup | High | #1–#9 | #10 (commitlint) | C |
| CEG-3 | No automated PR review for the very first PR | High | #1 | #2 (Gemini workflow) | G |
| CEG-4 | Gemini review workflow is self-referential when installed | Medium | #2 | #2 (itself) | G |
| CEG-5 | Claude self-review hook absent for earliest PRs | Medium | #1–#2 | #3 (Claude hook) | — |
| CEG-6 | Hook identity ambiguity: raw git hook vs Claude Code hook | Medium | #3 | #7 (lefthook) | E |
| CEG-7 | Hook coexistence: Claude Code hook must survive lefthook install | Medium | #7 | #7 (itself) | E |
| CEG-8 | PE/CE output contract undefined when metrics schema is authored | High | #4–#5 | #4 (PE/CE hook) | F |
| CEG-9 | Hook mechanism for #1 undefined (no hook system yet) | Low | #1 | #7 (lefthook) | — |
| CEG-10 | CLAUDE.md not lintable until markdownlint arrives in #8 | Low | #1–#7 | #8 (markdownlint) | D |
| CEG-11 | Retroactive markdown cleanup not in #8's original scope | Medium | #8 | #8 (itself) | D |
| CEG-12 | Skills framework unavailable when first hooks/skills are authored | Low | #3–#6 | #13 (SDLC skills) | — |
| CEG-13 | Branch protection not active during repo setup | Medium | #1–#11 | #12 (branch protection) | — |
| CEG-14 | PR/issue templates unavailable for early issues | Low | #1–#10 | #11 (templates) | — |
| CEG-15 | Work tracker schema needs PE/CE output format before PE/CE exists | High | #5 | #4 (PE/CE hook) | F |
| CEG-16 | Agent journal hook needs lefthook git lifecycle before lefthook exists | Medium | #6 | #7 (lefthook) | — |
| CEG-17 | CLAUDE.md constitution not established during early issues | High | #1–#8 | #9 (CLAUDE.md) | — |

**Fix key:**
- **B** — Self-enforced branch naming AC
- **C** — Self-enforced commit format AC
- **D** — Retroactive markdownlint cleanup AC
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

### Issue #1 — DevContainer

**Add to Deliverables:**

```
- Note: Hook mechanism (CEG-9) does not apply to this issue — no hook system exists yet.
  Hooks begin in #3 (Claude Code hook) and formalized in #7 (lefthook).
```

**Add to Acceptance Criteria:**

```
- [ ] Branch name follows `type/issue-N-short-description` format
      (self-enforced; automated enforcement arrives in #7)
- [ ] All commits follow `type(#N): message` format
      (self-enforced; automated enforcement arrives in #10)
- [ ] PR reviewed manually by a human (no CI or automated review exists yet — bootstrap constraint)
```

---

### Issue #2 — Gemini Cross-Model Review

**Add to Acceptance Criteria:**

```
- [ ] Branch name follows `type/issue-N-short-description` format
      (self-enforced; automated enforcement arrives in #7)
- [ ] All commits follow `type(#N): message` format
      (self-enforced; automated enforcement arrives in #10)
- [ ] Gemini review is self-referential for this PR (reviews the workflow that creates it).
      Manual human review required as supplement.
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
- [ ] All pre-existing .md files in the repo pass markdownlint after this PR merges
      (fix any violations as part of this issue's scope)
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
