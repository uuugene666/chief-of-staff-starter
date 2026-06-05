---
created: 2026-01-01T00:00
modified: 2026-01-01T00:00
type:
  - RECONCILIATION
tags:
  - starter-template
---

# Reconciliation — Architecture & Schema

How Chief of Staff keeps **your task manager (CONFIG §2)**, the **Weekly Action Items (WAI)** file, the **Week Plan** file, and the **Retro** in agreement.

Read this file before any reconciliation pass. The mistake-mode it prevents: flipping an item on one surface and forgetting to mirror it on another, because each surface looked authoritative on its own.

---

## 1. Sources of truth

| Source | Type | Authority |
|---|---|---|
| **Task manager (CONFIG §2)** | Tasks (with tags, projects, completion timestamps) | Authoritative for *task state* (open / completed / when / where) |
| **Meeting source (CONFIG §3)** | Meeting transcripts | Authoritative for *what was said in a meeting* |
| **Planning `.md` files (CONFIG §4)** | Derived artifacts | Authoritative for *narrative / decisions / relationships*; checkbox state is *mirrored* from the task manager |

Rule: when checkbox state in a planning file disagrees with the task manager, **the task manager wins**. The planning file is updated to match.

---

## 2. Surfaces (the things that get reconciled)

```
┌─────────────────────────────────────────────────────────────┐
│  TASK MANAGER (CONFIG §2) — task state                      │
│  ──────────────────────────                                 │
│  • Logbook / completed (within window)                      │
│  • this-week tag         ← this week's commitments          │
│  • next-week tag         ← pre-staged for Monday            │
│  • Anytime / Someday     ← parking                          │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ reconciliation walks
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  WEEKLY ACTION ITEMS — Weekly Action Items DD.MM-DD.MM.md   │
│  <planning-path>/                                           │
│  ──────────────────────────                                 │
│  • One file per ISO week (Mon→Sun)                          │
│  • Meeting-driven (each ## block = one meeting)             │
│  • Owner checkboxes only; others = plain bullets            │
│  • Newest meeting on top                                    │
│  • NEVER rolls over open items to next week                 │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  WEEK PLAN — Week Plan DD.MM-DD.MM.md                       │
│  <planning-path>/Weekly Planning/                          │
│  ──────────────────────────                                 │
│  • One file per ISO week (Mon→Sun)                          │
│  • TOP: user's hand-drafted priorities (1–N)               │
│  • BOTTOM: tasks by project section (mirrors task manager) │
│  • Frozen Monday baseline → diffed at retro                 │
│  • Mid-week edits forbidden (drift breaks retro diff)       │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  RETRO — Retro DD.MM-DD.MM.md                              │
│  <planning-path>/Retros/                                   │
│  ──────────────────────────                                 │
│  • End-of-week diff: baseline vs task-manager end-state    │
│  • Categories: done / postponed / dropped / added-mid-week │
│  • Score, patterns, questions for next week                │
└─────────────────────────────────────────────────────────────┘

OPTIONAL PARALLEL — external client-specific surface
┌─────────────────────────────────────────────────────────────┐
│  EXTERNAL PUSH (CONFIG §6) — e.g. <client> task log         │
│  ──────────────────────────                                 │
│  • Rolling per-meeting log (one client's meetings only)    │
│  • ## Week DD.MM - DD.MM headings (Mon→Sun)                 │
│  • Per-meeting block: participants → summary → action      │
│    items per person → decisions → ongoing                  │
│  • DOES NOT follow the WAI no-rollover rule                 │
│  • Machine-parseable for external sync (CONFIG §6)         │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Data flow — meeting → surfaces

```
                Meeting source (CONFIG §3)
                       │
                       ▼
          ┌──────────────────────────┐
          │   transcript fetch       │  (saves transcript .md)
          └──────────────────────────┘
                       │
                       ▼
          ┌──────────────────────────┐
          │   process-meetings       │
          │   (extraction sub-agent  │
          │    per transcript)       │
          └──────────────────────────┘
            │             │             │
            ▼             ▼             ▼
        WAI         External push    Task-manager triage
   (current week   (CONFIG §6, if    (Phase 5 —
    block)          client meeting)   per-item Tier B)
            │
            ▼
   Phase 1.5 — reconcile completions:
   • Pull task-manager completed-set (last 7d)
   • Match against open owner items in current + recent WAI files
   • Propose [ ] → [x] flips (batch approval)
   • Mirror flips to Week Plan if same item exists there
