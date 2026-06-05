---
created: 2026-01-01T00:00
modified: 2026-01-01T00:00
type:
  - workflow
tags:
  - starter-template
---

# Workflow Meta-Feedback — Learned Rules and Signal Log

Feedback about how the Chief of Staff *runs* skills, not about the content it produces. Examples: "you're asking too many confirmations in process-meetings", "the daily brief is too long", "stop narrating what you're about to do". This is the raw material for skill-level self-improvement.

## Rules

*Curated. Applied globally across skills. Updated via heavy reflect with Tier B approval.*

### Flag (don't touch) sensitive language in transcripts — flag-and-ask only

Transcripts and their derived notes may land in shared planning surfaces (CONFIG §4) that other people can read. So, when the sensitivity scan is on (CONFIG §5), **on every meeting processed, scan the transcript for sensitive language and surface a `Sensitivity Flags` list** with: the quote (or pointer), who said it / who it's about, the category, why it's sensitive, and which file(s) it sits in (noting whether the file is shared/client-readable).

**This is flag-and-ask ONLY. Take NO action by default.** Do not redact, soften, relocate, or scrub the transcript or any derived summary/CONTEXT/MEMORY/action-items reference unless the user explicitly tells you to, per flag. The default outcome of a flag is **leave everything exactly as-is**. When you surface flags, ask what he wants — keep as-is (default) / redact / relocate the file / both. Surfacing the flag is the whole job unless he says otherwise.

**What IS sensitive (flag these):**
- **Language targeting a specific, identifiable person** — derogatory/negative remarks, dismissive characterizations, criticism of a named or clearly-identifiable teammate/client/rep. **This is the primary trigger.**
- **Private / personal disclosures** — health, money owed between specific people, personal conflicts, diary-style asides.
- **PII / credentials / sensitive financial figures** that shouldn't travel with the file.
- **Defamatory / discriminatory content.**

**What is NOT a flag on its own:**
- **Profanity / crude language by itself is fine.** Only flag profanity when it's part of a remark targeting a specific person. The user's own casual swearing in a 1:1 is not a flag.

When uncertain whether something targets a specific person, flag it and let the user decide.

### Don't belabor trivial; ask on cost-meaningful

Auto mode does not mean make wrong assumptions. **Cost-meaningful decisions must be confirmed even in auto mode.** Cost-meaningful examples:
- Dropping summaries to save tokens.
- Reordering the user's stated priorities.
- Choosing destination folders for new files.
- File deletions or renames touching >1 reference.
- Miscategorizing items between buckets that have downstream consequences (e.g., user-bucket vs Global).

**Trivial decisions** — formatting, ordering choices the user didn't specify, internal sub-step ordering — should be made and moved past silently.

If unsure whether a decision is cost-meaningful: if the cost of being wrong is more than a few minutes of re-work or one user round-trip to fix, treat it as cost-meaningful and ask.

### Verify or ask referents before propagating through a summary

When extracting from a transcript or any source where a fact will propagate through a summary (TL;DR, Risks, Commitments, blockers, etc.), **verify referents before they propagate**. If a referent cannot be verified with confidence, **ask during extraction** — do not default-resolve and continue.

Applies to:
- **Pronouns with ≥2 candidates in recent context** ("he", "she", "they"). Transcripts in pronoun-drop languages are higher-risk because pronouns sit further from their antecedent. Never default to most-recently-mentioned.
- **Dates and timestamps.** Never eyeball an epoch-ms value — convert it via a date util and quote the result. Especially when the date determines week-window placement or deadline framing.
- **Speaker attribution** when transcripts contain `UNKNOWN_SPEAKER` segments adjacent to named ones.
- **Implicit subjects** in summaries ("the team", "they") that map to different orgs.

Cost of being wrong: a single bad referent inverts urgency framing and propagates through TL;DR / Risks / Commitments / blockers / priorities. One bad inference upstream becomes 5+ wrong claims downstream.

### Reconciliation precedes trim

