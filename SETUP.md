# Setup Guide

Get your Chief of Staff running in about 15 minutes. You do **not** need to edit any files by hand — the `/onboard` interview does the configuration for you.

---

## 1. Prerequisites

- **[Claude Code](https://claude.com/claude-code)** installed (`npm install -g @anthropic-ai/claude-code` or the desktop app). You'll need a Claude account.
- **git** (to clone and to let the agent commit your state).
- **`jq`** (used by the session-wrap hook). On macOS: `brew install jq`. Optional — remove the `hooks` block in `.claude/settings.json` if you'd rather not.
- The accounts/apps for whatever tools you want to connect (task manager, meeting transcripts, notes).

## 2. Clone and open

```bash
git clone <this-repo-url> chief-of-staff
cd chief-of-staff
claude
```

`claude` opens Claude Code with this folder as the working directory, so it reads `CLAUDE.md` automatically.

## 3. Run onboarding

In Claude Code:

```
/onboard
```

The agent runs a short interview — one question at a time — covering:

1. **You** — name, role, your 1–3 north-star priorities.
2. **Task manager** — what you use for tasks in flight, your project/area names, your planning tags.
3. **Meeting source** — where transcripts come from (or "manual paste" / "none").
4. **Planning surface** — where you think and plan, and the folder paths for weekly plans / action items / retros.
5. **Meeting policy** — which meetings to process and what to extract.
6. **External hand-off** — whether you delegate work to an external team, and where.
7. **Autonomy** — how much the agent may do without asking.

At the end it **writes your `CONFIG.md`**, switches off any skills you don't need, and prints a checklist of MCP servers to install for your choices.

> Re-run `/onboard` any time you change tools. It only rewrites `CONFIG.md`.

## 4. Connect your tools (MCP servers)

Each tool the agent talks to is a [Model Context Protocol](https://modelcontextprotocol.io/) server. Onboarding tells you exactly which you need. Common ones:

| Slot | Typical MCP server | Notes |
|---|---|---|
| Tasks | `things-mcp`, `todoist-mcp`, Notion, Linear, … | Pick the one for your task manager |
| Meetings | `read-ai`, `granola-mcp`, Fireflies, … | Or skip and paste transcripts manually |
| Notes | filesystem access / Obsidian / Notion MCP | For reading & writing your planning surface |
| External tasks | Notion, Linear MCP | Only if you delegate to a dev team |

Add servers with `claude mcp add ...` (see Claude Code's MCP docs) or in your Claude config. If a slot has no MCP, the agent falls back to manual mode (you paste; it writes markdown).

After adding servers, grant file read access for your notes folder by adding a line to `.claude/settings.json` → `permissions.allow`, e.g.:

```
"Read(//Users/you/Obsidian/Work/**)"
```

## 5. First real run

Try these once configured:

- `daily brief` — orientation for today.
- `process meetings` — pull recent transcripts and turn them into action items + decisions.
- `weekly priorities` — build or enrich this week's plan.

## 6. How it grows with you

- The agent appends what it learns to `MEMORY.md` (people→project mappings, recurring meetings).
- Every time you correct it, it logs a signal in `learnings/`. Ask it to **`reflect heavy`** every week or two and it proposes rule updates from those signals — with your approval.
- At session end it commits your state to git (if you enabled that in onboarding). Push to your own GitHub repo to back it up across machines.

## Troubleshooting

- **"It doesn't know my tools."** `CONFIG.md` still has `<placeholders>`. Run `/onboard`.
- **"It can't read my notes."** Add a `Read(...)` permission for your notes path in `.claude/settings.json`.
- **"An MCP tool isn't found."** The server isn't installed/connected. Check `claude mcp list`.
- **"I don't want the auto-reflect prompt at session end."** Remove the `hooks` block from `.claude/settings.json`.

---

That's it. The architecture is the same one that kept its original owner organized for months — now pointed at your world.
