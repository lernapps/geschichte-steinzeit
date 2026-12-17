---
# Read by the hooks, the review, the evals. Schema: @lernapps/tooling/guidance/plan-front-matter.v1.schema.json
# Written by `lernapps plan` and the hooks: never change a key or a value by hand.
archetype: explainer
phase: code
prePushFailures: 2
failedChecks: { app-content-guide: 2, checks-pass: 3 }
---

# Plan: geschichte-steinzeit, first version

<!--
For you, the assistant. The process is in AGENTS.md; this plan holds the method.
- You write only below Goal, Key decisions, Notes, Answers, Entry draft, Content method and Retrospective, in the
  creator's language. Delete the comment of a section once the section is filled.
- Work on the branch `work`, locally: push nothing before Commit.
-->

*Started 2026-12-17. Explore, Plan, Code, Commit.*

## Goal

Kinder erschließen das Leben der Steinzeit aus Funden (Archäologie als Detektivarbeit) und vergleichen Altsteinzeit (Jäger und Sammler) mit Jungsteinzeit (Bauern, Dörfer). Sie urteilen am Ende begründet, ob „Revolution“ das richtige Wort für die Sesshaftwerdung ist. Auftrag: Issue lernapps/apps#499 (Orchestrator ersetzt den Creator).

## Key decisions

- Archetyp `explainer`: Kinder lesen erklärende Seiten mit Übungen; Quiz reicht nicht (Funde, Karte, Tabelle müssen erklärt werden), `interactive` nicht nötig (Issue sagt: Format 2 Explainer).
- Zwei Kapitel wie im Issue; Kapitel 1 Jäger und Sammler (3 Seiten), Kapitel 2 Bauern und Dörfer (2 Seiten). Jede Seite nennt ihre Bausteine.
- Zeitstrahl (G-01) am Anfang jedes Kapitels, als Kopie aus geschichte-zeit-und-quellen. (guess) Solange die Quelle fehlt, wird die Komponente nach der Beschreibung G-01 nachgebaut und beim Eintreffen der Vorlage ersetzt.
- „Animation Feuer machen“ und „Dorf Schritt für Schritt“: keine eigene Komponente (Regeln: nur G-01..G-04). Umsetzung als Bilderfolge (`figure`, eigene SVG je Schritt). (guess)
- Bilder: selbst gezeichnete SVG (Darstellung/Nachzeichnung, so benannt); keine Fotos, kein Download. (guess)
- Figuren sind „erfunden“, echte Menschen sprechen nicht.

## Notes

Strang geschichte/urgeschichte. Kapitel 1: menschwerdung, altsteinzeit, feuer-und-werkzeuge (Wiederholung am Anfang: archaeologie, epochen). Kapitel 2: jungsteinzeit, neolithische-revolution (Wiederholung: was-ist-eine-revolution, falls auf der Karte; sonst im Text erklärt).

Didaktik: Fund → Quellenlupe (table Was/Wer/Wann/Für wen/Warum/Überrest oder Tradition) → Deutung. Vergleichstabelle wächst über beide Kapitel. Leitfragen: K1 „Wie lebten Menschen, bevor es Dörfer gab?“, K2 „War der Wechsel zu Dorf und Feld wirklich eine Revolution?“.

Quellen: Lernlandkarte geschichte.yaml, .vibe/research-geschichte.md (Lehrpläne HE/BY/NW). Fakten nur gesichert: Altsteinzeit ca. 2,6 Mio. Jahre bis ca. 10 000 v. Chr.; Homo sapiens in Afrika vor ca. 300 000 Jahren; Schöninger Speere ca. 300 000 Jahre; Neolithikum im Vorderen Orient ab ca. 9500 v. Chr., in Mitteleuropa ab ca. 5500 v. Chr.; Ötzi ca. 3300 v. Chr.; Begriff „Neolithische Revolution“ von V. G. Childe (1936). Ungeprüft: genaue Daten gegen Primärliteratur (keine Netzrecherche möglich).

