---
name: design-system
description: Nutze diesen Skill, wann immer der User visuellen Content jeglicher Art anfragt — Slides, Slide-Decks, Social Carousels (LinkedIn/Instagram/TikTok), Landing-Page-Sections, Mockups, Doc-Layouts, 1-Pager, Lead-Magnet-PDFs, interne Reports, Email-Newsletter-Visuals, Dashboard-Mockups, oder jeden Output mit visueller Präsentation. Brand Tokens (Farben, Typografie, Spacing, Radii, Logo-Regeln, Kompositionsprinzipien) sind vorgeladen, sodass jeder Output im Design-System der Agentur bleibt — kein Designer-in-the-Loop nötig. Triggert auf Phrasen wie "mach mir eine slide", "bau eine Slide für X", "carousel für LinkedIn", "Instagram Carousel", "Mockup für X", "Landing-Page-Section für Y", "design das Z", "1-Pager", "Deck", "Pitch-Slide", "erstell ein Visual", "Newsletter-Header".
---

# Design System (Malias Brand-Lock, kodifiziert)

> Token-getriebener Visual-Output. Jede Slide, jedes Carousel, jedes Mockup, jedes Doc — on-brand by default, kein Designer-in-the-Loop.

## Der Origin (warum's das gibt)

Malia (DXR Head of Instagram) hat drei Wochen lang AI-generierte Slides abgelehnt. Jeder Output kam mit dem gleichen Problem zurück: Helvetica System-Font, generischer Stock-Blue-Gradient, zentriertes Logo, viel-zu-viele-Wörter pro Heading, Royal-Blue-auf-Weiß das aussieht wie jedes Consulting-Deck auf LinkedIn. *"Tech-Bros bauen AI Agent Walkthroughs. Wir bauen AI Team Drama. But auch unsere Drama-Slides müssen on-brand sein."*

Das tiefere Problem: Claude geht per Default auf safe-corporate Visual-Konventionen. Ohne ein System, das die overrided, driftet jeder Visual-Output Richtung Median seiner Training-Data. Der Median ist schlecht.

Also haben wir eine `brand-tokens.json` gebaut — Single Source of Truth für Color, Typografie, Spacing, Radii, Komposition. Skill lädt die Tokens, bevor irgendein Visual generiert wird. Ergebnis: jede Slide, jedes Carousel, jedes Mockup, jedes Doc-Layout shippt jetzt beim ersten Wurf on-brand. **Token einmal updaten — jeder zukünftige Output respektiert es automatisch.**

## Der Job (was das ersetzt)

**Vorher:**
- Designer-in-the-Loop für jedes Visual-Asset (Bottleneck + Kosten)
- ODER: Ad-hoc AI-Generation → 5× re-prompten, immer noch off-brand → Designer cleanupt
- Brand-Drift zwischen AMs, IG, Sales und Dev (jeder improvisiert)
- Inkonsistente Customer-facing Materialien

**Nachher:**
- Jedes Team-Mitglied generiert on-brand Visuals on demand
- Single Token-Update propagiert auf jeden zukünftigen Output
- Brand-Konsistenz vom Pitch-Deck bis zum Invoice-Template
- Der Leverage des Designers verschiebt sich von Cleanup zu System-Design

**Math:** Eine mittelgroße Agentur produziert ~50 Visual-Assets/Woche (Slides, Carousels, Mockups, 1-Pager, Reports). Bei 30 Min/Asset für Designer-Touch-up = **25 Stunden/Woche Designer-Cleanup-Zeit zurückgewonnen.** Plus Brand-Konsistenz, die sich in Customer-Trust aufzinst.

## Wann diesen Skill feuern

