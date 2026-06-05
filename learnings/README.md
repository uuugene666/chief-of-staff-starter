---
created: 2026-01-01T00:00
modified: 2026-01-01T00:00
type:
  - README
tags:
  - starter-template
---

# learnings/

Feedback substrate that makes the Chief of Staff self-improving. Each file pairs **learned operating rules** with **a log of the evidence that produced them**, so the agent gets better at *your* preferences over time instead of repeating the same mistakes.

Each file has three sections:

- **`## Rules`** — curated, stable. Read by skills at runtime to shape behavior. Updated via `reflect` (heavy) with Tier B approval (see `CLAUDE.md` → Autonomy tiers).
- **`## Watch List`** — sub-threshold patterns observed once or twice but not yet promoted to rules. Heavy reflect increments the evidence count on each run; promotes when a pattern hits 3+ signals (or a judgment override for high-impact, low-evidence cases). Bridges the gap where 1–2-occurrence signals would otherwise disappear into the log and be forgotten.
- **`## Signal Log`** — append-only raw feedback. Written by skills (Tier A) when the user corrects a proposal. Consumed by `reflect` (heavy) to distill new rules. **Starts empty** — each file ships with one clearly-marked EXAMPLE line showing the format; delete it once real signals accumulate.

## Signal line format

```
- YYYY-MM-DD | <action> | "<item text or target>" | <context keys> | reason="<short reason>"
```

- `<action>` values vary per file:
  - action-items.md: `demote`, `promote`, `reroute-to-global`, `reroute-to-context`, `drop`, `confirm`, `rename`
  - prioritization.md: `reweight`, `tiebreak`, `defer`, `elevate`, `direction`
  - proactive.md: `surfaced` (suggestion the user accepted), `ignored`, `rejected`
  - workflow.md: `correction` (how a skill ran), `praise` (worked well, keep doing)
  - external-tasks.md: `push`, `edit`, `skip`, `drop`, `dup`, `promote`, `confirm`
- `<context keys>` — `meeting=<title>`, `project=<name>`, `skill=<skill name>`, or freeform
- `reason` — the user's words or a faithful paraphrase, not editorial

## What writes here

- `process-meetings` feedback step → `action-items.md`
- `weekly-priorities` and `daily-brief` priority corrections → `prioritization.md`
- Any skill with a proactive nudge → `proactive.md` (accept/ignore/reject)
- Any skill meta-correction ("stop doing X in process-meetings") → `workflow.md`
- `process-meetings` external-task triage (only if CONFIG §6 external push is enabled) → `external-tasks.md`

## What reads here

- Every skill reads the relevant `## Rules` section at start. Sub-agent prompts inline the relevant rules.
- `reflect` (heavy) reads all `## Signal Log` sections.

## Rule promotion

Heavy reflect runs a two-step classification:

1. **Match against existing rules first.** For each new signal, classify whether it matches an existing `## Rules` entry. If yes → log it as evidence under that rule (no proposal). This prevents proposing meaningless wide-net rules when signals actually decompose into multiple existing sub-rules.

2. **Cluster unmatched signals by reason, not just action.** Two signals with the same `action` field but different reasons are two different patterns. Cluster on the `reason` text (or the topic of the reason) — group when 3+ unmatched signals share a pattern.

Then:
- Cluster of 3+ unmatched signals with the same pattern → promote to `## Rules`. Tier B approval per proposal; batch approval (`apply all` / `apply first 3`) supported.
- Cluster of 1–2 unmatched signals → log to `## Watch List` with a one-line description and current evidence count.
- Existing rules that have accumulated 5+ confirming signals → mark as "validated" in the rule body so the provenance is visible.

**High-impact, low-evidence override.** A rule may be promoted before 3 signals if it is load-bearing (cost of being wrong > a few minutes of re-work) and at least 1 signal is strong. Tag the rule body `high-impact, low-evidence` so the provenance stays honest. Use sparingly.

## Rule demotion

Rules that stop matching (the user overrides them 2+ times) are flagged during heavy reflect for review. Propose removal or rephrasing. Tier B.
