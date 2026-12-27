# Zwei Spieler gleichzeitig: Untersuchung

Stand 25.12.2026. Gelesen im Code (`tools/disasm.py`) und an 74 Speicherabbildern aus allen Leveln gemessen.

## Was schon gebaut ist (Stufe 1 bis 3)

`src/mod/two_players.c`: In der gemoddeten Version startet "LOCAL CO-OP" im Titelbild (im Original "2PLAYERS") das gemeinsame Spiel. Jeder waehlt seine Figur.
Leiste und Leben von Spieler 2 sind gruen (`kTone` in `two_players_view.c`). Schiff und Schuesse sind es nur, wenn beide dieselbe Figur haben,
sonst behalten sie die Originalfarben. Der Weg "Tauschen" (siehe unten) hat funktioniert.

- Steuerung: zwei Controller, oder Tastatur und Controller (`two_players_input.c`). Bei Tastatur und Controller ist Spieler 1, wer die erste
  Figur waehlt, der andere ist Spieler 2. Liegt ein weiterer Controller daneben, zaehlt der, der die zweite Figur waehlt (sein erster Druck holt nur den Platz).
  Bei zwei Controllern ist der zuerst verbundene Spieler 1. Faellt einer im Spiel aus, bekommt er seinen Platz beim Verbinden zurueck, bis dahin gilt fuer ihn die Tastatur.
  Fallen beide aus, wird der erste, der zurueckkommt, Spieler 1. Ganz ohne Controller hat Spieler 2 keine Steuerung.
- Auswahl: Ist Spieler 1 mit Figur und AUTO/MANUAL fertig, kommt dieselbe Auswahl noch einmal fuer Spieler 2 (`select_control`), auch beim
  Weiterspielen nach Game Over. Oben steht, wer dran ist. Hat Spieler 2 keinen eigenen Controller oder fliegt der Autopilot, darf Spieler 1 fuer ihn druecken.
- Im Titelbild steuert nur Spieler 1. Auch Pause geht nur bei Spieler 1, das Pausemenue (`docs/MODS.md`) koennen dann beide bedienen.
- Autopilot (`autopilot.c`, im Startmenue "Mit Autopilot als 2P" oder `PARODIUS_AUTOPILOT=1`): Der Computer fliegt Spieler 2 und drueckt dafuer
  nur Tasten. Er weicht aus, schiesst, sammelt ein und rettet. Damit er selbst gerettet werden muss, passt er regelmaessig kurz nicht auf (`DREAM_*`).
  Spieler 1 kann dann Controller und Tastatur benutzen. `PARODIUS_AUTOPILOT=2` ("Zuschauen") laesst beide vom Computer fliegen.
- Glocken und Blase: Wer getroffen wird, behaelt seine Glocke; Megafon und Lichtsaeule laufen weiter. Der Riese ist unverwundbar und rettet
  aus etwas groesserer Entfernung. Denselben Effekt koennen beide gleichzeitig haben, nur den Lichtkreis nicht.
- Nach dem Ruecksetzpunkt startet Spieler 2 unter Spieler 1, bei einer Wand darueber oder naeher dran (`move_apart`).
- Gegner, Schuesse und Waende treffen beide. Schilde fangen Treffer wie im Original ab.
- Schuesse von Spieler 2 treffen Gegner und zerschiessbare Bloecke, er sammelt eigene Punkte und Extraleben.
- Die Berechnung fuer Spieler 2 kostet das Spiel keine Rechenzeit, es wird dadurch also nicht langsamer.

- Kapseln und Glocken bekommt, wer sie beruehrt. Jeder hat seine eigene Leiste, die von Spieler 2 ist gruen und steht ueber der von Spieler 1.
  Seine Leben stehen oben rechts. "!?" und Glocken wirken nur fuer den, der sie ausloest. Die blaue Kapsel raeumt wie im Original alle Gegner ab.
