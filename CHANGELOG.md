# Änderungen

## 1.0.6 (18.12.2026)

- Neuer Schalter `leisteErstNachScroll`: beim Laden weder Leiste noch Knopf, die Leiste gleitet erst nach dem ersten Scrollen (ab 200 px) herein und bleibt dann eine knappe Bildschirmhöhe stehen, danach Verhalten wie 1.0.3. Kurze Seiten ohne Scrollweg zeigen sie sofort. Ohne Schalter bleibt alles wie bisher (Fixseite unverändert). schoenegge.io schaltet ihn ein (Gremium-Entscheid 17.12.2026, Messung ab 04.01.2027).

## 1.0.5 (03.12.2026)

- Neuer Schalter `leisteNurOben` in der Client-Konfiguration: die volle Leiste erscheint nur am Seitenanfang, danach bleibt es beim runden Knopf, auch beim Hochscrollen und am Seitenende. Ohne Schalter bleibt alles wie in 1.0.3 (schoenegge.io unverändert). Fixseite schaltet ihn ein (Feedback Hannes, Leiste verdeckte am Desktop „Alle Schritte im Detail“).

## 1.0.4 (02.12.2026)

- Kostenabfrage: ein einzelner Aussetzer beim Abruf des Ausgabenstands wird nach 1,5 s einmal wiederholt, der Alarm kommt erst nach zwei Fehlschlägen in Folge. Ohne bekannten Ausgabenstand bleibt der Assistent in Produktion weiter aus (Karte CuewpVOg).

## 1.0.3 (28.11.2026)

- Beim Runterscrollen schrumpft die Leiste zum runden Knopf unten rechts, statt ganz zu verschwinden. Beim Hochscrollen und am Seitenende kommt die volle Leiste zurück. Gilt für alle Websites (Oliver). Zählung `chat_geoeffnet` mit Quelle `symbol_gescrollt`.

## 1.0.2 (18.11.2026)

- Beim ersten Öffnen stehen bis zu drei Einstiegsfragen der Seite unter der Begrüßung.

## 1.0.1 (18.11.2026)

- Anschlussfragen nur, solange das Gespräch aus Beispielfragen besteht. Schreibt der Besucher selbst, erscheinen keine festen Fragen mehr (passten nach eigenen Fragen nicht zum Gespräch).

## 1.0.0 (18.11.2026)

Erste Fassung als gemeinsames Paket, zusammengeführt aus schoenegge.io und fixseite.de:

- Offene Chat-Leiste mit Beispielfragen je Seite, weicht beim Lesen aus, zwei Anschlussfragen unter jeder Antwort
- Seitenkontext: der Assistent weiß, auf welcher Seite der Besucher ist
- Modell Claude Sonnet 5.5 (je Website überschreibbar)
- Gemeinsame Antwortregeln: erst Inhalt, Fachbegriffe erklären, keine Pauschalzusagen, keine Improvisation ohne Quelle, Musterantworten je Website
- Lead-Übergabe an Trello (Chat und Formulare, z. B. Konfigurator), Zähler chat_geoeffnet/chat_nachricht/chat_lead
- Kostendeckel über das AI Gateway, Rate-Limit, BotID, Chatverlauf geschwärzt an n8n (12 Monate)
