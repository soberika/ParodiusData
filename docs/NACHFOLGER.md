# Die SNES-Nachfolger: Gokujou und Jikkyou Oshaberi Parodius

Stand 26.12.2026. Untersuchung fuer ein gesammeltes Parodius, am Spiel ist nichts geaendert.
Adressen sind SNES-Adressen. `80:xxxx` und `00:xxxx` sind dieselbe Stelle.

## Welche Dateien

| Spiel | CRC32 | Aufbau |
|---|---|---|
| Gokujou Parodius (Japan) | 04EE98ED | LoROM, 2 MB, kein Zusatzchip, Pruefsumme stimmt |
| Jikkyou Oshaberi Parodius (Japan) | 177937AB | SA-1 (Map 23, Typ 35), 3 MB, 8 KB Speicher mit Batterie, Pruefsumme stimmt (letztes MB doppelt gezaehlt) |


## Probebau mit snesrecomp

Gebaut in einem Wegwerf-Ordner: Code mit `snesrecomp.exe build`, dazu CMakeLists und `src/*.c` von hier (ohne Mods), `rom_identity.txt` angepasst.
Fast alles laeuft dabei noch im Interpreter (Gokujou 45, Jikkyou 12 uebersetzte Varianten), trotzdem 200 bis 440 Bilder je Sekunde.

- Gokujou: Titel, Figurenwahl, Level, ohne Aenderung. Mit unserem `nested-nmi.patch`, ohne ihn nicht probiert.
- Jikkyou: bleibt ohne Weiteres schwarz. Es wartet bei 80:F5CF auf den Tonchip. Mit `SNESRECOMP_APU_MASTER_CLOCK=1` laeuft es bis ins Level (im Code: `RtlApuUseMasterClock`).
- Jikkyou blendet gleich beim Start die ROM um (`$2220`-`$2223` = 80 82 80 81): 80-9F = 1. MB, A0-BF = 2. MB, 20-3F = 3. MB. snesrecomp nimmt fest
  80-BF = ab 2 MB an (`rom_offset` in `recompiler/snes65816.py`, ebenso `recompiler-rs/src/rom.rs`). Falsch uebersetzte Stellen faengt der Interpreter ab.
  Fuer uebersetzten Code muss das korrigiert werden.
- `probe_rom.py` liest den Kopf bei SA-1 an der falschen Stelle und meldet deshalb "unknown".
- Nicht geprueft: Ton (lief stumm), spaetere Level, Bosse, zwei Spieler, laengeres Spielen.

## Was gleich ist

Landschaft: Format aus LEVEL.md, auch die Speicherstellen in Bank 7F (B000, 9000, BF00, F000, D000, FF00).
Geprueft an je drei Leveln am Levelanfang: berechnete Kacheln gegen den Bildspeicher, in ungestoerten Bildern 840 von 840 je Ebene.
In den Bildern mit Abweichungen wurde gerade ein- oder ausgeblendet oder neu geladen (nicht einzeln nachgesehen).

| | Parodius | Gokujou | Jikkyou |
|---|---|---|---|
| Levelnummer | `$8A` | `$90` | `$A0` |
| Scrollstelle vorn, hinten | `$1AA0`, `$1AC0` | gleich | nicht gesucht |
| Spiegeln der Bausteine | 03:F0AD | 02:B548 | 02:A580 (Befehl fuer Befehl gleich) |
| Entpacker | 00:A875 | 00:AD2E | 00:EF0C |
| Zeiger auf Gegnerlisten | 03:A651 | 06:8154, Listen in Bank 09 | 07:B820, Listen in Bank 08 |
| Gegner einsetzen | 04:8267 | 04:8696 | 05:8BFA |

Packformat: dieselben Codes und derselbe 1024-Byte-Ring. Neu ist nur Bit 15 im Laengenwort als Merker.
Levelnummer waehlen: `forcepoke 0090 0200` vor dem Start laedt Level 2, ebenso `00A0` bei Jikkyou. Jikkyou beginnt sein erstes Level mit Nummer 3.

## Was anders ist

- Gokujou: 14 Bytes je Eintrag. +0 Scrollstelle, +2 x, +4 y, +6 Objektplatz, +8 Typ oder Befehl (Bit 15), +10, +12 Zusatz.
- Jikkyou: 13 Bytes je Gegner, 8 Bytes je Befehl (Bit 15 im Wort +2). Felder sonst nicht nachgelesen.
- Einige Listen springen in der Scrollstelle zurueck, vermutlich mehrere Abschnitte je Level.
- Gegnertypen: Parodius 203, Gokujou 135 in den Listen, die sich sauber lesen liessen. Das Verhalten steckt im Code des jeweiligen Spiels.
- Von 778 laengeren Routinen aus Parodius finden sich 76 in Gokujou und 46 in Jikkyou fast unveraendert wieder. Mods muessen also neu angedockt werden.
