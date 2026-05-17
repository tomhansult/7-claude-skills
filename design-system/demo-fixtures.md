# Demo Fixtures — design-system

This skill doesn't need MCP data — it generates visual output from prompts. Use these example prompts during demos.

## Demo Prompt 1 (recommended for video)

```
Mach mir eine Pitch-Slide für DXR AI Sprint mit Hero und 3 Bullets.
Hero: "10 Wochen, eine AI-First Agency."
Bullets: 
- Skills für jeden Process
- Automation wo's Sinn macht
- Ein System dein Team kapiert
```

**Expected output:** Single-slide HTML file, 1920×1080, dark background, Poppins heading, DXR-blue accent on hero, three bullets indented with →. DXR-Mark bottom-left.

## Demo Prompt 2 (Side-by-Side Comparison)

For the video, generate the same content TWICE:
- First run **without** the skill loaded → generic Helvetica/blue/white slide
- Second run **with** the skill loaded → on-brand DXR slide

Show both side-by-side in the cut.

## Demo Prompt 3 (Carousel)

```
Mach mir einen 5-Panel LinkedIn-Carousel zum Thema "Skills sind das nächste Layer nach Slash Commands".
Panel 1: Hook
Panel 2-4: 3 Reasons
Panel 5: CTA
```

**Expected output:** 5× 1080×1350 panels in HTML, all DXR-styled.

## Notes

For production use, point the skill at any visual generation request. It will read `brand-tokens.json` and produce on-brand output.
