# Agentic DevX

Tech-stack agnostic Agentic SDLC scaffold. Works for Ruby/Rails, TypeScript, Python — any project. The DevContainer provides the Agentic SDLC regardless of what language the project uses.

---

## Documents

- [[Technical Design|technical-design]] — Architecture, design principles, component inventory, dependency graph, and issue breakdown
- [[Chicken-and-Egg|chicken-and-egg]] — 17 CEG conditions in SDLC bootstrapping, resolution strategies, and per-issue dependency charts

---

## Key Design Principle

**`mise` is the universal layer.** Not husky (TypeScript-only via package.json), not bundler (Ruby-only). `mise` is tech-stack agnostic:

- **Runtime management:** replaces nvm, rbenv, pyenv — `mise install` pins any runtime via `.mise.toml`
- **Task runner:** `mise run` unifies npx, rake, make, pytest, jest, vitest, rspec through a universal task API
- **Tool installer:** installs lefthook, markdownlint-cli2, commitlint, any CLI tool as a mise plugin or shim
- **Single config:** `.mise.toml` is the one file that defines what tools exist and at what versions

---

## What This Repo Provides

When you clone this repo and open it in a DevContainer-capable editor (Cursor, VS Code), you get:

**Delivered by Bootstrap (#1):**
1. **DevContainer** with mise, Claude Code, Graphite CLI, gh CLI
2. **CI** — Gemini review on every PR (`scripts/ci-review.sh`)
3. **Multi-layer review** — Claude self-review, PAL cross-model, Gemini CI
4. **lefthook** wiring all hooks into git lifecycle
5. **Branch naming** convention (`type/issue-N-desc`)
6. **Conventional commits** via commitlint
7. **Markdown tooling** (markdownlint + mdformat)
8. **CLAUDE.md base constitution** with enforceable rules
9. **Issue + PR templates** for structured collaboration
10. **Branch protection** and repo settings
11. **4 SDLC skills** (`adx:create-issue`, `adx:worktree`, `adx:review-pr`, `adx:post-merge`)

**Delivered by subsequent issues:**
12. **PE/CE coaching hook** scoring every prompt (#4)
13. **Work tracker** recording every interaction to SQLite metrics DB (#5)
14. **Agent journal** capturing insights and Aha! moments (#6)
15. **3 remaining SDLC skills** (`adx:troubleshoot`, `adx:add-dep`, `adx:recover-rebase`) (#13)

Projects extend this base with their own tech-specific quality gates, services (via `docker-compose.yml`), and workspace skills.

---

## Active Issues

| Issue | Title | Preconditions |
|-------|-------|---------------|
| #1 | Bootstrap (DevContainer + CI + Review + Git Workflows + Repo Settings + Markdown Tooling + CLAUDE.md + Templates + 4 Skills) | Bare repo |
| #4 | PE/CE Coach Hook | #1 |
| #5 | Work Tracker Hook (Metrics Database) | #4 |
| #6 | Agent Journal Hook | #4 |
| #13 | SDLC Skills v1 (remaining 3 `adx:` skills) | #1 |

**Dependency chain:**
```
#1 → #4 → #5, #6 (parallel)
#1 → #13
```

---

## How Projects Use This

```
your-project/
  .devcontainer/          <- inherited from agentic-devx
  docker-compose.yml      <- YOUR app services (PostgreSQL, Redis, etc.)
  CLAUDE.md               <- extends base constitution with project rules
  .claude/skills/         <- workspace-specific skills (mn:, bk:, etc.)
  lefthook.yml            <- extends base with tech-specific quality gates
```

The DevContainer's `devcontainer.json` references the project's `docker-compose.yml` via `dockerComposeFile` array — SDLC tools merge with app services. App infrastructure (databases, caches) is the project's responsibility, not the DevContainer's.