- Spieler 2 hat eigene Grafik (`two_players_view.c`): Das Spiel laedt Neigung, Riese, Megafon und Schild immer an dieselbe Stelle im
  Grafikspeicher. Was seine Routine dorthin laden will, landet in einer eigenen Kopie, und unser Programm zeichnet seine Sprites daraus.
- Den Lichtkreis der blauen Glocke gibt es nur einmal im Bild. Solange einer laeuft, kann der andere seinen nicht ausloesen, behaelt ihn aber.

- Verschiedene Figuren: Laeuft etwas fuer Spieler 2, steht seine Figur in `$AA`. Kacheln (Liste 01:CA94), Bewegungsbilder (01:CA8C, sonst ab
  `$7F:0000`) und Farben (09:84D8) seiner Figur nimmt unser Programm direkt aus der ROM. Musik, die zur Figur gehoert, richtet sich nach Spieler 1.

Noch offen: Gegner zielen nur auf Spieler 1.

## Spielregeln: Retten

1. Wer getroffen wird, treibt in einer Blase durchs Bild. Er kann nicht steuern und nicht getroffen werden.
2. Beruehrt ihn der Partner, fliegt er weiter und ist gut zwei Sekunden unverwundbar. Power-ups bleiben erhalten.
3. Sind beide getroffen, laeuft der Tod wie im Original (Explosion, Standbild, Todeston), danach geht es zurueck zum Ruecksetzpunkt.

Als Konstanten oben in `two_players.c` leicht zu aendern:

- Retten kostet kein Leben (`RESCUE_COSTS`). Sind beide getroffen, verliert jeder eins (`BOTH_DOWN_COSTS`).
- Es geht weiter, solange einer von beiden noch ein Leben hat. Hat Spieler 1 keins mehr, zaehlt eins von Spieler 2.
- Am Levelende platzt die Blase von selbst.

## Ergebnis

Machbar. Das Spiel kennt nur ein Schiff, aber alles, was dazu gehoert, liegt dicht beisammen und laeuft durch eine einzige Routine.
Empfohlener Weg ("Tauschen"): Die Daten von Spieler 2 liegen an einem eigenen Platz. Je Bild wird Spieler 1 berechnet, dann werden
die Daten getauscht und dieselbe Originalroutine laeuft fuer Spieler 2. So muessen die 525 Zugriffe auf den Spielerzustand nicht einzeln umgebaut werden.

## Wo die Spielerdaten liegen

| Bereich | Inhalt |
|---|---|
| `$0400-$0D5F` | 30 Objektplaetze zu je `$50`: 0-19 Schuesse, 20-24 Extras (Bomben, Megafon), 25 Schiff (`$0BD0`), 26-29 Optionen |
| `$0D60-$189F` | 36 Objektplaetze: Gegner, Gegnerschuesse, Glocken, Kapseln (gemeinsam) |
| `$1C50-$1D8F` | Zustand: Tasten, Tempo, Waffen, Schild, Glocken, Spur der Optionen (`$1CDC`) |
| `$1DAE-$1DBD` | belegte Felder der Power-up-Leiste |
| `$7C`, `$AA`, `$98/$9A` | aktiver Spieler (0/2), Figur, Leben je Spieler |

Zusammen rund 2,7 KB. Mehrere Bereiche im Arbeitsspeicher waren in allen Abbildern leer (z. B. `$7E:DC9B-$7E:EFFF`, 4965 Bytes).
Das ist ein Hinweis, kein Beweis. Sicherer ist eigener Speicher ausserhalb, der dann mit in die Spielstaende muss (`state_save_extra`).

Zugriffe auf `$1C50-$1D8F`: 525 in Bank 00, 17 ausserhalb. Die Spieler-Routine ist 00:B7D3, sie wird nur an zwei Stellen aufgerufen (00:AE8C, 00:AEB2).

## Gegner und Bosse

