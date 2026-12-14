---
id: 2026-12-14-azure-stoerung-rdagent-cloudspeicher-indigo-280-fluege-gestrichen
title: "Azure-Panne legt Microsofts Cloudspeicher lahm – IndiGo streicht über 280 Flüge"
date: 2026-12-14
time: "12:00"
category: tech
icon: ☁️
edition: midday
kurz: "Ein fehlerhafter Software-Agent liess in der Nacht Speichercluster in fast allen Azure-Regionen ausfallen. In Indien strandeten Tausende Passagiere."
summary: "Ein Fehler im Microsoft-Clouddienst Azure hat von Sonntag 18:20 bis Montag 5:30 Uhr Schweizer Zeit Teile der Speicherinfrastruktur in mehreren Regionen lahmgelegt. In Indien strich die grösste Fluggesellschaft IndiGo, deren Reservationssystem betroffen war, mehr als 280 Flüge, laut Luftfahrtministerium rund 12 Prozent ihrer für Montag geplanten Verbindungen."
gegenstimme: "Microsoft erklärt, es gebe keine Hinweise auf einen Cyberangriff und Kundendaten seien nicht gefährdet gewesen; das lässt sich von aussen nicht überprüfen. Welche Softwareänderung den Fehler auslöste, untersucht der Konzern noch. Kritiker der Cloud-Konzentration sehen sich bestätigt: Golem spricht von einer «erneuten» weitreichenden Störung."
sources_json: '[{"name": "BBC: India''s biggest airline cancels flights after Microsoft outage", "url": "https://www.bbc.co.uk/news/articles/cmlyd4k9gk25o?at_medium=RSS&at_campaign=rss"}, {"name": "Golem: Fehlerhafter Agent legt Microsofts Cloudspeicher lahm", "url": "https://www.golem.de/news/azure-fehlerhafter-agent-legt-microsofts-cloudspeicher-lahm-2612-216327.html"}, {"name": "Tagesschau: Störungen bei Meta-Diensten (Abschnitt zur Azure-Störung)", "url": "https://www.tagesschau.de/wirtschaft/unternehmen/meta-stoerungen-100.html"}]'
---
## Hintergrund
Als Auslöser nennt Microsoft auf seiner Statusseite den Host-Agenten RDAgent, der die Server hinter Azure Storage verwaltet. Er beendete sich unerwartet oder startete nicht, die Server konnten keine Speicheranfragen mehr bedienen; später fanden sich Hinweise auf Speicherbeschädigung im Agenten. Um 20:20 Uhr Schweizer Zeit pausierte Microsoft das Ausrollen von Updates. Laut The Register (via Golem) waren mindestens zwölf Dienste beeinträchtigt, darunter Virtual Machines, Azure SQL Database, Cosmos DB und Key Vault, an allen Standorten ausser China.

IndiGo befördert fast zwei von drei Inlandpassagieren in Indien und fliegt über 2000 Flüge täglich. An den Flughäfen Delhi und Mumbai kam es zu Gedränge und kurzfristigen Gate-Wechseln.

## Was jetzt?
IndiGo meldet, die Systeme seien wiederhergestellt; Passagiere sollen den Flugstatus prüfen. Microsoft will die Ursache weiter analysieren.

## Faktencheck
Gesichert: Zeitraum und technische Ursache laut Microsoft, Annullierungen laut Luftfahrtministerium. Widersprüchlich: Die BBC nennt im Titel «mehr als 200», im Text über 280 gestrichene Flüge.
