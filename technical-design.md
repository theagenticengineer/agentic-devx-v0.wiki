# Technical Design: Agentic DevX

## Status

Draft. This document is the constitution of the `agentic-devx` repo — the shared SDLC scaffold that all Agentic Engineer projects inherit.

## Purpose

Provide a complete, tech-stack agnostic development environment that gives any project the full Agentic SDLC from day one. A developer clones the project, opens it in a DevContainer-capable editor, and immediately has: agent tooling, multi-layer code review, prompt/context engineering coaching, metrics tracking, quality gates, and structured workflows.

No project should bootstrap its own SDLC. That infrastructure is extracted here, once, and inherited everywhere.

---

## Design Principles

### 1. Tech-Stack Agnostic

Nothing in this repo assumes Ruby, TypeScript, Python, or any specific language. Language-specific tools (RuboCop, ESLint, pytest) are the project's responsibility. The DevContainer provides the universal layer: mise, lefthook, markdownlint, commitlint, Claude Code, Graphite.

### 2. `mise` is the Universal Layer

| Concern | Traditional | mise |
|---------|------------|------|
| Runtime management | nvm, rbenv, pyenv | `mise install` — one tool for all runtimes |
| Task runner | npx, rake, make | `mise run` — universal task API |
| Tool installer | brew, apt, npm -g | `mise use` — declarative, version-pinned |
| Config file | `.nvmrc` + `.ruby-version` + `pyproject.toml` | `.mise.toml` — single source of truth |

### 3. Separation of Concerns: SDLC vs. App

The DevContainer owns SDLC infrastructure. App infrastructure (databases, caches, message queues) belongs to the project via its own `docker-compose.yml`. The DevContainer's `devcontainer.json` merges both via `dockerComposeFile` array.

| Owned by DevContainer (SDLC) | Owned by Project (App) |
|-------------------------------|----------------------|
| Claude Code, Graphite CLI, gh CLI | PostgreSQL, Redis, Elasticsearch |
| mise, lefthook, markdownlint, commitlint | Language runtimes (Ruby, Node, Python) |
| Claude Code hooks (PE/CE, metrics, journal) | App-specific quality gates (RuboCop, ESLint) |
| Base CLAUDE.md, issue/PR templates | Project CLAUDE.md, workspace CLAUDE.md files |
| Base CI workflow (Gemini review) | Extended CI (app tests, app linters, SARIF) |
| SDLC skills (`adx:` prefix) | Workspace skills (`mn:`, `bk:`, etc.) |

### 4. Self-Dependency Extraction Principle

An issue must never depend on infrastructure that IS its own deliverable. When that happens, extract the dependency as a separate issue. Stack the PRs with Graphite.

### 5. Progressive CI Enforcement

