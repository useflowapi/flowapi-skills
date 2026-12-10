# FlowAPI Agent Skill (`useflowapi`)

Teach Claude Code, Cursor, Codex, Antigravity, and OpenClaw how to quote, generate, and poll AI images and videos through [FlowAPI](https://useflowapi.com/mcp?utm_source=github&utm_medium=skill&utm_campaign=b2d-mcp) (13 models, flat USD pricing, automatic refunds on failed jobs).

## 1. Get an API key

Create a free `$0` test key (`flow_sk_test_…`) or a live key (`flow_sk_live_…`) here:

https://useflowapi.com/mcp?utm_source=github&utm_medium=skill&utm_campaign=b2d-mcp

Export it in your shell:

```bash
export FLOWAPI_API_KEY="flow_sk_test_..."
```

## 2. Install the skill

### One-command install (Claude Code / Cursor / Codex / Antigravity / OpenClaw)

If you use the open `skills` CLI:

```bash
npx skills add useflowapi/flowapi-skills --skill useflowapi
```

### Manual install by client

Copy the `skills/useflowapi/` folder (containing `SKILL.md`) into your client's skills directory:

| Client      | Project path                 | Global path                      |
| ----------- | ---------------------------- | -------------------------------- |
| Claude Code | `.claude/skills/useflowapi/` | `~/.claude/skills/useflowapi/`   |
| Cursor      | `.cursor/skills/useflowapi/` | `~/.cursor/skills/useflowapi/`   |
| Codex       | `.codex/skills/useflowapi/`  | `~/.codex/skills/useflowapi/`    |
| Antigravity | `.agents/skills/useflowapi/` | `~/.agents/skills/useflowapi/`   |
| OpenClaw    | `skills/useflowapi/`         | `~/.openclaw/skills/useflowapi/` |

## 3. Connect the MCP server (recommended)

Pairing this skill with the MCP server lets your agent call `list_models`, `quote`, `generate`, `get_job`, `get_balance`, and `upload_file` directly without writing shell commands.

### Option A: Remote Streamable HTTP (Recommended · zero install)

Works directly in Claude Code, Cursor, Codex, Antigravity, and OpenClaw with no npm or local build step:

- Endpoint: `https://useflowapi.com/mcp`
- Header: `Authorization: Bearer $FLOWAPI_API_KEY`

### Option B: Local stdio (Self-built from GitHub for all 10 tools or stdio-only clients)

If your client only supports local stdio or you need the extra `list_jobs`, `cancel_job`, and `get_usage` tools, clone and build the open-source stdio server from https://github.com/useflowapi/flowapi-mcp-server:

```bash
git clone https://github.com/useflowapi/flowapi-mcp-server.git && cd flowapi-mcp-server && npm install && npm run build
```

Then register the built `dist/cli.js` in your `mcp.json`:

```json
{
  "mcpServers": {
    "useflowapi": {
      "command": "node",
      "args": ["/path/to/flowapi-mcp-server/dist/cli.js"],
      "env": {
        "FLOWAPI_API_KEY": "flow_sk_test_..."
      }
    }
  }
}
```

Full setup instructions for every client: https://useflowapi.com/mcp?utm_source=github&utm_medium=skill&utm_campaign=b2d-mcp
