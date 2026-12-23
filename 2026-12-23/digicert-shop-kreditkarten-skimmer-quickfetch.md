---
id: 2026-12-23-digicert-shop-kreditkarten-skimmer-quickfetch
title: "Cyberangriff auf DigiCert-Shop: Kreditkarten-Skimmer über Drittdienst eingeschleust"
date: 2026-12-23
time: "12:00"
category: tech
icon: 🔒
edition: midday
image: "https://sansec.io/assets/og/quickfetch-supply-chain-attacks.jpg"
kurz: "Sicherheitsforscher von Sansec fanden einen Zahlungskarten-Skimmer im offiziellen DigiCert-Onlineshop. Die Gruppe QuickFetch nutzte dazu eine manipulierte Datei beim Übersetzungsdienst OneLink."
summary: "Das Sicherheitsforschungsteam von Sansec hat am Dienstag, 22. Dezember 2026, im offiziellen Onlineshop des Zertifikatsanbieters DigiCert einen aktiven Kreditkarten-Skimmer entdeckt. Dahinter steckt laut Analyse die Cyberkriminalitätsgruppe QuickFetch, die ihren Schadcode über eine kompromittierte Einstellungsdatei des Übersetzungsdienstes OneLink (TransPerfect) einschleuste."
gegenstimme: "Die Attacke betrifft nach derzeitigem Kenntnisstand den Bezahlvorgang des Webshops und nicht die kryptografischen Kernzertifikate von DigiCert selbst. Unklar bleibt bislang, wie viele Kundendaten tatsächlich abgegriffen wurden und auf welchem Weg sich die Angreifer Zugriff auf die OneLink-Konfiguration verschafft haben."
sources_json: '[{"name":"Sansec (Primärbericht): QuickFetch supply chain attacks hit DigiCert and Barnes & Noble","url":"https://sansec.io/research/quickfetch-supply-chain-attacks"},{"name":"Golem.de: Skimmer eingeschleust – Datenklau über offiziellen DigiCert-Shop","url":"https://www.golem.de/news/skimmer-eingeschleust-datenklau-ueber-offiziellen-digicert-shop-2612-216685.html"},{"name":"Cybernews: Credit card skimmer hits DigiCert website in supply chain attack","url":"https://cybernews.com/security/digicert-credit-card-skimmer-supply-chain-attack/"}]'
---
## Hintergrund
OneLink verwaltet für Kundenunternehmen Einstellungsdateien mit benutzerdefiniertem JavaScript, das direkt auf den jeweiligen Websites ausgeführt wird – ein klassisches Supply-Chain-Einfallstor, weil derselbe Dienst bei zahlreichen Grossunternehmen im Einsatz ist. Erst einen Tag zuvor, am 21. Dezember, hatte dieselbe Gruppe laut Sansec ein Skript auf der Website des US-Buchhändlers Barnes & Noble manipuliert. QuickFetch ist mindestens seit Juni 2026 aktiv und traf zuvor unter anderem Fandango, Gap, Lowe’s und Spectrum.

## Was jetzt?
Die Zuordnung zu QuickFetch gelang Sansec über einen immer wieder verwendeten RSA-Verschlüsselungsschlüssel sowie gemeinsame Server- und Domainregistrierungen. Wer zuletzt im DigiCert-Onlineshop mit Kreditkarte bezahlt hat, sollte Abrechnungen prüfen und gegebenenfalls die Karte sperren lassen.

## Faktencheck
Gesichert durch den technischen Forensikbericht von Sansec sowie die unabhängige Berichterstattung von Golem und Cybernews: Nachweis des Skimmers im DigiCert-Warenkorb am 22. Dezember und Einfallstor über OneLink. Eine bezifferte Schadenssumme oder ein forensisches Abschlussstatement von DigiCert bzw. TransPerfect liegt bisher nicht vor.
