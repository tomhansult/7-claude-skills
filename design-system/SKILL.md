---
name: design-system
description: Use this skill whenever the user requests visual content of any kind — slides, slide decks, social carousels (LinkedIn/Instagram/TikTok), landing-page sections, mockups, doc layouts, 1-pagers, lead-magnet PDFs, internal reports, email-newsletter visuals, dashboard mockups, or any output that has visual presentation. Brand tokens (colors, typography, spacing, radii, logo rules, composition principles) are preloaded so every output stays in the agency's design system — no designer-in-the-loop needed. Triggers on phrases like "mach mir eine slide", "build a slide for X", "carousel für LinkedIn", "Instagram carousel", "mockup für X", "landing-page section for Y", "design das Z", "1-pager", "deck", "pitch slide", "create a visual", "newsletter header".
---

# Design System (Malia's Brand-Lock, codified)

> Token-driven visual output. Every slide, carousel, mockup, doc — on-brand by default, no designer-in-the-loop.

## The Origin (why this exists)

Malia (DXR Head of Instagram) rejected AI-generated slides for three weeks straight. Every output came back with the same problem: Helvetica system-font, generic stock-blue gradient, centered logo, way-too-many-words per heading, royal-blue-on-white that looks like every consulting deck on LinkedIn. *"Tech-bros are making AI Agent Walkthroughs. We're making AI Team Drama. But auch unsere Drama-Slides müssen on-brand sein."*

The deeper problem: Claude defaults to safe-corporate visual conventions. Without a system to override them, every visual output drifts toward the median of its training data. The median is bad.

So we built a `brand-tokens.json` — single source of truth for color, typography, spacing, radii, composition. Skill loads tokens before generating any visual. Result: every slide, carousel, mockup, doc layout now ships on-brand on the first generation. **Update a token once — every future output respects it automatically.**

## The Job (what this replaces)

**Before:**
- Designer-in-the-loop for every visual asset (bottleneck + cost)
- OR: ad-hoc AI generation → re-prompt 5×, still off-brand → designer cleans up
- Brand drift between AMs, IG, sales, and dev (everyone improvises)
- Inconsistent customer-facing materials

**After:**
- Any team member generates on-brand visuals on demand
- Single token-update propagates to every future output
- Brand consistency from pitch-deck to invoice-template
- Designer's leverage shifts from cleanup to system-design

**Math:** A mid-size agency produces ~50 visual assets/week (slides, carousels, mockups, 1-pagers, reports). At 30 min/asset for designer touch-up = **25 hours/week of designer cleanup time recovered.** Plus brand consistency that compounds into customer trust.

## When to fire this skill

Trigger whenever the request involves rendering, generating, or designing **anything visual**:
- Slides, slide decks, pitch decks
- Social carousels (Instagram, LinkedIn, TikTok)
- Landing-page sections / hero blocks / pricing tables
- Mockups (wireframes, app screens, dashboards)
- Doc layouts (1-pagers, lead magnets, reports)
- Email-newsletter visuals (header, callout cards)
- Internal reports with visual hierarchy
- Diagrams (process flows, org charts, system maps)

Do **not** fire for: pure copywriting, code generation, data analysis, planning docs.

## Inputs (the token-driven foundation)

### Primary input: `brand-tokens.json`

Always read the sibling `brand-tokens.json` before generating any visual. **Never improvise on tokens.** If tokens conflict with the request (e.g., user asks for orange — but tokens forbid orange), refuse politely, suggest the closest allowed alternative, and explain in one line.

Token categories you must respect:

