# Lessons

**A durable, cross-tool memory of behavior-changing rules for AI coding agents.**

AI agents are stateless between sessions — they repeat the mistakes you already corrected.
`Lessons` captures each correction as a small, binding rule that survives across sessions
and across tools (**opencode · Claude Code · Codex**), while staying deliberately small.

It is a skill (`/lesson`, `$lesson` in Codex) plus two plain-Markdown stores. One source
of truth, synced outward to each tool. No wiki, no bloat — reject freely, keep it sharp.

---

## Why it exists

- You correct the same tool quirk / convention / environment fact every new session.
- That correction carries real signal — "when X, do Y, never Z" — but evaporates on close.
- `Lessons` persists *only* that signal: non-obvious, actionable-as-a-rule, no secrets.

Read the full rationale in **[docs/PHILOSOPHY.md](docs/PHILOSOPHY.md)**.

## How it works (30 seconds)

```
/lesson <text>   →  qualify → classify scope → dedup → budget-gate → write → codex-sync
```

- **Two stores (source of truth):**
  - Global: `~/.agents/lessons/global.md` (every project, every tool)
  - Local: `<repo>/.lessons/local.md` (this project only, gitignored)
- **One-way sync** into Codex `AGENTS.md` managed blocks — never hand-edited.
- **Scarcity by design:** reject freely, default to LOCAL, hard **150-line budget gate**.

Full mechanics: **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

## Usage

| Command | Does |
|---|---|
| `/lesson <text>` | Record a lesson from the given text. |
| `/lesson` (no args) | Scan the current session for candidate lessons; you pick. |
| `/lesson list` | Print both stores, grouped by scope. |
| `/lesson review` | Merge dupes, propose retiring stale rules, promote cross-project ones. |

Triggers: `/lesson`, `$lesson`, `기억해`, `레슨 저장`, `remember this for next time`.

### A lesson looks like this

```
### [2026-07-07] Prefer workdir param over `cd &&` in the bash tool
- trigger: running a shell command in a non-default directory
- because: `cd x && cmd` breaks the persistent-shell cwd assumptions; workdir is atomic
- hits: 1, seen: 2026-07-07, tool: opencode
```

## Install

```bash
# skill (shared, tool-neutral home)
mkdir -p ~/.agents/skills/lesson && cp skills/lesson/SKILL.md ~/.agents/skills/lesson/

# global store
mkdir -p ~/.agents/lessons && cp templates/global.md ~/.agents/lessons/global.md
```

Then wire it into each tool (symlinks + `@import`) — see **[docs/INSTALL.md](docs/INSTALL.md)**.
Local stores bootstrap themselves on the first local lesson.

## Repository layout

```
.
├── README.md                     ← you are here
├── skills/
│   └── lesson/
│       └── SKILL.md              ← the executable spec (the actual skill)
├── templates/
│   ├── global.md                 ← global store header/template
│   └── local.md                  ← local store header/template
└── docs/
    ├── PHILOSOPHY.md             ← why it exists + design principles
    ├── ARCHITECTURE.md           ← the 7-step pipeline, stores, sync logic
    └── INSTALL.md                ← cross-tool setup (opencode/claude/codex)
```

> **[`skills/lesson/SKILL.md`](skills/lesson/SKILL.md) is the source of truth for behavior.**
> The docs explain it; the skill is what the agent actually runs.

## Design principles (TL;DR)

1. A lesson **changes future behavior**, or it is not a lesson.
2. **Reject freely** — a small store is a strong store (150-line hard gate).
3. **Default to LOCAL** — global pollution hurts every project, forever.
4. **One source of truth**, synced outward — never edited in two places.
5. Rules are **binding, but reality wins** — surface conflicts, don't silently obey.
6. **Cross-tool by construction** — tool-agnostic format, per-runtime load semantics.

## When lessons take effect

| Runtime | Active |
|---|---|
| opencode | Immediately |
| Claude Code | Immediately |
| Codex | Next session (snapshots `AGENTS.md` at start) |
