# Repo & package naming recommendations

## Recommended strategy

| Goal | Recommendation |
|------|----------------|
| **Primary** | Open PR to `pouyanafisi/gmail-mcp` — best community outcome |
| **Backup / visibility** | Public fork under your org while PR is open |
| **npm** | Only publish a scoped package if upstream is slow; prefer upstream merge |

---

## Option A — Upstream only (best)

No new repo needed.

- **Repo:** contribute to `github.com/pouyanafisi/gmail-mcp`
- **npm:** stays `@pouyanafisi/gmail-mcp`
- **Credit line:** "Contributed send-as alias support via PR #XXX"

**Pros:** Zero maintenance fork, maximum goodwill, no ecosystem fragmentation.  
**Cons:** Depends on maintainer review timeline.

---

## Option B — Public fork mirror (recommended if publishing)

Use while upstream PR is pending or if you want a portfolio artifact.

### GitHub repo names (ranked)

| Rank | Repo name | Org examples | Notes |
|------|-----------|--------------|-------|
| ⭐ 1 | `gmail-mcp-send-as` | `foothold-venture-studios/gmail-mcp-send-as` | Clear, searchable, describes the delta |
| 2 | `gmail-mcp` | `foothold-venture-studios/gmail-mcp` | Fine as a fork; less obvious what's different |
| 3 | `cursor-gmail-mcp-send-as` | personal or org | Good if targeting Cursor users specifically |
| ❌ Avoid | `gmail-mcp-v2`, `gmail-mcp-pro` | — | Implies replacement / commercial fork |

### Suggested GitHub description

```
Gmail MCP fork: send from verified aliases + Reply-To. Built for Cursor & MCP clients.
```

### Suggested topics (GitHub tags)

```
gmail, mcp, model-context-protocol, cursor, send-as, email, oauth2, typescript
```

---

## Option C — npm package (optional)

Only if you need `npx` install and upstream hasn't merged.

| Rank | Package name | Notes |
|------|--------------|-------|
| ⭐ 1 | `@foothold-ventures/gmail-mcp-send-as` | Scoped, unambiguous, won't collide |
| 2 | `@foothold/gmail-mcp` | Shorter; still clearly yours |
| ❌ Avoid | `@pouyanafisi/gmail-mcp` | Not your scope; confuses users |
| ❌ Avoid | `gmail-mcp` | Almost certainly taken |

**package.json name example:**

```json
{
  "name": "@foothold-ventures/gmail-mcp-send-as",
  "version": "2.1.0-send-as.1",
  "description": "Gmail MCP with send-as alias and Reply-To support. Fork of @pouyanafisi/gmail-mcp.",
  "repository": {
    "type": "git",
    "url": "git+https://github.com/foothold-venture-studios/gmail-mcp-send-as.git"
  },
  "bugs": {
    "url": "https://github.com/foothold-venture-studios/gmail-mcp-send-as/issues"
  },
  "homepage": "https://github.com/foothold-venture-studios/gmail-mcp-send-as#readme"
}
```

Use a pre-release semver suffix (`2.1.0-send-as.1`) until/unless you intend long-term maintenance.

---

## Branding / attribution checklist

Regardless of repo name:

- [ ] Keep **MIT license** and Pouya Nafisi copyright in `LICENSE`
- [ ] README first paragraph: "Fork of [pouyanafisi/gmail-mcp](...)"
- [ ] Link to upstream PR if open
- [ ] No credentials, personal paths, or API keys in the repo
- [ ] `CONTRIBUTING.md` note: prefer upstream if PR merges

---

## Suggested publish sequence

1. **Fork** `pouyanafisi/gmail-mcp` → `foothold-venture-studios/gmail-mcp-send-as`
2. **Push** your branch with the 5-file patch
3. **Open upstream PR** from the same branch (or a clean branch off upstream `main`)
4. **Set fork README** using `docs/FORK_README_DRAFT.md`
5. **Optional:** short post — "We contributed send-as support to Gmail MCP" with link to PR + fork
6. **If merged upstream:** archive fork or add banner "Merged upstream — use @pouyanafisi/gmail-mcp"

---

## One-liner for LinkedIn / blog

> We patched the Gmail MCP server so Cursor can send from verified alias addresses (j@paill.net, brand inboxes, etc.) — not just the primary Gmail account. Open-sourced the change for the MCP community.
