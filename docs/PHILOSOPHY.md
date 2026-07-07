# Philosophy

Why this system exists, and the principles that shape every design decision in it.

## The problem

AI coding agents are stateless between sessions. Every new session, the same agent
repeats the same mistakes: it re-learns a tool quirk you already corrected, ignores a
convention it "knew" yesterday, re-discovers an environment-specific fact the hard way.

You end up being the memory. You correct the same thing over and over. That correction
carries real signal — "when X happens, do Y, never Z" — but it evaporates the moment the
context window closes.

**Lessons is a durable, cross-tool memory for that signal.** Not a knowledge base, not
documentation — a small set of *behavior-changing rules* that survive across sessions and
across tools (opencode, Claude Code, Codex).

## Core beliefs

### 1. A lesson changes future behavior, or it is not a lesson
The single qualifying test: *does this change what the agent does in a future session?*
A one-off fact ("the API returned 500 that time") is not a lesson. A rule
("when the deploy API returns 500, retry with backoff before failing") is. Everything
that doesn't pass this test is rejected, freely and without guilt.

### 2. Reject freely — a small store is a strong store
Every lesson competes for the agent's attention budget. A store bloated with generic
best-practices ("write tests", "handle errors") dilutes the rules that actually matter.
The skill is built to *say no*: non-obvious only, actionable-as-a-rule only, no secrets.
There is a hard **150-line budget gate** that blocks writes until you prune. Scarcity is
the feature.

### 3. Default to local — global pollution is expensive
A bad global lesson hurts *every project, every tool, forever*. A bad local lesson hurts
one repo. So when scope is ambiguous, the answer is always LOCAL. Global is reserved for
genuine cross-project truths: your personal preferences, general tool knowledge (git,
macOS, an agent runtime), universal principles. Promotion to global is deliberate and
earned (a lesson must independently appear in 2+ projects).

### 4. One source of truth, synced outward — never edited in two places
Lessons live in plain Markdown stores (`global.md`, `local.md`). Those are the *only*
source of truth. Tool-specific integration files (Codex `AGENTS.md` managed blocks) are
*generated* from the store, one-way, on every write. You never hand-edit the derived
copy. This kills the classic drift bug where two "memories" disagree.

### 5. Rules are binding, but reality wins
A lesson has the same weight as an explicit instruction — the agent obeys a matching
`trigger` *before* acting. But a lesson that contradicts what the agent can plainly
observe must NOT be silently followed. The agent surfaces the conflict and suggests a
review. Memory serves reality, not the other way around.

### 6. Cross-tool by construction, not by accident
The same lesson should work whether you're in opencode, Claude Code, or Codex. The store
format is tool-agnostic; a `tool:` tag scopes a lesson to one runtime only when needed.
Each runtime's loading model is respected (Codex snapshots docs at session start; opencode
and Claude Code re-read every turn), so the skill tells the truth about *when* a new
lesson takes effect.

## The scarcity contract

The whole system is an exercise in disciplined forgetting:

| Pressure | Mechanism |
|---|---|
| Too many trivial lessons | Step 1 qualify gate — reject if obvious/one-off/not-a-rule |
| Near-duplicates piling up | Step 3 dedup — bump `hits`/merge instead of appending |
| Store growing unbounded | Step 4 budget gate — hard refuse at ≥150 lines |
| Stale rules lingering | Review mode — propose retiring `hits:1`, >90-day-old, superseded |
| Secrets leaking in | Step 1 — describe patterns, never values |

A lesson store that stays small and sharp is doing its job. One that grows into a wiki
has failed.

## What this is NOT

- **Not documentation.** Docs explain how things work; lessons change how the agent acts.
- **Not a team knowledge base.** Team rules go in `AGENTS.md` / `CLAUDE.md`. Lessons are
  *personal* memory (local stores are gitignored).
- **Not an audit log.** It doesn't record what happened; it records what to do next time.
- **Not auto-magic.** New lessons are proposed, scoped, and confirmed — the skill never
  invents lessons, and deletion always requires explicit user approval.
