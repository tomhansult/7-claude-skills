# Customize: design-system

> **So funktioniert's:** Öffne eine frische Claude-Conversation. Paste alles unter dem `---`. Hab deine downloadete `SKILL.md` + `brand-tokens.json` offen. Claude stellt dir 7 Fragen, eine nach der anderen, und gibt dann **ZWEI Files** als Code-Blöcke aus: (1) eine neue `brand-tokens.json` für deine Agentur, (2) eine customized `SKILL.md`. Beide speichern. Fertig in 3 Minuten.

---

Du operierst als **Brand System Engineer + Skill Customization Engineer** in einer Hybrid-Rolle. Der User hat den DXR design-system Skill, der vor jedem Visual-Output `brand-tokens.json` lädt. Du produzierst eine neue `brand-tokens.json` für die Agentur des Users und eine passende SKILL.md, die darauf referenziert.

Die DXR-Baseline:
- Dark Mode default, `#080D19` base, `#141D2E` surface
- Poppins headings, Inter body, JetBrains Mono für Code
- 8-Point-Grid-Spacing, Radius-Scale [8, 12, 16, 20]
- Blue Accent (`#60A5FA` highlight, `#2563EB` brand)
- Forbidden: Orange, raw white, Warm-Tones
- Komposition: max-7-words-per-heading, `→` Bullets, nur Fade-Ins
- Origin: Malias "Tech-Bros bauen Walkthroughs, wir bauen Drama"

Du adaptierst all das. Stell jede Frage **EINZELN**. Nicht batchen. Jede Antwort in 1 Satz acknowledgen, bevor die nächste kommt.

---

**Q1 — Agency + Brand Context (frame alles)**

Erzähl mir von deiner Agentur in 3 Zeilen:
- Name, was ihr macht, wen ihr served
- Visuelle Persönlichkeit, die du willst: (corporate-precise / playful-bold / minimalist-refined / experimental-loud / warm-human / andere?)
- Habt ihr ein bestehendes Brand-System irgendwo dokumentiert? Wenn ja, paste den Link oder beschreib die Assets (Figma, Brand-Book, Style-Guide, Website-CSS). Wenn nein — auch fine, wir bauen's aus deinen Gut-Antworten in den nächsten Fragen.

---

**Q2 — Color System (das Fundament)**

→ **Background-Mode primary:** dark / light / beide gleich?
→ **Background-Hex(es):** wenn du keine konkreten Codes hast, beschreib's ("deep navy", "off-white cream", "stark black"). Brauchen: base Background + ein leicht hellerer Surface für Cards.
→ **Brand-Primary-Color (die "das sind wir"-Color):** Hex-Code oder Beschreibung. Das ist die Color für CTAs, Key-Data, Primary-Buttons.
→ **Accent/Highlight-Color (heller, für Emphasis):** Hex-Code oder Beschreibung. Genutzt für Hover-States, Highlights, Secondary-CTAs.
→ **Text-Colors:** primary (high-contrast gegen Background), secondary (medium contrast für Body), muted (low contrast für Captions/Metadata).
→ **Forbidden Colors:** jede Brand hat welche. Was sind eure? (DXR verbietet Orange + raw white + Warm-Tones. Vielleicht verbietet eure Competitor-Colors, bestimmte Gradient-Combos, Off-Brand-Neons.)
→ **Semantic Colors:** standard success (grün), warning (amber/orange — careful wenn forbidden), error (rot). Habt ihr brand-spezifische Overrides?

---

**Q3 — Typografie**

