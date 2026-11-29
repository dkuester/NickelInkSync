# Gerätetest: Tolino Shine Color 5.18 (C7, der Tolino-Termin des großen Tests)

Gerät: **Tolino Shine Color**, Firmware **5.18.279364** (Qt 6). Ein Termin für alles, was am Tolino seit 0.1.0 dazugekommen ist: das Plugin schreibt die Stelle jetzt **über Nickel** (wie am Kobo seit C4), dazu der Konfliktdialog (C5) mit „Später“ und dem Pull mit gecachten Kapitelseiten, und die Oberfläche (C6: Menü, „Jetzt synchronisieren“, Zuordnen, Buchmenü). Trage in der Spalte „Ergebnis“ ein, was du siehst, und schick mir die Tabelle, dazu bei jedem Abweichen die Zeilen aus `NickelInkSync.log` (**nie** `config.ini`).

Der **Shine B/W bleibt unberührt** (Entscheidung vom 2026-11-29: Referenzgerät in Werkszustand): kein Plugin, kein Paket, keine Kopie. Der Test läuft nur am Shine Color.

Was die Nickel-VM (Firmware 5.18.279364, ohne Gerät) schon gezeigt hat: Pull über Nickel, Öffnen an der Stelle, der Konfliktdialog mit drei Knöpfen („Server übernehmen“ geprüft), das Hauptfenster aus C6. **Nicht** gesehen: die Seiten-Cache-Regel, „Gerät behalten“, „Später“, NickelMenu, das Buchmenü, und vor allem, was die Tolino-Tabelle `tolino_bookmark` und der echte Tolino damit anfangen (Schritte 25 bis 27).

## Voraussetzungen

1. **Rechner, Ordner und Branch** (Terminal). Solange PR #102 (C6) nicht gemergt ist, baut der Branch darauf auf:

   ```bash
   cd ~/GitHub/inksync
   git fetch && git switch claude/c7-tolino-745a8f && git pull
   ```

   Der Ordner muss sauber sein (`git status`). Sind #102 und der PR zu C7 gemergt: `git switch main && git pull` und das Paket neu bauen.

2. **Paket frisch bauen** (Docker muss laufen; ein altes Paket in `dist/` hat schon Testrunden verdorben):

   ```bash
   just plugin && just package
   ```

3. **Sicherung der Datenbank** (zusätzlich zur täglichen des Plugins): Tolino per USB anschließen (hier `/Volumes/eReader`; stimmt der Pfad nicht, siehe `ls /Volumes`), dann

   ```bash
   cp /Volumes/eReader/.kobo/KoboReader.sqlite ~/KoboReader-shinecolor-vor-c7.sqlite
   just device-check /Volumes/eReader
   ```

   `device-check` ändert nichts. ✗ bei „Plugin“ oder „Program“ ist mit altem Paket in Ordnung.

4. **Kopieren** (`config.ini`, `library.json`, `state.json` bleiben liegen):

   ```bash
   cp -R dist/NickelInkSync/.adds/NickelInkSync /Volumes/eReader/.adds/
   cp dist/NickelInkSync/Kobo.tgz /Volumes/eReader/.kobo/
   mkdir -p /Volumes/eReader/.adds/nm && cp dist/NickelInkSync/.adds/nm/nickelinksync /Volumes/eReader/.adds/nm/
   ```

   Die letzte Zeile gilt für **NickelMenu** (der Qt-6-Fork von nicoverbruggen, den du für den Syslog am Shine Color schon hattest). Ohne NickelMenu fallen die Schritte 19 bis 22 weg; das Buchmenü (Schritt 23) geht ohne.

5. **Konfiguration** `/Volumes/eReader/.adds/NickelInkSync/config.ini` (das Passwort **nicht** herzeigen): Konto gesetzt, `confirm = backwards` (oder weglassen, **nicht** `never`), `notify = all` (oder weglassen). Es darf **keine** Datei `.adds/NickelInkSync/tolino-cli-writes` und **keine** `.adds/NickelInkSync/ignore-kobalt` geben (`ls -a /Volumes/eReader/.adds/NickelInkSync`).

