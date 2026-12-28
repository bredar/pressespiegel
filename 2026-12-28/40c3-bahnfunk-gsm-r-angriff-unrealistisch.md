---
id: 2026-12-28-40c3-bahnfunk-gsm-r-angriff-unrealistisch
title: "40C3: Geknackter Bahnfunk steuert noch keinen Zug"
date: 2026-12-28
time: "12:00"
category: tech
icon: 🚆
edition: midday
kurz: "Am Hackerkongress 40C3 zeigten Forschende, dass ein 2017 beschriebener Angriff auf den Zugfunk GSM-R in der Praxis kaum durchführbar ist – eine generelle Entwarnung ist das aber nicht."
summary: "Die Sicherheitsforschenden Katja Assaf und Jörn Sobotta haben am 40. Chaos Communication Congress (40C3) in Hamburg drei Jahre Forschung zum Bahnfunk GSM-R vorgestellt. Ein 2017 beschriebener Angriff, mit dem sich einem Zug eine gefälschte Fahrerlaubnis unterschieben liesse, ist demnach praktisch unrealistisch: Für eine Erfolgschance von nur einem Prozent wären rund 610 Millionen abgefangene Nachrichten nötig, was etwa 46 Jahre dauern würde."
gegenstimme: "Die Forschenden selbst warnen vor einer allgemeinen Entwarnung: Die Bewertung gelte nur für diesen einen Angriff, andere Risiken, etwa bei der Verfügbarkeit des Funks, blieben bestehen. Zudem ist der Funkverkehr nach ihren Angaben gar nicht verschlüsselt, wie oft angenommen – nur die Echtheit der Nachrichten wird gesichert. Das gilt auch für die Schweiz, wo die SBB ETCS Level 2 auf mehreren Strecken einsetzt."
sources_json: '[{"name": "heise online: 40C3: Warum ein geknackter Bahnfunk noch keinen Zug steuert", "url": "https://www.heise.de/news/40C3-Warum-ein-geknackter-Bahnfunk-noch-keinen-Zug-steuert-11572289.html"}, {"name": "40C3-Fahrplan: Securing Future Railway Radio – What we can learn from GSM-R", "url": "https://fahrplan.events.ccc.de/congress/2026/fahrplan/speaker/HVW8SPY/"}]'
---
## Hintergrund
Bei ETCS Level 2 tauschen Zug und Strecke sicherheitsrelevante Daten über GSM-R aus; der Zug erhält vom Radio Block Centre seine Fahrerlaubnisse («Movement Authorities»). Abgesichert werden diese Nachrichten durch das Protokoll Euroradio mit einem Message Authentication Code (MAC). Dass Euroradio verschlüsselt, sei ein Mythos, so die Forschenden. Der Angriff von 2017 setzt auf eine MAC-Kollision – eine übliche Verbindung dauert aber nur rund zwölf Minuten. Assaf und Sobotta bauten dafür ohne Budget ein eigenes Labor auf.

## Was jetzt?
GSM-R soll durch das 5G-basierte FRMCS abgelöst werden; Pilotprojekte sind in fünf EU-Ländern geplant. Die Forschenden wollen dazu beitragen, dass Schwächen des alten Systems nicht übernommen werden. Wie verwundbar der Bahnbetrieb ist, zeigte der bundesweite GSM-R-Ausfall in Deutschland am 23. Juni 2026, der wahrscheinlich auf einen Switch-Ausfall zurückging, nicht auf einen Angriff.

## Faktencheck
Gesichert: Inhalt des Vortrags (Kongressprogramm des CCC, Bericht von heise). Die Berechnungen stammen von den Vortragenden selbst und sind noch nicht unabhängig begutachtet.
