---
name: deploy-shipper
description: Nutze diesen Skill, um ein Web-Projekt (Landing Page, Microsite, internes Tool, VSL-Funnel, Dashboard, Lead-Magnet-Site) mit einem einzigen Command vom lokalen Repo in Production zu shippen. Übernimmt die komplette Pipeline — Pre-Flight-Checks → Secret-Scan → Build → git commit + push → Deploy auf Netlify/Vercel/Cloudflare Pages/AWS/Render/Fly.io/Railway → Env-Var-Validierung → Post-Deploy-Smoke-Test → optionales Lighthouse-Audit → gebrandetes Receipt in Slack/Discord/Teams/Email. Idee → Live-URL in unter 90 Sekunden, mit Safety Rails, damit du nie einen kaputten Build shippst. Triggert auf Phrasen wie "ship X live", "deploy X", "ship das", "push X auf netlify", "geh mit X live", "release X to production", "deploy das", "ship it".
---

# Deploy Shipper (Bens One-Shot, kodifiziert)

> Idee → Live-URL in 90 Sekunden. Mit Safety Rails.

## Die Origin Story (warum es das gibt)

Ben (DXRs Head of Paid Ads & Funnel Engineering) shippt Landing Pages, VSL-Funnels und Microsites *am laufenden Band* — jede Kampagne braucht eine neue Page, jede A/B-Variante eine neue URL, jedes Offer iteriert 3-5 mal. Der alte Flow:

1. Cursor hat den Build fertig → läuft lokal ✓
2. Netlify-Dashboard öffnen → 20 Sekunden rumklicken → richtiges Projekt finden
3. Manuellen Deploy triggern → 90 Sek warten
4. URL lädt → 404 weil Env-Var vergessen
5. Zurück ins Dashboard → Env-Var setzen → erneut deployen → 90 Sek warten
6. Lädt → kein SSL weil Custom-Domain-DNS noch nicht propagiert war
7. 20 Minuten warten → erneut testen
8. og:image ist kaputt weil Asset-Pfad falsch war
9. Fixen, pushen, erneut deployen → 90 Sek warten
10. **Total: 25 Minuten Reibung, jedes. einzelne. Mal.**

Bens Prinzip: *"1 Dollar in, 40 Dollar out. Und das shippen wir heute, nicht morgen."* Aber die Deployment-Reibung hat Same-Day-Shipping killen. Ideen lagen 24-48 Stunden rum, nur weil die letzten 10% nervig waren.

Also haben wir diesen Skill gebaut. **Ein Prompt** → alle 8 Steps laufen der Reihe nach → Live-URL kommt zurück → Slack-Receipt droppt automatisch. 25 Min → 90 Sek. Same-Day-Shipping unblocked.

## Der Job (was das ersetzt)

**Vorher:**
- Manuelles Dashboard-Klicken für jeden Deploy
- Env-Vars vergessen → 404 → neu deployen
- Build-Success ≠ Runtime-Success (kein Smoke-Test) → kaputte Pages stundenlang live
- Inkonsistente Commit-Messages
- Keine Team-Visibility ("wer hat wann was geshipped?") → Support-Fragen gehen an die falsche Person
- Zögern bei kleinen Fixes ("batche ich morgen") → kleine Fixes shippen nie

**Nachher:**
- Ein Prompt → komplette Pipeline läuft durch
- Pre-Flight fängt die Env-Var-Lücke *vor* dem Deploy
- Post-Deploy-Smoke-Test failt laut, nicht still
- Auto-generierte Commit-Messages aus dem echten Change-Context
- Slack-Receipt = Team weiß immer was live ist
- Kleine Fixes shippen sofort, weil Reibung = 0

**Math:**
- Im Schnitt 4 Deploys/Woche × 25 Min Reibung = **100 Min/Woche pro Developer zurückgewonnen**
- Plus: indirekte Ersparnis — Fixes, die sonst gebatched/verzögert worden wären, shippen jetzt sofort → weniger Ad-Spend auf kaputte Funnels, weniger Customer-Trust-Damage auf kaputten Pages, etc.
- Plus: Versicherung gegen den "Build OK, Runtime kaputt"-Failure-Mode, der Ben mal einen halben Tag Kampagnen-Performance gekostet hat

