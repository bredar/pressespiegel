---
id: 2026-12-27-microsoft-ki-cyberangriff-30-dollar-finanzfirmen
title: "Microsoft-Analyse: Hacker griff 25 Finanzziele mit KI-Agenten für rund 30 Dollar an"
date: 2026-12-27
time: "06:00"
category: tech
icon: 🤖
edition: morning
image: "https://www.microsoft.com/en-us/security/blog/wp-content/uploads/2026/03/MS_Actional-Insights_Adversarial-AI.png"
kurz: "Offen zugängliche Server von Cyberkriminellen gewähren Microsoft einen seltenen Einblick in autonome KI-Angriffe – inklusive extrem tiefer Modellkosten von etwa 30 Dollar in fünf Tagen."
summary: "Laut einer am 23. Dezember veröffentlichten und am Wochenende breit diskutierten Untersuchung von Microsoft Security Research nutzte ein Angreifer KI-Agenten über fünf Tage hinweg für Attacken auf 25 Webadressen von Finanzinstituten weltweit. Die geschätzten reinen KI-Modellkosten lagen bei lediglich rund 30 US-Dollar für fast 1,6 Milliarden verarbeitete Tokens. Microsoft fand die Protokolle auf hunderten schlecht abgesicherten Servern der Täter selbst."
gegenstimme: "Die publikumswirksame Zahl von «30 Dollar» deckt laut Microsoft ausschliesslich die Inferenzkosten der KI-Modelle ab; Ausgaben für Server, Infrastruktur und die menschliche Steuerung fehlen. Zudem legt der Bericht nahe, dass sich die autonomen Agenten teils noch ungeschickt verhalten und ihre Betreiber nicht automatisch erfolgreich in die Zielsysteme eindringen konnten."
sources_json: '[{"name":"Microsoft Security Blog: Behind the prompts (Primärquelle)","url":"https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/"},{"name":"tech-ish.com: A hacker spent just $30 on AI to attack financial firms","url":"https://tech-ish.com/2026/12/26/microsoft-hacker-ai-attack-30-dollars/"}]'
---
## Hintergrund
Microsoft untersuchte sogenannte Agentic Offensive Frameworks (AOFs), deren Betreiber Arbeitsdateien und Chatverläufe versehentlich ungeschützt im Internet stehen liessen. Im analysierten Finanzfall verwendete das Framework CyberStrikeAI über fünf Tage die Modelle «deepseek-flash» (62 Prozent der Tokens) und «deepseek-v4.1-flash-1017-uncensored» (38 Prozent). Dass fast 1,6 Milliarden Tokens nur rund 30 Dollar kosteten, lag laut Microsoft vor allem am Caching: Rund 95 Prozent der Eingabe-Tokens wurden zwischengespeichert und schlugen nur mit etwa 5 Dollar zu Buche. Auf einem weiteren Server stiessen die Forscher auf tausende geleakte Identitäts- und Bankdaten wie Pässe, Kontoauszüge und KYC-Unterlagen.

## Was jetzt?
Die Erkenntnisse verschärfen den Druck auf Banken und IT-Teams, automatisierte Erkennungssysteme an deutlich höhere Angriffsfrequenzen anzupassen. Zugleich rücken die Nutzungsbedingungen und Sicherheitsfilter offener beziehungsweise wenig eingeschränkter KI-Modelle weiter in den Fokus von Aufsichtsbehörden.

## Faktencheck
Gesichert sind die von Microsoft veröffentlichten technischen Messdaten aus den offenen Täter-Servern, darunter Token-Menge, Modellnamen und die Zahl von 25 angegriffenen Domains. Unklar bleibt, welche Finanzinstitute genau betroffen waren, ob die Angriffe dort erfolgreich waren und wie hoch die tatsächlichen Gesamtkosten inklusive Infrastruktur lagen; die Schätzung von 30 Dollar ist eine reine Modellkosten-Rechnung.
