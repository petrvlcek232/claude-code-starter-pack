# Claude Code Starter Pack

Free, verified starter files for building real apps with Claude Code — June 2026.

Drop these into any project and Claude Code will hit the ground running: right commands,
right habits, right level of control from day one.

---

## What's inside

| File | What it's for |
|---|---|
| `cheatsheet.md` | One-page reference: install commands, slash commands, models, git safety net. Verified against current Claude Code docs. |
| `templates/CLAUDE-generic.md` | Minimal `CLAUDE.md` template — the file that tells Claude your stack, conventions, and what NOT to do. Copy → rename → fill in. |
| `mcp-setup.md` | How to connect GitHub, Notion, Supabase, and others to Claude Code with `claude mcp add`. Both remote (HTTP) and local (stdio) shapes. |
| `prompts/starter-prompts.md` | 15 copy-paste prompts covering scaffolding, feature writing, debugging, planning, security, deploy, and scope control. |

---

## Quick start

**1. Install Claude Code** (needs a paid Claude.ai plan — Pro or above):

```bash
# macOS / Linux
curl -fsSL https://claude.ai/install.sh | bash

# Windows PowerShell
irm https://claude.ai/install.ps1 | iex
```

**2. Add CLAUDE.md to your project:**

```bash
cd your-project
cp path/to/templates/CLAUDE-generic.md CLAUDE.md
# Edit CLAUDE.md: fill in your stack, one convention line, and one "don't" rule
```

**3. Open the cheatsheet and start building:**

```bash
claude         # starts Claude Code in your project
/init          # alternatively, let Claude generate a CLAUDE.md from your existing code
```

Keep `cheatsheet.md` open in a side panel the first week. The slash commands and git
safety habit (`git commit` before every Claude session) will save you.

---

## Want the full system?

These files are the free subset. The paid playbook goes much deeper:

**[Build with Claude: The Complete Developer Playbook](https://build-with-claude-playbook.vercel.app)**
$39 — 41 chapters across 7 levels (L0 setup → L6 shipping a real product), 8 step-by-step
blueprints with live demos, and the complete resource pack (50+ prompts, CLAUDE.md
templates for SaaS / CLI / API projects, full MCP setup guide, checklists).

Two places to preview before buying:
- **Free chapter** — install and first project: https://build-with-claude-playbook.vercel.app/read/install
- **Live blueprint demos**: https://build-with-claude-playbook.vercel.app/blueprints

---

## Kept up to date

Files in this repo are verified against current Claude Code docs and re-checked whenever
install commands, slash commands, or MCP connector shapes change. Last verified: June 2026.

---

## License

MIT — use freely in your own projects.
