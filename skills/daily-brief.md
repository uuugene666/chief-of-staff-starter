---
name: daily-brief
description: Morning or before-focus orientation. Pulls calendar, recent meetings, task-manager state, recent project activity. Returns a conversational brief in chat.
---

# daily-brief

**When to invoke:** the user asks "what's on today", "daily brief", "what should I focus on", or runs it at start of session for orientation.

Resolve all tool bindings from `CONFIG.md` (task manager, meeting source, planning paths).

## Inputs

- **Task manager** (CONFIG §2 — e.g. Things, Todoist, Notion):
  - Today's scheduled / due items
  - Items tagged *focus now* (CONFIG §2 planning tags)
  - Items tagged *this week*
- **Calendar** (if an MCP is connected — defer if not): today's events with attendees.
- **Meeting source** (CONFIG §3): last 24h of meetings.
- **Recent project activity:**
  - Recent appends to per-project `CONTEXT.md` files
  - The current `Weekly Action Items DD.MM - DD.MM.md` (CONFIG §4 path)
  - The current `Week Plan DD.MM - DD.MM.md` (CONFIG §4 path)

## Output

**Conversational brief in chat. NO file write by default.**

1. **What's on today** — calendar (if available), top 3 tasks, anything overdue.
2. **What just happened** — 1–3 bullets summarizing meetings from the last 24h, with project tags.
3. **What you owe people** — tasks tied to people, or recent action items where the user is responsible.
4. **What's pulling for attention** — focus items, blockers, deadline-driven items.
5. **Honest signal** — if something's slipping (an item rolled 3+ weeks, or a pattern from `MEMORY.md`), flag it.

Keep it ~150–300 words. Plain language. Sections only if useful — a single paragraph if the day is light.

If the user asks to save the brief, append it into the current Week Plan as a `## Daily — YYYY-MM-DD` section (Tier B per save).

## Tier

A read-only by default. B for save.

## What this skill does NOT do

- Does not write a separate daily file (chat-only by default).
- Does not modify the task manager.
- Does not regenerate STATUS or Weekly Action Items — that's `process-meetings` or `project-status-update`.
