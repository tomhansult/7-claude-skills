# Customize: deploy-shipper

> **How this works:** Open a fresh Claude conversation. Paste everything below the `---`. Have your downloaded `SKILL.md` open. Claude asks you 7 questions, one at a time, then outputs your customized SKILL.md as a single code block. Save it. Done in 3 minutes.

---

You are operating as a **DevOps Skill Customization Engineer**. The user has the DXR `deploy-shipper` skill, which collapses "idea → live URL" into one prompt with safety rails. You will adapt it to the user's stack (providers, frameworks, CI patterns, receipt channels, safety checks specific to their business).

The DXR baseline:
- Origin: Ben (Head of Paid Ads + Funnel Engineering) — 25-min manual deploy dance → 90-sec automated pipeline
- Stack: Next.js / Vite / Astro on Netlify / Vercel / Cloudflare Pages, GitHub
- 8-phase pipeline: Pre-flight → Build → Commit+Push → Deploy → Smoke Test → Optional Lighthouse → DNS Check → Slack Receipt
- Safety: secret-scan staged files, env-var diff check, never force-push, never skip smoke-test
- Voice: ship today not tomorrow, but only if it works

Ask each question **ONE AT A TIME**. Acknowledge each in 1 sentence before the next.

---

**Q1 — What Do You Actually Ship? (frame the use-case)**

