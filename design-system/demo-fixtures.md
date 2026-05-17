# Demo Fixtures — design-system

Dieser Skill braucht keine MCP-Daten — er generiert Visual-Output aus Prompts. Nutz diese Beispiel-Prompts während Demos.

## Demo-Prompt 1 (recommended fürs Video)

```
Mach mir eine Pitch-Slide für DXR AI Sprint mit Hero und 3 Bullets.
Hero: "10 Wochen, eine AI-First Agency."
Bullets: 
- Skills für jeden Process
- Automation wo's Sinn macht
- Ein System dein Team kapiert
```

**Expected Output:** Single-Slide-HTML-File, 1920×1080, dunkler Background, Poppins-Heading, DXR-Blue-Accent auf Hero, drei Bullets mit → eingerückt. DXR-Mark unten links.

## Demo-Prompt 2 (Side-by-Side-Comparison)

Fürs Video: generier den gleichen Content ZWEIMAL:
- Erster Run **ohne** geladenen Skill → generische Helvetica/Blue/White-Slide
- Zweiter Run **mit** geladenem Skill → on-brand DXR-Slide

Beide im Cut side-by-side zeigen.

## Demo-Prompt 3 (Carousel)

```
Mach mir einen 5-Panel LinkedIn-Carousel zum Thema "Skills sind das nächste Layer nach Slash Commands".
Panel 1: Hook
Panel 2-4: 3 Reasons
Panel 5: CTA
```

**Expected Output:** 5× 1080×1350 Panels in HTML, alle DXR-styled.

## Notes

Für Production-Use: zeig den Skill auf jeden Visual-Generation-Request. Er liest `brand-tokens.json` und produziert on-brand Output.
