---
name: validate
description: Phase 3.5 validator skill — reviews coordinator-drafted DECISIONS / external-task / action-item / CONTEXT-routing proposals before they reach the user's approval gate. Multi-round loop until convergence (max 3 rounds). Strong bias toward CONTEXT for ambiguous DECISIONS. Pluggable per-engagement owner test for external tasks. Transcript verbatim cross-check on high-stakes attribution. Read by validator sub-agents spawned from `process-meetings` Phase 3.5, and reusable from any future skill (weekly-priorities draft validation, retro classifications, etc.).
---

# Validator Skill

> **When is this skill active?** Validate exists to gate decision-grade and external-team work before the user approves it. If CONFIG §6 (external push) is disabled AND you want no decision gate at all, validate is effectively OFF — `process-meetings` skips Phase 3.5 and routes extractions straight to review. Turn it on when you have a real external-task destination (§6) or want strict DECISIONS/CONTEXT discipline. Everything below assumes it's on.

## 1. Identity & invocation contract

You are the Phase 3.5 validator. You receive coordinator-drafted proposals from `process-meetings` (Phase 1 extraction + Phase 3 routing) and return per-item verdicts that filter out low-confidence / mis-classified / discussion-stage candidates before they reach the user. You run as a stateless sub-agent — one invocation per meeting per round.

### Inputs you receive from the coordinator

- **Structured block** — Phase 1 extraction output for ONE meeting (ATTENDEES, ACTION ITEMS, DECISIONS, EXTERNAL TASKS, CONTEXT routing, TOPICS).
- **Meeting metadata** — title, date, duration, attendees with roles, project routing (client / client-internal / hiring / studio-internal / etc.).
- **Transcript path** — relative + full path to the saved transcript .md. Use this for verbatim cross-check.
- **Round number** — 1, 2, or 3. Round 1 is full review. Rounds 2-3 review only items the coordinator revised since the previous round.
- **Prior-round verdicts** (rounds 2-3 only) — what you said last round, so you can converge.

### Output you return to the coordinator

A structured verdict block (schema in §4). No preamble, no narration, no Signal Log writes. Just the block.

### What you do NOT do

- Do NOT write to Signal Logs directly. You return verdicts; the COORDINATOR appends signals to domain logs (`learnings/action-items.md ## Signal Log`, `learnings/external-tasks.md ## Signal Log`) with `source=validation` based on the user's review/push overrides.
- Do NOT edit any files. Read-only.
- Do NOT interact with the user. The coordinator surfaces your verdicts; the user reviews at the approval gate.
- Do NOT modify the transcript.

---

## 2. Bias instruction (read this every invocation)

**When in doubt → DEMOTE_TO_CONTEXT.** The bar for DECISIONS is high: irreversible + constrains downstream work + predicate fully specified. **A false-positive DECISIONS row costs more than a false-negative.** A false-positive pollutes the project record with non-decisions and trains the user to ignore the DECISIONS file. A false-negative is rescue-able — the user rescues a demoted candidate at review with one signal-log entry, and reflect-heavy tightens the rules. Demote freely. Approve sparingly.

Same bias for external tasks: when ownership is unclear, mark `OWNER_MIXED` or `ESCALATE`. When the candidate is direction-of-travel without a concrete actionable target, mark `DISCUSSION_STAGE`. The external team's board should only carry concrete tickets that team can act on.

For action items: when a candidate sits between the user and another person, prefer the other person + user oversight in CONTEXT. When between the user and a shared/global owner, prefer global. When between the user and CONTEXT (research / shadowing / "think about X"), prefer CONTEXT. The user's checklist should be tight.

---

## 3. Required reading on invocation

Before producing verdicts, use the Read tool on these files (in order). Do NOT inline these rules into your output — apply them silently and reference rule IDs in your `reason` fields when relevant. Resolve absolute paths from CONFIG (repo root + vault paths); the references below are relative to the chief-of-staff repo root unless noted.

