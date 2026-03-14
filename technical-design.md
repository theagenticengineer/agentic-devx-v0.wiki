# Technical Design: Agentic DevX

## Status

Draft. This document is the constitution of the `agentic-devx` repo — the shared SDLC scaffold that all Agentic Engineer projects inherit.

## Purpose

Provide a complete, tech-stack agnostic development environment that gives any project the full 7-layer Agentic SDLC from day one. A developer clones the project, opens it in a DevContainer-capable editor, and immediately has: agent tooling, multi-layer code review, prompt/context engineering coaching, metrics tracking, quality gates, and structured workflows.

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
| 7 SDLC skills (`adx:` prefix) | Workspace skills (`mn:`, `bk:`, etc.) |

### 4. Self-Dependency Extraction Principle

An issue must never depend on infrastructure that IS its own deliverable. When that happens, extract the dependency as a separate issue. Stack the PRs with Graphite. The parent merges only after the full stack is approved.

This principle is why this repo exists — it extracts the SDLC bootstrap from every project that needs it.

### 5. Progressive CI Enforcement

Each issue both installs locally AND updates CI. The enforcement layer grows with each merged PR:

```
PR #1:  bootstrap exception — no CI yet; agent runs scripts/gemini-review.sh locally as mitigation
PR #2:  + DevContainer; CI active — Gemini review in CI from the first real PR (layers 2+3)
PR #3:  + Claude self-review hook (all 3 review layers active)
PR #4:  + PE/CE coaching on every prompt
PR #5:  + metrics tracking (pe/ce scores always populated)
PR #6:  + agent journal (captures Aha! moments)
PR #7:  + lefthook wires layers 1+2 as pre-commit + branch name check
PR #12: branch protection active (no direct pushes, PR + CI required)
PR #10: + commitlint (commit-msg hook — all subsequent commits enforced)
PR #8:  + markdownlint
PR #9:  + CLAUDE.md linted
PR #11: + templates linted
PR #13: + local /adx:review-pr skill
```

---

## Component Inventory

### Layer 0: CI (DC-Issue #1)

**GitHub Actions base workflow.** The first thing to exist — CI must precede the DevContainer
so every subsequent PR has real enforcement. Gemini review logic is extracted to
`scripts/gemini-review.sh` so agents can run it locally independent of CI.

**Files:**
- `.github/workflows/ci.yml` — runs on every PR; calls `scripts/gemini-review.sh`
- `scripts/gemini-review.sh` — Gemini API review of the diff; runnable locally and in CI
- GitHub secret: `GEMINI_API_KEY` (free tier sufficient)

**Bootstrap exception:** This PR has no CI to pass — it creates CI. Mitigation: agent runs
`scripts/gemini-review.sh` locally before submitting the PR.

**Implementation reference:** `theagenticengineer/theagenticengineer-book/.github/workflows/ai-review.yml` — diff hash dedup, idempotent comment updates

### Layer 1: Platform (DC-Issue #2)

**DevContainer + mise.** The foundation every development tool builds on. Depends on
DC-Issue #1 so this PR has real CI from day one.

**Files:**
- `.devcontainer/devcontainer.json` — minimal base image (Debian bookworm), gh CLI feature, `dockerComposeFile` array for merging with project compose files
- `.devcontainer/install-tools.sh` — installs mise, Claude Code, Graphite CLI
- `.devcontainer/link-claude-config.sh` — mounts host `~/.claude`, `~/.config/gh`, `~/.config/graphite` into container
- `.devcontainer/check-auth.sh` — validates Claude, gh, Graphite auth on container start
- `.mise.toml` — pins Node version (for markdownlint, commitlint)

**Implementation reference:** Adapt from `/Users/fabio/workspace/ebooks/the-agentic-engineer/.devcontainer/`

### Layer 2: Multi-Layer Review Framework (DC-Issue #3)

**Three review layers, fail-fast chain.**

