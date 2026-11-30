# STATUS — Coustiq Website

_Zuletzt aktualisiert: 2026-11-30. Vorgänger (bis April 2026): [docs/archive/STATUS-2026-04.md](docs/archive/STATUS-2026-04.md)_

**Live:** https://coustiq.com — Cloudflare Pages, Deploy bei Push auf `master`.
**Plan:** [ROADMAP.md](ROADMAP.md) (SEO- & Design-Audit 2026-09)

## Session-Log

### 2026-11-30 — Gutachtenpreis Wärmepumpe (Branch `website/gutachten-preis-1450`)
- `/waermepumpe-laermnachweis`: Kachel „Gutachten“ ab € 1.450,– statt 1.650,– netto (Patrick 30.11.: Partnerpreis GUSTING 1.100 € + ~30 %; gleich wie das Gutachten auf `/laerm-vom-nachbarn`). Stufen 390 / 990 bleiben.

### 2026-11-29 — Schallrechner, Gastro-Messung, Ratgeber Leitfaden, Referenzen, Bildkarten (live seit 2026-11-29, Merges 046e8eb…df75dbf)
- `/waermepumpe-laermnachweis`: Titel „Schallnachweis & Schallgutachten Wärmepumpe — Wien und NÖ“, Schnellcheck heißt „Schallrechner Wärmepumpe“ (H2, Anker `#schallrechner`, alter `#schnellcheck` bleibt), FAQ „Brauche ich ein Schallgutachten?“; Link von `/schallimmissionsschutz`
- `/gastronomie#messung`: Messung ab € 1.250,– netto, angerechnet, am Ruhetag, nach ÖNORM EN ISO 3382-2 (seit 29.11. im Bestand)
- Neue Seite `/leitfaden-schallschutz-haustechnischer-anlagen` (Werte nur aus dem Leitfaden 23.02.2024; 5-dB-Bonus der Fassung 2020 entfallen), Sitemap + Vite-Input
- `/referenzen`: Pristusek, Fullstack Marketer, Sieveringer Straße, Privatprojekt Esszimmer (Zustimmung 29.11.); alte Karte „Schallschutzeinhausung“ (gleiche Einhausungen, generiertes Bild) entfernt — das Bild bleibt auf anderen Seiten
- Bildkarten mit weißer Schrift: `.image-caption` in Markengrün #142F30 statt `.glassmorphism` (9 Seiten), Kontrast war im Light Mode zu gering
- Offen: Referenzen Purple Club, It's Amore (Zustimmung bis 04.12.; It's Amore dann auch auf `/gastronomie`), Head Tyrolia nach Fertigstellung

### 2026-11-04 — Kampagne „Lärm vom Nachbarn“ + Formular-Herkunft (live seit 2026-11-04)
- Neue Seite `/laerm-vom-nachbarn` (H1 „Lärm vom Nachbarn? Wir belegen, was Sie hören.“): Anlässe, „erst messen, dann Gutachten“, Ablauf in 4 Schritten, zwei anonymisierte Fälle (P140 Brummton/Pumpe, P141 Musik nachts), Preise ab 1.250 / 1.650 / Gutachten ab 1.450 € netto zusätzlich, FAQ mit FAQPage-Schema
- Preise aus AN-1110/AN-1111, Gründer-Go „öffentlich, mit Bernd noch abklären“ — ggf. anpassen
- Kachel „Lärm vom Nachbarn“ auf `/schallimmissionsschutz` verlinkt jetzt die Seite; Sitemap + Vite-Input ergänzt; geprüft bei 1366/390/360 px und Dark Mode
- Kontaktformular „Wie haben Sie uns gefunden?“: „LinkedIn / Social Media“ getrennt in „LinkedIn“ und „Instagram“ (Hub zählt beide als Herkunft)

### 2026-10-25 — Raumakustik: Abschnitt „Raumakustik messen lassen" (live seit 2026-10-25, Commit 4925e1d)
- Neuer Abschnitt `/raumakustik#messung` zwischen Ablauf und Normen: 4 Schritte (Termin, Auswertung/Prognose nach ÖNORM B 8115-3, Lösungsvorschlag, Messbericht in 10 Arbeitstagen), Preisbox **ab € 1.250,– netto**, „bei Auftrag angerechnet" (Gründer-Freigabe 2026-10-25), „Wichtig vorab", CTA „Messung anfragen"
- Inhalt aus dem Standardangebot AN-1116/1117 (Hub, Kunden → Angebote); geprüft bei 1366 px, 390 px und Dark Mode
- Gründer-Go „online" 2026-10-25; live geprüft per curl. Meta-/OG-/Schema-Description mit Preis nachgezogen

