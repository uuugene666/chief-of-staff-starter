---
created: 2026-01-01T00:00
modified: 2026-01-01T00:00
type:
  - CONFIG
tags:
  - starter-template
---

# CONFIG — Your Chief of Staff Bindings

This file is the **single binding layer** between the generic architecture (`CLAUDE.md` + `skills/`) and *your* tools, people, and preferences. The agent reads it at the start of every session to know your world.

- **You don't have to fill this by hand.** Run `/onboard` on first launch — the agent interviews you and writes this file for you.
- You can also edit it directly any time, or re-run `/onboard` to regenerate it.
- Everything below the `=== EXAMPLE ===` divider is a filled illustration for a **fictional** user (Sam Rivera). It shows what a completed config looks like. Delete it once your own config is written, or keep it for reference — the agent ignores anything under the EXAMPLE divider.

---

## 1. Identity

- **Name:** `<your name>`
- **Role / what you do:** `<one line>`
- **North-star priorities (1–3):** `<the few things everything should ladder up to>`

## 2. Task manager — tasks in flight

- **Tool:** `<Things / Todoist / Notion / Linear / Asana / plain-markdown>`
- **MCP server:** `<server name, or "none — manual">`
- **Projects / areas (exact names, with any emoji):** `<list>`
- **Planning tags:** this-week = `<tag>` · next-week = `<tag>` · focus = `<tag>`
- **Fallback if no MCP:** markdown task list at `<path>`

## 3. Meeting source — transcripts

- **Tool:** `<Read.AI / Granola / Fireflies / Otter / manual paste>`
- **MCP / skill:** `<how the agent fetches transcripts>`
- **Fallback:** manual paste into chat

## 4. Planning surface — where you think & plan

- **Tool:** `<Obsidian / Notion / Google Docs / markdown folder in this repo>`
- **Workspace(s) + root path(s):** `<one or more>`
- **Weekly plan location:** `<path/pattern>`
- **Action-items location:** `<path/pattern>`
- **Retro location:** `<path/pattern>`
- **Project registry file(s):** `<PROJECTS.md path(s) — the list of active projects the agent routes against>`

## 5. Meeting processing policy

- **Which meetings:** `<all / client-only / internal-only / filtered by rule>`
- **Route extracted items by:** `<project / client / attendee>`
- **Extract:** `<action items / decisions / tasks-for-others>`
- **Sensitivity scan:** `<on / off>` — flag harmful/private/PII content for your review, never act unilaterally

## 6. External task push — optional

- **Do you delegate work to an external team/system?** `<yes / no>`
- **Target system + location:** `<e.g. Notion DB "X", Linear team "Y">`
- **Owner test** (what makes something *their* task vs *yours*): `<one line>`
- If **no**, the `validate` decision-gate and external-push phase of `process-meetings` are disabled.

## 7. Autonomy comfort

- **Profile:** `<conservative / balanced / autonomous>`
- Maps to the Tier A/B/C defaults in `CLAUDE.md` → Autonomy tiers. Conservative = ask before most writes. Autonomous = auto on append-only logs + session-wrap, ask only on external pushes and deletes.

## 8. Active skills

Turn skills on/off based on your stack. `/onboard` sets these for you.

| Skill | Default | Turn off when |
|---|---|---|
| `daily-brief` | on | — |
| `process-meetings` | on | you have no meeting source |
| `project-status-update` | on | — |
| `weekly-priorities` | on | — |
| `reflect` | on | — |
| `validate` | on | no external task push and you don't want a decision gate |

## 9. Session-wrap

- **Git auto-commit + push at end of session:** `<on / off>`
- **Memory updates (append to MEMORY.md):** `<on / off>`

---

# === EXAMPLE === (fictional — Sam Rivera. Delete or keep for reference.)

## 1. Identity
- **Name:** Sam Rivera
- **Role / what you do:** Founder/CEO of Northwind, a small AI consulting studio. Runs client delivery + sales.
- **North-star priorities:** (1) Win and deliver paid client work. (2) Build the studio's reputation/brand. (3) Protect deep-work time.

## 2. Task manager
- **Tool:** Todoist
- **MCP server:** todoist-mcp
- **Projects / areas:** `Northwind Clients`, `Sales`, `Brand`, `Admin`, `Personal`
- **Planning tags:** this-week = `@this-week` · next-week = `@next-week` · focus = `@focus`
- **Fallback:** —

## 3. Meeting source
- **Tool:** Granola
- **MCP / skill:** granola-mcp (transcript fetch)
- **Fallback:** manual paste

## 4. Planning surface
- **Tool:** Obsidian
- **Workspace(s):** Work vault — `~/Obsidian/Work` · Home vault — `~/Obsidian/Personal`
- **Weekly plan location:** `Work/Planning/Week Plan DD.MM - DD.MM.md`
- **Action-items location:** `Work/Planning/Weekly Action Items DD.MM - DD.MM.md`
- **Retro location:** `Work/Planning/Retros/Retro DD.MM - DD.MM.md`
- **Project registry:** `Work/PROJECTS.md`, `Personal/PROJECTS.md`

## 5. Meeting processing policy
- **Which meetings:** all
- **Route by:** client, then project
- **Extract:** action items + decisions + tasks-for-others
- **Sensitivity scan:** on

## 6. External task push
- **Delegate to external team?** yes
- **Target:** Notion DB "Acme Build Tasks" (Acme is a client; BuildCo is their dev team)
- **Owner test:** if the work belongs to BuildCo's engineers (bug/feature/UX/to-do), it's an external task — not Sam's.

## 7. Autonomy comfort
- **Profile:** balanced

## 8. Active skills
- All on. `validate` on (Sam pushes to an external team).

## 9. Session-wrap
- **Git auto-commit + push:** on
- **Memory updates:** on
