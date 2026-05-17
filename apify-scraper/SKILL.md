---
name: apify-scraper
description: Nutze diesen Skill, um öffentliche Daten von Plattformen zu ziehen, die Claude normalerweise nicht erreicht — LinkedIn (Posts/Profile/Company-Pages/Ads-Library), Instagram (Posts/Reels/Stories/Profile), TikTok, X/Twitter, YouTube (Videos/Channels/Comments), Reddit, Google-Suchergebnisse, Meta Ads Library, beliebige Competitor-Websites. Routet über APIFY-Actors (1000+ verfügbar). Vier Haupt-Use-Cases: (1) Trend-Research, (2) Social Listening, (3) Performance-Monitoring eigener Inhalte, (4) Competitive Intel. Gibt strukturierte Daten + extrahiertes Pattern + actionable Next-Move zurück. Triggert auf Phrasen wie "scrape X", "zieh LinkedIn-Posts zu Y", "hol mir die Top-TikTok-Videos für Z", "monitore Competitor W", "track unsere LinkedIn-Performance", "Social Listening auf V", "was trendet in der U-Nische", "Competitor-Analyse zu T", "Trend-Research für S".
---

# APIFY Scraper (Jeff's Intel Layer, kodifiziert)

> Public Data von Plattformen, die Claude nicht erreicht. Patterns sichtbar gemacht. Next-Move benannt.

## The Origin (warum das existiert)

