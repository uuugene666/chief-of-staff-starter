---
created: 2026-01-01T00:00
modified: 2026-01-01T00:00
type:
  - PRIORITIZATION
tags:
  - starter-template
---

# PRIORITIZATION — Chief of Staff framework

*Canonical prioritization framework. Claude-facing — read by `daily-brief`, `weekly-priorities`, `process-meetings` Phase 5 (task-manager triage). Evolved via `reflect` with Tier B approval (CONFIG §7). Signals that inform evolution live in `learnings/prioritization.md`.*

*Monthly plans are the strongest signal. When an active monthly plan (`<Month> Plan.md`) is on disk, its P1–Pn ordering overrides the `Active commitments` section below for the duration of that month. Reconcile any drift during `weekly-priorities`.*

*Source-of-truth files in your planning surface (CONFIG §4) — read these at session start when priority routing matters:*
- *`<planning-path>/Monthly Planning/<Month> Plan.md`* — current monthly anchor
- *`<planning-path>/Weekly Planning/Week Plan DD.MM - DD.MM.md`* — current week's hand-drafted priorities (the user authors the "Week Priorities & Targets" block at top)*

---

## North-star

Every priority pulls toward one or more of **your 1–3 north-star priorities (from CONFIG §1)**. Read the user's north-star from CONFIG §1 (and their own goals notes if they keep any). These are the owner's personal values — do not invent them; pull them from config.

