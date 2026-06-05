---
name: weekly-priorities
description: Combined look-back on prior week + Socratic priority drafting + new Week Plan in existing format, plus a planning-day task-manager sync. Includes optional rich retro section.
---

# weekly-priorities

**When to invoke:** the user asks "weekly plan", "weekly priorities", "plan for this week", "let's do weekly", typically Friday or Monday. Also triggers at the monthly horizon (e.g., "monthly plan") — same two-mode pattern applies, scaled to the month.

## Two modes — resolve BEFORE doing anything else

Per CLAUDE.md "Two modes for plans" heuristic:

1. **Draft-for-me** — the user asks you to create from scratch. Propose structure in chat, iterate until approved, then write the file.
2. **Enrich-my-draft** — the user wrote the plan manually and wants your additions. **Default going forward.** Audit their draft and surface what's missing — meetings they forgot, open WAI items, decisions, task-manager commitments, slip patterns, calendar milestones. Do NOT restructure, reorder, or overwrite their priorities. Return proposed additions + flagged gaps in chat. They integrate manually OR approve a full rewrite.

If ambiguous, ask which mode before touching anything.

## Inputs

- **This week's Week Plan** if already drafted by the user (enrich mode) — `<planning-path>/Weekly Planning/Week Plan DD.MM - DD.MM.md` (your planning surface, CONFIG §4)
- **Prior week's Week Plan** — for look-back diff
- **Next week's Week Plan** if it exists — to check what's been moved forward
- **`Weekly Action Items DD.MM - DD.MM.md`** if present — recent meeting-derived actions (candidates for the plan, never auto-included)
- **Recent `CONTEXT.md` appends** across active projects — what happened this week
- **Your task manager** (CONFIG §2). Pull, using the planning tags defined in CONFIG §2:
  - the *this-week* tag — items currently tagged for the week (still-open + recent state)
  - the *next-week* tag — items already pushed to next week
  - the *focus-now* tag — current high-priority
  - scheduled-for-today items
  - **completed items per tag** — authoritative source for completions (use the task manager's reliable completed-query for retro / reconciliation; avoid any "recent logbook" view that silently truncates — verify your task manager's completed query returns the full set before trusting it)
- **PROJECTS.md** (CONFIG §4) for project context / routing
- `PRIORITIZATION.md` for ordering logic
- MEMORY.md for active projects, task-manager conventions, priority hierarchy
- `RECONCILIATION.md` for the data-flow contract between task manager ↔ WAI ↔ Week Plan ↔ Retro

## Pipeline

### Phase 1 — Pre-retro reconciliation (mandatory, in order)

**Don't proceed to retro narrative (Phase 1.5) until 1.1–1.4 are complete.** The retro is editorial; the reconciliation is mechanical. Mixing them produces narratives built on incomplete data.

#### Step 1.1 — Pull authoritative completed-set from your task manager

**Use your task manager's reliable completed-query, filtered client-side by completion date.** Do NOT use a "recent logbook" / truncating view as the source of truth — if it silently caps results, completions get dropped from the retro.

Required tag queries (run all, deduplicate by item ID):
- completed items with the *this-week* tag → filter to Mon→Sun of closing week
- completed items with the *focus-now* tag → same window
- completed items with the *next-week* tag → same window (catches pre-staged items completed this week)
- Optionally also completed `P1`-tagged items if you suspect untagged completions

Sanity check: compare the total count vs any "recent" view your task manager exposes. If the recent view returns materially fewer items than the full query union, expect more missing items — query additional tags or projects.

Build the **`completed-set`** ONCE per RECONCILIATION.md §4.D critical rule. Re-use the same set across 1.2 and 1.3.

#### Step 1.2 — Propagate completions to Weekly Action Items

Walk `<planning-path>/Weekly Action Items/Weekly Action Items DD.MM - DD.MM.md` for the closing week. For each user-owned `[ ]` item:
- Normalize per RECONCILIATION.md §5
- If a normalized title matches an item in `completed-set` → flip `[ ]` → `[x]` and append `(completed YYYY-MM-DD)`
- Bump `modified:` frontmatter

