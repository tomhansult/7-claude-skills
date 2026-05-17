---
name: skill-finder
description: Nutze diesen Skill BEVOR du einen neuen Claude Skill von Grund auf baust. Durchsucht GitHub (Anthropics offizielles Skills-Repo, Community Claude Skills, verwandte agentic-work Repos, topic-spezifische Lösungen) nach Repositories, die das Problem schon gelöst haben, das du gleich lösen willst. Scort die Candidates nach Recency, Popularity, License und Pattern-Klarheit. Extrahiert das stärkste Pattern. Drafted eine Foundation SKILL.md, die du forkst, anpasst und shippst — spart dir Wochen an Reinventing-the-Wheel. Triggert bei Phrasen wie "ich will einen Skill für X bauen", "ich brauch einen skill der Y macht", "skill foundation für Z", "find mir einen Skill der W macht", "ist sowas schon gebaut für V", "welche Skills gibt's für U", "research existing skills für T".
---

# Skill Finder (Der Pre-Step für jeden Skill)

> Don't reinvent. Fork. Skills bauen Skills.

## The Origin (warum es das gibt)

Die ersten sechs DXR Skills wurden ohne diesen hier gebaut. Jedes einzelne Mal haben wir mittendrin im Build entdeckt, dass jemand 60% des Problems schon auf GitHub gelöst hatte. Wochen an Arbeit, die Stunden hätten sein sollen. Patterns, die wir neu hergeleitet haben, obwohl sie irgendwo schon mit 2k Stars und einer sauberen SKILL.md lagen.

Das Pattern war immer dasselbe: das Problem fühlte sich einzigartig genug an, um neu anzufangen, war es aber nie wirklich. *"Baue einen Skill, der Call-Prep Briefings drafted"* → 5 existierende Lösungen, alle forkable. *"Baue einen Skill, der auf mehrere Social Platforms posted"* → 8 existierende Lösungen, zwei davon exzellent. *"Baue einen Skill für Customer Onboarding"* → 4 existierende Lösungen, plus Anthropics offizielle `pdf` und `mcp-builder` Skills, die angrenzende Teile lösen.

Also haben wir diesen Skill als **Pre-Step** gebaut. Vor jedem neuen Skill: `skill-finder` läuft zuerst. Er durchsucht die Surfaces, scort Candidates, extrahiert Patterns und drafted eine Foundation SKILL.md. Die Foundation ist nicht dein finaler Skill — sie ist der Startpunkt, in den die Edge-Cases, die jemand anders schon entdeckt hat, eingebaut sind.

**Skills bauen Skills.** Operating-System-Denken, kein One-Off-Code.

## The Job (was das ersetzt)

**Vorher:**
- Neue Skill-Idee → SKILL.md von Grund auf schreiben
- 3 Tage später: existierenden Skill auf GitHub entdecken, der 60% deines Problems löst
- Entweder neu starten (3 Tage verloren) oder durchziehen (Technical Debt für immer mitschleppen)
- Edge-Cases neu herleiten, die jemand anders schon dokumentiert hat
- Mehrere Agentur-Teams bauen parallel Varianten desselben Skills, ohne voneinander zu wissen

**Nachher:**
- Neue Skill-Idee → `skill-finder` läuft zuerst (30-60 Sek.)
- Top 3 existierende Lösungen surfaced mit ihren Patterns extracted
- Foundation SKILL.md v0 drafted — kombiniert beste Patterns + deinen Kontext
- Du forkst → customizest → shippst (1 Stunde statt 3 Tage)
- Wissen über das Public Ecosystem wird Table-Stakes, nicht Glück

**Math:**
- Avg neue Skill-Entwicklung ohne skill-finder: 6-12 Stunden, viele Sackgassen
- Mit skill-finder: 30-60 Sek. Research + 1-3 Stunden Customization
- **5-10× Speedup im Skill-Creation-Lifecycle**
- Compoundet: jeder neue Skill shippt schneller + mit weniger Bugs (weil existierende Edge-Cases schon bekannt)

## Wann diesen Skill feuern

