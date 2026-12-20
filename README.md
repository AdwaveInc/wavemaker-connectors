# Wavemaker connectors

Use [Wavemaker](https://wavemaker.io) inside your AI agent. Wavemaker makes and edits images,
video, music, voice, sound effects, ads and HTML5 banners. Every host below connects to the
same server, `https://api.wavemaker.io/mcp`, and you sign in with your own Wavemaker account
(OAuth). Work you start there spends your workspace's credits.

This repository holds only the install files: the server connection and a short skill that
tells an agent how to call the tools.

## Install

### Claude Code

```sh
/plugin marketplace add AdwaveInc/wavemaker-connectors
/plugin install wavemaker@wavemaker
```

To add only the server, run `claude mcp add --transport http wavemaker https://api.wavemaker.io/mcp`.
Then run `/mcp` and choose Authenticate to sign in.

### Grok Build (Cursor)

Install the plugin from this repository, or add the server with
[Add to Cursor](https://cursor.com/install-mcp?name=wavemaker&config=eyJ1cmwiOiJodHRwczovL2FwaS53YXZlbWFrZXIuaW8vbWNwIn0=).

### Gemini CLI

```sh
gemini extensions install https://github.com/AdwaveInc/wavemaker-connectors
```

### OpenClaw

Add the server to your OpenClaw config and sign in with `openclaw mcp login wavemaker`. The
skill is in `skills/wavemaker/`; copy it into your OpenClaw skills folder.

```json
{
  "mcp": {
    "servers": {
      "wavemaker": {
        "url": "https://api.wavemaker.io/mcp",
        "transport": "streamable-http",
        "auth": "oauth"
      }
    }
  }
}
```

### VS Code

Use [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=wavemaker&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.wavemaker.io%2Fmcp%22%7D).

### Codex

```sh
codex mcp add wavemaker --url https://api.wavemaker.io/mcp
codex mcp login wavemaker --scopes read,run,write
```

## Add it as a custom connector

In Claude on the web or desktop, open Customize, then Connectors, choose + and Add custom
connector. Enter `https://api.wavemaker.io/mcp`, connect, and sign in to Wavemaker. Turn it on
in the conversation's tools menu. On Team and Enterprise plans, an Owner adds it first in
Organization settings, under Connectors.

On grok.com, open Connectors, choose New Connector and Custom, enter
`https://api.wavemaker.io/mcp` and sign in to Wavemaker.

In ChatGPT, open Plugins, choose + and Add custom MCP server, pick Public endpoint, enter
`https://api.wavemaker.io/mcp`, set authentication to OAuth and sign in.

Any other MCP client connects over Streamable HTTP at `https://api.wavemaker.io/mcp`, with
OAuth 2.1 (PKCE and dynamic registration, scopes `read run write`). Without OAuth, send
`Authorization: Bearer <workspace key>` on every request.

## What's here

| File | For |
| --- | --- |
| `.claude-plugin/` | Claude Code plugin and marketplace |
| `.cursor-plugin/`, `mcp.json` | Grok Build / Cursor plugin and its server connection |
| `.mcp.json` | Claude Code's server connection |
| `gemini-extension.json` | Gemini CLI extension |
| `skills/wavemaker/` | The skill: how to call the tools (also the ClawHub package) |
| `server.json` | Official MCP Registry entry |

Docs are at [wavemaker.io/docs/mcp](https://wavemaker.io/docs/mcp). For help, see
[wavemaker.io/help](https://wavemaker.io/help) or write to hello@wavemaker.io.
[Privacy](https://wavemaker.io/privacy) · [Terms](https://wavemaker.io/terms)
