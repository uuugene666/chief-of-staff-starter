---
created: 2026-01-01T00:00
modified: 2026-01-01T00:00
type:
  - Engagement
tags:
  - starter-template
---

# Engagement — <CLIENT>

> **What this file is.** One engagement file per client (or per long-running internal initiative). It is the **client-specific binding layer** the agent reads when it operates on `<client>` work — the same way `CONFIG.md` is the global binding layer. It holds everything that is true *only for this engagement*: folder paths, the stakeholder map, the decision-gate weights, hard-date constraints, the owner test that decides what work belongs to an external team, and any meeting-routing rules.
>
> **How to use it.** Copy `ENGAGEMENT_TEMPLATE.md` → `engagements/<CLIENT>.md` (e.g. `engagements/ACME.md`), then replace every `<placeholder>` with your real values and delete or rewrite the `=== EXAMPLE ===` block at the bottom of each section. The fictional example uses persona **Sam Rivera** (studio **Northwind**), client **Acme**, external build team **BuildCo**.
>
> **Who reads it.** `skills/validate.md` (the Phase 3.5 validator) reads this file's claim-level decision gate + stakeholder weight map + owner test for every meeting routed to this engagement. `skills/process-meetings.md` reads the folder bindings, meeting-routing rules, and external-push owner test. Anything not defined here falls back to the global defaults in `CONFIG.md` and `CLAUDE.md`.
>
> Paths below are written as `<planning-path>/<client>/...` — resolve `<planning-path>` from **CONFIG §4** (your planning surface root) and `<client>` from §1 of this file.

---

## 1. Engagement identity & bindings

| Binding | Value |
|---|---|
| **Client display name** | `<client>` |
| **Engagement type** | `<paid client / partnership / internal initiative>` |
| **Your role on it** | `<delivery lead / advisor / fractional PM / ...>` |
| **External build team (if any)** | `<external-team>` — the team that does build work you delegate (CONFIG §6). `none` if you do all the work. |
| **Product / system being built** | `<product>` |
| **Engagement folder (planning surface)** | `<planning-path>/<client>/` |
| **Project-management subfolder** | `<planning-path>/<client>/Project Management/` |
| **Transcripts subfolder** | `<planning-path>/<client>/Transcripts/` |
| **Stakeholder weight map** | `<planning-path>/<client>/_meta/Stakeholder Weight Map.md` (see §4) |
| **External task DB** | your external task DB (CONFIG §6) — `<DB / board name>` |

### File-shape overrides (only if this engagement deviates from repo defaults)

State here any place where this engagement's files differ from the generic `STATUS.md` / `DECISIONS.md` / `CONTEXT.md` shape defined in `CLAUDE.md`. Leave blank to inherit the defaults.

- **Action-items file:** `<inherit global Weekly Action Items, OR a per-engagement rolling append log — describe the shape>`
- **Frontmatter schema:** `<inherit repo four-key schema, OR this engagement uses its own _meta/ spec — point to it>`
- **Any extra canonical files:** `<e.g. OPEN_QUESTIONS.md, PROJECT_KNOWLEDGE.md, WORKSPACE_LOG.md — list and one-line each, or "none">`

> **State-separation rule (important).** Files inside this engagement folder hold **engagement state only** — decisions about `<client>`, the deliverables, the scope, the architecture. Do NOT mix in:
> - your *personal* bandwidth, unrelated travel, or other-project blockers → those live in your own planning surface (CONFIG §4), never in the client folder;
> - *workspace housekeeping* (folder restructures, naming changes, how the agent operates on this project) → a separate `WORKSPACE_LOG.md`, never in `DECISIONS.md`.
>
> Engagement state ≠ your personal state ≠ workspace state. Keep the three physically separate.

