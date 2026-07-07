# Architecture

How the system is built and how a lesson flows from "user correction" to "durable,
cross-tool rule." This mirrors the exact procedure in [`skills/lesson/SKILL.md`](../skills/lesson/SKILL.md) —
that file is the executable spec; this doc explains it.

## Components

```
┌─────────────────────────────────────────────────────────────────┐
│  skills/lesson/SKILL.md        the procedure the agent executes   │
└─────────────────────────────────────────────────────────────────┘
                    │ reads / writes
                    ▼
┌──────────────────────────┐        ┌──────────────────────────────┐
│  STORES (source of truth)│        │  DERIVED (generated, one-way) │
│  ~/.agents/lessons/      │  sync  │  ~/.codex/AGENTS.md   (global)│
│    global.md             │ ─────► │  <repo>/AGENTS.md     (local) │
│  <repo>/.lessons/        │        │    (managed block only)       │
│    local.md              │        └──────────────────────────────┘
└──────────────────────────┘
                    │ auto-loaded by
                    ▼
        opencode · Claude Code · Codex
```

### Stores — the single source of truth
- **GLOBAL:** `~/.agents/lessons/global.md` — applies to every project, every tool.
- **LOCAL:** `<project-root>/.lessons/local.md` — this project only.
  Project root = git root; if not a git repo, the directory the session started in.

Both are plain Markdown with a binding-rules header and an append-only lessons section.
See [`templates/`](../templates/).

### Derived files — generated, never hand-edited
Codex reads project/global docs (`AGENTS.md`), not `.agents/lessons/*`. So after any store
write, the skill regenerates a **managed block** inside the matching `AGENTS.md`, delimited
by markers. Everything between the markers is replaced wholesale from the store.

## Invocation surface

| Input | Behavior |
|---|---|
| `/lesson <text>` (or `$lesson <text>` in Codex) | Text is the lesson candidate → run the pipeline (Step 1+). |
| `/lesson list` | Print lessons from both stores, grouped by scope. STOP. |
| `/lesson review` | Run Review mode (dedup, retire proposals, promotion). STOP. |
| `/lesson` (no args) | Scan THIS session for candidates (mistakes the user corrected, non-obvious discoveries). Present numbered candidates; user picks. Never invent lessons. |

Trigger phrases that should surface the skill: `기억해`, `레슨 저장`,
`remember this for next time`, or a mistake corrected in-session worth persisting.

## The write pipeline (Steps 1–7)

A lesson candidate runs this gauntlet. Any gate can reject it.

### Step 1 — Qualify (reject freely)
ALL must hold, or reject with a one-line reason:
- Changes behavior in a FUTURE session (not a one-off fact).
- Non-obvious (NOT "write tests", NOT generic best practice).
- Actionable as a rule: expressible as "When X, do Y / never Z".
- Contains NO secrets — no tokens, credentials, auth URLs, personal/customer data.
  Describe patterns, never values.

### Step 2 — Classify scope
- **LOCAL** if tied to: this repo's code, file paths, project tools/APIs, conventions,
  deploy, team.
- **GLOBAL** only if: user's general preference/habit, general tool knowledge (git,
  opencode, Claude Code, Codex, macOS), or a cross-project principle.
- **Ambiguous → DEFAULT TO LOCAL.** (Global pollution hurts everything.)
- Runtime-specific → tag the meta line with `tool: opencode|claude|codex`.

### Step 3 — Dedup (read the target store FIRST)
- Identical lesson exists → bump `hits:` +1, update `seen:` date. Skip to Step 7.
- Similar lesson exists → MERGE into one stronger rule (keep older date, sum hits).
- Never append near-duplicates.

### Step 4 — Budget gate (BLOCKING)
If the target store already has **≥150 lines** → REFUSE to write. Tell the user to run
`/lesson review` first. No exceptions.

### Step 5 — Write (exact format, ≤4 lines per lesson)
```
### [YYYY-MM-DD] <one-line imperative rule>
- trigger: <concrete condition when this applies>
- because: <what went wrong / why, one line>
- hits: 1, seen: YYYY-MM-DD[, tool: <tool>]
```

### Step 6 — First LOCAL lesson bootstrap (only if missing)
1. Create `.lessons/local.md` with the standard header (title
   `Lessons — Local (<project name>)`, priority line: user > this file > global).
2. If the repo has `.gitignore` → ensure `.lessons/` is listed (personal memory, not team
   rules).
3. Claude Code adapter: if project `CLAUDE.md` exists, ensure it contains `@.lessons/local.md`;
   if it doesn't exist, create it with only that import line.

### Step 7 — Codex sync (sync-on-write, one-way: store → block)
After ANY store write, regenerate the matching managed block:
- `global.md` → `~/.codex/AGENTS.md`
- `local.md`  → `<project-root>/AGENTS.md` (create if missing)

Replace everything between the markers (append markers at EOF if absent):
```
<!-- LESSONS:BEGIN (synced from <store path> by /lesson — do not edit manually) -->
<entire store file content>
<!-- LESSONS:END -->
```
Size check: if `AGENTS.md` exceeds 30000 bytes after sync, warn the user (Codex truncates
project docs at `project_doc_max_bytes`).

## Review mode (`/lesson review`)
1. Within each store: merge duplicates and near-duplicates.
2. Propose retiring: stale (`seen` >90 days ago), `hits: 1`, superseded, or
   reality-contradicting lessons. **Deletion ALWAYS requires user approval** — propose a
   list, never auto-delete.
3. Promotion: if the same lesson appears in 2+ projects' local stores, propose moving it to
   `global.md` and removing from locals.
4. After any change, run Codex sync (Step 7) for every store touched.

## Lesson entry schema

```
### [YYYY-MM-DD] one-line imperative rule       ← the rule itself, imperative voice
- trigger: concrete condition when this applies  ← when the agent should obey it
- because: what went wrong / why, one line       ← rationale (keeps future-you honest)
- hits: N, seen: YYYY-MM-DD[, tool: <tool>]      ← reinforcement count + freshness + scope
```

- **hits** — how many times this lesson re-surfaced. High hits = load-bearing rule.
- **seen** — last time it was relevant. Drives staleness pruning in review.
- **tool** — optional runtime scope. Absent = applies everywhere.

## Conflict resolution (at apply time)

When multiple rules or an instruction collide, precedence is:

```
explicit user instruction  >  project-local lesson  >  global lesson
```

And a `tool:`-tagged lesson that doesn't match the current runtime is ignored. A lesson
that contradicts observable reality is surfaced to the user, not silently obeyed.
