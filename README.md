# DS Blob Animation

Static single-page generator for animated, blurred gradient "blob" shapes — a procedural recreation of Fueled's `background-blur` block effect, with full controls for shape, palette, background, motion, and glow.

**Live:** https://ds-blob-animation.pages.dev

## Stack
- Single `index.html` (no build step) — HTML5 canvas + vanilla JS.
- Hosted on Cloudflare Pages.

## Deploy
Auto-deploys to Cloudflare Pages on every push to `main` via GitHub Actions
(`.github/workflows/deploy.yml`).

Manual deploy:
```bash
CLOUDFLARE_ACCOUNT_ID=87478c771328dcf0eb37c82a0aac14fe \
  wrangler pages deploy . --project-name ds-blob-animation --branch main --commit-dirty=true
```
