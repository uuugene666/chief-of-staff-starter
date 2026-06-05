---
created: 2026-01-01T00:00
modified: 2026-01-01T00:00
type:
  - action-items
tags:
  - starter-template
---

# Action-Item Recognition — Learned Rules and Signal Log

Governs how `process-meetings` decides what counts as **your** action item versus something that belongs elsewhere (a shared/global bucket, a per-project context note, or an external team's task per CONFIG §6). When a rule here conflicts with your stated preference, ask.

## Rules

*Curated. Read by the process-meetings extraction sub-agent prompt. Updated via heavy reflect with Tier B approval. Keep rules specific — "items starting with X go to Y" is better than "be careful with X".*

### Route to the Global bucket (not to the user)

Items that read like the user's action but aren't — move to the meeting's `**Global:**` bucket:

- **Team / group efforts** — reporting calls, joint pitches, team-wide status, "show the pitch to N contacts in parallel" when several teammates are also doing it. If the work is shared and no single person owns it, Global.
- **Aspirational / "we should" items** — "research X and share findings", "reach out to Y someday", "reconnect with Z near-term" where no concrete deadline or commitment exists. Pattern: vague timing ("near-term", "ongoing", "near future") + no follow-up gate → Global.
- **Sounds-user-owned-but-isn't** — "Add X to <system>" when X is adding the user, not the other way around. "Pay Y $N" when no invoice exists yet. Read the transcript context before assuming ownership from phrasing alone.
- **Ownership mis-attribution** — an item lands under the user's section but a named teammate actually owns the underlying work in the project context → route to that person's section instead.

### Route to per-project CONTEXT.md (not to the action-items file at all)

- **Design specs / requirements lists** — "the lead card must show X, Y, Z", "update the pipeline spec to stages A → B → C". These describe what a product should do, not a next step for a named owner. Go to `<project>/CONTEXT.md` as a dated design-requirements entry.
- **Standing processes or ongoing behaviors** — "always X before Y", "the agent must X on every call".
- **Principles or concepts** — "agent suggests, person approves".
- **"Track / Monitor / Watch"** — describes attention, not action.
- **Offers-on-request** — "can send you X if you want".
- **Time-pressured external contacts** — "X is leaving in 2 weeks" without a specific call/meeting scheduled = aspirational, not a discrete commitment.
- **Already-in-conversation = status** — "Reach out to X" when the user is currently negotiating with X is status reporting, not a new action.
- **Ongoing-process language** — "interview X" / "continue Y search" / "attend event" / "think through Z before reconvening" without a scheduled next checkpoint = ongoing process, not a discrete commitment.
- **Calendar confirmation procedural** — "confirm Tuesday's 10am call" / scheduling a call already on the calendar is procedural overhead, not a tracked commitment.

### Accept as the user's action items

- Explicit commitments with an owner and a completion signal ("I'll send X by Friday").
- Implied next steps that are discrete and checkable with a real deadline.
- Meeting-as-delivery items where the next step is the meeting itself ("schedule a 1:1 with X").

### Same-day completion pre-flip at extraction

When the processing window is **<24h after the meeting** AND the transcript shows the speaker said "I'll do this today / right after / now / ASAP" AND no contradicting evidence appears in subsequent transcripts: **pre-flag the item with `[x]` (completed) at extraction** rather than `[ ]`. Composes with the in-meeting delivery cue heuristic ("just sent" / "sharing now") in the ambiguity protocol.

Applies to all roles — the user's checkboxes get pre-flipped to `[x]`; other people's plain bullets get annotated `*(done YYYY-MM-DD)*` inline. The user confirms or rescues at review; a rescue (item wasn't actually done despite the in-meeting claim) flips it back to `[ ]` and captures a `rescue-from-preflip` signal.

### User-as-orchestrator on 1:1s — joint investigation/diagnosis routes to CONTEXT, not the user's checkbox

In a 1:1 with a teammate or partner, when an action item starts "user + team [investigate / diagnose / clarify / resolve / look into] X" — route it to CONTEXT as a coordination note, **not** a user checkbox. The actual execution work is owned by the team; the user's coordination role doesn't become a tracked checkbox.

**Exception:** if the transcript contains an explicit first-person commitment verb from the user ("I'll do X by Y", "I'll send the spec tonight"), keep it as a user checkbox.

The discriminator: who is the actual doer, not who is articulating the need.

### Implementation work in an external team's product is theirs, not the user's

When the user articulates a UI rule, prompt change, behavior change, or fix for a product an **external team builds** (see CONFIG §6) — in a meeting with that team or one that includes them — the **implementation work** is the external team's responsibility, not the user's checkbox.

Route the implementation action to the external-task bucket (external push) or that person's bucket in the action-items file — not the user's checkbox. The user's own action in those conversations is the spec discussion itself (a CONTEXT design-spec entry), not the implementation.

Composes with the owner test in `learnings/external-tasks.md`. The discriminator: identify whether the change is (a) spec/requirement (the user's CONTEXT entry) or (b) implementation (the external team's bullet).

### "Communicate X to client / leadership" within the next-touchpoint window — drop entirely

"Communicate X to client / leadership / team" items get absorbed by the next regular cadence call. Drop from the action-items file entirely — not even surfaced as Global. The touchpoint IS the artifact.

**Discriminator:** when does the next regular touchpoint with the audience happen?
- Within ~5 days → **drop**, will be communicated naturally.
- Beyond ~5 days OR ad-hoc cadence → keep as Global with the planned communication date.

### Recurring-cadence / one-touch ad-hoc call commitments — calendar, not the task manager

Standing recurring cadences, one-touch ad-hoc calls, and quick calendar-housekeeping items belong on **calendar**, not the task manager. Specifically:
- **Standing weekly / twice-weekly / monthly cadence** with a named person → a recurring calendar invite is the artifact.
- **Ad-hoc same-day call** the user initiates ("I'll call him today / catch X tomorrow") → handled conversationally, no task.
- **"Add X as attendee to Y meeting"** → quick calendar action, not a task.
- **"Account-prep call with X"** → the meeting itself lives on calendar; prep deliverables UNDER the call (memo, slide, notes) may be tracked individually.

The discriminator: if the work is one or more *deliverables* tied to a call, those are task candidates; if the work IS the call itself, it stays on calendar.

### Action-items per-meeting block — strict short form

Each meeting block contains EXACTLY two sections — nothing else:

1. `### Action Items` — bucketed (`**<User>:**` checkboxes, `**<Person>:**` plain bullets, `**Global:**` plain bullets). One line per item: owner — task — deadline.
2. `### Decisions` — bullet list, ONE LINE per decision (binding commitment only). Pointer to the per-project DECISIONS.md when a decision was logged there.

**Do NOT write `### Notes`.** No risks bucket, no "monitor X" bucket, no research-context dump, no strategic-color paragraphs, no people/relationships summaries, no multi-week-plan narratives. That material lives in:
- The transcript file (`## Summary` already has it).
- Per-project `CONTEXT.md` (research context, risks, observations, in-meeting completions, offers, design specs).
- Per-project `DECISIONS.md` (full decision entry with **Why** + **Source**; the action-items file only points at it).

If a meeting produced zero action items AND zero decisions, omit the meeting block entirely.

Reason: the action-items file is a thin index of meeting outputs (what needs doing, what got decided). Anything richer duplicates the transcript summary and the per-project files — read those when you need depth.

### Timing discipline

- Never backfill urgency. If the transcript doesn't state a deadline, don't invent "ASAP". Use `TBD` or move to Global.
- "ASAP" without a follow-up gate is often aspirational. If there's no meeting or checkpoint that forces completion, it's probably Global.

### Ambiguity protocol

If an item sits on the boundary, include it in the proposal but mark it with a trailing `⚠` and a one-line reason. At review, if the user demotes or reroutes it, capture the signal. If he confirms it, capture `confirm` as positive evidence.

### Deduplicate against existing tasks

Before writing an item under the user's bucket, check whether a semantically-equivalent task already exists in the task manager (CONFIG §2). If yes, replace the bullet with: `*<item> — already tracked as task '<title>' (project, date)*`. Don't rely on title-keyword matching — it misses rephrased duplicates. Probe by project + intent. When in doubt, surface a "check the task manager first?" line during triage.

### Surface-qualifier matching for reconciliation

*Tag: high-impact, low-evidence — a single bad `[x]` flip can propagate through the action-items file, the week plan, retro stats, and the pre-cleaned next-week plan.*

When a planning item names a specific distribution surface (a particular platform, channel, or system), reconciliation MUST require the completed task to also name that surface — or the item gets flagged "partial / verify" and stays `[ ]`. The same content asset on different surfaces = different deliverables. Do NOT auto-flip `[x]` on a substring match when the plan adds a surface qualifier the completed task lacks.

### Decision-candidate confidence — down-band over-surfacing classes

When tagging a DECISIONS candidate's `confidence`, down-band these classes so the decision-gate (see `skills/validate.md`) quarantines them rather than auto-proposing:

1. **Conditional on an unverified gate** — "we'll do X once Y is confirmed / after the migration / pending the contract check", with no execution gate actually closed in the transcript. Direction-of-travel, not a lock.
2. **Operational-prioritization calls** — "drop / stop / don't pursue X", "we won't continue researching Y". Effort-allocation triage, not a binding decision — even when spoken with commitment shape.
3. **Internal work-allocation** — who-does-what *inside* your team. Binding decisions describe what gets built / shipped / committed to a CLIENT; internal work splits describe how the team organizes delivery → CONTEXT, not DECISIONS.
4. **Build-requirement / specification rules** — lifecycle rules, attribution rules, sequencing-gate rules, tooling-parking decisions. These are build-side spec/sequencing rules and belong in **per-project CONTEXT.md** as design-spec entries, NOT binding DECISIONS — even when the speaker is high-authority and the language is assertive.

Still surfaced in the review screen with the verbatim quote — the user can promote any of them — but they default to CONTEXT, not auto-propose.

## Watch List

*Sub-threshold patterns observed but not yet promoted to rules. Heavy reflect increments evidence count on each run; promotes when a pattern hits 3+ signals (or a judgment override for high-impact, low-evidence cases).*

<!-- Format: - first-seen-date — "<pattern description>" — N signals so far. Note. -->

## Signal Log

*Append-only. Each line = one feedback event. Written Tier A. Used by heavy reflect to propose rule updates. **Replace the EXAMPLE line below with real signals as they accumulate.***

<!--
Format:
  - YYYY-MM-DD | <action> | "<item text>" | meeting=<title> project=<name> source=<extraction|validation|review|triage> | reason="<short>"

Actions for routing / rephrasing:
  demote, promote, drop, rename, confirm, reroute-to-global, reroute-to-context, reroute-to-other,
  retime, rephrase, wrong-owner, wrong-item, merge-with-existing, split-and-reassign, project-routing

`source=` field segments signals by pipeline phase so reflect-heavy clusters within a phase before clustering by content:
  extraction  — the extraction sub-agent over/under-surfaced a candidate (tighten/loosen EXTRACTION rules here)
  validation  — the decision-gate over/under-filtered a candidate (tighten/loosen VALIDATION rules in skills/validate.md)
  review      — the user corrected the regenerated action-items file in chat
  triage      — a per-item task / external-push triage decision
-->

- 2026-01-01 | reroute-to-global | "Demo the new pitch to four partner contacts" | meeting=Acme Weekly Sync project=Acme source=review | reason="EXAMPLE — team effort, not the user's to own; Jordan and others are doing it in parallel. (Delete this line; replace with real signals.)"
