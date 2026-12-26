# Gast-Level: Landschaft aus Gokujou Parodius in unserem Spiel

Stand 26.12.2026. Machbarkeitstest: Level 1 aus Gokujou Parodius laeuft in der gemoddeten Version des ersten Parodius,
mit Gegnern aus dessen Level 1 und den Greifarmen aus Gokujou. Kein fertiges Level.

- Start: Pause, "Gokujou-Level (Test)". Der Eintrag erscheint nur, wenn `gokujou_level1.bin` neben dem Programm liegt.
- Datei erzeugen: `python tools/guest_level.py`. Liest die eigene Gokujou-ROM (CRC32 04EE98ED), schreibt nach `build/`.
  Die Datei ist Spielinhalt und gehoert nicht ins Repository.
- Code: `src/mod/guest_level.c`, Andockstelle `level_draw` (03:F11F). Zum Testen: `PARODIUS_GAST_LEVEL=<Datei>`.

## Wie es geht

1. Das Spiel laedt sein Level 1 normal. Vor dem ersten Bild der Landschaft ersetzt der Mod Bildschirme, Bausteine,
   Reihenfolge, Waende (7E:4C00) und Kacheln (Bildspeicher 4000 bis 9FFF, in Bytes). Scrollen und Wandpruefung macht das Spiel selbst.
2. Weitere Kacheln und Farben kommen an festen Scrollstellen dazu.
3. Farben gelten nur waehrend des Zeichnens, im Speicher bleiben die des Spiels. Die Farben 0 bis 7 der Reihe 1 gehoeren der
   Leiste und werden ab Zeile 203 zurueckgesetzt. Der Nachthimmel ist nachgerechnet (Farbe 47, je 3 Zeilen eine Stufe).
4. Die Gegner AA, B2, B4 und B6 malen in die alte Landschaft und werden abgeschaltet.
5. Bei Scroll 3040 geht es in Level 2 weiter. Danach kaemen das Katzenschiff und ein Kachelwechsel, dessen Quelle noch fehlt.
6. Eine Marke bei 7F:BFF0 sagt, dass die Landschaft im Speicher steht. Spielstaende bleiben im gleichen Format.

## Greifarme

Erster nachgebauter Gegner, `src/mod/guest_claw.c`. In Gokujou sind es die Typen 50 (faehrt an der Schiene, laesst eine
Figur fallen, 04:B02B), 52 (haelt, faehrt am Seil hinunter, holt eine Figur hoch, 04:B14A), 54 (Figur, 04:B389) und 56 (Seil).

- Das Verhalten ist von Hand in C nachgebaut. Zahlen, Bewegungsbilder und Grafik liest `tools/guest_level.py` aus der ROM.
- Ein Arm und seine Figur belegen je einen normalen Gegnerplatz (Typ 104 und E4 aus spaeteren Leveln, dazu eine Marke in +4C).
  Punkte, Toene, Explosion, Treffer, zweiter Spieler und Spielstaende macht dadurch das Spiel selbst.
- Neue Andockstelle `object_update` (04:83B6): Verhalten eines Gegners. `MOD_SKIP` ersetzt es durch unseres.
- Gezeichnet wird ueber `PpuSetExtraObjects`, zusammen mit Spieler 2 in `two_players_view.c`. Das kostet keinen Platz im
  Bildspeicher und keine Farben des Spiels.
- Tempo fest auf der untersten Schwierigkeit, Gokujou steigert es. Das Seil faengt keine Schuesse ab und zerfaellt nicht.

So kommt der naechste Gegner dazu: Eintraege in der Gegnerliste suchen (Bank 09, 14 Bytes je Eintrag: Scroll, x, y, Platz, Typ,
Merkmale, Zusatz), Verhalten lesen, Werte und Bilder ins Werkzeug, Ablauf in C, Bild fuer Bild mit Gokujou vergleichen.

## Was die beiden Spiele unterscheidet

- Aufbau der Landschaft und Aufteilung des Bildspeichers sind gleich, die Bildeinstellungen auch.
- Packformat wie im ersten Spiel. Bit 15 der Laenge heisst in Gokujou: Kacheln liegen je Farbebene hintereinander.
- Waende: Gokujou 1 -> 3 (fest), 2 -> 1 (untere Haelfte fest). Aus den Bildern geschlossen.
- Alle Fundstellen in der ROM stehen oben in `tools/guest_level.py`.

## Geprueft

- Kacheln im Bildspeicher an 15 Scrollstellen von 1562 bis 2962 genau wie im laufenden Gokujou, Landschaftskarte bis auf
  hoechstens 32 von 8192 Feldern (nicht einzeln geklaert, vermutlich malt Gokujou dort selbst hinein).
- Unser Bild ist im Blau eine Stufe heller als Gokujou. Ursache nicht untersucht.
- Durchflug allein, zu zweit und mit zwei Autopiloten, Tod mit Ruecksetzpunkt, Spielstand mitten im Level.
- Ohne Gegner: Hoehe 24 bis 150 frei durch, bei 176 und 195 stoppt der Tintenfisch-Huegel (Scroll um 1380). Saeulen sind Hintergrund.

- Greifarme gegen das laufende Gokujou, Lage und Bild an 154 Stellen: 148 gleich. 6 weichen ab: fuenfmal blinkt eine Figur um einen
  Takt versetzt, einmal erscheint eine Figur ein Bild spaeter.
- Greifarme abschiessen (Figur faellt), anstossen kostet ein Leben, zu zweit, Spielstand mit Arm im Bild.

## Offen

- Weitere Gegner und Bosse aus Gokujou: muessen einzeln nachgebaut werden. In unserem Stueck fehlen noch 12 von 14 Arten (Typen 24, 28, 2A, 36, 3E, 44, 48, 4C, 4E, 5A, 62, 6A).
- Musik, eigene Gegnerliste passend zur Landschaft, Rest des Levels ab 3040, die uebrigen Level.