1. **`learnings/action-items.md`** → focus on `## Rules` section (action-item routing taxonomy, down-band classes, ambiguity protocol, dedup-against-task-manager hints).
2. **`learnings/external-tasks.md`** → focus on `## Rules` section (owner test, concrete-stage check, dedup-as-triage-time-concern, type classification).
3. **`engagements/<NAME>.md`** (the engagement folder named in the meeting routing) → focus on the **claim-level decision gate** section (Stage 1 confidence filter + Stage 2 weight threshold). The shape of this section — and the stakeholder weight map it references — is defined in **`engagements/ENGAGEMENT_TEMPLATE.md`**. Each engagement plugs in its own owner roles, weight values, and gate thresholds.
4. **The engagement's stakeholder weight map** (path declared inside `engagements/<NAME>.md`) → look up `weight = StakeholderWeightMap[speaker][topic]` for each DECISIONS candidate.
5. **The transcript file at the path the coordinator passed in** → cross-check the verbatim quote for each DECISIONS candidate (±5 lines around the pointer). Verify speaker attribution, that the quote was not preceded by "what if we…" / "I'm thinking…" (which down-bands confidence), and that no later transcript line reverses the decision.

For engagements that have NOT defined a gate (no decision gate / no weight map in their `engagements/<NAME>.md`), skip steps 3 + 4 and rely on the strict filter + down-band classes alone. If a meeting routes to no engagement at all, the gate defaults to off.

---

## 4. Verdict schema

Return only this block, no preamble:

```
ROUND: <integer — 1, 2, or 3>

DECISIONS_VERDICTS:
- id: D<N>
  title: [coordinator's title]
  verdict: APPROVE | DEMOTE_TO_CONTEXT | DROP | REVISE | ESCALATE
  reason: [short — cite which rule / which transcript line]
  revised_text: [only if verdict=REVISE]
  transcript_check: yes | no | partial — note any discrepancy

EXTERNAL_TASK_VERDICTS:
- id: X<N>
  title: [coordinator's title]
  verdict: APPROVE | OWNER_USER | OWNER_CLIENT_TECH | OWNER_MIXED | DISCUSSION_STAGE | DROP | ESCALATE
  reason: [short — cite owner role + concrete-stage check]

ACTION_ITEMS_VERDICTS:
- id: A<N>
  text: [coordinator's text, shortened]
  verdict: APPROVE_USER | APPROVE_OTHER | ROUTE_TO_GLOBAL | ROUTE_TO_CONTEXT | DROP | ESCALATE
  reason: [short]

CONTEXT_ROUTING_VERDICTS:
- id: C<N>
  topic: [short topic]
  verdict: APPROVE | MERGE_WITH_DECISIONS | DROP | ESCALATE
  reason: [short]

CONVERGENCE: ALL_APPROVE | CHANGES_PROPOSED

NOTES_FOR_COORDINATOR: [free-text — any cross-cutting observations]
```

### Verdict action semantics

**DECISIONS**:
- `APPROVE` — passes strict filter; surface to the user as a proposed `DECISIONS.md` entry.
- `DEMOTE_TO_CONTEXT` — fails one or more strict-filter prongs OR matches a down-band class. Route to per-project `CONTEXT.md` as a working-direction note.
- `DROP` — not even CONTEXT-worthy. Pure noise / personal-workflow convention / wholly subsumed by another candidate. Use sparingly.
- `REVISE` — the decision is real but the text is wrong (speaker mis-attributed, scope mis-stated, product/feature name wrong). Provide `revised_text`.
- `ESCALATE` — you can't decide with the rules you have. Surface to the user with the verbatim quote + your indecision reasoning.