6. **Bücher** auf dem Tolino: Book R als **EPUB** (aus `/Users/daniel/KOreader/`, Original), zwei weitere Bücher als Original (Book Q und ein weiteres, wie im Test vom 2026-11-08: Mayfair Witches) und **ein umgewandeltes** Buch, das sich vom Original der Bibliothek unterscheidet (z. B. Good Boy; es wird in Schritt 21 zugeordnet). Gerät vorbereiten, mit der Bibliothek, in der alle Originale liegen:

   ```bash
   cargo run -q -- device prepare --device /Volumes/eReader --library /Users/daniel/KOreader
   just device-check /Volumes/eReader
   ```

   Erwartet: alles ✓, außer ggf. „!“ bei „Pending“. Bei einem ✗ **nicht testen**, sondern beheben.

7. **Auswerfen.** Das Gerät installiert das Plugin und startet neu. Warten, bis die Bibliothek da ist; WLAN an. Im Log (nach Schritt 1 per USB oder gleich in Schritt 2 danach) muss die Zeile stehen: `active on a Tolino (Qt 6.5.2), Nickel writes the position`. Steht dort `the CLI writes`, liegt die Datei `tolino-cli-writes` noch da.

**Während des Tests:** KOReader und der E-Reader dürfen nicht gleichzeitig dasselbe Buch senden. Genau die Reihenfolge einhalten.

## A. Pull, Push und vorgemerkte Bücher (C4, jetzt über Nickel)

| Nr. | Schritt | Erwartetes Ergebnis | Ergebnis (du füllst aus) |
|---|---|---|---|
| 1 | **KOReader**, WLAN an: Book R bis zu einer Stelle **S1** lesen, mindestens 20 Seiten hinter dem Stand auf dem E-Reader; senden. KOReader danach nicht mehr anfassen. | Server hat S1 (notiere sie, z. B. R2-41). | |
| 2 | **E-Reader**, WLAN an: Book R öffnen. | Toast „Fortschritt übernommen“; das Buch öffnet an S1 (höchstens ein, zwei Absätze davor), ohne Neustart. Im Log (siehe „Nach dem Test“) `write: … through Nickel` und `after opening (N ms) … on the page with the pulled point`; trage N ein. | |
| 3 | Book R schließen. | Toast „Fortschritt ist aktuell“, nichts wird gesendet. | |
| 4 | WLAN **aus**. Book R öffnen („Laden fehlgeschlagen“: richtig), mindestens 20 Seiten weiterlesen (**S2**), schließen, bis 15 s warten. | Toast „Fortschritt vorgemerkt“. | |
| 5 | WLAN **an**, verbunden. Ein anderes Buch (Book Q) öffnen. | Etwa 5 s später Toast „Vorgemerktes gesendet“ mit „1 Buch“. | |
| 6 | **KOReader:** Book R öffnen. | KOReader bietet S2 an (auf den Absatz genau). Übernehmen, nichts weiterlesen. | |

## B. Konflikt, Dialog (C5)

Die Reihenfolge löst den Konflikt aus: Das Gerät muss **zuerst** und der Server **danach** weiterbewegt werden, und der Server-Stand muss **hinter** dem des Geräts liegen.

| Nr. | Schritt | Erwartetes Ergebnis | Ergebnis |
|---|---|---|---|
| 7 | **E-Reader**, WLAN **aus**: Book R öffnen, mindestens 25 Seiten weiterlesen (**S4**), schließen, 15 s warten. | „Fortschritt vorgemerkt“. | |
| 8 | **KOReader:** Book R öffnen (Server-Stand ablehnen), auf eine Stelle **S3** blättern, ca. 10 Seiten **vor** S4, senden. Nicht mehr anfassen. | Server hat S3, neuer als das Lesen am E-Reader, aber vor S4. | |
| 9 | WLAN **an**, Book R öffnen. | **Dialog „Lesestand: Konflikt“** mit „Dieses Gerät: … %, Abschnitt …, Zeit“ und „Server: … %, Abschnitt …, KOReader, Zeit“, drei Knöpfen und ×. Das Buch ist noch nicht offen. Ist der Dialog unlesbar oder abgeschnitten (der Tolino schneidet Toasts ab; Dialoge?), beschreibe es. | |
| 10 | **„Später“** (oder ×). | Das Buch öffnet unverändert an S4. Toast „Konflikt, nicht geladen“ o. ä. Log: `answered … later`, in `state.json` steht `deferred_at` beim Buch. | |
| 11 | Book R schließen. | Es wird **nicht** gesendet („Nicht gesendet“ oder keine Meldung). | |
| 12 | Book R wieder öffnen; im Dialog diesmal **„Gerät behalten“**. | Der Dialog kommt **erneut** („Später“ fragt wieder). Das Buch öffnet an S4, im Hintergrund wird gesendet (Schritt 13 prüft es). | |
| 13 | **KOReader:** Book R öffnen. | KOReader bietet S4 an. | |
| 14 | Konflikt noch einmal herstellen (Schritte 7 und 8 mit anderen Stellen, **WLAN erst danach an**), Book R öffnen, **„Server übernehmen“**. | Das Buch öffnet an der Server-Stelle (S3), Toast „Fortschritt übernommen“; kein Neustart. | |

