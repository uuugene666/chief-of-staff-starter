---
name: process-meetings
description: Fetch new meeting transcripts, extract action items + decisions + external-team tasks, route to projects, append to per-project STATUS/CONTEXT/DECISIONS, regenerate Weekly Action Items, run interactive task-manager triage, and (if enabled) push external-team tasks to an external task DB.
---

# process-meetings

**When to invoke — ANY meeting-related trigger in this project:**

- "fetch meetings" / "fetch recent meetings" / "sync meetings" / "update meetings" / "new meetings" / "unprocessed meetings" / "download meetings" / "get meetings"
- "process meetings" / "what came out of the meetings"
- Any other phrasing that implies pulling data from your meeting source

**This is the default pipeline for bringing meetings into your planning surface. Never ask "do you want processing too?" — always run end-to-end.**

Your meeting source (CONFIG §3) provides the raw download phase. This pipeline drives that download internally and then does everything else. Invoke the raw download standalone (transcript-only, no extraction, no Weekly Action Items update) **only** when the user explicitly says so — e.g., "just fetch the transcript, no processing" / "transcript only" / "fetch but don't process".

## Inputs

- **Meeting delta** — call your meeting source (CONFIG §3) to fetch transcripts since last run. Do NOT reimplement transcript fetch.
- **Project registry** — read the PROJECTS.md registry/registries (CONFIG §4) for routing.
- **MEMORY.md** for attendee→project mappings and any disambiguation rules (e.g. a client name that maps to more than one project).

## Pipeline

### Phase 1 — Fetch and parse

Invoke your meeting source (CONFIG §3). Default mode: fetch all unprocessed (no arguments).

**Default fetch settings when called from process-meetings:**
- Request summaries for everything (you need summaries on the planning surface for downstream retrieval; do not skip to save tokens).
- Use the default model; bump to a stronger model only on the strategic-importance signals your meeting source emits.
- Use the client-folder destination template for client meetings, the default template for everything else.

**Secondary-tool meetings (missing-meeting detection).** If you run a second capture tool (e.g. a local recorder), use it **only as a detector** — it surfaces meetings the primary source never recorded, tagged `[secondary-only]`. **Secondary-tool summaries are never extracted.** For each, ask the user to supply the transcript manually (pasted text or a shared doc); once supplied, the meeting flows through the rest of the pipeline identically as a normal transcript-bearing meeting. If the user skips it, it is skip-logged and never reaches Phase 1 extraction. The primary source always wins when both tools have the same meeting.

For each new transcript, extract:
- Attendees
- Action items (with assignee if specified)
- Decisions made
- Topics / tags

If the user gave a specific date range or meeting name, pass it through to the meeting source. Otherwise just run "fetch all unprocessed" — don't ask.

**Backfill cap.** If the unprocessed delta spans more than 2 weeks (~15+ meetings), process only the 2 oldest weeks this session. Tell the user the remaining weeks will be picked up next session. Do not attempt a full backfill in one run.

**Parallel extraction via sub-agents.** Once transcripts are fetched, **first read both `learnings/action-items.md ## Rules` and `learnings/external-tasks.md ## Rules`** and inline both rule sets verbatim into each sub-agent prompt — action-item rules under a heading `## Evolved action-item rules`, external-task rules under `## External-task extraction rules`. This is the mechanism that makes the recognizers improve over time — without it, Phase 1 extraction never learns.

Then spawn one research-only sub-agent per transcript in a single message. Each sub-agent:
- Receives: transcript text + meeting metadata (title, date, attendees) + evolved rules from `learnings/action-items.md` and `learnings/external-tasks.md`
- Task: extract action items (with owner if named), decisions made, topic tags, **and external-task candidates** (any work owned by an external build team (CONFIG §6) — bugs, features, improvements, and general to-dos like review / draft / create / reply) — applying the evolved rules. Items that sit on the action-vs-note boundary, or on the external-task-vs-CONTEXT boundary, should be included and flagged with a trailing `⚠` and a one-line reason.
- For each DECISION candidate, additionally tag: who said it (`speaker`), what topic class it falls under (`topic`), whether it's a real assertion vs aspiration / thinking-out-loud (`confidence`), the speech-act strength (`bindingness`, hint not gate), and a short verbatim quote plus transcript pointer. These fields feed the claim-level gate in Phase 3 — see your active engagement file (CONFIG §5) for the gate logic and the engagement's stakeholder weight map for the data the coordinator uses at lookup time.
- Returns a structured block — no file writes, no planning-surface access, no user interaction

Return ONLY the structured block below. No preamble, no narration, no opening or closing sentence. Include all action items and decisions — do not truncate for length.