### 2026-09-25 — Keyword-H1s (live, Commit 8186f65)
- **H1** auf 10 Seiten Suchbegriff in die erste Slogan-Zeile (Raumakustik in Wien, Bauakustik & Schallschutz, Lärmgutachten, …); Startseite behält Markenzeile, Badge „Ingenieurbüro für Akustik · Wien"
- EVVA-Badge „Industrieakustik"; Mobile-Fixes: EVVA-Hero-Überlauf, Impressum-E-Mail
- Neuer Prüfschritt: Overflow-Check aller Seiten bei 390/360 px
- Marketing (Google-Profil-Anleitung, LinkedIn, Instagram) zurückgestellt → eigener Ordner geplant, siehe ROADMAP H4

### 2026-09-25 — Quick Wins (Branch `seo-quickwins`)
- **H2** Startseite „Für wen wir arbeiten" (4 Zielgruppen); Footer-Linkraster auf allen Seiten; Links `/leistungen#…` → Detailseiten; Leistungen-Zielgruppen-Grid 2/4 Spalten
- **H3** Schema: Organisation mit `@id`, Logo (PNG), Bild, `sameAs` (LinkedIn, Facebook, firmenabc); Case-Study-Article mit Datum + funktionierendem Bild (vorher 404 auf `/src/assets/`); feste OG-Bilder `public/og/projekt-*.jpg`
- **M3** Datenschutz: Cloudflare + Web3Forms ergänzt (rechtliche Prüfung weiterhin empfohlen)
- **M4** Footer-Kontrast, Heading-Reihenfolge → Lighthouse Accessibility 100
- **M6** `projekt-detail.html` + `stitch template/` entfernt; `/home` → `/`
- Google-Unternehmensprofil: Einrichtungs-Paket in `docs/google-business-profile.md`

### 2026-09-25 — Audit + kritische SEO-Fixes (live seit 2026-09-25, Commit 2fa6731)
- Live-Audit: Lighthouse Mobile 95/94/100/100, Desktop 100/94/100/100; Probleme strukturell → ROADMAP K/H/M/D
- **K1** Clean URLs: alle internen Links root-absolut ohne `.html`; Canonical, `og:url`, JSON-LD, Sitemap (+ `lastmod`) auf Clean URLs
- **K3** `404.html` (noindex, Build-Input `notfound`) beendet Soft-404-Fallback; `public/_redirects` für alte WordPress-URLs (301 nur bei inhaltlicher Entsprechung)
- **K4** OG-Bild `public/og/coustiq-og.jpg` (1200×630) für 6 generische Seiten; Vite-Plugin `absolute-og-image` macht alle `og:image` absolut
- Getestet mit `wrangler pages dev dist`: 404-Status, 301-Redirects, 308 `.html`→Clean, Linkcheck 667 Referenzen ohne Fehler
- Preview-Deploys: `https://<branch>.coustiqwebsite.pages.dev` (Projektname ohne Bindestrich)
- **K2** www→Apex: Cloudflare Redirect Rule (301, Pfad + Query erhalten), per curl geprüft, keine Schleife
- **Offen:** Sitemap in Search Console neu einreichen; in 2–6 Wochen `site:coustiq.com` auf www-/WP-Reste prüfen

## Technischer Stand
```
Stack:     Vite 8 + Tailwind CSS 4 + Vanilla JS, Multi-Page (18 HTML inkl. 404)
Hosting:   Cloudflare Pages (Clean URLs automatisch, _redirects, _headers)
Links:     immer root-absolut ohne .html (/leistungen, /#contact) — nötig, weil 404.html unter beliebigen Pfaden ausgeliefert wird
Fonts:     Inter + Manrope self-hosted; Material Symbols noch Google-CDN (ROADMAP M1)
Formular:  Web3Forms
```