```

---

## 4. Reconciliation events (when, what, how)

### A. Phase 1.5 — process-meetings reconcile (Tier A)

**Trigger:** every `process-meetings` run, before Phase 2.

**Inputs:**
- Task-manager completions in the last 7d (all tags)
- All open owner `[ ]` items in current week's WAI + previous week's WAI
- Optional: new transcript content (if a transcript explicitly confirms completion of an older item)

**Match keys:**
1. Exact title match (after normalization — strip emoji, trim, lowercase)
2. Fuzzy title match (substring or shared keyword cluster) — flag as candidate, require approval
3. Date sanity: task-manager completion timestamp within the WAI item's source-meeting window or after

**Output:** batch list of proposed `[ ] → [x]` flips, presented numbered for one-by-one approval.

**Cross-surface mirror:** for every flip approved, also flip the matching row in:
- Current Week Plan file (if the item is also there)
- External push surface (CONFIG §6) (if it's that client's item)

### B. Monday task-manager sync (Tier B per-item) — **parity rule**

**Trigger:** Monday morning planning session, OR the user says "Monday plan / Monday sync / weekly planning / week start", OR `weekly-priorities` skill runs on a Monday.

**Direction:** bidirectional reconcile between **Week Plan task list** and the task manager's **this-week tag (CONFIG §2)**.

**Outcome contract:** after this sync, **Week Plan task list ≡ task-manager this-week tag** — strict bidirectional equality. Every this-week item appears once in the Week Plan; every Week Plan task corresponds to one this-week task-manager item. This parity is what makes the end-of-week diff (added / completed / postponed / cancelled) meaningful. Without parity, the retro narrative is built on a baseline that doesn't reflect what was actually committed.

**Steps:**
1. Pull all items tagged *this-week* in the task manager → list A
2. Pull all `[ ]` items from Week Plan file → list B
3. **In A, not in B** → drafted in task manager but not in the plan; ask whether to add to plan under appropriate project section, OR re-tag to *next-week*/*anytime* if no longer committed
4. **In B, not in A** → planned in the file but not in the task manager; create task with project mirror (per-item approval, exact project name — CONFIG §2)
5. **In *next-week* tag** → ask whether to retag *this-week* (most cases yes — that's the staging buffer)

**Post-sync verification:** recount both surfaces and confirm equal item counts. Bump `modified:` frontmatter on the Week Plan file. Optionally write a one-line note at the top: `*Monday-sync'd YYYY-MM-DD HH:MM — N items locked.*`

**After Monday sync — DO NOT MUTATE THE WEEK PLAN BASELINE:**
- Mid-week new commitments → task manager only (with *this-week* tag). Surfaces as "added during the week" at retro time.
- Mid-week completions → check off in the task manager only. Retro Phase 1.3 reconciliation propagates to the Week Plan at week-end.
- Mid-week postpone/drop/cancel the user wants tracked → manually annotate the Week Plan line with `(postponed)` / `(dropped)` / `(cancelled)`. Retro respects these annotations and does not auto-flip.

### C. Mid-week — ad-hoc creation

**Trigger:** the user says "add this to my tasks" OR a new meeting produces an owner item.

**Action:** create the task (Tier B per-item, exact project name — CONFIG §2). **Do not** add to the frozen Week Plan. The retro will surface it as "added during the week."

### D. Retro pass — end of week (Tier B)

**Trigger:** the user asks for retro / week wrap.

**Mandatory pre-stage (D0) before D1 mutates anything — see `skills/weekly-priorities.md` Phase 1.1–1.4 for the canonical version:**