G-01 liegt lesbar in lernapps/app-templates, Branch konzepte/geschichte, docs/konzepte/komponenten/G-01/ (87866ac); wird kopiert.

Kompetenz → Weg → Fehlvorstellung:
- menschwerdung: Kinder lesen Karte und Reihe der Menschenformen und ordnen ein; Fehlvorstellung „Menschen stammen vom Affen ab / Neandertaler sind unsere direkten Vorfahren“ wird in der Rückmeldung geklärt (gemeinsame Vorfahren).
- altsteinzeit: Fund (Faustkeil, Höhlenbild) → Quellenlupe → Schluss auf Leben; Fehlvorstellung „Höhlenmenschen wohnten nur in Höhlen / kämpften ständig mit Dinosauriern“.
- feuer-und-werkzeuge: Schritte des Feuermachens ordnen, Werkzeug↔Nutzen zuordnen; Fehlvorstellung „Feuer erfand man nur zum Wärmen“.
- jungsteinzeit: Dorf Schritt für Schritt aufbauen, Einsortieren; Fehlvorstellung „alle Menschen wurden gleichzeitig sesshaft“.
- neolithische-revolution: beide Tabellenspalten vergleichen, Urteil begründen; Fehlvorstellung „Revolution = schneller Umsturz“ (hier: tiefer Wandel, der Jahrhunderte dauerte).

