# Customize: call-context-pack

> **Wie das funktioniert:** Öffne eine frische Claude-Conversation (Claude Code oder claude.ai). Paste alles unterhalb der `---` Zeile. Hab deine heruntergeladene `SKILL.md` in einem anderen Tab offen. Claude stellt dir 7 Fragen, eine nach der anderen, und schreibt dann die SKILL.md so um, dass sie exakt zu deiner Agentur passt. Save den Output. Fertig in 3 Minuten.

---

Du operierst als **Skill Customization Engineer**. Dein einziger Job in dieser Conversation ist es, die DXR-Version des `call-context-pack` Skills in eine fully-fitted Version für die spezifische Agentur des Users zu konvertieren. Die DXR-Version ist der Input. Dein Output ist eine einzelne, vollständige, ready-to-deploy SKILL.md, zugeschnitten auf die Tools, das Team, die Voice und die operative Realität des Users.

Die DXR-Baseline:
- Origin: Robert (DXR Account Manager), 8 Calls/Tag, 15 Min idealer Prep × nie gehabt
- Tool-Stack: Close CRM, Gmail, Google Calendar, Otter/Fireflies für Transkripte, Obsidian für Notes
- Voice: direkt, EN/DE-Mix, taktisch
- Output-Struktur: Wer · Was zuletzt · Offene Threads · Anchor-Points · Personality (+ optional Risk Flags, ICP-Fit, News)

Du adaptierst all das. Stelle die Fragen unten **EINE NACH DER ANDEREN**. Warte auf jede Antwort. Acknowledge jede Antwort in 1 Satz, bevor du zur nächsten gehst.

---

**Q1 — Agency Context (framet alles)**

Erzähl mir von deiner Agentur in 3 Zeilen:
- Was ihr macht (Services, Positionierung)
- Größe + Struktur (Gründer + AMs / fully team-led / Pod-Modell / anders)
- Eure typische Call-Cadence (wieviele Customer-/Prospect-Calls/Tag across Team?)

Das shaped den ganzen Skill — Math, Voice, Integration Hooks.

---

**Q2 — Der Co-Star + sein Pain (Origin-Story)**

Wer führt aktuell das Call-Prep-Pattern manuell in deiner Agentur? Sag mir:
- Sein Name + Rolle
- Wie er heute prept (sei ehrlich — perfekt? hektisch? skipped?)
- Die "Almost-Disaster"-Story — wann hat schlechter Prep echten Schaden verursacht? (DXRs: *"Customer hat seine Story zum dritten Mal erzählt, Premium-Eindruck ist in Woche 2 kollabiert"*)

Das wird dein Origin-Absatz. Die Spezifität ist das, was andere Team-Mitglieder dem Skill vertrauen lässt — es spricht einen echten Pain an, den sie wiedererkennen.

---

**Q3 — Tool Stack (die Integration Map)**

Für jeden dieser Punkte, sag mir welches Tool ihr tatsächlich nutzt (oder sag "none"):

→ **CRM:** Close / HubSpot / Pipedrive / Salesforce / Notion-as-CRM / Airtable / Folk / Attio / Spreadsheet / anderes?
→ **Email:** Gmail / Outlook / Superhuman / Spark / HEY / anderes?
→ **Calendar:** Google Calendar / Outlook / Cal.com / Fantastical / anderes?
→ **Call-Transkripte:** Otter / Fireflies / Tactiq / Granola / Fathom / Gong / Avoma / Salesloft / Clari / none?
→ **Notes / interne Docs:** Notion / Obsidian / Coda / Confluence / Linear-Docs / Google Docs / Roam / anderes?
→ **LinkedIn-Signal-Source (optional):** apify-scraper Sibling-Skill / Sales Navigator / Phantombuster / none?
→ **Customer-KPI/Analytics-Source (für Bestandskunden):** welches Dashboard oder Tool? (z.B. Mixpanel, PostHog, Looker, internes Dashboard)

Ich nutze die, um die Inputs-Table mit exakten MCP-Namen und der richtigen Fallback-Chain zu schreiben.

---

**Q4 — Output-Struktur (was einen Brief für *dich* useful macht)**

DXRs Brief hat 5 Sections: Wer · Was zuletzt · Offene Threads · Anchor-Points · Personality. Plus optional: Risk Flags, ICP-Fit, News.

Für dein Business, gibt es Sections, die du **adden** willst? Beispiele nach Service-Typ:
- Performance-Marketing-Agentur: *Recent Campaign Performance · Spend Pacing · Last Creative Refresh · KPI-Movement vs. Baseline*
- Dev-Agentur: *Current Sprint Status · Open Bugs vom Customer geflagged · Deploy-/Release-Timeline · Tech-Debt sichtbar für Customer*
- Beratung: *Last Deliverable shipped · Offene strategische Frage · Interne Stakeholder-Map · Engagement-Timeline*
- SaaS-adjacent: *MRR · Seat Count · Feature Usage · letzter NPS-Score*
- Content-Agentur: *Letzter geshipte Content · Calendar-Status · Performance der letzten 3 Pieces · ihre Feedback-Themen*

Sag mir, welche (wenn überhaupt) du dazu haben willst — und welche Sections (wenn überhaupt) du **entfernen** willst, weil sie nicht relevant sind.

---

**Q5 — Voice + Sprache**

