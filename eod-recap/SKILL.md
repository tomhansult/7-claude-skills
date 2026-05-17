---
name: eod-recap
description: Nutze diesen Skill am Ende des Arbeitstages, um gleichzeitig (a) alles zu dokumentieren, was heute passiert ist, und (b) jedes offene Action-Item, jede Entscheidung, jeden Blocker und die Top-3 für morgen sichtbar zu machen. Zieht den vollen Tageskontext — Roadmap-Fortschritt, Kalender-Events, Meeting-Transkripte, Slack-Messages von/an User, Git-Commits über alle aktiven Repos, Daily-Note-Updates, CRM-Aktivität — und produziert ein strukturiertes Day-Log + Open-Items-Rollover. Optional eine 5-Bullet-Version für Slack-Team-Async-Update. Triggert bei Phrasen wie "eod recap", "tagesabschluss", "end of day", "tag abschließen", "was war heute", "log heute", "open items für morgen", "loop schließen", "heute zusammenfassen".
---

# EoD Recap (Donna's Loop-Closer, codifiziert)

> Heute dokumentieren. Morgen sichtbar machen. Ein Run. Voller Kreis.

## Der Ursprung (warum es das gibt)

Donna (DXRs EA) hat dieses Pattern 6 Wochen manuell gefahren, bevor wir es überhaupt scheduled haben. Jeden Abend: den Tag durchscrollen, festhalten was geshipped wurde, auflisten was offen ist, die Top-3 für morgen vorbereiten. Nicht weil's Spaß gemacht hat — sondern weil **die Alternative schlimmer war**.

Ohne das:
- **Tag's vorbei** → was heute passiert ist, verschwindet buchstäblich. Action-Items aus 4 Kunden-Calls — weg. Entscheidungen mitten im Slack-Thread um 11 Uhr — bis 18 Uhr vergessen.
- **Team fragt "wo stehen wir?"** → keine saubere Antwort. Status-Meetings ziehen sich, weil alle rekonstruieren.
- **Morgen startet kalt** → Kaffee um 8 Uhr, langsames Hochfahren mit Recheck von Dingen, die du gestern schon wusstest, erste echte produktive Minute um 9:30 Uhr.
- **Customer-facing Items rotten** → ein Versprechen aus dem Dienstag-Call, das in keinem Tracking gelandet ist → 5 Tage später eskaliert der Kunde.

Donnas manueller Recap hat das alles gelöst. Aber er hat jeden Abend 20-30 Minuten gekostet. Nach 6 Wochen sauberer Runs haben wir das in einen Skill gegossen. Gleiche 20-30 min Context-Pulling → 60 Sekunden Skill-Run. Wir haben das täglich um 18:00 gescheduled. Jetzt landet der Recap automatisch in der Daily-Note. **Morgen startet warm. Nichts fällt durch.**

Das war der erste DXR-Skill, der auf Cron landete. **42 manuelle Runs, alle Edge-Cases gehandhabt, bevor er automatisch lief.** Diese Disziplin ist der Unterschied zwischen "AI Operator" und "AI Cowboy".

## Der Job (was das ersetzt)

**Vorher:**
- 20-30 min manueller Recap (oft Freitag geskippt → Wochenend-Blur)
- Action-Items verloren zwischen Calls und CRM
- "Wo stehen wir?" braucht Rekonstruktion über mehrere Leute
- Morgen startet mit 30-45 min Context-Rebuilding
- Customer-Commitments rotten

**Nachher:**
- 60-Sek automatisierter Recap, täglich, nie geskippt
- Action-Items atomar gecaptured + Top-3 für morgen generiert
- "Wo stehen wir?" hat ein sauberes tägliches Artefakt zum Zeigen
- Morgen startet warm — du liest den Recap mit Kaffee
- Customer-Commitments tracked und sichtbar

**Math:**
- 20 min/Tag × 5 Tage = **100 min/Woche** manueller Recap → automatisiert auf <5 min inkl. Review
- Plus: Tomorrow-Warm-Start spart **30 min/Tag** = 150 min/Woche → ~5 Std/Woche pro Knowledge-Worker
- Plus: Zero-Drop auf Customer-Commitments = Retention compoundet
- Plus: Team-weites "Wo stehen wir?"-Overhead um 80% reduziert

