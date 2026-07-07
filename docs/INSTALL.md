# Install

The skill is one Markdown file plus two store locations. It works across opencode,
Claude Code, and Codex because the store format is tool-agnostic and Codex gets a
generated `AGENTS.md` block.

## 1. Install the skill

The skill lives in `~/.agents/skills/lesson/SKILL.md` (the shared, tool-neutral home).
Each tool then points at it via a symlink or its native skills dir.

```bash
# 1. shared source of truth
mkdir -p ~/.agents/skills/lesson
cp skills/lesson/SKILL.md ~/.agents/skills/lesson/SKILL.md

# 2. Claude Code — symlink into its skills dir
mkdir -p ~/.claude/skills
ln -sfn ../../.agents/skills/lesson ~/.claude/skills/lesson

# 3. opencode — symlink into its skills cache/dir (adjust to your install)
#    e.g. ~/.config/opencode/skills or ~/.cache/opencode/skills
ln -sfn ~/.agents/skills/lesson ~/.config/opencode/skills/lesson
```

> The skill is discovered by its front-matter `description`; agents auto-surface it on
> `/lesson`, `$lesson`, `기억해`, `레슨 저장`, or `remember this for next time`.

## 2. Create the global store

```bash
mkdir -p ~/.agents/lessons
cp templates/global.md ~/.agents/lessons/global.md
```

Then wire it into each runtime so it auto-loads:

- **Claude Code:** add to `~/.claude/CLAUDE.md`:
  ```
  @~/.agents/lessons/global.md
  ```
- **opencode:** ensure your global instructions import the same file (system prompt is
  re-read every turn, so it applies immediately).
- **Codex:** handled by sync — see step 4. Codex reads `~/.codex/AGENTS.md`, not the store
  directly.

## 3. Local stores are automatic

You do NOT pre-create local stores. The first time a lesson is classified LOCAL in a
project, Step 6 of the skill bootstraps it:

- Creates `<repo>/.lessons/local.md` from the local template.
- Adds `.lessons/` to the repo `.gitignore` (personal memory ≠ team rules).
- For Claude Code: ensures the project `CLAUDE.md` imports `@.lessons/local.md`.

If you want to seed one manually:

```bash
mkdir -p .lessons
sed 's/<PROJECT_NAME>/my-project/' path/to/templates/local.md > .lessons/local.md
grep -qxF '.lessons/' .gitignore || echo '.lessons/' >> .gitignore
```

## 4. Codex sync (one-way, automatic on write)

Codex reads `AGENTS.md`, so the skill mirrors each store into a managed block:

- `~/.agents/lessons/global.md` → `~/.codex/AGENTS.md`
- `<repo>/.lessons/local.md`    → `<repo>/AGENTS.md`

You never hand-edit the block between the markers:

```
<!-- LESSONS:BEGIN (synced from <store path> by /lesson — do not edit manually) -->
...store contents...
<!-- LESSONS:END -->
```

Nothing to configure — the skill regenerates the block on every store write. Just be aware
that **new lessons apply from the NEXT Codex session** (Codex snapshots `AGENTS.md` at
session start).

## When lessons take effect

| Runtime | New lesson active |
|---|---|
| opencode | Immediately (system prompt re-read every turn) |
| Claude Code | Immediately (re-imported after compact / next turn) |
| Codex | Next session (AGENTS.md snapshotted at start) |

## Verify

```bash
/lesson list        # prints both stores grouped by scope
```

If you're in Codex, remember the freshly written lesson shows up in `AGENTS.md` now but
governs behavior from the next session.
