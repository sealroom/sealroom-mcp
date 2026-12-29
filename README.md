<p align="center"><img src="icon.png" width="96" alt="Sealroom"></p>

# Sealroom MCP Server

Sealroom's official MCP server. [Sealroom](https://sealroom.com) is a secure, AI-native alternative to DocSend, Papermark, Datasite and other data rooms, built to be run from your assistant. Connect Claude, ChatGPT, Cursor or another MCP client to your team and ask it to:

- **Share a document**: make a link with a verified email, password, NDA, expiry date or watermark.
- **Run a data room**: set up folders, groups and permissions, and handle questions and request lists.
- **See who read what**: visits, reading time per page, and one person's history across links.
- **Collect signatures**: send a document to its signers and see where each one stands.
- **Ask your documents**: get answers that cite the document and page.

This repository holds the connection configs and listing metadata. Sealroom hosts the server, and its source is not public.

| | |
|---|---|
| **URL** | `https://mcp.sealroom.com/mcp` |
| **Transport** | Streamable HTTP |
| **Auth** | OAuth 2.1 with PKCE and dynamic client registration, or an API key as `Authorization: Bearer` |
| **Plan** | Business or higher |
| **Docs** | [sealroom.com/docs/developer/mcp](https://sealroom.com/docs/developer/mcp) |

## Connect

Most clients sign you in through the browser. Pick a team, then approve **Read** or **Read and write**.

**Claude Code**: install the plugin

```
/plugin marketplace add sealroom/sealroom-mcp
/plugin install sealroom@sealroom
```

or add the server directly, then sign in from `/mcp`:

```bash
claude mcp add --transport http sealroom https://mcp.sealroom.com/mcp
```

**Claude (web and desktop)**: Customize → Connectors → Add → Add custom connector → `https://mcp.sealroom.com/mcp`.

**Codex**: add this to `~/.codex/config.toml`, then run `codex mcp login sealroom`

```toml
[mcp_servers.sealroom]
url = "https://mcp.sealroom.com/mcp"
```

**Cursor** (`~/.cursor/mcp.json`) and other clients that take a URL:

```json
{
  "mcpServers": {
    "sealroom": { "url": "https://mcp.sealroom.com/mcp" }
  }
}
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/sealroom/sealroom-mcp
```

**Clients that only run local servers**: use the [`@sealroom/mcp`](https://www.npmjs.com/package/@sealroom/mcp) package with an API key from Settings → API keys

```json
{
  "mcpServers": {
    "sealroom": {
      "command": "npx",
      "args": ["-y", "@sealroom/mcp"],
      "env": { "SEALROOM_API_KEY": "sr_..." }
    }
  }
}
```

## Tools

A full-access connection lists more than 200 tools. Connect to `https://mcp.sealroom.com/mcp?tools=core` for the 61 that most work needs. These are a good start:

| Task | Tool |
|---|---|
| Which team and access do I have? | `me_get` |
| Find a document | `documents_list` |
| Make a link | `links_create` |
| Who opened this link? | `links_visits` |
| How was this document read? | `analytics_document` |
| What do our documents say about this? | `ai_ask` |

In chat apps that support MCP Apps, many tools also show a card, such as a link with its protections or views over time.

## What it may do

- Signed in with OAuth, the assistant has your role in the one team you picked. With **Read**, it cannot change anything in the team.
- With an API key, it can only use the key's scopes.
- It can never change members, invitations, API keys or single sign-on.
- Its changes are recorded in the audit log.

Documents and visitors can contain text meant to mislead an assistant. Review what it plans to change or send.

## Support

- Email: [hello@sealroom.com](mailto:hello@sealroom.com) · Security: [security@sealroom.com](mailto:security@sealroom.com)
- [Privacy](https://sealroom.com/legal/privacy-policy) · [Terms](https://sealroom.com/legal/terms-of-service)

The configs in this repository are MIT licensed. The Sealroom service is covered by its [terms](https://sealroom.com/legal/terms-of-service).