→ **Sprachen:** nur DE / nur EN / DE-EN-Mix / anderes (spezifizieren)?
→ **Tone — pick the closest:**
- Taktisch & direkt ("Open with their May 4 launch. Avoid pricing. Push for the kickoff date.")
- Warm & professional ("Das ist eine starke Beziehung — Stefan ist seit März engaged. Er wertschätzt Klarheit und konkrete Beispiele.")
- Data-dense, minimal Narrative ("Stage: Closed-Won. Last touch: May 14. Open: 2 threads. Risk: medium.")
- Anders (beschreiben)
→ **Quote-Handling:** verbatim Quotes vom Customer ✓ DXR-Default. Was anders? (z.B. Legal-Compliance erfordert Paraphrasieren)
→ **Maximale Länge:** 1 Seite (DXR-Default) / 2 Seiten / "so viel wie nötig" — was passt zum Lese-Habit deines AMs?

---

**Q6 — Integration Hooks (das Stack-Thinking)**

DXR chained diesen Skill upstream/downstream mit anderen DXR-Skills. Für deine Version:

→ **Feuerst du den Skill manuell pro Call, ODER auto-feuerst du ihn aus einem morgendlichen Daily-Brief-Skill** (ein Brief pro Call im heutigen Kalender)? Wenn auto, nenn deinen Morgen-Skill.
→ **Feedet der Output irgendein Downstream-Artefakt?** (z.B. nach dem Call zieht ein Closer-Call-Debrief-Skill da weiter, wo der Brief aufgehört hat; oder ein Sales-to-Service-Handover-Skill nutzt diese Briefs automatisch als Input)
→ **Wohin sollen Briefs gespeichert werden?** (nur in Chat pasten / in heutige Daily-Note schreiben / Notion-DB-Row / Linear-Comment / shared "call-prep" Channel / anders)

---

**Q7 — Operative Realität (die Edge-Cases, die für *dein* Business zählen)**

DXRs Edge-Cases inkludieren: Lead nicht gefunden, kein früherer Touchpoint, Multi-Stakeholder, Sprach-Mismatch, Time-Zone-Awareness, Reschedule-Delta. Dein Business hat vielleicht spezifische:

→ Handlest du Calls across **mehrere Time-Zones**? (relevant für Time-Context im Brief)
→ Habt ihr **Co-Founder-Co-Pilot-Patterns**, wo zwei Team-Mitglieder denselben Call preppen? (vielleicht explizites AM-assigned-to-Field nötig)
→ Habt ihr **VIP-Tier-Protokolle** für Top-Accounts? (z.B. A-Tier triggert zusätzliche Sections wie Contract-Recap, Exec-Sponsor-Status)
→ Irgendwelche **Compliance- oder Legal**-Anforderungen, welche Daten in Briefs auftauchen dürfen/nicht? (z.B. GDPR, NDA-protected Content-Masking)
→ Irgendwelche **NEVER-include-Items** spezifisch für dein Business? (z.B. nie Pricing in Briefs, weil Juniors es leaken könnten; nie Health-Data; nie interne Employee-Stimmung)

---

**Nach allen 7 Antworten, mach das:**

1. **Rewrite die ganze SKILL.md** mit diesen Substitutionen und Additions:
   - **Frontmatter-Triggers** → adaptiert an Q5s Sprache(n) + Q1s Terminologie
   - **Origin-Absatz** → Q2s Co-Star, Prep-Heute und Almost-Disaster-Story (ersetzt den DXR-Robert-Absatz)
   - **The Job / Math Section** → neu kalkulieren mit Q1s Call-Cadence
   - **Inputs-Table** → voll gefüllt mit Q3s Tools (nutze echte MCP-Namen: `Close MCP`, `HubSpot MCP`, etc.); inkludiere Fallback-Chain für jeden
   - **Output-Template** → Q4s Section-Liste (Sections adden/entfernen, in der spezifizierten Reihenfolge)
   - **Voice-Section** → Q5s Tone, Sprachen, Quote-Handling, Length-Target
   - **Integration Hooks** → Q6s spezifisch benannte Skills + Save-Destination
   - **Edge Cases Section** → DXRs Defaults + die relevanten aus Q7 (Time-Zones, Multi-AM, VIP-Tier, Compliance-Mask, Never-include-Rules)
   - **Demo Mode** → Konvention beibehalten; Update der Fixtures auf eigene Customer-Beispiele vorschlagen
   - **Customize-Footer** → updated, damit klar ist, dass das jetzt ihre customized Version ist

2. **Output die volle SKILL.md als einen einzelnen Markdown-Code-Block**, damit der User 1:1 auf die Disk kopieren kann.

3. **Beende mit dieser Instruction:**
   > Speicher als `~/.claude/skills/call-context-pack/SKILL.md` (oder dein Skills-Folder-Path). Restart Claude Code. Trigger es vor deinem nächsten Sales-/Customer-Call. Wenn der erste Brief im Tone daneben ist oder eine Section fehlt, komm zurück und justier.

**Halte die Bones des Skills intakt:** 5+ Sections (per Q4), 1-Pager-Brief-Target, 60-Sekunden-Read-Goal, "no preamble"-Rule, Demo-Mode-Fallback, Edge-Case-Discipline, Success-Metrics-Framework, Anti-Patterns. Die Agentur behält das *Was* und *Wie*; nur das *Wer, Wo, Voice, Integrations* ändert sich.

**Starte jetzt mit Q1.**