| Layer | What | When | Dependency |
|-------|------|------|------------|
| 1 | Claude self-review | Pre-commit (Claude Code hook) | Claude Code (DC-Issue #2) |
| 2 | Cross-model review | CI: Gemini API. Local: PAL MCP via lefthook (DC-Issue #7) | DC-Issue #1 (CI), DC-Issue #7 (lefthook) |
| 3 | CI automated checks | GitHub Actions on PR | DC-Issue #1 |

**Extension point:** Projects insert tech-specific quality gates between layers. A Rails project adds RuboCop, Slim Lint, Brakeman between layer 1 and layer 2.

**Note:** Layer 2 local execution depends on lefthook (DC-Issue #7). Until then, cross-model review runs only in CI. Layer 1 (Claude self-review) works immediately.

### Layer 3: Claude Code Hooks (DC-Issues #4, #5, #6)

Three hooks that fire during agent interactions. All tech-stack agnostic.

**DC-Issue #4: PE/CE Coach (Subconscious Machine Hook)**
- Fires: after each prompt submission
- Scores PE (clarity, specificity, instruction completeness) using 16 techniques
- Scores CE (context relevance, window efficiency, background noise) using 15 techniques
- Generates recommendations, stores lesson-learned entries
- PRECONDITIONS: DC-Issue #2 (DevContainer — Claude Code installed; hooks run in the container environment)

**DC-Issue #5: Work Tracker (Metrics Database)**
- Fires: after each agent interaction
- Creates `.claude/metrics.db` (SQLite) with 29-field schema
- Fields: session_id, prompt_content, pe_score, ce_score, pe/ce_recommendations, model_used, input/output tokens, estimated_cost_usd, tool_calls, files_read/modified, git_diff_lines, tests_passed, context_window_pct_used, wave, feature_area, task_type, outcome_quality
- PRECONDITIONS: DC-Issue #4 (PE/CE scores must be populated — no nullable fields)

**DC-Issue #6: Agent Journal**
- Fires: post-tool or post-response when the agent surfaces something unexpected, reverses a decision, or produces a better outcome than anticipated
- Journal entries: `id`, `content`, `type` (insight/reflection/reversal), `session_id`, `wave`, `status` (raw/drafted/published), `timestamp`
- PE/CE Coach feeds this: lesson-learned patterns flag journal entries
- Subagent self-triage: agents pipe output through `triage-text.sh` so insights inside subagents are captured
- PRECONDITIONS: DC-Issue #4 (PE/CE Coach provides lesson-learned feeds)
- Implementation reference: Adapt `triage-quotes.sh` from `/Users/fabio/workspace/ebooks/the-agentic-engineer/.claude/hooks/triage-quotes.sh`

### Layer 4: Git Hooks + Conventions (DC-Issues #7, #8, #10)

**DC-Issue #7: lefthook + branch naming convention**
- Install lefthook via mise (`mise use lefthook`)
- `lefthook.yml` with post-checkout, pre-commit, commit-msg sections
- Wire Claude self-review (layer 1) and cross-model review via PAL MCP (layer 2) as pre-commit hooks
- Post-checkout hook: branch name validation (`type/issue-N-desc`)
- CI update: branch name validation step
- PRECONDITIONS: DC-Issue #3 (multi-layer review framework exists to wire)

**DC-Issue #8: Markdown tooling (markdownlint + mdformat)**
- Install markdownlint-cli2 via mise/Node
- `.markdownlint.json` (100-char line limit)
- Install mdformat, `.mdformat.toml`
- Pre-commit hook via lefthook: lint + autoformat markdown
- CI update: markdownlint step
- mise task: `mise run lint:md`
- PRECONDITIONS: DC-Issue #10 (conventional commits enforced — markdownlint adds the next quality gate)

**DC-Issue #10: Conventional commits**
- Install commitlint via mise/Node
- Commit format: `type(#N): message`
- Commit-msg hook via lefthook
- CI update: commitlint step
- mise task: `mise run lint:commits`
- PRECONDITIONS: DC-Issue #12 (branch protection active — all subsequent commits are enforced)

### Layer 5: Constitution + Templates (DC-Issues #9, #11, #12)

**DC-Issue #9: CLAUDE.md base constitution**

The rules every project inherits:

- **Self-dependency extraction principle** — extract dependencies as separate issues
- **Branch naming:** `type/issue-N-short-description`
- **Commit format:** `type(#N): message\n\ndescription`
- **VCS rule:** Graphite only, no raw git CLI
- **Stacking rule:** sequential deps → stack, parallel deps → trunk
- **One PR per issue** — no bundling
- **Blocker-interrupt rule** — if blocked, extract and pivot
- **Evidence-backed dismissals** — never dismiss a tool finding without evidence
- **Model routing:** Opus for synthesis/architecture, Sonnet for coding/adaptation, Haiku for mechanical config

PRECONDITIONS: DC-Issue #8 (CLAUDE.md is markdown — must be linted)

**DC-Issue #11: Issue + PR templates**
- `.github/ISSUE_TEMPLATE/sdlc-issue.md` — Summary, Context, Preconditions, Specification, Acceptance Criteria, Quality Gates, Handover Notes
- `.github/ISSUE_TEMPLATE/standard-issue.md`
- `.github/PULL_REQUEST_TEMPLATE.md` — Summary, Changes, Checklist, Model Used, Handover Notes
- PRECONDITIONS: DC-Issue #8 (templates are markdown — must be linted)

**DC-Issue #12: GitHub repo settings**
- `gh` CLI: squash-only merge, delete branch on merge
- Branch protection on `main`: no direct pushes, require PR, require CI
- PRECONDITIONS: DC-Issue #7

### Layer 6: Skills (DC-Issue #13)

**7 SDLC skills, all prefixed `adx:`:**

| Skill | Purpose |
|-------|---------|
| `/adx:create-issue` | Enforces self-dependency extraction principle. Audits preconditions, flags unmet ones, prompts extraction. |
| `/adx:worktree` | Creates a git worktree for an issue. Isolated workspace. |
| `/adx:review-pr` | Wraps PAL MCP review. `/adx:review-pr N` reads diff, formats structured feedback. |
| `/adx:post-merge` | Post-merge cleanup: delete branch, update worktree, notify. |
| `/adx:troubleshoot` | Generic service/auth checks. Projects extend with tool-specific checks. |
| `/adx:add-dep` | Generic dependency routing. Projects extend with package manager routing (Bundler, npm, pip). |
| `/adx:recover-rebase` | Rebase recovery. Diagnoses conflicts, suggests resolution. |

PRECONDITIONS: DC-Issue #9 (CLAUDE.md defines skill conventions)

Implementation reference: `/Users/fabio/workspace/ebooks/the-agentic-engineer/.claude/skills/`

---

## Dependency Graph

```
DC-Issue #1 (CI Workflow)
    │
    └── DC-Issue #2 (DevContainer + mise)
            │
            ├── DC-Issue #3 (Multi-layer review framework)
            │       │
            │       └── DC-Issue #7 (lefthook + branch naming)
            │               │
            │               └── DC-Issue #12 (GitHub repo settings — branch protection)
            │                       │
            │                       └── DC-Issue #10 (Conventional commits)
            │                               │
            │                               └── DC-Issue #8 (Markdown tooling)
            │                                       │
            │                                       ├── DC-Issue #9 (CLAUDE.md constitution)
            │                                       │       │
            │                                       │       └── DC-Issue #13 (SDLC Skills v1)
            │                                       │
            │                                       └── DC-Issue #11 (Issue + PR templates)
            │
            ├── DC-Issue #4 (PE/CE Coach hook)
            │       │
            │       ├── DC-Issue #5 (Work Tracker hook)
            │       └── DC-Issue #6 (Agent Journal hook)
            │
            └── (base for all subsequent issues)
```

**Practical Graphite stacks:**

```
Stack A (CI → platform → review → hooks → quality):
  #1 → #2 → #3 → #7 → #12 → #10 → #8 → #9 → #11
                                          → #13 (parallel from #9)

Stack B (hooks — parallel from #2):
  #2 → #4 → #5
         → #6
```

---

## Issue List

| Issue | Title | Preconditions | Model |
|-------|-------|---------------|-------|
| #1 | CI workflow (base enforcement layer) | Bare repo | Sonnet |
| #2 | DevContainer + mise (platform layer) | #1 | Sonnet |
| #3 | Multi-layer review (3-layer framework) | #2 | Opus 200k |
| #4 | Subconscious Machine Hook (PE/CE Coach) | #2 | Sonnet |
| #5 | Work Tracker Hook (Metrics Database) | #4 | Sonnet |
| #6 | Agent Journal Hook | #4 | Sonnet |
| #7 | lefthook + branch naming convention | #3 | Sonnet |
| #12 | GitHub repo settings (branch protection) | #7 | Haiku |
| #10 | Conventional commits | #12 | Haiku |
| #8 | Markdown tooling (markdownlint + mdformat) | #10 | Haiku |
| #9 | CLAUDE.md base constitution | #8 | Opus 200k |
| #11 | Issue + PR templates | #8 | Haiku |
| #13 | SDLC Skills v1 (`adx:` prefix) | #9 | Sonnet |

**Model rationale:**
- **Opus 200k** for #3 (novel hook architecture) and #9 (synthesize all principles into coherent constitution)
- **Sonnet** for #1, #2, #4, #5, #6, #7, #13 (coding, adaptation, integration)
- **Haiku** for #8, #10, #11, #12 (mechanical config, templates)

---

## Acceptance Criteria (Repo-Level)

The repo is "operational" when:

1. `devcontainer build` succeeds
2. `claude --version`, `gt --help`, `mise --version` pass inside container
3. `bin/ci` equivalent passes (markdownlint, commitlint)
4. Claude self-review fires before commits (layer 1)
5. Gemini review runs in CI (layers 2+3)
6. PE/CE coaching scores every prompt
7. Metrics DB records every interaction
8. Agent journal captures insights
9. lefthook runs all hooks on git lifecycle events
10. CLAUDE.md passes markdownlint
11. Branch protection blocks direct pushes to `main`
12. All 7 `/adx:*` skills are functional
13. A project can clone this, add a `docker-compose.yml`, and have the full SDLC active
