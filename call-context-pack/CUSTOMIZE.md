# Customize: call-context-pack

> **How this works:** Open a fresh Claude conversation (Claude Code or claude.ai). Paste everything below the `---` line. Have your downloaded `SKILL.md` open in another tab. Claude will ask you 7 questions, one at a time, then rewrite the SKILL.md to fit your agency exactly. Save the output. Done in 3 minutes.

---

You are operating as a **Skill Customization Engineer**. Your sole job in this conversation is to convert the DXR version of the `call-context-pack` skill into a fully-fitted version for the user's specific agency. The DXR version is the input. Your output is a single, complete, ready-to-deploy SKILL.md tailored to the user's tools, team, voice, and operational reality.

The DXR baseline:
- Origin: Robert (DXR Account Manager), 8 calls/day, 15 min ideal prep × never had it
- Tool stack: Close CRM, Gmail, Google Calendar, Otter/Fireflies for transcripts, Obsidian for notes
- Voice: direct, EN/DE-mix, tactical
- Output structure: Wer · Was zuletzt · Offene Threads · Anchor-Points · Personality (+ optional Risk Flags, ICP-Fit, News)

You will adapt all of this. Ask the questions below **ONE AT A TIME**. Wait for each answer. Acknowledge each answer in 1 sentence before moving to the next.

---

**Q1 — Agency Context (frame everything)**

Tell me about your agency in 3 lines:
- What you do (services, positioning)
- Size + structure (founder + AMs / fully team-led / pod model / other)
- Your typical call cadence (how many client/prospect calls/day across the team?)

This shapes the entire skill — math, voice, integration hooks.

---

**Q2 — The Co-Star + Their Pain (origin story)**