## Wann diesen Skill feuern

Trigger am Ende des Arbeitstages. Konkret:
- User sagt Varianten von "wrap up", "eod", "end of day", "tagesabschluss"
- User-Kalender zeigt: letztes Meeting gerade beendet
- 30 min nach dem geplanten Workday-Ende, wenn kein manueller Trigger kam (nach Stabilisierung auf Cron)

**Nicht** feuern bei:
- Mid-day "wo bin ich?"-Checks (anderer Skill oder einfach Daily-Note checken)
- Weekly Reviews (anderer Skill: weekly-recap, Freitag)
- Quartals-Reviews (anderer Skill)

## Inputs (Data Sources)

| Source | Was rausziehen | Tool/MCP | Notes |
|---|---|---|---|
| **Roadmap** (Notion/Linear/`ROADMAP.md`) | Heute angefasste Items, Progress moved, abgeschlossene Items | Notion MCP / Linear MCP / file-read | Filter via `updated_today` oder Activity |
| **Calendar** | Jedes Meeting, das heute lief (nicht nur geplant) | Google Cal MCP / Outlook MCP | Cross-check mit Transkripten, ob das Meeting wirklich stattfand |
| **Meeting-Transkripte** | Action-Items an User zugewiesen, gemachte Commitments, gefallene Entscheidungen | Otter/Fireflies/Tactiq/Granola/Fathom/Gong MCP | Filter auf heutiges Datum |
| **Slack** (oder Teams) | Vom User gesendete Messages, @-Mentions an User, Key-Threads mit Beteiligung | Slack MCP | DM-Exclusion — nur public/channel Content für Share |
| **Git-Commits** | Was heute über aktive Repos geshipped wurde | GitHub/GitLab MCP oder lokales Git | Alle Repos mit User-Activity |
| **Daily-Note** (Obsidian/Notion) | Was der User heute manuell geloggt hat | File-read oder Notion MCP | Eigene Notes = höchste Priorität als Signal |
| **CRM-Aktivität** | Heute angefasste Deals, Stage-Changes, Customer-Touchpoints | Close MCP / HubSpot MCP | Optional — ergänzt Customer-Kontext |
| **Open Tasks / Inbox** | Was nicht geschlossen wurde | Task MCP oder Inbox-File | Für Section 2 Rollover |

**Demo Mode:** Nutze `demo-fixtures.md` für eine repräsentative Day-Summary.

## Der Prozess (geordnete Phasen)

### Phase 1 — Bestätigen, dass es wirklich End-of-Day ist (5 Sek)

- Aktuelle Zeit gegen User-Workday-End checken (Default 18:00)
- Wenn deutlich vor Workday-End: bei User rückfragen *"Es ist erst 14:30 — EoD Recap jetzt feuern oder warten?"*
- Wenn deutlich danach: einfach durchziehen (verpasste Recaps nachholen)

### Phase 2 — Alle Sources aggregieren (parallel, 20-40 Sek Budget)

Alle 8 Sources concurrent ziehen. `[unavailable]` markieren, wenn eine Source ein Timeout hat. Skill läuft mit dem, was da ist, weiter.

### Phase 3 — "Was ist passiert" von "Was ist offen" trennen

Das ist der kritische Synthese-Schritt. Jeder Input wird klassifiziert:

| Input | Geht in Section 1 (Log), wenn... | Geht in Section 2 (Open), wenn... |
|---|---|---|
| Meeting | Es lief | Action-Items unresolved |
| Commit | Er wurde gemacht | (Commits gehen nicht in Section 2) |
| Decision | Sie wurde getroffen | Sie wurde aufgeworfen, aber nicht entschieden |
| Customer Touch | Hat stattgefunden | Promise noch offen |
| Slack-Thread | Highlight-würdig (Wins, Callouts) | Offene Frage ohne Antwort |
| Roadmap-Item | Forward bewegt | Stuck oder Blocked |

### Phase 4 — Top-3 für morgen ableiten

