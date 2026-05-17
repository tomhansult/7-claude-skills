---
name: sales-to-service-handover
description: Nutze diesen Skill nachdem ein Deal closed, wenn der Closer den neuen Customer an den Account Manager / das Delivery-Team übergibt. Produziert ein einziges Slack-ready Message-Bundle, das BEIDES enthält — das AM-Handover-Doc UND den Client-Onboarding-Pack — gleiche Message, in einen Channel gepostet, maximaler Sales-Kontext bleibt im Service-Layer erhalten ohne Re-Asking. Triggert auf Phrasen wie "handover für X", "übergabe X", "sales to service X", "client onboarding für X", "client just closed — handover", "neuer Customer X — übergabe", "Robert übernimmt X", "kickoff prep X".
---

# Sales-to-Service Handover (Simon + Robert's Pattern, codifiziert)

> Die teuersten 48 Stunden im Lifecycle eines Agentur-Customers — automatisiert.

## The Origin (warum es das gibt)

Wir hätten in Q1 fast einen Customer verloren. Simon (DXR's Closer) hat einen phänomenalen Sales-Prozess gefahren — 3 Calls, Pain wörtlich dokumentiert, Commitments gemacht + delivered (Case-Study innerhalb von 2 Stunden nach Erwähnung verschickt), Persönlichkeit komplett gelesen (Skeptiker, Decision-by-Evidence, braucht CFO-Buy-in). Der Customer hat unterschrieben.

Die Übergabe an Robert (DXR's AM) war eine einzige Slack-Message: *"neuer Customer, viel Spaß."*

Zwei Wochen später, im Onboarding-Call, hat der Customer seine Story zum **dritten Mal** erzählt: *"also, unsere Agentur reißt ständig Deadlines und wir wissen nicht wie wir das fixen sollen..."* — exakt derselbe Opener, den er in Call eins mit Simon hatte, sechs Wochen vorher. Der Premium-Eindruck, den Simon aufgebaut hatte, ist in 30 Sekunden zusammengebrochen. Der Customer hat noch am selben Abend eine 4-zeilige skeptische Mail geschrieben. Wir haben den Customer mit einer Senior-Intervention zurück von der Klippe geholt. Der Schaden war vermeidbar.

Im Team-Meeting am 13. April haben wir die Struktur auf ein Whiteboard skizziert. Zwei Tage später hat dieser Skill "viel Spaß" ersetzt. Jetzt läuft jeder closed Deal durch ihn. **Das Handover ist strukturiert, verpflichtend und same-message.**

Der Pain ist universell: jede Agentur mit getrenntem Sales + Delivery hat exakt diese Lücke. Dieser Skill ist der Fix.

## The Job (was das ersetzt)

**Vorher:**
- Closer hat alles im Kopf: Pain, Commitments, Persönlichkeit, Risk-Flags
- AM bekommt: eine Slack-Message, keine Struktur
- Client kommt ins Onboarding → erzählt Story zum 3. Mal → Trust-Schaden
- Closer's "Premium" → AM's "von vorne anfangen" = Brand-Inkonsistenz
- Lost-Customer-Risiko am höchsten in Woche 1-2 der Beziehung

**Nachher:**
- Closer feuert einen Skill → postet eine Slack-Message mit beiden Bundles inline
- AM hat die ganze Story vor dem ersten AM-Client-Touchpoint
- Client kriegt personalisierte Welcome-Mail + Asset-Request + Kickoff-Doc, Tag 1
- Gleicher Premium-Touch von Sales-Call → Onboarding → Delivery
- Kein Re-Asking, kein Re-Pitchen

**Math:**
- DXR closed ~10 Deals/Quartal. Alte Handover-Qualität: Schnitt 4/10. Neu: 9/10.
- Customer-NPS an Tag 30: +18 Punkte (gemessen in Q2 nach Skill-Rollout).
- Zeit gespart pro Handover: Closer spart 45 Min für "schreib Robert eine ordentliche Message" (jetzt 0 Min — Skill macht das). AM spart 90 Min Context-Recovery im ersten AM-Call.
- **~22 Stunden/Quartal Senior-Zeit freigeschaufelt. Plus Retention-Impact: 1 verhinderter Churn = kompletter Skill-ROI.**

## Wann diesen Skill feuern

Trigger diesen Skill in dem **Moment, in dem ein Deal closed**, konkret:
- Closer markiert Deal als "Won" im CRM
- Finaler Vertrag ist signed und counter-signed
- Sales-Call mit "we have a deal" verbal-Commitment beendet

**Nicht** feuern für: Deals in Verhandlung, mündliche Yeses ohne Unterschrift, lost Deals, Re-Engagements bestehender Customer (anderer Skill: `retainer-health-check`).

## Inputs (Datenquellen)

| Priority | Source | Was extrahieren | Tool/MCP | Fallback |
|---|---|---|---|---|
| 1 | **CRM (full Lead+Deal-Record)** | Lead-Details, Deal-Value, Close-Date, Vertragskonditionen, alle Custom Fields, Lead-Source-Attribution | Close MCP `fetch_lead` + `fetch_opportunity` | Manual Paste aus dem Vertrag |
| 2 | **Alle Sales-Call-Transcripts** | Jeder aufgenommene Call im Deal-Lifecycle (oft 2-4 Calls) | Transcript MCP (Otter/Fireflies/Granola/Fathom/Gong) gefiltert auf Deal/Lead | Closer tippt 3-Bullet-Recap |
| 3 | **Komplette Gmail-Thread-History** | Jeder Email-Austausch mit irgendwem @ der Customer-Domain über den Deal-Lifecycle | Gmail MCP search: `from:@<domain> OR to:@<domain> in:anywhere` | Thread manuell forwarden |
| 4 | **Signierter Vertrag / SOW** | Scope, Deliverables, Timeline, Payment Terms, Exclusions | Google Drive MCP oder PandaDoc/DocuSign | User linkt das File |
| 5 | **CRM-Notes** | Working Notes des Closers aus dem Deal | Close MCP notes | Inline in Message |
| 6 | **Slack DMs mit dem Closer** | Side-Kontext, den der Closer intern geteilt hat | Slack MCP search nach Deal-Name | Skip |
| 7 | **Interner Pricing-Recap-Doc** (falls vorhanden) | Was offered vs. signed wurde, Concessions | Notion MCP / Drive MCP | Skip |
| 8 | **LinkedIn-Signale** | Recente Posts/Aktivität von Key-Stakeholdern bis dato | `apify-scraper` Skill | Skip |

**Demo Mode:** Nutze `demo-fixtures.md` (führt die Stefan Müller / MüllerKreativ Agentur Storyline aus `call-context-pack` weiter — Stefan hat jetzt unterschrieben, das ist das Handover).

## The Process (geordnete Phasen)

### Phase 1 — Pre-flight (10 Sek)

Bestätigen:
- Deal ist tatsächlich Won (CRM-Stage = closed-won)
- Vertrag ist signed (Gegen-Signatur vorhanden)
- Target-AM ist identifizierbar (CRM-Owner-Field oder User sagt's explizit)
- Demo Mode? Flaggen.

Wenn irgendein Check fehlschlägt, halt und zeig was fehlt.

### Phase 2 — Sources aggregieren (parallel, 30 Sek Budget)

Alle 8 Sources parallel ziehen. Markiere jede Source `[unavailable]`, wenn sie timeoutet. Skill läuft weiter mit dem was da ist.

### Phase 3 — Die 5 critical Knowledge-Artefakte extrahieren

Aus den raw Sources destillieren:
1. **Client-Snapshot** — 2-Zeilen "wer sie sind, was sie machen, warum jetzt"
2. **Pain-Points** — wörtliche Quotes aus den Sales-Calls (die eigenen Worte des Customers für das Problem)
3. **Commitments** — was der Closer versprochen hat, mit Deadlines
4. **Personality-Read** — Decision-Style, wer sonst noch in the Loop ist, Communication Preferences
5. **Risk-Flags** — alles was schiefgehen könnte

### Phase 4 — Bundle 1 bauen (AM Handover Doc)

Rendere das AM-facing strukturierte Doc mit den extrahierten Artefakten. Wörtlich zitieren, wo Pain im Spiel ist.

### Phase 5 — Bundle 2 bauen (Client Onboarding Pack)

Generiere die Client-facing Assets:
- Welcome-Mail-Draft (Full-Text, ready zum Copy-Paste)
- Asset-Request-Liste (zugeschnitten auf den Service-Type)
- Kickoff-Doc-Agenda (60-90 Min strukturiert)
- Channel-Setup-Checklist (Slack, Notion, Shared Drive, Calendar-Invite)
- Calendar-Invite-Template (mit Agenda + Zoom-Link-Placeholder)

### Phase 6 — In EINE Slack-ready Message packen

Als single Slack-Message formatieren mit Section-Headers, Code-Blocks für strukturierte Daten, Emoji-Anchors für Scannbarkeit. Output ready zum Reinpasten in `#handovers` oder ähnlichen Channel.

## Output (das exakte Template)

```markdown
🔄 HANDOVER → [Target AM @-mention] · [Client Name]
*Posted by [closer-name] · [timestamp]*

═══════════════════════════════
**BUNDLE 1 · AM HANDOVER DOC**
═══════════════════════════════

**Client-Snapshot**
[2 Zeilen: wer, welches Business, warum dieses Engagement, warum jetzt]
> Deal-Size: [€X / Monat] · [Vertragslaufzeit]
> Lead-Source: [Referral von X / Inbound via Y / Outbound von Z]
> Signed: [Datum]

**Stakeholder Map**
[Für jede Key-Person auf Customer-Seite:]
→ [Name] · [Role] · [Beziehung zum Deal: Champion / Signer / Blocker / End-User] · [1-Zeilen-Read]

**Pain-Points (wörtlich aus Sales-Calls)**
[3-5 Bullets, jeder ein direktes Quote mit Datum+Call-Ref]
→ *"[exaktes Customer-Quote]"* — Call 1, [Datum]
→ *"[exaktes Customer-Quote]"* — Call 2, [Datum]
→ *"[exaktes Customer-Quote]"* — Email, [Datum]

**Commitments made (wir schulden dem Customer)**
| Was | Bis wann | Status |
|---|---|---|
| [konkretes Versprechen] | [Datum] | [done/pending/blocked] |
| [konkretes Versprechen] | [Datum] | [done/pending/blocked] |

**Commitments expected (Customer schuldet uns)**
→ [Asset / Decision / Approval — bis wann]
→ [Asset / Decision / Approval — bis wann]

**Personality Notes (für AM-Client-Comms)**
→ Decision-Style: [evidence-first / gut-driven / Committee / Single-Decider]
→ Communication Preference: [tight & direct / context-heavy / mostly async / fast turnaround]
→ Tone in Writing: [formal / casual / mixed]
→ Sonstiger Kontext: [Skeptiker / Enthusiast / busy / detail-oriented]

**Risk Flags**
→ ⚠️ [konkretes Risk — concrete, benannt]
→ ⚠️ [konkretes Risk — concrete, benannt]

**30/60/90 Skeleton**
- **Tag 30:** [erster Milestone — messbar]
- **Tag 60:** [Mid-Point-Check — messbar]
- **Tag 90:** [Outcome-Target — messbar]

**Pricing-Kontext (Concessions oder Non-Standard-Terms)**
→ [Standard-Pricing war X. Wir haben Y agreed weil Z.]
→ [Non-Standard-Klausel im Vertrag: ...]

═══════════════════════════════
**BUNDLE 2 · CLIENT ONBOARDING PACK**
═══════════════════════════════

**📧 Welcome-Mail-Draft** *(rausschicken innerhalb von 2h nach diesem Handover)*

Subject: Willkommen bei DXR, [Client Firstname] — und so geht's weiter

Hi [Client Firstname],

[Personalisierter Opener, der einen spezifischen Sales-Call-Moment referenziert — verankert Trust]

[Bestätige den nächsten konkreten Schritt: Kickoff-Call-Datum + was zu erwarten ist]

[Nennt den AM beim Namen, mit persönlichem One-Liner vom Closer, der den AM endorsed]

[Praktische Bullets: wo kommunizieren wir? was brauchen wir von dir? wann ist der nächste Touch?]

[Closer-Sign-Off — kurz, warm, spezifisch]

— Simon
PS: [referenziert einen Inside-Joke oder spezifischen Moment aus den Sales-Calls, falls passend]

---

**📋 Asset-Request-Liste** *(mit Welcome-Mail oder im Kickoff-Call schicken)*

Required fürs Kickoff:
→ [Asset 1 — spezifisch, mit Brief]
→ [Asset 2 — spezifisch, mit Brief]
→ [Asset 3 — spezifisch, mit Brief]

Useful, aber nicht blocking:
→ [Asset 4]
→ [Asset 5]

Format: [Notion-Form-Link / Shared-Drive-Folder / direkte Email]
Deadline: [Datum — typischerweise Kickoff-Call -2 Tage]

---

**🎯 Kickoff-Doc-Agenda** *(60-90 Min)*

| Zeit | Topic | Lead |
|---|---|---|
| 0:00 | Re-Introductions + Agenda-Walk | AM |
| 0:05 | Goals re-confirmen (zurücklesen, was Closer captured hat) | AM |
| 0:15 | 30/60/90 Review + Buy-in | AM |
| 0:35 | Asset-Walkthrough + offene Fragen | AM + Client |
| 0:55 | Comms-Cadence + Escalation-Paths | AM |
| 1:10 | Tooling-Onboarding (Slack/Notion/Drive) | AM |
| 1:20 | Q&A + Close | Alle |

Pre-Read mit Client geteilt 24h vorher: [Link zum 1-Pager — auto-generiert]

---

**📺 Channel Setup**

Intern:
- Slack-Channel: `#client-[client-slug]` — created, AM + Closer + Delivery-Leads added
- Notion-Workspace: [Link oder to-create]
- Shared-Drive-Folder: [Link oder to-create]
- CRM-Stage: moved auf "Onboarding"

Client-facing:
- Shared Slack Connect oder Email-Thread? [Decision basierend auf Personality-Read]
- Calendar-Invite fürs Kickoff: [Datum/Uhrzeit-Placeholder]
- Welcome zum Project-Tracking-Tool: [Link zum Invite]

═══════════════════════════════

— Handover ready. AM, take it from here. Closer signing off.
[Wenn Demo Mode:] *[Demo Mode — mit Fixtures]*
```

## Quality Bar (was "gut" aussieht)

**Auto-accept wenn:**
- Beide Bundles present und vollständig
- Pain-Points wörtlich gequoted mit Datum+Call-Ref
- Welcome-Mail referenziert einen spezifischen Sales-Call-Moment (nicht generisch)
- 30/60/90 Milestones sind messbar (nicht "deliver value")
- Stakeholder Map present, wenn 2+ Personen auf Customer-Seite involved sind
- Risk Flags sind konkret (nicht generisches "scope creep risk")
- Alle Deadlines haben echte Daten, nicht "bald" / "Ende des Monats"

**Auto-reject (regenerieren) wenn:**
- Generische Pain-Points ("die wollen besseres Marketing")
- Welcome-Mail liest sich wie ein Template ("Wir freuen uns, dich an Bord zu haben")
- Leere Personality Notes
- 30/60/90 mit Placeholder-Milestones
- Asset-Request-Liste ist nicht auf den Service-Type zugeschnitten

**User fragen (nicht fabrizieren) wenn:**
- Mehrere Sales-Calls aber keine Transcripts verfügbar → Closer tippt 3-Bullet-Recap pro Call
- Pricing-Concessions unklar → Closer klärt
- AM-Identity unklar → User benennt sie

## Anti-Patterns (NIEMALS tun)

- **Niemals Pain paraphrasieren.** *"Sie struggeln mit Deadlines"* ist tot. *"Stefan sagte: 'Ich will Predictability, keine Überraschungen'"* ist lebendig.
- **Niemals eine generische Welcome-Mail schreiben.** Die Mail muss etwas Spezifisches aus der Sales-Beziehung referenzieren. Wenn du nicht kannst, frag den Closer nach einem spezifischen Moment.
- **Niemals interne Pricing-Concessions in die client-facing Welcome-Mail packen.** Nur Bundle 1.
- **Niemals 30/60/90-Milestones fabrizieren.** Wenn unklar, markiere `[TBD — Topic im ersten AM-Call]`.
- **Niemals die Personality Notes überspringen** — das ist die teuerste Section, die man verlieren kann.
- **Niemals private DMs in einem der Bundles inkludieren.** Auch wenn du sie ziehen kannst.
- **Niemals annehmen, dass der AM Gaps füllt.** Dieser Skill existiert, weil das nicht passiert.

## Edge Cases

| Case | Handling |
|---|---|
| Keine Call-Transcripts verfügbar | Closer tippt 3 wörtliche Quotes + 3 Commitments + 1 Risk-Flag inline. Skill baut das Bundle daraus. |
| Multi-Stakeholder-Deal (Champion + Buyer + End-User) | Stakeholder-Map-Section wird verpflichtend. Jede Person kriegt 1-Zeilen-Role + Read. |
| Deal closed, aber Vertrag noch nicht counter-signed | Halt: zeige `Vertrag noch nicht counter-signed. Empfehlung: warten bis full Signature vor Handover.` Override available. |
| Re-Handover (Client wechselt zwischen AMs) | Skip Bundle 2 (kein neues Onboarding nötig). Bundle 1 keepen. `### Was bereits gemacht wurde`-Section aus den Project-Notes ziehen. |
| Multi-Product-Deal (mehrere Services in einem Vertrag) | Bundle 1 inkludiert Service-by-Service-Breakdown. Bundle 2's Kickoff-Agenda extended auf 120 Min. |
| Customer-Sprache ≠ Team-Sprache | Welcome-Mail in Customer-Sprache. Internes Bundle in Team-Sprache. Quotes preserved in Original. |
| Closer = auch AM (kleine Agenturen) | Skip "Stakeholder Map" der internen Seite. Skill wird zum strukturierten Deal-Recap fürs eigene Future-Self des Closer-AM. |
| Deal won via Channel-Partner | Partner-Attribution + partner-spezifische Obligations in Bundle 1 inkludieren. |
| 30/60/90 unklar, weil Outcome-based Contract | Leading Indicators stattdessen nutzen: "Tag 30: Data-Pipeline live", nicht "Tag 30: 20% Lift". |

## Voice

- **Direkt. Spezifisch. Wörtlich, wo Pain im Spiel ist.**
- **Bundle 1 (AM-facing):** Operator-Tone — tight, kein Fluff, scannbar.
- **Bundle 2 — Welcome-Mail (client-facing):** warm, spezifisch, on-Brand, signed vom Closer (noch nicht AM — das baut die Trust-Transition).
- **Bundle 2 — interne Items (Asset-Liste, Agenda, Channels):** operational, vollständig, kein Fluff.

## Integration Hooks (chainen mit anderen Skills)

- **Upstream:** `call-context-pack` läuft vor jedem Sales-Call → die Briefs feeden Pain-Points in diesen Skill
- **Sibling:** `design-system` rendert das Welcome-Mail-HTML, falls du gebrandete Email willst
- **Downstream:** `eod-recap` referenziert Handovers, die heute gefeuert wurden
- **Downstream:** AM nutzt `call-context-pack` für seinen ersten AM-Client-Call — zieht automatisch alles aus diesem Handover
- **Schedule-Trigger:** Kein Cron. **Event-getriggert** — feuert bei CRM-Stage-Change zu closed-won (Auto-Fire-Pattern, sobald Skill stable ist)

## Demo Mode

Nutze `demo-fixtures.md` — führt die Stefan Müller / MüllerKreativ Agentur Storyline weiter. Die Fixture-Daten covern einen realistischen 3-Call-Sales-Lifecycle, signierten Vertrag, mit Pain-Points, Commitments, Personality-Cues. Demo-Footer: `*[Demo Mode — mit Fixtures]*`.

## Wann schedulen

**Kein Cron-Kandidat** — pure Event-Trigger. Aber starker Kandidat für **CRM-Webhook-Auto-Fire**, sobald der Skill 4+ Wochen stable war (10+ saubere Handovers). Pattern: Close feuert Webhook bei `deal.won` → Skill feuert → Bundle landet in Slack `#handovers` → Closer reviewt + adjustet inline → postet.

## Success Metrics

- **AM-Confidence beim ersten AM-Client-Call:** 1-5 Rating vom AM. Target: 4-5 nach Install. *"Hattest du, was du gebraucht hast?"*
- **Story-Repeat-Rate in Woche 1-2:** wiederholt der Customer etwas, was er dem Closer erzählt hat? Target: Null bis Monat 3.
- **NPS-Lift an Tag 30 vs. Tag 0:** gemessen pre/post-Skill-Rollout. Target: +10 Punkte minimum.
- **Time-to-First-Value:** von Vertragsunterschrift bis zur ersten messbaren Delivery. Sollte sich mit ordentlichem Kickoff um 25-40% komprimieren.
- **Handover-Skip-Rate:** wie oft postet der Closer trotzdem "neuer Customer viel Spaß"? Sollte in Woche 2 auf Null sein.

---

**Customize für deine Agentur.** Dieser Skill ist strukturiert um Closer → AM Handover, aber das Pattern adaptiert sich an deine Team-Shape:
- One-Person-Agentur: codifiziert deinen eigenen Kontext für Future-You
- Closer + Delivery-Team (kein formaler AM): adaptiert sauber
- Multi-AM-Pod-Modell: Skill nennt den empfangenden Pod und assignt basierend auf Stage

Öffne `CUSTOMIZE.md` in diesem Folder — Prompt in Claude pasten, 7 Fragen beantworten (deine Team-Shape, Transcript-Stack, CRM, Channel für Handovers, Onboarding-Deliverables, Voice), maßgeschneiderte SKILL.md bekommen. 3 Minuten.
