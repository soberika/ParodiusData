# Parodius Portable als PC-Programm

Stand 26.12.2026. Kein Emulator: Der Code des Spiels
wird mit [psprecomp](https://github.com/sp00nznet/psprecomp) v0.6.0 nach C übersetzt und dann gebaut.

## Tasten

Pfeile = Steuerkreuz, X = Kreis (bestätigt im Hauptmenü), Z = Kreuz, A = Quadrat, S = Dreieck, Q/W = L/R,
Enter = Start, Rücktaste = Select. Im Hauptmenü wählt links/rechts das Spiel. Im Titelmenü von Jikkyou
bestätigt Enter, in den Menüs danach X. Xbox-Controller gehen nach demselben Muster. Spielstände liegen in `speicher/`.

## Aufbau

| Pfad | Inhalt |
|---|---|
| `psprecomp/` | Werkzeug, Quelltext v0.6.0 mit eigenen Änderungen (`git diff` zeigt sie) |
| `uebersetzen.py` | übersetzt BOOT.BIN und die sechs MWo3-Teile nach `gen/` |
| `host/` | eigenes Startprogramm und fehlende PSP-Funktionen |
| `musik.py` | wandelt die ATRAC3+-Musik mit einem ffmpeg nach `musik/` um (3,6 GB) |
| `bauen.cmd` | baut `bau/ParodiusPortable.exe` |
| `viele.ps1`, `blatt.py` | stumme Testläufe mit vorgegebenen Tasten und Übersichtsbild |

`spiel/`, `gen/` und `musik/` sind Spieldaten oder daraus gemacht und nicht Teil dieser Sammlung.

## Was geprüft ist

Alle fünf Spiele kommen in kurzen automatischen Tests bis in ein Level, mit Musik. Nicht getestet: längeres Spielen,
Speichern und Laden, Controller und wie der Ton klingt.

## Gut zu wissen

- Die sechs Teile liegen alle an `08A8D700`. `paro_teil_pruefen()` meldet nach dem Laden den passenden Code an.
- Eigene Korrekturen an psprecomp: Startwerte neuer Threads, `sceKernelGetThreadExitStatus`, `$k0`,
  Mischen mit doppeltem Alpha, Farbtest, Suche nur im Codebereich.
- Der Test `scheduler` von psprecomp wackelt unter Last, auch ohne die Änderungen. Allein läuft er durch.
- Schleifenpunkte in den Musikdateien werden nicht beachtet, ein Stück beginnt immer von vorn.
- Sexy Parodius liest im Level manchmal von Adressen um `1F2`. In einem von mehreren Läufen waren danach kurz
  zerstörte Figuren zu sehen (grüner Block, schwarzer Kasten). Ursache noch nicht untersucht.
- Jikkyou: Beim Wechsel vom Menü zurück zum Titel war einmal ein Bild lang Grafikmüll zu sehen. Ursache nicht untersucht.
