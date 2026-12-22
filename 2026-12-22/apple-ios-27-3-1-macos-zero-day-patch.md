---
id: 2026-12-22-apple-ios-27-3-1-macos-zero-day-patch
title: "Apple schliesst aktiv ausgenutzte Sicherheitslücke mit iOS 27.3.1"
date: 2026-12-22
time: "12:00"
category: tech
icon: 🔐
edition: midday
image: "https://heise.cloudimg.io/v7/_www-heise-de_/imgs/18/5/2/2/3/7/4/5/shutterstock_2592693077-71f45f0501c57779.jpg?func=bound&height=1200&org_if_sml=1&q=85&width=1200"
kurz: "Mit iOS 27.3.1, iPadOS 27.3.1 und weiteren Updates behebt Apple drei Sicherheitslücken – darunter einen MobileBackup-Fehler, der bereits für gezielte Angriffe genutzt wurde."
summary: "Apple hat am späten Montagabend, 21. Dezember 2026, Sicherheitsupdates für iOS 27.3.1, iPadOS 27.3.1, macOS 27.3.1 und ältere Betriebssystemversionen veröffentlicht. Besonders kritisch ist eine Lücke in der Routine MobileBackup (CVE-2026-145459), über die manipulierte SQLite-Datenbanken beliebigen Code ausführen können. Laut Apple liegt ein Bericht vor, dass der Fehler bereits in hochentwickelten Angriffen gegen ausgewählte Zielpersonen auf Versionen vor iOS 27.3 ausgenutzt wurde."
gegenstimme: "Sicherheitsforscher kritisieren die wie gewohnt äusserst knappe Informationspolitik Apples: Technische Details zur Angriffskette und zur möglichen Behebung einer weiteren bekannten Sandbox-Lücke bleiben im Dunkeln. Das erschwert es Unternehmen und IT-Teams, rückwirkend festzustellen, ob Geräte bereits kompromittiert wurden."
sources_json: '[{"name":"Apple Support: Security content of iOS 27.3.1 and iPadOS 27.3.1","url":"https://support.apple.com/en-us/150281"},{"name":"Heise Online: iOS 27.3.1, macOS 27.3.1 & weitere Updates verfügbar","url":"https://www.heise.de/news/Apple-gibt-iOS-27-3-1-und-weitere-Updates-raus-Patch-fuer-ausgenutzte-Luecke-11568892.html"}]'
---
## Hintergrund
Neben dem MobileBackup-Problem stopfen iOS 27.3.1 und iPadOS 27.3.1 zwei weitere Lücken. Eine Schwachstelle in BoringSSL (CVE-2026-114015) hätte Angreifern in privilegierter Netzwerkposition das Abfangen von Datenverkehr ermöglicht. Über ein WebKit-Leck (CVE-2026-145443) konnten Websites zudem trotz aktiviertem Private Relay die echte IP-Adresse von Nutzerinnen und Nutzern ermitteln. Gemeldet wurden die Fehler unter anderem von Forschern von OpenAI, Anthropic und dem Citizen Lab der Universität Toronto.

## Was jetzt?
Betroffen sind laut Apple-Dokumentation Geräte ab dem iPhone 11 sowie diverse iPad- und Mac-Generationen. IT-Sicherheitsexperten raten dringend zur sofortigen Installation der Updates über die Systemeinstellungen, insbesondere für gefährdete Zielpersonen wie Journalistinnen, Politiker oder Führungskräfte.

## Faktencheck
Gesichert: Alle drei CVE-Nummern, betroffene Geräteklassen und der Hinweis auf gezielte Angriffe auf Versionen vor iOS 27.3 stammen direkt aus dem offiziellen Sicherheitsdokument von Apple und werden von Heise bestätigt. Unklar bleibt hingegen, wie verbreitet die Angriffe tatsächlich waren und ob die ebenfalls diskutierte Sandbox-Umgehung bereits mit diesem Patch geschlossen wurde.