## C. Pull mit gecachten Kapitelseiten (8478f21)

Nickel öffnet aus seinem Seiten-Cache; eine gecachte Seite, die die Stelle nur umschließt, führte zum Kapitelanfang.

| Nr. | Schritt | Erwartetes Ergebnis | Ergebnis |
|---|---|---|---|
| 15 | **E-Reader:** Book R, ein Kapitel **vom Anfang an** lesen (die ersten Seiten des Kapitels werden gecacht), schließen. **KOReader:** dasselbe Buch **weiter hinten im selben Kapitel** (eine Stelle, die in keiner gecachten Seite liegt; ca. 10 Seiten hinter dem Gelesenen), senden. | – | |
| 16 | **E-Reader**, WLAN an: Book R öffnen. | Öffnet **an der Stelle**, nicht am Kapitelanfang. Log: `write: … through Nickel, N cached page(s) dropped` mit N > 0. | |
| 17 | Dasselbe mit einer Stelle, die **innerhalb** einer gecachten Seite liegt (Server nur wenige Absätze weiter). | Öffnet an der Stelle; `0 cached page(s) dropped` (richtig). | |
| 18 | Das Buch gleich noch einmal öffnen (in derselben Sitzung, ohne Neustart), dann nach einem Neustart des E-Readers (aus- und einschalten). | Beide Male an der Stelle, nicht am Kapitelanfang. | |

## D. Oberfläche (C6)

Nur mit NickelMenu (Schritte 19 bis 22); das Buchmenü (Schritt 23) geht ohne.

| Nr. | Schritt | Erwartetes Ergebnis | Ergebnis |
|---|---|---|---|
| 19 | NickelMenu öffnen, **NickelInkSync** wählen. | Nach ein, zwei Sekunden der Dialog „NickelInkSync“: „Vorgemerkt: nichts“, „Ohne Zuordnung: n“ mit dem umgewandelten Buch, Knöpfe „Schließen“, „Jetzt synchronisieren“ (und „Zuordnen …“, wenn Bücher unzugeordnet sind). „Schließen“ schließt. | |
| 20 | WLAN **aus**: Book R öffnen, 20 Seiten lesen, schließen („Fortschritt vorgemerkt“). WLAN **an**, NickelMenu **NickelInkSync jetzt synchronisieren**. | Toast „Vorgemerktes gesendet / 1 Buch“. KOReader zeigt die Stelle. Danach noch einmal: „Nichts vorgemerkt / Alles ist abgeglichen“. | |
| 21 | NickelMenu **NickelInkSync**, „Zuordnen …“. | Dialog „Buch zuordnen“ für das umgewandelte Buch mit Vorschlag aus der Bibliothek (Titel, Autor, Prozent). „Zuordnen“ → Toast „Zugeordnet / Am Rechner ‚Gerät vorbereiten‘“. | |
| 22 | Das Buch öffnen, schließen. Dann am Rechner `cargo run -q -- device prepare --device /Volumes/eReader`, auswerfen, Buch öffnen, ein paar Seiten lesen, schließen. | Erst „Zuordnung nicht vorbereitet“ (erwartet), nach dem Vorbereiten „Fortschritt gesendet“; KOReader zeigt die Stelle im Original-EPUB. | |
| 23 | Bibliothek → bei einem Buch **⋯**. | Letzter Eintrag **NickelInkSync**: bei unzugeordnetem Buch „Buch zuordnen“, bei zugeordnetem ein Toast. | |
| 24 | **Kobalt-Schutz** (nur wenn Kobalt bei dir installiert ist, ohne `ignore-kobalt`): neu starten, NickelMenu **NickelInkSync**. | Nur der Toast „NickelInkSync ist aus“, kein Dialog, im Buchmenü kein Eintrag. Danach Kobalt wieder entfernen. | |

