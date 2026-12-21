---
title: "CampusManager"
weight: 40
kurz: "Kalender-Web-App mit Tagesübersicht, Aufgaben und Wetter, vom Figma-Entwurf bis zum Backend."
status: "Abgeschlossen · Schulprojekt"
zeitraum: "Schuljahr 2025/26"
team: "Teamprojekt"
rolle: "Frontend und Backend"
bilder:
  - datei: "/bilder/projekte/Campus.png"
    text: "Kalenderansicht im CampusManager"
technologien: ["Angular", "TypeScript", "Tailwind CSS", "NestJS", "TypeORM", "PostgreSQL", "Keycloak", "Docker", "Figma"]
repo: "https://github.com/MarioHarrer/CampusManager"
repohinweis: ""
---

## Das Problem

Termine, Aufgaben und Abgaben sind im Schulalltag über viele Stellen verteilt. Man verliert leicht den Überblick, was heute eigentlich ansteht.

## Die Lösung

Der CampusManager ist eine Web-App mit Kalender. Man kann Einträge anlegen, bearbeiten und löschen und sieht auf der Startseite sofort, was heute ansteht. Dazu zeigt die App das aktuelle Wetter über die Open-Meteo-API. Die Anmeldung läuft über Keycloak, die Daten liegen in einer PostgreSQL-Datenbank. Bevor wir programmiert haben, haben wir die Oberfläche in Figma entworfen.

## Mein Anteil

Wir haben im Team sowohl das Frontend als auch das Backend gemeinsam entwickelt. Ich habe in beiden Bereichen mitgearbeitet:

- Frontend in Angular: Kalender, Tagesübersicht und Formulare für Einträge
- Backend in NestJS: REST-Schnittstelle für die Einträge und Anbindung an die Datenbank
- Design der Oberfläche in Figma

## Was ich gelernt habe

- Wie man aus einem Figma-Entwurf eine echte Oberfläche baut
- Wie eine REST-API mit NestJS aufgebaut ist und wie Frontend und Backend darüber zusammenspielen
- Wie man eine Anmeldung mit Keycloak einbindet, statt sie selbst zu programmieren