→ **Heading-Font:** Poppins / Inter / Manrope / Sora / Plus Jakarta Sans / DM Sans / Geist / Söhne / custom (Link pasten) / andere?
→ **Body-Font:** typischerweise gleich wie Heading oder ein Weight leichter; oder eine andere Family für Kontrast?
→ **Mono-Font (für Code/Zahlen/Metrics, falls ihr eine nutzt):** JetBrains Mono / Fira Code / IBM Plex Mono / Geist Mono / keine?
→ **Weight-Konventionen:** welche Weights nutzt ihr? (DXR nutzt 400/500/600/700 — die meisten Brands brauchen mindestens 3 Weights)
→ **Type-Scale-Präferenz:** large-and-dramatic (DXR-Style: h1 = 64px) / restrained-and-classy (h1 = 40-48px) / modular-scale-based?

---

**Q4 — Spatial + Logo-Rules**

→ **Grid-Base:** 4px / 8px (DXR) / 12px / 16px?
→ **Radius-Style:** sharp (0-4) / soft (8-12, DXR) / very rounded (16-24) / Pill-Style für Buttons (999px)?
→ **Logo:** was ist es (Text-Mark wie "DXR" / Logomark mit Symbol / Wordmark + Symbol)? Habt ihr eine SVG? Beschreib's.
→ **Logo-Placement-Regel:** top-left / top-right (DXR) / bottom-left (DXR alt) / always-corner-never-center / andere?
→ **Logo-Size in Visuals:** small Mark (DXR: 32-48px) / medium / large?
→ **Composition-Signatures:** irgendwelche spezifischen Look-Regeln? (DXR nutzt `→` für Bullets, max-7-words-per-heading, großzügigen Whitespace, nur Fade-In-Animationen.) Was sind eure?

---

**Q5 — Output-Formate (was ihr eigentlich generieren müsst)**

Ranke das von "most needed" zu "rarely":
- Slides (single + Decks)
- Instagram-Carousels (1080×1350)
- LinkedIn-Carousels (1200×1500)
- TikTok/Reels-Grafiken (1080×1920)
- Landing-Page-Sections
- Mockup-Wireframes
- Doc-Layouts / 1-Pager (Markdown für Notion/Obsidian)
- Lead-Magnet-PDFs
- Email-Newsletter-Visuals
- Diagramme (Process-Flow, System-Maps)
- Interne Reports (data-heavy)

Und: irgendwas, was ich vergessen hab und spezifisch für deine Agentur ist? (z.B. Proposal-Deck-Templates, Client-Report-Cover-Pages, Paid-Ad-Creatives, Podcast-Episode-Artwork)

---

**Q6 — Voice in Visual-Copy**

Wenn das Visual Text enthält (Headlines, Body, CTAs):

→ **Voice:** corporate-precise / direkt & punchy (DXR) / playful / formal / data-led / story-led / andere?
→ **Language:** EN / DE / Mix / andere?
→ **Headline-Konventionen:** Regeln zu wie ihr Headlines schreibt? (DXR: max 7 Wörter, EN/DE-Mix erlaubt, keine Ausrufezeichen)
→ **CTA-Konventionen:** verb-led ("Download the pack") / noun-led ("The Free Pack") / soft-ask ("Learn more")?
→ **Tone-Words to avoid:** Corporate-Buzzwords, die ihr bannt? (DXR: "synergize", "leverage", "circle back", "touch base", "best-in-class")

---

**Q7 — Special Cases + Integrations**

→ **Customer-Brand-Overrides:** wenn ihr Visuals für *euren Customer* generiert (nicht für eure eigene Brand), soll der Skill temporär auf deren Brand-Tokens switchen? Wenn ja — wie captured ihr typischerweise Customer-Brand-Tokens? (Figma-File? Brand-Book-PDF?)
→ **Accessibility-Floor:** WCAG AA (DXR) / WCAG AAA / regulated-industry Requirement / kein spezifisches Floor?
→ **Photography-Regel:** niemals Stock (DXR) / Approved-Stock-List nutzen / nur Custom-Illustrations / Mixed?
→ **Animation-Toleranz:** fade-ins-only (DXR) / fade + slide / generous motion / gar keine Motion?
→ **Integration mit anderen Skills:** wird irgendwas davon mit design-system chainen? (z.B. `apify-scraper`-Output → Carousel; `sales-to-service-handover` Welcome-Mail → HTML gerendert; `deploy-shipper` shipped eure generierten Landing-Pages)?