```
ATTENDEES: Name, Name, ...
ACTION ITEMS:
- [owner] — [task description] — [due date or ASAP]
DECISIONS:
- title: [short title]
  text: [decision text]
  rationale: [if given, else omit]
  speaker: [attendee name | unknown]
  topic: tech | sales | strategic | pricing | marketing | operational | unknown
  confidence: assertion | aspiration | thinking-out-loud | noise
  bindingness: committed | conditional | proposal | exploration
  verbatim: "[short quote, ≤25 words]"
  transcript_pointer: [transcript file path]#[line range or segment id]
EXTERNAL TASKS:
- type: bug | feature | improvement | task | other
  title: [short imperative title, ≤80 chars]
  description: [what the external team needs to do; for bugs include observed vs expected + repro steps if stated]
  priority: high | medium | low | unspecified
  source: [speaker / context that raised it]
SENSITIVITY FLAGS:
- quote: "[short quote or faithful paraphrase of the sensitive language]"
  speaker: [who said it]
  about: [who/what it targets, or "general" ]
  category: derogatory | profanity | private-disclosure | pii | financial | defamatory | other
  why: [one line — why it's risky if read by someone other than the speaker]
TOPICS: tag1, tag2, ...
```

If the meeting yielded no external-task candidates, write `EXTERNAL TASKS: (none)`.
If the meeting contained no sensitive language, write `SENSITIVITY FLAGS: (none)`.

**`SENSITIVITY FLAGS` (flag-and-ask only) — quote the rule, do not paraphrase:** Transcripts land in shared locations and may be shared with teammates/clients. Surface language that is sensitive **if read by someone other than the speaker**. **Primary trigger: language targeting a specific, identifiable person** — derogatory/dismissive remarks or criticism of a named/identifiable teammate or client. Also flag: private/personal disclosures (health, money owed between specific people, personal conflicts), PII/credentials/sensitive financials, defamatory/discriminatory content. **Profanity by itself is NOT a flag** — only flag profanity when it's part of a person-targeting remark. The coordinator surfaces these to the user at Phase 4.5 and **takes NO action by default** — no redaction, no relocation, no scrubbing of the transcript or any derived file — unless the user explicitly says so per flag. The sub-agent never scrubs or relocates anything. Full rule in `learnings/workflow.md ## Rules → Flag (don't touch) sensitive language`.

**Field definitions for the sub-agent (do not paraphrase these in the prompt — quote them):**

- **`speaker`** — exact attendee name as it appears in the transcript. `unknown` only if attribution is genuinely ambiguous (e.g., overlapping voices in a transcript with poor speaker labels). When in doubt, attribute and let the user correct at Phase 4.5.
- **`topic`** — pick the closest match from the enum. `tech` = product architecture, infrastructure, integrations. `sales` = sales process, playbook, channel. `strategic` = company direction, roadmap, market positioning. `pricing` = pricing, terms, commercial scope. `marketing` = brand, GTM, demand gen. `operational` = team pedagogy, ops processes, working agreements (e.g., who debriefs whom). `unknown` if it doesn't fit and isn't obvious.
- **`confidence`** — `assertion` requires explicit commitment-shape language ("we will," "I'm deciding," "agreed"). `aspiration` is goal-statement ("we should," "ideally"). `thinking-out-loud` is exploratory speculation. `noise` is throwaway / off-topic / hedge so soft it's not even aspiration. **Default to a lower band when uncertain** — the gate recovers cheaply from false negatives but corrupts memory on false positives.
- **`bindingness`** — speech-act strength independent of authority. `committed` = "we're doing this." `conditional` = "we'll do this if X." `proposal` = "I'm proposing X." `exploration` = "what if we tried X." This is a Phase 3 review-screen hint, not part of the gate decision.
- **`verbatim`** — short direct quote ≤25 words. Helps the user confirm the speaker and bindingness at review time. If the speaker only said it in summary form (no direct quotable phrase), put the summary in quotes and prefix with `[summary]`.
- **`transcript_pointer`** — relative path from the relevant planning-surface root (e.g., `Transcripts/2026-05-12 ... .md`), plus `#L<start>-L<end>` if you can identify the line range. A segment id (`#seg-NNN`) is acceptable when line numbers aren't stable.

**External-task field definitions (do not paraphrase — quote them):**

