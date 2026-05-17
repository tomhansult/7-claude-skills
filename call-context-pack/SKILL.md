---
name: call-context-pack
description: Use this skill before any sales call, client call, partner call, investor call, or candidate interview. Pulls lead history, CRM activity, recent email threads, prior call notes, calendar context, and any captured personality signals into a tactical 1-page brief that's readable in 60 seconds. Triggers on phrases like "call prep für X", "prepare me for the call with X", "bereite mich auf den call mit X vor", "context für X", "1-pager für mein 14 Uhr meeting", "wer ist X nochmal", "give me everything on X before this call", "call context für X".
---

# Call Context Pack (Robert's Pre-Read, codified)

> Premium-Prep for every call. A-tier or C-tier — same depth, same minute.

## The Origin (why this exists)

Robert (DXR Account Manager) handles 8 calls per day on average. The ideal pre-read is 15 minutes per call: scroll Close, find the deal, read last activity, search Gmail for thread, find the last call notes, check LinkedIn for any update, mentally rehearse anchors. **8 × 15 = 2 hours of prep, every single day.** He almost never had it.

What happened instead: he walked into calls cold. The customer would say *"so wie wir letztens besprochen haben"* — and he'd have to fake recognition. Two calls in, customers started repeating themselves: *"like I mentioned in our first call..."* — third time telling the same story. The premium-eindruck Simon (DXR's closer) had built collapsed in week 2 of the customer's lifecycle. We lost the perceived A-tier service.

Robert wrote down his ideal pre-read pattern on a Friday. We coded it into a skill on Monday. Now every call gets the full 15-min pre-read — in 60 seconds of reading time, on demand, every time, by every AM. **Same Premium-Prep for the C-tier lead at 4pm Friday as for the A-tier prospect at 10am Monday.**

## The Job (what this replaces)

**Before this skill:**
- 8 calls/day × 15 min ideal prep = **2 hours/day** of context-scrolling (often skipped → customer notices)
- Tribal knowledge per AM (Robert's prep ≠ Lena's prep ≠ new-hire's prep)
- Customers repeat their story → trust damage compounds quietly
- Cold-call energy: AM enters defensive, customer leads the call

**After this skill:**
- 8 × 60 sec = **8 minutes/day** of structured pre-read (always done)
- Same Premium-Prep regardless of who's the AM
- Customer feels remembered → trust compounds quietly the other way
- Warm-call energy: AM enters with anchors, drives the agenda

**Math:** 2h/day − 8 min/day ≈ **1h 52 min/day** reclaimed × 5 days × 50 weeks = **~470 hours/year ≈ ¼ FTE freed** — per AM. The skill pays for itself in week 1.

## When to fire this skill

Trigger this skill whenever:
- The user mentions an upcoming call by lead/client name
- The user opens their calendar and says "prep me for today" (multi-call mode — fire once per meeting)
- 30-60 min before a scheduled call (if you have time-aware MCP access)
- After a no-show or reschedule, before the rescheduled call (history matters)

Do **not** fire for: internal team standups, casual coffee chats with friends, calendar hold-blocks.

## Inputs (data sources)

| Priority | Source | What to pull | Tool/MCP | Fallback if missing |
|---|---|---|---|---|
| 1 | **CRM (lead record)** | Lead name, company, role, source, deal stage, deal size, owner, custom fields | Close MCP (`fetch_lead`), HubSpot, Pipedrive | Search by company domain in email |
| 2 | **CRM (activity log)** | Every touchpoint in last 90 days: calls, emails, notes, stage-changes, opportunities | Close MCP (`activity_search` filtered to lead_id), HubSpot activities | Gmail search by domain |
| 3 | **Email threads** | Last 5 threads with anyone @ the company domain, full quoting | Gmail MCP search: `from:@<domain> OR to:@<domain> newer_than:90d` | Manual paste |
| 4 | **Prior call transcripts** | Otter/Fireflies/Tactiq logs for any prior call with this lead | Transcript MCP search by participant email | Last activity note in CRM |
| 5 | **Calendar context** | The specific event triggering this prep (time, title, attendees, description, Zoom/Meet link) | Google Calendar MCP | User states event manually |
| 6 | **LinkedIn signals** | Recent posts by the lead in last 30 days (if scraping allowed) | apify-scraper skill | Skip — note in brief |
| 7 | **Customer KPIs** (existing-client calls only) | Recent campaign/project performance — any anomalies in last 7 days | Whatever analytics MCP/dashboard you wire | Skip if not connected |
| 8 | **Internal notes** | Notion/Obsidian/Coda pages mentioning the lead | Notion MCP search | Vault search if local |

**Demo mode (no MCPs):** Use `demo-fixtures.md` — pulls a realistic Stefan Müller / MüllerKreativ Agentur scenario. Make demo state visible: `[Demo mode — using fixtures]` footer line.

## The Process (ordered phases)

### Phase 1 — Disambiguate the lead (5 sec)

User says *"prep me for the call with Stefan"*. Search CRM by first-name. If >1 match:
- Surface up to 3 candidates with company + last-touch date
- Ask exactly **one** clarifying question: *"Stefan Müller (MüllerKreativ, last touch Mon) or Stefan Bauer (Acme, last touch 3w ago)?"*
- Never proceed on the wrong Stefan.

### Phase 2 — Aggregate sources (in parallel)

Fire CRM lookup + email search + transcript search + calendar lookup simultaneously. Do not serialize. Time budget: 20 seconds max for aggregation. If a source times out, mark as `[unavailable]` and proceed.

### Phase 3 — Synthesize the 5 sections

Convert raw data into the output template (below). Apply these synthesis rules:
- **Quote, don't paraphrase** when capturing pain (the AM needs the customer's exact words)
- **Compress, don't pad** in "Was zuletzt" (one line, not three)
- **Be tactical, not exhaustive** in Anchor-Points (3 max, sharpest first)
- **Be honest about gaps** ("Personality unclear — first call" beats fabricated read)