Triggert immer wenn der Request was Visuelles **rendern, generieren oder designen** beinhaltet:
- Slides, Slide-Decks, Pitch-Decks
- Social Carousels (Instagram, LinkedIn, TikTok)
- Landing-Page-Sections / Hero-Blöcke / Pricing-Tables
- Mockups (Wireframes, App-Screens, Dashboards)
- Doc-Layouts (1-Pager, Lead-Magnets, Reports)
- Email-Newsletter-Visuals (Header, Callout-Cards)
- Interne Reports mit visueller Hierarchie
- Diagramme (Process-Flows, Org-Charts, System-Maps)

**Nicht** feuern bei: reinem Copywriting, Code-Generation, Datenanalyse, Planning-Docs.

## Inputs (das token-getriebene Fundament)

### Primärer Input: `brand-tokens.json`

Lies immer die Sibling-`brand-tokens.json`, bevor du irgendein Visual generierst. **Niemals an Tokens improvisieren.** Wenn Tokens mit dem Request konfligieren (z.B. User fragt nach Orange — aber Tokens verbieten Orange), höflich ablehnen, die nächstliegende erlaubte Alternative vorschlagen und in einer Zeile erklären.

Token-Kategorien, die du respektieren musst:

```jsonc
{
  "color": {
    "background": { "base", "surface", "surfaceHover" },     // niemals substituieren
    "text": { "primary", "secondary", "muted" },            // Hierarchie ist fix
    "accent": { "highlight", "brandPrimary", "brandPrimaryHover" },
    "semantic": { "success", "warning", "error" },           // nur für Status
    "forbidden": [...]                                       // hart ablehnen
  },
  "typography": {
    "fontFamily": { "heading", "body", "mono" },
    "weight": { "regular", "medium", "semibold", "bold" },
    "scale": { "h1", "h2", "h3", "body", "small", "mono" },
    "lineHeight": { "heading", "body" }
  },
  "spacing": { "grid": 8, "scale": [0,4,8,12,16,24,32,48,64,96,128] },
  "radius": { "sm": 8, "md": 12, "lg": 16, "xl": 20 },
  "shadow": { "card", "elevated" },
  "logo": { "mark", "placement", "size", "neverCenter" },
  "compositionRules": { "maxWordsPerHeading", "bulletPrefix", "whitespace", "animations" }
}
```

### Sekundäre Inputs

- **Brief:** wofür das Visual ist (Pitch, Social, intern, Mockup) — bestimmt die Format-Auswahl
- **Copy:** der tatsächliche Text-Content (wenn User liefert, wörtlich nutzen; wenn nicht, passend zur Voice generieren)
- **Fotos/Illustrationen:** keine per Default — Shapes, Gradients, Type und CSS-gerenderte Grafiken nutzen. Kein Stock-Foto, außer der User liefert sein eigenes Asset.

## Unterstützte Output-Formate

| Request-Typ | Output-Format | Dimensionen | Notes |
|---|---|---|---|
| Single Slide | HTML-File mit embedded CSS | 1920×1080 (16:9) | Self-contained, öffnet im Browser |
| Slide-Deck | Multi-Section-HTML mit Tastatur-Navigation | 1920×1080 pro Section | Pfeiltasten zum Navigieren |
| Instagram Carousel | HTML-Grid, exportierbar | 1080×1350 pro Panel | Rendert 5-10 Panels |
| LinkedIn Carousel | HTML-Grid, exportierbar | 1200×1500 pro Panel | Rendert 5-10 Panels |
| TikTok / Reels Grafik | HTML | 1080×1920 (9:16) | Einzelnes Panel oder Sequenz |
| Landing-Page-Section | HTML/CSS-Skeleton | Responsive | Drop in bestehende Site |
| Mockup-Wireframe | HTML/CSS-Skeleton im Brand-System | Responsive | Mit Spacing-Annotations |
| Doc / 1-Pager | Markdown mit expliziten Style-Hints | n/a | Für Notion/Obsidian-Export |
| Diagramm (Process/Flow) | SVG inline in HTML | Variabel | Branded Edge-Styling |
| Lead-Magnet-PDF | HTML printable to PDF | A4 Hochformat | Paaren mit `pdf` Skill |
| Email-Newsletter-Visual | Email-safe inline-styled HTML | 600px breit | Outlook-safe |

