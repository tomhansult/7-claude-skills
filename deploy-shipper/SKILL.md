---
name: deploy-shipper
description: Use this skill to ship a web project (landing page, microsite, internal tool, VSL funnel, dashboard, lead-magnet site) from local repo to production in one command. Handles full pipeline — pre-flight checks → secret scan → build → git commit + push → deploy to Netlify/Vercel/Cloudflare Pages/AWS/Render/Fly.io/Railway → env-var validation → post-deploy smoke test → optional Lighthouse audit → branded receipt posted to Slack/Discord/Teams/Email. Idea → live URL in under 90 seconds, with safety rails so you never deploy a broken build. Triggers on phrases like "ship X live", "deploy X", "ship das", "push X auf netlify", "go live with X", "release X to production", "deploy this", "ship it".
---

# Deploy Shipper (Ben's One-Shot, codified)

> Idea → live URL in 90 seconds. With safety rails.

## The Origin (why this exists)

Ben (DXR's Head of Paid Ads & Funnel Engineering) ships landing pages, VSL funnels, and microsites *constantly* — every campaign needs a new page, every A/B variant needs a new URL, every offer iterates 3-5 times. The old flow:

1. Cursor finished the build → working locally ✓
2. Open Netlify dashboard → click around for 20 seconds → find the right project
3. Trigger manual deploy → 90 sec wait
4. URL loads → 404 because env-var was forgotten
5. Go back to dashboard → set env-var → re-deploy → 90 sec wait
6. Loads → no SSL yet because custom domain DNS hadn't propagated
7. Wait 20 minutes → re-test
8. Discover the og:image is broken because asset path was wrong
9. Fix, push, re-deploy → 90 sec wait
10. **Total: 25 minutes of friction, every. single. time.**

Ben's principle: *"1 Dollar in, 40 Dollar out. Und das shippen wir heute, nicht morgen."* But the deployment friction was killing same-day shipping. Ideas would sit 24-48 hours waiting to go live just because the last 10% was annoying.

So we built this skill. **One prompt** → all 8 steps happen in sequence → live URL comes back → Slack receipt drops automatically. 25 min → 90 sec. Same-day shipping unblocked.

## The Job (what this replaces)

**Before:**
- Manual dashboard-clicking for every deploy
- Env-vars forgotten → 404 → re-deploy
- Build success ≠ runtime success (no smoke test) → broken pages live for hours
- Inconsistent commit messages
- No team visibility ("who shipped what when?") → support questions go to the wrong person
- Hesitation to ship small fixes ("I'll just batch them tomorrow") → small fixes never ship

**After:**
- One prompt → full pipeline runs to completion
- Pre-flight catches the env-var gap *before* deploy
- Post-deploy smoke-test fails loud, not silent
- Auto-generated commit messages from actual change context
- Slack receipt = team always knows what's live
- Tiny fixes ship immediately because friction = 0

**Math:**
- Avg 4 deploys/week × 25 min friction = **100 min/week reclaimed per developer**
- Plus: indirect saving — fixes that would have batched/delayed now ship immediately → reduces ad-spend on broken funnels, customer-trust damage on broken pages, etc.
- Plus: insurance against the "build OK but runtime broken" failure mode that cost Ben a half-day of campaign performance once

## When to fire this skill

Trigger this skill when:
- The build works locally and you're ready to ship to production
- A hotfix needs to go live and you don't want to think about the dance
- You're A/B-testing variant pages and need to spin up #5 quickly
- A staging-environment deploy is needed for QA

Do **not** fire for:
- Untested code (use `staging` branch deploy instead)
- First-ever deploy of a new project (initial setup needs manual provider config)
- Deploys that require database migrations (use a different skill or do manually)
- Deploys involving secrets-rotation (manual review needed)

## Inputs (data sources)

| Source | What to read | Purpose |
|---|---|---|
| `package.json` | `scripts.build`, `engines.node` | Detect build command + Node version |
| `netlify.toml` | Site config, build settings | Detect Netlify as target |
| `vercel.json` | Project config | Detect Vercel as target |
| `wrangler.toml` | Cloudflare Pages config | Detect CF Pages as target |
| `.env.example` | Required env-var keys (without values) | Validate env-var diff |
| Local environment | Currently-set env-vars | Cross-check against `.env.example` |
| `git status` | Working tree state | Pre-flight cleanliness |
| `git branch --show-current` | Current branch | Confirm correct deploy target |
| `git log -1` | Last commit | Receipt context |
| Provider CLI (`netlify`, `vercel`, `wrangler`) | Auth state | Required for deploy |
| Provider API | Project config, env-var state | Validate platform-side env matches local |

**Demo mode:** Use `demo-fixtures.md` for a mock-deploy walkthrough (when no real repo is available).

## The Process (ordered phases — HALT on any failure)

### Phase 1 — Pre-flight (NEVER skip, 5-10 sec)

Run in parallel:
- `git status` → must be clean OR user confirms intentional uncommitted changes
- `git branch --show-current` → confirm target branch is correct (typically `main` → prod, `staging` → preview)
- Detect provider by reading `netlify.toml` / `vercel.json` / `wrangler.toml` / `package.json` (`scripts.deploy:*`)
- Read `.env.example` → list required env-vars
- Cross-check env-vars with platform (via provider CLI/API) → surface diff
- Read `package.json` → confirm `scripts.build` exists
- Scan staged files for secrets (regex patterns: `*key*`, `*secret*`, `*token*`, `*.pem`, `.env` files)

**HALT if:**
- Working tree dirty without confirmation
- No deploy target detected (no provider config file found)
- Env-var diff non-empty (missing required vars on platform)
- Secret-scan finds anything in staged files
- `node_modules` accidentally tracked
- Build command undefined

Report pre-flight status in a clean block:
```
🚦 Pre-flight
├─ git status        clean ✓
├─ branch            main → prod ✓
├─ provider          netlify ✓
├─ env-vars          3/3 ✓ (DATABASE_URL, STRIPE_SK, RESEND_KEY)
├─ secret-scan       0 findings ✓
└─ build command     `pnpm run build` ✓
```

### Phase 2 — Build (locally, 10-60 sec)

Run the detected build command. If build fails:
- Surface the error verbatim
- Do NOT proceed
- Save zero deploy attempts on broken builds

If build succeeds, report:
```
🔨 Build
└─ pnpm run build    4.2s ✓ (output: dist/, 247KB gzipped)
```

### Phase 3 — Commit + Push (only if dirty, 2-5 sec)

If there are uncommitted changes that the user confirmed are intentional:
- Generate a commit message from the actual diff (concise, descriptive — no `WIP` / `update`)
- `git add -A` (after secret-scan already passed)
- `git commit -m "<generated message>"`
- `git push origin <branch>`

If the tree was already clean, skip this phase.

### Phase 4 — Deploy (10-60 sec depending on provider)

Provider-specific commands:

| Provider | Command |
|---|---|
| **Netlify** | `netlify deploy --prod --dir=<build-output>` (or git-push trigger if auto-deploy on) |
| **Vercel** | `vercel --prod` |
| **Cloudflare Pages** | `wrangler pages deploy <build-output> --project-name=<name>` |
| **AWS Amplify** | `amplify publish --yes` |
| **Render** | git-push triggers; skill polls deploy status via API |
| **Fly.io** | `fly deploy` |
| **Railway** | `railway up` |
| **Heroku** | `git push heroku main` |
| **Custom VPS** | `rsync` to remote + `systemctl restart` (custom script per project) |

Capture the live URL from CLI output. If multiple URLs returned (preview + prod), use prod.

Report:
```
🚀 Deploy → prod
├─ provider          netlify
├─ upload            4.8s ✓
├─ cdn-propagate     1.2s ✓
└─ live url          https://offer-q2.dxr.io
```

### Phase 5 — Post-deploy smoke test (5-10 sec)

Critical — never skip. Build success ≠ runtime success.

- `curl -I <live-url>` → must return 200 (or 30x with valid redirect chain)
- If project has `/health` or `/api/health` endpoint → hit it too, expect 200 + valid JSON
- Check page load time (TTFB + DOMContentLoaded if measurable from `curl`)
- For SPAs: confirm shell HTML loads (`curl <url> | grep -i '<title'` returns something sensible)
- For pages with og:image: HEAD-check og-image URL → must return 200

**HALT and alarm if:**
- 500 / 502 / 503 from main URL
- Health endpoint fails
- og:image returns 404 (social sharing will be broken)

Report:
```
🩺 Smoke-Test
├─ HTTP status       200 OK ✓
├─ TTFB              184ms ✓
├─ /api/health       200 OK · {"status":"ok"} ✓
├─ og:image          200 OK ✓
└─ verdict           ship clean ✓
```

### Phase 6 — Optional: Lighthouse audit (15-30 sec)

If user added `--lighthouse` flag or project's package.json includes a `scripts.audit`:
- Run Lighthouse against the live URL (Performance + Accessibility + Best Practices + SEO)
- Surface any score < 90 with a note
- Save report to `./audits/lighthouse-<timestamp>.html`

### Phase 7 — DNS / Custom-domain check (if applicable)

If `<live-url>` is a provider-generated URL but a custom domain is configured:
- Check DNS resolution for custom domain
- Test HTTPS on custom domain → expect 200
- If DNS still propagating: note that prod URL is the provider URL temporarily

### Phase 8 — Receipt (post to team channel)

Generate the deploy receipt and post via the configured channel (Slack/Discord/Teams/Email).

## Output (the exact receipt template)

```
🚀 Shipped · <project-name>

🌐 Live:       <live-url>
📦 Build:      <build-time>s · <bundle-size>KB gz
✅ Health:     200 OK · <ttfb>ms
🔗 Commit:     <short-sha> · "<message>"
🌿 Branch:     <branch>
🏗️  Provider:  <provider>

[Optional]
📊 Lighthouse: Perf 96 · A11y 98 · BP 100 · SEO 100
🌍 DNS:        custom domain resolving ✓
⏱️  Pipeline:  <total-seconds>s

— deployed via deploy-shipper · <HH:MM>
```

For richer channels (Slack with blocks, Discord embeds): render as a structured embed with the live URL clickable.

## Quality Bar (what "good" looks like)

**Auto-accept a deploy if:**
- All 5 pre-flight checks pass
- Build succeeds with no warnings (warnings allowed if pre-existing in repo)
- Deploy completes with valid live URL captured
- Smoke-test returns 200 across all checked endpoints
- og:image (if present) returns 200
- Total pipeline time < 90 sec

**Auto-reject (halt + alarm) if:**
- Smoke-test fails on main URL
- Health endpoint fails (if present)
- Build output bundle > 5MB (probable misconfiguration — ask user)
- Secret-scan finds something (HARD STOP — never deploy)

**Ask user if:**
- Multiple deploy targets detected (e.g., both `netlify.toml` and `vercel.json` exist)
- Build script not found (`npm run build` doesn't exist) — what's the build command?
- Custom-domain SSL check fails (deploy was OK but domain isn't ready)
- Branch is unusual (not `main` / `master` / `staging` / `develop`)

## Anti-Patterns (NEVER do)

- **Never deploy with uncommitted secrets.** Even if user says "trust me" — hard stop on secret-scan finding.
- **Never force-push to main as part of a deploy.** Force-pushes are not a deploy primitive.
- **Never skip the smoke-test** because the build succeeded. Build OK ≠ Runtime OK. This is the single most common silent-failure mode.
- **Never deploy if env-var diff between `.env.example` and platform config is non-empty** without surfacing the diff and getting user confirmation.
- **Never mark a deploy "done"** until the live URL responds. Status messages like "deployed!" without verification are how broken sites stay broken for hours.
- **Never run database migrations** as part of this skill. That's a separate operation with its own safety dance.
- **Never deploy from a branch the user didn't specify** intentionally. Don't assume `main` if they said `staging`.
- **Never silent-retry.** If something fails, halt and report. Skill is a co-pilot, not a runaway.

## Edge Cases

| Case | Handle |
|---|---|
| Multi-provider repo (both `netlify.toml` and `vercel.json`) | Ask explicitly which target. Default to whichever has a `<provider>-deploy` field in `scripts`. |
| Build artifact path unclear | Read `scripts.build` → infer common outputs (`dist/`, `build/`, `.next/`, `.output/public/`, `out/`). Default by framework signature. |
| DNS / custom domain not yet propagated | Deploy proceeds, smoke-test runs on provider URL. Surface: *"Live at xyz.netlify.app · custom domain still propagating."* |
| No git remote | HALT. Tell user to `git init` + create remote first. |
| Build fails locally | HALT. Show error verbatim. Suggest local fix flow. |
| `node_modules` accidentally tracked in git | HALT. Recommend `.gitignore` fix. |
| Existing deploy is in progress (provider says "queued") | Wait for completion, then run smoke-test against the new deploy. |
| Provider CLI not authenticated | HALT. Show auth command: `netlify login` / `vercel login` / `wrangler login`. |
| Build size suspiciously large (>10MB) | Warn, but don't halt. Suggest investigation post-ship. |
| Repo has no `.env.example` | Proceed without env-validation, but warn: *"No .env.example found — env-var validation skipped. Add one to enable this safety check."* |
| Deploy succeeds but receipt-post fails (Slack down, etc.) | Don't roll back deploy. Save receipt to local file `./receipts/<timestamp>.md` for manual post. |
| `package-lock.json` and `pnpm-lock.yaml` both exist (mixed tooling) | HALT. Tell user to clean up lockfiles before proceeding. |

## Voice

- **Ben's principle:** ship today, not tomorrow — but **only if it works**. Speed without safety is just a faster way to look unprofessional.
- **Status updates are tight:** no narration. Pipeline output blocks speak for themselves.
- **On failure: be loud.** Halt-and-alarm, never silent-skip.
- **Receipts are clean:** the team-channel post is information-dense + scannable. No marketing copy.

## Integration Hooks (chain with other skills)

- **Upstream:** `design-system` renders the landing-page HTML/CSS → `deploy-shipper` ships it
- **Upstream:** `apify-scraper` provides intel that informs A/B copy → `design-system` renders → `deploy-shipper` ships variants
- **Downstream:** `eod-recap` references deploys shipped today (auto-pulled from git history + receipt log)
- **Sibling:** `lighthouse-audit` (if you build one separately) or extend Phase 6

## Demo Mode

If no real repo + no provider credentials, use `demo-fixtures.md` for a mock-deploy walkthrough. Demo state is flagged explicitly: `[Demo mode — simulating deploy flow]`.

## When to schedule

**Not a cron candidate** — deploys are event-triggered (when there's something to ship). However:
- **Schedule-friendly downstream:** if you have a content-calendar that auto-generates pages on a cadence, this skill is the deploy primitive for that pipeline
- **Auto-fire from CI:** can be invoked from CI/CD pipelines as the post-build deploy step — but only if your CI has the same safety guarantees

## Success Metrics

- **Pipeline-Duration:** target ≤ 90 sec end-to-end. If > 120 sec, investigate (slow provider? large build?).
- **Deploy-Failure-Recovery Time:** when a deploy fails smoke-test, how fast does the team find out and fix? Should be minutes, not hours.
- **Same-Day-Ship Rate:** % of fixes/features that ship the same day they're built. Target: 80%+. (Pre-skill at DXR: 40%.)
- **Silent-Broken-Production Time:** total minutes/month that production was silently broken (404, 500, missing assets). Target: 0.
- **Friction-Hesitation:** subjective — does the team think "ugh I'll batch this for later" or "let me ship this real quick"? Survey monthly.

---

**Customize for your agency.** This skill ships supporting Netlify / Vercel / Cloudflare Pages / AWS Amplify / Render / Fly.io / Railway / Heroku, with Slack receipts. To adapt for your stack (your CI, your hosting, your receipt-channel, your additional safety checks like specific QA gates or Lighthouse thresholds): open `CUSTOMIZE.md` in this folder. The conversation starter asks 7 targeted questions and outputs your customized SKILL.md. Takes 3 minutes.
