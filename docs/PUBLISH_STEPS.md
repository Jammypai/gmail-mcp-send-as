# Publish checklist — send-as / Reply-To patch

Branch: **`feat/send-as-alias-reply-to`**

## 1. Fork on GitHub (one-time)

1. Open https://github.com/pouyanafisi/gmail-mcp
2. Click **Fork** → choose org **`foothold-venture-studios`** (or your personal account)
3. Rename fork to **`gmail-mcp-send-as`** (Settings → General → Repository name) — optional but recommended

## 2. Add your fork as remote (local)

Replace `YOUR_ORG` with your GitHub org or username:

```powershell
cd C:\Users\User\.cursor\gmail-mcp
git remote add fork https://github.com/YOUR_ORG/gmail-mcp-send-as.git
```

If you kept the default fork name `gmail-mcp`:

```powershell
git remote add fork https://github.com/YOUR_ORG/gmail-mcp.git
```

## 3. Push branch to your fork

```powershell
git push -u fork feat/send-as-alias-reply-to
```

## 4. Open upstream PR

1. Go to your fork on GitHub
2. **Contribute** → **Open pull request** to `pouyanafisi/gmail-mcp` `main`
3. **Title:**

   ```
   feat: add send-as alias selection and Reply-To support for send/draft email
   ```

4. **Body:** paste contents of `docs/PR_BODY.md`

## 5. Set fork README (optional, for visibility)

Copy `docs/FORK_README_DRAFT.md` content into your fork's README (replace `[ORG]`, `[REPO]`, PR link).

## 6. Install GitHub CLI (optional, future PRs)

```powershell
winget install GitHub.cli
gh auth login
```

Then from this repo:

```powershell
gh pr create --repo pouyanafisi/gmail-mcp --base main --head YOUR_ORG:feat/send-as-alias-reply-to --title "feat: add send-as alias selection and Reply-To support for send/draft email" --body-file docs/PR_BODY.md
```

## Commit on this branch

```
feat: add send-as alias and Reply-To support for Gmail MCP

- Add list_send_as_aliases tool (users.settings.sendAs.list)
- Add optional from and replyTo to send_email and draft_email
- Validate from against verified Gmail send-as aliases
- Resolve From header with display name when available
- Document send-as usage in README
```

## Files in commit

- `src/types/email.types.ts`
- `src/schemas/tool.schemas.ts`
- `src/services/email.service.ts`
- `src/builders/email.builder.ts`
- `src/tools/tool-handlers.ts`
- `README.md`
- `docs/PR_BODY.md`
- `docs/UPSTREAM_PR_DRAFT.md`
- `docs/FORK_README_DRAFT.md`
- `docs/REPO_NAMING.md`
- `docs/PUBLISH_STEPS.md`
