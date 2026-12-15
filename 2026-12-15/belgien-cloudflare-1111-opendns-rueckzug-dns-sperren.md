---
id: 2026-12-15-belgien-cloudflare-1111-opendns-rueckzug-dns-sperren
title: "Wegen Pirateriesperren: Cloudflare und OpenDNS ziehen sich aus Belgien zurück"
date: 2026-12-15
time: "17:00"
category: tech
icon: 🌐
edition: evening
kurz: "Ein Brüsseler Gericht verpflichtet DNS-Resolver zu Sperren gegen Sport-Piraterie; Cloudflare stellt 1.1.1.1 für Belgien ab 2. Januar ein."
summary: "Cloudflare stellt seinen öffentlichen DNS-Resolver 1.1.1.1 für Nutzer in Belgien ab dem 2. Januar 2027 ein, Ciscos OpenDNS bereits ab Donnerstag, 17. Dezember. Hintergrund ist ein Urteil des französischsprachigen Handelsgerichts in Brüssel, das die Resolver auf Antrag der Sport-Streamingdienste DAZN und The 12th Player zu Sperren von Piraterieseiten verpflichtet; bei Verstössen drohen laut heise bis zu 100 000 Euro pro Tag."
gegenstimme: "Die Streamingdienste argumentieren, Piraterieseiten kosteten sie Abonnenten, und DNS-Sperren seien ein Mittel dagegen; die belgischen Internetanbieter setzen solche Sperren bereits um. Cloudflare hält dagegen, Sperren auf Resolver-Ebene seien gegen Piraterie wirkungslos und schadeten der Sicherheit und Privatsphäre der Nutzer; heise spricht von einer Fragmentierung des Netzes per Gerichtsurteil."
sources_json: '[{"name": "heise online: 1.1.1.1 fällt in Belgien weg", "url": "https://www.heise.de/news/DNS-Sperren-Fragmentierung-des-Netzes-per-Gerichtsurteil-11561470.html"}, {"name": "Cloudflare-Blog: Gerichtlich erzwungene Einstellung des DNS-Resolvers 1.1.1.1 in Belgien", "url": "https://blog.cloudflare.com/de-de/1111-withdrawal-from-belgium/"}]'
---
## Hintergrund
DNS-Resolver übersetzen Domainnamen in IP-Adressen. Anders als Internetanbieter kennen öffentliche Resolver wie 1.1.1.1 ihre Nutzer kaum und sehen wegen verschlüsselter Datenströme auch nicht, welche Inhalte übertragen werden. DAZN und The 12th Player hatten bereits 2025 Sperranordnungen gegen drei Resolver und belgische Internetanbieter erwirkt. Cloudflare kündigte im Blog an, 1.1.1.1 werde ab dem Stichtag Anfragen von belgischen IP-Adressen nicht mehr beantworten. Wer den Dienst fest eingestellt hat, etwa in Routern oder Firmennetzen, kann dann ohne Vorwarnung keine Websites mehr aufrufen.

## Was jetzt?
Nutzer und Organisationen in Belgien sollten ihre DNS-Einstellungen vor dem Stichtag prüfen und auf einen anderen Resolver umstellen. Für die Schweiz hat der Entscheid keine direkte Wirkung.

## Faktencheck
Gesichert: Daten des Rückzugs und Gerichtsbeschluss (Cloudflare-Blog, heise). Die Höhe der möglichen Strafen stammt aus heise; ob weitere Resolver wie Google DNS betroffen sind, geht aus den geöffneten Quellen nicht eindeutig hervor.
