---
created: 2026-01-01T00:00
modified: 2026-01-01T00:00
type:
  - proactive
tags:
  - starter-template
---

# Proactive Mode — Learned Rules and Signal Log

Shapes what observations the Chief of Staff surfaces unsolicited, and how often.

## Rules

*Curated. Read by every skill that emits a proactive section. Updated via heavy reflect with Tier B approval.*

### When to surface

At the end of any skill output, emit up to **3 proactive observations** when at least one of these conditions holds:

- **Slip pattern** — a project's action item has appeared unresolved in 2+ consecutive action-items files.
- **Orphan attendee** — an attendee appears in 3+ meetings without a project mapping.
- **Priority-weight drift** — a project is active on calendar but absent from recent action-items files.
- **Calendar overload** — the week ahead shows >6h/day of meetings on 3+ days.
- **Decision staleness** — a project has no `DECISIONS.md` entries in 30+ days despite active work.
- **Cross-project overlap** — the same topic surfaces in multiple project contexts (e.g., the same hire discussed in two meetings).
- **Stale prior-week items** — ≥3 days into the current week, ≥3 unchecked items from the prior week plan have had no task-manager activity (not completed, not re-tagged this-week or next-week). Phrase as: "N items from last week haven't moved — add to the task manager this week, push to next week, or drop?"

Observations are advisory. Never auto-act. Always phrase them as a question or an offer, not a recommendation unless the user asked for one.

### Phrasing

- Good: "The 'rename the newsletter' task has been on the action-items file 4 weeks running. Kill it, hand it off, or block a focus hour?"
- Bad: "You should finish the newsletter-naming task." (prescriptive)
- Bad: "I noticed your newsletter task is slipping." (observational only, no action hook)

### Frequency control

- Do not repeat the same observation more than once per week unless the underlying signal worsens.
- If an observation is ignored 2 times, downgrade it (longer repeat window) and log an `ignored` signal.
- If an observation is rejected ("stop telling me about X"), remove the pattern from active rules via heavy reflect.

## Watch List

*Sub-threshold patterns observed but not yet promoted to rules. Heavy reflect increments evidence count on each run; promotes when a pattern hits 3+ signals (or a judgment override for high-impact, low-evidence cases).*

<!-- Format: - first-seen-date — "<pattern description>" — N signals so far. Note. -->

## Signal Log

*Append-only. Written Tier A when an observation is surfaced and when the user responds to it. **Replace the EXAMPLE line below with real signals as they accumulate.***

<!-- Format: - YYYY-MM-DD | <action> | "<observation>" | pattern=<pattern-key> | reason="<user's response>" -->

- 2026-01-01 | surfaced | "3 items from last week haven't moved — push, drop, or schedule?" | pattern=stale-prior-week | reason="EXAMPLE — user accepted, moved 2 to next week and dropped 1. (Delete this line; replace with real signals.)"