## Wann diesen Skill feuern

Trigger diesen Skill wenn:
- Der Build lokal läuft und du bereit bist, in Production zu shippen
- Ein Hotfix live muss und du keinen Bock auf den Tanz hast
- Du A/B-Varianten testest und schnell #5 hochziehen musst
- Ein Staging-Environment-Deploy für QA gebraucht wird

**Nicht** feuern für:
- Ungetesteten Code (lieber `staging`-Branch-Deploy nutzen)
- Allerersten Deploy eines neuen Projekts (Initial-Setup braucht manuelle Provider-Config)
- Deploys die Database-Migrations brauchen (anderen Skill oder manuell)
- Deploys mit Secrets-Rotation (manueller Review nötig)

## Inputs (Datenquellen)

| Quelle | Was lesen | Zweck |
|---|---|---|
| `package.json` | `scripts.build`, `engines.node` | Build-Command + Node-Version erkennen |
| `netlify.toml` | Site-Config, Build-Settings | Netlify als Target erkennen |
| `vercel.json` | Project-Config | Vercel als Target erkennen |
| `wrangler.toml` | Cloudflare-Pages-Config | CF Pages als Target erkennen |
| `.env.example` | Required Env-Var-Keys (ohne Values) | Env-Var-Diff validieren |
| Lokales Environment | Aktuell gesetzte Env-Vars | Cross-Check gegen `.env.example` |
| `git status` | Working-Tree-State | Pre-Flight-Cleanliness |
| `git branch --show-current` | Aktueller Branch | Korrektes Deploy-Target bestätigen |
| `git log -1` | Letzter Commit | Receipt-Context |
| Provider CLI (`netlify`, `vercel`, `wrangler`) | Auth-State | Required für Deploy |
| Provider API | Project-Config, Env-Var-State | Validieren ob Plattform-seitige Env mit lokal matcht |

**Demo-Mode:** Nutze `demo-fixtures.md` für einen Mock-Deploy-Walkthrough (wenn kein echtes Repo verfügbar ist).

## Der Process (geordnete Phases — HALT bei jedem Failure)

### Phase 1 — Pre-Flight (NIEMALS skippen, 5-10 Sek)

Parallel laufen lassen:
- `git status` → muss clean sein ODER User bestätigt absichtliche uncommitted Changes
- `git branch --show-current` → bestätigen dass Target-Branch korrekt ist (typisch `main` → prod, `staging` → preview)
- Provider erkennen durch Lesen von `netlify.toml` / `vercel.json` / `wrangler.toml` / `package.json` (`scripts.deploy:*`)
- `.env.example` lesen → required Env-Vars listen
- Env-Vars mit Plattform cross-checken (via Provider CLI/API) → Diff zeigen
- `package.json` lesen → bestätigen dass `scripts.build` existiert
- Staged Files nach Secrets scannen (Regex-Patterns: `*key*`, `*secret*`, `*token*`, `*.pem`, `.env`-Files)

**HALT wenn:**
- Working-Tree dirty ohne Bestätigung
- Kein Deploy-Target erkannt (keine Provider-Config-File gefunden)
- Env-Var-Diff nicht leer (fehlende Required-Vars auf Plattform)
- Secret-Scan findet was in Staged Files
- `node_modules` versehentlich getrackt
- Build-Command undefiniert

Pre-Flight-Status in einem sauberen Block reporten:
```
🚦 Pre-flight
├─ git status        clean ✓
├─ branch            main → prod ✓
├─ provider          netlify ✓
├─ env-vars          3/3 ✓ (DATABASE_URL, STRIPE_SK, RESEND_KEY)
├─ secret-scan       0 findings ✓
└─ build command     `pnpm run build` ✓
```

### Phase 2 — Build (lokal, 10-60 Sek)

Den erkannten Build-Command laufen lassen. Wenn Build failt:
- Den Error wortwörtlich zeigen
- NICHT weitermachen
- Spart Deploy-Attempts auf kaputten Builds

Wenn Build succeeded, reporten:
```
🔨 Build
└─ pnpm run build    4.2s ✓ (output: dist/, 247KB gzipped)
```

