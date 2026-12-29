---
id: 2026-12-29-40c3-starlink-terminal-gehackt
title: "40C3: Wiener Studenten knacken Starlink-Terminals aus der Ferne"
date: 2026-12-29
time: "06:00"
category: tech
icon: 🛰️
edition: morning
kurz: "Am Chaos Communication Congress zeigten zwei TU-Wien-Studenten den ersten vollständigen Fernzugriff auf eine Starlink-Schüssel. SpaceX zahlte 100'000 Dollar."
summary: "Zwei Studenten der TU Wien, Georg Felber und Johannes Berndorfer, haben am 40. Chaos Communication Congress in Hamburg den ersten vollständigen Fernzugriff auf ein Starlink-Nutzerterminal vorgeführt. Über eine Kette mehrerer Schwachstellen erlangten sie Root-Rechte und konnten beliebigen Code ausführen. SpaceX zahlte ihnen laut Golem eine Prämie von 100'000 Dollar."
gegenstimme: "SpaceX hat die Forscher belohnt und die erste Lücke laut Golem nach einem Tag geschlossen – ein Hinweis auf funktionierende Meldeprozesse. Offen bleibt, wie lange Terminals verwundbar waren und ob staatliche Angreifer ähnliche Lücken bereits kennen. Der Angriff erforderte zudem eine aufwendige, mehrstufige Kette und ist kein Werkzeug für jedermann."
sources_json: '[{"name": "heise: Root-Zugriff auf Starlink – Hacker knacken Satellitenschüssel", "url": "https://www.heise.de/news/40C3-Erfolgreicher-Root-Zugriff-auf-Starlink-Nutzerterminal-demonstriert-11572662.html"}, {"name": "Golem: Starlink-Terminals gehackt – Wiener Studenten kassieren 100''000 Dollar", "url": "https://www.golem.de/news/starlink-terminals-gehackt-wiener-studenten-kassieren-100-000-us-dollar-praemie-2612-216783.html"}]'
---
## Hintergrund
Die Forscher extrahierten zunächst die Firmware und emulierten sie. Einstiegspunkt war ein Stack-Overflow im Prozess sxtftpd, über den das Netzteil per FTP Firmware-Updates erhält. Danach entwickelten sie nach eigenen Angaben neue Heap-Exploit-Techniken gegen die C-Bibliothek musl und kombinierten sie mit einem Kernel-Exploit.

Das Terminal ist die entscheidende Sicherheitsgrenze, weil es sich gegenüber dem Satellitennetz authentifiziert. Seit dem Ukraine-Krieg ist Starlink militärisch bedeutsam und damit ein Ziel staatlicher Akteure.

## Was jetzt?
Wer ein Starlink-Terminal betreibt, sollte sicherstellen, dass es aktuelle Firmware erhält; Updates verteilt SpaceX in der Regel automatisch.

## Faktencheck
Gesichert: Vortrag und technischer Ablauf (heise, Golem, Aufzeichnung bei media.ccc.de). Nur behauptet: ein von den Forschern zitierter Bericht, wonach Russland und China das Starlink-Netz angreifen wollten – nicht unabhängig überprüft. Ob alle Lücken geschlossen sind, ist unklar.