<!--
=== EXAMPLE === (fictional — delete in your real file)
| Client display name | Acme |
| Engagement type | paid client |
| Your role | fractional delivery lead |
| External build team | BuildCo (Acme's contracted dev shop) |
| Product / system | the Acme CRM revamp ("Northstar") |
| Engagement folder | ~/Obsidian/Work/Clients/Acme/ |
| External task DB | Notion DB "Acme Build Tasks" |
File-shape overrides: action-items file = a per-engagement rolling append log (one block per meeting, never rolled over) feeding a Notion sync; everything else inherits repo defaults.
-->

---

## 2. Stakeholder map

Who's who on this engagement. The agent uses this to attribute action items, route decisions, and resolve names that auto-transcription garbles. Map each real person to a **role** — the validator and gate logic key off roles, not names, so you can swap people without touching the gate.

| Person | Role on engagement | Side | Notes (reports-to, topic ownership, aliases) |
|---|---|---|---|
| `<name>` | `<role, e.g. Head of Sales>` | `<client / external-team / your studio>` | `<who they report to; what they own; any transcript aliases>` |
| `<name>` | `<role>` | `<...>` | `<...>` |

**Reporting / authority structure (one or two lines):** `<who overrides whom on company-level facts vs day-to-day workflow>`

**Transcription-artifact fixes (optional).** Known speech-to-text mis-renderings of names/terms on this engagement → canonical form. The validator applies these at cross-check time (see `validate.md` §6). Keep the list here so it stays with the engagement.

| Mis-render | Canonical | Trigger context |
|---|---|---|
| `<garbled>` | `<canonical name>` | `<when to apply>` |

<!--
=== EXAMPLE === (fictional)
| Dana Wu | Head of Sales | client | reports to Acme CEO; owns sales-workflow requirements; transcribed as "Donna/Dina" |
| Priya N. | Product Manager | client | owns the CRM spec; primary requirements source |
| Marco L. | Sales Rep (pilot user) | client | day-to-day workflow authority on his own usage |
| Lena K. | Engineer | external-team | BuildCo; owns the integration layer |
| Sam Rivera | Delivery lead | your studio | the user |
Authority: Acme leadership (Head of Sales, PM) overrides individual reps on company-level facts; reps win on their own workflow. The studio (Sam) overrides on engagement-level delivery decisions.
Transcription fixes: "Marco / Marko / Marcus" → Marco L. when sales-workflow context; "Northstar / North Star / Norstar" → Northstar (the product).
-->

---

## 3. Claim-level decision gate

This section gates **claims** — individual `DECISIONS.md` candidate rows and external-task candidates extracted from a meeting — *before* they reach your approval gate. It composes with (does not replace) the file-level discipline in `CLAUDE.md`. The validator (`skills/validate.md` §3–§5) reads this section for every meeting routed to `<client>`.

If you do not want a gate on this engagement, write `Gate: OFF` here and delete §4. The validator then falls back to the strict filter + down-band classes alone.

**Gate: `<ON / OFF>`**

### Resolution rule

For any `(speaker, topic)` lookup against the weight map in §4:

1. Topic-specific weight if present.
2. Else the speaker's `Default` weight.
3. Else `1` (unknown / new attendee).

### Threshold mapping (configurable defaults — tune per engagement)

These are the **default thresholds**. They are deliberately exposed so you can make a high-trust engagement looser or a noisy one stricter. Edit the numbers; keep the three-band shape.

| Weight | Validator behavior |
|---|---|
| **≥ 8** | **Auto-propose** as a `DECISIONS.md` entry (eligible for `APPROVE`, still subject to the strict filter + down-band classes passing). Your per-entry Tier B confirm is still required before the row is written. |
| **5–7** | **Escalate — needs DRI confirm.** Do not auto-propose. Log in per-project `CONTEXT.md` as "pending confirmation." Surface at review with speaker, weight, topic, verbatim quote, gate decision. |
| **< 5** | **Demote to CONTEXT.** Logged in `CONTEXT.md` only. Not surfaced as a decision candidate unless you explicitly ask. |

> The gate selects *what to surface*, not *what to write*. You can override any gate decision per candidate at review.

### Two-stage application (order matters)

1. **Stage 1 — confidence.** Drop/quarantine any candidate where the statement is thinking-out-loud, not an assertion ("what if we…", "I'm thinking…", "maybe we could…"). Surface as "ambiguous — confirm?" with the verbatim quote. Most filtering happens here.
2. **Stage 2 — weight.** For survivors, look up `weight = StakeholderWeightMap[speaker][topic]` (§4) and apply the threshold mapping above.

`bindingness`, `verbatim`, and `transcript_pointer` are review context, not gate axes — they appear in the review screen but don't change the band.

### Reversal-of-decision norm

If a transcript statement would reverse an existing canonical `DECISIONS.md` entry, the new speaker's weight on that topic must be **≥** the original decision speaker's weight. Not auto-enforced (no automated reversal); documented so manual review catches low-authority reversal attempts.

<!--
=== EXAMPLE === (fictional)
Gate: ON. Thresholds left at defaults.
A scope decision stated by Dana Wu (Head of Sales, weight 9) → auto-proposed to DECISIONS.
A workflow claim by Priya (PM, weight 7) → escalated for DRI confirm.
A "we should rework the import" remark from a BuildCo engineer (weight 3) → demoted to CONTEXT.
-->

---

## 4. Stakeholder weight map

Numeric weights `1–10` per `stakeholder × topic`. This is the data the gate in §3 reads. Keep it small — only the people and topics where authority actually matters. The validator reads this at gate time; do not duplicate the numbers into §3.

Maintain the canonical copy at the path declared in §1 (`<planning-path>/<client>/_meta/Stakeholder Weight Map.md`) if you prefer it as its own file, OR inline the table here — either works, as long as §1 points to the right place.

Columns = topics that matter on this engagement. Rows = stakeholders (by role from §2). `Default` column = the fallback weight when no topic-specific cell applies.

| Stakeholder (role) | Default | `<topic A>` | `<topic B>` | `<topic C>` |
|---|---|---|---|---|
| `<role>` | `<1–10>` | `<1–10>` | `<1–10>` | `<1–10>` |
| `<role>` | `<1–10>` | `<...>` | `<...>` | `<...>` |

<!--
=== EXAMPLE === (fictional — topics: scope, sales-workflow, architecture)
| Stakeholder | Default | scope | sales-workflow | architecture |
| Acme Head of Sales (Dana) | 9 | 9 | 8 | 4 |
| Acme PM (Priya) | 7 | 7 | 6 | 7 |
| Acme Sales Rep (Marco) | 4 | 3 | 8 | 2 |
| BuildCo engineer (Lena) | 3 | 2 | 1 | 8 |
| Studio lead (Sam) | 8 | 8 | 6 | 7 |
-->

---

## 5. Hard-date constraints

Fixed external dates the agent must sequence around — they always sort ahead of leverage-based ordering in any plan or roadmap touching `<client>`. Only real, externally-anchored dates (someone's departure, a launch, a non-collision window, a vacation that blocks a workstream). Not soft targets.

| Date | Constraint | Impacts |
|---|---|---|
| `<YYYY-MM-DD>` | `<what is fixed>` | `<which workstream / decision it gates>` |

<!--
=== EXAMPLE === (fictional)
| 2026-02-14 | Dana (Head of Sales) on leave 2 weeks | all scope sign-offs must land before this |
| 2026-03-01 | Acme's existing email tool contract ends | migration cutover cannot precede this date |
-->

---

## 6. Owner test — what counts as an external task

The discriminator the validator uses to decide whether a piece of work is **yours** (→ your task manager / action item) or **the external build team's** (→ your external task DB, CONFIG §6). The defining question is **owner**, never who said it in the meeting.

**The test:** `<one line — what makes a piece of work belong to <external-team> rather than to you>`

Map each generic validator owner-label to this engagement's reality:

| Validator label (from `validate.md` §4) | This engagement maps to | Routes to |
|---|---|---|
| `OWNER_USER` | you (`<your role>`) | action item in your task manager (CONFIG §2) |
| `APPROVE` (external build team) | `<external-team>` | your external task DB (CONFIG §6) |
| `OWNER_CLIENT_TECH` | `<client>`'s own internal staff | WAI client-owner bullet + CONTEXT — never pushed externally |
| `OWNER_MIXED` | spans teams | flag ⚠ for your review |

**Concrete-stage check.** Even when the owner is the external build team, only push concrete, actionable items: a bug (wrong behavior + repro), a feature (capability + ≥1 spec line), an improvement (existing surface + specific change), or a task (concrete deliverable). Direction-of-travel ("we should rework X to follow Y") with no concrete target → CONTEXT design-spec, re-surface when specified.

<!--
=== EXAMPLE === (fictional)
The test: if the work is implemented by BuildCo's engineers (a bug, a feature, a UX change, a build to-do), it's an external task → "Acme Build Tasks" DB. If it's discovery, requirements, client comms, or delivery coordination, it's Sam's.
OWNER_USER → Sam. APPROVE → BuildCo (Acme Build Tasks). OWNER_CLIENT_TECH → Acme's in-house IT (e.g. "Acme to provision the API key"). OWNER_MIXED → flag.
-->

---

## 7. Meeting-routing bindings

How meetings for this engagement are classified and where their transcripts + extractions land. `process-meetings` reads this to route correctly.

- **Meeting categories:** `<e.g. Client Meetings / Internal Meetings / Workflow — and how to tell them apart>`
- **Transcript save location(s):** `<planning-path>/<client>/Transcripts/<category>/`
- **Mirror copy?** `<if this engagement also keeps a second copy elsewhere (e.g. an internal lab folder), state the path and that it's mandatory at save time; else "no">`
- **Which categories feed the action-items file:** `<e.g. all of them — internal meetings flow in too; only purely-personal material is excluded>`
- **Attendee → routing hints:** `<any "if person X is in the meeting, it's category Y" rules>`

<!--
=== EXAMPLE === (fictional)
Categories: Client Meetings (anyone from Acme present) vs Internal Meetings (only Northwind + BuildCo). Tell apart by attendee list.
Transcripts → ~/Obsidian/Work/Clients/Acme/Transcripts/<Client Meetings|Internal Meetings>/.
Mirror: no.
Both categories feed the action-items log; only Sam's private bandwidth notes are excluded.
Routing hint: if Lena (BuildCo) is present and no Acme staff are → Internal Meeting.
-->

---

## 8. Autonomy overrides (optional)

By default this engagement inherits the Tier A/B/C autonomy from `CLAUDE.md` + your CONFIG §7 profile. Note here only where `<client>` should differ.

- **Tighter than default for:** `<e.g. never push to the external DB without per-item confirm, even on an autonomous profile>`
- **Looser than default for:** `<e.g. auto-append the per-meeting action-items block without confirm>`

<!--
=== EXAMPLE === (fictional)
Tighter: every push to "Acme Build Tasks" needs per-item confirm regardless of profile (client-facing external system).
Looser: none.
-->