Triggere diesen Skill immer wenn:
- User sagt *"ich will einen Skill für X bauen"* — vor jeder anderen Skill-Creation-Arbeit
- User sagt *"ich brauch einen skill der Y macht"*
- Ein Pattern 5+ Mal wiederholt wird und der User überlegt, es zu codifizieren
- Ein existierender Skill an einem Edge-Case bricht — suche nach ähnlichen Skills, die das eventuell schon gelöst haben

**Nicht** feuern für:
- Allgemeine Claude-Feature-Fragen ("was kann Claude?")
- Skill-*Usage*-Fragen (wie man einen existierenden Skill aufruft) — das ist ein separates Thema
- Vage Probleme, die noch nicht als Skill formuliert sind ("ich will bessere AI-Workflows")

## Inputs (Datenquellen)

| Source | Was suchen | Notes |
|---|---|---|
| **GitHub: `anthropics/skills`** | Anthropics offizielles Public-Skills-Repo | First-Class — gut gepflegt, production-tested |
| **GitHub: `<topic> SKILL.md` in:file** | Community Claude Skills | Filter auf recent + popular |
| **GitHub: `<topic> claude agent`** | Verwandte agentic Arbeit | Breitere Pattern-Quelle |
| **GitHub: trending Repos im agent/AI Tag** | Recent Activity | Fang die neuesten Patterns ab |
| **GitHub: topic-spezifische Repos** | z.B. "deploy CLI tools" für einen Deploy-Skill | Pattern-Quelle, auch wenn nicht Claude-spezifisch |
| **User's eigene Org-Repos** | Interne/private Skills | Wenn User Org-Namen angibt |
| **Awesome-Lists / curated Indizes** | `awesome-claude`, `awesome-llm-agents` | Höheres Signal-to-Noise als Raw Search |

**Demo Mode:** Nutze `demo-fixtures.md` für Sample-Search-Results, wenn offline.

## The Process (geordnete Phasen)

### Phase 1 — Topic schärfen (5 Sek.)

User sagt *"ich will einen Skill für X"*. Wenn X vage ist (*"besseres Marketing"*, *"automate stuff"*), stelle genau eine Klärungsfrage, um es einzugrenzen. Sonst weiter.

In tightes, suchbares Topic reformulieren:
- *"Ich will einen Skill, der Pre-Call-Briefings aus CRM + E-Mail drafted"* → suchbar als `call prep CRM SKILL.md`, `pre-meeting brief generator`, `sales call context Claude skill`
- Immer zuerst `anthropics/skills` checken für angrenzende offizielle Skills (`pdf`, `mcp-builder`, `pptx`, `slack-gif-creator` können überlappende Patterns haben)

### Phase 2 — Surfaces durchsuchen (10-20 Sek., parallel)

Such-Queries laufen gegen:
1. `github.com/anthropics/skills` (offiziell) — höchste Priorität
2. `github.com/search?q=<topic>+SKILL.md` (Community)
3. `github.com/search?q=<topic>+claude+agent` (verwandte agentic Arbeit)
4. Topic-spezifisch (z.B. für einen Deploy-Skill: GitHub-Suche nach "deploy CLI" + Recent Activity)
5. Users private GitHub-Org, falls angegeben
6. Curated Awesome-Lists

Filter auf:
- Last Commit innerhalb 12 Monate (Default — anpassbar in Customization)
- Stars ≥ 20 (Default-Floor — anpassbar)
- Nicht archiviert
- README/SKILL.md existiert (nicht nur Code)

### Phase 3 — Jeden Candidate scoren (10-20 Sek.)

Für jeden Candidate, auf 10-Punkte-Skala scoren:

| Kriterium | Weight | Signal |
|---|---|---|
| **Pattern Clarity** | 25% | SKILL.md ist gut strukturiert, Sektionen present, Intent obvious |
| **Recency** | 15% | Last Commit innerhalb 6mo > 12mo > älter |
| **Popularity** | 15% | Stars + Forks + Traffic |
| **License-Friendliness** | 15% | MIT/Apache > BSD > GPL > AGPL/proprietary (kann referenziert, nicht kopiert werden) |
| **Code Reusability** | 15% | Self-contained, keine exotischen Dependencies |
| **Edge-Case Coverage** | 10% | Issues + PRs zeigen entdeckte + gefixte Edge-Cases |
| **Community Signal** | 5% | Aktive Issues, recent PRs, Contributor-Count |