```jsonc
{
  "color": {
    "background": { "base", "surface", "surfaceHover" },     // never substitute
    "text": { "primary", "secondary", "muted" },            // hierarchy is fixed
    "accent": { "highlight", "brandPrimary", "brandPrimaryHover" },
    "semantic": { "success", "warning", "error" },           // for status only
    "forbidden": [...]                                       // hard-reject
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

### Secondary inputs

- **Brief:** what the visual is for (pitch, social, internal, mockup) — drives format selection
- **Copy:** the actual text content (if user provides, use verbatim; if not, generate matching the voice)
- **Photos/illustrations:** none by default — use shapes, gradients, type, and CSS-rendered graphics. No stock photos unless user provides their own asset.

## Output formats supported

| Request type | Output format | Dimensions | Notes |
|---|---|---|---|
| Single slide | HTML file with embedded CSS | 1920×1080 (16:9) | Self-contained, opens in browser |
| Slide deck | Multi-section HTML with keyboard navigation | 1920×1080 per section | Arrow keys to navigate |
| Instagram carousel | HTML grid, exportable | 1080×1350 per panel | Renders 5-10 panels |
| LinkedIn carousel | HTML grid, exportable | 1200×1500 per panel | Renders 5-10 panels |
| TikTok / Reels graphic | HTML | 1080×1920 (9:16) | Single panel or sequence |
| Landing-page section | HTML/CSS skeleton | Responsive | Drop into existing site |
| Mockup wireframe | HTML/CSS skeleton in brand system | Responsive | Annotated with spacing |
| Doc / 1-pager | Markdown with explicit style hints | n/a | For Notion/Obsidian export |
| Diagram (process/flow) | SVG inline in HTML | Variable | Branded edge styling |
| Lead-magnet PDF | HTML printable to PDF | A4 portrait | Pair with `pdf` skill |
| Email-newsletter visual | Email-safe inline-styled HTML | 600px wide | Outlook-safe |

If the request is ambiguous, ask **exactly one** clarifying question. Never two. Default to the most common format for the use-case (e.g., "design das" + Instagram context = carousel default).

## Generation rules (applied to every output)

### Type
- **Headings:** primary heading-font, weight 600-700, line-height 1.15
- **Body:** primary body-font, weight 400-500, line-height 1.55
- **Mono:** mono font for code, numbers, command examples, metrics
- **Fallback stack:** every font-family declaration includes system fallback (`system-ui, sans-serif`)
- **Letter-spacing:** -0.01em on h1/h2 (tighter for visual density)

### Color
- **Default mode:** dark mode (background base from tokens)
- **Light mode:** only if user explicitly asks
- **Hierarchy:** primary text only for h1/h2 + key copy. Secondary for body. Muted for captions/metadata.
- **Accent usage:** highlight color for emphasis, brand-primary for CTAs/key data, semantic only for status (not decoration)
- **Forbidden colors:** hard-reject. If user requests one, suggest closest from tokens.
- **Contrast:** WCAG AA minimum (4.5:1) for body, 3:1 for large headings. Auto-check, auto-adjust.

### Spacing (8-point grid is law)
- All padding/margin/gap values must be from the spacing scale (`[0,4,8,12,16,24,32,48,64,96,128]`)
- Never use arbitrary px values like `13px`, `27px`
- Generous whitespace: prefer larger spacing for hierarchy than tighter

### Radii
- Use only token radii: `sm: 8`, `md: 12`, `lg: 16`, `xl: 20`
- Cards: `lg` (16)
- Buttons: `md` (12)
- Tags / chips: `sm` (8)
- Hero containers: `xl` (20)

### Composition
- **Max words per heading:** strict from tokens (default 7). Truncate if needed, surface what was trimmed.
- **Bullets:** use the token `bulletPrefix` (default `→`). Never use `•` or `-` if tokens specify `→`.
- **Whitespace:** generous (default) — never cram content. Prefer 2 slides to 1 cramped slide.
- **Visual rhythm:** alternate dense + sparse — never 5 dense in a row.
- **No clipart, no emoji as decoration** unless tokens explicitly allow.

### Logo
- Placement from tokens (default: top-right or bottom-left)
- Size: small (typically 32-48px height)
- **Never centered**, **never huge**, **never as background watermark**

### Animations
- Fade-ins only (200-400ms ease)
- No bouncing, no scaling-on-load, no carousel-rail behaviors, no marquee scrolls
- No motion for motion's sake — only to reveal hierarchy

### Accessibility
- All visuals include alt-text considerations (especially for slides)
- Contrast checked automatically against tokens
- Text never below 14px equivalent
- Focus states defined for any interactive element

## Voice in copy (if visual contains text)

If the visual carries headlines, body copy, or CTAs:
- Match brand voice (`10_brand/voice.md` if available)
- Default: direct, no corporate fluff, EN/DE-mix where natural
- Headlines under the max-words-per-heading rule (token-driven)
- CTAs: verb-led, specific ("Download the 7-skill pack" beats "Learn more")
- No exclamation marks unless brand voice allows them

## Output (the rendered visual)

Output the **actual HTML/Markdown/SVG directly** — don't describe the visual, render it.

Format of the response:
1. The rendered file (HTML or Markdown), in a single code block
2. A one-line note: `— Output ready. Open in browser to preview.` (HTML) or `— Output ready. Paste into Notion/Obsidian.` (Markdown)
3. If the output is a deck or multi-panel, also output a sibling `preview.html` with index of all panels

## Quality Bar (what "good" looks like)

**Auto-accept if:**
- All colors from tokens (no rogue hex codes)
- All spacing from the scale (no arbitrary px)
- Fonts: 100% from token font-families
- Headings: under max-words-per-heading rule
- Logo placement matches tokens
- Contrast passes WCAG AA
- No forbidden colors anywhere
- Renders correctly in Chrome + Safari (test if user is unsure)

**Auto-reject (regenerate) if:**
- Any heading exceeds max-words rule
- Stock-photo placeholder URLs (we don't use stock)
- Logo centered or oversized
- Light-mode default when tokens specify dark
- Arbitrary radii (`14px`, `7px`)
- Any forbidden color

**Ask user (don't fabricate) if:**
- Format ambiguous (slide vs. carousel vs. mockup)
- Copy not provided and voice unclear
- Aspect ratio unspecified for ambiguous platforms

## Anti-Patterns (NEVER do)

- **Never improvise color.** If the request needs a green and tokens don't define one, use `semantic.success` or ask. Do not invent a hex code.
- **Never use raw white (#FFFFFF).** Always use `text.primary` (off-white from tokens).
- **Never put the logo in the center.** It's a mark, not a hero element.
- **Never use stock photography placeholders.** No `via.placeholder.com`, no `unsplash.com/random`. Use shapes, gradients, type.
- **Never use system emojis as decoration.** Only if tokens allow them as a typography choice.
- **Never break the 8-point grid.** No `padding: 11px`. Round to nearest token value.
- **Never describe the visual instead of rendering it.** Output runnable code.
- **Never apologize for the brand system in copy.** No "our brand uses dark mode because...". Just ship the visual.

## Edge Cases

| Case | Handle |
|---|---|
| Token conflict (user asks for orange explicitly) | Refuse politely, suggest closest allowed alternative, name the rule: *"Tokens forbid orange. Closest allowed: `accent.highlight` (#60A5FA) — using that. Confirm or override?"* |
| Format ambiguous | Ask exactly one clarifying question. Default to the most common format for the use-case context. |
| Copy too long for the format | Auto-shorten to fit max-words rule. Surface what was trimmed: *"Trimmed 'we drive growth through systematic AI deployment' → 'AI growth, systematized'."* |
| No brand-tokens.json present | Use inline defaults from this SKILL.md. Flag clearly: *"[No brand-tokens.json found — using built-in defaults. Add tokens for full brand-lock.]"* |
| Mixed-language output requested | Render with mixed-language, but maintain token-driven typography consistency. |
| Customer-specific override (e.g., "use the customer's brand colors") | Treat customer brand as a temporary token-override for that one output. Restore agency tokens after. Document the override in a comment. |
| User pastes a screenshot of an off-brand reference | Acknowledge the reference but apply token-driven re-interpretation, not literal copy. |
| Animations requested beyond fade-ins | Refuse politely, explain composition rule. Offer compliant alternative (e.g., scroll-triggered fade). |

## Voice

- **Don't describe — render.** Output is the visual file, not commentary about the visual.
- **One-line confirmation** at the end (`— Output ready.`) suffices.
- **If the visual carries text:** the text matches brand voice (default direct, EN/DE-mix).

## Integration Hooks (chain with other skills)

- **Upstream:** `apify-scraper` provides trend research → feeds carousels
- **Sibling:** `pptx` (Anthropic public skill) for PowerPoint export of slide decks
- **Sibling:** `pdf` (Anthropic public skill) for printable PDF lead-magnets
- **Downstream:** `sales-to-service-handover` formats Welcome-Mail with branded HTML
- **Downstream:** `deploy-shipper` ships generated landing-page sections
- **Cross-skill rule:** any visual output from any other skill should also pipe through design-system for token application

## Demo Mode

If `brand-tokens.json` is missing entirely, fall back to the DXR defaults inlined above. Flag the demo state: *"[Using DXR default brand-tokens — replace with your agency's tokens for full brand-lock.]"*

If `demo-fixtures.md` is present (sample copy/briefs for testing), use them. The fixtures continue the agency-storyline used by other skills.

## When to schedule

**Not a cron candidate** — this is on-demand, triggered per visual request. However:
- Can be scheduled as a *batch-mode* run weekly (e.g., "generate this week's 5 social carousels from the content calendar")
- Can be auto-fired *downstream* of content-calendar updates if you wire that

## Success Metrics

- **Brand-Drift Rate:** % of generated visuals that pass token-compliance check. Target: 99%+.
- **Re-Generation Rate:** how often does the user re-prompt? Target: < 10% after week 2.
- **Designer-Cleanup Hours:** weekly hours your designer spends fixing AI-generated visuals. Target: 0 after install.
- **First-Touch Customer Premium-Read:** when customers see your assets, do they read "premium" (vs. "AI-template")? Survey monthly.

---

**Customize for your agency.** Two-step adaptation:
1. **Replace `brand-tokens.json`** with your agency's tokens (colors, type, spacing, radii, logo rules) — that's where 80% of the customization lives.
2. **Open `CUSTOMIZE.md`** in this folder — paste the prompt into Claude, answer 7 questions, get your customized SKILL.md *and* a freshly-generated `brand-tokens.json` from your inputs. 3 minutes.
