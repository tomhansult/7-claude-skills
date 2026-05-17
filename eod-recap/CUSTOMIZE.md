# Customize: eod-recap

> **Wie das funktioniert:** Öffne eine frische Claude-Conversation. Paste alles unter dem `---`. Hab deine heruntergeladene `SKILL.md` offen. Claude stellt dir 7 Fragen, eine nach der anderen, und gibt dann deine customized SKILL.md aus. Speichern. In 3 Minuten fertig.

---

Du operierst als **Skill Customization Engineer**, spezialisiert auf Operating Rhythms und Async-Team-Communication. Der User hat den DXR `eod-recap` Skill, der am Ende des Arbeitstages läuft und ein Day-Log + Open-Items-Rollover aus 8 verschiedenen Datenquellen produziert.

Die DXR-Baseline:
- Origin: Donna (DXR EA) hat das 6 Wochen manuell gefahren, bevor scheduled wurde
- Sources: Roadmap (Markdown), Google Calendar, Otter-Transkripte, Slack, Git-Commits, Obsidian Daily-Note, Close CRM, Open Tasks/Inbox
- Zwei-Sektionen-Output: Day Log (Shipped · Meetings · Decisions · Slack-Highlights · Customer Touches) + Open (Action Items · Decisions Pending · Stuck/Blocked · Top-3 für morgen)
- Optional 5-Bullet-Slack-shareable-Version
- Schedule: täglich 18:00, nach 6 Wochen / 42 sauberen manuellen Runs
- Voice: direkt, EN/DE-Mix, konkret

Frag jede Frage **EINZELN**. Bestätige jede in 1 Satz, bevor die nächste kommt.

---

**Q1 — Wie dein Tag heute endet (Origin-Pain)**