Lies die README und die echte SKILL.md (oder Äquivalent) von jedem — niemals nur nach Titel scoren.

### Phase 4 — Pick die Top 3

Wähle die 3 höchstgescorten Candidates. **Niemals auf 3 auffüllen, wenn ehrlich weniger da sind.** Wenn nur 1-2 starke Candidates existieren, surface sie und sag klar: *"Nur N starke Candidates. Pattern ist ehrlich greenfield."* Foundation v0 wird dann aus allgemeinen agentic Conventions + Users Kontext gebaut.

### Phase 5 — Das stärkste Pattern extrahieren

Über die Top 3 (oder weniger) destillieren, was sie teilen + wo sie divergieren:

- **Common Skeleton:** welche Sections haben alle?
- **Trigger-Phrase-Patterns:** wie framen sie die Description?
- **Input-Shape:** welche Daten brauchen sie?
- **Output-Shape:** was produzieren sie?
- **Edge-Case-Handling:** welche weirden Cases decken sie ab?
- **Anti-Patterns, die explizit genannt werden:** was vermeiden sie explizit?

Das wird die "Extracted Pattern" Section des Outputs.

### Phase 6 — Foundation SKILL.md v0 drafted

Nutze das extracted Pattern + Users Kontext + allgemeine Best Practices, um eine Starter-SKILL.md zu drafted. Das ist **v0** — nicht final. Der User wird forken, Trigger-Phrases customizen, seine Tools einsetzen, Voice anpassen.

Die Foundation v0 sollte haben:
- Frontmatter (name + description mit Placeholder-Triggern)
- Origin-Paragraph (Placeholder für Users Pain-Story)
- What it produces (extracted Shape)
- Process (geordnete Phasen, aus den besten der 3 gezogen)
- Edge Cases (Union der Edge-Cases aus den 3)
- Anti-Patterns (die stärksten Anti-Patterns aus den 3)
- Voice (Placeholder für User)
- Demo Mode (empfohlene Convention)

## Output (das 3-Section Research-Briefing)

```markdown
## 🔎 Top 3 Existing Solutions

### 1. [Repo name] · [stars]⭐ · [license] · [last-commit-date]
**Link:** https://github.com/[owner]/[repo]
**Was es macht:** [1-Zeilen-Summary, spezifisch]
**Key Pattern:** [das stärkste Pattern, das dieses Repo demonstriert — spezifisch, nicht generisch]
**Edge-Cases handled:** [2-3 notable Edge-Cases, die dieses Repo deckt]
**Weakness:** [1 Sache, die dieses Repo nicht macht, die du eventuell brauchst]
**Score:** 8.2/10

### 2. [Repo name] · ...
[gleiche Struktur]

### 3. [Repo name] · ...
[gleiche Struktur]

---

## 🧩 Extracted Pattern

**Common Skeleton über die Top 3:**
→ [Section X ist universell — alle haben sie]
→ [Section Y ist consistent — Pattern ist Z zu tun]

**Trigger-Phrase-Pattern:**
→ [Welche Sprache sie im Description-Feld nutzen — z.B. "Use this skill when..."]
→ [Pattern: Trigger umfassen sowohl EN als auch DE Phrasen / sowohl Verb-led als auch Noun-led Queries]

**Input-Shape:**
→ [Welche Daten der Skill braucht — Liste]
→ [Wie sie mit fehlenden Inputs umgehen — Fallback-Chain]

**Output-Shape:**
→ [Common Output-Struktur — Markdown-Sections, Code-Blocks, etc.]

**Edge-Case-Handling:**
→ [Die 3-5 Edge-Cases, die es wert sind, wortwörtlich zu übernehmen]

**Anti-Patterns (worth keeping):**
→ [Die "niemals X" Rules aus den Top 3]

---

## 📝 Foundation SKILL.md (Draft v0)

```markdown
---
name: <your-skill-name>
description: [Draft-Description mit Placeholder-Triggern — User customizet]
---

