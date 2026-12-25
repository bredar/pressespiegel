---
id: 2026-12-25-linux-hintertuer-anacron-debian-ubuntu-geschlossen
title: "Linux: Gezielte Hintertür in Debian und Ubuntu nach einem Jahr geschlossen"
date: 2026-12-25
time: "17:00"
category: tech
icon: 🔐
edition: evening
kurz: "Google-Sicherheitsforscher deckten eine manipulierte Fehlerkorrektur im Systemdienst anacron auf. Sie erlaubte Root-Rechte auf Debian testing, Ubuntu 26.10 und Kali Linux."
summary: "Sicherheitsforscher von Google haben eine vor rund einem Jahr absichtlich eingebaute Hintertür im Linux-Systemdienst anacron entdeckt, die Debian-Entwicklungszweige sowie Ubuntu 26.10 und Kali Linux betraf. Die am 24. Dezember 2026 auf der Mailingliste oss-security veröffentlichte Lücke (anacron 2.3-46 bis 2.3-53) ermöglichte es lokalen Angreifern, eine versteckte 4-KByte-Datei mit vollen Root-Rechten auszuführen. Debian hat mit Version 2.3-53.1 ein bereinigtes Paket veröffentlicht."
gegenstimme: "Sicherheitsfachleute relativieren das akute Risiko für produktive Server: Stabile Debian-Releases waren offenbar nicht betroffen, zudem setzte die Ausnutzung bereits lokale Benutzerrechte sowie eine exakt zum versteckten SHA-256-Hash passende Datei voraus. Dennoch werten Experten den Vorfall als weiteres Warnzeichen für zu dünne Code-Prüfungen bei wenig gewarteten Open-Source-Paketen."
sources_json: '[{"name":"heise online: Linux – Hintertür in Debian und Ubuntu nach einem Jahr geschlossen","url":"https://www.heise.de/news/Linux-Hintertuer-in-Debian-und-Ubuntu-nach-einem-Jahr-geschlossen-11571719.html"},{"name":"hol.org: Debian anacron backdoor in 2.3-46 to 2.3-53 runs payloads as root","url":"https://hol.org/blog/debian-anacron-backdoor"}]'
---
## Hintergrund
Laut Analysen begann der Vorfall im November 2025 mit einer Fehlermeldung eines Entwicklers auf Debian, gefolgt von einem Patch im Dezember 2025. Der manipulierte Code versteckte den SHA-256-Prüfwert einer rund 4 KByte grossen Nutzdatei in einer Fehlermeldung der Datei readtab.c. Stimmte eine Datei im Verzeichnis /tmp mit diesem Hash überein, führte anacron sie ohne Protokollierung mit Administratorrechten aus. Über die automatische Paketübernahme gelangte die Hintertür unter anderem in Ubuntu 26.10 Desktop, Kali Linux und Raspbian testing.

## Was jetzt?
Google Security meldete den Fund am 23. Dezember an Debian und machte ihn am 24. Dezember öffentlich. Nutzer betroffener Entwicklungszweige sowie von Ubuntu 26.10 sollten umgehend ihre Paketverwaltung aktualisieren und auf die bereinigte anacron-Version wechseln.

## Faktencheck
Gesichert sind der technische Ablauf, die betroffenen Versionen (2.3-46 bis 2.3-53), die Schliessung mit 2.3-53.1 sowie die Meldung durch Google Security laut heise online und hol.org. Unklar ist weiterhin, was genau die zum versteckten Hash passende Nutzdatei tat und wer hinter dem Entwicklerkonto steckte. Eine Ausnutzung in freier Wildbahn wurde bislang nicht dokumentiert.