The bootstrap issue (#1) delivers all enforcement tools in a single PR. After #1 merges, every quality gate is active. Subsequent PRs (#4, #5, #6, #13) are fully enforced from the start.

```
PR #1:  Bootstrap — all enforcement tools self-validate via 19-step choreography
        (CI, DevContainer, lefthook, commitlint, markdownlint, CLAUDE.md,
        templates, repo settings, 4 skills, multi-layer review)
PR #4:  + PE/CE coaching on every prompt
PR #5:  + metrics tracking (pe/ce scores always populated)
PR #6:  + agent journal (captures Aha! moments)
PR #13: + 3 remaining SDLC skills (troubleshoot, add-dep, recover-rebase)
```

---

## Component Inventory

### Bootstrap (#1)

**Absorbs:** #2 (CI), #3 (Multi-Layer Review), #7 (lefthook), #8 (markdownlint), #9 (CLAUDE.md), #10 (commitlint), #11 (templates), #12 (repo settings), and 4 skills from #13 (`create-issue`, `worktree`, `review-pr`, `post-merge`).

**Delivers:**

- **DevContainer** — mise, Claude Code, Graphite CLI, gh CLI
- **CI** — `scripts/ci-review.sh` + `.github/workflows/ci-review.yml` (Gemini review)
- **Multi-layer review** — Claude self-review (layer 1), PAL cross-model (layer 2), Gemini CI (layer 3)
- **lefthook** — pre-commit, commit-msg, post-checkout hooks
- **Branch naming** — `type/issue-N-desc` validated on checkout
- **commitlint** — `type(#N): message` enforced on commit
- **markdownlint + mdformat** — markdown quality gates
- **CLAUDE.md** — base constitution with enforceable rules
- **Templates** — issue + PR templates
- **Repo settings** — squash-only merge, branch protection (activates after merge)
- **4 skills** — `/adx:create-issue`, `/adx:worktree`, `/adx:review-pr`, `/adx:post-merge`

**19-step choreography** resolves 14 of 17 chicken-and-egg conditions. See [[Chicken-and-Egg|chicken-and-egg]] for details.

### Claude Code Hooks (#4, #5, #6)

Three hooks that fire during agent interactions. All tech-stack agnostic.

**#4: PE/CE Coach (Subconscious Machine Hook)**
- Fires: after each prompt submission
- Scores PE (16 techniques) and CE (15 techniques), 0-100
- Generates recommendations, stores lesson-learned entries
- Defines output contract consumed by #5 (CEG-8/CEG-15 mitigation)
- PRECONDITIONS: #1

**#5: Work Tracker (Metrics Database)**
- Fires: after each agent interaction
- `.claude/metrics.db` (SQLite) with 29-field schema
- PE/CE scores always populated (no nullable fields)
- PRECONDITIONS: #4

**#6: Agent Journal**
- Fires: on noteworthy moments (insights, reversals, unexpected outcomes)
- Journal entries: `id`, `content`, `type`, `session_id`, `wave`, `status`, `timestamp`
- PE/CE Coach lesson-learned patterns flag journal entries
- `triage-text.sh` for subagent self-triage
- PRECONDITIONS: #4

### Remaining Skills (#13)

3 convenience skills not needed during bootstrap:

| Skill | Purpose |
|-------|---------|
| `/adx:troubleshoot` | Generic service/auth checks |
| `/adx:add-dep` | Generic dependency routing |
| `/adx:recover-rebase` | Rebase recovery |

PRECONDITIONS: #1

---

## Dependency Graph

```
#1 (Bootstrap) → #4 (PE/CE Hook) → #5 (Work Tracker)
                                  → #6 (Agent Journal)
#1 (Bootstrap) → #13 (Remaining 3 Skills)
```

**Graphite stacks:**

```
Stack A (main track):
  #1 → #4 → #5
            → #6 (parallel from #4)

Stack B (skills — parallel from #1):
  #1 → #13
```

---

## Issue List

| Issue | Title | Preconditions | Status |
|-------|-------|---------------|--------|
| #1 | Bootstrap (DevContainer + CI + Review + Git Workflows + Repo Settings + Markdown Tooling + CLAUDE.md + Templates + 4 Skills) | Bare repo | Active |
| #2 | ~~CI workflow~~ | — | Absorbed into #1 |
| #3 | ~~Multi-layer review~~ | — | Absorbed into #1 |
| #4 | PE/CE Coach Hook | #1 | Active |
| #5 | Work Tracker Hook (Metrics Database) | #4 | Active |
| #6 | Agent Journal Hook | #4 | Active |
| #7 | ~~lefthook + branch naming~~ | — | Absorbed into #1 |
| #8 | ~~markdownlint + mdformat~~ | — | Absorbed into #1 |
| #9 | ~~CLAUDE.md base constitution~~ | — | Absorbed into #1 |
| #10 | ~~Conventional commits~~ | — | Absorbed into #1 |
| #11 | ~~Issue + PR templates~~ | — | Absorbed into #1 |
| #12 | ~~GitHub repo settings~~ | — | Absorbed into #1 |
| #13 | SDLC Skills v1 (remaining 3 `adx:` skills) | #1 | Active |

**5 active issues, 8 absorbed.**

---

## Acceptance Criteria (Repo-Level)

The repo is "operational" when:

1. `devcontainer build` succeeds
2. `claude --version`, `gt --help`, `mise --version` pass inside container
3. markdownlint and commitlint pass
4. Claude self-review fires before commits (layer 1)
5. Gemini review runs in CI (layer 3)
6. PE/CE coaching scores every prompt
7. Metrics DB records every interaction
8. Agent journal captures insights
9. lefthook runs all hooks on git lifecycle events
10. CLAUDE.md passes markdownlint
11. Branch protection blocks direct pushes to `main`
12. All 7 `/adx:*` skills are functional
13. A project can clone this, add a `docker-compose.yml`, and have the full SDLC active