### Phase 3 — Commit + Push (nur wenn dirty, 2-5 Sek)

Wenn es uncommitted Changes gibt, die der User als absichtlich bestätigt hat:
- Commit-Message aus dem echten Diff generieren (konzise, deskriptiv — kein `WIP` / `update`)
- `git add -A` (nachdem Secret-Scan schon durch ist)
- `git commit -m "<generated message>"`
- `git push origin <branch>`

Wenn der Tree schon clean war, diese Phase skippen.

### Phase 4 — Deploy (10-60 Sek je nach Provider)

Provider-spezifische Commands:

| Provider | Command |
|---|---|
| **Netlify** | `netlify deploy --prod --dir=<build-output>` (oder git-push-Trigger wenn Auto-Deploy an) |
| **Vercel** | `vercel --prod` |
| **Cloudflare Pages** | `wrangler pages deploy <build-output> --project-name=<name>` |
| **AWS Amplify** | `amplify publish --yes` |
| **Render** | git-push triggert; Skill pollt Deploy-Status via API |
| **Fly.io** | `fly deploy` |
| **Railway** | `railway up` |
| **Heroku** | `git push heroku main` |
| **Custom VPS** | `rsync` zum Remote + `systemctl restart` (Custom-Script pro Projekt) |

Live-URL aus CLI-Output capturen. Wenn mehrere URLs zurückkommen (Preview + Prod), Prod nehmen.

Reporten:
```
🚀 Deploy → prod
├─ provider          netlify
├─ upload            4.8s ✓
├─ cdn-propagate     1.2s ✓
└─ live url          https://offer-q2.dxr.io
```

### Phase 5 — Post-Deploy-Smoke-Test (5-10 Sek)

Kritisch — nie skippen. Build-Success ≠ Runtime-Success.

- `curl -I <live-url>` → muss 200 returnen (oder 30x mit valider Redirect-Chain)
- Wenn Projekt einen `/health`- oder `/api/health`-Endpoint hat → auch den hitten, 200 + valides JSON erwarten
- Page-Load-Time checken (TTFB + DOMContentLoaded wenn aus `curl` messbar)
- Bei SPAs: bestätigen dass Shell-HTML lädt (`curl <url> | grep -i '<title'` returnt was Sinnvolles)
- Bei Pages mit og:image: HEAD-Check og-image-URL → muss 200 returnen

**HALT und Alarm wenn:**
- 500 / 502 / 503 von Main-URL
- Health-Endpoint failt
- og:image returnt 404 (Social-Sharing wird kaputt sein)

Reporten:
```
🩺 Smoke-Test
├─ HTTP status       200 OK ✓
├─ TTFB              184ms ✓
├─ /api/health       200 OK · {"status":"ok"} ✓
├─ og:image          200 OK ✓
└─ verdict           ship clean ✓
```

### Phase 6 — Optional: Lighthouse-Audit (15-30 Sek)

Wenn User `--lighthouse`-Flag gesetzt hat oder package.json des Projekts ein `scripts.audit` enthält:
- Lighthouse gegen Live-URL laufen lassen (Performance + Accessibility + Best Practices + SEO)
- Jeden Score < 90 mit einem Hinweis surfacen
- Report nach `./audits/lighthouse-<timestamp>.html` speichern

### Phase 7 — DNS / Custom-Domain-Check (falls anwendbar)

Wenn `<live-url>` eine Provider-generierte URL ist, aber eine Custom Domain konfiguriert ist:
- DNS-Resolution für Custom Domain checken
- HTTPS auf Custom Domain testen → 200 erwarten
- Wenn DNS noch propagiert: anmerken dass Prod-URL temporär die Provider-URL ist

### Phase 8 — Receipt (in Team-Channel posten)

Deploy-Receipt generieren und über den konfigurierten Channel posten (Slack/Discord/Teams/Email).

## Output (das exakte Receipt-Template)

