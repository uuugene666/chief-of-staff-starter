# Engagements

This folder holds one **engagement file** per client (or per long-running internal initiative). An engagement file is the client-specific binding layer for the Chief of Staff agent — the same idea as the global `CONFIG.md`, but scoped to a single client.

## What an engagement file is

`CONFIG.md` tells the agent about *your* world (your tools, your projects, your autonomy comfort). An engagement file tells it about *one client's* world:

- **Folder bindings** — where this client's planning files, transcripts, and weight map live.
- **File-shape overrides** — any place this engagement deviates from the repo-default `STATUS.md` / `DECISIONS.md` / `CONTEXT.md` shape.
- **Stakeholder map** — who's who, mapped to roles (so gate logic keys off roles, not names).
- **Claim-level decision gate** — the weight thresholds that decide whether an extracted decision is auto-proposed, escalated for confirmation, or demoted to CONTEXT. Default logic: weight **≥ 8** auto-propose · **5–7** escalate for DRI confirm · **< 5** demote. The thresholds are configurable defaults — tune them per client.
- **Stakeholder weight map** — the `stakeholder × topic` numbers the gate reads.
- **Hard-date constraints** — fixed external dates the agent sequences around.
- **Owner test** — the rule that decides whether a piece of work is *yours* or an *external team's* (and therefore goes to your external task DB instead of your own task manager).
- **Meeting-routing bindings** — how this client's meetings are categorised and where transcripts land.

## When to create one

Create an engagement file when you start working with a client (or kick off an initiative) that has its own stakeholders, its own meeting cadence, and especially its own *external build team* you delegate work to.

```
cp ENGAGEMENT_TEMPLATE.md  <CLIENT>.md        # e.g.  cp ENGAGEMENT_TEMPLATE.md ACME.md
```

Then fill in every `<placeholder>` and delete (or rewrite) the `=== EXAMPLE ===` blocks. The template's fictional example uses persona **Sam Rivera** (studio **Northwind**), client **Acme**, external build team **BuildCo** — there to show shape, not to keep.

One file per engagement. A new client → a new sibling file here, never a fork of the agent's global config and never a file buried inside the client's own content folder.

## How the skills consume it

- **`skills/validate.md`** (the Phase 3.5 validator) reads the engagement file for every meeting routed to that client. It pulls the **claim-level decision gate** (§3), the **stakeholder weight map** (§4), and the **owner test** (§6) to decide which extracted decisions and external tasks survive to your approval gate. The validator keys off *roles and weights*, so you can change who fills a role without touching gate logic. If an engagement sets `Gate: OFF` (or has no weight map), the validator falls back to the strict filter + down-band classes alone.
- **`skills/process-meetings.md`** reads the **folder bindings** (§1), the **owner test** (§6) at its external-push phase, and the **meeting-routing bindings** (§7) to know how to categorise meetings, where to save transcripts, and where extracted items should land.

Anything an engagement file doesn't define falls back to the global defaults in `CONFIG.md` and `CLAUDE.md`.

## The separation rule

**Engagement state lives here — never mixed with your personal state.**

A file inside an engagement folder holds decisions, status, and context about *that client* only. It does not hold your personal bandwidth, unrelated travel, or other-project blockers — those belong in your own planning surface (CONFIG §4). It also doesn't hold workspace housekeeping (folder restructures, naming changes, how the agent operates) — that belongs in a separate `WORKSPACE_LOG.md`.

> Engagement state ≠ your personal state ≠ workspace state. Keep the three physically separate, and each stays trustworthy.
