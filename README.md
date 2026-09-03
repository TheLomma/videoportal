# Video-Portal

Eine schlichte, passwortgeschützte Linktree-artige Seite für YouTube-Videos.

## Struktur

- `index.html` – die komplette Seite (HTML, CSS und JavaScript in einer Datei, kein Build-Schritt nötig)
- `vercel.json` – Konfiguration für Vercel (statisches Hosting, saubere URLs)

## Videos & Passwörter bearbeiten

Öffne `index.html` und suche nach `const simpleVideos = [ ... ]`. Dort können Titel, Info-Text, Passwort und YouTube-Link pro Eintrag angepasst werden:

```js
const simpleVideos = [
  { title: 'Titel des Videos', info: 'Zusatzinfo', password: 'passwort', url: 'https://youtu.be/VIDEO_ID' },
];
```

## Upload zu GitHub

1. Neues Repository auf [github.com/new](https://github.com/new) anlegen (z. B. `video-portal`).
2. Diese Dateien (`index.html`, `vercel.json`, `README.md`, `.gitignore`) in das Repository hochladen:
   - Entweder per Web-Oberfläche: "Add file" → "Upload files" → Dateien per Drag & Drop hinzufügen → "Commit changes".
   - Oder per Terminal:
     ```bash
     git init
     git add .
     git commit -m "Initial commit"
     git branch -M main
     git remote add origin https://github.com/DEIN-NUTZERNAME/video-portal.git
     git push -u origin main
     ```

## Deployment mit Vercel

1. Auf [vercel.com](https://vercel.com) einloggen (am einfachsten mit dem GitHub-Account).
2. "Add New..." → "Project" auswählen.
3. Das eben erstellte GitHub-Repository importieren.
4. Vercel erkennt das Projekt automatisch als statische Seite. Es sind keine weiteren Einstellungen nötig (kein Framework, kein Build-Command).
5. Auf "Deploy" klicken.
6. Nach wenigen Sekunden ist die Seite unter einer `*.vercel.app`-URL live.

Jede weitere Änderung, die auf den `main`-Branch bei GitHub gepusht wird, wird von Vercel automatisch neu deployed.
