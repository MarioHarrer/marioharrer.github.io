---
title: "Drohnenprojekt"
weight: 30
kurz: "Eine Drohne über eine eigene Webseite steuern, Routen speichern und automatisch nachfliegen."
status: "Abgeschlossen · Schulprojekt"
zeitraum: "Schuljahr 2025/26"
team: "Teamprojekt"
rolle: "Frontend"
bilder:
  - datei: "/bilder/projekte/Drohnen.png"
    text: "Startseite: Drohne verbinden und Steuerung auswählen"
  - datei: "/bilder/projekte/Drohnen2.png"
    text: "Steuerungs-Zentrale mit Telemetrie, Videobereich und Flugroute"
technologien: ["Angular", "TypeScript", "HTML/CSS", "WebSockets", "Python", "FastAPI", "MariaDB", "Docker"]
repo: "https://github.com/stadlerp16/Drohnenprojekt"
repohinweis: "Das Repository liegt beim Account meines Teamkollegen. Meine Arbeit ist im Branch „Mario“."
---

## Das Problem

Eine Drohne wird normalerweise über die App des Herstellers geflogen. Flüge lassen sich dort weder speichern noch genau wiederholen, und die Messdaten der Drohne sieht man nur eingeschränkt.

## Die Lösung

Wir haben eine eigene Webseite gebaut, über die man eine DJI-RoboMaster-Drohne steuert: mit der Tastatur, mit einem Controller oder per Touch. Die Webseite zeigt das Live-Bild der Kamera, die Telemetriedaten der Drohne und eine 2D-Karte des Flugs. Geflogene Routen werden in einer Datenbank gespeichert und können später automatisch nachgeflogen werden.

## Mein Anteil

Ich war für das Frontend zuständig:

- Dashboard mit Live-Bild, Steuerung und Telemetrie, auch auf kleinen Bildschirmen benutzbar
- Steuerung über die Tastatur im Browser
- Anbindung an das Backend über REST und WebSockets

## Was ich gelernt habe

- Wie man Echtzeitdaten wie Telemetrie und Videostream über WebSockets im Frontend anzeigt
- Wie man Tastatureingaben so verarbeitet, dass die Drohne direkt und zuverlässig reagiert
- Wie Frontend und Backend parallel entwickelt werden, wenn man sich vorher auf eine klare Schnittstelle einigt
