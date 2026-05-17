---
name: apify-scraper
description: Use this skill to pull public data from platforms Claude normally can't reach — LinkedIn (posts/profiles/company-pages/ads-library), Instagram (posts/reels/stories/profiles), TikTok, X/Twitter, YouTube (videos/channels/comments), Reddit, Google search results, Meta ads library, generic competitor websites. Routes through APIFY actors (1000+ available). Four primary use-cases: (1) trend research, (2) social listening, (3) performance monitoring of own content, (4) competitive intel. Returns structured data + extracted pattern + actionable next-move. Triggers on phrases like "scrape X", "pull LinkedIn posts about Y", "get top TikTok videos for Z", "monitor competitor W", "track our LinkedIn performance", "social listening on V", "what's trending in U niche", "competitor analysis on T", "trend research für S".
---

# APIFY Scraper (Jeff's Intel Layer, codified)

> Public data from platforms Claude can't reach. Patterns surfaced. Next-move named.

## The Origin (why this exists)

Jeff (DXR's Intelligence lead) had a recurring frustration: the most important data for content + sales + competitive intel lives on platforms Claude literally cannot see. LinkedIn API is throttled, Instagram is auth-walled, TikTok blocks scraping, X gutted its API, Reddit changed its terms, Google search results aren't structured.

The workarounds were soul-crushing:
- **Trend research** = manually scrolling LinkedIn for 90 minutes, screenshotting top posts, transcribing engagement, looking for patterns. Repeated weekly.
- **Performance monitoring** of own posts = screenshots + Excel + dragging cells. Repeated for every campaign.
- **Social listening** for brand mentions = setting up Google Alerts that mostly miss, then manually checking LinkedIn/X for DXR mentions. Mostly missed.
- **Competitive intel** = picking 5 competitor accounts and watching them by hand. Mostly skipped.

The friction made it all happen rarely. Which meant DXR operated semi-blind on the platforms where its customers actually lived.

APIFY changed this. 1000+ actors (scrapers), every major platform covered, public-data-compliant, structured JSON output. This skill routes the user's request to the right actor, runs it, parses output, **and adds the analytical layer** that raw scraping doesn't give you: pattern extraction, outlier surfacing, recommended next move.

**Live intel layer on a world that's otherwise black-box.**

## The Job (what this replaces)

**Before:**
- Manual scrolling for trend research (60-90 min × weekly)
- Screenshots + Excel for performance tracking
- Missed brand mentions (no systematic listening)
- Competitor intel skipped because friction too high
- Decisions made on vibes, not data — *"I think AI-agency content does well on LinkedIn"* (true, but how well? what hooks? what cadence?)

**After:**
- One prompt → top 20 posts in your niche with extracted hook patterns (3 min)
- Scheduled performance pulls → automatic table of your own content's recent metrics
- Brand-mention listening → weekly digest of who mentioned you and where
- 5 competitor accounts watched continuously → weekly delta
- Decisions made on visible data, with pattern → next-move surfaced

**Math:**
- 90 min/week manual research × 50 weeks = **75 hours/year** of operator-time recovered, redirected to creative work
- Plus: decisions made on real data → better content performance compounding over months
- Plus: brand-mention catching → +1 to +3 partnership/lead opportunities/year that would have been missed

## When to fire this skill

Trigger when the user asks for any of these four jobs:

### 1. Trend Research
*"Top 20 LinkedIn posts about AI agencies, last 7 days. Hook patterns?"*
*"Top performing TikToks in #agencylife, this month?"*
*"Most-engaged X threads about Claude Skills?"*
*"What's working on Instagram for B2B service businesses?"*

### 2. Social Listening
*"Who mentioned DXR on LinkedIn in the last 30 days?"*
*"All comments under our competitor's launch post?"*
*"Sentiment on AI consulting on X in the last week?"*
*"Mentions of '<our brand>' anywhere — last 14 days."*

### 3. Performance Monitoring (own content)
*"How did our last 5 LinkedIn posts perform?"*
*"Pull TikTok metrics for our last 10 videos."*
*"Engagement curve on our new ad creative on Meta?"*
*"Compare our YouTube channel's last 30 days to the previous 30."*

### 4. Competitive Intel
*"Monitor [competitor account] on LinkedIn — what did they post + how it performed last 14 days?"*
*"Pull all currently-running ads from [competitor brand] on Meta Ad Library."*
*"What hooks is [competitor] using in YouTube thumbnails?"*

Do **not** fire for:
- Private/auth-gated content (DMs, private groups, paid-only feeds)
- Spam / automation against platforms (use is read-only intelligence)
- Personally-identifying scrapes (email addresses, phone numbers from profiles)

## Inputs (data sources)

| Input | Purpose | Provided by |
|---|---|---|
| **User's job-to-be-done** | Drives actor selection | User states explicitly or skill infers from request |
| **Target platform** | Routes to right actor | User states; skill infers if ambiguous |
| **Search query / target accounts / URLs** | Actor input | User provides |
| **Time-range** | Filters dataset | User states (default: last 30 days) |
| **Filters** (engagement floor, language, country) | Refines output | User states or skill suggests sensible defaults |
| **Output preference** (top-N, format) | Shapes return | User states or skill defaults |
| **APIFY token** | Auth for actor runs | Env var `APIFY_TOKEN` |

## Actor Map (which platform → which actor)

| Platform | Use-case | Primary actor | Alternative |
|---|---|---|---|
| LinkedIn (posts/feed) | Trend research, listening | `apify/linkedin-post-scraper` | `apimaestro/linkedin-scraper` |
| LinkedIn (profiles) | Lead enrichment | `apify/linkedin-profile-scraper` | — |
| LinkedIn (companies) | Company intel | `apify/linkedin-company-scraper` | — |
| LinkedIn (ads library) | Competitive ad intel | `apify/linkedin-ads-library-scraper` | — |
| Instagram (posts/reels) | Trend research, listening | `apify/instagram-scraper` | `epctex/instagram-scraper` |
| Instagram (profile) | Account analytics | `apify/instagram-profile-scraper` | — |
| TikTok | Trend research | `clockworks/tiktok-scraper` | `apify/tiktok-scraper` |
| X / Twitter | Threads, listening | `apidojo/twitter-scraper-lite` | `web.harvester/twitter-scraper` |
| YouTube (videos/channels) | Trend, perf, listening | `apify/youtube-scraper` | `streamers/youtube-scraper` |
| YouTube (comments) | Sentiment, listening | `apify/youtube-comments-scraper` | — |
| Reddit | Trend, listening | `trudax/reddit-scraper-lite` | `apify/reddit-scraper` |
| Meta Ads Library | Competitive ad intel | `apify/facebook-ads-library-scraper` | — |
| Google Search | SERP intel | `apify/google-search-scraper` | — |
| Generic web | Custom scraping | `apify/web-scraper` | `apify/puppeteer-scraper` |

If two actors valid for one request, pick the most-used (highest popularity on APIFY store) unless quality differs significantly — then ask user once.

## The Process (ordered phases)

### Phase 1 — Classify the job (5 sec)

Determine which of the 4 use-cases applies. If ambiguous, ask exactly one clarifying question.

### Phase 2 — Pick the actor + build input

Route to the right actor from the map. Build the actor input JSON:
- Search query (with quoting if multi-word phrase)
- Target URLs/handles (for profile/account scrapes)
- Filters: time-range, language, country, engagement-floor
- Result limit: default 50 raw, then top-N surfaced

### Phase 3 — Run the actor (30 sec - 5 min depending on actor)

Call APIFY API: `POST https://api.apify.com/v2/acts/<actor-id>/runs?token=<APIFY_TOKEN>` with input JSON. Poll status until complete. Stream partial output if actor supports it.

If actor fails / rate-limits / returns empty:
- Surface the error verbatim
- Do not retry silently
- Suggest alternative actor or query refinement

### Phase 4 — Parse + aggregate (5-10 sec)

Parse dataset output. Apply:
- Top-N filter (default 10-20)
- De-duplicate (same post showing up via multiple terms)
- Strip PII (no emails, phone numbers, even if scraped)
- Sort by engagement metric appropriate to platform (likes+comments+shares for LinkedIn, plays for TikTok, etc.)

### Phase 5 — Extract pattern (the analytical layer)

This is the differentiator vs. raw scraping. For trend research:
- Cluster hooks into pattern-types (question-hook, contrarian-hook, story-hook, list-hook, data-hook, etc.)
- Identify engagement outliers (3× median) and surface why
- Note format patterns (carousel vs. text vs. video, ideal length)
- Spot topical patterns (what themes recur)

For social listening:
- Score sentiment per excerpt (positive / neutral / negative / mixed)
- Bucket by topic
- Flag any sentiment-spike or topic-spike vs. baseline

For performance monitoring:
- Compare to user's own baseline (last 30/90 days)
- Identify outliers (over- and under-performers)
- Surface what changed (hook, format, time-of-day, topic)

For competitive intel:
- Compare competitor's last-period vs. prior-period
- Flag any new content-format or topic-pivot

### Phase 6 — Recommend next move (the action layer)

End every output with a concrete next-move:
- *"Hook pattern: 'list of N counterintuitive Xs' shows 4× median engagement → brief Gary on 3 variants this week."*
- *"Mentions spike on May 14 — your YT video drove it. Engage top 5 commenters directly."*
- *"Competitor pivoted from features-content to founder-narrative. Pattern to watch — re-pull in 14 days."*

## Output (the structured 3-block template)

```markdown
## 📊 Raw Data
[Top 10-20 rows. Tabular when possible (Markdown table). For long-form: structured list with metadata.]

[For trend research:]
| Rank | Author | Hook (first 80 chars) | Engagement | Date | URL |
|---|---|---|---|---|---|
| 1 | @author | "..." | 4,231 | May 14 | [link] |
| 2 | @author | "..." | 2,890 | May 11 | [link] |
| ... |

[For social listening:]
| Date | Source | Author | Excerpt | Sentiment | URL |
|---|---|---|---|---|---|
| May 14 | LinkedIn | @user | "..." | + | [link] |
| ... |

[For performance monitoring:]
| Date | Post | Hook | Likes | Comments | Shares | Engagement-rate | vs. baseline |
|---|---|---|---|---|---|---|---|
| ... |

[For competitive intel:]
| Date | Post/Asset | Type | Engagement | Note |
|---|---|---|---|---|

---

## 🎯 Pattern
[3-5 bullets — what stands out. Each bullet: the observation + the evidence.]

→ **[Pattern name]:** [description]. *Evidence: posts #1, #3, #7 all share this — combined engagement 12.4k vs. category median 2.1k.*
→ **[Pattern name]:** [description]. *Evidence: ...*
→ **[Outlier]:** [unusual finding]. *Why it might matter: ...*

---

## 🚀 Next Move
[1-2 lines. Concrete, action-oriented.]

→ [Action 1 — assign to a person if relevant: "brief Gary on 3 hook variants matching pattern X by Friday"]
→ [Action 2 — re-pull cadence if applicable: "monitor weekly for sentiment-spike; alert if positive mentions cross 50/week"]

---

*[Source: APIFY actor `<actor-name>` · query `<query>` · time-range `<range>` · pulled <timestamp>]*
```

## Quality Bar (what "good" looks like)

**Auto-accept if:**
- Raw Data block has at least top-N rows with all fields populated
- Pattern block has 3-5 specific observations, each backed by evidence (post # or row reference)
- Next Move is concrete and actionable (named person or specific re-pull cadence)
- Source footer shows actor + query + timestamp

**Auto-reject (regenerate) if:**
- Pattern observations are generic ("engagement is high on Tuesdays")
- Next Move is vague ("keep monitoring")
- Raw Data has missing fields silently filled
- More than 20 rows surfaced without aggregation (dumps not allowed)
- Any PII (emails, phone numbers) included

**Ask user if:**
- Actor returns 1000+ results (filter further? or just surface top-N?)
- Sentiment scoring needed but excerpts ambiguous
- Two actors valid for query, quality differs

## Anti-Patterns (NEVER do)

- **Never scrape private/auth-gated content.** Public surfaces only. If user requests private-channel scraping, refuse and explain.
- **Never dump raw 1000-row datasets in chat.** Aggregate first, surface top-N + pattern.
- **Never use this for spam/automation against platforms.** Read-only intelligence layer.
- **Never fabricate metrics if the actor returns empty.** Say *"No results for `<query>` on `<platform>`"*.
- **Never include personal contact info** (emails, phone numbers) in output even if scraped.
- **Never retry rate-limited actors silently.** Surface the error and the APIFY console URL.
- **Never confuse pattern with causation.** "Posts with hooks of type X have higher engagement" ≠ "you should write hook X". Frame as correlation, surface for testing.
- **Never run a high-cost actor without confirming with user** (some actors cost $10+ per run on volume).

## Edge Cases

| Case | Handle |
|---|---|
| Actor returns empty | Say: *"No results for `<query>` on `<platform>` in `<time-range>`."* Suggest broader query or different time-range. Don't pad. |
| Rate-limited / quota exceeded | Surface error verbatim. Suggest checking `https://console.apify.com/account/usage`. Don't retry silently. |
| Platform blocks mid-run | Return partial data, flag cutoff: `[Partial — actor stopped at row N of expected M]`. |
| Multiple valid actors for same request | Default to most-used. Ask once only if quality differs (DM scrape vs. public-post scrape). |
| Cost-spike risk (high-volume actor) | Surface estimated cost *before* run. Ask user to confirm if > $5 per run. |
| Sentiment ambiguous in excerpt | Mark `[ambiguous]` rather than guessing. Better honest than wrong. |
| User wants longitudinal data (compare May to April) | Run two separate pulls, render side-by-side in output. |
| Platform's terms-of-service grey-zone | Default to public-only + read-only + no PII. If user pushes beyond, refuse with explanation. |
| Custom-actor needed (no public actor for this) | Suggest `apify/web-scraper` with a sketched pageFunction. User reviews + adjusts. |
| Output language ≠ user's working language | Translate pattern + next-move into user's language. Keep raw quotes in original. |

## Voice

- **Research-analyst briefing tone:** facts first, opinion last, action surfaced.
- **Direct.** No filler ("I found these interesting posts...").
- **EN/DE-mix natural** if user works in mixed env.
- **Concise.** Top-N rows, 3-5 pattern bullets, 1-2 next-move lines. Skip everything else.

## Integration Hooks (chain with other skills)

- **Upstream:** Trigger from `call-context-pack` for LinkedIn signal pull on prospects
- **Sibling:** `design-system` renders trend-research output as carousels for republishing learnings
- **Downstream:** Output feeds `copywriting`-style skills (hook variants) → `design-system` (visuals) → `deploy-shipper` (ships variants)
- **Schedule-pair:** Trend-research can be cron'd weekly (Monday mornings); listening can be cron'd daily

## Demo Mode

If `APIFY_TOKEN` not configured, use `demo-fixtures.md` for sample data. Demo state flagged: `[Demo mode — using fixture dataset]`.

## When to schedule

**Strong candidate** for partial scheduling once skill is stable:

| Job | Cadence | Notes |
|---|---|---|
| Trend research (your niche) | Weekly (Mon 09:00) | Briefs content team for the week |
| Brand-mention listening | Daily (09:00) | Catches partnership opportunities fast |
| Own-content performance pull | Weekly (Mon 10:00) | Feeds into weekly content review |
| Competitor monitoring | Weekly (Wed 09:00) | Catches strategic pivots |

**Stability criterion:** 10+ clean manual runs across the cadence type before scheduling.

## Success Metrics

- **Pattern-Accuracy:** when a pattern is surfaced, does the team actually test it? Target: 60%+ adoption.
- **Test-Win Rate from patterns:** of tested patterns, % that outperform baseline. Target: 30%+ (industry baseline is far lower).
- **Listening-Catch Rate:** brand mentions caught / total brand mentions in period. Target: 90%+.
- **Time-to-Intel:** from question asked → intel delivered. Target: < 5 min.

---

**Customize for your agency.** Default ships with APIFY routing, 8+ platforms, 4 use-cases. To adapt to your stack (different scraping provider — Bright Data / Phantombuster / ScrapingBee / custom), your platforms (only 2-3 matter?), your output format (Notion DB / Airtable / CSV), and your specific intel use-cases: open `CUSTOMIZE.md`. The conversation starter asks 7 targeted questions. 3 minutes.
