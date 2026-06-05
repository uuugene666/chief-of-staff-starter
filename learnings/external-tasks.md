---
created: 2026-01-01T00:00
modified: 2026-01-01T00:00
type:
  - external-tasks
tags:
  - starter-template
---

# External-Task Recognition — Learned Rules and Signal Log

**Only active if CONFIG §6 external push is enabled.** Governs how `process-meetings` recognizes **external tasks** — concrete work owned by an external team (e.g. a client's or partner's dev/product team) rather than by you: bugs, feature requests, UX improvements, concrete product needs, and general to-dos (review / draft / create / reply / prepare / investigate). These are a separate output stream from your action items, decisions, and CONTEXT notes; their home is **your external task DB (CONFIG §6)**.

If you don't delegate work to an external team, set CONFIG §6 to "no" and ignore this file — the extraction phase that uses it is disabled.

## Rules

*Curated. Read by the process-meetings extraction sub-agent prompt (inlined under `## External-task extraction rules`). Updated via heavy reflect with Tier B approval. Keep rules specific.*

### What IS an external task

Any concrete piece of work for the **external team** (CONFIG §6). The defining test is **owner**: the work belongs to that team — not to you, and not to your own delivery/strategy side.

Surface a candidate when the transcript contains any of:

- **A bug** — something in the current build behaves incorrectly, is broken, crashes, shows wrong data, or fails. Most common in QA / bug-test / demo / user-testing sessions.
- **A feature request** — a new capability someone asks the product to have.
- **A UX / quality improvement** — a concrete change to existing behavior (copy, layout, flow, performance) someone wants.
- **A concrete product requirement** — a stakeholder or user states a specific need that translates directly to dev work ("the lead card must show X", "reps need a way to Y").
- **A general work item** — anything else the external team needs to do: review a doc, draft a spec, create a mockup, reply to someone, prepare a demo, investigate a question, send an artifact. The verb does not matter; the owner test does.

Meeting type does not matter — a task raised in a stakeholder meeting counts exactly like one from a bug-test session.

### What is NOT an external task

- **Your action items** — work you own → action-items file / task manager, not here. This is the most important boundary now that general work items count: "draft X", "review Y", "reply to Z" are external tasks **only when someone on the external team owns them**. If you own the draft / review / reply, it is your action item. When ownership is genuinely unclear, surface the candidate ⚠ — you route it at triage.
- **Decisions** — binding commitments → `DECISIONS.md`, not here. A decision can *spawn* an external task: log the decision in `DECISIONS.md`, the implementation work is the external task. Surface both.
- **Strategy / direction-of-travel** — "we should explore voice agents someday" is not a dev ticket.
- **Pure deliberation** — when the team is still arguing what the product should do, that's a per-project `CONTEXT.md` design-spec note, not a ticket. Surface as an external task only when the build item is concrete enough to hand to a developer.
- **Your own delivery-side work** — strategy decks, content, eval frameworks you author. Those are your workstreams. (Edge: eval/QA *infrastructure the external team builds* IS an external task; eval *content* you author is not.)

### Owner test — discriminate the roles, don't collapse to two

A simple "you vs the external team" split is often insufficient when several parties are present (you, the external build team, a *separate* tech team inside the client org, and mixed/cross-team work). Discriminate the roles explicitly at extraction:

1. **You** — work you personally own → your action items / task manager, not the external DB.
2. **The external build team (CONFIG §6)** — actual build / code / UX work. The ONLY role that lands in your external task DB.
3. **A separate client-side / partner tech team** — engineers who report into the client's own org, not into your external team. Their work routes to the action-items file as plain bullets + a CONTEXT entry + DECISIONS where binding. **Never** pushed to your external DB.
4. **Mixed / cross-team** — work spans roles 2 and 3. Surface with `⚠ owner-mixed`; default to the role-3 bullet if client-side signals dominate, else escalate.

**Trigger for non-external classification at extraction:** if the speaker/owner is a role-3 (separate client tech team) member, default to non-external-task classification unless the transcript explicitly assigns the work to the external build team. The decision-gate (`skills/validate.md`) enforces this owner test; role-3 work never reaches the external push phase.

### PM / process-hygiene work is not an external ticket

