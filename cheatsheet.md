# Claude Code Cheatsheet

One page. Verified June 2026 against code.claude.com/docs.

## Install (once)

```bash
# macOS / Linux (recommended)
curl -fsSL https://claude.ai/install.sh | bash

# Windows PowerShell (recommended)
irm https://claude.ai/install.ps1 | iex

# Any platform via npm (needs Node 18+)
npm install -g @anthropic-ai/claude-code
```

Verify and diagnose:

```bash
claude --version
claude doctor
```

> Claude Code needs a paid plan (Pro and up). The free Claude.ai plan does NOT include it.

## Launch

```bash
cd your-project
claude
```

## Slash commands (inside Claude Code)

| Command | What it does |
|---|---|
| `/clear` | Wipe the conversation — new, unrelated task |
| `/compact` | Summarize + keep going — long session, same task |
| `/init` | Generate a CLAUDE.md from your codebase |
| `/model` | Switch model (Haiku / Sonnet / Opus) |
| `/usage` | See how much of your plan allowance you've used |
| `/review` | Ask Claude to review recent changes |
| `/config` | Open settings |
| `/doctor` | Diagnose installation problems |
| `/help` | List every command |

## The task loop

Claude Code is an **agent**, not autocomplete: it Reads → Plans → Executes → Verifies.
A good task has three parts:

1. **Context** — which file / page / feature
2. **The change** — what should be different
3. **Constraints** — what to keep / avoid (e.g. "don't change the database")

Paste full error messages verbatim. Say what NOT to do. Commit before every session.

## Models — pick by task

| Model | Use for |
|---|---|
| **Haiku** | fast, cheap, simple/bulk work |
| **Sonnet** | the default — almost everything |
| **Opus** | hard problems: architecture, nasty bugs |

Rule: stay on Sonnet, escalate to Opus only when it's wrong, drop to Haiku for trivia.

## Context hygiene

- `/clear` when the chat is polluted with failed attempts
- `/compact` mid-task in a long session
- Point Claude at specific files so it reads only what it needs
- Keep a tight CLAUDE.md so you don't re-explain each session

## Git safety net

```bash
git status                 # what changed (run constantly)
git add -A
git commit -m "describe it" # save point — do this BEFORE letting Claude make changes
git restore .              # throw away uncommitted changes, back to last commit
```