When a session requires both reconciliation (flip `[x]` for completed items) AND trim (remove Notes sections, condense Decisions, etc.), the order is mandatory:
1. Query the task manager's completed/logbook with a window of `max(30d, days since the oldest open item)`.
2. Flip `[x]` across all in-scope files.
3. THEN trim.

Trim removes structural surface that helps verify `[x]` flips; trim-first cements stale `[ ]` state. Never trim while reconciliation is incomplete.

### Reconciliation window scaling

For any reconciliation pass touching files older than 7 days OR a multi-week retro: query completions with a window of `max(30d, days since the oldest open item)`. A default 14d window covers only the current week; older files need a wider window to surface completions matching their open items.

### Pre-clean conservatism — a "next-week" tag is not sufficient

When pre-cleaning next week's plan from the task manager's next-week tag + postponed carryover, EXCLUDE items whose underlying task completed within the current week. Be MORE conservative than "everything tagged next-week" — some tags are stale, some items were deprioritized between weeks.

Carry forward only if EITHER:
- (a) tagged next-week AND modified within the last 14 days, OR
- (b) explicitly postponed in the prior week plan AND not just completed.

When in doubt, surface it as an orphan for a user decision instead of auto-rolling.

### External-system batch write requires an explicit final go-ahead — per-item triage approval ≠ push approval

Any write that hits an **external system** (a batch push to your external task DB per CONFIG §6, batch task creation, a vault-file commit of a derivative narrative like a retro or weekly status, an email-draft creation) requires an explicit final **"push"** confirmation AFTER per-item triage completes. Per-item approval authorizes the *disposition* for each item; the batch write itself needs its own one-token go-ahead.

**Mandatory shape:**
1. Run per-item triage (push/skip/edit/drop) to collect dispositions for all N items.
2. **End-of-flow recap** — show a compact summary of all dispositions: `N to push (titles) | N to skip (titles) | N edited (titles + edits) | N dropped`.
3. Ask one-token confirm: "Ready to push to <external system>?" — wait for explicit "push" / "go" / "yes".
4. THEN execute the batch write.

The recap is the cheap revision opportunity — the user often realizes an earlier disposition should have gone the other way once he sees the consolidated pattern.

**Exempt:** single-item writes (no batch surface to recap), and idempotent appends to internal files where the user already approved the content.

### Two-source confirm on completion-set queries before derivative writes

Any time a skill (retro, reconciliation, weekly-priorities look-back) writes a derivative narrative whose conclusions depend on a task-manager **completion-set query** — "what got completed in window W" — cross-check via a second independent path BEFORE publishing the narrative. Single-query completion counts are advisory, not authoritative.

Acceptable second-path strategies (pick one):
1. Ask the user for a screenshot of the relevant period and reconcile against the query.
2. Query through multiple narrower time windows (e.g., 3 × 7d instead of 1 × 21d) and union the results; flag any item appearing in only one window.
3. Union by tag — query each planning tag separately and reconcile the returned sets.
4. Per-project query loop — query once per project filter and union; project-scoped queries are less likely to hit tool-side truncation.

Some task-manager export/logbook paths silently truncate large result sets without warning. When the first-path query returns a suspiciously round number (≤10, ≤25, ≤50), or a count smaller than the user's recollection, treat it as truncated until proven otherwise.

## Watch List

*Sub-threshold patterns observed but not yet promoted to rules. Heavy reflect increments evidence count on each run; promotes when a pattern hits 3+ signals (or a judgment override for high-impact, low-evidence cases).*

<!-- Format: - first-seen-date — "<pattern description>" — N signals so far. Note. -->

## Signal Log

*Append-only. Written Tier A whenever the user gives meta-feedback on how a skill ran. **Replace the EXAMPLE line below with real signals as they accumulate.***

<!-- Format: - YYYY-MM-DD | <action> | "<quote or paraphrase>" | skill=<skill> | reason="<short>" -->

- 2026-01-01 | correction | "all of those meetings actually need summaries — don't drop them to save tokens" | skill=process-meetings | reason="EXAMPLE — token-saving optimizations that skip summary generation are wrong by default; ask when the cost is meaningful. (Delete this line; replace with real signals.)"