Project-management hygiene tasks — epic structure, sprint goals, acceptance criteria, board grooming, cohort planning, scope-of-work drafting, onboarding planning, status-agenda prep, retros — extracted as external candidates DROP from the external push and route to the action-items file (the owner's bullets or yours, depending on who owns them). These are PM / engagement-ops work, not build work — regardless of how concrete the deliverable. Role-2 means actual build / code / UX work, not project-management process for the engagement.

### Changes to a *different* product/codebase never go to the external board

Product changes owned by a separate codebase or team (e.g. the client's own platform, or a partner system) NEVER go to your external task DB — that board is your external build team's only. These route to the action-items file as that team's bullets. If the work is "you ask them to do X", it's your action item (chase / follow-up), not an external ticket.

**Exception (integrations on the external team's side):** integrations BETWEEN your external team's product and an outside service, built by your external team, DO go to the external DB. The discriminator is which codebase owns the change.

### Overlap with CONTEXT design-specs is allowed

A concrete product requirement can legitimately appear both as a per-project `CONTEXT.md` design-spec entry (the engagement record) and as an external-task candidate (the dev ticket). They serve different systems — do not suppress one for the other.

### Type classification

- `bug` — current build is wrong or broken.
- `feature` — a new capability that does not exist yet.
- `improvement` — an existing capability changed or polished.
- `task` — any other concrete work item (review / draft / create / reply / prepare / send / investigate) that is not a bug, feature, or improvement.
- `other` — genuinely fits none of the four above. Use sparingly; name the category you'd suggest in `description` (`suggested type: <name>`).

When two types are entangled in one transcript line, split into separate candidates.

**Proposing a new type.** The four standard types are not a closed set. When a task is a genuinely distinct *kind* of work that none describe — and `task` would actively mislabel it (e.g. a recurring wave of `Research`, `Design`, or `DevOps` work) — tag it `other` so the coordinator proposes a new type option at triage. Discipline: `task` is the catch-all for general work — only reach for `other` when the task is a different kind, not just hard to phrase.

### Priority inference

- A bug that blocks a workflow, corrupts data, or was called "broken" / "critical" / "blocker" → `high`.
- A clear nice-to-have — "would be nice", "low priority", "someday" → `low`.
- Everything else, or no signal → `unspecified` (omit the priority property rather than guessing).

### Dedup is a triage-time concern, not an extraction-time one

The sub-agent extracts every candidate it sees. The coordinator dedups at triage time against the live external DB. Never drop a candidate because it might already exist — extract everything; the coordinator flags duplicates.

### In-meeting active-dev framing by the external team = likely-already-on-board, default skip

When an external-team engineer, in-meeting, does any of:
- names a **specific near-term ETA** ("next couple of days fix", "1-day ETA", "Monday morning"),
- says **"we are now working on implementing X"** / **"we're on it"**,
- commits to **"I'll add it"** / **"I'll think it through"**,
- **proposes a feature + commits to designing it** in-session,

→ the work is **already on the external board / current sprint**, and a push is redundant.

**Coordinator behavior:** pre-flag with `⚠ likely-already-on-board (in-meeting active-dev signal)` and default to a **skip recommendation**. Still surface it for confirmation — sometimes an in-meeting commit doesn't translate to a board ticket (worth tracking the rescue rate via signals).

### Bug candidates from demos are usually already on the board

External teams that self-track QA usually already have meeting-surfaced bugs on their board; the higher-value pushes are features / improvements / new build asks. For user-pilot / live-demo / sprint-review meeting types, pre-check bug candidates against the team's existing ticket/epic clusters before pushing as new.

### Transcription-fix list

Speech-to-text introduces recurring mis-hearings — fabricated or distorted names, product terms, and numbers — especially in non-English or multilingual transcripts. Maintain a short transcription-fix list (configure it for your language and your recurring mis-hearings: speaker names, product names, internal jargon) and apply it at extraction so a mis-heard token doesn't become a wrong owner or a wrong ticket title.

### Ambiguity protocol

If a candidate sits on the boundary (external task vs CONTEXT design-spec vs your action item), include it and mark it with a trailing `⚠` and a one-line reason. You sort at triage; capture the signal either way.

## Watch List

*Sub-threshold patterns observed but not yet promoted to rules. Heavy reflect increments evidence count on each run; promotes at 3+ signals (or a judgment override for high-impact, low-evidence cases).*

<!-- Format: - first-seen-date — "<pattern description>" — N signals so far. Note. -->

## Signal Log

*Append-only. Each line = one external-task triage event. Written Tier A. Used by heavy reflect to propose rule updates. **Replace the EXAMPLE line below with real signals as they accumulate.***

<!--
Format:
  - YYYY-MM-DD | <action> | "<task title>" | meeting=<title> source=<extraction|validation|triage> | reason="<short>"

`source=` segments signals by pipeline phase (reflect-heavy clusters within a phase before clustering by content):
  extraction  — the sub-agent over/under-surfaced a candidate (tighten/loosen EXTRACTION rules)
  validation  — the decision-gate over/under-filtered a candidate (tighten/loosen VALIDATION rules)
  triage      — a per-item push/skip/dup/drop decision (the original signal source)

Actions for triage:
  push     — approved and pushed as-is
  edit     — pushed after rewording / retype / reprioritize (note what changed in reason)
  skip     — declined: not an external task, or routed elsewhere (already-in-dev / client-tech / user-owned)
  drop     — noise; the extractor should not have surfaced it
  dup      — a duplicate of an existing open row
  promote  — the user added an external task the extractor missed entirely
  confirm  — a ⚠ boundary candidate validated as correct (positive signal)
-->

- 2026-01-01 | skip | "Fix lead-sync mismatch between the two systems" | meeting=Acme Weekly Sync source=triage | reason="EXAMPLE — BuildCo already self-tracks this bug on their board; in-meeting active-dev signal (engineer named a 1-day ETA). (Delete this line; replace with real signals.)"