Jeff (DXR's Intelligence Lead) hatte einen wiederkehrenden Frust: Die wichtigsten Daten für Content + Sales + Competitive Intel leben auf Plattformen, die Claude buchstäblich nicht sehen kann. LinkedIn-API ist gedrosselt, Instagram ist auth-walled, TikTok blockiert Scraping, X hat seine API ausgeweidet, Reddit hat seine Terms geändert, Google-Suchergebnisse sind nicht strukturiert.

Die Workarounds waren seelenzermürbend:
- **Trend-Research** = 90 Minuten manuell durch LinkedIn scrollen, Top-Posts screenshotten, Engagement abtippen, nach Patterns suchen. Jede Woche wieder.
- **Performance-Monitoring** eigener Posts = Screenshots + Excel + Zellen ziehen. Wiederholt für jede Kampagne.
- **Social Listening** auf Brand-Mentions = Google Alerts aufsetzen, die meistens nichts erwischen, dann manuell LinkedIn/X auf DXR-Mentions checken. Meistens verpasst.
- **Competitive Intel** = 5 Competitor-Accounts auswählen und händisch beobachten. Meistens übersprungen.

Die Friktion sorgte dafür, dass das alles selten passierte. Was bedeutete: DXR operierte halbblind auf den Plattformen, wo die Customer tatsächlich lebten.

APIFY hat das geändert. 1000+ Actors (Scraper), jede große Plattform abgedeckt, public-data-konform, strukturierter JSON-Output. Dieser Skill routet die User-Anfrage zum richtigen Actor, führt ihn aus, parst den Output, **und ergänzt den analytischen Layer**, den rohes Scraping nicht liefert: Pattern-Extraktion, Outlier sichtbar machen, empfohlener Next-Move.

**Live-Intel-Layer auf eine Welt, die sonst Blackbox bleibt.**

## The Job (was das ersetzt)

**Vorher:**
- Manuelles Scrollen für Trend-Research (60-90 min × wöchentlich)
- Screenshots + Excel für Performance-Tracking
- Verpasste Brand-Mentions (kein systematisches Listening)
- Competitor-Intel übersprungen, weil Friktion zu hoch
- Entscheidungen aus dem Bauch, nicht aus Daten — *"Ich glaub, AI-Agency-Content läuft gut auf LinkedIn"* (stimmt, aber wie gut? welche Hooks? welche Cadence?)

**Nachher:**
- Ein Prompt → Top 20 Posts in deiner Nische mit extrahierten Hook-Patterns (3 min)
- Scheduled Performance-Pulls → automatische Tabelle der Metrics eigener Inhalte
- Brand-Mention-Listening → wöchentlicher Digest, wer dich wo erwähnt hat
- 5 Competitor-Accounts kontinuierlich beobachtet → wöchentliches Delta
- Entscheidungen auf sichtbaren Daten, mit Pattern → Next-Move sichtbar gemacht

**Math:**
- 90 min/Woche manuelle Research × 50 Wochen = **75 Stunden/Jahr** Operator-Zeit zurückgewonnen, umgeleitet auf kreative Arbeit
- Plus: Entscheidungen auf echten Daten → bessere Content-Performance, die sich über Monate aufsummiert
- Plus: Brand-Mention-Erkennung → +1 bis +3 Partnership/Lead-Opportunities/Jahr, die sonst verpasst worden wären

## Wann diesen Skill feuern

Triggert, wenn der User nach einem dieser vier Jobs fragt:

### 1. Trend Research
*"Top 20 LinkedIn-Posts zu AI-Agencies, letzte 7 Tage. Hook-Patterns?"*
*"Top-performing TikToks in #agencylife, diesen Monat?"*
*"Most-engaged X-Threads zu Claude Skills?"*
*"Was funktioniert auf Instagram für B2B-Service-Businesses?"*

### 2. Social Listening
*"Wer hat DXR auf LinkedIn in den letzten 30 Tagen erwähnt?"*
*"Alle Kommentare unter dem Launch-Post unseres Competitors?"*
*"Sentiment zu AI-Consulting auf X in der letzten Woche?"*
*"Mentions von '<unsere Brand>' irgendwo — letzte 14 Tage."*

### 3. Performance Monitoring (eigene Inhalte)
*"Wie haben unsere letzten 5 LinkedIn-Posts performt?"*
*"Zieh die TikTok-Metrics für unsere letzten 10 Videos."*
*"Engagement-Kurve auf unserem neuen Ad-Creative bei Meta?"*
*"Vergleich die letzten 30 Tage unseres YouTube-Channels mit den 30 Tagen davor."*

### 4. Competitive Intel
*"Monitore [Competitor-Account] auf LinkedIn — was haben sie gepostet + wie hat es performt, letzte 14 Tage?"*
*"Zieh alle aktuell laufenden Ads von [Competitor-Brand] aus der Meta Ad Library."*
*"Welche Hooks nutzt [Competitor] in YouTube-Thumbnails?"*

**Nicht** feuern für:
- Private/auth-gated Content (DMs, private Gruppen, Paid-only-Feeds)
- Spam / Automation gegen Plattformen (Nutzung ist read-only Intelligence)
- Personally-identifying Scrapes (E-Mail-Adressen, Telefonnummern aus Profilen)

## Inputs (Datenquellen)

| Input | Zweck | Geliefert von |
|---|---|---|
| **User's Job-to-be-done** | Treibt Actor-Auswahl | User sagt's explizit oder Skill leitet aus Anfrage ab |
| **Target-Plattform** | Routet zum richtigen Actor | User sagt's; Skill leitet ab, wenn unklar |
| **Search-Query / Target-Accounts / URLs** | Actor-Input | User liefert |
| **Time-Range** | Filtert das Dataset | User sagt's (Default: letzte 30 Tage) |
| **Filter** (Engagement-Floor, Sprache, Land) | Verfeinert Output | User sagt's oder Skill schlägt sinnvolle Defaults vor |
| **Output-Präferenz** (Top-N, Format) | Formt Rückgabe | User sagt's oder Skill defaultet |
| **APIFY-Token** | Auth für Actor-Runs | Env-Var `APIFY_TOKEN` |

## Actor Map (welche Plattform → welcher Actor)

| Plattform | Use-Case | Primary Actor | Alternative |
|---|---|---|---|
| LinkedIn (Posts/Feed) | Trend-Research, Listening | `apify/linkedin-post-scraper` | `apimaestro/linkedin-scraper` |
| LinkedIn (Profile) | Lead-Enrichment | `apify/linkedin-profile-scraper` | — |
| LinkedIn (Companies) | Company-Intel | `apify/linkedin-company-scraper` | — |
| LinkedIn (Ads Library) | Competitive Ad-Intel | `apify/linkedin-ads-library-scraper` | — |
| Instagram (Posts/Reels) | Trend-Research, Listening | `apify/instagram-scraper` | `epctex/instagram-scraper` |
| Instagram (Profile) | Account-Analytics | `apify/instagram-profile-scraper` | — |
| TikTok | Trend-Research | `clockworks/tiktok-scraper` | `apify/tiktok-scraper` |
| X / Twitter | Threads, Listening | `apidojo/twitter-scraper-lite` | `web.harvester/twitter-scraper` |
| YouTube (Videos/Channels) | Trend, Perf, Listening | `apify/youtube-scraper` | `streamers/youtube-scraper` |
| YouTube (Comments) | Sentiment, Listening | `apify/youtube-comments-scraper` | — |
| Reddit | Trend, Listening | `trudax/reddit-scraper-lite` | `apify/reddit-scraper` |
| Meta Ads Library | Competitive Ad-Intel | `apify/facebook-ads-library-scraper` | — |
| Google Search | SERP-Intel | `apify/google-search-scraper` | — |
| Generic Web | Custom Scraping | `apify/web-scraper` | `apify/puppeteer-scraper` |

Wenn zwei Actors für eine Anfrage valide sind, nimm den am meisten genutzten (höchste Popularity im APIFY Store), außer die Qualität unterscheidet sich deutlich — dann frag den User einmal.

## The Process (geordnete Phasen)

### Phase 1 — Job klassifizieren (5 sek)

Bestimmen, welcher der 4 Use-Cases zutrifft. Wenn unklar, genau eine Rückfrage stellen.

### Phase 2 — Actor wählen + Input bauen

Zum richtigen Actor aus der Map routen. Actor-Input-JSON bauen:
- Search-Query (mit Quoting, wenn Multi-Word-Phrase)
- Target-URLs/Handles (für Profile/Account-Scrapes)
- Filter: Time-Range, Sprache, Land, Engagement-Floor
- Result-Limit: Default 50 raw, dann Top-N sichtbar gemacht

### Phase 3 — Actor ausführen (30 sek - 5 min, je nach Actor)

APIFY-API callen: `POST https://api.apify.com/v2/acts/<actor-id>/runs?token=<APIFY_TOKEN>` mit Input-JSON. Status pollen, bis fertig. Partial Output streamen, wenn der Actor das unterstützt.

Wenn Actor failt / Rate-Limit / leer zurückkommt:
- Den Fehler wörtlich sichtbar machen
- Nicht stillschweigend retrien
- Alternativen Actor oder Query-Refinement vorschlagen

### Phase 4 — Parsen + aggregieren (5-10 sek)

Dataset-Output parsen. Anwenden:
- Top-N-Filter (Default 10-20)
- De-Duplizieren (gleicher Post taucht über mehrere Terms auf)
- PII strippen (keine E-Mails, Telefonnummern, auch wenn gescraped)
- Sortieren nach Engagement-Metric, die zur Plattform passt (Likes+Comments+Shares für LinkedIn, Plays für TikTok, etc.)

### Phase 5 — Pattern extrahieren (der analytische Layer)

Das ist der Unterschied zu rohem Scraping. Für Trend-Research:
- Hooks in Pattern-Typen clustern (Question-Hook, Contrarian-Hook, Story-Hook, List-Hook, Data-Hook, etc.)
- Engagement-Outlier identifizieren (3× Median) und erklären, warum
- Format-Patterns notieren (Carousel vs. Text vs. Video, ideale Länge)
- Topical Patterns erkennen (welche Themen wiederkehren)

Für Social Listening:
- Sentiment pro Excerpt scoren (positiv / neutral / negativ / mixed)
- Nach Topic bucketn
- Jeden Sentiment-Spike oder Topic-Spike vs. Baseline flaggen

Für Performance-Monitoring:
- Mit User's eigener Baseline vergleichen (letzte 30/90 Tage)
- Outlier identifizieren (Over- und Under-Performer)
- Sichtbar machen, was sich geändert hat (Hook, Format, Time-of-Day, Topic)

Für Competitive Intel:
- Competitor's Last-Period vs. Prior-Period vergleichen
- Jedes neue Content-Format oder Topic-Pivot flaggen

### Phase 6 — Next Move empfehlen (der Action-Layer)

Jeden Output mit einem konkreten Next-Move beenden:
- *"Hook-Pattern: 'Liste von N counterintuitiven Xs' zeigt 4× Median-Engagement → Gary auf 3 Varianten dieser Woche briefen."*
- *"Mentions-Spike am 14. Mai — euer YT-Video hat's getrieben. Top 5 Kommentatoren direkt engagen."*
- *"Competitor hat von Features-Content auf Founder-Narrative gepivotet. Pattern beobachten — in 14 Tagen neu pullen."*

## Output (das strukturierte 3-Block-Template)

```markdown
## 📊 Raw Data
[Top 10-20 Rows. Tabellarisch, wo möglich (Markdown-Tabelle). Für Long-Form: strukturierte Liste mit Metadata.]

[Für Trend-Research:]
| Rank | Author | Hook (erste 80 Zeichen) | Engagement | Datum | URL |
|---|---|---|---|---|---|
| 1 | @author | "..." | 4,231 | 14. Mai | [link] |
| 2 | @author | "..." | 2,890 | 11. Mai | [link] |
| ... |

[Für Social Listening:]
| Datum | Source | Author | Excerpt | Sentiment | URL |
|---|---|---|---|---|---|
| 14. Mai | LinkedIn | @user | "..." | + | [link] |
| ... |

[Für Performance-Monitoring:]
| Datum | Post | Hook | Likes | Comments | Shares | Engagement-Rate | vs. Baseline |
|---|---|---|---|---|---|---|---|
| ... |

[Für Competitive Intel:]
| Datum | Post/Asset | Type | Engagement | Note |
|---|---|---|---|---|

---

## 🎯 Pattern
[3-5 Bullets — was heraussticht. Jeder Bullet: die Beobachtung + die Evidence.]

→ **[Pattern-Name]:** [Beschreibung]. *Evidence: Posts #1, #3, #7 teilen das alle — combined Engagement 12.4k vs. Category-Median 2.1k.*
→ **[Pattern-Name]:** [Beschreibung]. *Evidence: ...*
→ **[Outlier]:** [ungewöhnliches Finding]. *Warum es relevant sein könnte: ...*

---

## 🚀 Next Move
[1-2 Zeilen. Konkret, handlungsorientiert.]

→ [Action 1 — Person zuweisen, wenn sinnvoll: "Gary auf 3 Hook-Varianten passend zu Pattern X bis Freitag briefen"]
→ [Action 2 — Re-Pull-Cadence, falls anwendbar: "wöchentlich auf Sentiment-Spike monitoren; alerten, wenn positive Mentions 50/Woche überschreiten"]

---

*[Source: APIFY-Actor `<actor-name>` · Query `<query>` · Time-Range `<range>` · gepullt <timestamp>]*
```

## Quality Bar (was "gut" heißt)

**Auto-akzeptieren, wenn:**
- Raw-Data-Block mindestens Top-N Rows mit allen Feldern befüllt hat
- Pattern-Block hat 3-5 spezifische Beobachtungen, jede durch Evidence gedeckt (Post # oder Row-Reference)
- Next Move ist konkret und actionable (benannte Person oder spezifische Re-Pull-Cadence)
- Source-Footer zeigt Actor + Query + Timestamp

**Auto-rejecten (regenerieren), wenn:**
- Pattern-Beobachtungen sind generisch ("Engagement ist dienstags hoch")
- Next Move ist vage ("weiter monitoren")
- Raw Data hat fehlende Felder stillschweigend befüllt
- Mehr als 20 Rows ohne Aggregation sichtbar gemacht (Dumps sind nicht erlaubt)
- Jegliche PII (E-Mails, Telefonnummern) enthalten

**User fragen, wenn:**
- Actor liefert 1000+ Results (weiter filtern? oder einfach Top-N zeigen?)
- Sentiment-Scoring nötig, aber Excerpts mehrdeutig
- Zwei Actors valide für die Query, Qualität unterscheidet sich

## Anti-Patterns (NIE machen)

- **Nie privaten/auth-gated Content scrapen.** Nur Public Surfaces. Wenn User Private-Channel-Scraping verlangt, ablehnen und erklären.
- **Nie rohe 1000-Row-Datasets in den Chat dumpen.** Erst aggregieren, dann Top-N + Pattern zeigen.
- **Nie für Spam/Automation gegen Plattformen nutzen.** Read-only Intelligence-Layer.
- **Nie Metrics fabrizieren, wenn der Actor leer zurückkommt.** Sag *"Keine Results für `<query>` auf `<platform>`"*.
- **Nie persönliche Kontaktinfos** (E-Mails, Telefonnummern) im Output, auch wenn gescraped.
- **Nie Rate-Limited-Actors stillschweigend retrien.** Fehler und APIFY-Console-URL sichtbar machen.
- **Nie Pattern mit Causation verwechseln.** "Posts mit Hooks von Typ X haben höheres Engagement" ≠ "du solltest Hook X schreiben". Als Correlation framen, zum Testen sichtbar machen.
- **Nie einen High-Cost-Actor ohne User-Bestätigung laufen lassen** (manche Actors kosten $10+ pro Run bei Volume).

## Edge Cases

| Case | Handling |
|---|---|
| Actor kommt leer zurück | Sagen: *"Keine Results für `<query>` auf `<platform>` in `<time-range>`."* Breitere Query oder anderen Time-Range vorschlagen. Nicht aufblasen. |
| Rate-Limited / Quota überschritten | Fehler wörtlich sichtbar machen. `https://console.apify.com/account/usage` checken vorschlagen. Nicht stillschweigend retrien. |
| Plattform blockt mitten im Run | Partial Data zurückgeben, Cutoff flaggen: `[Partial — Actor stoppte bei Row N von erwarteten M]`. |
| Mehrere valide Actors für gleiche Anfrage | Default: am meisten genutzter. Nur einmal fragen, wenn Qualität sich unterscheidet (DM-Scrape vs. Public-Post-Scrape). |
| Cost-Spike-Risiko (High-Volume-Actor) | Geschätzten Cost *vor* dem Run sichtbar machen. User zur Bestätigung bitten, wenn > $5 pro Run. |
| Sentiment im Excerpt mehrdeutig | `[ambiguous]` markieren, statt zu raten. Lieber ehrlich als falsch. |
| User will longitudinale Daten (Mai mit April vergleichen) | Zwei separate Pulls laufen lassen, im Output nebeneinander rendern. |
| Terms-of-Service-Graubereich der Plattform | Default: Public-only + Read-only + keine PII. Wenn User darüber hinaus pusht, mit Erklärung ablehnen. |
| Custom-Actor nötig (kein Public-Actor für das) | `apify/web-scraper` mit skizzierter pageFunction vorschlagen. User reviewt + passt an. |
| Output-Sprache ≠ User's Working-Language | Pattern + Next-Move in User's Sprache übersetzen. Raw Quotes im Original lassen. |

## Voice

- **Research-Analyst-Briefing-Ton:** Fakten zuerst, Meinung zuletzt, Action sichtbar gemacht.
- **Direkt.** Kein Filler ("Ich habe diese interessanten Posts gefunden...").
- **EN/DE-Mix natürlich**, wenn User im Mixed-Env arbeitet.
- **Knapp.** Top-N Rows, 3-5 Pattern-Bullets, 1-2 Next-Move-Zeilen. Alles andere weglassen.

## Integration Hooks (mit anderen Skills chainen)

- **Upstream:** Trigger von `call-context-pack` für LinkedIn-Signal-Pull auf Prospects
- **Sibling:** `design-system` rendert Trend-Research-Output als Carousels für Republishing-Learnings
- **Downstream:** Output feedet `copywriting`-style Skills (Hook-Varianten) → `design-system` (Visuals) → `deploy-shipper` (shipt Varianten)
- **Schedule-Pair:** Trend-Research kann wöchentlich gecront werden (Montagmorgen); Listening kann täglich gecront werden

## Demo Mode

Wenn `APIFY_TOKEN` nicht konfiguriert ist, `demo-fixtures.md` für Sample-Data nutzen. Demo-State geflaggt: `[Demo mode — using fixture dataset]`.

## Wann schedulen

**Starker Kandidat** für partielles Scheduling, sobald der Skill stabil ist:

| Job | Cadence | Notes |
|---|---|---|
| Trend-Research (deine Nische) | Wöchentlich (Mo 09:00) | Briefed das Content-Team für die Woche |
| Brand-Mention-Listening | Täglich (09:00) | Fängt Partnership-Opportunities schnell ab |
| Own-Content-Performance-Pull | Wöchentlich (Mo 10:00) | Feedet in den wöchentlichen Content-Review |
| Competitor-Monitoring | Wöchentlich (Mi 09:00) | Fängt strategische Pivots ab |

**Stability-Criterion:** 10+ saubere manuelle Runs pro Cadence-Typ, bevor gescheduled wird.

## Success Metrics

- **Pattern-Accuracy:** Wenn ein Pattern sichtbar gemacht wird, testet das Team es tatsächlich? Target: 60%+ Adoption.
- **Test-Win-Rate aus Patterns:** Von getesteten Patterns, % die Baseline schlagen. Target: 30%+ (Industry-Baseline ist deutlich niedriger).
- **Listening-Catch-Rate:** Brand-Mentions gefangen / Total Brand-Mentions in Periode. Target: 90%+.
- **Time-to-Intel:** Von Frage gestellt → Intel geliefert. Target: < 5 min.

---

**Customize für deine Agency.** Default kommt mit APIFY-Routing, 8+ Plattformen, 4 Use-Cases. Um an deinen Stack anzupassen (anderer Scraping-Provider — Bright Data / Phantombuster / ScrapingBee / Custom), deine Plattformen (nur 2-3 relevant?), dein Output-Format (Notion DB / Airtable / CSV) und deine spezifischen Intel-Use-Cases: `CUSTOMIZE.md` öffnen. Der Conversation-Starter fragt 7 gezielte Fragen. 3 Minuten.
