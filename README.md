# Portfolio von Mario Harrer

Persönliche Portfolio-Website, gebaut mit dem Static Site Generator [Hugo](https://gohugo.io/) und automatisch über GitHub Actions auf GitHub Pages veröffentlicht.

## Lokal starten

```bash
hugo server
```

Danach ist die Seite unter http://localhost:1313 erreichbar und lädt bei jeder Änderung neu.

## Aufbau

| Ordner | Inhalt |
|---|---|
| `content/` | Alle Texte als Markdown, eine Datei pro Seite |
| `content/projekte/` | Eine Datei pro Projekt (Steckbrief oben im Front Matter) |
| `layouts/` | Eigene HTML-Templates, kein fremdes Theme |
| `assets/css/style.css` | Gestaltung (schlicht in Weiß und Grau, Dark Mode) |
| `static/bilder/` | Screenshots, Fotos und Zertifikate |
| `.github/workflows/hugo.yml` | Baut und veröffentlicht die Seite bei jedem Push auf `main` |

## Datenschutz

Keine Cookies, keine Tracker, keine Schriftarten oder Skripte von fremden Servern (es wird die Systemschrift verwendet).

## KI-Einsatz

Beim Hugo-Grundgerüst, bei Textentwürfen und bei Anpassungen am Design habe ich Claude (KI) verwendet. Die Inhalte habe ich geprüft und überarbeitet.
