---
title: "BullseyeBlick"
weight: 10
kurz: "Diplomarbeit: Kameras erkennen den Dartpfeil und zählen die Punkte automatisch, mit manueller Korrektur."
status: "Laufend · Diplomarbeit"
zeitraum: "Schuljahr 2026/27, Abgabe 07.04.2027"
team: "Mario Harrer, Philipp Stadler"
rolle: "Projektleiter, Bildverarbeitung, Spiellogik, Frontend"
bilder:
  - datei: "/bilder/projekte/Dart.png"
    text: "Web-App: Spielansicht mit Punktestand und interaktiver Dartscheibe"
  - datei: "/bilder/projekte/Dart2.jpeg"
    text: "Prototyp: Dartscheibe mit drei Kameras"
technologien: ["Java", "Quarkus", "Python", "OpenCV", "SAM 2", "JavaScript", "HTML/CSS", "WebSockets", "Docker"]
repo: "https://github.com/MarioHarrer/DartAutoscoring"
repohinweis: ""
---

## Das Problem

Wer Dart spielt, muss nach jedem Wurf die Punkte in eine App tippen. Das unterbricht den Spielfluss und lenkt vom nächsten Wurf ab.

## Die Lösung

Kameras erkennen den Pfeil im Board und den dazugehörigen Score, der automatisch dem aktuellen Wurf zugeordnet wird. Eine Web-App führt durch das Spiel: Sie zeigt den aktuellen Spieler und den Punktestand und wertet das Spielende automatisch aus. Liegt die Erkennung einmal falsch, lässt sich der Score mit wenigen Klicks manuell korrigieren. Das Spiel läuft weiter, es gehen keine Daten verloren. Mehrere Benutzer können sich registrieren und sehen jeweils ihre eigenen Spiele. Das Gesamtsystem wird als Docker-Image bereitgestellt und läuft damit ohne manuelle Installation auf einem Laptop.

## Mein Anteil

- Projektleitung: Arbeitspakete, Meilensteine und Zeitplan
- Recherche zur Positionierung des Prototyps, Auswahl der Komponenten und Zusammenbau (gemeinsam mit Philipp)
- Pfeilerkennung und Homographie: Das Kamerabild wird perspektivisch entzerrt, sodass die Scheibe wie von vorne betrachtet vorliegt und ein Treffer einem Segment zugeordnet werden kann
- Manuelle Korrektur falsch erkannter Scores
- Spielablauf mit Team-Modus, automatischem Punkteabzug und Einstellungen
- Frontend: interaktive Dartscheibe
- Geplant: Sprachausgabe des Scores

## Was ich dabei lerne

- Wie man mit Homographie ein schräg aufgenommenes Kamerabild entzerrt und Bildpunkte einem Segment der Dartscheibe zuordnet
- Wie man ein KI-Modell in eine Anwendung einbindet und mit Fehlerfällen plant: Deshalb ist die manuelle Korrektur ein Muss-Ziel und das Spiel bleibt auch bei falscher Erkennung lauffähig
- Wie man ein Projekt leitet: Arbeitspakete, Meilensteine und ein Zeitplan bis zur Abgabe
