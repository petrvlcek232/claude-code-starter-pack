# MCP Connector Setup

Connectors give Claude Code "hands" — access to GitHub, your database, etc. (Playbook 2.4.)
Verified shapes, June 2026. **Always grab the exact line from each tool's own
"connect to Claude" docs** — URLs and auth differ per tool and change over time.

## The two shapes

**Remote (HTTP) — most hosted services:**
```bash
claude mcp add --transport http <name> <server-url> [--header "Authorization: Bearer <token>"]
```

**Local (stdio) — tools that run as a local command:**
```bash
claude mcp add <name> -- <command to start the server>
```

## Verified examples

GitHub (needs a Personal Access Token):
```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_GITHUB_PAT"
```

Notion:
```bash
claude mcp add --transport http notion https://mcp.notion.com/mcp
```

## Other common connectors

For **Supabase**, **Vercel**, **Slack**, **PostHog** and others, the exact command (HTTP URL
or local `npx` command, and which token/scope it needs) is published in each tool's docs —
search "[tool] MCP Claude Code". Don't guess the URL; copy theirs. The shape will be one of
the two above.

## Manage them

```bash
claude mcp list        # see what's connected
claude mcp remove <name>
```

Connectors are saved to `.mcp.json` in your project, so collaborators get the same tools.
You rarely edit that file by hand — the `claude mcp add` command writes it.

## Safety

- Give each connector the **narrowest** access that works (read-only when you can).
- Never paste tokens into a chat message — they belong in the `add` command / env only.
- Only connect tools you're actively using. Reach is powerful; treat it like the real account.