- **`type`** — `bug` = current build behaves incorrectly / is broken. `feature` = a new capability that does not exist yet. `improvement` = an existing capability changed or polished. `task` = any other concrete work item for the external team (review / draft / create / reply / prepare / send / investigate). `other` = the task genuinely fits none of the four — use this sparingly, and name the category you'd suggest in `description` (e.g. `suggested type: Research`). If a transcript line entangles two types, split into two candidates.
- **`title`** — short, imperative, ≤80 chars. Longer detail goes in `description`.
- **`description`** — enough for the external dev team to act without the transcript. For bugs, include observed vs expected behavior and repro steps when the transcript gives them.
- **`priority`** — `high` if the item blocks a workflow, corrupts data, or was called "broken" / "critical" / "blocker". `low` for explicit nice-to-haves ("would be nice", "someday"). `unspecified` when there is no signal — do not guess.
- **`source`** — who raised it and in what context. External tasks are extracted from **every** meeting regardless of type; meetings unrelated to the external team will almost always return `(none)`.

**Routing reminder for the coordinator (not the sub-agent):**
- `ACTION ITEMS` → Phase 4 WAI regen + Phase 5 task-manager triage
- `DECISIONS` → Phase 3 per-project `DECISIONS.md` only — never appear in the WAI
- `EXTERNAL TASKS` → Phase 6 external-task triage → external task DB (CONFIG §6) — never appear in the WAI, the task manager, or `DECISIONS.md`
- Anything else (risks, observations, "monitor X", offers, in-meeting completions) → Phase 3 per-project `CONTEXT.md` entry — never appear in the WAI

Coordinator collects all structured blocks. **Before proceeding to Phase 2, write all collected blocks to `SCRATCH.md` at the repo root** — one block per meeting, meeting title as heading. This is a crash-recovery checkpoint: if context compresses before Phase 4 completes, reload from `SCRATCH.md` rather than re-running agents. Clear `SCRATCH.md` at session wrap.

Coordinator performs all file writes in Phase 3+. Sub-agents never talk to the user.

### Phase 1.5 — Reconcile completions

**Runs after Phase 1, before Phase 4. Scope: ALL WAI files with open items, not just the current week.**

**Step 1 — Collect open items.**
- List all files in your Weekly Action Items folder (CONFIG §4)
- For each file, parse all unchecked `[ ]` items
- Record: `{wai_filename, week_range, item_text}`

**Step 2 — Pull task-manager completions.**
- Query your task manager's completed/logbook view (CONFIG §2) with period = max(30d, days since oldest open WAI file)
- Collect all completed task titles and completion dates
- (Note: some task managers truncate their logbook view — prefer an explicit completed-status query with a date filter if your tool supports it, to avoid silent drops.)

**Step 3 — Spawn reconciliation sub-agent.**
One sub-agent receives:
- Flat list of all open WAI items with their source filename
- Task-manager completion entries (title + completed date)
- New transcript structured blocks from Phase 1

Task: for each open item, determine if it is resolved via any of these signals:
1. **Task-manager match** — a completed task is a semantic match (not necessarily exact wording)
2. **Verbal confirmation** — someone in a new transcript says the item was done / resolved
3. **Meeting-as-delivery** — item was "have a call / 1:1 with X" and that meeting appears in Phase 1 transcripts
4. **Decision supersedes** — a new decision makes the item moot or explicitly replaces it

Sub-agent returns only — no file writes, no planning-surface access, no user interaction:

```
RECONCILED ITEMS:
- WAI file: [filename]
  Item: [item text]
  Resolution: [task_match | verbal | meeting_delivery | superseded]
  Evidence: [task title + date, or transcript quote, or meeting title]
  Confidence: [high | medium]
```

Only include items where confidence is medium or higher. Skip uncertain matches.

**Step 4 — Present and get approval.**
Show proposed completions grouped by WAI file. The user approves batch or per-item (Tier B).

**Step 5 — Apply.**
- **Previous week WAI files:** flip `[ ]` → `[x]` for each approved item (direct edit, Tier B)
- **Current week WAI items:** pass resolved items list to Phase 4 so the regenerated WAI reflects completion status

---

### Phase 2 — Route to projects

For each transcript:
1. Match against the PROJECTS.md registry/registries (CONFIG §4). Use attendees, keywords, and meeting title.
2. If a name maps to more than one project, apply the disambiguation rule from MEMORY.md (e.g. client vs internal vs research variant of the same label).
3. If routing is ambiguous, ask the user before proceeding.
4. Confirmed routing → for any attendee not already in MEMORY.md "Attendee → project mappings", add a line: `Name → Project` (Tier A append). This is a required deliverable of every run — don't skip it.

### Phase 3 — Per-project writes

For each affected project:

**`<project>/STATUS.md`** (Tier B regen — first-time creation needs one-time approval):
- Update "Last touched" date
- Update "Recent activity" section with this meeting's summary line
- Refresh "Open action items" section
- Append "Recent decisions" if any decisions captured

