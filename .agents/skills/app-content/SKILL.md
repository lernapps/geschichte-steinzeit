---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

Explainer „Leben in der Steinzeit“ (de, en), Strang `geschichte/urgeschichte`, für Kinder von etwa 11–13 Jahren. Keine Klassenstufe in Texten. Alle Texte in Deutsch (einfache Sprache, „du“) und Englisch (plain English, „you“).

## Curriculum

Lernlandkarte Geschichte (lernapps.net/apps/map/geschichte/), Strang `urgeschichte`; Orientierung Lehrpläne HE, BY, NW (`.vibe/research-geschichte.md` in lernapps/apps). Kein Land fest. Der Auftrag ist Issue lernapps/apps#499.

## Competencies

- Kapitel `jaeger-und-sammler`: Recap `wiederholung` (archaeologie, epochen); `menschwerdung`; `altsteinzeit` (Datei `jaeger-und-sammler/altsteinzeit.yaml`, Übungen darstellung-oder-quelle, fund-deuten, irrtum-gegenbefund, jahrtausende, quellenlupe-schritte); `feuer-und-werkzeuge`.
- Kapitel `bauern-und-doerfer`: Recap `wiederholung` (was-ist-eine-revolution); `jungsteinzeit` (Dorf in vier Bildern, Tabelle mit beiden Spalten); `neolithische-revolution` (Ötzi-Kärtchen, Folgen, Urteil, Gegenwartsbezug). Übungen von `menschwerdung`, `feuer-und-werkzeuge` und Kapitel 2 stehen in den jeweiligen Seitendateien unter `uebung`.

## Content structure

Sektionen mit festen ids: `einstieg` (Leitfrage, Zeitstrahl, Fund mit Quellenkärtchen), dann seitenspezifisch (`lupe`, `leben`, `feuer`, `werkzeuge`, `dorf`, `folgen`, `vergleich`), `uebung`, am Kapitelende `urteil` („Zurück zur Leitfrage“), am Ende `heute` („Und heute?“). Eine Seite hat höchstens 350 Wörter Text. Leitfrage am Kapitelanfang, begründetes Urteil am Kapitelende.

## Terminology

„Fund“, „Quelle“ (Überrest) und „Darstellung“ (später gemacht; Englisch „account“) strikt trennen. „Quellenlupe“ (Source lens) wird einmal als `definition` auf `menschwerdung` erklärt; ein Glossarbegriff nur einmal je App. „Altsteinzeit“, „Jungsteinzeit“, „Jäger und Sammler“, „sesshaft“. Figuren Ira und Tam sind erfunden. Fachwörter auf jeder Seite beim ersten Vorkommen erklären (`definition`, speist das Glossar). Jahre: „300 000 Jahre“, „10 000 v. Chr.“; Englisch „10,000 BC“.

Sprache (nach Wolf Schneider, Verständlichkeit vor Kürze): kurze Sätze, Zusammenhänge ausgeschrieben (weil, deshalb, trotzdem), Lage und Motive der Menschen nennen, ein Gedanke je Absatz, vor jeder Tabelle, Karte und jedem Schaubild die Frage, die sie beantwortet. Dieselbe Sache heißt überall gleich: „Zeitstrahl“, „Menschenform“, „Gehege“; Quellenkärtchen-Zeile Englisch „Remain or tradition?“. Keine offene Aufgabe, weil in keinem Kapitel Parteien gegeneinander handeln.

## Exercise patterns

- Quelle oder Darstellung: `single-choice` (altsteinzeit: darstellung-oder-quelle).
- Fund → Schluss: `matching` mit einem `distractors`-Eintrag.
- Reihenfolge: `ordering` ohne Zahl in den Optionen.
- Größenordnung: `number` mit `mistakes`.
- Aussage prüfen: `true-false` mit Grund.
Ziel je Seite: mindestens vier Übungen, nicht nur Auswahl.

## Figures

