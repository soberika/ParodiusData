# Fusion Maker: der Level-Editor

Stand 26.12.2026. Eigenes Programm `FusionMaker.exe`, im Startmenue "Level-Editor". Kann bisher Level 1: Gegner verschieben, löschen,
verdoppeln, neu einsetzen, speichern und im echten Spiel testen. Landschaft und Bosse lassen sich noch nicht ändern.

## Bedienung

- Gegner aus der Liste links in die Karte ziehen, oder anklicken und dann in die Karte klicken. Rot schraffiert heißt: Dort sieht er falsch aus.
- Ziehen verschiebt, Strg+Klick oder ein Rahmen wählt mehrere. Entf löscht, Strg+D verdoppelt, Pfeile schieben fein, Strg+Z und Strg+Y.
- Mausrad zoomt, rechte oder mittlere Taste schiebt die Karte, der Streifen unten springt.
- "Testen" (F5) startet `ParodiusMod.exe` und klickt sich selbst durch die Menüs. "Ab Marke testen" (Umschalt+F5) fliegt unverwundbar im Schnelllauf
  bis zur gelben Marke. Allein, zu zweit oder zwei Autopiloten.
- "Prüfen" springt von Hinweis zu Hinweis. Ohne Speichern beendet oder abgestürzt: Der letzte Stand wird alle 20 Sekunden gesichert und beim Start angeboten.

## Dateien

| Datei | Aufgabe |
|---|---|
| `src/fusion/fusion_level.c` | Format `.fusionlevel` lesen, schreiben, anwenden. Benutzen Editor und Spiel gemeinsam |
| `src/fusion/document.c` | offenes Level, Rückgängig, Hinweise |
| `src/fusion/enemy_types.c` | geprüfte Gegner mit Bereichen und Startwerten |
| `src/fusion/fusion_maker.c`, `ui_text.c`, `test_run.c` | Fenster, Schrift (Windows GDI), Start des Spiels |
| `src/mod/fusion.c` | setzt das Level im Spiel ein (`PARODIUS_FUSION_LEVEL` = Datei) |
| `tools/editor_data.py` | erzeugt `build/fusion_level1.bin` (Karte, Gegnerliste, Bilder). Spielinhalt, nie ins Repository |
| `tests/fusion.py` | Prüfungen, laufen in `tests/run.py` mit |

Neue Bibliotheken: keine. Gezeichnet wird mit SDL3 über Direct3D 11.

## Format `.fusionlevel` (Version 1)

JSON mit Änderungen am Original, ohne Daten aus der ROM: `entfernt` (Nummern der Einträge), `geaendert` (`eintrag` und neue Werte), `neu`.
Je Gegner `stelle`, `typ`, `x`, `y`, `zusatz`. Unbekannte Felder werden überlesen, eine höhere `version` wird abgelehnt.
Die vorige Fassung bleibt als `.bak` liegen. Bosse (ungerade Typen) und Steuerbefehle ändert der Editor nie.

## Wie das Level ins Spiel kommt

Das Spiel liest die Gegnerliste in 14 Bildern nach 7E:F000. Genau vor dem 15. Bild, in dem es die Startstelle sucht, tauscht `fusion.c` die Liste aus.
Das passiert bei jedem Laden, also auch am Rücksetzpunkt. Einen eigenen Merker braucht es nicht. Eine unveränderte Liste läuft über das ganze
Level Bild für Bild wie ohne Datei (Speicher, Grafik, Ton), allein und zu zweit. Platz ist für 335 Einträge, Level 1 hat 167.

## Welche Gegner gehen

Alle 97 geraden Typen der zwölf Level einzeln in Level 1 gesetzt, an drei Stellen. Keiner bringt das Spiel zum Absturz. 27 sehen richtig aus,
sie stehen in `enemy_types.c`. Vier davon benutzt Level 1 selbst nicht: 6E, 17A, 17C, 17E. Die übrigen sind unsichtbar oder zeigen falsche Kacheln, weil ihre Grafik
nicht geladen ist. Die 27 wurden an neun weiteren Stellen angesehen, daher die Bereiche:

- Bis Stelle 2900 gilt die normale Grafik. Ab 3056 lädt das Level die Grafik für das Katzenschiff, dann gehen fast nur noch D2 bis D8.
- Boden- und Deckengegner brauchen Boden oder Decke. AA, B2 bis B6 und D2 bis D8 hängen am 8er-Raster, weil sie in die Landschaft malen.
- Zusatz: bei B2 bis B6 und D2 bis D8 Haltung und Muster, bei AA das Bild (nur 0 und 2 sind Truhen), bei 46, 54, 56 und 74 eine Nummer,
  die nahe Artgenossen vermutlich nicht teilen sollten. Der Editor vergibt sie selbst.

## Noch offen

- Bilder, die im Spiel je Abschnitt wechseln (die Fünferkette), zeigt der Editor nur einmal.
- Der Hintergrund scrollt im Spiel halb so schnell, auf der Karte hat er deshalb Nähte.
- Rücksetzpunkte, Landschaft, Bosse, andere Level und Gegner mit eigener Grafik.
- Die Dateifenster von Windows (Öffnen, Speichern unter) prüft kein Test, nur das, was danach passiert.