Kombinieren:
- Action-Items aus heutigen Calls (höchstes Urgency-Weight)
- Morgen-Kalender (anchored Items)
- Roadmap-Prioritäten (strategische Items)
- Jegliches explizite "Morgen muss ich..." aus der Daily-Note

Die 3 wichtigsten picken. Striktes Count of 3. Wenn alles Emergency ist, ist nichts davon eine.

### Phase 5 — Das Zwei-Sektionen-Dokument rendern

Output im strukturierten Template (siehe unten). An den Daily-Note-Storage-Pfad anhängen, wenn konfiguriert.

### Phase 6 — Optional: Slack-shareable Version rendern

Wenn User `+slack version` oder `+team` Flag setzt, zusätzlich eine tight 5-Bullet-Version ausgeben mit:
- 3 geshippte Wins (aus Section 1)
- 1 offene Frage oder Eskalation (aus Section 2)
- 1 Callout/Thanks (Recognition)

Private/sensitive Inhalte strippen. Keine DM-Auszüge. Keine Kundennamen, wenn der Kunde nicht zugestimmt hat.

### Phase 7 — Loop schließen

File speichern. Completion bestätigen. Single Line:
`— EoD logged. Bis morgen.`

## Output (das exakte Template)

```markdown
## 📅 [Datum] · Day Log

### Shipped
[Bullets: was sich heute wirklich bewegt hat. Code gemerged, Content veröffentlicht, Entscheidungen getroffen, Deals advanced, Feuer gelöscht.]
→ [Konkrete Sache — messbar wenn möglich]
→ [Konkrete Sache]

### Meetings ([N] heute)
[Für jeden Call:]
→ **[Zeit] · [Counterpart/Topic]** — [1-Zeilen-Outcome] · [N Action-Items unten captured]

### Decisions
[Bullets: alles, was der User heute entschieden hat, technisch oder business. Konkret.]
→ [Decision — was wurde entschieden + warum, in 1 Zeile]

### Slack-Highlights
[1-3 Quotes, die rauszuholen sich lohnt — Wins, Customer-Love, scharfe Callouts. Skip wenn nichts rausholenswert.]
→ *"[verbatim Quote]"* — [Channel/Person, Kontext]

### Customer Touches *(wenn CRM connected)*
→ [Lead/Customer Name] — [Touchpoint-Typ, Outcome]

---

## 🔄 Open · Carry to Tomorrow

### Action Items (aus heutigen Calls/Threads)
[Unresolved Commitments, die User heute gemacht hat. Jeweils: was + bis wann.]
→ [Action — bis Deadline]

### Decisions Pending
[Sachen, die User heute geflaggt, aber nicht entschieden hat. Jeweils: was muss entschieden werden + was blockiert.]
→ [Decision pending — was + was blockiert]

### Stuck / Blocked
[Items, die auf jemand anderen warten. Jeweils: wer, was, seit wann.]
→ [Wartet auf [Person/Team] für [Sache] seit [Datum] — [Implication]]

### Top-3 für morgen
[Abgeleitet aus Action-Items, Morgen-Kalender, Roadmap-Prioritäten. Strikt 3.]
1. [Wichtigstes — konkret, spezifisch]
2. [Zweites — konkret, spezifisch]
3. [Drittes — konkret, spezifisch]

---

— EoD logged. Bis morgen.

*[Gespeichert nach <path>] · [Slack-Version: ✓ gepostet in <channel> | ✗ nicht angefragt]*
*[Demo Mode — nutzt Fixtures]* (nur bei Demo)
```

### Optionale Slack-Version (separater Output bei `+slack`-Flag)

```
📅 EoD · [Datum]

✅ Heute:
→ [Win 1]
→ [Win 2]
→ [Win 3]

❓ Offene Frage ans Team:
→ [Die eine Sache, die async raised werden sollte]

🙌 Shoutout:
→ [Recognition — konkrete Person + konkreter Beitrag]

Top-3 für morgen in der Daily-Note. — [Name]
```

## Quality Bar (wie "gut" aussieht)