Eigene SVG in `src/images/` (Quelle „eigene Zeichnung“, CC0-1.0), ohne Text im Bild. Unter gezeichneten Bildern steht „(Heute gezeichnet, kein Fund.)“ / „(Drawn today, not a find.)“; „Darstellung“ steht nur neben einer Quelle. Quellenkärtchen als `table` mit den Zeilen Was?, Wer?, Wann?, Für wen?, Warum?, Überrest oder Tradition?. Zeitstrahl: Komponente `ZeitstrahlAnzeige` (Kopie G-01, Herkunft im Dateikopf); Props `abschnitt`, `ereignisse`, `texte` je Sprache, `nojs`. Weltkarte der Wege aus Afrika als `figure` mit `image: { de, en }`.

## Components

Eine Komponente wird nur auf der Seite ihrer Einführung erklärt (was man sieht, was man bedienen kann). Spätere Seiten nennen nur die Aufgabe.

| Name | Einführung | Bedienung | Begriffe | Beschriftungen |
|---|---|---|---|---|
| Zeitstrahl (`ZeitstrahlAnzeige`) | `menschwerdung` | nur ansehen | „Zeitstrahl“, „Ausschnitt“, ≈ = stark gekürzt (en „timeline“, „Close-up“) | „Zeitstrahl: von der Urgeschichte bis heute“, „Eingetragen:“; Balkenname = Zeitabschnitt oder Thema der Kompetenz (Feuer: „Altsteinzeit“); nur Ereignisse eintragen, die die Seite nennt |
| Karte der Wege (`labelled-figure`, auch als Material der Übung) | `menschwerdung` | nur ansehen, Sätze zu den Zahlen unter der Karte | „Karte“, gestrichelte Pfeile = Richtungen, Zahlen = Orte | Zahlen 1–5, „(Heute gezeichnet, kein Fund.)“; nie ohne die Zahlen zeigen |
| Quellenkärtchen (`table`) | `menschwerdung` | nur lesen: Frage links, Antwort rechts | „Quellenkärtchen“, „Quellenlupe“, „Überrest“, „Tradition“ (mit Absicht für später weitergegeben) | „Quellenkärtchen: …“, Antwort „Überrest: unabsichtlich übrig geblieben.“ (en „Remain: left unintentionally.“) |
| Vergleichstabelle (`table`) | `altsteinzeit` | nur lesen, am Handy seitlich wischen | „Vergleichstabelle“, „Merkmal“ | „Vergleichstabelle, Teil 1–3: …“, Spalten „Altsteinzeit“, „Jungsteinzeit“ |
| Bilderfolge (`figure`) | `feuer-und-werkzeuge` | von oben nach unten lesen | „Schritt“ | „**Schritt n: …**“, „(Heute gezeichnet, kein Fund.)“ |

Eine Übung zielt nur auf einen Fehler, den dieselbe Seite vorher erklärt hat (Urteil am Kapitelende: das Kapitel).

## Sources

Lernlandkarte Geschichte; Fachwissen zu Altsteinzeit und Jungsteinzeit (Daten gerundet, „etwa“). Ungeprüft gegen Primärliteratur. Begriff „Neolithische Revolution“: V. Gordon Childe, 1936.

## Adding a chapter or round

1. Kompetenz in der Lernlandkarte prüfen (id). 2. Ordner `src/<kapitel>/` mit `chapter.yaml` (pages in Lesereihenfolge) und Seiten-YAML; Muster: `altsteinzeit.yaml`. 3. Kapitel in `src/app.yaml` unter `chapters` eintragen. 4. Zeitstrahl-Block kopieren, Abschnitt und Ereignisse anpassen, nicht neu erklären. 5. Alle Texte in de und en; Flow-Maps `{ de: "…", en: "…" }` mit Anführungszeichen (Kommas!). 6. `npx vp check --fix`, dann `npx --no -- lernapps check`.

## Rules learned from mistakes

- Table cells, `options` and `items` are language maps: write `{ de: "…", en: "…" }` with quotation marks, because a comma breaks an unquoted map.
- `ordering` options never contain a digit; numbers go to the explanation.
- Every page with a figure says in the caption whether it is a source (a find) or a representation (drawn today).
