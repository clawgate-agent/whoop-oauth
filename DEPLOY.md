# Deploy Whoop OAuth redirect pages (GitHub Pages)

## Goal
Host two static pages over HTTPS for Whoop Developer App settings:
- `privacy.html`
- `redirect.html`

## Option A: GitHub web UI (no CLI)
1) Create a new GitHub repo, e.g. `whoop-oauth`.
2) Upload the files in this folder (`privacy.html`, `redirect.html`, `README.md`).
3) In GitHub repo → **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main** / root
4) Wait 1–2 minutes for Pages to deploy.
5) Your URLs will be:
   - Privacy: `https://<github-username>.github.io/whoop-oauth/privacy.html`
   - Redirect: `https://<github-username>.github.io/whoop-oauth/redirect.html`

## Option B: GitHub CLI (gh)
Prereq: `gh auth login`

```bash
cd /Users/clawagate/.openclaw/workspace/whoop-oauth-pages

# create repo (change owner if needed)
gh repo create whoop-oauth --public --source . --remote origin --push

# enable pages from main branch root
gh api -X POST repos/:owner/whoop-oauth/pages \
  -f source[branch]=main \
  -f source[path]=/

gh api repos/:owner/whoop-oauth/pages | jq -r .html_url
```

If Pages already exists, update:
```bash
gh api -X PUT repos/:owner/whoop-oauth/pages \
  -f source[branch]=main \
  -f source[path]=/
```
