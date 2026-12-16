---
id: 2026-12-16-kritische-luecken-vcenter-netscaler-onlyoffice-aktiv-ausgenutzt
title: "Kritische Lücken in VMware vCenter, NetScaler und OnlyOffice werden aktiv angegriffen"
date: 2026-12-16
time: "12:00"
category: tech
icon: 🔓
edition: midday
kurz: "Die US-Behörde Cisa warnt vor einer aktiv ausgenutzten vCenter-Lücke (CVSS 9,8); auch NetScaler und OnlyOffice werden attackiert, teils mit KI-Agenten."
summary: "Angreifer nutzen derzeit Sicherheitslücken in VMware vCenter, Citrix NetScaler SVM und OnlyOffice Workspace aus, die sich ohne Anmeldung aus dem Netz missbrauchen lassen. Die US-Cybersicherheitsbehörde Cisa hat die vCenter-Lücke CVE-2026-123903 (CVSS 9,8) in ihren Katalog aktiv ausgenutzter Schwachstellen aufgenommen. Patches sind verfügbar."
gegenstimme: "Die Beobachtung von KI-Agenten bei NetScaler-Angriffen stammt von einem einzelnen Sicherheitsunternehmen (DefusedCyber) und betrifft Köder-Systeme (Honeypots); wie verbreitet solche Angriffe auf reale Systeme sind, ist offen. Betroffen sind bei vCenter vor allem ältere Versionen, aktuelle, gepflegte Installationen sind laut Golem nicht verwundbar."
sources_json: '[{"name": "heise online: Angriffe auf Lücken in OnlyOffice, NetScaler und vCenter", "url": "https://www.heise.de/news/Angriffe-auf-Luecken-in-OnlyOffice-NetScaler-und-vCenter-11562407.html"}, {"name": "Golem: Kritische VMware-Lücke wird aktiv ausgenutzt", "url": "https://www.golem.de/news/admin-zugriff-moeglich-kritische-vmware-luecke-wird-aktiv-ausgenutzt-2612-216433.html"}]'
---
## Hintergrund
Die vCenter-Lücke steckt im VMware Directory Service und betrifft ältere Versionen von vCenter Server, VMware Cloud Foundation und Telco Cloud Platform; ein Angreifer mit Netzwerkzugriff kann die Authentifizierung umgehen. Bei NetScaler SVM (CVE-2026-141110, CVSS4 9,4) lässt sich ebenfalls die Anmeldung umgehen; Citrix hat am Patchday vergangene Woche Updates veröffentlicht. Laut DefusedCyber setzte ein KI-Pentesting-Agent einen öffentlichen Exploit ein und verbrachte danach sechs Stunden mit Aufklärung, dem Abgreifen von Konfigurationsdaten und dem Einrichten von Shells.

Die Meldung passt zur Warnung des Schweizer BACS vom selben Tag, wonach KI-Agenten bekannte Lücken in hohem Tempo ausnutzen.

## Was jetzt?
Administratoren sollten betroffene Systeme sofort aktualisieren und nicht öffentlich erreichbar machen.

## Faktencheck
Gesichert: aktive Ausnutzung der vCenter-Lücke (Cisa-KEV-Eintrag, Golem, heise). Teilweise belegt: der Einsatz von KI-Agenten, der nur von einer Quelle und auf Honeypots beobachtet wurde.
