# Parodius-Engine

Selbst geschriebenes Parodius und Grundlage für „Parodius All-Stars“: Level 1 komplett, vom Start bis zum Boss, für einen oder zwei Spieler,
mit Hauptmenü, 18 Figuren, Musik und Geräuschen.
Es läuft ohne das Originalprogramm. Grafik, Landschaft und Ton holt es einmal aus der eigenen ROM, die Figuren aus Jikkyou Oshaberi Parodius aus dem eigenen Parodius Portable ([PSP_PC.md](PSP_PC.md)).

Das Hauptmenü hat `1P START`, `2P CO-OP`, `LEVEL`, `OPTIONEN` und `BEENDEN`.
Im Menü: Pfeile oder WASD, Leertaste oder Enter (Gamepad A) für OK, Esc oder Rücktaste (Gamepad B) eine Ebene zurück.
Wählen zwei an einer Tastatur ihre Figur, nimmt Spieler 1 WASD, Leertaste und Esc, Spieler 2 Pfeile, Strg rechts oder Enter und Rücktaste.

| | Allein | Zu zweit an einer Tastatur: Spieler 1 | Spieler 2 | Gamepad |
|---|---|---|---|---|
| fliegen | Pfeile oder WASD | WASD | Pfeile | Steuerkreuz, linker Stick |
| schießen (halten) | Leertaste, X | Leertaste, X | Strg rechts, Num 0 | A |
| aufrüsten | C | C | Umschalt rechts, Num 1 | X, Y |
| Glocke auslösen | V | V | Minus, Num 2 | B, RB |

Esc, Enter, P oder Start: Pause mit `WEITER`, `FIGURENWAHL`, `HAUPTMENÜ`. M: Ton aus/an. F5: Level-Datei neu laden. F11: Vollbild.
Optionen und letzte Wahl merkt sich `einstellungen.txt`; löschen setzt alles zurück.
Zwei Gamepads oder Gamepad und Tastatur gehen auch.

## Figuren

Gewählt wird auf einem Gruppenbild wie in Jikkyou Oshaberi Parodius: Der Scheinwerfer wandert zur Figur, darüber stehen ihre Waffen, nach OK die Art aufzurüsten.
Zu zweit wählen beide gleichzeitig (blau und rosa), jede Figur gibt es dabei nur einmal.

| Figur | Leiste (ohne „!?“) |
|---|---|
| Vic Viper | Speed Up, Missile, Double, Laser, Option, Shield |
| Tako | Speed Up, 2-Way, Tailgun, Ripple, Option, O-Trap |
| TwinBee | Speed Up, Rocket, Tailgun, 3-Way, Option, F-Field |
| Pentarou | Speed Up, Missile, Double, Spread, Option, Bubble |
| Lord British | Speed Up, Th.Wind, Ripple, Laser, Option, Shield |
| Belial | Speed Up, Missile, Double, Ripple, Option, O-Trap |
| WinBee | Speed Up, Rocket, Tailgun, 3-Way, Option, Shippo |
| Hanako | Speed Up, S.Bomb, Double, S.Gun, Option, Bubble |
| Koitsu | Speed Up, Missile, S.Way, Laser, Grade Up, Shield |
| Doitsu | Speed Up, Missile, D.Way, Laser, Option, Shield |
| Upa | Speed Up, Homing, Wide, Laser, Grade Up, M.Crush |
| Rupa | Speed Up, M.S.Gun, Wide, Vulcan, Grade Up, M.Crush |
| Ran | Speed Up, H.Bit, Reflect, S.Laser, Grade Up, Shield |
| Mike | Speed Up, M.Bomb, Laser, Wave, Grade Up, F-Field |
| Sue | Speed Up, Option, Laser, Double, Missile, F-Field |
| Memim | Speed Up, RH.Wind, Tailgun, T.Laser, Option, F-Field |
| Dracula | Speed Up, Missile, Vulcan, Homing, Grade Up, F-Field |
| Kid D | Speed Up, S.Bomb, Tailgun, Reflect, Grade Up, Shield |

Die ersten vier haben Waffen und Werte aus dem ROM-Code des ersten Parodius. Bei den anderen 14 stammen Bilder und Waffennamen aus Jikkyou.
Was ihre Waffen tun, ist nach den Waffenbildern nachgebaut, **nicht** am Original gemessen; Tempo und Schaden sind nach Gefühl gesetzt.
Sie haben keine eigenen Stimmen: Beim Aufrüsten hört man das passendste Wort aus dem ersten Parodius, bei `Homing` etwa „Missile“. Als Riesenschiff wird ihr normales Bild vergrößert. `Grade Up` gibt statt Drohnen mehr Schussrohre.

