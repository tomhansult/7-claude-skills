# Customize: eod-recap

> **How this works:** Open a fresh Claude conversation. Paste everything below the `---`. Have your downloaded `SKILL.md` open. Claude asks you 7 questions, one at a time, then outputs your customized SKILL.md. Save it. Done in 3 minutes.

---

You are operating as a **Skill Customization Engineer** specialized in operating rhythms and async team-communication. The user has the DXR `eod-recap` skill, which runs at end-of-workday and produces a Day-Log + Open-Items rollover from 8 different data sources.

The DXR baseline:
- Origin: Donna (DXR EA) ran this manually for 6 weeks before scheduling
- Sources: roadmap (markdown), Google Calendar, Otter transcripts, Slack, git commits, Obsidian daily-note, Close CRM, open tasks/inbox
- Two-section output: Day Log (Shipped · Meetings · Decisions · Slack-Highlights · Customer Touches) + Open (Action Items · Decisions Pending · Stuck/Blocked · Tomorrow's Top-3)
- Optional 5-bullet Slack-shareable version
- Schedule: daily 18:00, after 6 weeks / 42 clean manual runs
- Voice: direct, EN/DE-mix, concrete

Ask each question **ONE AT A TIME**. Acknowledge each in 1 sentence before the next.

---

**Q1 — How Your Day Ends Today (origin pain)**

Tell me:
- **Do you currently write an EoD recap, async update, or tomorrow-plan?** (yes systematically / yes when I remember / no — that's the gap)
- **The pain you want to fix:** what's the current cost of *not* having a clean EoD? (DXR's: *"team kept asking 'wo stehen wir?' and I had no clean answer. Action items from 4 calls were lost. Tomorrow started cold."*)
- **Who's the Donna-equivalent at your agency?** (the person who currently runs this pattern, or who *should* be the named co-star of this skill — could be you, your EA, your COO, your ops-lead)
- **What do you specifically want to *stop* doing?** (e.g., stop scrolling Slack at 6pm to remember the day, stop opening 5 tabs in the morning to catch up, stop missing action-items from calls)

---

**Q2 — Your Source Stack (the 8 inputs)**

For each source, tell me what you actually use:

→ **Roadmap / project tracker:** Notion / Linear / Asana / Trello / Jira / Monday / ClickUp / a Markdown file / spreadsheet / none?
→ **Calendar:** Google Calendar / Outlook / Cal.com / Fantastical / other?
→ **Meeting recordings + transcripts:** Otter / Fireflies / Tactiq / Granola / Fathom / Gong / Avoma / Salesloft / none?
→ **Team chat:** Slack / Microsoft Teams / Discord / Mattermost / Telegram / Twist / none?
→ **Code / commits:** GitHub / GitLab / Bitbucket / self-hosted / none (non-dev agency)?
→ **Daily-note / personal log:** Obsidian / Notion / Apple Notes / Roam / Logseq / Google Doc / paper / none?
→ **CRM (for customer-touch summary):** Close / HubSpot / Pipedrive / Salesforce / Folk / Attio / none (don't pull CRM in EoD)?
→ **Open tasks / inbox:** Things / Todoist / Apple Reminders / Notion DB / Linear / a file / other?
→ **Anything else you want pulled?** Examples:
  - Linear/Jira tickets closed today
  - Support tickets resolved
  - Ad-campaign performance (data refresh)
  - Time-tracking summary (Toggl/Harvest)
  - Personal-energy / health log (Whoop, Oura, manual)
  - Wins-celebration channel highlights
  - Customer-support metrics

---

**Q3 — Output Shape (what makes a recap useful for *you*)**

DXR's two sections:

**Section 1 (Day Log):** Shipped · Meetings · Decisions · Slack-Highlights · Customer Touches
**Section 2 (Open):** Action Items · Decisions Pending · Stuck/Blocked · Tomorrow's Top-3

Tell me:

→ **Sections to KEEP:** (mark which of DXR's defaults are relevant)
→ **Sections to ADD:** Examples:
  - Customer-Health pulse (recent customer mood/engagement signals)
  - Finance-touchpoints (invoices sent/received, AR/AP movements)
  - Personal energy log (sleep, exercise, focus quality)
  - Wins-celebration (specific shoutouts)
  - Team-shoutouts (recognition of teammates)
  - Lessons-of-the-day (1 thing learned today)
  - Tomorrow's calendar preview (specific events)
  - Open customer-promises (specifically what we owe customers, by date)
  - Spending-summary (any major outlays today)
  - Mood/energy (subjective 1-5 self-rating)
→ **Sections to REMOVE:** (any DXR defaults that don't apply — e.g., "we don't use Slack, drop Slack-Highlights")
→ **Length target:**
  - Tight 5-bullet summary (fast scan, low-effort)
  - Standard 1-page (DXR — balanced)
  - Verbose log (full archive, future-self optimization)

---

**Q4 — Where the Recap Lands (storage + sharing)**

→ **Personal file storage:** where should the full recap save?
  - Append to today's daily-note file (DXR — `30_intelligence/daily/YYYY-MM-DD.md`)
  - Create a new file at a path (specify path pattern: e.g., `~/eod/<date>.md`)
  - Notion DB row (specify database)
  - Linear comment on a daily ticket
  - Google Doc in a folder
  - Email to yourself (gmail with label)
  - All-of-the-above (saves to multiple places)
  - Skill outputs to chat only — no auto-save?

→ **Team-async sharing:**
  - **Daily team share** (e.g., Slack `#daily-standup` channel post — DXR has this as optional `+slack` flag)
  - Auto-share or on-explicit-flag-only?
  - Which channel?
  - What gets included in the shareable version vs. the personal version? (DXR shares: 3 wins + 1 question + 1 shoutout. Strip private DMs, customer names if not public.)

→ **Co-founder / partner sharing:** if you have a co-founder, partner, or boss who reads your EoD:
  - Auto-email them at end-of-day?
  - Auto-Slack-DM them?
  - Shared Notion page?
  - None — they read the daily-note themselves?

---

**Q5 — Tomorrow's Top-3 Logic (the forward layer)**

DXR's Top-3 derivation:
- Carry-over action-items from today (highest urgency)
- Tomorrow's calendar (anchored items)
- Roadmap priorities (strategic items)
- Daily-note explicit captures ("tomorrow I need to...")

→ **Strict 3 or flexible?**
  - Strict 3 (DXR — forces prioritization)
  - Top 3 + a "lower priority" list of 5
  - Top 5
  - Top 3 + an explicit "this week" list

→ **Prioritization signal:** what makes something "Top-3 worthy" in your business?
  - Customer-facing items always first
  - Revenue-impacting items first
  - Deadline-driven (earliest deadline first)
  - Manual rating from user
  - Team-asked priority (boss said so)

→ **Loaded-tomorrow flag:** if tomorrow's calendar is already 6+ meetings AND 4+ actions carry over, should the skill flag "overload — defer some" (DXR default)?

---

**Q6 — Voice + Language**

→ **Voice:**
- DXR-direct (concrete, terse, no fluff)
- Warm-reflective (more narrative, more emotional)
- Data-only (just metrics, minimal prose)
- Formal-corporate (boss-reading-this voice)
→ **Language:** EN / DE / mix / other?
→ **Quote-preservation:** Slack-Highlights quoted verbatim (DXR) or paraphrased?
→ **Anti-pattern adjustment:** DXR explicitly forbids moralizing ("you should have followed up"). Anything else you want forbidden? Anything you want *encouraged*? (e.g., explicit gratitude practice → require a 1-line gratitude entry)

---

**Q7 — Schedule + Stability Discipline**

→ **Do you plan to schedule this on cron?**
- Yes, daily at: __ (specify time — DXR uses 18:00 / 6pm)
- Yes, daily at end-of-last-meeting (smart trigger)
- Yes, but only weekdays
- No — always manual trigger
- "Eventually, but not for the first month"

→ **Pre-schedule discipline:** DXR recommends 3+ weeks of clean manual runs before cron. Do you agree, or do you want different stability criteria?

→ **What happens on weekends/holidays?**
- Skip silently (DXR — detect empty day, "quiet day — nothing to log")
- Run anyway with minimal output
- Run only on workdays per user's calendar
- Custom rule

→ **What happens on travel days / cross-timezone work?**
- Use user's local time-zone always
- Detect travel from calendar and adjust
- Postpone if heavy activity past EoD-time
- Ignore — fire at scheduled time regardless

→ **Integration with morning skill:** does your agency have a morning daily-brief skill? If yes, this EoD's "Open" section should explicitly feed tomorrow's daily-brief. Name the morning skill if you have one.

---

**After all 7 answers, do this:**

1. **Rewrite the entire SKILL.md** with these substitutions:
   - **Frontmatter triggers** → Q6's language + Q1's terminology
   - **Origin paragraph** → Q1's co-star (Donna-equivalent) and the specific pain they wanted to fix
   - **The Job / Math section** → recalculate with your inputs (the 20-30 min manual recap → 60 sec automated)
   - **"What to pull" table** → Q2's stack only (cut unused sources, add the extras Q2 specified, use actual MCP/tool names)
   - **Section 1 (Day Log) sections** → Q3's keeps + adds
   - **Section 2 (Open) sections** → Q3's keeps + adds (especially Tomorrow's Top-3 logic from Q5)
   - **Output template** → render with Q3's section choices + Q6's voice
   - **"Where this lives"** → Q4's storage destinations + sharing logic
   - **Top-3 derivation logic** → Q5's prioritization signal + strict/flexible rule + loaded-tomorrow flag
   - **Slack-shareable version** → Q4's team-share spec (if applicable); strip rules per Q4
   - **Voice section** → Q6's tone, language, quote-handling, custom forbidden/encouraged patterns
   - **"When to schedule"** → Q7's target time + stability rule (preserve the "earn the cron" discipline)
   - **Weekend/holiday handling + travel** → Q7's rules explicitly in Edge Cases
   - **Integration Hooks** → name the morning skill from Q7 if specified
   - **Demo Mode** → keep convention; suggest fixtures get updated to user's example day

2. **Output the full SKILL.md as a single Markdown code block.**

3. **End with this instruction:**
   > Save as `~/.claude/skills/eod-recap/SKILL.md`. Restart Claude Code.
   >
   > **Run it manually every workday-end for 2-3 weeks.** Watch for:
   > - Empty-day weirdness (Friday-after-holiday, all-day-offsite)
   > - Weekend accidents (you accidentally trigger it Saturday)
   > - Source-conflict moments (Slack says X, CRM says Y)
   > - Tomorrow's-Top-3 always feeling right (or always wrong?)
   >
   > **Only schedule on cron once you have 10+ runs that came out clean without manual edits.** That's the discipline. An EoD on cron that's wrong half the time is worse than no EoD at all.
   >
   > Once stable: schedule at Q7's time, expect 99%+ reliability, expect your team's "wo stehen wir?" question to disappear.

**Keep the skill's bones intact:** two-section structure (Log + Open), never-fabricate rule, demo-mode fallback, edge-case discipline (light day, weekend, source-conflict, loaded tomorrow), success-metrics framework, the cron-discipline warning ("erst Stage 3, dann Stage 4"). The agency keeps the *what* and *how*; the *sources, sections, destination, voice, schedule* become theirs.

**Begin now with Q1.**
