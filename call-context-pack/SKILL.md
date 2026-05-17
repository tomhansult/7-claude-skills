---
name: call-context-pack
description: Nutze diesen Skill vor jedem Sales-Call, Customer-Call, Partner-Call, Investor-Call oder Kandidaten-Interview. Zieht Lead-Historie, CRM-Aktivität, aktuelle Email-Threads, frühere Call-Notes, Kalender-Kontext und alle erfassten Personality-Signale in einen taktischen 1-Pager-Brief, der in 60 Sekunden lesbar ist. Triggert auf Phrasen wie "call prep für X", "bereite mich auf den Call mit X vor", "bereite mich auf den call mit X vor", "context für X", "1-pager für mein 14 Uhr meeting", "wer ist X nochmal", "gib mir alles zu X vor dem Call", "call context für X".
---

# Call Context Pack (Roberts Pre-Read, codifiziert)

> Premium-Prep für jeden Call. A-Tier oder C-Tier — gleiche Tiefe, gleiche Minute.

## The Origin (warum es das gibt)

Robert (DXR Account Manager) macht im Schnitt 8 Calls pro Tag. Der ideale Pre-Read sind 15 Minuten pro Call: durch Close scrollen, Deal finden, letzte Aktivität lesen, Gmail nach Thread durchsuchen, die letzten Call-Notes finden, LinkedIn auf Updates checken, mental Anchor-Points durchgehen. **8 × 15 = 2 Stunden Prep, jeden einzelnen Tag.** Er hatte sie fast nie.