### Phase 4 — Output + sign off

Render the brief. End with `— Brief ready. Go in.`. Do not narrate ("I pulled X from Y"). Do not preamble.

## Output (the exact template)

```markdown
## Wer: [Lead Name] · [Role] @ [Company]

[2-3 sentence summary: who they are, why they're in the pipeline, what stage. Quote the source of the lead — referral from X, inbound via Y, outbounded by Z. Surface deal-size + owner if existing pipeline.]

---

### 1. Was zuletzt

**[Date] · [Channel — call/email/Slack/event]**
[One-line outcome of last touchpoint. If commitment was made by either side, name it.]

[If a prior call exists, second line:]
**[Earlier date] · [Channel]**
[One-line outcome.]

### 2. Offene Threads

[Bullets, max 5. Each: what's outstanding, who owes whom, since when.]
→ [Specific thread — quote the exact phrase where possible: "you mentioned 'we'd need to see the case-study first' on May 4 — not sent yet"]
→ [Another thread]
→ [Another thread]

### 3. Anchor-Points for today

[3 bullets max. Tactical. Each: what to bring up, what to avoid, what would move this forward.]
→ **Open with:** [the specific reference that earns trust — past commitment, prior conversation point, observable detail from their LinkedIn]
→ **Avoid:** [topic that's a trap — price too early, competitor mention, anything they previously pushed back on]
→ **Move forward by:** [the concrete ask or next-step you want from this call]

### 4. Personality / Communication-Style

[1-2 lines. How they communicate. Hedge or direct? Decision-maker or filter? Tone in writing? If unclear, say so.]

### 5. Risk Flags (optional — only if real)

[Bullets, only include if there are real signals.]
→ [Risk: e.g., "Last email had cooler tone — possible reservation about pricing"]
→ [Risk: e.g., "CFO copied on last thread — purchase-process likely committee, not single-decider"]

---

— Brief ready. Go in.
[If demo mode:] [Demo mode — using fixtures]
```

## Quality Bar (what "good" looks like)

**Auto-accept the brief if:**
- All 5 sections present (Risk Flags optional)
- Wer-section names role + company + lead-source explicitly
- "Was zuletzt" cites a specific date + channel
- "Offene Threads" includes at least one verbatim quote from email/notes
- "Anchor-Points" are tactical, not generic (`"Open with their last-week launch"` ✓ · `"Build rapport"` ✗)
- Total length: fits on one screen, readable in 60 sec

**Auto-reject (regenerate) if:**
- Any section is a single line of fluff
- Generic phrases like "build rapport", "discuss next steps", "see if there's fit"
- No specific quotes anywhere
- Hallucinated commitment dates or names not in source data