A retro fails if D1 runs against an incomplete completed-set (some task managers' "logbook" queries silently truncate and drop real completions). The fix: a 4-step pre-reconciliation pipeline that runs BEFORE D1 and D2.

#### D0.1 — Pull authoritative completed-set

**Use a filtered completed-by-date query per tag, NOT a single "logbook" call** if your task manager's logbook is known to truncate (CONFIG §2). Cross-check counts.

Required queries (run all, dedupe by unique ID, filter client-side to Mon→Sun of closing week):
- completed items tagged *this-week*
- completed items tagged *focus-now* (if used)
- completed items tagged *next-week*
- Optionally completed items tagged *P1* if you suspect untagged completions

Compare the total count against a broad logbook/period query. If they differ materially, expect more missing items — query additional tags or projects. Build `completed-set` ONCE.

#### D0.2 — Propagate to WAI

Walk `Weekly Action Items DD.MM - DD.MM.md` for the closing week. Flip `[ ]` → `[x]` for every owner item matching `completed-set` (normalized per §5). Append `(completed YYYY-MM-DD)`. Tier A.

#### D0.3 — Propagate to Week Plan

Walk `Week Plan DD.MM - DD.MM.md`. Same match-and-flip pass. **Honor the user's manual `(postponed)`/`(dropped)`/`(cancelled)` annotations** — never auto-overwrite intent. Flag file-`[x]`-but-task-manager-`[ ]` mismatches in chat for the user's call. Tier B per file.

#### D0.4 — Surface reconciliation summary to the user

Present counts + lists + mismatches before proceeding. Get the user's confirmation OR corrections. **Only then proceed to D1.**

---

After D0 completes, the retro pass runs in two distinct sub-stages. Stage D1 mutates the *previous* Week Plan file in place. Stage D2 generates the Retro narrative from the now-marked-up plan. Don't blur them — D1 is mechanical, D2 is editorial.

#### D1. Completion-marking pass (mechanical)

Walks every plan/WAI surface from the closing week and marks each line's outcome. After D1, the Week Plan file becomes a frozen, accurate record of what shipped.

**Inputs:**
- Task-manager completions where `completed` ∈ [Mon 00:00, Sun 23:59] of the closing week → **completed-set**
- Task-manager current state for tasks still open (this-week / next-week / anytime) → confirms postponed vs dropped
- Optional: user-confirmed "dropped" calls (items killed rather than rolled)

**Steps (run once, in order):**

1. **Build `completed-set` ONCE.** Single completed-set query for the full week window. Do not re-query.
2. **Walk Week Plan `[ ]` items in order:**
   - Normalize the line per §5
   - If a normalized title is in `completed-set` → flip `[ ]` → `[x]`
   - Else if the user has called the item dropped → keep `[ ]`, append `(dropped)`
   - Else → keep `[ ]`, append `(postponed)`
3. **Walk WAI owner `[ ]` items same way.** WAI never rolls — annotation goes only on the closing week's file.
4. **Walk external-push owner `[ ]` items same way** (CONFIG §6) for any blocks dated in the closing week.
5. **Bump `modified:` frontmatter** on each touched file.

**Annotation conventions (use exactly these — they render clean in Markdown):**

```markdown
- [x] Partnership terms call — terms locked #P1
- [x] Client onboarding — multi-day intensive #P1 (initial session 05-03; continues next week)
- [ ] Publish article #P1 (postponed — Tuesday post)
- [ ] Naming #P1 (postponed)
- [ ] Outreach research #P2 (dropped — superseded by in-person test)
```

Rules for the parens annotation:
- `(postponed)` — default when not done and rolling forward
- `(postponed — <reason>)` — when there's a concrete reason worth recording
- `(dropped)` — only when the user has explicitly called it dead
- `(dropped — <reason>)` — same with concrete reason
- For partial wins, use `[x]` + `(<what shipped> — <what's still open continues next week>)` rather than splitting the line

**What NOT to do in D1:**
- Don't re-order items
- Don't add or remove lines
- Don't edit text other than the checkbox + a trailing parens annotation
- Don't touch already-`[x]` items
- Don't touch the priorities section at the top

#### D2. Retro narrative (editorial)

Reads the now-marked-up Week Plan + WAI files (D1 output) and generates the Retro file.

**Steps:**
1. Compute completion stats from the marked-up Week Plan: `[x]` count, `[ ] (postponed)` count, `[ ] (dropped)` count, mid-week additions (tasks created+completed in window with no plan line).
2. By-project breakdown table.
3. Patterns section — 5–8 observations across the week. Cross-reference DECISIONS.md and project STATUS.md when relevant.
4. Score (1–10) per the Formula B retro scoring in `PRIORITIZATION.md`, with one-paragraph justification.
5. Questions for next week — 4–8 open threads / decisions deferred.

The Retro file is generated, not edited in place. Always a new `Retro DD.MM - DD.MM.md` in `<planning-path>/Retros/`.

#### D3. Rollover into next week's plan (only if the user's rule is "everything rolls over")

Separate from D1/D2. Triggered when the user approves the Week Plan for the new week.

- For every `[ ] (postponed)` item in the closing-week plan, add a matching line to the new-week plan in the same project section.
- Items marked `(dropped)` do NOT roll. They die at week-close.
- New items from this week's meetings (tasks created mid-week with the *this-week* tag) roll into the new week's plan.
- After rollover, the Monday task-manager sync (§4.B) reconciles the new plan against the *this-week* tag.

**Critical rule:**
> Build `completed-set` ONCE at the start of D1. Walk every surface against the same set. Don't re-query the task manager between surfaces — that creates window/scope drift and you miss items. *Specifically*: do not query while walking WAI, then re-query while walking Week Plan. A mismatched window means the WAI flip uses one completed-set and the Week Plan flip uses a different one — same item, missed mirror.

---

## 5. Match-key normalization

When comparing a task-manager title to a planning-file line:

```
1. Strip leading "[ ]" / "[x]" markdown
2. Strip leading/trailing whitespace
3. Strip leading owner tag (e.g. "[OWNER]")
4. Strip emoji project markers if present
5. Strip trailing parens annotations: (postponed), (sched 05-04), etc.
6. Strip trailing #P1 / #P2 priority tags
7. Lowercase
8. Collapse multiple spaces → single space
```

Then:
- **Exact match** (after normalization) → auto-propose flip
- **Fuzzy match** (e.g. a short line vs the same line with a trailing qualifier appended) → propose with explicit highlight, require explicit approval
- **No match** → don't touch; surface as "task-manager completion not in plan" in retro

---

## 6. Failure modes (and how this schema prevents them)

| Failure | Root cause | Prevention |
|---|---|---|
| Item flipped in WAI but not Week Plan | Two separate reconcile passes, each on its own surface | **§4.D Critical rule** — build completed-set once, walk every surface |
| Same item in WAI two weeks in a row | WAI rollover violation | **§2** — WAI never rolls; rollover happens only in Week Plan |
| Mid-week task addition shows up as "completed on time" in retro | Week Plan was edited mid-week | **§4.B** — Week Plan is frozen Monday → retro; ad-hoc adds go to the task manager only |
| External-push surface auto-truncated past weeks | WAI no-rollover rule misapplied to the external client log | **§2** — the external push surface is rolling, append-only, different rule |
| Task created twice | Phase 5 triage didn't dedup | **§4.B step 4** — pre-dedup query before create |
| Retro misses a completed task | Window drift between completed-set query and Week Plan walk | **§4.D Critical rule** |
| Identity-shaped facts written into WAI | Wrong surface choice | (out of scope here — see CLAUDE.md) |

---

## 7. Update protocol for this file

This file documents the reconciliation contract. Changes to it = changes to Claude's behavior across multiple skills (`process-meetings`, retro, Monday sync).

- Tier B (per-update with diff) — the user approves before edit (CONFIG §7)
- Mirror any rule change here to the relevant skill file (`skills/process-meetings.md`, etc.)
- Append a changelog entry for any structural change
