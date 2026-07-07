# Gmail MCP — Send-As & Reply-To

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen)](https://nodejs.org/)

**Send email from verified Gmail aliases via MCP** — built for Cursor, Claude Desktop, and other MCP clients.

A fork of [@pouyanafisi/gmail-mcp](https://github.com/pouyanafisi/gmail-mcp) adding:

- **`from`** — choose a verified Gmail *Send mail as* address
- **`replyTo`** — set an explicit Reply-To header
- **`list_send_as_aliases`** — list all sender identities on the account

> **Upstream PR:** [pouyanafisi/gmail-mcp#1](https://github.com/pouyanafisi/gmail-mcp/pull/1)  
> If merged upstream, prefer installing `@pouyanafisi/gmail-mcp` from npm.

## Why this exists

If you use one Gmail login for multiple brands or domains, the stock Gmail MCP always sends from your primary address. This fork lets AI assistants send from aliases like `you@yourdomain.com`, `support@company.com`, or `admin@brand.com` — as long as they are verified in Gmail → Settings → **Send mail as**.

## Quick start

```bash
git clone https://github.com/Jammypai/gmail-mcp-send-as.git
cd gmail-mcp-send-as
npm install
npm run build
npm run auth
```

### Cursor `mcp.json`

```json
{
  "mcpServers": {
    "gmail": {
      "command": "node",
      "args": ["C:\\path\\to\\gmail-mcp-send-as\\dist\\index.js"],
      "env": {
        "GMAIL_OAUTH_PATH": "C:\\Users\\User\\.gmail-mcp\\gcp-oauth.keys.json",
        "GMAIL_CREDENTIALS_PATH": "C:\\Users\\User\\.gmail-mcp\\credentials.json"
      }
    }
  }
}
```

Restart Cursor after saving.

## New tools & parameters

### `list_send_as_aliases`

Lists verified sender addresses. Example prompt: *"List my Gmail send-as aliases"*

### `send_email` / `draft_email`

| Parameter | Required | Description |
|-----------|----------|-------------|
| `to` | Yes | Recipients |
| `subject` | Yes | Subject line |
| `body` | Yes | Plain-text body |
| `from` | No | Verified send-as address |
| `replyTo` | No | Reply-To header address |

**Example:**

```json
{
  "to": ["client@example.com"],
  "subject": "Follow up",
  "body": "Thanks for the call today.",
  "from": "you@yourdomain.com",
  "replyTo": "you@yourdomain.com"
}
```

## Full feature set

This fork includes all upstream Gmail MCP features (search, labels, filters, attachments, batch ops). See [upstream docs](https://github.com/pouyanafisi/gmail-mcp) for details.

## Troubleshooting

| Issue | Fix |
|-------|-----|
| `Sender X is not a verified send-as alias` | Verify address in Gmail → Send mail as; run `list_send_as_aliases` |
| Sends from wrong address | Pass `from` explicitly |
| MCP not updating | Fully quit and restart Cursor |

## Contributing

If upstream merges [PR #1](https://github.com/pouyanafisi/gmail-mcp/pull/1), contribute there to avoid fragmentation.

## License

MIT — see [LICENSE](LICENSE). Based on [pouyanafisi/gmail-mcp](https://github.com/pouyanafisi/gmail-mcp) by Pouya Nafisi.

**Maintainers:** [Jammypai](https://github.com/Jammypai) / [Foothold Venture Studios](https://github.com/Jammypai/Foothold)