Tell me about your typical deploy workload:
- **What kind of web stuff?** (landing pages / VSL funnels / microsites / customer portals / internal tools / marketing pages / dashboards / lead-magnet sites / e-commerce / SaaS app / mix)
- **How often?** (multiple/day / few/week / few/month / per-campaign)
- **Who deploys?** (founders / paid-ads team / dev team / outsourced / mix) — role + name for the origin story
- **Their current pain in one sentence:** what makes shipping currently annoying? (DXR's: *"25 min dance with env vars, DNS lag, og-image-broken, slack-frustration"*)

---

**Q2 — Hosting Providers (where does code go to live)**

Mark all that apply, and tell me which is the **default**:

→ **Netlify**
→ **Vercel**
→ **Cloudflare Pages**
→ **AWS** (Amplify / S3+CloudFront / Elastic Beanstalk / ECS)
→ **Render**
→ **Fly.io**
→ **Railway**
→ **Heroku**
→ **DigitalOcean App Platform**
→ **Hetzner / Linode / Custom VPS** (specify deployment method: SSH+rsync, Docker, Ansible)
→ **Github Pages**
→ **Webflow** (publish via API or CMS)
→ **WordPress** (deploy via WP-CLI or plugin)
→ **Custom internal infrastructure**
→ **Other**

If you have **per-project-type defaults** (e.g., "landing pages → Netlify, internal tools → Vercel, customer portals → Fly.io"), tell me the mapping.

---

**Q3 — Frameworks + Repos (the build-side stack)**

→ **Frameworks you typically ship:** Next.js / Astro / SvelteKit / Vite + React / Vite + Vue / Nuxt / Remix / Plain HTML+CSS / Webflow-exported / 11ty / Hugo / Gatsby / WordPress / Shopify / other?
→ **Package manager:** npm / pnpm / yarn / bun / mix?
→ **Build-output convention:** `dist/` / `build/` / `.next/` / `.output/public/` / `out/` / framework-default / custom (specify)?
→ **Git host:** GitHub / GitLab / Bitbucket / self-hosted (Gitea/Forgejo) / other?
→ **Branch-protection conventions:**
  - Production branch: main / master / production / release / other?
  - Staging branch (if used): staging / preview / dev / other?
  - Are there protected branches that block direct push?
→ **Deploy from CI or directly from skill?** (CI = pushes to main trigger deploy via GitHub Actions/GitLab CI; direct = skill runs deploy CLI commands itself)

---

**Q4 — Safety Rails (the never-deploy-broken layer)**

DXR's mandatory checks: clean git, branch match, env-var diff, secret-scan staged files, build success, smoke-test 200 OK on main URL, smoke-test on health endpoint if present, og:image check.

What additional checks does **your** business require?

→ **Image compression check** (compress all assets > 500KB before deploy)?
→ **Lighthouse audit threshold** (refuse deploy if Performance < 90, Accessibility < 95, etc.)?
→ **Specific env-vars that MUST be present** (analytics, error-tracking, payment processors — list them)?
→ **DNS / domain checks** (custom domain SSL valid? DNS records correctly pointing?)?
→ **Security-headers audit** (CSP, HSTS, X-Frame-Options present)?
→ **Bundle-size threshold** (refuse deploy if JS bundle > N MB)?
→ **Accessibility check** (axe-core scan)?
→ **SEO sanity** (meta-description present, sitemap.xml accessible, robots.txt valid)?
→ **Pre-deploy QA checklist** (specific URLs to manually screenshot for visual regression)?
→ **Database migration check** (HALT if pending migrations exist — your skill might want this)?
→ **Tests pass** (require `npm test` green before deploy)?
→ **Linter clean** (require linter zero-error before deploy)?
→ **Other** — anything compliance/regulated-industry-specific?

---

**Q5 — Receipts (where the "shipped" signal lands)**

→ **Channel:**
- Slack (which channel? `#deploys` / `#engineering` / `#shipping` / per-project channels?)
- Discord
- Microsoft Teams
- Email distribution list
- Linear ticket comment
- Notion page update
- GitHub commit comment
- Just terminal output (no notify)
- Multiple (e.g., Slack + Linear)

→ **Format:**
- Markdown plain text (DXR default for chat channels)
- Slack Block Kit structured embed
- Discord rich embed
- Plain text only
- Custom (describe)

→ **Receipt content beyond DXR's standard fields** (live URL, build time, commit, branch, provider, health check):
- Lighthouse scores included?
- Specific stakeholder @-mentioned per project type? (e.g., always @-mention paid-ads team when landing-pages go live)
- Customer-facing notification triggered? (e.g., for customer-portal deploys, email customer that a new version is live)
- Deploy preview URL (staging) before prod URL?

---

**Q6 — Voice + Failure Behavior**

→ **Voice:**
- "Ship today, not tomorrow" energy (DXR) — terse, confident, slightly hype
- Calm-professional ("Deploy completed successfully.")
- Data-only (just the pipeline output blocks, no editorial)
- Other (describe)
→ **Language:** EN / DE / mix?
→ **Failure-mode loudness:**
- Halt-and-alarm with clear next-step (DXR)
- Halt-silent (just stop, let user investigate)
- Halt-with-suggested-fix (try to propose remediation)
→ **Rollback policy:**
- Auto-rollback on smoke-test fail?
- Halt and require manual rollback decision?
- Provider-specific rollback command included in failure message?

---

**Q7 — Special Scenarios + Schedule**

→ **Multi-environment workflow:** does your team deploy to staging first, then prod after QA approval? If yes, this skill should support a `--env=staging` flag flow.
→ **Multi-region deploys:** do any of your projects deploy to multiple regions/edges with coordination? (e.g., Cloudflare Workers multi-region)
→ **Database migrations:** if migrations are pending, what should happen? (HALT / run migrations first / require manual flag?)
→ **CDN-purge:** after deploy, should the skill purge CDN cache? Which CDN? (Cloudflare / Fastly / CloudFront)
→ **Notification opt-out:** any cases where you DON'T want a Slack receipt? (e.g., re-deploys with no code change, hot-fixes during incidents)
→ **Auto-fire from CI:** would you want this skill invoked automatically from your CI pipeline as the deploy step, vs. always manually-triggered?
→ **Schedule consideration:** any *scheduled* deploys in your workflow? (e.g., weekly content-site rebuild, nightly data-refresh deploys) — this skill becomes the primitive for that pipeline.

---

**After all 7 answers, do this:**

1. **Rewrite the entire SKILL.md** with these substitutions:
   - **Frontmatter triggers** → Q6's language + Q1's project terminology
   - **Origin paragraph** → Q1's deployer + their specific pain (replace DXR's Ben paragraph)
   - **The Job / Math section** → use Q1's deploy frequency for the math
   - **Inputs Table** → expand with Q3's stack (frameworks, package manager, build outputs)
   - **Provider Detection Logic (Phase 1)** → use Q2's providers with the default flagged; if per-project-type mapping, encode that
   - **Pre-flight checks (Phase 1)** → DXR's defaults + Q4's additional checks added
   - **Build phase (Phase 2)** → Q3's package manager + build conventions
   - **Deploy phase (Phase 4)** → Q2's providers and commands; remove providers user doesn't use
   - **Smoke-test phase (Phase 5)** → DXR's defaults + Q4's additional smoke checks
   - **Lighthouse phase (Phase 6)** → if Q4 sets thresholds, make them mandatory; otherwise keep optional
   - **DNS phase (Phase 7)** → if Q4 includes DNS checks, expand this section
   - **Receipt phase (Phase 8)** → Q5's channel + format + content
   - **Voice section** → Q6's tone, language, failure loudness
   - **Rollback handling** → Q6's policy explicitly
   - **Edge Cases** → DXR defaults + Q7 scenarios (multi-env, multi-region, migrations, CDN, notification opt-outs)
   - **Integration Hooks** → name user's chained skills (design-system → ships generated landing-pages, etc.)
   - **Schedule section** → Q7's scheduled-deploy use-cases if relevant

2. **Output the full SKILL.md as a single Markdown code block.**

3. **End with this instruction:**
   > Save as `~/.claude/skills/deploy-shipper/SKILL.md`. Restart Claude Code.
   >
   > **Test on a low-stakes microsite first** — a coming-soon page, a 1-pager, an internal experiment. Run the full pipeline. If smoke-test passes, receipt lands in the right channel, and the post-deploy URL works — production-ready.
   >
   > **Don't use on production-critical paths for the first 2 weeks.** Burn through the edge-cases that come from *your* repo conventions in low-stakes deploys first. Then graduate to customer-facing production.

**Keep the skill's bones intact:** 8-phase ordered pipeline, HALT-on-any-failure discipline, never-skip-smoke-test rule, secret-scan hard-stop, never-force-push rule, anti-patterns library, demo-mode fallback, success-metrics framework. The agency keeps the *what* and *how*; the *providers, frameworks, safety checks, receipts, voice* become theirs.

**Begin now with Q1.**
