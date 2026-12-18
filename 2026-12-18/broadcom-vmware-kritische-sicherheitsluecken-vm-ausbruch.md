---
id: 2026-12-18-broadcom-vmware-kritische-sicherheitsluecken-vm-ausbruch
title: "IT-Sicherheit: Broadcom warnt vor kritischen VMware-Lücken mit Risiko für VM-Ausbruch"
date: 2026-12-18
time: "12:00"
category: tech
icon: 🛡️
edition: midday
image: "https://www.golem.de/2612/216536-614830-614827.jpg"
kurz: "Broadcom schliesst 13 Schwachstellen in VMware-Produkten, darunter drei kritische Lücken (CVSS 9,3), die Code-Ausführung auf dem Hostsystem ermöglichen."
summary: "Broadcom hat Sicherheitsupdates für mehrere VMware-Produkte veröffentlicht, mit denen insgesamt 13 Schwachstellen geschlossen werden. Drei davon – CVE-2026-149556, CVE-2026-149557 und CVE-2026-149558 – sind mit einem CVSS-Wert von jeweils 9,3 als kritisch eingestuft. Ein Angreifer mit lokalen Administratorrechten innerhalb einer virtuellen Maschine kann darüber aus der VM ausbrechen und Schadcode direkt auf dem Hostsystem ausführen."
gegenstimme: "IT-Verantwortliche kritisieren den ungünstigen Zeitpunkt der Sicherheitswarnung unmittelbar vor den Feiertagen, den VMware selbst als «nicht optimal» bezeichnet. Zudem erfordert der empfohlene Workaround – das Deaktivieren der 3D-Grafik – einen Neustart jedes betroffenen Gastbetriebssystems, was in produktiven Rechenzentren kurzfristig für erheblichen Aufwand sorgt."
sources_json: '[{"name":"Golem.de: Broadcom warnt – Kritische VMware-Lücken ermöglichen VM-Ausbruch","url":"https://www.golem.de/news/vm-ausbruch-moeglich-broadcom-warnt-vor-kritischen-vmware-luecken-2612-216536.html"},{"name":"The Register: Three critical VMware vulns allow attackers to execute code on the host","url":"https://www.theregister.com/virtualization/2026/12/18/three-critical-vmware-vulns-allow-attackers-to-execute-code-on-the-host/5317592"}]'
---
## Hintergrund
Ursache der drei kritischen VM-Ausbruch-Lücken ist laut den Berichten ein virtuelles SVGA-Grafikgerät in den betroffenen VMware-Umgebungen. Gefährdet sind demnach virtuelle Maschinen, bei denen die 3D-Grafikbeschleunigung aktiviert ist. Da VMware-Infrastrukturen in Unternehmen, Behörden und Cloud-Umgebungen weit verbreitet sind, gelten VM-Escape-Schwachstellen als besonders heikel: Gelingt einem Angreifer nach dem Eindringen in eine einzelne VM der Sprung auf den Host, kann er potenziell sämtliche weiteren virtuellen Maschinen auf demselben Server kompromittieren.

## Was jetzt?
Administratoren werden dringend aufgefordert, die von Broadcom bereitgestellten Patches zeitnah einzuspielen. Wo ein sofortiges Update vor den Feiertagen nicht möglich ist, empfiehlt VMware als Übergangsmassnahme, die 3D-Grafikfunktion in den betroffenen VMs abzuschalten und die jeweiligen Gastsysteme neu zu starten.

## Faktencheck
Gesichert: Die 13 geschlossenen Schwachstellen, die drei kritischen CVE-Nummern (CVE-2026-149556 bis -149558) mit CVSS 9,3, die Betroffenheit der virtuellen SVGA-Komponente bei aktivierter 3D-Grafik sowie die Patch- und Workaround-Empfehlungen sind durch Golem und The Register übereinstimmend belegt.