Tier A — mechanical pass, no per-item approval. Walk any mirrored WAI Week block (e.g. a client-engagement copy) similarly.

#### Step 1.3 — Propagate completions to Week Plan

Walk `<planning-path>/Weekly Planning/Week Plan DD.MM - DD.MM.md`. For each `[ ]` item:
- Normalize per RECONCILIATION.md §5
- If a normalized title matches `completed-set` → flip `[x]` and append `(completed YYYY-MM-DD)`
- **Honor the user's manual annotations:** items marked `(postponed)`, `(dropped)`, `(cancelled)`, or already `[x]` stay as the user marked them — never auto-overwrite their intent

Flag any vault-`[x]`-but-task-manager-`[ ]` mismatches in chat for the user's call (don't auto-resolve — could be either direction: completed outside the task manager, or the task-manager item is stale).

Tier B per file (one approval batch).

#### Step 1.4 — Surface reconciliation summary to the user

Before writing the retro, present to the user:
- Total task-manager completions in window, broken down by tag (e.g., "21 this-week + 4 untagged = 25 total")
- Count + list of `[x]` flips applied to WAI
- Count + list of `[x]` flips applied to Week Plan
- Any vault-vs-task-manager mismatches still open (vault `[x]` + task manager `[ ]`)
- Any ambiguous matches requiring the user's call

Get the user's confirmation OR corrections. **Only after confirmation** → proceed to Phase 1.5.

### Phase 1.5 — Retro narrative (was Phase 1)

Walk last week's Week Plan as the **frozen Monday baseline** (now reconciled per Phase 1). Diff it against the task-manager end-state:

- **Completed** — `[x]` in plan (either user-marked or Phase 1.3 auto-flipped)
- **Postponed** — `[ ]` with `(postponed)` annotation OR still `[ ]` AND carrying the *next-week* tag in the task manager
- **Dropped / cancelled** — `[ ]` with `(dropped)` / `(cancelled)` annotation OR no longer carrying the *this-week* / *next-week* tag and not completed
- **Added during the week** — task-manager items in `completed-set` that were NOT in Monday's baseline (mid-week additions — these are diagnostic of meeting-driven flow vs Monday-planned execution)
- **Targets achieved** — for each top-of-plan priority, did the underlying outcomes ship?

Surface unresolved-but-still-relevant items as candidates for the new plan. Don't auto-include them — the user chooses.

If the user wants a rich retro file, write `Retro DD.MM - DD.MM.md` in `<planning-path>/Retros/` using existing convention. Frontmatter (strict four-key schema):
```yaml
---
created: YYYY-MM-DDTHH:MM
modified: YYYY-MM-DDTHH:MM
type:
  - Retro
tags:
  - ai-generated
---
```
**Retro structure is bullet-only short-form (~150 lines max).** Sections: (1) Score + breakdown block; (2) What shipped (3-6 bullets, one line each); (3) **By Project table (required — one row per active project, incl. multi-retro-stuck zero-completion ones for visibility)**; (4) Patterns (4-7 bullets, one line each); (5) Slips (one line per genuinely stuck multi-week item); (6) Questions for next week (5-8 bullets, one line each); (7) Sources footer (one paragraph, includes data-source caveats if any). **No prose paragraphs in the body. No standalone Narrative section. No Completion Numbers section (redundant with Score block).** Tier B per save.

**Scoring is formula-driven (generic default):** `Score = P1% × 0.7 + P2% × 0.3` where P1%/P2% are from Monday-baseline completions only. Untagged baseline + mid-sprint additions are informational, not scored. Strategic wins go in "What shipped" bullets, not the score. See `PRIORITIZATION.md ## Retro scoring formula` for the full canonical structure template + format-discipline rules. Adjust the weights to taste — the formula is a starting default, not a mandate.