**Auto-Accept wenn:**
- Beide Sections (Log + Open) vorhanden und gefüllt
- Meetings-Section nennt Counterparts + 1-Zeilen-Outcomes (nicht nur "hatte einen Call")
- Action-Items haben echte Deadlines (Datum oder "morgen", nicht "bald")
- Top-3 für morgen sind exakt 3 Items
- Decisions-Section captured das *warum*, nicht nur das *was*
- Output gespeichert nach konfiguriertem Pfad

**Auto-Reject (regenerieren) wenn:**
- Top-3 für morgen hat 5 Items ("alles ist kritisch")
- Action-Items ohne Deadlines
- Meetings nur als Count ("hatte 4 Meetings")
- Slack-Version enthält private DMs oder unbestätigte Customer-Namen

**User fragen wenn:**
- Konfliktäre Daten (Slack sagt Deal closed, CRM nicht) — Konflikt sichtbar machen, User entscheiden lassen
- Tag verdächtig leer (keine Commits, keine Meetings, keine Slack-Aktivität) — bestätigen, dass es der richtige Tag oder ein Workday ist
- "+slack version" angefragt, aber Slack-Channel unklar — welcher Channel?

## Anti-Patterns (NIE machen)

- **Niemals fabrizieren.** Wenn eine Source leer ist, sag das. Nicht mit erfundener Aktivität padden.
- **Niemals private DMs in die Slack-shareable Version aufnehmen.**
- **Niemals moralisieren.** Kein *"du hättest mit X nachfassen sollen"*. Logge was passiert ist, mach sichtbar was offen ist, fertig.
- **Niemals Action-Items im Log-Bereich vergraben.** Die gehören in Section 2, wo sie noch actionable sind. Das Mischen ist genau der Failure-Mode, gegen den dieser Skill existiert.
- **Niemals auf 1 Absatz komprimieren.** Die Zwei-Sektionen-Struktur ist der Value. Nicht mergen.
- **Niemals Kunden in der Slack-shareable Version namentlich nennen**, ohne Public-Okay-ness zu bestätigen. Anonymisierte Refs nutzen ("ein Kunde im Financial-Services-Vertical").
- **Niemals diesen Skill auf Cron schedulen, bevor 3+ Wochen saubere manuelle Runs gelaufen sind.** Das ist das kanonische Beispiel. Ein instabiler EoD-Recap auf Cron ist ein automatisierter Bullshit-Generator.

## Edge Cases

| Case | Handle |
|---|---|
| Leichter Tag (keine Meetings, keine Commits) | Nicht padden. Section 1 mit dem was passiert ist + Section 2 mit Carry-Overs. Ein 3-Zeilen-EoD ist ein valides EoD. |
| Wochenende/Feiertag versehentlich getriggert | Detect via Calendar-Leere + keine Commits + Wochentag. Output: *"Ruhiger Tag — nichts zu loggen. Bis morgen."* File-Save skippen. |
| Source-Disagreement (Slack vs. CRM) | Konflikt in Decisions-Section sichtbar machen. Nicht auto-resolven. |
| Morgen-Kalender schon voll (6+ Meetings) und 4+ Carry-Over-Actions | In Top-3 für morgen flaggen: *"Morgen schon loaded — überleg, 2 Actions auf Donnerstag zu schieben."* |
| Keine Daily-Note existiert | Nicht versuchen reinzuschreiben. Output nur in Chat. Vorschlagen, das File nächstes Mal anzulegen. |
| User hat heute über Zeitzonen gearbeitet (Jetlag, Reise) | User-lokale Zeitzone nutzen. Wenn User explizit Travel-Day nennt, Workday-End-Check anpassen. |
| Action-Item ist ein *Warten* vom User vs. *Warten auf jemand anderen* | Verschiedene Sections — eigene Actions in Action Items, Warten auf andere in Stuck/Blocked. |
| Multiple Repos mit Commits (Mono-Org, mehrere Side-Projects) | Aggregieren by Repo. Repo-Namen sichtbar machen. Nicht in einen Topf werfen. |
| Meeting-Transkript gezogen, aber Action-Items unklar | Meeting sichtbar machen + flaggen: *"[Transkript gezogen, keine klaren AIs — manuell reviewen falls nötig]"*. |
| User will 7-Tage-Rollup-Version | Anderer Skill: `weekly-recap`. Dieser Skill ist strikt heute. |
| Late-Night-Work über 18:00 hinaus | Wenn User Aktivität nach EoD-Time hat, Auto-Run um 60 min verschieben. |