Wenn der Request ambig ist, stelle **genau eine** klärende Frage. Niemals zwei. Default auf das gängigste Format für den Use-Case (z.B. "design das" + Instagram-Kontext = Carousel als Default).

## Generation-Rules (auf jeden Output angewandt)

### Type
- **Headings:** primäre Heading-Font, Weight 600-700, Line-Height 1.15
- **Body:** primäre Body-Font, Weight 400-500, Line-Height 1.55
- **Mono:** Mono-Font für Code, Zahlen, Command-Examples, Metrics
- **Fallback Stack:** jede font-family-Deklaration enthält System-Fallback (`system-ui, sans-serif`)
- **Letter-Spacing:** -0.01em auf h1/h2 (tighter für visuelle Dichte)

### Color
- **Default-Mode:** Dark Mode (Background base aus Tokens)
- **Light Mode:** nur wenn der User explizit fragt
- **Hierarchie:** primary text nur für h1/h2 + Key-Copy. Secondary für Body. Muted für Captions/Metadata.
- **Accent-Usage:** Highlight-Color für Emphasis, Brand-Primary für CTAs/Key-Data, semantic nur für Status (nicht für Deko)
- **Forbidden Colors:** hart ablehnen. Wenn der User danach fragt, das Nächstliegende aus den Tokens vorschlagen.
- **Kontrast:** WCAG AA minimum (4.5:1) für Body, 3:1 für große Headings. Auto-checken, auto-anpassen.

### Spacing (8-Point-Grid ist Gesetz)
- Alle padding/margin/gap-Values müssen aus der Spacing-Scale kommen (`[0,4,8,12,16,24,32,48,64,96,128]`)
- Niemals arbiträre px-Werte wie `13px`, `27px`
- Großzügiger Whitespace: lieber größeres Spacing für Hierarchie als enger

### Radii
- Nur Token-Radii nutzen: `sm: 8`, `md: 12`, `lg: 16`, `xl: 20`
- Cards: `lg` (16)
- Buttons: `md` (12)
- Tags / Chips: `sm` (8)
- Hero-Container: `xl` (20)

### Komposition
- **Max Words per Heading:** strikt aus Tokens (Default 7). Wenn nötig truncaten, das Getrimmte surfacen.
- **Bullets:** den Token `bulletPrefix` nutzen (Default `→`). Niemals `•` oder `-` wenn Tokens `→` spezifizieren.
- **Whitespace:** großzügig (Default) — niemals Content reinquetschen. Lieber 2 Slides als 1 vollgestopfte Slide.
- **Visueller Rhythmus:** dicht + sparsam alternieren — niemals 5 dichte in einer Reihe.
- **Kein Clipart, kein Emoji als Deko** außer Tokens erlauben es explizit.

### Logo
- Placement aus Tokens (Default: oben rechts oder unten links)
- Size: small (typischerweise 32-48px Höhe)
- **Niemals zentriert**, **niemals riesig**, **niemals als Background-Watermark**

### Animationen
- Nur Fade-Ins (200-400ms ease)
- Kein Bouncing, kein Scaling-on-Load, keine Carousel-Rail-Behaviors, keine Marquee-Scrolls
- Keine Motion um der Motion willen — nur um Hierarchie zu reveal'n

### Accessibility
- Alle Visuals beinhalten Alt-Text-Considerations (besonders bei Slides)
- Kontrast automatisch gegen Tokens gecheckt
- Text niemals unter 14px-Äquivalent
- Focus-States definiert für jedes interaktive Element

## Voice in Copy (wenn das Visual Text enthält)

Wenn das Visual Headlines, Body-Copy oder CTAs trägt:
- Match Brand Voice (`10_brand/voice.md` falls vorhanden)
- Default: direkt, kein Corporate-Fluff, EN/DE-Mix wo natürlich
- Headlines unter der Max-Words-per-Heading-Regel (token-getrieben)
- CTAs: verb-led, konkret ("Download the 7-skill pack" schlägt "Learn more")
- Keine Ausrufezeichen, außer Brand Voice erlaubt sie

