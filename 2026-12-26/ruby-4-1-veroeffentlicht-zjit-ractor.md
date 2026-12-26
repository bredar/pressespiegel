---
id: 2026-12-26-ruby-4-1-veroeffentlicht-zjit-ractor
title: "Programmiersprache Ruby 4.1 veröffentlicht: schnelleres Parallelrechnen mit Ractors und ZJIT"
date: 2026-12-26
time: "17:00"
category: tech
icon: 💎
edition: evening
image: "https://heise.cloudimg.io/v7/_www-heise-de_/imgs/18/5/2/2/5/2/2/6/ruby-ix-46c548bacf8b166f.jpg?func=bound&height=1200&org_if_sml=1&q=85&width=1200"
kurz: "Mit Ruby 4.1.0 gilt der neue JIT-Compiler ZJIT als produktionsreif; zudem sinkt der Speicherverbrauch und parallele Ractors werden massiv beschleunigt."
summary: "Das Ruby-Projekt hat mit Version 4.1.0 das traditionelle Weihnachtsrelease der Programmiersprache veröffentlicht, wie «Heise» am Samstag, 26. Dezember 2026, meldete. Zu den wichtigsten Neuerungen zählen eine eigene Garbage-Collection pro Ractor für deutlich schnelleres Parallelrechnen, ein als produktionsreif eingestufter JIT-Compiler ZJIT sowie Post-Quanten-Kryptografie in OpenSSL und RubyGems. Zudem gibt es neu offizielle Windows-Binaries samt YJIT-Unterstützung."
gegenstimme: "Auf realitätsnahen Benchmarks liegt ZJIT laut dem Ruby-Team im Durchschnitt weiterhin rund 3 Prozent hinter dem etablierten YJIT zurück, weshalb Anwender vor einem Wechsel selbst testen sollten. Die hohen Geschwindigkeitsgewinne mit 16 Ractors basieren zudem auf einem synthetischen JSON-Parsing-Test."
sources_json: '[{"name":"heise online: Ruby 4.1 beschleunigt parallele Programme und spart Speicher","url":"https://www.heise.de/news/Ruby-4-1-beschleunigt-parallele-Programme-und-spart-Speicher-11571881.html"},{"name":"ruby-lang.org (Primärquelle): Ruby 4.1.0 Released","url":"https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/"}]'
---
## Hintergrund
In der Referenzimplementierung CRuby bremste bislang der Global VM Lock (GVL) klassische Threads auf einen einzigen Prozessorkern aus. Seit Ruby 3.0 ermöglichen isolierte Ractors echtes Parallelrechnen auf mehreren Kernen – allerdings blockierte bislang die zentrale Speicherbereinigung (Garbage-Collection) bei vielen kurzlebigen Objekten.

## Was jetzt?
In einem eigenen Test mit 16 Ractors und 320'000 erzeugten JSON-Dokumenten sank die Laufzeit von gut acht Sekunden unter Ruby 4.0 auf weniger als eine Sekunde unter Ruby 4.1.0. Auf 30 von 49 Benchmarks (ohne Mikrobenchmarks) übertraf ZJIT bereits YJIT. Das Entwicklerteam empfiehlt YJIT-Nutzern, ZJIT auszuprobieren und die jeweils schnellere Variante beizubehalten.

## Faktencheck
Alle technischen Angaben, Benchmark-Werte und neuen Funktionen sind direkt durch die offizielle Release-Mitteilung von ruby-lang.org (25. Dezember 2026) und den ergänzenden Bericht von «Heise» belegt. Bei einem einzelnen Ractor war Ruby 4.0 laut dem eigenen JSON-Test weiterhin geringfügig schneller.