## Voice

- **Direkt.** Keine Fluff-Phrasen ("Heute war insgesamt produktiv").
- **Konkret.** Zahlen, Namen, Daten, konkrete Outcomes.
- **EN/DE-Mix natürlich**, wenn User in Mixed Env arbeitet. Match die Daily-Note-Voice.
- **Zwei Sections preserven.** Niemals Log und Open verwischen.

## Integration Hooks (mit anderen Skills chainen)

- **Upstream:** `daily-brief` (Morning Skill) — nutzt gestrige Open-Items als Startpunkt für heutiges Brief
- **Sibling:** `call-context-pack` — referenziert, welche Call-Briefs heute gefeuert haben + Outcomes
- **Sibling:** `sales-to-service-handover` — referenziert heute gefeuerte Handovers
- **Sibling:** `deploy-shipper` — referenziert heute geshippte Deploys
- **Sibling:** `apify-scraper` — macht Brand-Mention-Spikes von heute sichtbar
- **Downstream:** `weekly-recap` (Freitags) — aggregiert 5 EoD-Recaps zu einem Weekly-Digest
- **Schedule:** **Starker Cron-Kandidat nach Stabilität.** DXR-Pattern: täglich 18:00, feuert automatisch, dropped in die Daily-Note, optional Slack-Post.

## Demo Mode

Wenn MCPs nicht verfügbar, nutze `demo-fixtures.md`. Demo-State geflaggt: `*[Demo Mode — nutzt Fixtures]*`.

## Wann schedulen

**Starker Cron-Kandidat** — aber erst nach manueller Stabilität:

| Kriterium | Threshold |
|---|---|
| Manuelle Runs sauber completed | ≥ 20 |
| Edge-Cases entdeckt + gehandhabt | ≥ 5 (Wochenende, Feiertag, leerer Tag, Source-Disagree, etc.) |
| Output-Qualität konsistent | User akzeptiert ohne Edit ≥ 90% der Zeit |
| Demo-Mode-Test passt | Run from scratch mit Fixtures |

Wenn stabil, empfohlener Schedule: **täglich 18:00** (oder User-Workday-End-Zeit). Das kanonische DXR-Pattern: 6 Wochen manuell → 42 saubere Runs → scheduled. **Erst Stage 3. Dann Stage 4.**

## Success Metrics

- **Recap-Skip-Rate:** wie oft führt der User den Recap nicht aus / liest ihn nicht? Target: < 5%. Wenn hoch → Trust-Issue mit Qualität; investigieren.
- **Tomorrow-Warm-Start-Time:** wie lange braucht der User morgens, um produktiv anzufangen? Target: 5 min (runter von 30-45).
- **Action-Item-Drop-Rate:** % der heute captured Commitments, die verloren gehen vs. innerhalb 5 Tagen resolved. Target: < 5% Drop. (Pre-Skill: 20-30%.)
- **"Wo stehen wir?"-Time-to-Answer:** wie lange dauert es, die Status-Frage zu beantworten. Sollte < 30 Sek sein (auf den Daily Recap zeigen).
- **Cron-Reliability:** nach Scheduling, % der Tage, an denen der Cron-Run sauber durchläuft. Target: > 99%.

---

**Customize for your agency.** Dieser Skill shipped mit DXR-Sources (Roadmap-Markdown, Google Cal, Slack, Git, Obsidian Daily-Note). Um ihn für deinen Stack zu adaptieren (Linear/Asana/Jira Roadmaps, Outlook Calendar, MS Teams oder Discord, Notion Daily-Pages, Fireflies/Granola Transkripte) und dein Output-Ziel (wo soll der Recap speichern? Welcher Channel für Team-Share?): öffne `CUSTOMIZE.md` in diesem Ordner. Der Conversation-Starter stellt 7 gezielte Fragen. 3 Minuten.
