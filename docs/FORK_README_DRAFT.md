# Fork README draft — public mirror (if upstream PR is pending)

Use this README if you publish a public fork while waiting for upstream merge. Replace placeholders marked `[...]`.

---

```markdown
# Gmail MCP — Send-As & Reply-To

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen)](https://nodejs.org/)

**Send email from verified Gmail aliases via MCP** — built for Cursor, Claude Desktop, and other MCP clients.

A focused fork of [@pouyanafisi/gmail-mcp](https://github.com/pouyanafisi/gmail-mcp) adding:

- **`from`** — choose a verified Gmail *Send mail as* address
- **`replyTo`** — set an explicit Reply-To header
- **`list_send_as_aliases`** — list all sender identities on the account

> **Upstream PR:** [Link to your PR on pouyanafisi/gmail-mcp](https://github.com/pouyanafisi/gmail-mcp/pull/XXX)  
> If merged upstream, prefer installing `@pouyanafisi/gmail-mcp` directly.

## Why this exists

If you use one Gmail login for multiple brands or domains, the stock Gmail MCP always sends from your primary address. This fork lets AI assistants send from aliases like:

- `you@yourdomain.com`
- `support@company.com`
- `admin@brand.com`

…as long as they are configured and verified in Gmail → Settings → **Send mail as**.

## Quick start

### 1. Install

```bash
git clone https://github.com/[ORG]/[REPO].git
cd [REPO]
npm install
npm run build
```

### 2. Google Cloud / OAuth

Same as upstream gmail-mcp:

1. Enable **Gmail API** in Google Cloud Console
2. Create OAuth 2.0 credentials (Desktop app)
3. Save as `~/.gmail-mcp/gcp-oauth.keys.json`
4. Run `npm run auth`

### 3. Cursor MCP config

```json
{
  "mcpServers": {
    "gmail": {
      "command": "node",
      "args": ["/absolute/path/to/[REPO]/dist/index.js"],
      "env": {
        "GMAIL_OAUTH_PATH": "/home/user/.gmail-mcp/gcp-oauth.keys.json",
        "GMAIL_CREDENTIALS_PATH": "/home/user/.gmail-mcp/credentials.json"
      }
    }
  }
}
```

Restart Cursor after saving.

## New tools & parameters

### `list_send_as_aliases`

Lists verified sender addresses for the authenticated account.

**Example prompt:** *"List my Gmail send-as aliases"*

### `send_email` / `draft_email`

| Parameter | Required | Description |
|-----------|----------|-------------|
| `to` | Yes | Recipients |
| `subject` | Yes | Subject line |
| `body` | Yes | Plain-text body |
| `from` | No | Verified send-as address (e.g. `you@yourdomain.com`) |
| `replyTo` | No | Reply-To header address |

**Example prompt:**

> Send an email from you@yourdomain.com to client@example.com with reply-to you@yourdomain.com, subject "Follow up", body "Thanks for the call today."

## Example tool call

```json
{
  "to": ["client@example.com"],
  "subject": "Follow up",
  "body": "Thanks for the call today.",
  "from": "you@yourdomain.com",
  "replyTo": "you@yourdomain.com"
}
```

## All other features

This fork includes the full upstream feature set (search, labels, filters, attachments, batch ops, etc.). See the [upstream README](https://github.com/pouyanafisi/gmail-mcp) for complete documentation.

## Troubleshooting

| Issue | Fix |
|-------|-----|
| `Sender X is not a verified send-as alias` | Add/verify the address in Gmail → Settings → Send mail as, then run `list_send_as_aliases` |
| Sends from wrong address | Pass `from` explicitly; omitting it uses the primary account |
| MCP not updating | Fully quit and restart Cursor after config changes |

## Contributing

Contributions welcome. If this change lands upstream, please contribute there instead to avoid fragmentation.

1. Fork this repo
2. Create a feature branch
3. Open a PR with a clear test plan

## License

MIT — see [LICENSE](LICENSE).

Based on [pouyanafisi/gmail-mcp](https://github.com/pouyanafisi/gmail-mcp) by Pouya Nafisi.

## Maintainers

- [Foothold Venture Studios](https://github.com/[ORG]) — initial send-as / reply-to patch
- Original project: [Pouya Nafisi](https://github.com/pouyanafisi)
```