**`<project>/CONTEXT.md`** (Tier A append):
- Add a dated entry: meeting title, attendees, link to transcript path
- Include a short "Notes" subsection capturing risks, observations, "monitor X", in-meeting completions, offers — anything from the transcript that's worth retaining but is NOT an action item or a decision. This is the home for the old WAI "Notes" bucket.

**`<project>/DECISIONS.md`** (Tier B per-entry):

Before proposing any entry, apply the **two-stage claim-level gate**. The gate selects which extracted candidates are surfaced for confirmation; the user's Tier B per-entry approval is still required before any row is written.

**Stage 1 — confidence filter.**
- For each DECISIONS candidate from Phase 1, check the `confidence` field.
- If `confidence != assertion`, **do not surface as a `DECISIONS.md` proposal**. Surface it in the Phase 3 review screen as `[STAGE 1 — ambiguous]` with the verbatim quote, speaker, and the confidence reason. If the user says "yes, this is a real decision," promote it through; otherwise route to per-project `CONTEXT.md` instead.

**Stage 2 — weight lookup.**
- For survivors of Stage 1, the coordinator looks up `weight = StakeholderWeightMap[speaker][topic]` from the active engagement's stakeholder weight map (CONFIG §5). Resolution: topic-specific weight if present → speaker default → 1.
- Threshold mapping (canonical version in your active engagement file, CONFIG §5):
  - **weight ≥ 8** → auto-surface as a proposed `DECISIONS.md` entry. The user's Tier B confirm is still required.
  - **weight 5–7** → surface as `[STAGE 2 — candidate, needs DRI confirm]`. Not proposed to `DECISIONS.md`. Log in per-project `CONTEXT.md` as "pending DRI confirmation."
  - **weight < 5** → CONTEXT only. Not surfaced as a decision candidate.

(If no engagement defines a stakeholder weight map, run Stage 1 only and surface all `confidence: assertion` survivors as proposals.)

**Review-screen format.** When surfacing a candidate (auto-propose or quarantine), show:
- Verbatim quote and speaker
- Topic + computed weight (with the lookup path: e.g., `"<lead engineer> / topic=tech → 8 (topic-specific)"` or `"<founder> / topic=operational → 5 (speaker default, no topic-specific)"`)
- Bindingness hint
- The gate decision (`AUTO-PROPOSE` / `STAGE 1` / `STAGE 2` / `CONTEXT-ONLY`)
- Transcript pointer

The user can override any gate decision per candidate. The gate selects what to surface; the user's confirm writes the row.

**Proposal format (unchanged).** When a candidate is approved for `DECISIONS.md`:
```
## YYYY-MM-DD — [decision title]
**Decided:** [the decision]
**Why:** [rationale if captured]
**Source:** [meeting title, attendees]
```

**No claim metadata in the row.** Once the user approves, the `DECISIONS.md` row stores only the canonical text plus source attribution. Speaker, weight, confidence, bindingness, verbatim, and transcript pointer remain in the Phase 3 review log only — they are extraction-time and ephemeral. The audit trail is `transcript pointer + dated DECISIONS entry + (if rejected) Signal Log entry`.

**No registry-level decisions rollup.** Per-project `DECISIONS.md` is the only home for decisions — per-project files cover the need without indirection.

### Phase 3.5 — Validation loop (verifier sub-agent)

**Runs after Phase 3 coordinator drafts proposals, before Phase 4 / 6 surface anything to the user.** Reduces the user's approval surface by filtering low-confidence DECISIONS, mis-attributed external tasks, and mis-routed action items BEFORE they see them. Multi-round loop (max 3) until convergence; ambiguity escalates with notes.

**Why this phase exists.** A dense single-transcript run can otherwise take a dozen-plus user-interaction rounds, with a large fraction of external-task candidates failing the owner test post-hoc and borderline-operational items slipping into DECISIONS. A validator pass catches both classes pre-user, typically cutting the approval surface dramatically.

**The validator's full procedure lives in `skills/validate.md`** — that skill defines the invocation contract, verdict schema, validation procedures per candidate type, transcript cross-check sub-procedure, convergence rules, and signal capture contract.

**Coordinator's invocation contract (this is all the coordinator does):**

1. **Spawn one validator sub-agent per meeting in parallel** (single message, mirrors Phase 1 extraction pattern). Each sub-agent receives:
   - Coordinator's full structured block for the meeting (DECISIONS / external tasks / action items / CONTEXT routing candidates).
   - Transcript path (relative + full filesystem path) for verbatim cross-check.
   - Meeting metadata (title, date, duration, attendees with roles, project routing).
   - Round number (1 for first call; 2 / 3 if convergence loop continues).
   - **Pointer to `skills/validate.md`** — the sub-agent Reads this skill on every invocation for the full procedure. The sub-agent then Reads `learnings/action-items.md`, `learnings/external-tasks.md`, the active engagement file (CONFIG §5) for gate logic, and the engagement's stakeholder weight map (when one exists) for rule application. Coordinator does NOT inline these rules in the prompt — keeps the prompt small (~800 tokens vs a ~3000-token inlined-rules approach).