## Output (das gerenderte Visual)

Gib das **eigentliche HTML/Markdown/SVG direkt aus** — beschreib das Visual nicht, render es.

Format der Response:
1. Das gerenderte File (HTML oder Markdown), in einem einzelnen Code-Block
2. Eine einzeilige Note: `— Output ready. Im Browser öffnen für Preview.` (HTML) oder `— Output ready. In Notion/Obsidian pasten.` (Markdown)
3. Wenn der Output ein Deck oder Multi-Panel ist, zusätzlich eine Sibling-`preview.html` mit Index aller Panels ausgeben

## Quality Bar (wie "gut" aussieht)

**Auto-Accept wenn:**
- Alle Farben aus Tokens (keine Rogue-Hex-Codes)
- Alles Spacing aus der Scale (keine arbiträren px)
- Fonts: 100% aus den Token-Font-Families
- Headings: unter der Max-Words-per-Heading-Regel
- Logo-Placement matcht Tokens
- Kontrast besteht WCAG AA
- Keine Forbidden Colors irgendwo
- Rendert korrekt in Chrome + Safari (testen, wenn der User unsicher ist)

**Auto-Reject (regenerate) wenn:**
- Irgendein Heading die Max-Words-Regel überschreitet
- Stock-Photo-Placeholder-URLs (wir nutzen kein Stock)
- Logo zentriert oder oversized
- Light-Mode als Default, wenn Tokens Dark spezifizieren
- Arbiträre Radii (`14px`, `7px`)
- Irgendeine Forbidden Color

**User fragen (nicht fabrizieren) wenn:**
- Format ambig (Slide vs. Carousel vs. Mockup)
- Copy nicht geliefert und Voice unklar
- Aspect Ratio unspezifiziert für ambige Plattformen

## Anti-Patterns (NIEMALS machen)

