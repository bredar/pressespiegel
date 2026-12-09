---
id: 2026-12-09-microsoft-patchday-dezember-rekord-1541-luecken-angriffe-azure-exchange-iis
title: "Rekord-Patchday bei Microsoft: über 1500 Lücken, Angriffe auf Azure, Exchange und IIS laufen bereits"
date: 2026-12-09
time: "12:00"
category: tech
icon: 🛡️
edition: midday
kurz: "Microsoft schliesst im Dezember so viele Lücken wie nie. Für die bereits angegriffene Exchange-Lücke in OWA gibt es weiterhin nur eine Notlösung."
summary: "Microsoft hat am Dezember-Patchday laut BleepingComputer 1541 Sicherheitslücken geschlossen, so viele wie noch nie; 105 davon gelten als kritisch. Angreifer nutzen bereits Lücken in Azure API Management, in Outlook on the Web (OWA) von selbst betriebenen Exchange-Servern und im Webserver IIS aus. Für die OWA-Lücke CVE-2026-145693 gibt es weiterhin keinen Patch, sondern nur eine Notfall-Schutzmassnahme."
gegenstimme: "Microsoft führt die Rekordzahl darauf zurück, dass das Unternehmen zunehmend KI einsetzt, um Lücken zu finden und zu schliessen; die hohe Zahl ist also auch Folge intensiverer Suche und nicht zwingend schlechterer Software. Ein heise-Kommentar vom selben Tag fordert generell «weniger Melodrama» bei Sicherheitslücken. Andererseits stehen Firmen mit eigenen Exchange-Servern drei Tage nach Bekanntwerden einer aktiv ausgenutzten Lücke weiterhin ohne Patch da, und die Notlösung schützt nicht alle Browser."
sources_json: '[{"name": "heise: Microsoft-Patchday, Angriffe auf Azure, Exchange nur mit Notlösung", "url": "https://www.heise.de/news/Microsoft-Patchday-Attacken-auf-Azure-Patch-fuer-Exchange-Luecke-fehlt-noch-11554223.html"}, {"name": "BleepingComputer: December 2026 Patch Tuesday fixes 1,541 flaws", "url": "https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/"}]'
---
## Hintergrund
Bei der OWA-Lücke verschicken Angreifer präparierte Mails; öffnet das Opfer sie in OWA, läuft Schadcode im Browser, und die Angreifer können im Namen des Opfers Mails lesen und versenden. Microsoft hatte die Lücke am 6. Dezember öffentlich gemacht. Die Schutzmassnahme wird auf aktuellen Servern mit Exchange Server Subscription Edition (ab Update-Stand Juni 2026) automatisch eingespielt, sonst über das Exchange on-premises Mitigation Tool. Wer OWA im Internet Explorer oder im IE-Modus von Edge nutzt, bleibt laut heise angreifbar. Heise nennt «mehr als 1300» Lücken, BleepingComputer zählt 1541, weil die Zählweisen sich unterscheiden; 548 weitere wurden schon früher im Monat behoben.

## Was jetzt?
Admins sollten die Updates rasch einspielen, bei Exchange die Notlösung prüfen und IIS patchen. Wie breit die laufenden Angriffe sind, ist laut heise nicht bekannt.

## Faktencheck
Gesichert: Updates, aktiv ausgenutzte Lücken und fehlender Exchange-Patch (heise, BleepingComputer). Die Gesamtzahl hängt von der Zählmethode ab. Das Ausmass der Angriffe ist unklar.