### Phase 2 — Thinking-partner mode

Before drafting or enriching, ask Socratically (one or two questions, not a quiz):
- "What's the single most important outcome for this week?"
- "What's likely to slip if you don't protect it?"

Apply leverage heuristic per CLAUDE.md: revenue impact, delegability, strategic vs tactical, effort. Surface tradeoffs. Don't compute a score.

Reference the user's priorities (from MEMORY.md / PRIORITIZATION.md, and the user's higher-level priorities/identity notes, if any). Note which the week pulls toward and whether one is being starved.

### Phase 3 — Generate or enrich the Week Plan

**Frontmatter** (strict four-key schema — no custom keys). Preserve the user's existing frontmatter when enriching; only update `modified`:
```yaml
---
created: YYYY-MM-DDTHH:MM
modified: YYYY-MM-DDTHH:MM
type:
  - Planning
tags:
---
```

**Plan structure & sizing (canonical in `PRIORITIZATION.md ## Plan structure & sizing` — read it before enriching):**
- **Priorities (top) are unscored focus anchors; tasks (beneath) are the only scored unit.** Task-per-priority is preferable at planning but not mandatory — a priority may stand without a task when in-week work is expected; surface it as a decomposition candidate.
- **Decomposition rule.** Outcome-sized items (can't finish in a week) get broken into a concrete week-completable next step OR tracked as a `STATUS.md` milestone — never a bare checkbox. In enrich mode, actively decompose rather than passing outcome lines through.
- **Capacity cap ~60% (~10–12 tasks).** Reserve buffer for the ~40–50% meeting-driven output that lands every week.
- **Zombie highlight (by proposal).** Highlight items rolled 3+ weeks with 0 movement, propose kill/delegate/someday; the user decides one-by-one. Never auto-drop.

**File structure:**

1. **Top — Priorities & Targets.** The user's manual draft. Numbered list of focus areas / outcomes — **directional anchors, not scored.** Sub-bullets for sub-targets. **Never reorder or change without explicit approval.** In enrich mode, you may suggest tweaks (e.g., "P3 is already done — mark complete?") or flag a priority with no task beneath it as a decomposition candidate — in chat, never directly edit.
2. **Task Plan**, organized by project section (mirror existing convention; don't introduce new sections unless the task manager has a project not yet represented — then add it). Sections mirror the user's task-manager projects (CONFIG §2) — e.g. Family & Admin / General / `<client>` / a fundraising track / the studio / Blog / a side project / Personal — plus any new task-manager projects.
3. **Within each section:**
   - `#P1` items first — directly serve a top-of-plan priority
   - `#P2` items next — partially aligned
   - Untagged items below
   - `[x]` completed items at the bottom of the section, preserved as-is
4. **Tags inline** as `#P1` / `#P2`, not `[P1]` (brackets can break in Markdown renderers like Obsidian). Preserve each task's original language as-is.

### Phase 3.5 — Planning-day task-manager sync (Tier B per-item) — **parity rule**

**Trigger.** The Monday/planning-day session, OR when the user says "Monday plan", "Monday sync", "weekly planning", "week start", "let's plan the week". Also runs when this skill is invoked on the planning day.

**Outcome contract:** after this phase, **Week Plan task list ≡ the task manager's *this-week* tag**. Bidirectional strict equality:
- Every *this-week*-tagged item appears exactly once in the Week Plan task sections.
- Every Week Plan task (excluding the top priorities header) corresponds to exactly one *this-week*-tagged item.
- No orphans on either side after the user's per-item triage completes.

**Why parity matters:** the end-of-week diff (added / completed / postponed / cancelled) is only meaningful if the Monday baseline accurately reflected what was committed. If the planning surface drifts to the task manager and the vault file becomes a stale parking-lot doc, the retro's "0% baseline completion" framing becomes structurally broken.

Once the Week Plan structure is approved, reconcile vault ↔ task manager:

1. **Pull the *this-week* tag from the task manager** — every item should have a home in the Week Plan, organized by project section.
2. **Pull the *next-week* tag from the task manager** — any item showing up in this week's Week Plan but tagged *next-week* gets removed from this week (already moved forward).
3. **Identify orphans (both directions):**
   - Vault items NOT in the task manager's *this-week* or *next-week* tag → flag numbered (1, 2, 3...) for the user's one-by-one decision: (a) add to the task manager this week, (b) push to next week, (c) drop / already done.
   - Task-manager *this-week* items NOT in the Week Plan → flag for the user's call: (a) add to the vault under appropriate project section, (b) re-tag to *next-week* / unscheduled if no longer committed, (c) confirm intentional asymmetry.
   - Also check next week's vault file — if an orphan is already there, prefer move-only (don't duplicate the task-manager item).
4. **Add missing tasks to the task manager** — items in the vault not yet in the task manager, per the user's call. Tier B per-item, exact project name (CONFIG §2).
5. **Apply P1/P2 reordering** within each section based on the top priorities.

**Post-sync state (this is the frozen baseline for the retro):**
- Week Plan task list ≡ the task manager's *this-week* tag (strict equality, verified by recount after step 4)
- Bump `modified:` frontmatter on the Week Plan file
- Optionally write a one-line note at the top: `*Synced YYYY-MM-DD HH:MM — N items locked.*`

**During the week (don't mutate the frozen baseline):**
- Mid-week NEW commitments go to the task manager only (with the *this-week* tag). Don't back-edit the Week Plan — they'll surface as "added during the week" at retro time.
- Mid-week COMPLETIONS just get checked off in the task manager. Don't manually flip the Week Plan; the retro Phase 1.3 reconciliation pass propagates those at week-end.
- Mid-week POSTPONEMENTS / DROPS that the user wants tracked: annotate in the vault file with `(postponed)` / `(dropped)` / `(cancelled)` next to the line. These are the user's manual marks; the retro respects them and does not auto-flip.

**End-of-week (retro time):** Phase 1.1–1.4 of this skill runs the reconciliation that turns the baseline into a marked-up record of the week.

### Phase 4 — Pre-clean next week (optional)

If a `Week Plan DD.MM - DD.MM.md` already exists for next week (often a stale template duplicate), offer to pre-clean it: replace task sections with items currently carrying the *next-week* tag in the task manager, organized by section. Keep the user's priorities header untouched. Mark the file with a note that this is pre-planning; real planning happens on the planning day.

### Phase 5 — Save

- This week's Week Plan: `<planning-path>/Weekly Planning/Week Plan DD.MM - DD.MM.md`
- Optional retro: `<planning-path>/Retros/Retro DD.MM - DD.MM.md`
- Optional pre-clean of next week: same Weekly Planning folder

Tier B per save — show the user the draft (or a summary diff if rewrite is heavy), get approval, write.

## Output

- Updated this-week `Week Plan DD.MM - DD.MM.md` with #P1/#P2 ordering and task-manager-synced tasks
- Optional `Retro DD.MM - DD.MM.md`
- Optional pre-cleaned next-week `Week Plan DD.MM - DD.MM.md`
- Task-manager changes (new tasks added, items re-tagged) — Tier B per change
- Brief chat summary: priorities, what shipped vs slipped, what was added/moved, any flagged orphans pending decision

## Tier

- B per save (Week Plan, Retro, next-week pre-clean)
- B per task-manager change (add task, re-tag, move between *this-week* ↔ *next-week*)

## What this skill does NOT do

- Does NOT change the priorities at the top of the Week Plan without explicit approval — only suggests edits in chat.
- Does NOT silently push tasks to the task manager outside the planning-day sync or an explicit ad-hoc request.
- Does NOT modify last week's plan beyond reading it (preserves frozen baseline for retro).
- Does NOT touch a separate monthly plan — monthly is its own skill (deferred).
- Does NOT carry forward unresolved WAI items automatically — surfaces them as candidates.
