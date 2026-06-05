---
created: 2026-01-01T00:00
modified: 2026-01-01T00:00
type:
  - prioritization
tags:
  - starter-template
---

# Prioritization — Learned Rules and Signal Log

Paired with `PRIORITIZATION.md` at the repo root. `PRIORITIZATION.md` is the canonical framework; this file accumulates the signals that evolve it.

## Rules

*Curated. Read by daily-brief, weekly-priorities, and process-meetings task triage (this-week vs defer). Updated via heavy reflect with Tier B approval.*

### Weighting tiebreakers (in order)

*(Seed these from your CONFIG §1 north-star priorities + a leverage heuristic. Evolve from signals.)*

1. **Irreversible deadlines first.** A hard external deadline trumps most things until it's met.
2. **Revenue-bearing client work before internal initiatives** when calendar pressure is high.
3. **User-only tasks before delegable** — if a teammate can do it, it doesn't go on the user's weekly unless it's a gate.
4. **Strategic before tactical** — one hour on positioning > one hour on follow-up emails unless the email is itself a gate.
5. **North-star pull** — when two items are otherwise equal, surface which of the CONFIG §1 priorities each pulls toward. Do not score numerically.

**Override:** an explicit user-set monthly priority beats deadline-driven elevation. Deadline elevation reorders WITHIN a priority band, not across an explicit user-set top priority.

### Demotion signals

- If the user says "defer", "this can wait", "not this week" → capture the item and why, and weight similar future items lower.
- If he repeatedly defers a project's items (3+ weeks running), flag the project in daily-brief: "this keeps slipping — is it still a priority?"

### Elevation signals

- If the user says "this is blocking", "this goes first" → capture and use as evidence for the relevant project/category weight.
- Explicit deadline mentions elevate automatically.

### Plan structure & sizing

*(Canonical text lives in `PRIORITIZATION.md ## Plan structure & sizing`.)*

- **Priorities are unscored focus anchors; tasks are the only scored unit.** A task per priority is preferable, not mandatory — a priority can exist before its task surfaces during the week.
- **Decomposition rule** — outcome-sized items become a week-completable step OR a `STATUS.md` milestone, never a bare checkbox. The agent decomposes in enrich mode.
- **Capacity cap ~60% (~10–12 tasks)** + buffer for meeting-driven output. A 100%-sized plan structurally reads as ~40% done at week's end.
- **Zombie highlight by-proposal** — 3+ weeks of zero movement → surface it, the user decides kill/delegate/defer one-by-one. Never auto-drop.

## Watch List

*Sub-threshold patterns observed but not yet promoted to rules. Heavy reflect increments evidence count on each run; promotes when a pattern hits 3+ signals (or a judgment override for high-impact, low-evidence cases).*

<!-- Format: - first-seen-date — "<pattern description>" — N signals so far. Note. -->

## Signal Log

*Append-only. Written Tier A on priority corrections. **Replace the EXAMPLE line below with real signals as they accumulate.***

<!-- Format: - YYYY-MM-DD | <action> | "<item or project>" | <context> | reason="<short>" -->

- 2026-01-01 | direction | "the top of the plan is priorities, not tasks — don't measure completion by the top" | context=EXAMPLE weekly retro | reason="EXAMPLE — top of plan = unscored focus anchors; the task layer beneath is the only scored unit. (Delete this line; replace with real signals.)"