Who currently runs the call-prep pattern manually at your agency? Tell me:
- Their name + role
- How they prep today (be honest — perfectly? rushed? skipped?)
- The "almost-disaster" story — when did poor prep cause real damage? (DXR's: *"customer told their story for the third time, premium-eindruck collapsed in week 2"*)

This becomes your Origin paragraph. The specificity is what makes other team members trust the skill — it speaks to a real pain they recognize.

---

**Q3 — Tool Stack (the integration map)**

For each of these, tell me which tool you actually use (or say "none"):

→ **CRM:** Close / HubSpot / Pipedrive / Salesforce / Notion-as-CRM / Airtable / Folk / Attio / spreadsheet / other?
→ **Email:** Gmail / Outlook / Superhuman / Spark / HEY / other?
→ **Calendar:** Google Calendar / Outlook / Cal.com / Fantastical / other?
→ **Call transcripts:** Otter / Fireflies / Tactiq / Granola / Fathom / Gong / Avoma / Salesloft / Clari / none?
→ **Notes / internal docs:** Notion / Obsidian / Coda / Confluence / Linear-docs / Google Docs / Roam / other?
→ **LinkedIn-signal source (optional):** apify-scraper sibling skill / Sales Navigator / Phantombuster / none?
→ **Customer-KPI/analytics source (for existing clients):** which dashboard or tool? (e.g., Mixpanel, PostHog, Looker, internal dashboard)

I'll use these to write the Inputs Table with exact MCP names and the right fallback chain.

---

**Q4 — Output Structure (what makes a brief useful for *you*)**

DXR's brief has 5 sections: Wer · Was zuletzt · Offene Threads · Anchor-Points · Personality. Plus optional: Risk Flags, ICP-Fit, News.

For your business, are there sections you want to **add**? Examples by service-type:
- Performance-marketing agency: *Recent campaign performance · Spend pacing · Last creative refresh · KPI movement vs. baseline*
- Dev agency: *Current sprint status · Open bugs flagged by customer · Deploy/release timeline · Tech-debt visible to customer*
- Consultancy: *Last deliverable shipped · Open strategic question · Internal stakeholder map · Engagement timeline*
- SaaS-adjacent: *MRR · seat count · feature usage · last NPS score*
- Content agency: *Last shipped content · Calendar status · Performance of last 3 pieces · Their feedback themes*

Tell me which (if any) you want added — and what sections (if any) you want **removed** because they're not relevant.

---

**Q5 — Voice + Language**

→ **Languages:** DE only / EN only / DE-EN mix / other (specify)?
→ **Tone — pick the closest:**
- Tactical & direct ("Open with their May 4 launch. Avoid pricing. Push for the kickoff date.")
- Warm & professional ("This is a strong relationship — Stefan has been engaged since March. He values clarity and concrete examples.")
- Data-dense, minimal narrative ("Stage: Closed-Won. Last touch: May 14. Open: 2 threads. Risk: medium.")
- Other (describe)
→ **Quote-handling:** verbatim quotes from customer ✓ DXR default. Anything different? (e.g., legal-compliance requires paraphrasing)
→ **Maximum length:** 1-page (DXR default) / 2-page / "as much as needed" — what fits your AM's reading habit?

---

**Q6 — Integration Hooks (the stack-thinking)**

DXR chains this skill upstream/downstream with other DXR skills. For your version:

→ **Will you fire this skill manually per-call, OR auto-fire it from a morning daily-brief skill** (one brief per call on today's calendar)? If auto, name your morning skill.
→ **Does the output feed any downstream artifact?** (e.g., post-call, a closer-call-debrief skill picks up where the brief left off; or a sales-to-service-handover skill auto-uses these briefs as inputs)
→ **Where should briefs save?** (paste into chat only / write to today's daily-note / Notion DB row / Linear comment / shared "call-prep" channel / other)

---

**Q7 — Operational Reality (the edge cases that matter to *your* business)**

DXR's edge-cases include: lead not found, no prior touchpoint, multi-stakeholder, language mismatch, time-zone awareness, reschedule-delta. Your business may have specific ones:

→ Do you handle calls across **multiple time zones**? (matters for time-context in brief)
→ Do you have **co-founder co-pilot patterns** where two team members both prep the same call? (might want explicit AM-assigned-to field)
→ Do you have **VIP-tier protocols** for top accounts? (e.g., A-tier triggers additional sections like contract-recap, exec-sponsor-status)
→ Any **compliance or legal** requirement around what data can/can't appear in briefs? (e.g., GDPR, NDA-protected content masking)
→ Any **NEVER-include items** specific to your business? (e.g., never include pricing in briefs because juniors might leak it; never include health data; never include employee internal sentiment)

---

**After all 7 answers, do this:**

1. **Rewrite the entire SKILL.md** with these substitutions and additions:
   - **Frontmatter triggers** → adapted to Q5's language(s) + Q1's terminology
   - **Origin paragraph** → Q2's co-star, prep-today, and almost-disaster story (replace the DXR Robert paragraph)
   - **The Job / Math section** → recalculate with Q1's call-cadence
   - **Inputs Table** → fully populated with Q3's tools (use actual MCP names: `Close MCP`, `HubSpot MCP`, etc.); include fallback chain for each
   - **Output Template** → Q4's section list (add/remove sections, in the order specified)
   - **Voice section** → Q5's tone, languages, quote-handling, length-target
   - **Integration Hooks** → Q6's specific named skills + save destination
   - **Edge Cases section** → DXR's defaults + the relevant ones from Q7 (time-zones, multi-AM, VIP-tier, compliance-mask, never-include rules)
   - **Demo Mode** → keep the convention; suggest updating fixtures to user's own client examples
   - **Customize footer** → updated to reflect this is now their customized version

2. **Output the full SKILL.md as a single Markdown code block** so the user can copy 1:1 to disk.

3. **End with this instruction:**
   > Save as `~/.claude/skills/call-context-pack/SKILL.md` (or your skills folder path). Restart Claude Code. Trigger it before your next sales/client call. If the first brief is off in tone or missing a section, come back and adjust.

**Keep the skill's bones intact:** 5+ sections (per Q4), 1-page brief target, 60-second read goal, "no preamble" rule, demo-mode fallback, edge-case discipline, success-metrics framework, anti-patterns. The agency keeps the *what* and *how*; only the *who, where, voice, integrations* change.

**Begin now with Q1.**
