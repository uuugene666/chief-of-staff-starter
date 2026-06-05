# Chief of Staff — Starter Kit

A clonable, tool-agnostic **Chief of Staff agent** for [Claude Code](https://claude.com/claude-code). It keeps you from forgetting what's happening across your projects, helps you prioritize, captures decisions, drafts your weekly plans, processes your meeting transcripts into action items, and acts as a thinking partner.

This is the **sanitized, shareable** version of a working personal Chief of Staff. It ships the *architecture* — no one's private data. On first launch, the agent **interviews you** and adapts itself to your tools, your projects, and how you work.

> **Brand-new to it?** Clone, open in Claude Code, and type `/onboard`. That's it — the agent takes it from there. Full steps in [SETUP.md](SETUP.md).

---

## What it does

- **Daily brief** — what's on today, what just happened, what you owe people, what's slipping.
- **Process meetings** — pulls your meeting transcripts, extracts action items + decisions, routes them to the right project, regenerates your weekly action items, and triages tasks into your task manager. A built-in verifier filters out low-confidence noise before anything reaches you.
- **Weekly priorities** — looks back at the week, helps you set priorities Socratically, and builds/enriches your Week Plan. Reconciles your plan with your task manager.
- **Project status** — regenerates a `STATUS.md` dashboard per project and keeps your project registry current.
- **Self-improvement** — learns from your corrections over time. Every time you override it, it logs a signal; periodically it distills those signals into updated rules. The agent you use in month three is sharper than the one you cloned.

## The core idea: architecture vs. configuration

Most personal agents hardcode "use Things, read this Obsidian vault, this is my client." This one separates the two:

- **`CLAUDE.md`** + **`skills/`** = *how* the agent behaves. Generic. Stable. The same for everyone.
- **`CONFIG.md`** = *your* bindings. Which task manager, which meeting tool, where your notes live, which projects exist, how much autonomy you're comfortable with. **The `/onboard` interview writes this for you.**
- **`MEMORY.md`** = what the agent learns about your world over time.

Change tools later? Re-run `/onboard`. Nothing else has to change.

## What you connect

The agent works with whatever you already use. During onboarding you'll pick:

| Slot | Examples | Required? |
|---|---|---|
| **Task manager** | Things, Todoist, Notion, Linear, Asana, or a plain markdown list | yes |
| **Meeting transcripts** | Read.AI, Granola, Fireflies, Otter, or manual paste | optional |
| **Planning surface** | Obsidian, Notion, Google Docs, or a markdown folder in this repo | yes |
| **External task hand-off** | a Notion DB, Linear, etc. (for delegating work to a dev team) | optional |

Each tool plugs in via an [MCP server](https://modelcontextprotocol.io/). Onboarding tells you exactly which ones to install for your choices, and which slots fall back to manual.

## Repo layout

```
CLAUDE.md          — operating rules (how the agent behaves) — generic
CONFIG.md          — YOUR bindings — written by /onboard
MEMORY.md          — what the agent learns about your world
PRIORITIZATION.md  — how it ranks and triages
RECONCILIATION.md  — how it keeps your plan and task manager in sync
skills/            — onboard, daily-brief, process-meetings, project-status-update, weekly-priorities, reflect, validate
learnings/         — the self-improvement substrate (rules + signal logs)
engagements/       — per-client protocol templates (optional)
```

## Quick start

```bash
git clone <this-repo-url> chief-of-staff
cd chief-of-staff
claude            # open Claude Code in this folder
```

Then in Claude Code:

```
/onboard
```

Answer the questions. The agent writes your `CONFIG.md`, tells you which MCP servers to install, and you're running. See [SETUP.md](SETUP.md) for the full walkthrough.

## Credit

Forked and sanitized from a personal Chief of Staff agent. The private original kept its owner organized for months; this is the bones, free for you to make your own.