# <Your Skill Title> (<Co-Star>'s Pattern, codified)

> [Placeholder-One-Liner — beschreibe den Value]

## Origin
[Placeholder — schreib hier die Pain-Story deines Teams. Beispiel-Pain aus Top-3 Research: <eine Zeile>.]

## Was dieser Skill macht
[Aus extracted Pattern gedrafted — User passt an]

## Inputs
[Aus extracted Pattern gedrafted]

## The Process
[Phase-by-Phase, aus extracted Pattern gedrafted]

## Output (das Template)
[Aus extracted Pattern gedrafted]

## Quality Bar
[Aus extracted Pattern gedrafted]

## Anti-Patterns (NIEMALS machen)
[Aus Top 3 gezogen]

## Edge Cases
[Aus Top 3 gezogen + eigene Kontext-Placeholders]

## Voice
[Placeholder]

## Demo Mode
[Empfohlene Convention]
```

---

**Next Move:** Fork Pattern von `[Top-1 Repo]` für Trigger-Phrasing + Input-Handling. Voice + Tools an deinen Kontext adapten. 3× manuell testen vor dem Commit. Re-run `skill-finder` für den *nächsten* Skill, bevor du ihn baust.

*[Demo Mode — using fixture results]* (nur bei Demo)
```

## Quality Bar (wie "gut" aussieht)

**Auto-Accept das Briefing wenn:**
- 3 Candidates surfaced mit allen Metadaten (Stars, License, Last-Commit, Link) — oder weniger mit klarer Acknowledgment
- Jeder Candidate hat: 1-Zeilen-Summary, Key Pattern, Edge-Cases, Weakness
- Extracted Pattern ist spezifisch (nicht "alle haben ein Description-Feld")
- Foundation v0 ist komplett: Frontmatter + alle Major Sections gedrafted
- Einzelne Next-Move-Action-Line am Ende

**Auto-Reject (Regenerate) wenn:**
- 3 Candidates surfaced, aber einer ist klar weak, nur um den Slot zu füllen
- Extracted Pattern ist generisch ("sie nutzen Markdown")
- Foundation v0 hat obvious Gaps (fehlende Sections)
- Top-1 hat inkompatible License, aber Skill hat trotzdem Code kopiert
- Keine Next-Move-Action

**User fragen wenn:**
- Topic vage ist (Phase 1)
- Zero Candidates gefunden (confirm: ist das wirklich greenfield, oder hat die Suche was verpasst?)
- Mehrere Licenses non-permissive (confirm Reference-Only vs. Fork-able)

## Anti-Patterns (NIEMALS machen)

- **Niemals Links ohne Patterns dumpen.** Jeder Link muss mit einer 1-Zeilen "was ist das Key Pattern hier" kommen.
- **Niemals Code wortwörtlich kopieren, wenn License non-permissive.** License pro Candidate surfacen. Wenn GPL/AGPL/proprietary → nur Pattern referenzieren, nicht forken.
- **Niemals 10 Candidates picken.** Drei. Best three. Wenn weniger existieren, sag's.
- **Niemals die finale SKILL.md des Users schreiben.** Foundation v0 only. Sein Skill = seine Voice + sein Kontext.
- **Niemals das Lesen der echten SKILL.md/README skippen.** Titel reicht nicht. Lies den Content.
- **Niemals ein archiviertes Repo empfehlen.** Active only.
- **Niemals den offiziellen Anthropic-Skill verpassen, wenn einer existiert** für angrenzendes Pattern. Lead damit.

## Edge Cases

