# Deploy nach Netlify — 30 Sekunden

Dieser Ordner ist **drop-in ready** für Netlify. Kein Build-Step nötig.

## Option A — Drag & Drop (am schnellsten)

1. https://app.netlify.com/drop öffnen
2. Diesen entpackten Ordner auf die Seite ziehen
3. Fertig. Netlify gibt dir eine `*.netlify.app`-URL

## Option B — Netlify CLI

```bash
# Einmalig, falls noch nicht:
npm install -g netlify-cli
netlify login

# In diesem Ordner:
netlify deploy --prod --dir=.
```

## Option C — Git-basiertes Deploy

1. Diesen Ordner in ein GitHub-Repo pushen
2. In Netlify: New site → Import from Git → das Repo wählen
3. Build-Settings: leer lassen (Publish-Directory: `.`)
4. Deploy

## Was hier drin liegt

```
.
├── index.html                  ← die Landing-Page
├── netlify.toml                ← Header-Rules (forciert .md-Downloads)
├── robots.txt
├── dxr-claude-skills.zip       ← Bulk-Download (alle 7 Skills)
├── call-context-pack/          ← Skill 01
├── design-system/              ← Skill 02
├── sales-to-service-handover/  ← Skill 03
├── deploy-shipper/             ← Skill 04
├── apify-scraper/              ← Skill 05
├── skill-finder/               ← Skill 06
└── eod-recap/                  ← Skill 07
```

## Custom Domain

Im Netlify-Dashboard → Domain settings → Add custom domain.
Vorschlag: `skills.digitalxresults.de` oder `dxr.io/skills` (mit Redirect).

## Verifizieren, dass es läuft

Nach dem Deploy jeden Download-Button auf der Seite klicken. Files sollten mit ihrem Original-Namen runtergeladen werden (nicht im Browser als Text aufgehen). Wenn eine `.md` im Browser aufgeht statt zu downloaden, laden die `netlify.toml`-Headers nicht — neu deployen.