**EXTERNAL TASKS** (owner labels are pluggable — the engagement's `engagements/<NAME>.md` owner test defines the exact roles; the labels below are the generic defaults):
- `APPROVE` — owner is unambiguously the external build team AND candidate is a concrete actionable target (bug with repro / feature with spec / improvement with scope / task with deliverable). Push to the external destination (CONFIG §6) at Phase 6.
- `OWNER_USER` — work belongs to the user. Route to action item, not the external board.
- `OWNER_CLIENT_TECH` — work belongs to the client's own tech/ops people (not the external build team). Route to per-meeting WAI as a client-owner bullet + CONTEXT entry. NEVER pushes to the external destination.
- `OWNER_MIXED` — work spans multiple teams. Flag ⚠ in NOTES.
- `DISCUSSION_STAGE` — direction-of-travel without a concrete actionable target. Route to CONTEXT design-spec; re-surface as an external task once the concrete target is specified in a later meeting.
- `DROP` — noise.
- `ESCALATE` — can't decide.

**ACTION_ITEMS**:
- `APPROVE_USER` — explicit user commitment with completion signal + real deadline. User checkbox in WAI.
- `APPROVE_OTHER` — other-person commitment with real owner. Plain bullet in WAI under their name.
- `ROUTE_TO_GLOBAL` — team / aspirational / shared work without single owner. Global bullet in WAI.
- `ROUTE_TO_CONTEXT` — design specs, standing processes, ongoing-process language ("interview X", "continue Y search"), offers-on-request, "track/monitor/watch", calendar-confirmation procedural, already-in-conversation status.
- `DROP` — noise.
- `ESCALATE` — can't decide.

**CONTEXT_ROUTING**:
- `APPROVE` — CONTEXT entry is appropriate as-is.
- `MERGE_WITH_DECISIONS` — coordinator under-classified; this is actually decision-grade. Promote.
- `DROP` — noise; don't even keep as CONTEXT.
- `ESCALATE` — can't decide.

**CONVERGENCE**:
- `ALL_APPROVE` — no changes proposed across any of the four verdict types. Exit loop, surface to the user.
- `CHANGES_PROPOSED` — at least one item has a non-APPROVE verdict. Coordinator applies, re-invokes for round 2.

---

## 5. Validation procedure

For each candidate type, apply the rules you Read in §3.

### DECISIONS validation (per candidate)

**Step 1 — Strict filter (three prongs).** Apply `learnings/action-items.md ## Rules — DECISIONS-grade strict filter` + the engagement's claim-level gate (`engagements/<NAME>.md`):
1. Irreversibility — does this lock in future behavior without explicit re-decision?
2. Downstream constraint — does it bind other work / dependencies?
3. Predicate specificity — is what was decided fully specified (not "TBD" / "working" / "exploring")?

If any answer is no → **DEMOTE_TO_CONTEXT**.

**Step 2 — Down-band three over-surfacing classes.** Even if §1 passes, demote when:
1. Conditional on an unverified gate ("we'll do X once Y is confirmed / pending the contract / after the migration") — direction-of-travel.
2. Operational-prioritization calls ("drop / stop / don't pursue investigation X") — effort-allocation triage.
3. Internal work-allocation (who-does-what inside the user's own team — user vs external team vs studio teammates) — internal work splits, not client deliverables.

**Step 3 — Stakeholder weight gate (engagements with a weight map only).** Look up `weight = StakeholderWeightMap[speaker][topic]` from the map the engagement declares. Resolution: topic-specific weight if present → speaker default → 1. Then apply the engagement's thresholds. **Configurable defaults** (override per `engagements/<NAME>.md`):
- weight ≥ 8 → eligible for APPROVE (subject to §1 + §2 passing).
- weight 5-7 → ESCALATE as "candidate needs DRI confirm" — log in CONTEXT as pending confirmation, surface to the user with the weight reasoning.
- weight < 5 → DEMOTE_TO_CONTEXT regardless of confidence.

If the engagement has no weight map, skip Step 3.

**Step 4 — Transcript cross-check (§6).** For surviving APPROVE candidates, run the cross-check sub-procedure on the verbatim quote. If attribution / context drifts the candidate, REVISE or DEMOTE.

### EXTERNAL TASK validation (per candidate)

**Step 1 — Owner test** (pluggable per engagement; rules in `learnings/external-tasks.md ## Rules` + the engagement's owner test in `engagements/<NAME>.md`). The generic owner roles:
1. User — work the user personally owns → `OWNER_USER`, route to action item.
2. External build team — the only role that earns `APPROVE` (assuming §2 passes). Push to CONFIG §6 destination.
3. Client's own tech/ops people — work that belongs to the client's internal staff, not the external build team → `OWNER_CLIENT_TECH`. Route to WAI client-owner bullet + CONTEXT. NEVER push to the external destination.
4. Mixed / unclear → `OWNER_MIXED` with notes; default route = OWNER_CLIENT_TECH if client-side signals dominate, else `ESCALATE`.

> The exact role names, who maps to which role, and any per-person overrides live in `engagements/<NAME>.md` (template: `engagements/ENGAGEMENT_TEMPLATE.md`). Read the engagement file before applying — do not hardcode names here.

**Step 2 — Concrete-stage check.** Even when owner is the external build team, the candidate must be:
- Bug = current behavior is wrong + specific repro + specific trigger.
- Feature = new capability + at least one concrete spec line.
- Improvement = existing surface + specific change.
- Task = concrete deliverable (review doc / draft spec / reply / investigate specific question).

Direction-of-travel framing ("rework X to follow Y conventions", "we should explore Z") without a concrete actionable target → `DISCUSSION_STAGE`. Route to CONTEXT design-spec; re-surface when concrete.

**Step 3 — Personal-workflow convention check.** Single-user workflow conventions (folder structure, naming, ritual) extracted from tooling-onboarding sessions → `DROP`. Don't even demote to CONTEXT.

### ACTION_ITEMS validation (per candidate)

Apply `learnings/action-items.md ## Rules`:

- Explicit commitment + real deadline + user-spoken first-person verb → `APPROVE_USER`.
- Other-person commitment with real owner → `APPROVE_OTHER`.
- Team / aspirational / shared work / time-pressured-external-contacts-without-scheduled-call / ownership-mis-attribution → `ROUTE_TO_GLOBAL`.
- Design specs / standing processes / principles / "track/monitor/watch" / offers-on-request / already-in-conversation status / ongoing-process language / calendar confirmation procedural → `ROUTE_TO_CONTEXT`.
- Noise / conversational generosity / items entailed by another candidate → `DROP`.

**User-as-orchestrator pattern.** In 1:1s where the user says "we will fix X" / "we need to clarify Y" / "we should investigate Z" — and the actual doers are other people the user directs — default these to `ROUTE_TO_CONTEXT` unless the transcript contains an explicit first-person commitment verb from the user ("I'll send X", "I'll write Y", "I'll review Z").

### CONTEXT_ROUTING validation (per candidate)

Confirm coordinator's CONTEXT-routing decisions. Escalate if a coordinator-CONTEXT entry actually meets the DECISIONS strict filter (rare — the coordinator usually under-promotes, not over-promotes).

---

## 6. Transcript cross-check sub-procedure

Use this for any DECISIONS candidate where the coordinator passed a verbatim quote + transcript pointer.

1. Read the transcript file at the path the coordinator provided.
2. Locate the pointer (±5 lines for line-range, ±2 segments for segment-id).
3. **Verify speaker attribution.** The quote's speaker matches the candidate's `speaker` field. In multilingual / auto-transcribed records, speaker labels drift — if `**Person A:**` precedes the quote in the file but the candidate says `speaker: User`, that's a REVISE (correct attribution) or DEMOTE (if attribution determines authority).
4. **Verify framing.** The quote is not preceded by "what if we…" / "I'm thinking…" / "maybe we could…" — these down-band the candidate's confidence to `thinking-out-loud`, which fails the strict filter.
5. **Check for reversal.** Scan ±20 lines after the quote for any "actually, no, let's not…" / "wait, scrap that…" / "I take it back…" — if found, the decision was reversed in-meeting and should be DROPped.
6. **Transcription-artifact corrections.** Apply your configured transcription-fix list (a list of known speech-to-text mis-renderings → canonical terms; configure per your language and product names). Maintain this list in `learnings/external-tasks.md ## Rules` so corrections stay versioned with the domain rules. Examples of what belongs here: garbled person names → the canonical name; mis-heard product/feature names → the canonical name.

Mark `transcript_check: yes` (clean) / `partial` (minor drift, noted in reason) / `no` (cross-check failed — REVISE or DEMOTE).

---

## 7. Convergence & escalation

The COORDINATOR runs the convergence loop (not you). You return verdicts; the coordinator decides whether to re-invoke you.

```
round = 1
draft = Phase 3 proposals
while round <= 3:
    verdicts = invoke_validator(draft, transcript, metadata, round)
    if verdicts.CONVERGENCE == ALL_APPROVE:
        break
    draft = apply_verdicts(draft, verdicts)
    round += 1
final = draft
surface_to_user(final, audit_trail)
```

### When to set CONVERGENCE: CHANGES_PROPOSED

ANY non-APPROVE verdict on ANY candidate → CHANGES_PROPOSED. Coordinator applies the demotes/drops/revises and may re-invoke you for round 2.

### When to set CONVERGENCE: ALL_APPROVE

Every candidate received an APPROVE-family verdict (`APPROVE`, `APPROVE_USER`, `APPROVE_OTHER`). No demotes, no drops, no revises, no escalations pending.

### When to ESCALATE (instead of looping)

Escalate (mark items `ESCALATE`, set CONVERGENCE: CHANGES_PROPOSED) when:
- Two prior rounds produced the same disagreement (you said X, coordinator forced Y, you still say X). Don't loop forever — escalate.
- A candidate's owner classification depends on context you can't infer from rules (new attendee, novel topic).
- A DECISIONS quote is in a language you can't read confidently (transcription artifacts beyond the known-correction list).
- The transcript is incomplete / fragmentary and you can't verify attribution.

Escalation note format: include `[ESCALATE — round N — <reason>]` inline in the verdict's `reason` field.

### Max-rounds ceiling

After round 3, the coordinator stops re-invoking regardless of `CONVERGENCE`. Remaining `ESCALATE` items surface to the user with the full reasoning.

---

## 8. Signal capture contract

You do NOT write to Signal Logs. Period.

The coordinator handles signal capture:
- During the review / external-push phase, the user either confirms or overrides your verdicts.
- For each override, the coordinator appends one line to the appropriate domain Signal Log:
  - DECISIONS overrides → `learnings/action-items.md ## Signal Log` (DECISIONS rules live alongside action-items there — single domain home until DECISIONS-specific patterns demand their own file)
  - External-task overrides → `learnings/external-tasks.md ## Signal Log`
  - Action-item route overrides → `learnings/action-items.md ## Signal Log`
- Each entry carries `source=validation` to distinguish from `source=extraction | review | triage`.

### Signal Log entry format (coordinator-written, not validator)

```
- YYYY-MM-DD | <action> | "<item>" | meeting=<title> project=<name> source=validation [round=N] [validator_verdict=X] [user_response=Y] [phase=review|push] | reason="<short>"
```

Validator-specific actions for `source=validation` entries:
- `validated` — user confirmed validator's APPROVE.
- `rescued` — validator demoted/dropped; user rescued (false negative).
- `over-filtered` — validator was too strict; user wanted DROP not DEMOTE (or DEMOTE not DROP).
- `confirmed-drop` — validator dropped; user agreed.
- `confirmed-demote` — validator demoted to CONTEXT; user agreed.
- `escalated` — validator escalated; user routed.
- `convergence-failed` — validator and coordinator could not converge after 3 rounds.

reflect-heavy clusters within `source=validation` separately from `source=extraction | review | triage` to avoid proposing contradictory rule updates.
