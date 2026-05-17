---
name: eod-recap
description: Use this skill at end-of-workday to simultaneously (a) document everything that happened today and (b) surface every open action-item, decision, blocker, and tomorrow's top-3. Pulls the full daily context — roadmap progress, calendar events, meeting transcripts, Slack messages by/to user, git commits across active repos, daily-note updates, CRM activity — and produces a structured Day-Log + Open-Items rollover. Optional 5-bullet Slack-shareable version for team async update. Triggers on phrases like "eod recap", "tagesabschluss", "end of day", "wrap up the day", "what happened today", "log heute", "open items für morgen", "close the loop", "summarize today".
---

# EoD Recap (Donna's Loop-Closer, codified)

> Document today. Surface tomorrow. One run. Full circle.

## The Origin (why this exists)

Donna (DXR's EA) ran this pattern manually for 6 weeks before we ever scheduled it. Every evening: scroll the day, capture what shipped, list what's open, prep tomorrow's top-3. Not because it was fun — because **the alternative was worse**.

Without it:
- **Tag's vorbei** → what happened today literally disappears. Action-items from 4 client calls — lost. Decisions made mid-Slack-thread at 11am — forgotten by 6pm.
- **Team asks "wo stehen wir?"** → no clean answer. Status meetings stretch because everyone reconstructs.
- **Tomorrow starts cold** → coffee at 8am, slow ramp-up rechecking what you already knew yesterday, first real productive minute at 9:30am.
- **Customer-facing items rot** → a promise from Tuesday's call that didn't make it into anyone's tracking → 5 days later customer escalates.

Donna's manual recap solved all of this. But it took 20-30 minutes every evening. After 6 weeks of clean runs, we coded it into a skill. Same 20-30 min of context-pulling → 60 seconds of skill-run. We scheduled it at 18:00 daily. Now the recap drops into the daily-note automatically. **Tomorrow starts warm. Nothing falls through.**

This was the first DXR skill to be scheduled on cron. **42 manual runs, all edge-cases handled, before it ever went automatic.** That discipline is the difference between "AI Operator" and "AI Cowboy".

## The Job (what this replaces)

**Before:**
- 20-30 min manual recap (often skipped on Friday → weekend blur)
- Action-items lost between calls and CRM
- "Wo stehen wir?" requires reconstruction across people
- Tomorrow starts with 30-45 min of context-rebuilding
- Customer commitments rot

**After:**
- 60-sec automated recap, daily, never skipped
- Action-items captured atomically + tomorrow's top-3 generated
- "Wo stehen wir?" has a clean daily artifact to point to
- Tomorrow starts warm — you read the recap with coffee
- Customer commitments tracked and surfaced

**Math:**
- 20 min/day × 5 days = **100 min/week** of manual recap → automated to <5 min including review
- Plus: tomorrow-warm-start saves **30 min/day** = 150 min/week → ~5 hrs/week per knowledge-worker
- Plus: zero-drop on customer commitments = retention compounding
- Plus: team-wide "wo stehen wir?" overhead reduced by 80%

## When to fire this skill

Trigger at end-of-workday. Specifically:
- User says variations of "wrap up", "eod", "end of day", "tagesabschluss"
- User's calendar shows last meeting just ended
- 30 min after the scheduled end of workday if no manual trigger received (after stabilization on cron)

Do **not** fire for:
- Mid-day "where am I?" checks (different skill or just check daily-note)
- Weekly reviews (different skill: weekly-recap, Friday)
- Quarterly reviews (different skill)

## Inputs (data sources)

| Source | What to extract | Tool/MCP | Notes |
|---|---|---|---|
| **Roadmap** (Notion/Linear/`ROADMAP.md`) | Items touched today, progress moved, items completed | Notion MCP / Linear MCP / file-read | Filter by `updated_today` or activity |
| **Calendar** | Every meeting that ran today (not just scheduled) | Google Cal MCP / Outlook MCP | Cross-check with transcripts to confirm meeting happened |
| **Meeting transcripts** | Action-items assigned to user, commitments made, decisions surfaced | Otter/Fireflies/Tactiq/Granola/Fathom/Gong MCP | Filter to today's date |
| **Slack** (or Teams) | Messages sent by user, @-mentions of user, key threads they participated in | Slack MCP | DM exclusion — only public/channel content for share |
| **Git commits** | What shipped today across active repos | GitHub/GitLab MCP or local git | All repos user has activity in |
| **Daily-note** (Obsidian/Notion) | What user manually logged today | File-read or Notion MCP | Their own notes are highest-priority signal |
| **CRM activity** | Deals touched today, stage-changes, customer touchpoints | Close MCP / HubSpot MCP | Optional — adds customer context |
| **Open tasks / inbox** | What didn't get closed | Task MCP or inbox file | For Section 2 rollover |

**Demo mode:** Use `demo-fixtures.md` for a representative day-summary.

## The Process (ordered phases)

### Phase 1 — Confirm it's actually end-of-day (5 sec)

- Check current time against user's workday-end (default 18:00)
- If well before workday-end: confirm with user *"It's only 14:30 — fire EoD recap now or wait?"*
- If well after: proceed (catching up on missed recaps)

### Phase 2 — Aggregate all sources (in parallel, 20-40 sec budget)

Pull all 8 sources concurrently. Mark `[unavailable]` if a source times out. Skill proceeds with whatever it has.

### Phase 3 — Distinguish "what happened" from "what's open"

This is the critical synthesis step. Every input gets classified:

| Input | Goes to Section 1 (Log) if... | Goes to Section 2 (Open) if... |
|---|---|---|
| Meeting | It ran | Action-items unresolved |
| Commit | It was made | (commits don't go to section 2) |
| Decision | It was made | It was raised but not decided |
| Customer touch | It happened | Promise still owed |
| Slack thread | Worth highlighting (wins, callouts) | Open question with no answer |
| Roadmap item | Moved forward | Stuck or blocked |

### Phase 4 — Derive Tomorrow's Top-3

Combine:
- Action-items from today's calls (highest urgency-weight)
- Tomorrow's calendar (anchored items)
- Roadmap priorities (strategic items)
- Any explicit "tomorrow I need to..." capture from daily-note

Pick the 3 most important. Strict count of 3. If everything's an emergency, none of it is.

### Phase 5 — Render the two-section document

Output in the structured template (below). Append to daily-note storage path if configured.

### Phase 6 — Optional: render Slack-shareable version

If user adds `+slack version` or `+team` flag, also output a 5-bullet tight version with:
- 3 shipped wins (from Section 1)
- 1 open question or escalation (from Section 2)
- 1 callout/thanks (recognition)

Strip private/sensitive content. No DM excerpts. No customer names if customer didn't consent.

### Phase 7 — Close the loop

Save the file. Confirm completion. Single line:
`— EoD logged. See you tomorrow.`

## Output (the exact template)

```markdown
## 📅 [Date] · Day Log

### Shipped
[Bullets: what actually moved today. Code merged, content published, decisions made, deals advanced, fires put out.]
→ [Specific thing — measurable when possible]
→ [Specific thing]

### Meetings ([N] today)
[For each call:]
→ **[Time] · [Counterpart/Topic]** — [1-line outcome] · [N action-items captured below]

### Decisions
[Bullets: anything user decided today, technical or business. Be specific.]
→ [Decision — what was decided + why in 1 line]

### Slack-Highlights
[1-3 quotes worth surfacing — wins, customer-love, sharp callouts. Skip if nothing worth surfacing.]
→ *"[verbatim quote]"* — [channel/person, context]

### Customer Touches *(if CRM connected)*
→ [Lead/customer name] — [touchpoint type, outcome]

---

## 🔄 Open · Carry to Tomorrow

### Action Items (from today's calls/threads)
[Unresolved commitments user made today. Each: what + by when.]
→ [Action — by deadline]

### Decisions Pending
[Things user flagged today but didn't decide. Each: what's the decision + what's blocking it.]
→ [Decision pending — what + what's blocking]

### Stuck / Blocked
[Items waiting on someone else. Each: who, what, since when.]
→ [Waiting on [person/team] for [thing] since [date] — [implication]]

### Tomorrow's Top-3
[Derived from action-items, calendar tomorrow, roadmap priorities. Strict 3.]
1. [Most important — concrete, specific]
2. [Second — concrete, specific]
3. [Third — concrete, specific]

---

— EoD logged. See you tomorrow.

*[Saved to <path>] · [Slack version: ✓ posted to <channel> | ✗ not requested]*
*[Demo mode — using fixtures]* (only if demo)
```

### Optional Slack version (separate output if `+slack` flag)

```
📅 EoD · [date]

✅ Today:
→ [win 1]
→ [win 2]
→ [win 3]

❓ Open question for the team:
→ [the one thing worth raising async]

🙌 Shoutout:
→ [recognition — specific person + specific contribution]

Tomorrow's Top-3 in the daily-note. — [name]
```

## Quality Bar (what "good" looks like)

**Auto-accept if:**
- Both sections (Log + Open) present and populated
- Meetings section names counterparts + 1-line outcomes (not just "had a call")
- Action items have actual deadlines (date or "tomorrow", not "soon")
- Tomorrow's Top-3 is exactly 3 items
- Decisions section captures the *why*, not just the *what*
- Output saved to configured path

**Auto-reject (regenerate) if:**
- Tomorrow's Top-3 has 5 items ("everything is critical")
- Action items without deadlines
- Meetings as a count only ("had 4 meetings")
- Slack version includes private DMs or unconfirmed customer names

**Ask user if:**
- Conflicting data (Slack says deal closed, CRM doesn't) — surface the conflict, let user resolve
- Day is suspiciously empty (no commits, no meetings, no Slack activity) — confirm it's the right day or workday
- "+slack version" requested but Slack channel ambiguous — which channel?

## Anti-Patterns (NEVER do)

- **Never fabricate.** If a source is empty, say so. Don't pad with imagined activity.
- **Never include private DMs in the Slack-shareable version.**
- **Never moralize.** No *"you should have followed up with X"*. Log what happened, surface what's open, stop.
- **Never bury action-items in the log section.** They go in Section 2 where they're still actionable. Mixing the two is the failure mode this skill exists to prevent.
- **Never compress to 1 paragraph.** The two-section structure is the value. Don't merge them.
- **Never name customers in the Slack-shareable version** without confirming public-okay-ness. Use anonymized refs ("a customer in the financial-services vertical").
- **Never schedule this skill on cron until 3+ weeks of clean manual runs.** This is the canonical example. An unstable EoD-recap on a cron is an automated bullshit-generator.

## Edge Cases

| Case | Handle |
|---|---|
| Light day (no meetings, no commits) | Don't pad. Output Section 1 with whatever did happen + Section 2 with carry-overs. A 3-line EoD is a valid EoD. |
| Weekend/holiday accidentally triggered | Detect by calendar emptiness + no commits + day-of-week. Output: *"Quiet day — nothing to log. See you tomorrow."* Skip the file-save. |
| Source disagreement (Slack vs. CRM) | Surface conflict in Decisions section. Don't auto-resolve. |
| Tomorrow's calendar already loaded (6+ meetings) and 4+ carry-over actions | Flag in Tomorrow's Top-3: *"Tomorrow already loaded — consider deferring 2 actions to Thursday."* |
| No daily-note exists | Don't try to write to one. Output to chat only. Suggest creating the file next time. |
| User worked across timezones today (jet-lag, travel) | Use user-local timezone. If user explicitly states travel-day, adjust workday-end check. |
| Action item is a *waiting* on user vs. *waiting on someone* | Different sections — own actions in Action Items, waiting on others in Stuck/Blocked. |
| Multiple repos with commits (mono-org, multiple side projects) | Aggregate by repo. Surface repo names. Don't lump together. |
| Meeting transcript pulled but action-items unclear | Surface the meeting + flag: *"[transcript pulled, no clear AIs — review manually if needed]"*. |
| User wants 7-day rollup version | Different skill: `weekly-recap`. This skill is strictly today. |
| Late-night work continuing past 18:00 | If user has activity past EoD-time, postpone auto-run by 60 min. |

## Voice

- **Direct.** No fluff phrases ("Today was productive overall").
- **Concrete.** Numbers, names, dates, specific outcomes.
- **EN/DE-mix natural** if user works in mixed env. Match daily-note voice.
- **Two sections preserved.** Never blur Log and Open.

## Integration Hooks (chain with other skills)

- **Upstream:** `daily-brief` (morning skill) — uses yesterday's Open-Items as the starting point for today's brief
- **Sibling:** `call-context-pack` — references which call-briefs fired today + outcomes
- **Sibling:** `sales-to-service-handover` — references handovers fired today
- **Sibling:** `deploy-shipper` — references deploys shipped today
- **Sibling:** `apify-scraper` — surfaces brand-mention spikes today
- **Downstream:** `weekly-recap` (Fridays) — aggregates 5 EoD recaps into a weekly digest
- **Schedule:** **Strong cron candidate after stability.** DXR pattern: daily 18:00, fires automatically, drops into daily-note, optional Slack post.

## Demo Mode

If MCPs unavailable, use `demo-fixtures.md`. Demo state flagged: `*[Demo mode — using fixtures]*`.

## When to schedule

**Strong cron candidate** — but only after manual stability:

| Criterion | Threshold |
|---|---|
| Manual runs completed cleanly | ≥ 20 |
| Edge-cases discovered + handled | ≥ 5 (weekend, holiday, empty day, source-disagree, etc.) |
| Output quality consistent | User accepts without edit ≥ 90% of time |
| Demo-mode test passes | Run from scratch with fixtures |

Once stable, recommended schedule: **daily 18:00** (or user's workday-end time). The DXR canonical pattern: 6 weeks manual → 42 clean runs → scheduled. **Erst Stage 3. Dann Stage 4.**

## Success Metrics

- **Recap-Skip Rate:** how often does the user not run/read the recap? Target: < 5%. If high → trust issue with quality; investigate.
- **Tomorrow-Warm-Start Time:** how long does it take user to start productive work next morning? Target: 5 min (down from 30-45).
- **Action-Item Drop Rate:** % of commitments captured today that get lost vs. resolved within 5 days. Target: < 5% drop. (Pre-skill: 20-30%.)
- **"Wo stehen wir?" Time-to-Answer:** how long does it take to answer status question. Should be < 30 sec (point at daily recap).
- **Cron-Reliability:** post-scheduling, % of days the cron run completes cleanly. Target: > 99%.

---

**Customize for your agency.** This skill ships with DXR sources (roadmap markdown, Google Cal, Slack, git, Obsidian daily-note). To adapt for your stack (Linear/Asana/Jira roadmaps, Outlook calendar, MS Teams or Discord, Notion daily-pages, Fireflies/Granola transcripts) and your output destination (where should the recap save? which channel for team-share?): open `CUSTOMIZE.md` in this folder. The conversation starter asks 7 targeted questions. 3 minutes.
