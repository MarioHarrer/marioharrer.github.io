# Anleitung: Portfolio fertigstellen und veröffentlichen

Diese Datei ist nur für dich. Lösche sie, bevor du das Repository öffentlich machst, oder lass sie drin, sie wird nicht auf der Seite angezeigt.

## 1. Was du noch selbst ergänzen musst

- [ ] **E-Mail-Adresse** in `hugo.toml` bei `email` eintragen (steht auf Kontakt und Impressum).
- [ ] **Screenshots/Fotos** für jedes Projekt speichern, Breite ca. 1200 px, als JPG:
  - `static/bilder/projekte/bullseyeblick.jpg` (Foto vom Prototyp oder der Web-App)
  - `static/bilder/projekte/schuelercheckin.jpg`
  - `static/bilder/projekte/drohnenprojekt.jpg`
  - `static/bilder/projekte/campusmanager.jpg`
  Sobald eine Datei da ist, erscheint das Bild automatisch auf der Karte und der Projektseite.
- [ ] Optional: **Foto von dir** als `static/bilder/mario.jpg` und in `content/_index.md` bei `bild:` eintragen.
- [ ] **Teamnamen** bei SchülerCheckIn, Drohnenprojekt und CampusManager eintragen (Feld `team:`), und deine Teamkollegen fragen, ob du die Projekte zeigen darfst.
- [ ] **Diplomarbeit:** mit den Betreuern klären, ob das Repository öffentlich verlinkt werden darf. Wenn nicht: `repo:` leer lassen und bei `repohinweis:` „Der Code ist nicht öffentlich.“ schreiben.
- [ ] **Bundesheer-Praktikum:** kurz nachfragen, ob „Tätigkeiten im Netzwerkbereich“ so öffentlich stehen darf.

## 2. Texte, die du prüfen und in deinen eigenen Worten anpassen musst

Der Auftrag sagt: „Die Texte über euch schreibt ihr selbst.“ Diese Stellen habe ich aus deinen Stichworten formuliert oder aus dem Code abgeleitet. Lies sie durch und ändere alles, was nicht stimmt oder nicht nach dir klingt:

- `content/ziele.md`: komplett neu nach deinen Angaben (Zivildienst, danach Netzwerktechnik, kein Studium direkt). Der alte Text war voller Floskeln.
- `content/projekte/drohnenprojekt.md`: Problem, „Mein Anteil“ und „Gelernt“. Stimmt, dass du das Dashboard und die Tastatursteuerung gebaut hast? Schuljahr 2025/26 richtig?
- `content/projekte/campusmanager.md`: „Mein Anteil“ und „Gelernt“. Habt ihr das Figma-Design gemeinsam gemacht? Schuljahr richtig?
- `content/projekte/schuelercheckin.md`: Schuljahr 2024/25 richtig?
- `content/ausbildung.md`: der Satz „Schwerpunkte: …“ und die Praktikumsbeschreibungen.

## 3. Veröffentlichen (einmalig, ca. 20 Minuten)

1. **Hugo installieren:** Windows `winget install Hugo.Hugo.Extended`, Mac `brew install hugo`.
2. Ordner entpacken, darin `hugo server` ausführen und http://localhost:1313 öffnen. So siehst du jede Änderung sofort.
3. Auf GitHub (privater Account **MarioHarrer**) ein neues, **öffentliches** Repository namens `marioharrer.github.io` anlegen. Mit genau diesem Namen ist deine Seite später unter https://marioharrer.github.io erreichbar.
4. Im Ordner:
   ```bash
   git init
   git add .
   git commit -m "Portfolio-Seite mit Hugo"
   git branch -M main
   git remote add origin https://github.com/MarioHarrer/marioharrer.github.io.git
   git push -u origin main
   ```
5. Im Repository auf GitHub: **Settings → Pages → Source: „GitHub Actions“** auswählen.
6. Unter **Actions** siehst du den Build. Nach 1–2 Minuten ist die Seite online. Ab jetzt reicht `git push`, um Änderungen zu veröffentlichen.

## 4. Vor der Abgabe testen

- [ ] Seite am Handy, Tablet und Laptop öffnen (oder im Browser F12 → Gerätesymbol).
- [ ] Jeden Link einmal anklicken, auch die Repository-Links und die Zertifikate.
- [ ] Texte auf Rechtschreibung prüfen.
- [ ] Prüfen, dass keine Passwörter im Repo sind. Tipp: In CampusManager und Drohnenprojekt stehen in `docker-compose.yml` Test-Passwörter wie `supersecret`. Das sind nur lokale Entwicklungswerte, aber du solltest sie erklären können, falls jemand fragt.
- [ ] Tipp für mehr Eindruck: Deine Projekt-Repos haben noch keine eigene README. Eine kurze README mit Screenshot und Startanleitung in jedem Repo macht viel aus, weil Personaler dort als Nächstes hinklicken.

## 5. Abgabe

- Link zum Repository: https://github.com/MarioHarrer/marioharrer.github.io
- Link zur Website: https://marioharrer.github.io

## 6. Notizen für die Kurzpräsentation

- **Seite zeigen und ein Projekt erklären:** am besten BullseyeBlick (Homographie, manuelle Korrektur als Plan für Fehlerfälle).
- **Warum Hugo:** ein einziges Programm ohne Abhängigkeiten, sehr schneller Build, große Community, aktive Entwicklung (aktuelle Version 0.172, regelmäßige Releases). Statt eines fertigen Themes eigene Templates, damit die Seite eine persönliche Note hat (schlichtes Design in Weiß und Grau).
- **Wie leicht sind Inhalte zu erstellen:** neues Projekt = eine neue Markdown-Datei in `content/projekte/`, Steckbrief oben, Text darunter. `git push` und GitHub Actions veröffentlicht automatisch.
- **Benutzerfreundlichkeit und was du anders machen würdest:** das musst du nach deiner eigenen Erfahrung beantworten (z. B. Go-Templates sind am Anfang ungewohnt, Screenshots früher sammeln).
- **KI-Einsatz offenlegen:** Ich habe Claude (KI) verwendet, um aus meinen Stichworten, dem Lebenslauf und den Repositories Texte vorzuformulieren und das Hugo-Grundgerüst samt Deployment zu erstellen. Die Texte habe ich danach geprüft und angepasst. Ergänze, wo die KI nicht geholfen hat oder falsch lag.
