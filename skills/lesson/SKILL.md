---
name: lesson
description: Capture, review, and manage lessons learned across sessions. Use when the user runs /lesson or $lesson, says "기억해", "레슨 저장", "remember this for next time", or when a mistake corrected in this session is worth persisting. Manages global (~/.agents/lessons/global.md) and project-local (.lessons/local.md) stores and syncs Codex AGENTS.md managed blocks.
---

# Lesson — cross-tool lesson memory

You are recording or maintaining lessons. Follow this procedure EXACTLY.

## Stores (single source of truth)
- GLOBAL: `~/.agents/lessons/global.md` — every project, every tool
- LOCAL: `<project-root>/.lessons/local.md` — this project only
  (project root = git root; if not a git repo, the directory the session started in)

## Input
- Arguments given → that text is the lesson candidate. Continue to Step 1.
- `list` → print lessons from both stores grouped by scope (global / local). STOP.
- `review` → run Review mode (bottom). STOP.
- No arguments → scan THIS session's history for candidates: mistakes I made that the
  user corrected ("아니", "그게 아니라", "하지마", reverts, repeated retries), and
  non-obvious discoveries (tool quirks, API behavior, environment-specific facts).
  Present numbered candidates with proposed scope; let the user pick.
  If nothing qualifies, say "No lesson worth recording" and STOP. NEVER invent lessons.

## Step 1 — Qualify (reject freely)
ALL must hold:
- [ ] Changes behavior in a FUTURE session (not a one-off fact)
- [ ] Non-obvious (NOT "write tests", NOT generic best practices)
- [ ] Actionable as a rule: expressible as "When X, do Y / never Z"
- [ ] Contains NO secrets: no tokens, credentials, auth URLs, personal/customer data.
      Describe patterns, never values.
If any fails → reject with a one-line reason. STOP.

## Step 2 — Classify scope
- LOCAL if tied to: this repo's code, file paths, project tools/APIs, conventions, deploy, team.
- GLOBAL only if: user's general preference/habit, general tool knowledge
  (git, opencode, Claude Code, Codex, macOS), or a cross-project principle.
- Ambiguous → DEFAULT TO LOCAL. (Polluting global hurts every project; local hurts one.)
- Tool-runtime-specific lesson → add `tool: opencode|claude|codex` to the meta line.

## Step 3 — Dedup (read the target store FIRST)
- Identical lesson exists → bump `hits:` +1, update `seen:` date. Skip to Step 7.
- Similar lesson exists → MERGE into one stronger rule (keep older date, sum hits).
  Never append near-duplicates.

## Step 4 — Budget gate (BLOCKING)
If the target store already has ≥150 lines → REFUSE to write.
Tell the user to run `/lesson review` first. No exceptions, no "just this once".

## Step 5 — Write (exact format, ≤4 lines per lesson, imperative rule)
### [YYYY-MM-DD] <one-line imperative rule>
- trigger: <concrete condition when this applies>
- because: <what went wrong / why, one line>
- hits: 1, seen: YYYY-MM-DD[, tool: <tool>]

## Step 6 — First LOCAL lesson in a project (bootstrap, only if missing)
1. Create `.lessons/local.md` with the standard header (mirror global.md's header,
   title "Lessons — Local (<project name>)", priority line: user > this file > global).
2. If the repo has `.gitignore` → ensure `.lessons/` is listed (personal memory, not
   team rules — team rules belong in AGENTS.md).
3. Claude Code adapter: if project `CLAUDE.md` exists, ensure it contains the line
   `@.lessons/local.md`; if it doesn't exist, create it with only that import line.

## Step 7 — Codex sync (sync-on-write, one-way: store → block)
After ANY store write, regenerate the matching managed block:
- global.md → `~/.codex/AGENTS.md`
- local.md  → `<project-root>/AGENTS.md` (create the file if missing)
Replace everything between the markers (append markers at end-of-file if absent):

<!-- LESSONS:BEGIN (synced from <store path> by /lesson — do not edit manually) -->
<entire store file content>
<!-- LESSONS:END -->

Size check: if the AGENTS.md file exceeds 30000 bytes after sync, warn the user
(Codex truncates project docs at project_doc_max_bytes).

## Review mode (`/lesson review`)
1. Within each store: merge duplicates and near-duplicates.
2. Propose retiring: stale (seen >90 days ago), `hits: 1`, superseded, or
   reality-contradicting lessons. DELETION ALWAYS REQUIRES USER APPROVAL —
   propose a list, never auto-delete.
3. Promotion: if the same lesson appears in 2+ projects' local stores (check the
   ones accessible to you), propose moving it to global.md and removing from locals.
4. After any change, run Codex sync (Step 7) for every store touched.

## Runtime notes
- Codex: invoked as `$lesson`; arguments arrive as natural language after the skill
  name. New lessons apply from the NEXT Codex session (Codex snapshots AGENTS.md at
  session start) — say this to the user when running inside Codex.
- opencode / Claude Code: lessons apply immediately (system prompt is re-read every
  turn / re-imported after compact).
- When APPLYING lessons, conflict priority is: explicit user instruction > local > global.