Was stattdessen passiert ist: er ist kalt in die Calls gegangen. Der Customer sagte *"so wie wir letztens besprochen haben"* — und er musste so tun, als ob er sich erinnert. Zwei Calls weiter haben Customers angefangen, sich zu wiederholen: *"wie ich im ersten Call schon gesagt habe..."* — zum dritten Mal dieselbe Story erzählt. Der Premium-Eindruck, den Simon (DXR's Closer) aufgebaut hatte, ist in Woche 2 des Customer-Lifecycles kollabiert. Wir haben den wahrgenommenen A-Tier-Service verloren.

Robert hat sein ideales Pre-Read-Pattern an einem Freitag aufgeschrieben. Wir haben es am Montag in einen Skill gegossen. Jetzt bekommt jeder Call den vollen 15-Min-Pre-Read — in 60 Sekunden Lesezeit, on demand, jedes Mal, von jedem AM. **Gleicher Premium-Prep für den C-Tier-Lead Freitag 16 Uhr wie für den A-Tier-Prospect Montag 10 Uhr.**

## The Job (was das ersetzt)

**Vor diesem Skill:**
- 8 Calls/Tag × 15 Min idealer Prep = **2 Stunden/Tag** Context-Scrolling (oft übersprungen → Customer merkt es)
- Tribal Knowledge pro AM (Roberts Prep ≠ Lenas Prep ≠ Prep vom Neuen)
- Customers wiederholen ihre Story → Trust-Schaden kumuliert leise
- Cold-Call-Energy: AM geht defensiv rein, Customer führt den Call

**Nach diesem Skill:**
- 8 × 60 Sek = **8 Minuten/Tag** strukturierter Pre-Read (immer erledigt)
- Gleicher Premium-Prep, egal wer der AM ist
- Customer fühlt sich erinnert → Trust kumuliert leise in die andere Richtung
- Warm-Call-Energy: AM geht mit Anchors rein, treibt die Agenda

**Math:** 2h/Tag − 8 Min/Tag ≈ **1h 52 Min/Tag** zurückgewonnen × 5 Tage × 50 Wochen = **~470 Stunden/Jahr ≈ ¼ FTE freigespielt** — pro AM. Der Skill zahlt sich in Woche 1 selbst ab.

## Wann der Skill feuert

Trigger diesen Skill immer wenn:
- Der User einen anstehenden Call mit Lead-/Customer-Namen erwähnt
- Der User seinen Kalender öffnet und sagt "prep mich für heute" (Multi-Call-Mode — einmal pro Meeting feuern)
- 30-60 Min vor einem geplanten Call (wenn time-aware MCP-Zugriff vorhanden)
- Nach einem No-Show oder Reschedule, vor dem neu angesetzten Call (Historie zählt)

**Nicht** feuern für: interne Team-Standups, lockere Coffee-Chats mit Freunden, Calendar-Hold-Blocks.

## Inputs (Datenquellen)

| Priorität | Quelle | Was ziehen | Tool/MCP | Fallback wenn fehlt |
|---|---|---|---|---|
| 1 | **CRM (Lead-Record)** | Lead-Name, Company, Rolle, Source, Deal-Stage, Deal-Size, Owner, Custom Fields | Close MCP (`fetch_lead`), HubSpot, Pipedrive | Suche nach Company-Domain in Emails |
| 2 | **CRM (Activity-Log)** | Jeder Touchpoint in den letzten 90 Tagen: Calls, Emails, Notes, Stage-Changes, Opportunities | Close MCP (`activity_search` gefiltert auf lead_id), HubSpot-Activities | Gmail-Suche nach Domain |
| 3 | **Email-Threads** | Letzte 5 Threads mit irgendwem @ Company-Domain, voll gequotet | Gmail MCP-Suche: `from:@<domain> OR to:@<domain> newer_than:90d` | Manuell paste |
| 4 | **Frühere Call-Transkripte** | Otter/Fireflies/Tactiq-Logs für jeden früheren Call mit diesem Lead | Transcript MCP-Suche per Teilnehmer-Email | Letzte Activity-Note im CRM |
| 5 | **Calendar-Context** | Das spezifische Event, das diesen Prep triggert (Zeit, Titel, Attendees, Description, Zoom-/Meet-Link) | Google Calendar MCP | User nennt Event manuell |
| 6 | **LinkedIn-Signale** | Aktuelle Posts vom Lead in den letzten 30 Tagen (wenn Scraping erlaubt) | apify-scraper Skill | Skip — im Brief vermerken |
| 7 | **Customer-KPIs** (nur Bestandskunden-Calls) | Aktuelle Kampagnen-/Projekt-Performance — Anomalien in den letzten 7 Tagen | Welcher Analytics-MCP/Dashboard auch immer angeschlossen | Skip wenn nicht connected |
| 8 | **Interne Notes** | Notion-/Obsidian-/Coda-Seiten, die den Lead erwähnen | Notion MCP-Suche | Vault-Suche wenn lokal |

**Demo-Mode (keine MCPs):** Nutze `demo-fixtures.md` — zieht ein realistisches Stefan Müller / MüllerKreativ Agentur Szenario. Mache den Demo-State sichtbar: `[Demo mode — using fixtures]` Footer-Zeile.

## The Process (geordnete Phasen)

### Phase 1 — Lead disambiguieren (5 Sek)

User sagt *"prep mich für den Call mit Stefan"*. Suche CRM nach Vornamen. Wenn >1 Match:
- Zeige bis zu 3 Kandidaten mit Company + Last-Touch-Datum
- Stelle genau **eine** Klärungsfrage: *"Stefan Müller (MüllerKreativ, last touch Mo) oder Stefan Bauer (Acme, last touch vor 3 Wochen)?"*
- Niemals mit dem falschen Stefan weitermachen.

### Phase 2 — Quellen aggregieren (parallel)

Feuere CRM-Lookup + Email-Suche + Transcript-Suche + Calendar-Lookup gleichzeitig. Nicht serialisieren. Zeitbudget: max 20 Sekunden für die Aggregation. Wenn eine Quelle timeoutet, als `[unavailable]` markieren und weitermachen.

### Phase 3 — Die 5 Sections synthetisieren

Konvertiere Rohdaten ins Output-Template (unten). Wende diese Synthese-Regeln an:
- **Quote, nicht paraphrasieren** beim Erfassen von Pain (der AM braucht die exakten Worte des Customers)
- **Komprimieren, nicht polstern** in "Was zuletzt" (eine Zeile, nicht drei)
- **Taktisch, nicht erschöpfend** in Anchor-Points (max 3, schärfster zuerst)
- **Ehrlich bei Lücken** ("Personality unklar — Erstkontakt" schlägt erfundene Einschätzung)

### Phase 4 — Output + Sign-off

Render den Brief. Beende mit `— Brief ready. Go in.`. Nicht erzählen ("Ich habe X aus Y gezogen"). Kein Preamble.

## Output (das exakte Template)

```markdown
## Wer: [Lead Name] · [Rolle] @ [Company]

[2-3 Satz Summary: wer sie sind, warum sie in der Pipeline sind, welche Stage. Quote die Source des Leads — Referral von X, Inbound via Y, Outbound von Z. Deal-Size + Owner zeigen, wenn bestehende Pipeline.]

---

### 1. Was zuletzt

**[Datum] · [Kanal — Call/Email/Slack/Event]**
[One-Liner-Outcome des letzten Touchpoints. Wenn ein Commitment von einer Seite gemacht wurde, benennen.]

[Wenn ein früherer Call existiert, zweite Zeile:]
**[Früheres Datum] · [Kanal]**
[One-Liner-Outcome.]

### 2. Offene Threads

[Bullets, max 5. Jeder: was offen ist, wer wem was schuldet, seit wann.]
→ [Spezifischer Thread — quote die exakte Phrase wo möglich: "du hast am 4. Mai gesagt 'wir müssten erst die Case-Study sehen' — noch nicht geschickt"]
→ [Anderer Thread]
→ [Anderer Thread]

### 3. Anchor-Points für heute

[Max 3 Bullets. Taktisch. Jeder: was ansprechen, was vermeiden, was das hier voranbringen würde.]
→ **Open with:** [die spezifische Referenz, die Trust verdient — vergangenes Commitment, früherer Gesprächspunkt, beobachtbares Detail aus ihrem LinkedIn]
→ **Avoid:** [Topic, das eine Falle ist — Preis zu früh, Competitor-Erwähnung, irgendwas, wo sie früher pushback gegeben haben]
→ **Move forward by:** [der konkrete Ask oder Next-Step, den du aus diesem Call willst]

### 4. Personality / Communication-Style

[1-2 Zeilen. Wie sie kommunizieren. Hedgend oder direkt? Decision-Maker oder Filter? Tonalität in Writing? Wenn unklar, sag's.]

### 5. Risk Flags (optional — nur wenn real)

[Bullets, nur einschließen wenn echte Signale da sind.]
→ [Risk: z.B. "Letzte Email hatte kühleren Ton — möglicherweise Vorbehalt wegen Pricing"]
→ [Risk: z.B. "CFO im letzten Thread cc'd — Kaufprozess wahrscheinlich Committee, nicht Single-Decider"]

---

— Brief ready. Go in.
[Wenn Demo-Mode:] [Demo mode — using fixtures]
```

## Quality Bar (wie "gut" aussieht)

**Brief auto-akzeptieren wenn:**
- Alle 5 Sections vorhanden (Risk Flags optional)
- Wer-Section nennt Rolle + Company + Lead-Source explizit
- "Was zuletzt" zitiert ein spezifisches Datum + Kanal
- "Offene Threads" enthält mindestens ein wörtliches Quote aus Email/Notes
- "Anchor-Points" sind taktisch, nicht generisch (`"Open with their last-week launch"` ✓ · `"Build rapport"` ✗)
- Gesamtlänge: passt auf einen Screen, lesbar in 60 Sek

**Auto-rejecten (regenerieren) wenn:**
- Irgendeine Section ist eine einzelne Zeile Fluff
- Generische Phrasen wie "build rapport", "discuss next steps", "see if there's fit"
- Keine spezifischen Quotes irgendwo
- Halluzinierte Commitment-Daten oder Namen, die nicht in den Source-Daten sind

**User fragen (nicht erfinden) wenn:**
- Lead-Disambiguierung nötig (Phase 1)
- Last-Touch-Source widersprüchlich (CRM sagt X, Email sagt Y — Konflikt zeigen, User entscheiden lassen)
- Calendar-Event-Titel ist mehrdeutig (z.B. "Quick chat" — fragen worum's geht)

## Anti-Patterns (NIEMALS tun)

- **Niemals Pain paraphrasieren.** Wenn der Customer gesagt hat *"meine Agentur verpasst ständig Deadlines"*, schreib das, gequotet, nicht *"Customer hat Timeline-Bedenken"*. Die Wortwahl zählt — für Trust, für Verhandlung, für Memory.
- **Niemals erfinden.** Wenn du keine Last-Call-Notes hast, sag *"Keine früheren Call-Notes geloggt"*. Nicht halluzinieren.
- **Niemals einen 3-Seiten-Brief schreiben.** Diesen Skill gibt's, weil 15 Min Prep nicht passieren. Ein 3-Seiten-Brief passiert auch nicht. Bleib knapp.
- **Niemals mit Personality starten.** Das ist Section 4 aus gutem Grund. Der AM braucht die Facts zuerst, die Einschätzung danach.
- **Niemals Passwörter, Payment-Info, private DMs oder irgendwas einschließen, das nicht aus 1:1-Channels raus sollte.** Auch wenn es in der Quelle steht.
- **Niemals moralisieren.** Kein *"du solltest beim nächsten Mal früher nachfassen"*. Brief den Call, Ende.

## Edge Cases

| Case | Handling |
|---|---|
| Lead nicht im CRM gefunden | Return: `Kein Lead matching "<name>" im CRM. Closest matches: <Liste 3 mit Last-Touch-Datum>.` Nicht erfinden. |
| Kein früherer Touchpoint überhaupt (erster Call ever) | Skip "Was zuletzt", state: `Erstkontakt — kein früherer Thread.` Wer + Anchor-Points stark nutzen. |
| Leerer Thread (One-Touch-Lead) | Skip "Offene Threads" sauber: `Keine offenen Threads — frische Slate.` |
| CRM und Email widersprechen sich | Als Konflikt in Anchor-Points zeigen: `Heads-up: CRM-Stage sagt "Proposal Sent" (4. Mai), aber kein Proposal im Gmail-Thread. Mit Closer vor dem Call abklären.` |
| Multi-Stakeholder-Call (3+ Attendees von ihrer Seite) | Mini-Stakeholder-Map oben in Section 1 hinzufügen: jeder Name, Rolle, Beziehung zum Deal in je 1 Zeile. |
| Reschedule eines bereits geprepteten Calls | Wenn der Brief <24h alt ist, nur Delta zeigen: *"Gleicher Context wie Mo-Prep + dieses neue Event: <neues Ding>"*. |
| Company des Leads kürzlich in den News (Acquisition, Layoffs, Funding) | `### News` Micro-Section unter Wer hinzufügen. Eine Zeile. Source zitieren. |
| Sprach-Mismatch (Lead schreibt EN, AM spricht DE) | Brief in der User-Vorzugssprache, aber Austausch in Originalsprache quoten. |
| Cold Prospect mit A-Tier ICP-Fit | `### ICP-Fit` Micro-Section hinzufügen. Fit quantifizieren (Company-Size, Vertical, Signal). |

## Voice

- **Taktisch.** Keine Fluff-Phrasen ("touch base", "circle back", "synergize").
- **Spezifisch.** Namen, Daten, Beträge, exakte Phrasen.
- **EN/DE-Mix natürlich** wenn der User in mixed-Language-Env arbeitet. Match seine Daily-Note-Voice (`10_brand/voice.md` wenn verfügbar).
- **Verbatim für Pain Points.** Quote den Customer.
- **Past Tense für Facts** (Was zuletzt), **Future Tense für Taktik** (Anchor-Points).

## Integration Hooks (mit anderen Skills chainen)

- **Upstream:** Wird vom morgendlichen `daily-brief` Skill gefeuert (auto-runs call-context-pack für jedes Meeting heute)
- **Downstream:** Output feedet `sales-to-service-handover` wenn der Call der Closing-Call ist → Handover-Doc zieht automatisch Anchor-Points + Risk Flags
- **Sibling:** `apify-scraper` für LinkedIn-Signal-Pull wenn der Lead publicly aktiv ist
- **Schedule-Pair:** `eod-recap` referenziert welche Call-Briefs heute gefeuert haben + Outcome

## Demo Mode

Wenn keine CRM-/Gmail-/Cal-MCPs connected, nutze `demo-fixtures.md` (Stefan Müller / MüllerKreativ Agentur Storyline — läuft weiter in `sales-to-service-handover` Demo). Brief inkludiert den Footer `[Demo mode — using fixtures]`, damit sichtbar Fake-Daten. Production-Mode-Briefs haben diesen Footer nicht.

## Wann schedulen

**Kein Cron-Kandidat** — dieser Skill ist event-getriggert (Calls sind nicht periodisch). Aber **starker Kandidat für Auto-Fire gechaint aus `daily-brief`**: sobald der Daily-Brief die Tagesübersicht generiert, feuer call-context-pack einmal pro nicht-internem Meeting im Tag. Total Morgen-Runtime: 8 Calls × 60 Sek = 8 Minuten. User liest Briefs beim Kaffee. Wenn der erste Call startet, sind alle 8 in seiner Daily-Note gestapelt.

## Success Metrics

Track diese um zu wissen, ob's wirkt:
- **Time-to-Prep:** Target < 60 Sek pro Call-Brief. Wenn > 90 Sek, MCP-Latency-Issue.
- **Customer Story-Repeat Rate:** in 30-Tage rollendem Fenster, wie oft sagt ein Customer "wie ich schon erwähnt habe" / "wie ich schon erwähnte"? Sollte nach Install Richtung Null tendieren.
- **AM Confidence Score:** wöchentliches 1-5 Self-Rating vom AM am End-of-Day: "Wie prepped habe ich mich heute gefühlt?". Sollte in 2 Wochen auf 4-5 klettern.
- **Brief-Skip Rate:** wie oft hat der AM den Brief ignoriert und trotzdem manuell geprept? Sollte nahe Null sein. Wenn hoch → Brief wird nicht vertraut; Quality Bar untersuchen.

---

**Customize für deine Agentur.** Dieser Skill shipped in DXR-Voice mit DXR-spezifischen Tools (Close CRM, Gmail, Otter, etc.). Um deinen Stack einzusetzen (HubSpot/Pipedrive/Salesforce, Outlook/Superhuman, Fireflies/Fathom/Gong, Notion/Coda) und die Call-Prep-Patterns deines Teams: öffne `CUSTOMIZE.md` in diesem Ordner. Der Conversation-Starter stellt 7 gezielte Fragen und gibt deine customized SKILL.md raus, ready zum Reinwerfen. Dauert 3 Minuten.
