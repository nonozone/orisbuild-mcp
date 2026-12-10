# OrisBuild MCP Server (`orisbuild-mcp`)

> Official Streamable HTTP MCP server for **[OrisBuild](https://orisbuild.com)** — the curated directory of fast, no-signup, privacy-first indie web tools & free software alternatives.

Connect `https://orisbuild.com/api/mcp` to **Claude Code, Cursor, Codex, Antigravity, or Windsurf** so your AI coding agent can:
1. Search verified no-signup & 100% local zero-upload browser tools (`search_tools`)
2. Find free browser alternatives to expensive SaaS like Photoshop, Adobe Acrobat, Canva, Figma, Grammarly, Notion, Loom, and Excel (`find_alternatives`)
3. **Auto-submit your newly built web tool** directly from your IDE (`submit_tool`) — automatically verifies whether your site embeds the `Featured on OrisBuild` badge for free 48-hour Fast-Track approval
4. Generate ready-to-paste HTML & Markdown badge snippets (`get_badge_snippet`)

---

## Quick Setup (Zero API Key Required)

### Claude Code CLI
```bash
claude mcp add --transport http orisbuild https://orisbuild.com/api/mcp
```

### Cursor / Antigravity / Windsurf (`mcp_config.json`)
```json
{
  "mcpServers": {
    "orisbuild": {
      "url": "https://orisbuild.com/api/mcp"
    }
  }
}
```

### Discovery Endpoints
- **Streamable HTTP Endpoint**: `https://orisbuild.com/api/mcp`
- **MCP Manifest**: `https://orisbuild.com/.well-known/mcp.json`
- **LLM Index**: `https://orisbuild.com/llms.txt`
- **Interactive Docs & Live Tester**: `https://orisbuild.com/mcp`

---

## Example Prompt for Indie Makers

> "Use the `orisbuild` MCP server to call `submit_tool` for my web app (`name`, `url`, `tagline`, `noSignup: true`, `localOnly: true`), then embed the returned Featured on OrisBuild badge in my site footer."

## Available MCP Tools

| Tool | Description | Key Parameters |
| :--- | :--- | :--- |
| `search_tools` | Search curated no-signup & local-first web tools | `query`, `category`, `noSignupOnly`, `localOnly` |
| `find_alternatives` | Find free alternatives to paid SaaS | `software` (`photoshop`, `adobe-acrobat`, `canva`, `figma`, `grammarly`, `notion`, `loom`, `excel`) |
| `submit_tool` | Submit an indie web tool, auto-verify badge, return badge snippets | `name`, `url`, `tagline`, `category`, `noSignup`, `localOnly`, `replaces`, `contactEmail` |
| `get_badge_snippet` | Generate dark/light HTML & Markdown badge code | `slug`, `theme` (`dark` \| `light`) |

## Featured Badge Preview

[![Featured on OrisBuild](https://orisbuild.com/badges/featured-dark.svg)](https://orisbuild.com/?ref=github)
