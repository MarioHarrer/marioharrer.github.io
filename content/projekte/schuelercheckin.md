---
title: "SchülerCheckIn"
weight: 20
kurz: "Anwesenheit per persönlichem QR-Code statt Nachfragen zu Beginn jeder Stunde."
status: "Abgeschlossen · Schulprojekt"
zeitraum: "Schuljahr 2024/25"
team: "Teamprojekt"
rolle: "Datenbank und Teile des Frontends"
bilder:
  - datei: "/bilder/projekte/Check1.png"
    text: "Startseite des SchülerCheckIn"
  - datei: "/bilder/projekte/Check2.png"
    text: "Registrierung mit E-Mail und Passwort"
  - datei: "/bilder/projekte/Check3.png"
    text: "Anmeldung"
technologien: ["C#", "ASP.NET Core MVC", "Entity Framework Core", "SQLite", "ASP.NET Identity", "ZXing.Net", "Bootstrap"]
repo: "https://github.com/MarioHarrer/SchuelerCheckIN2025"
repohinweis: ""
---

## Das Problem

Zu Beginn jeder Stunde fragt die Lehrkraft, wer anwesend ist. Das kostet jedes Mal Unterrichtszeit.

## Die Lösung

Schülerinnen und Schüler registrieren sich in der Web-App und erhalten einen persönlichen QR-Code. Zum Einchecken scannen sie ihn an einem QR-Code-Scanner. Lehrkräfte melden sich mit einem Admin-Konto an und sehen alle anwesenden Schülerinnen und Schüler auf einen Blick. Alle Daten liegen in einer Datenbank.

## Mein Anteil

- Datenbank: Datenmodell für die Schülerdaten (E-Mail, Klasse, Anwesenheit, Uhrzeit des Check-ins, Admin-Rolle) und die Migrations mit Entity Framework Core
- Mitarbeit am Frontend, an den Ansichten für die Schülerdaten

Den Server und die übrige Logik haben meine Teamkollegen umgesetzt.

## Was ich gelernt habe

- Wie MVC Daten, Logik und Oberfläche trennt
- Wie man Benutzerrollen (Schüler und Admin) sauber voneinander abgrenzt
- Wie man Datenbankänderungen mit Migrations nachvollziehbar versioniert