Alle zielen fest auf `$0BD0` (x `$0BD8`, y `$0BDC`). Direkte Zugriffe ausserhalb der Spieler-Routinen: 64 in Bank 01 (Zwischenszenen und Bosse), 47 in Bank 04, 5 in Bank 06,
dazu 44 Stellen in Bank 04 und 06, die die Adresse `$0BD0` laden. Gegner werden einzeln nacheinander berechnet (Schleife 04:8351).
Vor jedem Gegner laesst sich also das Ziel eintauschen, zum Beispiel das naehere Schiff. Bank 01 muss einzeln angesehen werden.

Treffer prueft 04:8CDE je Gegner gegen Schuesse, Schiff und Schild. Mit getauschten Daten kann sie zweimal laufen, der zweite Lauf darf aber
Gegner nicht doppelt treffen, die im ersten schon zerstoert wurden.

## Grenzen im Bild

- 128 Sprites gleichzeitig. Gemessen: hoechstens 77. Ein zweites voll ausgeruestetes Schiff passt meistens, bei vollem Bild wird es eng.
- Das Flackern durch zu viele Sprites in einer Zeile ist bei uns schon abgeschaltet (`NoSpriteLimits = 1`).
- Gegnerplaetze: bis zu 34 von 36 belegt. Schuesse von Spieler 2 brauchen eigene Plaetze, duerfen also nicht dort hinein.

## Zwei verschiedene Figuren

Inzwischen gebaut, siehe oben. Im Original passt es nicht: Jede Figur laedt ihre Grafik an dieselbe Stelle (Grafikspeicher ab `$6600`, Vorrat ab `$7F:0000`) und nutzt
dieselben Paletten (Sprite-Paletten 0 bis 2, 45 Farben). Dieselbe Figur zweimal geht sofort, dann aber auch in denselben Farben.
Fuer andere Farben oder Figuren muss unser Programm Spieler 2 selbst zeichnen, ausserhalb der Grenzen des Super Nintendo.

## Tod, Ruecksetzpunkt, Levelwechsel

- Nach einem Tod setzt das Spiel alles zurueck (`$74` = 1, dann `$8A` Level und `$8C` Ruecksetzpunkt). Das darf erst passieren, wenn beide tot sind.
- Der Lollipop-Modus (`$84` = 1) kann schon, was wir brauchen: neues Schiff an Ort und Stelle, 128 Bilder unverwundbar (00:BC9D bis 00:BD24).
- Levelwechsel (Ablauf ab 00:AEEC) laufen weiter, ohne das Schiff neu aufzubauen. Spieler 2 kommt dort einfach mit.
- Kamera und Wände sind gemeinsam. Beide Schiffe bleiben im selben Bild, das Scrollen folgt nicht dem Spieler.

## Klassischer Modus mit zwei Spielern

`$7E` = 3 heisst zwei Spieler, nach jedem Tod wechselt 00:B075 den aktiven Spieler. Brauchbar davon: zwei Figurenauswahlen (`$1FD4`), getrennte Leben,
Punkte, Tastenbelegung (`$1FBC` bis `$1FD8`), Level und Ruecksetzpunkt (`$1FE0`, `$1FE4`) sowie die Eingabe beider Controller.
Nicht brauchbar: der Wechsel selbst, weil immer nur ein Schiff im Speicher steht.

## Aufwand

| Stufe | Groesse | Risiko |
|---|---|---|
| 1. Zweites Schiff fliegt und schiesst, gleiche Figur | fertig | |
| 2. Treffer, Leben, Retten in der Blase | fertig | |
| 3. Kapseln, Glocken, eigene Power-up-Leiste und Anzeige | fertig | |
| 4. Gegner zielen auf beide, Bosse und Zwischenszenen | gross | hoch: viele Einzelfaelle |
| 5. Verschiedene Figuren | fertig | |

Unverwundbar wurden alle Level mit beiden Schiffen und festen Eingaben lange durchflogen, teils ueber das Levelende hinaus bis zum Abspann.
Ob Bosse mit eigenen Angriffen Spieler 2 immer treffen, ist nicht einzeln geprueft.
