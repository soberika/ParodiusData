# Parodius-Engine

Selbst geschriebenes Parodius: Level 1 komplett, vom Start bis zum Boss, für einen oder zwei Spieler, mit Musik und Geräuschen.
Es läuft ohne das Originalprogramm. Grafik, Landschaft und Ton holt es einmal aus der eigenen ROM.

Mit 1 oder 2 (oder hoch/runter und Enter) die Zahl der Spieler wählen.

| | Allein | Zu zweit an einer Tastatur: Spieler 1 | Spieler 2 (grün) | Gamepad |
|---|---|---|---|---|
| fliegen | Pfeile oder WASD | WASD | Pfeile | Steuerkreuz, linker Stick |
| schießen (halten) | Leertaste, X | Leertaste, X | Strg rechts, Num 0 | A |
| aufrüsten | C | C | Umschalt rechts, Num 1 | X, Y |
| Glocke auslösen | V | V | Minus, Num 2 | B, RB |

Enter, P oder Start: Pause. M: Ton aus/an. F5: Level-Datei neu laden. F11: Vollbild. Esc: beenden.
Zwei Gamepads oder Gamepad und Tastatur gehen auch.

## Regeln zu zweit

Wie im Mod: Wer getroffen wird, treibt in einer Blase. Berührt ihn der andere, fliegt er weiter und behält seine Ausrüstung.
Sind beide getroffen, geht es am letzten Rücksetzpunkt weiter, und beide verlieren ein Leben.

## Eigenes Level

`level/kueken.level` ist eine Textdatei, eine Zeile je Gegner. Ändern, speichern, im Spiel F5 drücken.

## Was geprüft ist

- `pruefen.cmd` spielt 40 aufgenommene Flüge nach und vergleicht jedes Bild mit dem übersetzten Original aus `ParodiusSNESRecomp`:
  Schiff, Schüsse, Gegner, Extras, Glocken, Punkte.
- `tools/klang_pruefen.py` vergleicht in denselben Flügen, welches Geräusch in welcher Reihenfolge kommt (ohne Stimmen und Musik).
- `tools/bildvergleich.py` vergleicht einzelne fertige Bilder.
- `build/zwei.exe` spielt Zufallspartien zu zweit und achtet darauf, dass keine Regel verletzt wird.

Bekannte Unterschiede: Die Bombe ist ruhiger gezeichnet als im Original, das dabei in jedem Bild Weiß und Orange wechselt.
Der Himmel wechselt in der Dämmerung ein bis zwei Bilder später. Musik ist aufgenommen und wird nach Scrollstelle gestartet und ausgeblendet.
Verglichen wird mit unserer Übersetzung, nicht mit einem Emulator, und sie läuft mit 60 statt der europäischen 50 Bilder pro Sekunde.

## Aufbau

- `src/spiel.c` Regeln, Schiff, zwei Spieler; `waffen.c`, `glocken.c`, `gegner.c`, `boden.c`, `katze.c`, `boss.c` der Rest des Spiels, alles ohne Fenster
- `src/daten.c` liest `daten/level1.dat`, `src/ton.c` spielt `daten/ton.dat`, `src/main.c` Fenster, Eingabe, Zeichnen
- `tools/daten_holen.py` erzeugt `daten/level1.dat`, `tools/ton_holen.py` `daten/ton.dat` (etwa 5 Minuten), `tools/aufnehmen.py` die Vergleichsflüge in `referenz/`

`daten/`, `referenz/` und `bilder/` enthalten Spielinhalte und gehören nie ins Git-Repository.