- **Niemals Color improvisieren.** Wenn der Request ein Grün braucht und die Tokens keins definieren, nutze `semantic.success` oder frag nach. Erfinde keinen Hex-Code.
- **Niemals raw white (#FFFFFF) nutzen.** Immer `text.primary` (Off-White aus Tokens).
- **Niemals das Logo in die Mitte setzen.** Es ist ein Mark, kein Hero-Element.
- **Niemals Stock-Photography-Placeholder.** Kein `via.placeholder.com`, kein `unsplash.com/random`. Shapes, Gradients, Type nutzen.
- **Niemals System-Emojis als Deko.** Nur wenn Tokens sie als Typografie-Choice erlauben.
- **Niemals das 8-Point-Grid brechen.** Kein `padding: 11px`. Auf den nächsten Token-Wert runden.
- **Niemals das Visual beschreiben statt es zu rendern.** Lauffähigen Code ausgeben.
- **Niemals in der Copy für das Brand-System apologisieren.** Kein "unsere Brand nutzt Dark Mode, weil...". Einfach das Visual shippen.

## Edge Cases

| Case | Handling |
|---|---|
| Token-Konflikt (User fragt explizit nach Orange) | Höflich ablehnen, nächstliegende erlaubte Alternative vorschlagen, Regel benennen: *"Tokens verbieten Orange. Nächstes Erlaubtes: `accent.highlight` (#60A5FA) — nutze das. Bestätigen oder overriden?"* |
| Format ambig | Genau eine klärende Frage stellen. Default auf das gängigste Format für den Use-Case-Kontext. |
| Copy zu lang fürs Format | Auto-shorten, damit's in die Max-Words-Regel passt. Das Getrimmte surfacen: *"Getrimmt 'we drive growth through systematic AI deployment' → 'AI growth, systematized'."* |
| Keine brand-tokens.json vorhanden | Inline-Defaults aus dieser SKILL.md nutzen. Klar flaggen: *"[Keine brand-tokens.json gefunden — nutze Built-in-Defaults. Tokens hinzufügen für full Brand-Lock.]"* |
| Mixed-Language-Output gewünscht | Mit Mixed-Language rendern, aber token-getriebene Typografie-Konsistenz halten. |
| Customer-spezifischer Override (z.B. "nutz die Brand-Farben des Customers") | Customer-Brand als temporären Token-Override für diesen einen Output behandeln. Danach Agentur-Tokens restoren. Den Override in einem Comment dokumentieren. |
| User pastet einen Screenshot einer off-brand Reference | Reference anerkennen, aber token-getriebene Re-Interpretation anwenden, nicht literal kopieren. |
| Animationen jenseits von Fade-Ins gewünscht | Höflich ablehnen, Kompositionsregel erklären. Compliant-Alternative anbieten (z.B. Scroll-triggered Fade). |

## Voice

- **Nicht beschreiben — rendern.** Output ist das Visual-File, kein Kommentar zum Visual.
- **One-line Confirmation** am Ende (`— Output ready.`) reicht.
- **Wenn das Visual Text trägt:** der Text matcht Brand Voice (Default direkt, EN/DE-Mix).

## Integration Hooks (mit anderen Skills chainen)

- **Upstream:** `apify-scraper` liefert Trend-Research → feeds Carousels
- **Sibling:** `pptx` (Anthropic Public Skill) für PowerPoint-Export von Slide-Decks
- **Sibling:** `pdf` (Anthropic Public Skill) für printable PDF-Lead-Magnets
- **Downstream:** `sales-to-service-handover` formattet Welcome-Mail mit branded HTML
- **Downstream:** `deploy-shipper` shipped generierte Landing-Page-Sections
- **Cross-Skill-Regel:** jeder Visual-Output von jedem anderen Skill sollte auch durch design-system gepiped werden für Token-Application

## Demo-Mode

Wenn `brand-tokens.json` komplett fehlt, fall zurück auf die oben inlined DXR-Defaults. Den Demo-State flaggen: *"[Nutze DXR-Default-Brand-Tokens — ersetz mit den Tokens deiner Agentur für full Brand-Lock.]"*

Wenn `demo-fixtures.md` vorhanden ist (Sample-Copy/Briefs zum Testen), die nutzen. Die Fixtures setzen die Agency-Storyline fort, die auch von anderen Skills genutzt wird.

## Wann schedulen

**Kein Cron-Kandidat** — das ist on-demand, pro Visual-Request getriggert. Allerdings:
- Kann als *Batch-Mode* wöchentlich gescheduled werden (z.B. "generier die 5 Social Carousels dieser Woche aus dem Content-Kalender")
- Kann auto-gefired werden *downstream* von Content-Kalender-Updates, wenn du das verkabelst

## Success Metrics

- **Brand-Drift-Rate:** % der generierten Visuals, die den Token-Compliance-Check bestehen. Target: 99%+.
- **Re-Generation-Rate:** wie oft re-prompted der User? Target: < 10% nach Woche 2.
- **Designer-Cleanup-Hours:** Wochenstunden, die dein Designer mit Fixen von AI-generierten Visuals verbringt. Target: 0 nach Install.
- **First-Touch Customer Premium-Read:** wenn Customer deine Assets sehen, lesen sie "Premium" (vs. "AI-Template")? Monatlich surveyen.

---

**Customize für deine Agentur.** Zwei-Schritte-Adaption:
1. **Ersetz `brand-tokens.json`** mit den Tokens deiner Agentur (Farben, Type, Spacing, Radii, Logo-Regeln) — da liegen 80% der Customization.
2. **Öffne `CUSTOMIZE.md`** in diesem Ordner — paste den Prompt in Claude, beantworte 7 Fragen, get deine customized SKILL.md *und* eine frisch generierte `brand-tokens.json` aus deinen Inputs. 3 Minuten.
