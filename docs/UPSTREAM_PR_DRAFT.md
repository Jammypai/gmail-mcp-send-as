# Upstream PR draft — send-as alias & Reply-To support

Use this as the GitHub PR title and body when opening a PR against [pouyanafisi/gmail-mcp](https://github.com/pouyanafisi/gmail-mcp).

---

## PR title

```
feat: add send-as alias selection and Reply-To support for send/draft email
```

---

## PR body

### Summary

Adds support for sending and drafting email from **verified Gmail send-as aliases**, plus an optional **Reply-To** header. Also adds a new MCP tool to list available sender identities.

This closes a common gap for users who manage multiple email identities (personal domain, work aliases, brand inboxes) from a single Gmail account — especially when using AI assistants via MCP.

### Motivation

Today, `send_email` and `draft_email` always send from the OAuth-authenticated primary address. Gmail supports multiple verified **Send mail as** identities, but this MCP did not expose that capability.

Real-world use cases:

- Send from `you@yourdomain.com` while authenticated as a Gmail account
- Route replies to a specific inbox via `Reply-To`
- Let an AI assistant discover valid sender addresses before sending

### Changes

#### New MCP tool

- **`list_send_as_aliases`** — calls `users.settings.sendAs.list` and returns verified aliases with display name, default reply-to, primary/default flags, and verification status.

#### Extended tools

- **`send_email`** — new optional parameters:
  - `from` — verified send-as email address (e.g. `you@yourdomain.com`)
  - `replyTo` — Reply-To header address
- **`draft_email`** — same optional parameters

#### Implementation

- **`EmailService.resolveSendParameters()`** — validates `from` against verified aliases; formats `From` header with display name when available; falls back to primary alias when `from` is omitted.
- **`EmailBuilder`** — uses resolved `fromHeader` instead of hardcoded `From: me`; adds `Reply-To` header when provided.
- **Types & Zod schemas** — `SendAsAliasInfo`, `ResolvedSendEmailParams`, schema updates.

### Backward compatibility

✅ Fully backward compatible.

- Omitting `from` preserves existing behaviour (primary account address).
- Omitting `replyTo` sends without a Reply-To header.
- No breaking changes to existing tool signatures.

### Example usage

**List available senders:**

```json
{}
```

→ `list_send_as_aliases`

**Send from a verified alias:**

```json
{
  "to": ["recipient@example.com"],
  "subject": "Hello",
  "body": "Sent from my domain alias.",
  "from": "you@yourdomain.com",
  "replyTo": "you@yourdomain.com"
}
```

### Test plan

- [x] `list_send_as_aliases` returns primary + verified aliases
- [x] `send_email` without `from` sends from primary (existing behaviour)
- [x] `send_email` with verified `from` sends with correct display name
- [x] `send_email` with unverified/unknown `from` returns a clear error listing available addresses
- [x] `replyTo` appears in outbound message headers
- [x] `draft_email` respects `from` and `replyTo`
- [x] TypeScript build passes (`npm run build`)

### Files changed

| File | Change |
|------|--------|
| `src/types/email.types.ts` | `from`, `replyTo`, `SendAsAliasInfo`, `ResolvedSendEmailParams` |
| `src/schemas/tool.schemas.ts` | `from`/`replyTo` on send schema; `ListSendAsAliasesSchema` |
| `src/services/email.service.ts` | `listSendAsAliases()`, `resolveSendParameters()` |
| `src/builders/email.builder.ts` | Dynamic `From` + `Reply-To` headers |
| `src/tools/tool-handlers.ts` | `list_send_as_aliases` handler; richer send/draft responses |

### Notes for reviewer

- Gmail requires `from` to be a **verified send-as alias** on the authenticated account; arbitrary From addresses are rejected by Gmail API.
- `users.settings.sendAs.list` requires `gmail.settings.basic` scope (already typical for Gmail MCP setups).
- Similar `from` support exists in other Gmail MCP implementations; this PR aligns with that established pattern.

### Related

- Inspired by real multi-identity Gmail usage with Cursor MCP
- Related prior art: [GongRzhe/Gmail-MCP-Server#78](https://github.com/GongRzhe/Gmail-MCP-Server/pull/78) (`from` parameter for send-as aliases)

---

## Suggested labels

`enhancement`, `email`

## Suggested reviewers note (optional comment)

> Happy to adjust naming (`from` vs `sendAs`), add tests, or split `list_send_as_aliases` into a follow-up PR if you prefer a smaller initial change set.
