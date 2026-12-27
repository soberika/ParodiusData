# Parodius Portable als PC-Programm

Stand 26.12.2026. Kein Emulator: Der Code des Spiels
wird mit [psprecomp](https://github.com/sp00nznet/psprecomp) v0.6.0 nach C übersetzt und dann gebaut.

## Tasten

| PSP | Xbox-Controller | PlayStation-Controller | Tastatur |
|---|---|---|---|
| Steuerkreuz | Steuerkreuz oder linker Stick | Steuerkreuz oder linker Stick | Pfeile |
| Kreis, **bestätigt im Hauptmenü** | **B** | **Kreis** | X |
| Kreuz, zurück im Hauptmenü | A | Kreuz | Z |
| Quadrat | X | Quadrat | A |
| Dreieck | Y | Dreieck | S |
| L / R | LB / RB, auch LT / RT | L1 / R1, auch L2 / R2 | Q / W |
| Start | Menu | Options | Enter |
| Select | View | Create (PS4: Share) | Rücktaste |

Im Hauptmenü wählt links/rechts das Spiel. Im Titelmenü von Jikkyou bestätigt Start, in den Menüs danach Kreis.
Tastatur und Controller gehen gleichzeitig, der Controller darf auch später eingesteckt werden. Beide wirken nur,
wenn das Spielfenster vorn ist. Spielstände liegen in `speicher/`.

## Aufbau

| Pfad | Inhalt |
|---|---|
| `psprecomp/` | Werkzeug, Quelltext v0.6.0 mit eigenen Änderungen, nicht in diesem Git-Repository |
| `psprecomp.patch` | die eigenen Änderungen daran, nach jeder Änderung neu: `git -C psprecomp diff --binary --output=../psprecomp.patch` |
| `uebersetzen.py` | übersetzt BOOT.BIN und die sechs MWo3-Teile nach `gen/` |
| `host/` | eigenes Startprogramm und fehlende PSP-Funktionen, `controller.c` liest die Controller über SDL3 |
| `musik.py` | wandelt die ATRAC3+-Musik mit einem ffmpeg nach `musik/` um (3,6 GB) |
| `bauen.cmd` | baut `bau/ParodiusPortable.exe` |
| `viele.ps1`, `blatt.py` | stumme Testläufe mit vorgegebenen Tasten und Übersichtsbild, der Controller ist dabei aus |
| `host/controller_test.c` | prüft die Controller-Belegung ohne Gerät: `bauen.cmd --target controller_test`, dann `bau\controller_test.exe` |

`spiel/`, `gen/` und `musik/` sind Spieldaten oder daraus gemacht und nicht Teil dieser Sammlung.

## Neu aufsetzen

`psprecomp` holen und die Änderungen einspielen (Commit `14749c1` = v0.6.0):

    git clone https://github.com/sp00nznet/psprecomp
    git -C psprecomp checkout 14749c1
    git -C psprecomp apply ../psprecomp.patch

Für die Controller braucht der Bau den Quelltext von SDL3 (3.4.10) in `../ParodiusEngine/fremd/SDL3`.
Liegt er woanders, einmal `cmake -S . -B bau -DSDL_ORDNER=<Pfad>` angeben.

## Was geprüft ist

Alle fünf Spiele kommen in kurzen automatischen Tests bis in ein Level, mit Musik. Nicht getestet: längeres Spielen,
Speichern und Laden und wie der Ton klingt. Die Controller-Belegung ist nur mit einem Testprogramm ohne Gerät geprüft.

## Gut zu wissen

- Die sechs Teile liegen alle an `08A8D700`. `paro_teil_pruefen()` meldet nach dem Laden den passenden Code an.
- Eigene Korrekturen an psprecomp: Startwerte neuer Threads, `sceKernelGetThreadExitStatus`, `$k0`,
  Mischen mit doppeltem Alpha, Farbtest, Suche nur im Codebereich.
- Der Test `scheduler` von psprecomp wackelt unter Last, auch ohne die Änderungen. Allein läuft er durch.
- Schleifenpunkte in den Musikdateien werden nicht beachtet, ein Stück beginnt immer von vorn.
- Sexy Parodius liest im Level manchmal von Adressen um `1F2`. In einem von mehreren Läufen waren danach kurz
  zerstörte Figuren zu sehen (grüner Block, schwarzer Kasten). Ursache noch nicht untersucht.
- Jikkyou: Beim Wechsel vom Menü zurück zum Titel war einmal ein Bild lang Grafikmüll zu sehen. Ursache nicht untersucht.