```
🚀 Shipped · <project-name>

🌐 Live:       <live-url>
📦 Build:      <build-time>s · <bundle-size>KB gz
✅ Health:     200 OK · <ttfb>ms
🔗 Commit:     <short-sha> · "<message>"
🌿 Branch:     <branch>
🏗️  Provider:  <provider>

[Optional]
📊 Lighthouse: Perf 96 · A11y 98 · BP 100 · SEO 100
🌍 DNS:        custom domain resolving ✓
⏱️  Pipeline:  <total-seconds>s

— deployed via deploy-shipper · <HH:MM>
```

Für reichere Channels (Slack mit Blocks, Discord Embeds): als strukturiertes Embed rendern mit klickbarer Live-URL.

## Quality Bar (wie "gut" aussieht)

**Auto-accept einen Deploy wenn:**
- Alle 5 Pre-Flight-Checks passen
- Build succeeded ohne Warnings (Warnings okay wenn pre-existing im Repo)
- Deploy completed mit valider Live-URL captured
- Smoke-Test returnt 200 über alle gecheckten Endpoints
- og:image (falls vorhanden) returnt 200
- Total Pipeline-Time < 90 Sek

**Auto-reject (Halt + Alarm) wenn:**
- Smoke-Test failt auf Main-URL
- Health-Endpoint failt (falls vorhanden)
- Build-Output-Bundle > 5MB (wahrscheinlich Misconfiguration — User fragen)
- Secret-Scan findet was (HARD STOP — niemals deployen)

**User fragen wenn:**
- Mehrere Deploy-Targets erkannt (z.B. sowohl `netlify.toml` als auch `vercel.json` existieren)
- Build-Script nicht gefunden (`npm run build` existiert nicht) — was ist der Build-Command?
- Custom-Domain-SSL-Check failt (Deploy war OK aber Domain nicht ready)
- Branch ist unusual (nicht `main` / `master` / `staging` / `develop`)

## Anti-Patterns (NIEMALS machen)

- **Niemals deployen mit uncommitted Secrets.** Auch wenn User "trust me" sagt — Hard Stop bei Secret-Scan-Finding.
- **Niemals Force-Push auf main als Teil eines Deploys.** Force-Pushes sind kein Deploy-Primitive.
- **Niemals den Smoke-Test skippen** weil der Build succeeded ist. Build OK ≠ Runtime OK. Das ist der häufigste Silent-Failure-Mode.
- **Niemals deployen wenn Env-Var-Diff zwischen `.env.example` und Platform-Config nicht leer ist** ohne den Diff zu surfacen und User-Bestätigung zu holen.
- **Niemals einen Deploy als "done" markieren** bevor die Live-URL respondet. Status-Messages wie "deployed!" ohne Verifikation sind, wie kaputte Sites stundenlang kaputt bleiben.
- **Niemals Database-Migrations laufen lassen** als Teil dieses Skills. Das ist eine separate Operation mit eigenem Safety-Tanz.
- **Niemals von einem Branch deployen, den der User nicht spezifiziert hat.** Nicht `main` annehmen wenn er `staging` gesagt hat.
- **Niemals silent-retry.** Wenn was failt, halten und reporten. Skill ist Co-Pilot, kein Runaway.

## Edge Cases

| Case | Handling |
|---|---|
| Multi-Provider-Repo (sowohl `netlify.toml` als auch `vercel.json`) | Explizit fragen welches Target. Default zu dem mit `<provider>-deploy`-Field in `scripts`. |
| Build-Artifact-Pfad unklar | `scripts.build` lesen → gängige Outputs inferrieren (`dist/`, `build/`, `.next/`, `.output/public/`, `out/`). Default per Framework-Signatur. |
| DNS / Custom Domain noch nicht propagiert | Deploy läuft weiter, Smoke-Test auf Provider-URL. Surfacen: *"Live unter xyz.netlify.app · Custom Domain propagiert noch."* |
| Kein Git-Remote | HALT. User sagen, erst `git init` + Remote anlegen. |
| Build failt lokal | HALT. Error wortwörtlich zeigen. Local-Fix-Flow vorschlagen. |
| `node_modules` versehentlich in Git getrackt | HALT. `.gitignore`-Fix empfehlen. |
| Existierender Deploy läuft (Provider sagt "queued") | Auf Completion warten, dann Smoke-Test gegen den neuen Deploy. |
| Provider-CLI nicht authentifiziert | HALT. Auth-Command zeigen: `netlify login` / `vercel login` / `wrangler login`. |
| Build-Size verdächtig groß (>10MB) | Warnen, aber nicht halten. Post-Ship-Investigation vorschlagen. |
| Repo hat keine `.env.example` | Ohne Env-Validation weitermachen, aber warnen: *"Keine .env.example gefunden — Env-Var-Validation geskippt. Eine anlegen, um diesen Safety-Check zu aktivieren."* |
| Deploy succeeded aber Receipt-Post failt (Slack down, etc.) | Deploy nicht rollback. Receipt lokal nach `./receipts/<timestamp>.md` speichern für manuelles Posten. |
| `package-lock.json` und `pnpm-lock.yaml` existieren beide (mixed Tooling) | HALT. User sagen, Lockfiles aufräumen bevor's weitergeht. |

