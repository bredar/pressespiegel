---
id: 2026-12-29-mistral-bestaetigt-angriff-auf-vibe-sandboxes
title: "Mistral AI bestätigt Einbruch in Sandboxes seines KI-Assistenten Vibe"
date: 2026-12-29
time: "06:00"
category: tech
icon: 🤖
edition: morning
kurz: "Ein Angreifer griff Anfang November auf Arbeitsumgebungen von Vibe zu. Mistral informierte erst an Heiligabend und rät, Schlüssel und Passwörter zu ersetzen."
summary: "Das französische KI-Unternehmen Mistral AI hat einen Einbruch in seine Cloud-Infrastruktur bestätigt: Ein unbekannter Angreifer verschaffte sich Zugriff auf eine begrenzte Zahl von Sandboxes seines KI-Assistenten Vibe, die am 3. und 4. November erstellt wurden. Mistral informierte Betroffene erst an Heiligabend per E-Mail und rät, dort gespeicherte Zugangsdaten und Schlüssel zu widerrufen oder zu ersetzen."
gegenstimme: "Mistral betont, nur während des Angriffs aktive Umgebungen seien erreichbar gewesen, ältere und spätere Daten seien nicht kompromittiert. Kritisch ist die Frist von rund sieben Wochen bis zur Information der Kunden. Zudem zeigt der Fall ein Grundproblem: Nutzer legen in Arbeitsumgebungen von KI-Agenten oft Passwörter und API-Schlüssel ab."
sources_json: '[{"name": "heise: Unbefugter Zugriff auf Mistral-Sandboxes", "url": "https://www.heise.de/news/Mistral-bestaetigt-Cyberangriff-auf-isolierte-Cloud-Umgebungen-von-Vibe-11572604.html"}, {"name": "BleepingComputer: Mistral AI discloses breach, asks users to rotate credentials", "url": "https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/"}]'
---
## Hintergrund
Die Sandboxes sind temporäre, eigentlich abgeschottete Umgebungen, in denen Nutzer Programmieraufgaben (Vibe Code) oder Dokumentenverarbeitung (Vibe Work) an KI-Agenten delegieren. Mistral kann nach eigenen Angaben nicht genau nachvollziehen, welche Inhalte darin lagen und ob oder was kopiert wurde. Je nach Nutzung könnten Quellcode aus angebundenen GitHub-Projekten, hochgeladene Dokumente und ganze KI-Sitzungsverläufe betroffen sein.

## Was jetzt?
Betroffene sollten Passwörter, API-Schlüssel und Tokens, die in Vibe-Umgebungen verwendet wurden, ersetzen. Mit gültigen Schlüsseln könnten Angreifer im schlimmsten Fall auf externe Systeme zugreifen.

## Faktencheck
Gesichert: Vorfall und Zeitraum (Mitteilung von Mistral an Kunden, wiedergegeben von BleepingComputer und heise). Unklar: Umfang des Datenabflusses, Täterschaft, Zahl der Betroffenen und der Grund für die späte Benachrichtigung.