2. **Collect verdict block** from each sub-agent (schema defined in `skills/validate.md` §4).

3. **Run convergence loop** (coordinator-side):
   ```
   round = 1
   draft = Phase 3 proposals
   while round <= 3:
       verdicts = spawn_validator(draft, transcript, metadata, round)
       if verdicts.CONVERGENCE == ALL_APPROVE:
           break
       draft = apply_verdicts(draft, verdicts)
       # apply_verdicts: DEMOTE_TO_CONTEXT moves DECISION→CONTEXT routing list;
       # DROP removes the candidate; REVISE substitutes revised_text;
       # OWNER_EXTERNAL_TECH / OWNER_USER re-routes external-task candidate;
       # ROUTE_TO_GLOBAL / ROUTE_TO_CONTEXT re-routes action item;
       # ESCALATE leaves item in draft with [ESCALATE] tag.
       round += 1
   final = draft
   surface_to_user(final, audit_trail)
   ```

4. **Surface to the user** the validator-filtered final set + audit trail (what was demoted/dropped at each round, with the validator's reasoning) — so the user can rescue at Phase 4.5/6.

**What the user sees post-validator (consolidated review):**

- **DECISIONS** — only validator-approved entries (high precision); audit trail lists demoted/dropped candidates with rationale.
- **WAI block** — validator already routed User / Other / Global / CONTEXT; the user confirms with edits if needed.
- **External-task triage** — only `verdict: APPROVE` candidates (owner = external team + concrete-stage); validator-demoted candidates listed in audit trail.
- **Task-manager triage** — **stays one-by-one** (per the user's retained pattern). Validator only routes the action item; the user's per-item triage acts on the validator-approved user-owned set.

**Signal capture (Tier A) — coordinator-side, not validator-side.** During the user's Phase 4.5 / Phase 6 review, append one line per override to the appropriate **domain Signal Log** (NOT a separate validator log) with `source=validation`:

- DECISIONS overrides → `learnings/action-items.md ## Signal Log` with `source=validation`
- External-task overrides → `learnings/external-tasks.md ## Signal Log` with `source=validation`
- Action-item route overrides → `learnings/action-items.md ## Signal Log` with `source=validation`

Format (see `learnings/action-items.md ## Signal Log` header for canonical format):
```
- YYYY-MM-DD | <action> | "<item>" | meeting=<title> project=<name> source=validation [round=N] [validator_verdict=X] [user_response=Y] [phase=4.5|6] | reason="..."
```

Validator-source actions: `validated`, `rescued`, `over-filtered`, `confirmed-drop`, `confirmed-demote`, `escalated`, `convergence-failed`.

Reflect-heavy clusters within `source=validation` separately from `source=extraction | review | triage` to avoid proposing contradictory rule updates (e.g., a validator-rescue signal proposes loosening validator bias, not tightening extraction).

### Phase 4 — Weekly Action Items regen

**`<planning-path>/Weekly Action Items/Weekly Action Items DD.MM - DD.MM.md`** (CONFIG §4, Tier A regen):

**Inputs are validator-approved (Phase 3.5).** Action items entering Phase 4 are already routed by the validator into User / Other person / Global / CONTEXT / DROP. Coordinator applies the routing as-is; the WAI block only contains items the validator labeled `APPROVE_USER` / `APPROVE_OTHER` / `ROUTE_TO_GLOBAL`. CONTEXT-routed items went to per-project `CONTEXT.md` in Phase 3; dropped items were removed entirely.

**This file contains action items only.** No Decisions section. No Notes section. No call summaries. Decisions land in per-project `DECISIONS.md` via Phase 3. Notes/observations land in per-project `CONTEXT.md` via Phase 3. The transcript captures everything else.

- One file per week, named with the Monday–Sunday date range (no year in filename)
- **Mon–Sun computation (mandatory, do this BEFORE picking a filename):** for each meeting, compute the Monday and Sunday of the ISO week containing the meeting date. Never anchor the window from the first meeting date forward (e.g. a Tue meeting does NOT produce a Tue–Mon range). Concretely: `monday = meeting_date - timedelta(days=meeting_date.weekday())`, `sunday = monday + timedelta(days=6)`. Filename = `Weekly Action Items DD.MM - DD.MM.md` using these two dates.
- **Existence check before creating a new WAI file:** list the Weekly Action Items folder (CONFIG §4) and look for an existing file matching the computed Mon–Sun range. If one exists, append/regen INTO it. Never create a sibling file with a different range covering the same week — that produces duplicates like `04.05 - 10.05` + `05.05 - 11.05` for the same Mon-Sun week. If you find a sibling with a wrong range, halt and surface to the user before writing.
- **No TOC block at the top.** Frontmatter → `# Weekly Action Items DD.MM - DD.MM` → blank line → first `## meeting` directly. The outline view already shows meeting headings; the bulleted TOC is noise.
- Meeting-first structure: each meeting is a `##` section, **reverse-chronological — newest meeting at the top, oldest at the bottom**
- Project `###` subsections only if a meeting spanned multiple distinct projects
- Within a project: grouped by person (`**Person:**`)
- **Routing decisions (User vs other vs Global vs CONTEXT vs drop):** see canonical rules in `learnings/action-items.md ## Rules`. Phase 1 sub-agents must inline these rules verbatim.
- Quick reference: 4 buckets in fixed order (**User:** → **Person A:** → **Person B:** → **Global:**); the user's items use `[ ]` / `[x]`, others use plain bullets; no owner-prefix tag; no invented `ASAP` — use `TBD` or Global if a deadline wasn't stated.
- If a meeting produced no action items, omit the meeting entirely from the WAI
- Items resolved in Phase 1.5 are written as `[x]` in the regenerated file
- Refer to `learnings/action-items.md` (if present) for evolved rules from feedback signals — these layer on top of the canonical taxonomy

**In multi-week runs:** write each week's WAI immediately after its extraction data is complete. Do not accumulate all weeks in context before writing. Pattern: process week 1 agents → write week 1 WAI → process week 2 agents → write week 2 WAI → ... This caps in-context accumulation to one week's data at a time.

### Phase 4.5 — Feedback capture (the learning loop)

**Sensitivity review (flag-and-ask only) — surface before or alongside the WAI review.** If any meeting returned `SENSITIVITY FLAGS`, present them to the user as a numbered list: the quote/pointer, speaker, who it's about, category, why it's risky, and the file(s) it sits in (noting whether those files are in a shared/client location). **Take NO action by default** — surfacing the flag is the whole job. Ask the user what they want per flag; their options are **keep as-is (default) / redact / relocate the call / both**. ONLY if they explicitly choose redact or relocate do you act: redactions are surgical edits to the transcript + any derived summary/CONTEXT/MEMORY/WAI references; relocations move the file(s) and update the meeting log row. **Never redact, relocate, or scrub unilaterally — the default is leave everything as-is.** Capture the user's decision as a signal line in `learnings/workflow.md ## Signal Log`. Rule: `learnings/workflow.md ## Rules → Flag (don't touch) sensitive language`.

**Before** Phase 5 task-manager triage, present the regenerated WAI to the user for review. Ask: any items to demote, promote, drop, rename, or confirm?

Parse their response and append one signal line per feedback event to `learnings/action-items.md ## Signal Log` (Tier A). Format:

```
- YYYY-MM-DD | <action> | "<item text>" | meeting=<title> project=<name> [speaker=<name>] [transcript=<path>#<anchor>] | reason="<user's words or faithful paraphrase>"
```

`speaker` and `transcript` are required on entries originating from Phase 3 gate firings (so reflect-heavy can cluster on them); optional otherwise. When the gate fired, include the weight in `reason=` as free text (e.g., `reason="auto-proposed (<lead engineer>/Tech weight 9); user confirmed"` or `reason="Stage 1 quarantine (confidence=thinking-out-loud); user dismissed"`).

Actions:
- `demote` — item was proposed as action, should be a note (goes to `CONTEXT.md`)
- `promote` — item was in notes or missing, should be an action
- `drop` — item is noise, remove entirely
- `rename` — keep as action but reword
- `confirm` — the user explicitly validated an ambiguous (`⚠`) item as correct; positive signal
- `gate-stage1-dismiss` — Stage 1 confidence filter quarantined a candidate; the user dismissed it (gate worked as intended)
- `gate-stage1-rescue` — Stage 1 quarantined a candidate; the user promoted it as a real decision (false negative — track for reflect-heavy)
- `gate-stage2-confirm` — Stage 2 weight gate surfaced a candidate as DRI-confirm-needed; the user approved
- `gate-stage2-dismiss` — Stage 2 surfaced; the user dismissed (gate worked as intended)
- `gate-bypass` — the user wrote a `DECISIONS.md` row directly without the gate (e.g., for an extraction the gate missed entirely — track for reflect-heavy)

**Validator override capture (Phase 3.5 feedback).** Whenever the user's Phase 4.5 / Phase 6 review overrides a Phase 3.5 validator verdict (rescuing a demoted/dropped item, accepting a validator approval, or rerouting an escalated item), append to the **appropriate domain Signal Log** with `source=validation`:
- DECISIONS-related overrides → `learnings/action-items.md ## Signal Log` (DECISIONS rules live alongside action-items there until a DECISIONS-specific pattern demands its own file)
- External-task-related overrides → `learnings/external-tasks.md ## Signal Log`
- Action-item route overrides → `learnings/action-items.md ## Signal Log`

Format (canonical version documented in `learnings/action-items.md ## Signal Log` header):

```
- YYYY-MM-DD | <action> | "<item>" | meeting=<title> project=<name> source=validation round=N validator_verdict=X user_response=Y phase=4.5|6 | reason="..."
```

Validator-source actions: `validated` (user confirmed APPROVE), `rescued` (validator demoted/dropped, user rescued — false negative), `over-filtered` (validator too strict — wanted DROP not DEMOTE or vice versa), `confirmed-drop`, `confirmed-demote`, `escalated` (user routed an escalation), `convergence-failed` (3 rounds without resolution).

Validator signals (`source=validation`) and extraction gate signals (`source=extraction`, e.g., `gate-stage1-*`) coexist in the same domain Signal Log. Reflect-heavy clusters within the `source=` segment BEFORE clustering by content — the same `action` across sources may imply opposite rule changes. See `skills/reflect.md` §2a.

Apply the corrections to the WAI in place. Demoted items are moved to the corresponding per-project `CONTEXT.md` entry from Phase 3. Promoted items are added to the WAI. Dropped items are removed.

If the user gives meta-feedback about the skill itself ("stop asking per-item, batch them", "this ran too long"), append to `learnings/workflow.md ## Signal Log` instead.

If the user corrects a priority ("X isn't this week, defer it"), the signal goes to `learnings/prioritization.md ## Signal Log` so Phase 5 triage honors it for similar items later.

**Do not distill signals into rules here.** That's heavy `reflect`'s job. Phase 4.5 is capture-only.

### Phase 5 — Task-manager triage (mandatory delivery step)

**Do not skip this phase.** The Weekly Action Items file is the draft; tasks in your task manager (CONFIG §2) are the commitment. The skill is not complete until Phase 5 runs or the user explicitly says to stop.

For each action item assigned to the user that isn't already in the task manager:
1. Pull the full task list **once** (e.g. all non-scheduled tasks). Do NOT run per-keyword searches. Match the user's WAI items locally against the pulled list — check for semantic overlap in title/notes. Skip any item already present.
2. Show: action text, project tag, suggested due/priority
3. Ask the user per-item: **this week | next week | defer | drop | edit wording**
4. On confirm, create the task with the **exact project name** from MEMORY.md and the appropriate tag (the *this-week* tag, focus tag, etc. — CONFIG §2)
5. **Fallback:** if the task-manager integration fails, append to `<planning-path>/Tasks.md` (CONFIG §4) as a checkbox list for manual import. Tell the user.

This is a per-item approval gate (Phase 6 is the other). Everything between Phase 1.5 and Phase 5 runs without per-item confirmation.

### Phase 6 — External-task triage (external dev-team tasks → external task DB)

**Runs only if CONFIG §6 enables an external-task push.** If no external task DB is configured, skip Phase 6 entirely (external-task candidates, if any, stay in the audit trail / CONTEXT and are surfaced in chat for the user to route manually).

**Runs after Phase 5. Inputs are validator-approved (Phase 3.5).** Candidates entering Phase 6 are only those where the Phase 3.5 validator returned `verdict: APPROVE` — owner is unambiguously the external build team (not the user, not a separate client-side tech team) AND the candidate is a concrete dev-actionable target (not discussion-stage). Validator-rejected candidates were routed to per-meeting WAI other-person bullets, CONTEXT entries, or were dropped. Skip Phase 6 if zero candidates survived validation.

External tasks are any concrete work for the **external build team** (CONFIG §6) — bugs, feature requests, UX improvements, and general to-dos (review / draft / create / reply / prepare / investigate). The defining test is **owner**: the work belongs to the external build team, not to the user, **and not to any separate client-side tech team** (which is a distinct role — keep those out of this stream). External tasks are a separate output stream from the user's action items (Phase 4/5), decisions (Phase 3), and CONTEXT notes (Phase 3). Their home is the external task DB (CONFIG §6). They never enter the WAI, the task manager, or `DECISIONS.md`.

**Step 1 — Collect candidates.**
Gather every `EXTERNAL TASKS` item from the Phase 1 structured blocks that received `verdict: APPROVE` from the Phase 3.5 validator. A candidate that also belongs in a per-project `CONTEXT.md` design-spec entry (Phase 3) stays in both — they feed different systems.

**Step 2 — Dedup against the live external DB (one query).**
Query the current open rows of the external task DB **once** (CONFIG §6 specifies the DB ID / endpoint and the open-status values, e.g. `To Do` / `In progress`). Match each candidate locally against the returned titles for semantic overlap. Do NOT run per-candidate searches. Annotate any candidate that overlaps an existing open row as `⚠ possible duplicate of "<existing title>"`. Never auto-skip — the user decides at triage.

**Step 3 — Present and triage (per-item, Tier B).**
Show all candidates as a numbered list. For each: `type` (bug/feature/improvement), title, suggested priority, source meeting, one-line description, and the duplicate flag if any. Ask the user per item: **push | edit (title / priority / description / assignee) | skip**.

**Step 4 — Push approved tasks (one batched call).**
Push all approved tasks in a single batched call to the external task DB. Follow the schema in your external-push skill (CONFIG §6) — the canonical reference for DB IDs, property shapes, and date encoding. Standard field mapping:
- **Task name:** the (possibly edited) title.
- **Status:** the DB's "new/open" value (e.g. `To Do`).
- **Type:** map the extraction `type` 1:1 — `bug` → `Bug fix`, `feature` → `Feature`, `improvement` → `Improvement`, `task` → `Task`. For `type: other`, do not auto-map — at triage, propose a **new type option** to the user, named from the task's nature (use the sub-agent's `suggested type` hint). On approval, pass the new value; many DBs auto-create the option. If the user declines a new option, fall back to `Task`. Don't coin near-synonyms of the existing four.
- **Origin / provenance:** stamp the row as created by the automated flow (vs hand-created rows), if the DB has such a field.
- **Creator:** the user, if the DB records a human author.
- **Priority:** map `high`/`medium`/`low` → `High`/`Medium`/`Low`; omit the property entirely for `unspecified`.
- **Assignee:** default **unassigned** — these are the external dev team's tasks, so they triage ownership on their side. Assign only if the user says "assign to X" at triage (resolve the user ID via the DB's user-lookup call).
- **Body:** a provenance line — `From <meeting title>, <date>` — followed by the description / repro steps.