## Voice

- **Bens Prinzip:** ship today, not tomorrow — aber **nur wenn's funktioniert**. Speed ohne Safety ist nur ein schnellerer Weg, unprofessionell auszusehen.
- **Status-Updates sind tight:** keine Narration. Pipeline-Output-Blocks sprechen für sich.
- **Bei Failure: laut sein.** Halt-and-Alarm, niemals silent-skip.
- **Receipts sind clean:** der Team-Channel-Post ist informationsdicht + scanbar. Kein Marketing-Copy.

## Integration Hooks (Kette mit anderen Skills)

- **Upstream:** `design-system` rendert das Landing-Page-HTML/CSS → `deploy-shipper` shippt es
- **Upstream:** `apify-scraper` liefert Intel das in A/B-Copy fließt → `design-system` rendert → `deploy-shipper` shippt Varianten
- **Downstream:** `eod-recap` referenziert heutige Deploys (auto-gepulled aus Git-History + Receipt-Log)
- **Sibling:** `lighthouse-audit` (wenn du einen separat baust) oder Phase 6 erweitern

## Demo Mode

Wenn kein echtes Repo + keine Provider-Credentials, nutze `demo-fixtures.md` für einen Mock-Deploy-Walkthrough. Demo-State wird explizit geflagged: `[Demo mode — simulating deploy flow]`.

## Wann schedulen

**Kein Cron-Kandidat** — Deploys sind event-getriggert (wenn was zu shippen ist). Allerdings:
- **Schedule-friendly Downstream:** wenn du einen Content-Kalender hast, der Pages auf einer Kadenz auto-generiert, ist dieser Skill das Deploy-Primitive für die Pipeline
- **Auto-fire aus CI:** kann aus CI/CD-Pipelines als Post-Build-Deploy-Step invoked werden — aber nur wenn deine CI die gleichen Safety-Garantien hat

## Success Metrics

- **Pipeline-Duration:** Target ≤ 90 Sek End-to-End. Wenn > 120 Sek, investigaten (langsamer Provider? großer Build?).
- **Deploy-Failure-Recovery-Time:** wenn ein Deploy den Smoke-Test failt, wie schnell findet das Team das raus und fixt es? Sollte Minuten sein, nicht Stunden.
- **Same-Day-Ship-Rate:** % der Fixes/Features die am gleichen Tag shippen an dem sie gebaut wurden. Target: 80%+. (Pre-Skill bei DXR: 40%.)
- **Silent-Broken-Production-Time:** Total Minuten/Monat, in denen Production silent kaputt war (404, 500, fehlende Assets). Target: 0.
- **Friction-Hesitation:** subjektiv — denkt das Team "ugh, batche ich später" oder "lass mich das schnell shippen"? Monatlich surveyen.

---

**Customize für deine Agentur.** Dieser Skill shippt supporting Netlify / Vercel / Cloudflare Pages / AWS Amplify / Render / Fly.io / Railway / Heroku, mit Slack-Receipts. Um ihn an deinen Stack anzupassen (deine CI, dein Hosting, dein Receipt-Channel, deine zusätzlichen Safety-Checks wie spezifische QA-Gates oder Lighthouse-Thresholds): öffne `CUSTOMIZE.md` in diesem Ordner. Der Conversation-Starter stellt 7 gezielte Fragen und outputtet deine customized SKILL.md. Dauert 3 Minuten.
