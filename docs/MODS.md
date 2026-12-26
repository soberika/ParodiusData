# Mods: Aufbau, Andockstellen, Tests

## Zwei Programme

| | Original | Gemoddete Version |
|---|---|---|
| Programm | `ParodiusSNESRecomp.exe` (mit Startmenue) | `ParodiusMod.exe` |
| Erzeugter Code | `src/gen/` | `src/gen-mod/` |
| Eigener Code | `src/` | `src/` und `src/mod/` |
| Spielstaende | `save...` | `mod...` |

Das Original enthaelt keinen Mod-Code. Das Menue startet `ParodiusMod.exe`, Esc im Spiel fuehrt zurueck ins Menue.
Einstellungen und Tastenbelegung gelten fuer beide.

Dazu kommt `ParodiusStory.exe`: die gemoddete Version mit eigener Levelfolge und eigenen Spielstaenden (docs/STORY.md).
`FusionMaker.exe` ist der Level-Editor (docs/FUSION_MAKER.md). Er enthaelt keinen Spielcode und startet zum Testen `ParodiusMod.exe`.

## Pausemenue

`src/mod/pause_menu.c`, nur in der gemoddeten Version. Es erscheint, solange das Spiel selbst pausiert (`$6A`), und malt sich in das fertige Bild.
Bedienung: Steuerkreuz oder Pfeile, Kreuz, Options, Enter, Leertaste oder Maus. Esc geht im Menue einen Schritt zurueck, im Spiel weiter direkt ins Startmenue.

Die geheimen Tastenfolgen (Tabellen ab 01:A33C, Vergleich in 00:B4B5) funktionieren weiter: Das Spiel schreibt in der Pause jede Taste mit,
das Menue nimmt ihm nur Start weg. Kreuz waehlt nicht aus, solange es zu einer angefangenen Folge passt. Nach einer fertigen Folge spielt Start immer weiter.
Weil eine Folge mit Kreuz beginnt, wartet das Menue nach einem Kreuz als allererster Taste knapp eine halbe Sekunde.

### Level wählen (nur zum Entwickeln)

`src/mod/level_select.c`: springt aus der Pause an den Anfang von Level 1 bis 11. Abschalten: `LEVEL_SELECT = 0` in `level_select.h`.
Der Sprung nimmt den Weg nach einem verlorenen Leben (00:B041), das Spiel laedt das Level also selbst komplett neu. Leben, Punkte und Ausruestung
bleiben fuer beide Spieler, Glocken gehen verloren. Laeuft gerade der grosse Lichtkreis, springt das Spiel erst danach.
Das ausgewaehlte Level erscheint als Bild hinter der Auswahl. Die Bilder nimmt `tools/level_pictures.py` aus der eigenen ROM auf und legt sie in
`build/levelbilder.bin` (Spielinhalt, nicht im Repository). `build.cmd` macht das beim ersten Bauen. Neu aufnehmen: Datei loeschen oder das Skript starten.

## Texte im Titelmenue

`src/mod/menu_text.c`: Liste aus Stelle, altem und neuem Text, zum Beispiel "2PLAYERS" -> "LOCAL CO-OP". Getauscht wird nur beim Zeichnen,
der Speicher des Spiels bleibt gleich. Die Schrift hat nur Grossbuchstaben, Ziffern, Punkt und Bindestrich.

## Spieler 2 in Aseprite

`src/mod/player2_look.c` zeichnet die Vic Viper von Spieler 2 nach `grafiken/aseprite/spieler2_vicviper.aseprite` (Spielinhalt, nicht im Repository).
Die Datei legt `python tools/aseprite_player2.py` an. Eine vorhandene bleibt, `--neu` ersetzt sie und hebt die alte mit Datum im Namen auf.
Nach dem Speichern in Aseprite uebernimmt das laufende Spiel die Aenderung von selbst, ohne Neustart. Fehlt die Datei, ist Spieler 2 wie bisher gruen.

- Bild 1: das gerade fliegende Schiff (Grundmodell). Bild 2 bis 5: Neigungen, 2 und 3 nach oben, 4 und 5 nach unten. Bild 6 bis 10: dieselben als Riese
  (gruene Glocke). Die Reihenfolge ist dem Spiel egal, auch Dateien mit der alten Reihenfolge gehen weiter. Ebenen "Schiff" und "Flamme".
