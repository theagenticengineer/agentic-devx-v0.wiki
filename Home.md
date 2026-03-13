# Agentic DevX

Tech-stack agnostic Agentic SDLC scaffold. Works for Ruby/Rails, TypeScript, Python — any project. The DevContainer provides the Agentic SDLC regardless of what language the project uses.

---

## Documents

- [[Technical Design|technical-design]] — Architecture, design principles, component inventory, dependency graph, and issue breakdown
- [[Chicken-and-Egg|chicken-and-egg]] — 17 CEG conditions in SDLC bootstrapping, resolution strategies, and per-issue pure approach additions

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

1. **DevContainer** with mise, Claude Code, Graphite CLI, gh CLI
2. **Multi-layer review framework** (Claude self-review, cross-model review, CI checks)
3. **PE/CE coaching hook** scoring every prompt for quality
4. **Work tracker** recording every agent interaction to SQLite metrics DB
5. **Agent journal** capturing insights and Aha! moments
6. **lefthook** wiring all hooks into git lifecycle
7. **Markdown tooling** (markdownlint + mdformat)
8. **CLAUDE.md base constitution** with enforceable rules
9. **Conventional commits** via commitlint
10. **Issue + PR templates** for structured collaboration
11. **Branch protection** and repo settings
12. **7 SDLC skills** (`adx:` prefix) for recurring workflows

Projects extend this base with their own tech-specific quality gates, services (via `docker-compose.yml`), and workspace skills.

---

## How Projects Use This

```
your-project/
  .devcontainer/          ← inherited from agentic-devx
  docker-compose.yml      ← YOUR app services (PostgreSQL, Redis, etc.)
  CLAUDE.md               ← extends base constitution with project rules
  .claude/skills/         ← workspace-specific skills (mn:, bk:, etc.)
  lefthook.yml            ← extends base with tech-specific quality gates
```

The DevContainer's `devcontainer.json` references the project's `docker-compose.yml` via `dockerComposeFile` array — SDLC tools merge with app services. App infrastructure (databases, caches) is the project's responsibility, not the DevContainer's.