- `AUTO`: das Spiel rüstet auf. Die Taste geht trotzdem. Vic Viper mit `AUTO` ist das bisherige Verhalten und die Vorgabe.
- `SEMI-AUTO`: Tempo, Rakete und Schild kommen von selbst. Lohnt sich eine Waffe, blinkt ihr Feld, und du entscheidest.
- `MANUAL`: nur deine Taste rüstet auf, wie im Original im Handbetrieb.

**Neue Figur:** ein Eintrag in `src/charakter.c` (alle Felder erklärt `charakter.h`) und ihre Nummer in der Aufstellung in `src/auswahl.c`.
Für ganz neue Flugbahnen kommt ein Typ in `src/flug.c` dazu. Bilder gehören in `daten/figuren.dat` (erstes Parodius) oder `daten/allstars.dat` (Jikkyou),
Stimmen in `daten/figuren_ton.dat`. Fehlt `daten/allstars.dat`, gibt es nur die ersten vier.

## Regeln zu zweit

Wie im Mod: Wer getroffen wird, treibt in einer Blase. Berührt ihn der andere, fliegt er weiter und behält seine Ausrüstung.
Sind beide getroffen, geht es am letzten Rücksetzpunkt weiter, und beide verlieren ein Leben.

## Eigenes Level

`level/kueken.level` ist eine Textdatei, eine Zeile je Gegner. Ändern, speichern, im Spiel F5 drücken.

## Der Boss

Wie im Original ist nur der Bauch des Piratenpinguins verwundbar. Er braucht 16 Treffer und zieht sonst nach gut 40 Sekunden von selbst ab.

## Was geprüft ist

- `pruefen.cmd` spielt 40 aufgenommene Flüge nach und vergleicht jedes Bild mit dem übersetzten Original aus `ParodiusSNESRecomp`:
  Schiff, Schüsse, Gegner, Extras, Glocken, Punkte.
- `tools/figurenflug.py` macht dasselbe mit 38 Flügen von Tako, TwinBee, Pentarou und im `MANUAL`-Betrieb (Aufnahmen in `build/figurenflug/`).
- `build/figuren.exe` spielt Zufallspartien mit allen Figuren und Arten aufzurüsten. `SEMI-AUTO` und die 14 Figuren aus Jikkyou sind nur so geprüft.
- `tools/klang_pruefen.py` vergleicht in denselben Flügen, welches Geräusch in welcher Reihenfolge kommt (ohne Stimmen und Musik).
- `tools/bildvergleich.py` vergleicht einzelne fertige Bilder.
- `build/zwei.exe` spielt Zufallspartien zu zweit und achtet darauf, dass keine Regel verletzt wird.

Bekannte Unterschiede: Die Bombe ist ruhiger gezeichnet als im Original, das dabei in jedem Bild Weiß und Orange wechselt.
Der Himmel wechselt in der Dämmerung ein bis zwei Bilder später. Musik ist aufgenommen und wird nach Scrollstelle gestartet und ausgeblendet.
Verglichen wird mit unserer Übersetzung, nicht mit einem Emulator, und sie läuft mit 60 statt der europäischen 50 Bilder pro Sekunde.

## Aufbau

- `src/spiel.c` Regeln, Schiff, zwei Spieler; `waffen.c`, `glocken.c`, `gegner.c`, `boden.c`, `katze.c`, `boss.c` der Rest des Spiels, alles ohne Fenster
- `src/daten.c` liest `daten/level1.dat`, `src/ton.c` spielt `daten/ton.dat` und `daten/figuren_ton.dat`
- `src/charakter.c` die Figuren als Tabelle, `src/schild.c` die Schildarten, `src/flug.c` die Flugbahnen der Figuren aus Jikkyou
- `src/auswahl.c` die Figurenwahl, `src/menue.c` alle anderen Menüseiten: bekommt Tasten, gibt einen Auftrag zurück, kennt kein Fenster; `src/bild.c` zeichnet Spiel, Anzeige und Menüteile
- `src/main.c` Fenster, Eingabe, Levelliste, Ablauf (Menü, Flug, Pause, Ende)
- `tools/daten_holen.py` erzeugt `daten/level1.dat`, `tools/ton_holen.py` `daten/ton.dat` (etwa 5 Minuten),
  `tools/figuren_holen.py` `daten/figuren.dat`, `tools/allstars_holen.py` `daten/allstars.dat`, `tools/boss_holen.py` `daten/boss.dat` (der getroffene Boss), `tools/figuren_ton_holen.py` `daten/figuren_ton.dat`, `tools/aufnehmen.py` die Vergleichsflüge in `referenz/`

`daten/`, `referenz/` und `bilder/` enthalten Spielinhalte und gehören nie ins Git-Repository.
Auch nicht darin: `fremd/SDL3`, der unveränderte Quelltext von [SDL](https://github.com/libsdl-org/SDL) 3.4.10 (`release-3.4.10`). Er muss zum Bauen dort liegen.
