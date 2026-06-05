---
name: reflect
description: Chief of Staff self-improvement loop. Light mode (auto, session-wrap) logs signals and summarizes. Heavy mode (manual, weekly) distills signals into rule proposals and surfaces meta-observations.
---

# reflect

**Purpose.** Close the learning loop. Without this skill, the `learnings/` substrate grows without ever getting distilled into better behavior.

**Two modes — invoke by keyword:**

- **Light** — triggered at session-wrap (auto, per CONFIG §9) or by `reflect light` / `light reflect`. Fast (< 1 min), no rule changes, no approvals.
- **Heavy** — triggered by `reflect` / `reflect heavy` / `weekly reflect` or when the user asks for a skill-level check-in. Distillation pass, proposes rule diffs, Tier B approvals (CONFIG §7).

---

## Light mode (auto at session-wrap)

**Trigger.** Runs as part of the session-wrap ritual (CONFIG §9) described in `CLAUDE.md`. No approval needed — it writes to its own signal logs only.

**Steps.**

1. Scan the current conversation for feedback events since the last light reflect. Events include:
   - The user corrected a proposed action item, decision, or priority
   - The user accepted, ignored, or rejected a proactive observation
   - The user gave meta-feedback about how a skill ran
2. For each event, determine which learning file it belongs to:
   - Action item correction → `learnings/action-items.md ## Signal Log`
   - External-task triage correction (Phase 6) → `learnings/external-tasks.md ## Signal Log`
   - Priority correction → `learnings/prioritization.md ## Signal Log`
   - Proactive nudge response → `learnings/proactive.md ## Signal Log`
   - Meta-feedback on skill execution → `learnings/workflow.md ## Signal Log`
3. **High-correction-session preview gate.** Before append, count the candidate signal lines tagged as user corrections (`correction`, `rejected-proposal`, `wrong-rule`, `wrong-owner`, `drop-proposal`, `surface-qualifier-confusion`, `reconciliation-window-too-narrow`, `scope-coupling-wrong-order`, `pre-clean-staleness`, etc.). If the count is **3 or more**, PREVIEW the signal lines in chat as a numbered list before writing — wait for user approval (`apply all` / `apply 1,3,5` / `none`). Tier A append without preview is allowed only when correction count is **< 3**. Rationale: auto-append in a high-correction session feels like an unauthorized write — users react to the volume of self-diagnostic content even though each line is policy-compliant. The cost of one approval prompt is low; the cost of an unauthorized-feeling write at session-wrap is trust erosion. (Tag: high-impact, low-evidence.)
4. Append signal lines (Tier A — no approval, except when preview gate fires). Skip events that are already logged (idempotent).
5. Print a terse summary in chat:
   ```
   reflect light — N signals captured: X action-items, Y priorities, Z proactive, W workflow.
   ```
6. Do not propose rule changes. Do not modify `## Rules` sections.

**What light mode does NOT do.**

- No distillation, no rule proposals, no pattern analysis.
- Does not read the user's cognitive/identity layer (if any). Ever.
- Does not write outside its own `learnings/*.md ## Signal Log` sections.

---

## Heavy mode (manual, threshold-triggered)

**Trigger.** Explicit invocation: `reflect`, `reflect heavy`, `weekly reflect`. Also triggered as a phase inside `weekly-priorities`. Light mode at session-wrap counts new signals since last heavy run; if cluster thresholds are crossed (10+ action-items, 5+ workflow, 3+ in any other log), light prints a recommendation to run heavy.

**Steps.**

1. **Read all signal logs** in `learnings/*.md ## Signal Log` and `## Watch List`.