> **Illustrative example (fictional persona — replace with the real user's north-star from CONFIG §1):**
> Sam Rivera, founder of the AI studio "Northwind", might set:
> 1. **Win and deliver client work** — immediate revenue, billable delivery, runway.
> 2. **Build the studio's brand** — scalable positioning, IP, reputation, pipeline.
> 3. **Protect deep-work time** — focus blocks, creative/strategic output, sustainability.

No single initiative usually covers all of them. That gap is a common source of FOMO and is the thing to surface honestly, not paper over.

When two items are otherwise tied, surface which north-star each serves. Do not compute a numeric score.

## Active commitments ranked (current)

*Order reflects weight when there's time pressure. Review on every weekly-priorities run. Anchored to the active monthly plan — see the current `<Month> Plan.md` for the live P1–Pn.*

This section is **filled in per user** from their active monthly plan. Keep it as a small ranked list (P1–Pn) where each row is:

- **Pn — <priority name>** — one-line description of the outcome / scope, plus which north-star (CONFIG §1) it serves.

> **Illustrative example (fictional — replace entirely):**
> 1. **P1 — <client> delivery** — ship the current engagement milestone for <client>; weekly working sessions with the external build team (CONFIG §6). (Win client work.)
> 2. **P2 — Brand / pipeline** — studio positioning refresh, content, warm-intro engine. (Build brand.)
> 3. **P3 — New client acquisition** — partnership activation, outreach, pricing pitch refresh. (Build brand / revenue leverage.)
> 4. **P4 — Existing pipeline** — close-or-walk on open deals; partner offers. (Win client work.)
> 5. **P5 — Passion / IP projects** — article drafts, internal tooling, research tracks. (Protect deep work / express.)
> 6. **P6 — Personal & health** — family, admin, health, finances. (Personal / enabler.)

**Standing commitments not in the monthly plan but still weighted:**

- **Leadership / management** — owner-only gate on team velocity; unblocks the revenue priorities. Always-on.
- **Paused tracks** — any priority the user has explicitly paused (e.g. an "upside, not load-bearing" bet). Do NOT surface paused tracks as candidate priorities in daily-brief / Phase 5 triage until the user reactivates them.
- **Internal initiatives** — delegable programs (e.g. webinars, internal education). Surface only if blocking.
- **Parked projects** — surface only if the user mentions them.

**Current week priorities (from the hand-drafted Week Plan top block — overrides month-level for this week only):**

Read the "Week Priorities & Targets" block the user drafts at the top of `Week Plan DD.MM - DD.MM.md` (CONFIG §4). Those P1/P2 lines override the month-level ranking for the current week only. Do not invent them.

## Plan structure & sizing (locked)

*Applies to Week and Month plans. Derived from a multi-week retrospective pattern: baseline completion tends to hold a stable ~40% every week while ~50–60% of actual output is meeting-driven; outcome-sized items roll for months while the concrete tasks under them ship.*

**Priorities vs tasks — two layers, only one is scored.**
- The **top of the plan = Priorities** (outcomes or directional bets). They are **focus anchors, never scored.** Their job is to pull tasks toward them.
- The **task layer beneath = the only scored unit**, tagged `#P1`/`#P2` by the priority it serves.
- A task per priority is **preferable at planning time but not mandatory** — work often emerges from the week's meetings. A priority with no task beneath it is fine when in-week work is expected; surface it as a **decomposition candidate**, don't force a task.

**Decomposition rule (the heavy/light law).** Any planned item that cannot be completed within the week (an *outcome*, not a *task*) must be either (a) decomposed into a concrete week-completable next step, or (b) tracked as a milestone in the project's `STATUS.md` — **never left as a bare checkbox in the weekly plan.** During `weekly-priorities` enrich mode, CoS actively performs this decomposition rather than passing outcome-sized lines through. (Evidence pattern: outcome-sized lines like "baseline metrics in production" miss for months as bare outcomes while the concrete tasks under them all ship.)

**Capacity cap.** Plan the Monday task list to **~60% of realistic capacity (~10–12 tasks)**, explicitly reserving buffer for the meeting-driven ~40–50% that lands every week. A plan sized to 100% is mathematically guaranteed to read ~40% complete at retro.

**Zombie highlight (by proposal — advisory, never auto-act).** At Monday planning, CoS **highlights** any item rolled **3+ weeks with 0 movement** and proposes kill / delegate / Someday for each. The user decides one-by-one — items are never auto-dropped and never silently re-listed. (Enforces the Demotion triggers below.)

## Tiebreakers (in order)

When two candidate items are close:

1. **Irreversible deadlines win — except against explicit user P1.** Client deadlines, legal/compliance dates, contract dates (cutover dates, integration windows, immigration windows) elevate items within their priority band. They do NOT override an explicitly-set monthly P1. If the monthly plan says P1, P1 stays P1.
2. **Revenue-bearing client work before internal initiatives** when the week is full.
3. **Owner-only before delegable.** If a team member or contractor can take it, it doesn't go on the owner's weekly plan unless it's a gate.
4. **Strategic before tactical.** One hour on positioning > one hour on follow-up emails unless the email is itself a gate.
5. **North-star alignment** — surface which north-star (CONFIG §1) each item pulls toward and let the user choose.

## Demotion triggers

Flag in daily-brief or weekly-priorities when these fire:

- **Slip pattern** — item unresolved across 3+ WAI files. Propose kill / delegate / block focus hour.
- **Repeated defer** — the user defers an item 2+ weeks running. Ask explicitly: still a priority?
- **Calendar-absent** — project hasn't appeared in meetings or the task manager (CONFIG §2) in 30+ days but is still marked active. Ask if it should be archived.

## Elevation triggers

- **Explicit deadline in the next 14 days** — auto-elevate to top of weekly.
- **Blocking language from the user** ("this is blocking", "nothing else matters until X") — capture, weight the project up.
- **External dependency resolved** — if a client finally unblocks, the next-step item jumps.

## Retro scoring formula (Formula B)

The weekly Retro score uses a transparent, reproducible formula. No fuzzy "vibe" scoring, no strategic-win bonus that can't be checked against numbers.

**Formula B:** `Score = P1% × 0.7 + P2% × 0.3`

Where:
- **P1%** = (P1-tagged items completed from Monday baseline) / (P1-tagged items in Monday baseline) × 100
- **P2%** = (P2-tagged items completed from Monday baseline) / (P2-tagged items in Monday baseline) × 100
- Untagged baseline items are **informational, not scored** (most are admin / family / personal — not weekly priorities).
- Mid-sprint additions (task-manager items completed but not in Monday baseline) are **informational, not scored** — diagnostic of responsiveness, not Monday-baseline execution.

**Required Retro structure (bullet-only short form, ~150 lines max):**

```markdown
# Weekly Retro DD.MM – DD.MM

## Score: X.X/10
- **P1:** X/Y = N% ✓ list completed items inline · open: list open items
- **P2:** X/Y = N% ✓ list completed items inline
- **Untagged baseline:** X/Y = N% (informational) ✓ list completed inline
- **Mid-sprint completed:** N items (M% of all completions, informational)
- **Total WP completions:** N
- **Formula:** `P1% × 0.7 + P2% × 0.3 = (N×0.7) + (M×0.3) = X.X`

## What shipped (strategic wins, narrative)
- 3-6 bullets, ONE LINE each, the strategic/architectural moves of the week
- No paragraphs. No multi-sentence bullets.

## By Project
| Project | WP done | Note |
|---|---|---|
| **Project name** | N | One-line summary of what shipped; key items inline; flag multi-retro slips |

- Required section. One row per active project. Note column: one-line summary of what shipped + key items inline; flag multi-retro slips (e.g., "4th retro 0 movement").
- Include projects with 0 completions when they're multi-retro stuck (visibility on stuck tracks).

## Patterns
- 4-7 bullets, ONE LINE each (a single short paragraph if a pattern genuinely needs it, but default is one line)
- Include meta-patterns (workflow signals, self-improvement loop firings)

## Slips (genuinely stuck — multi-week)
- One line per item — "Item — N retros late" or "Item — committed YYYY-MM-DD, still open"

## Questions for next week (DD.MM – DD.MM)
- 5-8 bullets, ONE LINE each, the open threads / decisions deferred / time-sensitive items
- These feed Monday planning directly

---

*Sources line — one paragraph footer with the queries / files used. Note any failures (API truncation, mismatches) here so the audit trail is preserved.*
```

**Format discipline:**
- **No prose paragraphs in the retro body.** Bullets only. If you need a multi-line thought, split into multiple bullets.
- **Max ~150 lines total.** If approaching that limit, cut harder — the retro is a skimmable artifact, not an essay.
- **Strategic depth → narrative bullets.** Architecture decisions, investor signals, partnership moves go in the "What shipped" section as one-line bullets.
- **By-Project table is required** — one row per active project (incl. multi-retro-stuck zero-completion ones for visibility). Note column = one-line summary of what shipped + key items inline.
- **Critical caveats / API failures → Sources footer**, not a separate section.

**What Formula B deliberately excludes:**

- **Strategic-win bonus.** Strategic moves (investor calls, partnerships, architecture locks) are captured in the narrative section of the Retro, not the score. Score reflects execution against committed plan; strategic depth lives in the patterns + questions sections.
- **Mid-sprint completions.** Mid-sprint task-manager adds are diagnostic (capture in the breakdown for visibility) but don't count toward the score.

**Edge cases to watch:**
- Week with 0 P1 items → fall back to P2% × 1.0 with a note.
- Week with very small N (e.g., 2 P1 items, 1 completed = 50% looks artificially noisy) → flag in retro and don't over-interpret single-item swings.

## Task-manager mapping

When task-manager triage runs (CONFIG §2), use this framework to decide:
- **This week** — top 3–5 from active commitments + anything with deadline ≤7 days
- **Next week** — items 4–8 from active commitments without deadlines
- **Defer / Upcoming** — below top 8, or waiting on external
- **Drop** — slip pattern projects, offers on request, in-meeting completions

## Revision history

*Update via `reflect` heavy (CONFIG §7). Append a dated line each time the framework changes.*

- (seed) Starter version. Active-commitments ranking, north-star, and current-week priorities are filled in per user from their monthly plan and hand-drafted Week Plan top block.