| Case | Handle |
|---|---|
| Zero Strong Matches | Nicht padden. Surface 1-2, wenn sie existieren, oder state: *"Pattern ist ehrlich greenfield. Foundation v0 aus agentic Conventions + deinem Kontext gebaut."* |
| Alle Candidates non-permissive License | Nur Patterns referenzieren. Kein Code kopieren. Foundation v0 aus Pattern-Knowledge bauen, nicht aus Code. |
| Topic zu vage | Genau eine Disambiguation-Frage stellen vor dem Suchen. Keine vagen Queries suchen. |
| Anthropic-Official Skill für exaktes Topic existiert | Lead damit. Nicht weiter wider suchen, bevor du es flaggst. *"`anthropics/skills/<skill>` macht genau das schon — start there."* |
| Topic ist ein Meta-Skill (Skill für Managing Skills) | Surface `mcp-builder` aus Anthropics offiziellem + das Meta-Pattern aus genau diesem Skill. |
| Mehrere konkurrierende Patterns (kein klarer Winner) | Surface alle 3, name den Trade-Off explicit. User picked. |
| Repo wirkt abandoned, aber Pattern ist Gold | Include mit Note: *"Repo inaktiv seit X, aber Pattern ist stark. Worth lifting + lokal maintainen."* |
| User's interne/private Repos relevant | Include mit Note, dass sie internal-only sind. |
| User fragt während eines laufenden Skill-Builds (Mid-Flight) | Skill-Finder retroaktiv laufen lassen. Manchmal findet er eine existierende Lösung, für die es sich lohnt, den aktuellen Versuch abzubrechen. |

## Voice

- **Research-Analyst-Tone.** Lead mit den Picks, end mit der Action.
- **Kein Filler.** Kein "ich hab das hier Interessantes gefunden...". Nur: Candidate, Pattern, Score.
- **Direkt.** Kein Hedging, wenn ein Pattern klar ist. Keine False-Certainty, wenn's nicht klar ist.
- **EN/DE-Mix natürlich** wenn User in Mixed-Env arbeitet.

## Integration Hooks (Chain mit anderen Skills)

- **Pre-Step für JEDEN neuen Skill-Build** — das ist der Skill, der vor jedem anderen Skill läuft, der je gebaut wird
- **Rekursiv:** wenn extracted Pattern Routing zu anderen Skills enthält, suggest die auch
- **Downstream:** Foundation v0 aus diesem Skill ist der Input für die Customization des Users → finaler SKILL.md Commit
- **Schedule-Pair:** Kein Cron. Immer Event-Triggered (wenn der User eine neue Skill-Idee hat).

## Demo Mode

Wenn kein GitHub-API-Access (Rate-Limited oder offline), nutze `demo-fixtures.md` für Sample-Search-Results. Demo-State geflaggt: `[Demo mode — using fixture results]`.

## Wann schedulen

**Kein Cron-Kandidat.** Pure Event-Triggered.

Aber: kann in den **Agency-Onboarding-Flow** embedded werden — wenn ein neues Teammitglied seinen ersten Skill vorschlägt, läuft dieser Skill als Check ("bevor du baust, lass mich dir zeigen, was existiert"). Embedded Best Practice als Habit.

## Success Metrics

- **Fork-Rate:** % der Male, in denen der User tatsächlich ein Pattern aus Search-Results forkt (vs. trotzdem von Null starten). Target: 70%+.
- **Skill-Build Speed:** Zeit von "ich will X bauen" bis v1 SKILL.md commited. Target: 1-3 Stunden (runter von 6-12).
- **Edge-Case Discovery Rate post-Launch:** wie oft trifft der User in Production auf einen Edge-Case, der nicht in seiner Foundation v0 war? Sollte Richtung Null trenden (weil die Search-extracted Edges schon eingebaut sind).
- **Unique-vs-Existing Ratio:** % der neuen Skill-Builds, die ehrlich greenfield sind vs. Forks. Healthy: 30% greenfield, 70% Forks-with-Customization.

---

**Customize für deine Agentur.** Dieser Skill ist der stack-agnostischste der sieben — die Customizations sind subtil aber meaningful:
- Füg deine private GitHub-Org als Search-Surface hinzu
- Setze die Scoring-Thresholds deines Teams (Stars-Floor, Recency-Cutoff, License-Rules)
- Define den Style deines Foundation v0 Templates (deine Voice, deine Mandatory Sections, deine Frontmatter-Conventions)
- Konfiguriere, wo Foundation v0 gespeichert wird (nur inline? Auto-Create File? Push als PR?)

Öffne `CUSTOMIZE.md` für den 7-Fragen-Conversation-Starter. 3 Minuten.