If the external DB integration is disconnected, stop and tell the user to reconnect it. Do not fall back to a different workspace/connection — that risks writing to the wrong place.

**Step 5 — Feedback capture (the learning loop).**
Append one signal line per triage event to `learnings/external-tasks.md ## Signal Log` (Tier A):

```
- YYYY-MM-DD | <action> | "<task title>" | meeting=<title> | reason="<user's words or faithful paraphrase>"
```

Actions: `push` (approved as-is), `edit` (pushed after rewording/retype/reprioritize — note what changed), `skip` (declined — not an external task, or routed elsewhere), `drop` (noise — extractor shouldn't have surfaced it), `dup` (was a duplicate of an existing open row), `promote` (the user added an external task the extractor missed), `confirm` (the user validated a ⚠ candidate). Capture-only — `reflect heavy` distills these into `## Rules`.

**Step 6 — Confirm.**
Report: N tasks pushed (with URLs), N skipped, N flagged as duplicates.

## Output

- Per-project `STATUS.md`, `CONTEXT.md`, `DECISIONS.md` updated/created
- `Weekly Action Items DD.MM - DD.MM.md` regenerated
- Tasks created in the task manager (or `Tasks.md` fallback)
- External tasks pushed to the external task DB (approved ones only, if CONFIG §6 enabled)
- `learnings/external-tasks.md ## Signal Log` appended (Phase 6 triage events)
- Brief summary in chat: N transcripts processed, N projects touched, N tasks created, N external tasks pushed

## Tier

- A: `CONTEXT` appends, Weekly Action Items regen, MEMORY appends, `learnings/*.md` Signal Log appends
- B: `STATUS` regen, `DECISIONS` appends, task creates, first-time canonical file creation per project, WAI checkbox edits (Phase 1.5 completions — batch approval OK), external-task push (Phase 6 — per-item approval)

## Frontmatter for new files

Strict four-key schema — no custom keys without the user's explicit approval:

```yaml
---
created: YYYY-MM-DDTHH:MM
modified: YYYY-MM-DDTHH:MM
type:
  - <name matching filename: STATUS | DECISIONS | CONTEXT | Weekly Action Items>
tags:
  - ai-generated
---
```

Scope data (week ranges, date spans) goes in the filename and H1 heading — never as a YAML key.
