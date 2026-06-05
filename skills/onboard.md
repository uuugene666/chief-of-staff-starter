---
name: onboard
description: First-run setup interview. Asks the new user about their tools, projects, and working style, then writes CONFIG.md and tailors which skills are active. Re-runnable any time to reconfigure. MANDATORY TRIGGERS - /onboard, onboard, set up chief of staff, configure, first run, reconfigure, change my tools.
---

# onboard

**Purpose:** Turn this generic starter kit into *this user's* Chief of Staff. You interview them, then write `CONFIG.md` — the single binding layer the whole system reads. Re-running this only rewrites `CONFIG.md`; no other file is mutated.

**When to invoke:** First launch (when `CONFIG.md` still has unfilled `<placeholders>`), or any time the user says "reconfigure / I switched tools / set up onboarding."

## How to run the interview

- **One question at a time.** Use `AskUserQuestion` with concrete options where possible; let the user free-type for names/paths. Do not dump all questions at once.
- **Explain as you go.** One sentence on *why* each binding matters, so the user makes an informed choice.
- **No tool is mandatory except a task manager and a planning surface.** Everything else can be "manual" or "none."
- **Detect what's already connected.** Before asking about a tool, you may check which MCP servers are available in this session and offer the matching option first ("I can see a Things server is connected — use that?").
- Keep it to ~10 minutes. Be warm, plain, direct.

## Interview flow

Walk these in order. Map each answer to a `CONFIG.md` field (section numbers below match the file).

**0. Frame it.** "I'm going to ask a few questions to tailor myself to how you work. Takes about ten minutes. You can change any of this later by running `/onboard` again." Then begin.

**1. Identity → CONFIG §1.** Name. Role / what they do (one line). Their 1–3 north-star priorities — the few things everything should ladder up to. (These drive prioritization.)

**2. Task manager → CONFIG §2.** "Where do your tasks in flight live?" Options: Things, Todoist, Notion, Linear, Asana, plain-markdown. Then:
   - Their project/area names (exact, including any emoji — the agent mirrors them precisely when creating tasks).
   - Their planning tags: which tag means *this week*, *next week*, *focus now*.
   - Is there an MCP server for it? If not → fallback: a markdown task list at a path they choose.

**3. Meeting source → CONFIG §3.** "Where do meeting transcripts come from?" Options: Read.AI, Granola, Fireflies, Otter, manual paste, none. If a tool → note its MCP/skill. If none/manual → `process-meetings` runs in paste mode (user pastes transcript text).

**4. Planning surface → CONFIG §4.** "Where do you think and plan?" Options: Obsidian, Notion, Google Docs, a markdown folder in this repo. Then capture:
   - Workspace(s) and root path(s). Single or multiple (e.g. work + personal).
   - Where weekly plans, weekly action items, and retros should live (offer a sensible default folder pattern).
   - The project registry file(s) — a `PROJECTS.md` per workspace listing active projects. Offer to scaffold an empty one if they don't have it.

**5. Meeting processing policy → CONFIG §5.** Which meetings to process: all / client-only / internal-only / filtered. How to route extracted items: by project / client / attendee. What to extract: action items, decisions, tasks-for-others. Sensitivity scan on/off (flags harmful/private/PII content for their review — never acts unilaterally).

**6. External task hand-off → CONFIG §6 (optional).** "Do you delegate work to an external team or system — e.g. push bugs/features to a dev team's tracker?" If **yes**: which system + location (Notion DB, Linear team, …), and the *owner test* (what makes something *their* task vs the user's). If **no**: record disabled, and turn off `validate`'s external-push and the external-push phase of `process-meetings`.

**7. Autonomy comfort → CONFIG §7.** "How much should I do without asking?" Options:
   - **Conservative** — ask before almost every write.
   - **Balanced** *(recommended)* — auto on append-only logs + session-wrap; ask on file creates, plans, task creation, external pushes.
   - **Autonomous** — auto on logs + session-wrap; routine writes proceed with a single batched confirmation; still ask on external pushes and deletes.

**8. Session-wrap → CONFIG §9.** Git auto-commit + push at end of session? (Recommended on, for backup.) Memory updates on? (Recommended on.)

## After the interview — write & adapt

1. **Confirm before writing** (Tier B). Summarize their answers back in a short table. Get a yes.
2. **Write `CONFIG.md`** — fill sections §1–§9 above the `=== EXAMPLE ===` divider with their real answers. Leave the EXAMPLE block intact (or remove it if they prefer a clean file). Set §8 Active skills based on their stack (e.g. `validate: off` if no external hand-off; `process-meetings: off` if no meeting source).
3. **Scaffold missing files** (Tier B, per-item): an empty `PROJECTS.md` registry per workspace if they don't have one; the planning folders if requested. Do **not** create anything they didn't agree to.
4. **Print an MCP checklist.** For each tool they chose, name the MCP server they need to install and link them to `SETUP.md` §4. Clearly mark which slots are running in manual/fallback mode.
5. **Print a permissions reminder.** Tell them to add a `Read(...)` line in `.claude/settings.json` for their notes path so the agent can read their planning surface.
6. **Offer a first action.** "You're configured. Want a `daily brief`, or should I `process meetings` from your last few calls?"

## Tier

B — `CONFIG.md` write and any file scaffolding are per-save approvals. The interview itself is read-only.

## What this skill does NOT do

- Does not install MCP servers (the user does that — you tell them which).
- Does not modify `CLAUDE.md` or any skill file. All per-user variation lives in `CONFIG.md`.
- Does not invent projects, clients, or people — only records what the user states.