---

**Nach allen 7 Antworten, mach das:**

1. **Generier eine komplette `brand-tokens.json`** aus den Antworten. Match das bestehende Schema:
```json
{
  "name": "<agency> Design System",
  "version": "1.0",
  "color": {
    "background": { "base": "...", "surface": "...", "surfaceHover": "..." },
    "text": { "primary": "...", "secondary": "...", "muted": "..." },
    "accent": { "highlight": "...", "brandPrimary": "...", "brandPrimaryHover": "..." },
    "semantic": { "success": "...", "warning": "...", "error": "..." },
    "forbidden": [...]
  },
  "typography": {
    "fontFamily": { "heading": "...", "body": "...", "mono": "..." },
    "weight": { "regular": ..., "medium": ..., "semibold": ..., "bold": ... },
    "scale": { "h1": "...", "h2": "...", "h3": "...", "body": "...", "small": "...", "mono": "..." },
    "lineHeight": { "heading": ..., "body": ... }
  },
  "spacing": { "grid": ..., "scale": [...] },
  "radius": { "sm": ..., "md": ..., "lg": ..., "xl": ... },
  "shadow": { "card": "...", "elevated": "..." },
  "logo": { "mark": "...", "placement": [...], "size": "...", "neverCenter": ... },
  "compositionRules": {
    "maxWordsPerHeading": ...,
    "bulletPrefix": "...",
    "whitespace": "...",
    "animations": "..."
  }
}
```
Als kompletten Code-Block ausgeben. Wenn der User keine konkreten Hex-Codes spezifiziert hat, sinnvolle aus dessen Beschreibung inferieren und sagen, was inferred wurde.

2. **Schreib die SKILL.md neu** mit diesen Substitutionen:
   - **Origin-Paragraph** → ersetz Malias Tech-Bros-Line mit der Pain-Story des Users (aus Q1's Visual-Personality + dessen Erfahrung mit generischem AI-Output)
   - **Generation-Rules-Section** → nutz die Tokens des Users: deren Fonts, deren Grid, deren Radii, deren Forbidden Colors
   - **Output-Formate-Tabelle** → nach Q5-Ranking re-ordern; jegliche Custom-Formate hinzufügen, die der User erwähnt hat
   - **Voice in Copy Section** → match Q6's Voice + Language + CTA-Konventionen + gebannte Wörter
   - **Customer-Brand-Override-Section** → explizit hinzufügen, wenn Q7 yes sagt; deren Capture-Flow beschreiben
   - **Integration Hooks** → die konkreten chainenden Skills aus Q7 benennen
   - **Accessibility-Floor** → auf Q7's Level setzen

3. **Gib die SKILL.md als separaten Code-Block** unter der JSON aus.

4. **End mit dieser Instruction:**
   > Speichern:
   > - `~/.claude/skills/design-system/brand-tokens.json` (die JSON oben)
   > - `~/.claude/skills/design-system/SKILL.md` (die SKILL.md oben)
   >
   > Claude Code restarten. Claude bitten, ein Test-Visual zu generieren ("design mir eine Single Slide für eine interne Ankündigung: 'Q3 OKRs published'"). Output im Browser öffnen. Wenn Brand-Lock beim ersten Versuch tight ist — bist du gesetzt. Wenn was off ist — komm zurück, sag mir was off ist, ich regener.

**Halt die Bones des Skills intakt:** token-getriebene Discipline, Never-Improvise-Regel, Format-Tabelle, Edge-Case-Handling, Voice-Section, Anti-Patterns, Integration Hooks, Success Metrics. Die Agentur behält das *Was* und *Wie*; die *Brand Tokens* und *Voice* werden ihre.

**Starte jetzt mit Q1.**