2. **Three-step classification (this is the load-bearing step — do not skip).**

    **Step 2a — Segment signals by `source=` field FIRST.** Signal Log entries are tagged with `source=extraction | validation | review | triage`. These four sources represent DIFFERENT phases that may imply OPPOSITE rule changes for the same content:
    - `source=extraction` rescue signals → "extractor surfaced something it shouldn't have" or "extractor missed something" → tighten or loosen Phase 1 sub-agent rules.
    - `source=validation` rescue signals → "validator demoted something the user rescued" or "validator approved something the user rejected" → tighten or loosen `skills/validate.md` bias / `learnings/*.md ## Rules` validation-time interpretation.
    - `source=review` corrections → the user's Phase 4.5 in-meeting overrides on the regenerated WAI → routing rule corrections.
    - `source=triage` skips/edits → the user's Phase 5 (task manager, CONFIG §2) / Phase 6 (external push, CONFIG §6) per-item decisions → triage-time rule corrections.
    
    Cluster WITHIN source before cluster ACROSS source. A validator-rescue cluster (source=validation) and an extraction-rescue cluster (source=extraction) may have the same `action=rescue` but propose OPPOSITE rule changes — never collapse them. Legacy entries without `source=` default to `source=review` (the original Phase 4.5 path).

    **Step 2b — Match against existing rules.** Within each `source=` segment, for each signal classify whether it matches an existing `## Rules` entry in the same file.
    - If yes → log as confirming evidence under that rule. Do not propose a new rule.
    - If no → put in the unmatched bucket for step 2c.
    
    Why this matters: signals that share an `action` value (e.g., `reroute-to-external`) often decompose into multiple existing sub-rules ("team effort" + "aspirational" + "sounds-user-owned-but-isn't"). Clustering by `action` alone proposes meaningless wide-net rules. Always classify first.

    **Step 2c — Cluster unmatched signals by reason, not action.** Within each `source=` segment, group unmatched signals by the topic of their `reason` field, not the `action` field. Two signals with the same action but different reasons are two different patterns. Increment any matching `## Watch List` entries.

3. **Decide per cluster:**
    - **3+ unmatched signals sharing a reason pattern** → propose new rule (step 4).
    - **1-2 unmatched signals sharing a reason pattern** → add to `## Watch List` with a one-line description and current evidence count (or increment existing entry).
    - **Existing rule that just crossed 5+ confirming signals** → tag the rule body with "validated" so provenance is visible. Skip if already tagged.
    - **Existing rule overridden 2+ times** → propose demotion (step 4 with action `REMOVE` or `EDIT`).
    - **High-impact, low-evidence exception:** a load-bearing meta-rule (cost of being wrong > 5 min of re-work) may be promoted at 1 strong signal. Tag the rule body `high-impact, low-evidence`. Use sparingly. The user must explicitly approve.

4. **Propose diffs** in chat, one per candidate. Format (the EVIDENCE lines below are a fictional EXAMPLE):
   ```
   PROPOSAL: learnings/action-items.md ## Rules
   ADD:
     "Items beginning with 'Track/Monitor/Watch' without a specific deliverable go to Notes."
   EVIDENCE (3 unmatched signals, clustered by reason "describes attention not action"):
     - EXAMPLE | demote | "Track agent must suggest name enrichment..." | reason="..."
     - EXAMPLE | demote | "Monitor data access friction" | reason="..."
     - EXAMPLE | demote | "Watch for client political resistance" | reason="..."
   ```

5. **Tier B — one approval per proposal.** Batch approval supported (`apply all` / `apply first N`).

6. **Apply approved changes:**
   - Rule additions/edits → update `## Rules` section of the relevant file
   - Watch List additions → update `## Watch List` section
   - `PRIORITIZATION.md` updates → edit the ranked commitments, tiebreakers, or add to Revision history
   - Rule removals → delete from `## Rules`, keep signals in log as evidence

7. **Print a heavy-reflect summary at the end:**
   ```
   Signals processed: N (M matched existing rules, K unmatched)
   New rules: A | Watch list additions: B | Validated existing rules: C | Proposed demotions: D
   Meta-observations: E
   ```

8. **Surface meta-observations** that don't fit a rule proposal but are worth naming:
   - Skill-level performance patterns ("process-meetings Phase 5 is where you most often course-correct")
   - Cross-project observations ("<project> has slipped 5 weeks — is it still a priority?")
   - Architectural suggestions ("daily-brief might benefit from a pre-focus mode")
   Present these as questions, not directives. Do not act on them.

9. **Stay out of the user's cognitive/identity layer.** If a cognitive pattern emerges (a shift in how the user thinks about a domain rather than how they work), surface it in chat as a v2 handoff candidate — nothing more. Do not write to any identity/coaching files the user may maintain.

---

## Cognitive/identity observations

If a signal or cluster reveals something about how the user *thinks* rather than how they *work* — a shift in focus, a new priority lens, a deeper pattern about themselves — surface it in chat so the user can route it to their cognitive layer themselves. Do not write to any identity/coaching files under any circumstance.

---

## Output

- **Light mode:** 1-line chat summary + append to signal logs. Nothing else.
- **Heavy mode:** chat transcript of proposals + approvals + any cognitive-handoff surfaces. Updated `## Rules` sections and `PRIORITIZATION.md`.

## Tier

- **Light:** A (signal log appends only)
- **Heavy:** B per-proposal (rule and PRIORITIZATION changes)

## Frontmatter reminder

If creating a new learning file during heavy reflect, use the standard four-key schema per `CLAUDE.md`. No custom keys.
