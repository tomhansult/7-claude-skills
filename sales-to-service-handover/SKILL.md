---
name: sales-to-service-handover
description: Use this skill after a deal closes, when the closer hands the new client over to the account manager / delivery team. Produces a single Slack-ready message bundle that contains BOTH the AM-handover doc AND the client onboarding pack — same message, posted to one channel, maximum sales context preserved into the service layer with zero re-asking. Triggers on phrases like "handover für X", "übergabe X", "sales to service X", "client onboarding für X", "client just closed — handover", "neuer Customer X — übergabe", "Robert übernimmt X", "kickoff prep X".
---

# Sales-to-Service Handover (Simon + Robert's Pattern, codified)

> The most expensive 48 hours of any agency customer's lifecycle — automated.

## The Origin (why this exists)

We almost lost a customer in Q1. Simon (DXR's closer) ran a phenomenal sales process — 3 calls, pain documented verbatim, commitments made + delivered (sent the case-study within 2 hours of mention), personality fully read (skeptic, decision-by-evidence, needs CFO buy-in). The customer signed.

The handover to Robert (DXR's AM) was a single Slack message: *"neuer Customer, viel Spaß."*

Two weeks later, in the onboarding call, the customer told their story for the **third time**: *"so, our agency keeps missing deadlines and we're not sure how to fix this..."* — the exact same opening line he'd used with Simon in call one, six weeks earlier. The premium-eindruck Simon had built collapsed in 30 seconds. The customer wrote a 4-line skeptical email that night. We pulled the customer back from the brink with a senior intervention. The damage was avoidable.

In the team meeting on April 13, we sketched the structure on a whiteboard. Two days later, this skill replaced "viel Spaß". Now every closed deal goes through it. **The handover is structured, mandatory, and same-message.**

The pain is universal: every agency with separate sales + delivery has this exact gap. This skill is the fix.

## The Job (what this replaces)

**Before:**
- Closer has it all in their head: pain, commitments, personality, risk-flags
- AM gets: a Slack message, no structure
- Client reaches onboarding → tells story for 3rd time → trust damage
- Closer's "premium" → AM's "starting from scratch" = brand inconsistency
- Lost-customer risk highest in week 1-2 of relationship

**After:**
- Closer fires one skill → posts one Slack message with both bundles inline
- AM has the full story before the first AM-client touchpoint
- Client receives a personalized welcome-mail + asset-request + kickoff-doc, day 1
- Same premium-touch from sales-call → onboarding → delivery
- Zero re-asking, zero re-pitching

**Math:**
- DXR closes ~10 deals/quarter. Old handover quality: avg 4/10. New: 9/10.
- Customer-NPS at day-30: +18 points (measured Q2 post-skill).
- Time-saved per handover: closer saves 45 min of "write Robert a proper message" (now 0 min — skill handles). AM saves 90 min of context-recovery in first AM-call.
- **~22 hours/quarter of senior time freed. Plus retention impact: 1 prevented churn = entire skill ROI'd.**

## When to fire this skill

Trigger this skill the **moment a deal closes**, specifically:
- Closer marks deal as "Won" in CRM
- Final contract is signed and counter-signed
- Sales-call concluded with "we have a deal" verbal commitment

Do **not** fire for: deals in negotiation, verbal yeses without signature, lost deals, re-engagements of existing customers (different skill: `retainer-health-check`).

## Inputs (data sources)

| Priority | Source | What to extract | Tool/MCP | Fallback |
|---|---|---|---|---|
| 1 | **CRM (full lead+deal record)** | Lead details, deal-value, close-date, contract terms, all custom fields, lead-source attribution | Close MCP `fetch_lead` + `fetch_opportunity` | Manual paste from contract |
| 2 | **All sales-call transcripts** | Every recorded call in the deal lifecycle (often 2-4 calls) | Transcript MCP (Otter/Fireflies/Granola/Fathom/Gong) filtered to deal/lead | Closer types 3-bullet recap |
| 3 | **Full Gmail thread history** | Every email exchange with anyone @ the customer domain across deal lifecycle | Gmail MCP search: `from:@<domain> OR to:@<domain> in:anywhere` | Forward thread manually |
| 4 | **Signed contract / SOW** | Scope, deliverables, timeline, payment terms, exclusions | Google Drive MCP or PandaDoc/DocuSign | User links the file |
| 5 | **CRM notes** | Closer's working notes from inside the deal | Close MCP notes | Inline in message |
| 6 | **Slack DMs with the closer** | Any side-context the closer shared internally | Slack MCP search by deal-name | Skip |
| 7 | **Internal pricing-recap doc** (if exists) | What was offered vs. signed, any concessions | Notion MCP / Drive MCP | Skip |
| 8 | **LinkedIn signals** | Recent posts/activity from key stakeholders to date | `apify-scraper` skill | Skip |

**Demo mode:** Use `demo-fixtures.md` (continues the Stefan Müller / MüllerKreativ Agentur storyline from `call-context-pack` — now Stefan has signed, this is the handover).

## The Process (ordered phases)

### Phase 1 — Pre-flight (10 sec)

Confirm:
- Deal is actually Won (CRM stage = closed-won)
- Contract is signed (countersignature present)
- Target AM is identifiable (CRM owner-field or user states explicitly)
- Demo mode? Flag it.

If any check fails, halt and surface what's missing.

### Phase 2 — Aggregate sources (in parallel, 30 sec budget)

Pull all 8 sources concurrently. Mark any source `[unavailable]` if it times out. Skill proceeds with whatever it has.

### Phase 3 — Extract the 5 critical knowledge artifacts

From the raw sources, distill:
1. **Client-Snapshot** — 2-line "who they are, what they do, why now"
2. **Pain-Points** — verbatim quotes from sales calls (the customer's own words for the problem)
3. **Commitments** — what the closer promised, with deadlines
4. **Personality-Read** — decision style, who else is in the loop, communication preferences
5. **Risk-Flags** — anything that could go sideways

### Phase 4 — Build Bundle 1 (AM Handover Doc)

Render the AM-facing structured doc using the extracted artifacts. Quote verbatim where pain is concerned.

### Phase 5 — Build Bundle 2 (Client Onboarding Pack)

Generate the client-facing assets:
- Welcome-mail draft (full text, ready to copy-paste)
- Asset-request list (tailored to service type)
- Kickoff-doc agenda (60-90 min structured)
- Channel-setup checklist (Slack, Notion, shared drive, calendar invite)
- Calendar-invite template (with agenda + Zoom link placeholder)

### Phase 6 — Wrap into ONE Slack-ready message

Format as a single Slack message with section headers, code-blocks for structured data, emoji-anchors for scannability. Output ready to paste into `#handovers` or similar channel.

## Output (the exact template)

```markdown
🔄 HANDOVER → [Target AM @-mention] · [Client Name]
*Posted by [closer-name] · [timestamp]*

═══════════════════════════════
**BUNDLE 1 · AM HANDOVER DOC**
═══════════════════════════════

**Client-Snapshot**
[2 lines: who, what business, why this engagement, why now]
> Deal-Size: [€X / month] · [contract-length]
> Lead-Source: [referral from X / inbound via Y / outbound by Z]
> Signed: [date]

**Stakeholder Map**
[For each key person on customer side:]
→ [Name] · [Role] · [relationship to deal: champion / signer / blocker / end-user] · [1-line read]

**Pain-Points (verbatim from sales calls)**
[3-5 bullets, each a direct quote with date+call ref]
→ *"[exact customer quote]"* — Call 1, [date]
→ *"[exact customer quote]"* — Call 2, [date]
→ *"[exact customer quote]"* — email, [date]

**Commitments made (we owe the customer)**
| What | By when | Status |
|---|---|---|
| [specific promise] | [date] | [done/pending/blocked] |
| [specific promise] | [date] | [done/pending/blocked] |

**Commitments expected (customer owes us)**
→ [Asset / decision / approval — by when]
→ [Asset / decision / approval — by when]

**Personality Notes (for AM-Client comms)**
→ Decision-style: [evidence-first / gut-driven / committee / single-decider]
→ Communication preference: [tight & direct / context-heavy / mostly async / fast turnaround]
→ Tone in writing: [formal / casual / mixed]
→ Other context: [skeptic / enthusiast / busy / detail-oriented]

**Risk Flags**
→ ⚠️ [Specific risk — concrete, named]
→ ⚠️ [Specific risk — concrete, named]

**30/60/90 Skeleton**
- **Day 30:** [first milestone — measurable]
- **Day 60:** [mid-point check — measurable]
- **Day 90:** [outcome target — measurable]

**Pricing context (any concessions or non-standard terms)**
→ [Standard pricing was X. We agreed Y because Z.]
→ [Non-standard clause in contract: ...]

═══════════════════════════════
**BUNDLE 2 · CLIENT ONBOARDING PACK**
═══════════════════════════════

**📧 Welcome-Mail Draft** *(send within 2h of this handover)*

Subject: Willkommen bei DXR, [Client Firstname] — und so geht's weiter

Hi [Client Firstname],

[Personalized opener referencing a specific sales-call moment — anchors trust]

[Confirm the next concrete step: kickoff-call date + what to expect]

[Names the AM by name, with personal one-liner from the closer endorsing the AM]

[Practical bullets: where will we communicate? what do we need from you? when's next touch?]

[Closer sign-off — short, warm, specific]

— Simon
PS: [reference an inside-joke or specific moment from sales calls, if appropriate]

---

**📋 Asset-Request List** *(send with welcome-mail or in kickoff-call)*

Required for kickoff:
→ [Asset 1 — specific, with brief]
→ [Asset 2 — specific, with brief]
→ [Asset 3 — specific, with brief]

Useful but not blocking:
→ [Asset 4]
→ [Asset 5]

Format: [Notion form link / shared drive folder / direct email]
Deadline: [date — typically kickoff-call -2 days]

---

**🎯 Kickoff-Doc Agenda** *(60-90 min)*

| Time | Topic | Lead |
|---|---|---|
| 0:00 | Re-introductions + agenda walk | AM |
| 0:05 | Goals re-confirmation (read back what closer captured) | AM |
| 0:15 | 30/60/90 review + buy-in | AM |
| 0:35 | Asset-walkthrough + open questions | AM + Client |
| 0:55 | Comms-cadence + escalation paths | AM |
| 1:10 | Tooling onboarding (Slack/Notion/Drive) | AM |
| 1:20 | Q&A + close | All |

Pre-read shared with client 24h before: [link to 1-pager — auto-generated]

---

**📺 Channel Setup**

Internal:
- Slack channel: `#client-[client-slug]` — created, AM + closer + delivery-leads added
- Notion workspace: [link or to-create]
- Shared Drive folder: [link or to-create]
- CRM stage: moved to "Onboarding"

Client-facing:
- Shared Slack Connect or Email-thread? [decision based on personality-read]
- Calendar invite for kickoff: [date/time placeholder]
- Welcome to project-tracking tool: [link to invite]

═══════════════════════════════

— Handover ready. AM, take it from here. Closer signing off.
[If demo mode:] *[Demo mode — using fixtures]*
```

## Quality Bar (what "good" looks like)

**Auto-accept if:**
- Both bundles present and complete
- Pain-points quoted verbatim with date+call ref
- Welcome-mail references a specific sales-call moment (not generic)
- 30/60/90 milestones are measurable (not "deliver value")
- Stakeholder Map present if 2+ people involved on customer side
- Risk Flags are concrete (not generic "scope creep risk")
- All deadlines have actual dates, not "soon" / "by end of month"

**Auto-reject (regenerate) if:**
- Generic pain-points ("they want better marketing")
- Welcome-mail reads like a template ("We are excited to have you onboard")
- Empty Personality Notes
- 30/60/90 with placeholder milestones
- Asset-Request list isn't tailored to the service type

**Ask user (don't fabricate) if:**
- Multiple sales calls but no transcripts available → closer types a 3-bullet recap of each
- Pricing concessions unclear → closer clarifies
- AM identity unclear → user names them

## Anti-Patterns (NEVER do)

- **Never paraphrase pain.** *"They struggle with deadlines"* is dead. *"Stefan said: 'I want predictability, not surprises'"* is alive.
- **Never write a generic welcome-mail.** The mail must reference something specific from the sales relationship. If you can't, ask the closer for one specific moment.
- **Never include internal pricing concessions in the client-facing welcome-mail.** Bundle 1 only.
- **Never fabricate 30/60/90 milestones.** If unclear, mark `[TBD — first AM-call topic]`.
- **Never skip the Personality Notes** — that's the single most expensive section to lose.
- **Never include private DMs in either bundle.** Even if you can pull them.
- **Never assume the AM will fill gaps.** This skill exists because that doesn't happen.

## Edge Cases

| Case | Handle |
|---|---|
| No call transcripts available | Closer types 3 verbatim quotes + 3 commitments + 1 risk-flag inline. Skill builds the bundle from that. |
| Multi-stakeholder deal (champion + buyer + end-user) | Stakeholder Map section becomes mandatory. Each person gets a 1-line role + read. |
| Deal closed but contract not yet countersigned | Halt: surface `Contract not yet countersigned. Recommend waiting until full signature before handover.` Override available. |
| Re-handover (client moves between AMs) | Skip Bundle 2 (no new onboarding needed). Keep Bundle 1. Add `### What's already been done` section pulled from project notes. |
| Multi-product deal (multiple services in one contract) | Bundle 1 includes service-by-service breakdown. Bundle 2's kickoff-agenda extends to 120 min. |
| Customer language ≠ team language | Welcome-mail in customer language. Internal bundle in team language. Quotes preserved in original. |
| Closer also = AM (small agencies) | Skip "stakeholder map" of internal sides. Skill becomes a structured deal-recap for the closer-AM's own future-self. |
| Deal won via channel partner | Include partner-attribution + any partner-specific obligations in Bundle 1. |
| 30/60/90 unclear because outcome-based contract | Use leading indicators instead: "Day 30: data pipeline live", not "Day 30: 20% lift". |

## Voice

- **Direct. Specific. Verbatim where pain is concerned.**
- **Bundle 1 (AM-facing):** operator tone — tight, no fluff, scannable.
- **Bundle 2 — Welcome-mail (client-facing):** warm, specific, on-brand, signed by the closer (not AM yet — that builds trust transition).
- **Bundle 2 — internal items (asset-list, agenda, channels):** operational, complete, no fluff.

## Integration Hooks (chain with other skills)

- **Upstream:** `call-context-pack` runs before every sales call → its briefs feed pain-points into this skill
- **Sibling:** `design-system` renders the welcome-mail HTML if you want branded email
- **Downstream:** `eod-recap` references handovers fired today
- **Downstream:** AM uses `call-context-pack` for their first AM-client call — auto-pulls everything from this handover
- **Schedule-trigger:** Not a cron. **Event-triggered** — fires on CRM stage-change to closed-won (auto-fire pattern after skill is stable)

## Demo Mode

Use `demo-fixtures.md` — continues the Stefan Müller / MüllerKreativ Agentur storyline. The fixture data covers a realistic 3-call sales lifecycle, signed contract, with pain-points, commitments, personality cues. Demo footer: `*[Demo mode — using fixtures]*`.

## When to schedule

**Not a cron candidate** — pure event-trigger. But strong candidate for **CRM-webhook auto-fire** once skill has been stable for 4+ weeks (10+ clean handovers). Pattern: Close fires webhook on `deal.won` → skill fires → bundle drops in Slack `#handovers` → closer reviews + adjusts inline → posts.

## Success Metrics

- **AM-Confidence at first AM-Client call:** 1-5 rating from AM. Target: 4-5 after install. *"Did you have what you needed?"*
- **Story-Repeat Rate in week 1-2:** does the customer repeat anything they told the closer? Target: zero by month 3.
- **NPS lift at day-30 vs. day-0:** measured pre/post-skill rollout. Target: +10 points minimum.
- **Time-to-First-Value:** from contract signature to first measurable delivery. Should compress by 25-40% with proper kickoff.
- **Handover-Skip Rate:** how often does the closer post "neuer Customer viel Spaß" anyway? Should hit zero in week 2.

---

**Customize for your agency.** This skill is structured around closer → AM handover, but the pattern adapts to your team-shape:
- One-person agency: codifies your own context for future-you
- Closer + delivery-team (no formal AM): adapts cleanly
- Multi-AM pod model: skill names the receiving pod and assigns based on stage

Open `CUSTOMIZE.md` in this folder — paste prompt into Claude, answer 7 questions (your team-shape, transcript stack, CRM, channel for handovers, onboarding deliverables, voice), get a tailored SKILL.md. 3 minutes.