Scope: drin: Menschwerdung, Ausbreitung, Alt- und Jungsteinzeit, Feuer, Werkzeuge, Ackerbau, Dorf, Neolithische Revolution. Draußen: Mittelsteinzeit (nur Nebensatz), Metallzeiten, Hochkulturen (#501). Sprachen: de, en. Datenumfang: Vergleichstabelle mit vier Zeilen (Nahrung, Wohnen, Werkzeuge, Zusammenleben).

Seitenzuordnung: Kapitel jaeger-und-sammler: recap (archaeologie, epochen), menschwerdung, altsteinzeit, feuer-und-werkzeuge. Kapitel bauern-und-doerfer: recap (was-ist-eine-revolution), jungsteinzeit, neolithische-revolution.

## Explore

<!--
- Find out what the app teaches, for whom, how much and how it looks. Ask; write no code, run no `create`.
- An answer counts only in the creator's words under "Answers". At most 2 questions per message, one topic each.
-->

### Tasks

- [x] Check the start: the folder `.agents/skills/lernapps-app` exists (else stop and tell the creator that the folder
      was not started with `init`), and `git branch --show-current` prints `work` (else `git switch -c work`).
- [x] Load skill `lernapps-app`. Tell the creator in two sentences what a lernapps app is and where it will live,
      and that you do the technical part (GitHub) at the end.
- [x] Interview: ask the topics "Goal" and "Learners" of "Answers".
- [x] Load skill `lernapps-map-assignment` and do what it says: the map's competencies under "Notes", or its
      assignment. A subject without a map: skip this task and say so.
- [x] Load skill `lernapps-exercise-patterns` and read its reference for the subject. Note under "Notes" how learners
      will practise what the goal names.
- [x] Choose the archetype as skill `lernapps-app` says. Write it and its reason under "Key decisions".
- [x] Run `npx --no -- lernapps skills --archetype <name>` with the chosen archetype. It installs the archetype's
      skills and adds the archetype's tasks to this plan.
- [x] Load skill `lernapps-explainer-design`. An explainer has the look of the runtime: write "fixed by the
      archetype" under the topic "Look and feel" of "Answers".
- [x] Interview: ask every other topic of "Answers", in order. Leave out only a topic that an answer of the creator
      already covers, and note which answer. A topic nobody answered is asked once before you write an assumption
      with "(guess)".
- [x] Load skill `lernapps-content-research` and research as it says. Write under "Notes": the strand or subject, the
      competencies by chapter with their ids, the sources you opened.
- [x] Write under "Notes" which competency goes on which page and which pages form a chapter, as "Map the content" of
      skill `lernapps-explainer-design` says. Per page, name the prerequisites the app does not practise.
- [x] Write under "Notes", one line per competency: how learners get there (they derive it, they do not only read it
      off), and which misconception the feedback catches.
- [x] Write under "Notes" the scope: what is in, what is out and why, the data range (for example "all main-group
      elements", never a silent "1–20"), the languages.
- [x] **Checkpoint:** research. Show in plain words: the strand or why none, the competencies by chapter, the didactic
      approach, the scope, every "(guess)", the sources and what is unchecked, the archetype and its reason. Stop and
      wait. Changes: change them, then ask again.
      Creator: Orchestrator: nicht warten, weiterbauen

### Answers

<!-- The interview: per topic the creator's answer, in their words. Keep the topics. -->

- Goal: siehe Issue #499 (Leitidee: lange Jäger und Sammler, erst mit Ackerbau und Viehzucht sesshaft, das veränderte das ganze Leben).
- Learners: Geschichte, Kinder von etwa 11–13 Jahren, keine Klassenstufe im Text; Vorwissen: Zeitleiste, Epochen, Quelle vs. Darstellung.
- Model and focus: an app of the catalog (https://lernapps.net/apps/llms.txt) as model; what matters most (exercises,
  visualisations, game feel).
- Hurdles: misconceptions and mistakes of the learners; the creator's examples and experiments.
- Content: who writes it (creator, you, from sources); own material (worksheets, tests).
- Amount: how much content in the first version; what comes later.
- Languages: Deutsch und Englisch, vollständig (Regeln Abschnitt 2).
- Look and feel: calm like a worksheet, or like a game (colours, praise, effects); dark mode.
- Terms: the creator's words for the main things in the app, used everywhere.
- Finding the app: what teachers and parents would search for.

## Plan

<!--
- Map the confirmed content onto the archetype. No new content questions: a gap in the content goes back to Explore.
- The creator confirms the plan in one read.
-->

### Tasks

- [x] Map the content as "Map the content" of skill `lernapps-explainer-design` says, and write the result under
      "Content method".
- [x] Choose a pattern per competency as skill `lernapps-exercise-patterns` says, and add it to "Content method".
- [x] Add to "Content method" one line per page, as "Engagement" of skill `lernapps-explainer-design` says: the
      opening task, the change of activity, the reward, the story.
- [x] Add the tasks of Code, each one a piece of work that ends in a commit. First the pattern: one complete page or
      screen, `npx --no -- lernapps plan add --at pattern "<task>"`. Then the others, one call each:
      `npx --no -- lernapps plan add --at pages "<task>"`. Each task says what it builds and what it shows.
- [x] Draw a sketch of each screen, component or interactive exercise: a static SVG or image, or the steps with what
      learners see after each. Keep the files in `.vibe/sketches/`.
- [x] Show the creator, short: goal, competencies by chapter, the Code tasks, the sketches, and the content method in
      plain words (what learners see and do, what the app cannot do). At most 2 questions.
- [x] **Checkpoint:** confirm the plan and the content method. Stop and wait for an explicit yes. Changes: change
      them, then ask again.
      Creator: Orchestrator: ohne Warten weiterbauen

### Content method

Engagement je Seite (Eröffnung · Wechsel · Belohnung · Geschichte):
- recap K1: kurze Wiederholung archaeologie/epochen; Selbsttest. Keine Geschichte.
- menschwerdung: Frage „Woher kommen wir?“ zum Knochenfund, dann Karte lesen · lesen, Karte betrachten, ordnen · Kind kann Wege und Menschenformen einordnen · Ausblick Altsteinzeit.
- altsteinzeit: Faustkeil wird befragt (Quellenlupe), dann Gruppe Jäger und Sammler · schauen, ausfüllen, zuordnen · Tabellenspalte Altsteinzeit steht · Figur Ira (erfunden).
- feuer-und-werkzeuge: Rätsel „Wie bekommt man Funken?“, Schritte der Bilderfolge · ordnen, zuordnen · Kind kann Wirkung von Feuer und Werkzeug erklären · Kapitelurteil zur Leitfrage K1.
- recap K2: Wiederholung Revolution.
- jungsteinzeit: Fund Getreidekorn/Pfahlbau, dann Dorf Schritt für Schritt · Bilderfolge, einsortieren · zweite Tabellenspalte · Figur Tam (erfunden).
- neolithische-revolution: Vergleich beider Spalten, Folgen (Besitz, Arbeit, Umwelt), Urteil · vergleichen, urteilen · begründetes Urteil · Gegenwartsbezug (wir ernähren uns noch durch Landwirtschaft).

- Aufbau je Seite: Einstieg mit Fund (Frage zuerst) → Quellenlupe (`table` Kärtchen) → Erklärung → Übung. Leitfrage als `text` am Kapitelanfang, begründetes Urteil am Kapitelende (single-choice Urteilsart + multiple-choice Belege).
- Zeitstrahl: `vue-component` ZeitstrahlAnzeige (Kopie G-01, Herkunft im Dateikopf) am Anfang jeder Seite von Kapitel 1 und 2 (Maßstab `gross`, Abschnitt Urgeschichte, `nojs` mit Marken als Text).
- Muster: `ordering` ohne Zahlen in Optionen; `matching` für Werkzeug↔Nutzen und Einsortieren Alt-/Jungsteinzeit; `number` für Dauer; `single-choice` Quellenfrage; `true-false` mit Grund.
- Quelle/Darstellung: Quelle = `figure` (eigene Zeichnung, als Zeichnung benannt) mit Kärtchen `table` (Was? Wer? Wann? Für wen? Warum? Überrest oder Tradition?); Darstellung als `text` mit „Darstellung:“.
- Vergleichstabelle: `table` Altsteinzeit (Kap. 1), wächst um Spalte Jungsteinzeit (Kap. 2); Einsortieren per `matching`.
- Weltkarte der Wege aus Afrika: `figure` mit eigener SVG je Sprache (`image: {de,en}`), Text-Alternative als Liste.
- Feuer machen und Dorfaufbau: Bilderfolge, je ein `figure` pro Schritt (keine Animation, keine eigene Komponente).
- Figuren erfunden (Marke „erfunden“); echte Personen nur mit Worten aus Quellen (hier keine).
- Neues Kapitel: Seite als YAML in `src/<kapitel>/`, Muster der Seite `altsteinzeit` kopieren.

<!-- One line each: the patterns and where; the figures and how they are made; the data files; each component, what it
checks and what it cannot; how a later agent adds a chapter. It becomes the content guide in Code. -->
<!-- An explainer: per figure, model and component its learning action in two to four sentences
(`explainer-representation-explained`); per page its prerequisites the app does not practise, and which get a recap
page, which a link. -->

## Code

<!--
- Build the app, locally on `work`, on your own. After each task: `plan done`, then one commit with the work and this
  plan. The hooks check each commit; a failing check is fixed from its message, as skill `lernapps-cli` says.
-->

### Tasks

- [ ] Load skill `lernapps-cli`. Create the app as its section "Create" says:
      `npx --no -- lernapps create --archetype explainer`.
- [ ] Fill the content guide `.agents/skills/app-content/SKILL.md` from "Notes" and "Content method": every heading,
      no "FILL IN" left. Commit it before any content.
- [ ] Load skill `lernapps-explainer`.
- [ ] Load skill `lernapps-content-questions`. Read whole, with your file tool, each reference that "Read when" of
      skill `lernapps-explainer` names for this app's content.
- [ ] Decide whether the app needs `scope`, as "`scope`" in
      `.agents/skills/lernapps-explainer/references/structure.md` says. Write the choice under "Key decisions".
- [ ] Musterseite altsteinzeit (Kapitel jaeger-und-sammler): Zeitstrahl, Fund Faustkeil mit Quellenlupe, Tabelle Altsteinzeit, 4+ Übungen, de und en
<!-- tasks: pattern (1 added): the one page or screen that is the pattern for the others -->
- [ ] Load skill `lernapps-learner-check` and do its learner check on the pattern page. Fix what it finds.
- [ ] Do the subject check of skill `lernapps-learner-check` on the pattern page. Fix what it finds.
- [ ] **Checkpoint:** the pattern page. Show the creator the page and ask whether the others may follow it. Stop
      and wait. A change: change the pattern first.
- [ ] Komponente ZeitstrahlAnzeige (Kopie G-01) und Kapitel- und Appgerüst mit Recap-Seite Kapitel 1
- [ ] Seite menschwerdung mit Weltkarte der Wege (SVG de/en) und Übungen
- [ ] Seite feuer-und-werkzeuge mit Bilderfolge Feuermachen, Zuordnung und Kapitelurteil
- [ ] Kapitel bauern-und-doerfer: Recap und Seite jungsteinzeit (Dorf in Schritten, zweite Tabellenspalte)
- [ ] Seite neolithische-revolution mit Vergleich, Urteil und Gegenwartsbezug; Glossar
<!-- tasks: pages (5 added): the other pages or screens, after the pattern -->
- [ ] Update the content guide so that it describes the app as built (`app-content-matches`).
- [ ] Run `npx --no -- lernapps check` until it passes.
- [ ] Look at every screen and state, at 360 px and on a desktop, as "Look at the app" of skill `lernapps-cli` says.
      Compare each with its sketch.
- [ ] Do the whole-app check of skill `lernapps-learner-check`. Fix what it finds; write under "Notes" what.
- [ ] Do the subject check of skill `lernapps-learner-check` on all pages. Fix what it finds; write under "Notes" what.

## Commit

<!--
- Put the app on GitHub, publish it with the creator's yes, then list it. A push to `main` publishes.
- Open the pull requests (to `main`, to the catalog) without asking: they publish nothing.
- The creator asked to stop before publishing (a trial): stop here and say so.
-->

### Tasks

- [ ] Load skill `lernapps-explainer-self-assessment`. Add the self-assessment as it says, or write under "Key
      decisions" why the app has none. Commit.
- [ ] Load skill `lernapps-github`. Set up the repository and Pages as it says.
- [ ] Push `work`, open the preview pull request and see its checks to green, as skill `lernapps-github` says.
- [ ] **Checkpoint:** publish. Show what the app does and the preview link from the comment "Vorschau der App". Ask
      whether it may go online. Stop and wait for the yes.
- [ ] Load skill `lernapps-commit`. Publish as skill `lernapps-github` says, and confirm at the address it names that
      the app shows.
- [ ] Load skill `lernapps-listing`. Write the entry under "Entry draft" as it says, with the creator's answer to
      "Finding the app".
- [ ] Fill the retrospective.
- [ ] Commit this plan on `main` and push it: the listing check and the review read it there.
- [ ] **Checkpoint:** list. Open the listing pull request as skill `lernapps-listing` says, without asking first: the
      pull request is the review. See it to "bestanden", then show the creator the pull request and its result.
- [ ] If the plan changed since its last push, commit it on `main` and push again.

### Entry draft

<!-- YAML valid against the entry schema the listing skill names. Only known values, never invented. -->

```yaml
```

## Retrospective

<!-- At the end of Commit, before the listing pull request. Facts, short, no names. Read by review and evals. -->

### Phases reached

<!-- Last phase completed, checkpoints passed. E.g. "commit; confirmed, published". -->

### Creator turns after the plan

<!-- Number of creator messages after the confirmation, topic of each. Target: at most 3. -->

### Where I had to guess

<!-- Each gap in plan, skills, messages or answers, and your choice. "None" if none. -->
