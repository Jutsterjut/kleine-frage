# Willst du mit mir zusammen sein? 💌

Ein kleines, handyfreundliches Web-Overlay für **Android & iOS** (inkl. WhatsApp-In-App-Browser), komplett ohne externe Skripte oder Tracker.

## Wichtig: So verschickst du es über WhatsApp, ohne dass es als schädlich gilt

Schicke **nicht** die `index.html`-Datei direkt als Dokument über WhatsApp!
- Auf **iOS** öffnen lokale HTML-Dateien in WhatsApp oft gar nicht richtig oder zeigen nur Text/Code.
- Auf **Android** zeigen Browser bei lokalen HTML-Dateien oft Warnungen an.

Stattdessen lädst du den Ordner kostenlos auf einen seriösen **HTTPS-Anbieter** hoch und verschickst einfach den Link:

### Option 1: Netlify Drop (am schnellsten, ca. 1 Minute)
1. Öffne [https://app.netlify.com/drop](https://app.netlify.com/drop).
2. Ziehe den gesamten Ordner `willst-du-mit-mir-zusammen-sein` (mit der `index.html` darin) einfach ins Browserfenster.
3. Du bekommst sofort einen sicheren `https://...netlify.app`-Link, den du direkt in WhatsApp schicken kannst.

### Option 2: GitHub Pages (dauerhaft & sehr vertrauenswürdig)
1. Erstelle auf [https://github.com](https://github.com) ein neues öffentliches Repository (z. B. `kleine-frage`).
2. Lade die `index.html` hoch.
3. Aktiviere unter **Settings → Pages → Branch: main** GitHub Pages.
4. Nach ca. 1 Minute ist deine Seite unter `https://<dein-name>.github.io/kleine-frage/` erreichbar.

### Option 3: Cloudflare Pages / Vercel
Ebenfalls kostenlos mit automatischem HTTPS-Zertifikat und sehr gutem Ruf bei Virenscannern & Browsern.

## Texte anpassen
Öffne `index.html` mit einem Texteditor (oder direkt auf GitHub über das Stift-Symbol) und ändere ganz einfach die `const`-Variablen im Abschnitt **ALLE TEXTE ZUM EINFACHEN ÄNDERN** (ab Zeile 472).