**Ask user (don't fabricate) if:**
- Lead disambiguation needed (Phase 1)
- Last-touch source conflicts (CRM says X, email says Y — surface the conflict, let user pick)
- Calendar event title is ambiguous (e.g., "Quick chat" — ask what it's about)

## Anti-Patterns (NEVER do)

- **Never paraphrase pain.** If the customer said *"my agency keeps missing deadlines"*, write that, quoted, not *"customer has timeline concerns"*. The wording matters — for trust, for negotiation, for memory.
- **Never invent.** If you don't have last-call notes, say *"No prior call notes logged"*. Do not hallucinate.
- **Never write a 3-page brief.** This skill exists because 15 min of prep doesn't happen. A 3-page brief doesn't happen either. Stay tight.
- **Never lead with personality.** That's section 4 for a reason. The AM needs the facts first, the read second.
- **Never include passwords, payment info, private DMs, or anything that shouldn't leave 1:1 channels.** Even if it's in the source.
- **Never moralize.** No *"you should follow up sooner next time"*. Brief the call, end.

## Edge Cases

| Case | Handle |
|---|---|
| Lead not found in CRM | Return: `No lead matching "<name>" in CRM. Closest matches: <list 3 with last-touch date>.` Don't fabricate. |
| No prior touchpoint at all (first-ever call) | Skip "Was zuletzt", state: `First contact — no prior thread.` Use Wer + Anchor-Points heavily. |
| Empty thread (one-touch lead) | Skip "Offene Threads" gracefully: `No open threads — fresh slate.` |
| CRM and email disagree | Surface as conflict in Anchor-Points: `Heads-up: CRM stage says "Proposal Sent" (May 4), but no proposal in Gmail thread. Confirm with closer before call.` |
| Multi-stakeholder call (3+ attendees from their side) | Add a mini-stakeholder map at the top of section 1: list each name, role, relationship to the deal in 1 line each. |
| Reschedule of previously-prepped call | If brief was generated <24h ago, surface delta only: *"Same context as Mon-prep + this new event: <new thing>"*. |
| Lead's company recently in the news (acquisition, layoffs, funding) | Add a `### News` micro-section under Wer. Single line. Cite source. |
| Language mismatch (lead writes EN, AM speaks DE) | Brief in user's preferred language, but quote exchanges in their original language. |
| Cold prospect at A-tier ICP fit | Add an `### ICP-Fit` micro-section. Quantify fit (company-size, vertical, signal). |

## Voice

- **Tactical.** No fluff phrases ("touch base", "circle back", "synergize").
- **Specific.** Names, dates, dollar amounts, exact phrases.
- **EN/DE-mix natural** if user works in mixed-language env. Match their daily-note voice (`10_brand/voice.md` if available).
- **Verbatim for pain points.** Quote the customer.
- **Past tense for facts** (Was zuletzt), **future tense for tactics** (Anchor-Points).

## Integration Hooks (chain with other skills)

- **Upstream:** Fired by morning `daily-brief` skill (auto-runs call-context-pack for each meeting today)
- **Downstream:** Output feeds `sales-to-service-handover` if call is the closing call → handover doc auto-pulls Anchor-Points + Risk Flags
- **Sibling:** `apify-scraper` for LinkedIn signal pull if lead is active publicly
- **Schedule-pair:** `eod-recap` references which call-briefs fired today + outcome

## Demo Mode

If no CRM/Gmail/Cal MCPs connected, use `demo-fixtures.md` (Stefan Müller / MüllerKreativ Agentur storyline — continues into `sales-to-service-handover` demo). Brief includes the footer `[Demo mode — using fixtures]` so it's visibly fake data. Production-mode briefs do not include this footer.

## When to schedule

**Not a cron candidate** — this skill is event-triggered (calls are not periodic). However, **strong candidate for auto-fire chained from `daily-brief`**: as soon as the daily-brief generates the day's calendar overview, fire call-context-pack once per non-internal meeting in the day. Total morning runtime: 8 calls × 60 sec = 8 minutes. User reads briefs over coffee. By the time the first call starts, all 8 are stacked in their daily note.

## Success Metrics

Track these to know if it's working:
- **Time-to-Prep:** target < 60 sec per call brief. If > 90 sec, MCP latency issue.
- **Customer Story-Repeat Rate:** in 30-day rolling window, how often does a customer say "as I mentioned before" / "wie ich schon erwähnte"? Should trend toward zero after install.
- **AM Confidence Score:** weekly 1-5 self-rating from AM at end-of-day: "How prepared did I feel today?". Should climb to 4-5 within 2 weeks.
- **Brief-Skip Rate:** how often did the AM ignore the brief and prep manually anyway? Should be near zero. If high → the brief isn't trusted; investigate quality bar.

---

**Customize for your agency.** This skill ships in DXR voice with DXR-specific tools (Close CRM, Gmail, Otter, etc.). To swap in your stack (HubSpot/Pipedrive/Salesforce, Outlook/Superhuman, Fireflies/Fathom/Gong, Notion/Coda) and your team's call-prep patterns: open `CUSTOMIZE.md` in this folder. The conversation starter asks 7 targeted questions and outputs your customized SKILL.md ready to drop in. Takes 3 minutes.