- Farben: Palettenplatz 1 bis 15 Schiff, 17 bis 31 Waffen und Optionen, 33 bis 41 Flamme und Schild. Platz 48 bis 95 sind die Originalfarben zum Vergleich.
  Eine geaenderte Farbe gilt ueberall, wo Spieler 2 sie benutzt. Neue Farben duerfen dahinter dazukommen, das Spiel zeigt 32 Stufen je Kanal.
- Malen: alle Punkte der Figur, auch auf neuen Ebenen und mit beliebigen Farben der Palette. Gezeichnet wird nur in der Flaeche der Original-Sprites
  (Schiff 24 x 16 Punkte ab 20,8, Flamme 8 x 8 ab 12,12), was daneben liegt, erscheint nicht.
- Nicht aendern: Farbmodus "Indexed", Bildgroesse, Anzahl der Bilder und die unsichtbare Ebene "Original". An ihr erkennt das Spiel, welches Stueck
  der Figur gerade dran ist. Passt etwas nicht, bleibt das letzte gute Aussehen, die Ursache steht als `spieler2-bild fehler: ...` in der Ausgabe.
- Noch gruen: Leiste und Leben von Spieler 2. Waehrend der Riese waechst oder schrumpft, gelten nur die Farben, nicht das Gemalte.
- Die Datei gilt immer, wenn Spieler 2 die Vic Viper nimmt, egal was Spieler 1 fliegt. Die anderen drei Figuren haben noch keine Datei.

## Andockstellen

Die Liste steht in `src/mod/mod_points.def`. An jeder Stelle laufen erst die Mods, dann die Originalroutine.
Ein Mod kann vorher den Spielspeicher aendern (`MOD_CONTINUE`) oder die Originalroutine ausfallen lassen (`MOD_SKIP`).

Neuer Mod: Datei in `src/mod/`, Mod-Struktur wie `kTestMod` in `src/mod/mods.c`, dort in `mods_start` einschalten, Datei in `CMakeLists.txt` ergaenzen.

Neue Andockstelle: Zeile in `mod_points.def`, dann `tools/regen.ps1 -NurMod` und `build.cmd`.
Weil die Stellen beim Erzeugen des Codes eingetragen werden, ueberstehen sie jede Neuerzeugung.

- Es gehen nur Routinen, die das Spiel mit JSR oder JSL aufruft. Sonst bricht `tools/mod_build.py` mit einer Meldung ab.
- Eine Stelle "nach der Routine" gibt es nicht, siehe `src/mod/mod_points.c`. Stattdessen die naechste Stelle nehmen oder die Routine
  mit `mod_run_original` selbst laufen lassen (auch mehrmals, auf Wunsch ohne Rechenzeit) und `MOD_SKIP` liefern.
- `mod_call` ruft eine andere Routine des Spiels auf, zum Beispiel um einen Ton zu spielen.
- Daten eines Mods ausserhalb des Spielspeichers gehoeren in `mods_state`, dann stecken sie in jedem Spielstand.
- Der Zufall im Spiel haengt von der uebrigen Rechenzeit je Bild ab (`$8E`, Schleife 00:811C). Deshalb laeuft nach den Mods
  die uebersetzte Originalroutine und nicht der Interpreter: Der zaehlt die Takte etwas anders, und schon kommen andere Zufallszahlen heraus.

## Tests

`python tests/run.py` spielt 20 feste Ablaeufe (alle 11 Level, alle Figuren, Tod, Game Over, zwei Spieler abwechselnd, Lollipop)
mit beiden Programmen und vergleicht Speicher, Bild, Sprites, Farben und Ton-Befehle mit `tests/erwartet.json`. Dauer rund eine halbe Minute.
Auch die gemoddete Version muss dabei genau dem Original gleichen, solange niemand zu zweit spielt.
Was der Zwei-Spieler-Mod selbst tut, pruefen die Ablaeufe in `tests/ablaeufe_mod/`. Zwei Controller werden dabei simuliert (`src/mod/pad_test.c`, `PARODIUS_PAD_SCRIPT`). `PARODIUS_MOD_LOG=1` schreibt mit, wer getroffen oder gerettet wird und was im Pausemenue passiert (`PAUSE_CASES` in `tests/run.py`). `PARODIUS_MOD_TEST=aus` schaltet alle Mods ab.

Nicht abgedeckt: die Levelenden mit den Bossen, der Abspann und der Vergleich mit einem echten Super Nintendo.
Die Tests zeigen, ob sich etwas geaendert hat, nicht ob es von Anfang an richtig war.