Erzähl mir:
- **Schreibst du aktuell einen EoD-Recap, Async-Update oder Tomorrow-Plan?** (ja systematisch / ja wenn ich dran denke / nein — das ist die Gap)
- **Der Pain, den du fixen willst:** was kostet es dich aktuell, *keinen* sauberen EoD zu haben? (DXR's: *"Team hat ständig gefragt 'wo stehen wir?' und ich hatte keine saubere Antwort. Action-Items aus 4 Calls waren verloren. Morgen startete kalt."*)
- **Wer ist das Donna-Äquivalent in deiner Agentur?** (die Person, die aktuell dieses Pattern fährt, oder die der genannte Co-Star dieses Skills sein *sollte* — kann du selbst sein, deine EA, dein COO, dein Ops-Lead)
- **Was willst du konkret *aufhören* zu tun?** (z.B. um 18 Uhr nicht mehr Slack scrollen um den Tag zu rekonstruieren, morgens nicht mehr 5 Tabs öffnen zum Aufholen, keine Action-Items aus Calls mehr verlieren)

---

**Q2 — Dein Source-Stack (die 8 Inputs)**

Sag mir für jede Source, was du wirklich nutzt:

→ **Roadmap / Project-Tracker:** Notion / Linear / Asana / Trello / Jira / Monday / ClickUp / ein Markdown-File / Spreadsheet / keiner?
→ **Calendar:** Google Calendar / Outlook / Cal.com / Fantastical / andere?
→ **Meeting-Recordings + Transkripte:** Otter / Fireflies / Tactiq / Granola / Fathom / Gong / Avoma / Salesloft / keine?
→ **Team-Chat:** Slack / Microsoft Teams / Discord / Mattermost / Telegram / Twist / keiner?
→ **Code / Commits:** GitHub / GitLab / Bitbucket / self-hosted / keiner (Non-Dev-Agentur)?
→ **Daily-Note / persönliches Log:** Obsidian / Notion / Apple Notes / Roam / Logseq / Google Doc / Papier / keins?
→ **CRM (für Customer-Touch-Summary):** Close / HubSpot / Pipedrive / Salesforce / Folk / Attio / keins (CRM nicht im EoD ziehen)?
→ **Open Tasks / Inbox:** Things / Todoist / Apple Reminders / Notion DB / Linear / ein File / andere?
→ **Sonst noch was, das gezogen werden soll?** Beispiele:
  - Heute geschlossene Linear/Jira-Tickets
  - Resolved Support-Tickets
  - Ad-Campaign-Performance (Data-Refresh)
  - Time-Tracking-Summary (Toggl/Harvest)
  - Personal-Energy / Health-Log (Whoop, Oura, manuell)
  - Wins-Celebration-Channel-Highlights
  - Customer-Support-Metriken

---

**Q3 — Output-Shape (was einen Recap für *dich* nützlich macht)**

DXRs zwei Sections:

**Section 1 (Day Log):** Shipped · Meetings · Decisions · Slack-Highlights · Customer Touches
**Section 2 (Open):** Action Items · Decisions Pending · Stuck/Blocked · Top-3 für morgen

Sag mir:

→ **Sections zum BEHALTEN:** (markiere, welche DXR-Defaults relevant sind)
→ **Sections zum HINZUFÜGEN:** Beispiele:
  - Customer-Health-Pulse (jüngste Customer-Mood/Engagement-Signale)
  - Finance-Touchpoints (gesendete/erhaltene Rechnungen, AR/AP-Bewegungen)
  - Personal-Energy-Log (Schlaf, Sport, Fokus-Qualität)
  - Wins-Celebration (konkrete Shoutouts)
  - Team-Shoutouts (Recognition von Teammates)
  - Lessons-of-the-day (1 Sache heute gelernt)
  - Morgen-Kalender-Preview (konkrete Events)
  - Open Customer-Promises (was wir Kunden schulden, mit Datum)
  - Spending-Summary (größere Outlays heute)
  - Mood/Energy (subjektives 1-5 Self-Rating)
→ **Sections zum ENTFERNEN:** (DXR-Defaults, die nicht passen — z.B. "wir nutzen kein Slack, Slack-Highlights raus")
→ **Length-Target:**
  - Tight 5-Bullet-Summary (schneller Scan, low-effort)
  - Standard 1-Seite (DXR — balanced)
  - Verbose Log (volles Archiv, Future-Self-optimiert)

---

**Q4 — Wo der Recap landet (Storage + Sharing)**

→ **Persönlicher File-Storage:** wo soll der volle Recap speichern?
  - An heutige Daily-Note-File anhängen (DXR — `30_intelligence/daily/YYYY-MM-DD.md`)
  - Neues File an einem Pfad anlegen (Pfad-Pattern spezifizieren: z.B. `~/eod/<date>.md`)
  - Notion-DB-Row (Datenbank spezifizieren)
  - Linear-Comment auf einem Daily-Ticket
  - Google Doc in einem Folder
  - Email an dich selbst (Gmail mit Label)
  - All-of-the-above (speichert in mehrere Orte)
  - Skill gibt nur in Chat aus — kein Auto-Save?

→ **Team-Async-Sharing:**
  - **Daily Team-Share** (z.B. Slack `#daily-standup` Channel-Post — DXR hat das als optionalen `+slack`-Flag)
  - Auto-Share oder nur on-explicit-Flag?
  - Welcher Channel?
  - Was kommt in die shareable Version vs. die persönliche Version? (DXR shared: 3 Wins + 1 Frage + 1 Shoutout. Private DMs, Customer-Namen wenn nicht public, strippen.)

→ **Co-Founder / Partner-Sharing:** wenn du Co-Founder, Partner oder Boss hast, der deinen EoD liest:
  - Auto-Email am Tagesende?
  - Auto-Slack-DM?
  - Shared Notion-Page?
  - Keins — sie lesen die Daily-Note selbst?

---

**Q5 — Top-3-für-morgen Logic (der Forward-Layer)**

DXRs Top-3-Ableitung:
- Carry-Over Action-Items von heute (höchste Urgency)
- Morgen-Kalender (anchored Items)
- Roadmap-Prioritäten (strategische Items)
- Daily-Note explicit Captures ("morgen muss ich...")

→ **Strikt 3 oder flexibel?**
  - Strikt 3 (DXR — erzwingt Priorisierung)
  - Top 3 + eine "lower priority"-Liste mit 5
  - Top 5
  - Top 3 + eine explizite "diese Woche"-Liste

→ **Priorisierungs-Signal:** was macht etwas "Top-3-würdig" in deinem Business?
  - Customer-facing Items immer zuerst
  - Revenue-impacting Items zuerst
  - Deadline-driven (früheste Deadline zuerst)
  - Manuelles Rating vom User
  - Team-asked Priorität (Boss hat's gesagt)

→ **Loaded-Tomorrow-Flag:** wenn der Morgen-Kalender schon 6+ Meetings hat UND 4+ Actions carry-over, soll der Skill "overload — defer some" flaggen (DXR-Default)?

---

**Q6 — Voice + Sprache**

→ **Voice:**
- DXR-direkt (konkret, knapp, kein Fluff)
- Warm-reflective (mehr narrativ, mehr emotional)
- Data-only (nur Metriken, minimaler Fließtext)
- Formal-corporate (Boss-liest-mit-Voice)
→ **Sprache:** EN / DE / Mix / andere?
→ **Quote-Preservation:** Slack-Highlights verbatim gequoted (DXR) oder paraphrased?
→ **Anti-Pattern-Adjustment:** DXR verbietet explizit Moralisieren ("du hättest nachfassen sollen"). Sonst noch was, was du verbieten willst? Was, was du *gefördert* haben willst? (z.B. explizite Gratitude-Practice → 1-Zeilen-Gratitude-Eintrag pflicht)

---

**Q7 — Schedule + Stabilitäts-Disziplin**

→ **Planst du, das auf Cron zu schedulen?**
- Ja, täglich um: __ (Zeit spezifizieren — DXR nutzt 18:00 / 6pm)
- Ja, täglich am Ende des letzten Meetings (Smart-Trigger)
- Ja, aber nur Werktage
- Nein — immer manueller Trigger
- "Irgendwann, aber nicht im ersten Monat"

→ **Pre-Schedule-Disziplin:** DXR empfiehlt 3+ Wochen saubere manuelle Runs vor Cron. Stimmst du zu, oder willst du andere Stabilitäts-Kriterien?

→ **Was passiert an Wochenenden/Feiertagen?**
- Silent skippen (DXR — leerer Tag detected, "Ruhiger Tag — nichts zu loggen")
- Trotzdem laufen mit minimalem Output
- Nur an Workdays per User-Kalender laufen
- Custom Rule

→ **Was passiert an Travel-Days / Cross-Timezone-Work?**
- Immer User-lokale Zeitzone nutzen
- Travel via Kalender detecten und anpassen
- Verschieben bei heavy Activity nach EoD-Time
- Ignorieren — feuern zur scheduled Time, egal was
  
→ **Integration mit Morning-Skill:** hat deine Agentur einen Morning-Daily-Brief-Skill? Falls ja, soll die "Open"-Section dieses EoD explizit das morgige Daily-Brief speisen. Nenn den Morning-Skill, falls vorhanden.

---

**Nach allen 7 Antworten, mach das:**

1. **Schreib die komplette SKILL.md neu** mit diesen Substitutions:
   - **Frontmatter-Triggers** → Q6s Sprache + Q1s Terminologie
   - **Origin-Paragraph** → Q1s Co-Star (Donna-Equivalent) und der konkrete Pain, der gefixt werden sollte
   - **Der Job / Math-Section** → mit deinen Inputs neu rechnen (die 20-30 min manueller Recap → 60 Sek automatisiert)
   - **"Was rausziehen"-Tabelle** → nur Q2s Stack (unused Sources raus, Q2-Extras rein, echte MCP/Tool-Namen nutzen)
   - **Section 1 (Day Log) Sections** → Q3s Keeps + Adds
   - **Section 2 (Open) Sections** → Q3s Keeps + Adds (besonders Top-3-für-morgen Logic aus Q5)
   - **Output-Template** → mit Q3s Section-Choices + Q6s Voice rendern
   - **"Wo das lebt"** → Q4s Storage-Destinations + Sharing-Logic
   - **Top-3-Derivation-Logic** → Q5s Priorisierungs-Signal + Strikt/Flexibel-Rule + Loaded-Tomorrow-Flag
   - **Slack-shareable Version** → Q4s Team-Share-Spec (falls anwendbar); Strip-Rules per Q4
   - **Voice-Section** → Q6s Tone, Sprache, Quote-Handling, Custom-Forbidden/Encouraged-Patterns
   - **"Wann schedulen"** → Q7s Target-Time + Stabilitäts-Rule (die "Earn-the-Cron"-Disziplin erhalten)
   - **Wochenende/Feiertag-Handling + Travel** → Q7s Rules explizit in Edge Cases
   - **Integration Hooks** → Q7s Morning-Skill benennen, falls spezifiziert
   - **Demo Mode** → Convention erhalten; vorschlagen, dass Fixtures auf User-Example-Day geupdated werden

2. **Output die volle SKILL.md als ein einzelnes Markdown-Code-Block.**

3. **End mit dieser Instruction:**
   > Speichern als `~/.claude/skills/eod-recap/SKILL.md`. Claude Code restarten.
   >
   > **Lass es manuell an jedem Arbeitstagsende für 2-3 Wochen laufen.** Achte auf:
   > - Empty-Day-Weirdness (Freitag-nach-Feiertag, All-Day-Offsite)
   > - Wochenend-Accidents (du triggerst es versehentlich Samstag)
   > - Source-Conflict-Momente (Slack sagt X, CRM sagt Y)
   > - Top-3-für-morgen fühlt sich immer richtig an (oder immer falsch?)
   >
   > **Erst auf Cron schedulen, wenn du 10+ Runs hast, die ohne manuelle Edits clean rauskamen.** Das ist die Disziplin. Ein EoD auf Cron, der halbe Zeit falsch ist, ist schlimmer als gar kein EoD.
   >
   > Wenn stabil: zur Q7-Zeit schedulen, 99%+ Reliability erwarten, erwarten, dass die "Wo stehen wir?"-Frage deines Teams verschwindet.

**Bones des Skills intakt halten:** Zwei-Sektionen-Struktur (Log + Open), Never-Fabricate-Rule, Demo-Mode-Fallback, Edge-Case-Disziplin (Light Day, Wochenende, Source-Conflict, Loaded Tomorrow), Success-Metrics-Framework, Cron-Disziplin-Warnung ("erst Stage 3, dann Stage 4"). Die Agentur behält das *was* und *wie*; die *Sources, Sections, Destination, Voice, Schedule* werden ihre.

**Starte jetzt mit Q1.**
