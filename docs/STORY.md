# Story-Modus

Stand 26.12.2026. Eigener Eintrag im Startmenue, eigenes Programm `ParodiusStory.exe`, eigene Spielstaende (`story...`).
Gleicher Code wie die gemoddete Version, dazu `src/mod/story.c`. Allein, zu zweit und mit Autopilot spielbar.

Reihenfolge: Level 1, Gokujou-Stueck (docs/GAST_LEVEL.md), Level 2, danach wie im Original. Sie steht oben in `story.c` (`kStory`).

## Wie es geht

- Hat man ein Level geschafft, steht der Ablauf `$70` auf 8 und `$72` auf 0. Einen Schritt spaeter zaehlt das Spiel `$8A` hoch (00:AF0B).
  Dazwischen, in `pause_check`, springt der Mod zum naechsten Kapitel. Der Sprung ist der aus `level_select.c`.
- Folgt im Original ohnehin das richtige Level, macht es das Spiel selbst, mit seinem fliessenden Uebergang. Rund um das Gokujou-Stueck
  wird dagegen neu geladen, das Bild ist kurz schwarz.
- Wo man steht, ergibt sich aus Level und Marke im Speicher. Spielstaende brauchen deshalb nichts Neues.
- Continue nach Game Over geht im Gokujou-Stueck weiter. Im Titelbild wird die Marke geloescht, ein neues Spiel faengt bei Level 1 an.
- Fehlt `gokujou_level1.bin` neben dem Programm, faellt das Kapitel weg.

## Neues Kapitel

Level aus dem Original: Nummer ab 0 in `kStory` eintragen, jedes nur einmal. Fuer ein zweites Gast-Level muss `guest_level.c` erst mehrere
Dateien unterscheiden koennen (eigene Marke je Level), und das Ende des Stuecks (`NEXT_LEVEL` dort) muss die Story bestimmen.

## Geprueft

`tests/run.py` (check_story): zwei Autopiloten spielen Level 1 mit den Bossen, das ganze Gokujou-Stueck und den Anfang von Level 2.
Dazu allein, zu zweit, Continue, neues Spiel nach Game Over und fehlende Datei, dort mit kuenstlich beendetem Level 1.
