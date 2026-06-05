---
name: project-status-update
description: Walk all active projects, regenerate per-project STATUS.md files, propose Status column updates in the PROJECTS.md registries.
---

# project-status-update

**When to invoke:** The user asks "where do all my projects stand", "project status", "update statuses", or before drafting weekly priorities.

## Inputs

- All Project Registries — the `PROJECTS.md` files at each workspace root (CONFIG §4).
- For each active project (Status = Active or similar), walk:
  - The project folder itself (any user-authored docs that signal stage)
  - Existing per-project `STATUS.md` (if exists) — read prior state
  - Existing per-project `CONTEXT.md` — recent agent observations
  - Existing per-project `DECISIONS.md` — recent decisions
  - Meetings tagged to this project (last 14 days via the meeting source, CONFIG §3)
  - Tasks tagged to this project (via the task manager, CONFIG §2)
  - Upcoming calendar events involving project keywords (CONFIG §3, if available)

## Pipeline

For each active project:

### 1. Synthesize fresh status

Determine:
- **Stage** — discovery / in-delivery / review / fundraising / etc. (project-specific vocabulary)
- **Last touched** — most recent meeting, decision, or action item
- **Next step** — single most important next action
- **Open blockers** — what's stuck and why
- **Recent decisions** — last 2-3 from `DECISIONS.md`
- **Open action items count** — from the task manager (CONFIG §2), scoped to project tag

### 2. Write `<project>/STATUS.md` (Tier B per-project)

Frontmatter (strict four-key schema — no custom keys):
```yaml
---
created: YYYY-MM-DDTHH:MM
modified: YYYY-MM-DDTHH:MM
type:
  - STATUS
tags:
  - ai-generated
---
```

Body:
```markdown
# Status — [Project Name]

**Stage:** [stage]
**Last touched:** YYYY-MM-DD — [what]
**Next step:** [single most important next action]
**Open action items:** [N from task manager]

## Open blockers
- [blocker 1] — [why]

## Recent activity (last 14 days)
- YYYY-MM-DD — [event summary]

## Recent decisions
- YYYY-MM-DD — [decision summary]
```

For first-time creation in a project: ask the user once for that project.
For regeneration of existing `STATUS.md`: per-project approval (B).

### 3. Propose registry updates (Tier B per-row)

For each project, compare the synthesized stage/status against the current Status column in the appropriate `PROJECTS.md` registry (CONFIG §4). If different, propose the row update with:
- Old value → new value (one line)
- Per-row approval

Don't batch-update silently.

## Output

- Per-project `STATUS.md` files regenerated (with per-project approval)
- Registry Status columns updated (per-row approval)
- Summary in chat: N projects scanned, N STATUS regenerated, N Registry rows updated

## Tier

- B per-project for STATUS regen
- B per-row for Registry updates

## What this skill does NOT do

- Does NOT create per-project `CLAUDE.md` or `MEMORY.md` (manual on request only).
- Does NOT touch hand-written project docs (master docs, plans, notes).
- Does NOT propose deletes.