## E. Was Nickel mit `tolino_bookmark` macht

Hier steckt die offene Frage: Auf dem Tolino schreibt Nickels `updateBookmark` auch die Tabelle `tolino_bookmark`; das Plugin gibt als Seite 0 mit, und in der VM wurden daraufhin `current` und `progress` auf 0 gesetzt (Nickel setzt sie beim Blättern neu).

| Nr. | Schritt | Erwartetes Ergebnis | Ergebnis |
|---|---|---|---|
| 25 | Nach Schritt 2 oder 16: in der Bibliothek und auf der Startseite die Anzeige für Book R ansehen (Prozent „Gelesen“, „Zuletzt gelesen“); eine Seite weiterblättern, schließen, noch einmal ansehen. | Die Prozentanzeige stimmt mit der Stelle überein, nach dem Blättern erst recht. Nichts springt auf 0 %. Trage ein, was du siehst. | |
| 26 | Ist der Tolino bei der Tolino-Cloud angemeldet: Book R ist ein Sideload und wird nicht synchronisiert. Prüfe nur, dass **nach dem Test keine Meldung der Cloud** („Synchronisation fehlgeschlagen“ o. ä.) auftauchte. | Keine. | |
| 27 | Datenbank kopieren (nach dem Auswerfen **nichts** schreiben) und die Zeilen ansehen: `sqlite3 -readonly ~/KoboReader-shinecolor-nach-c7.sqlite "select id,uuid,currentPosition,lastPosition,position,progress,modified,modifiedLocally from tolino_bookmark order by modified desc limit 5"` (Kopie vorher mit `cp /Volumes/eReader/.kobo/KoboReader.sqlite ~/KoboReader-shinecolor-nach-c7.sqlite`). | Die Zeile für Book R hat die letzte gelesene Stelle in `position`; `progress` passt zum Lesen nach dem letzten Blättern. | |

## F. Rückfall und Kobalt-Vergleich

| Nr. | Schritt | Erwartetes Ergebnis | Ergebnis |
|---|---|---|---|
| 28 | Rückfall prüfen: per USB die leere Datei `.adds/NickelInkSync/tolino-cli-writes` anlegen (`touch /Volumes/eReader/.adds/NickelInkSync/tolino-cli-writes`), auswerfen, Neustart. Die Schritte 1 und 2 wiederholen (KOReader weiter, E-Reader öffnet). Datei danach wieder löschen. | Wie am 2026-11-08 (Weg B): „Fortschritt übernommen“, Log `the CLI writes the position`, **kein** Dialog bei Konflikt (nur „Konflikt, nicht geladen“), kein NickelMenu-Dialog. | |
| 29 | *Optional, nur wenn du Kobalt noch zur Hand hast (N7):* Kobalt installieren, `.adds/NickelInkSync/ignore-kobalt` anlegen, in Kobalt Book R eine Seite lesen, schließen, Datenbank kopieren (Schritt 27). | Was Kobalt in `tolino_bookmark` (`current`, `progress`) stehen lässt, im Vergleich mit dem, was das Plugin stehen ließ. Nur eine Beobachtung; sie sagt, welche Seite das Plugin mitgeben sollte. Danach Kobalt und `ignore-kobalt` wieder entfernen. | |

## Nach dem Test

- Das Log zu den Ergebnissen legen (ohne `config.ini`):

  ```bash
  grep -n -e "active on" -e "write:" -e tolino_bookmark -e "after opening" -e dialog -e conflict -e trigger -e deferred /Volumes/eReader/.adds/NickelInkSync/NickelInkSync.log
  ```

- `just device-check /Volumes/eReader` noch einmal, Ausgabe dazulegen. Die Dateien `tolino-cli-writes` und `ignore-kobalt` dürfen am Ende nicht existieren.
- **Entscheidung danach:** Gehen A bis C, bleibt Nickels Weg für den Tolino Standard und der Weg von 0.1.0 (CLI schreibt) fällt in einer späteren Version weg. Geht A oder C nicht, wird `tolino-cli-writes` zum Standard (ein Wert im Plugin), und die Schritte B und D gelten am Tolino erst, wenn sie ohne diese Datei gehen.
