# Deploy to Netlify — 30 seconds

This folder is **drop-in ready** for Netlify. No build step needed.

## Option A — Drag & Drop (fastest)

1. Go to https://app.netlify.com/drop
2. Drag this entire unpacked folder onto the page
3. Done. Netlify gives you a `*.netlify.app` URL

## Option B — Netlify CLI

```bash
# Once, if you haven't:
npm install -g netlify-cli
netlify login

# In this folder:
netlify deploy --prod --dir=.
```

## Option C — Git-based deploy

1. Push this folder to a GitHub repo
2. In Netlify: New site → Import from Git → pick the repo
3. Build settings: leave empty (publish directory: `.`)
4. Deploy

## What's in here

```
.
├── index.html                  ← the landing page
├── netlify.toml                ← header rules (forces .md downloads)
├── robots.txt
├── dxr-claude-skills.zip       ← bulk-download (all 7 skills)
├── call-context-pack/          ← Skill 01
├── design-system/              ← Skill 02
├── sales-to-service-handover/  ← Skill 03
├── deploy-shipper/             ← Skill 04
├── apify-scraper/              ← Skill 05
├── skill-finder/               ← Skill 06
└── eod-recap/                  ← Skill 07
```

## Custom domain

In Netlify dashboard → Domain settings → Add custom domain.
Suggested: `skills.digitalxresults.de` or `dxr.io/skills` (with redirect).

## Verifying it works

After deploy, click each download button on the page. Files should download with their original filenames (not open as text in the browser). If a `.md` opens in-browser instead, the `netlify.toml` headers aren't loading — re-deploy.
