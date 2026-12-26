# Erfahrungen aus dem Parodius-Projekt

Stand 26.12.2026. Geschrieben, bevor der Level-Editor entstand.
Wer hier neu ist, liest diese Datei zuerst und die verlinkten Dateien bei Bedarf.


So sicher sind die Angaben:

- ohne Zusatz: im laufenden Spiel geprüft oder im jeweiligen Bericht so festgehalten
- **(gelesen)**: steht so im Spielcode, wurde aber nicht ausprobiert
- **(vermutet)**: Schlussfolgerung, vor dem Benutzen prüfen

Inhalt: [1 Kurzfassung](#1-kurzfassung) · [2 Aufbau](#2-aufbau) · [3 Mods](#3-wie-ein-mod-eingreift) · [4 Levelformat](#4-levelformat) ·
[5 Gegner](#5-gegner) · [6 Teile aus Gokujou](#6-teile-aus-gokujou) · [7 Lehren](#7-lehren-und-verworfene-wege) ·
[8 Level-Editor](#8-was-das-für-den-level-editor-heißt) · [9 Offenes](#9-offene-punkte) · [10 Wo steht was](#10-wo-steht-was)

## 1 Kurzfassung

- Parodius (Europe, SNES) läuft als Windows-Programm. Der Spielcode wird mit snesrecomp aus der eigenen ROM in C übersetzt.
- Es gibt drei Programme: Original, gemoddete Version und Story-Modus.
- Mods greifen an 12 festen Stellen ein. Das Original bleibt unverändert, automatische Tests prüfen das.
- Fertig sind: zwei Spieler gleichzeitig mit eigener Figur und Leiste, Autopilot, Pausemenü mit Levelauswahl, Aseprite-Grafik für Spieler 2,
  ein Stück Gokujou-Landschaft mit einem nachgebauten Gegner (Greifarm) und ein kleiner Story-Modus.
- **Wichtigste Erkenntnis für den Editor:** Landschaft und Gegnerliste liegen beim Spielen entpackt im Arbeitsspeicher. Beides ließ sich dort
  schon austauschen. Ein Editor muss die ROM also nicht ändern.
- **Größte Hürde:** Gegner brauchen ihre Grafik im Bildspeicher, und 179 der 203 Gegnertypen kommen nur in einem einzigen Level vor.

## 2 Aufbau

### Ordner

| Ort  | Inhalt |
|---|---|
| `ParodiusSNESRecomp/` | das eigentliche Projekt, Git-Repository |
| `tools/snesrecomp/` | fertiges Übersetzungsprogramm |
| `tools/snesrecomp-src/` | Quellcode des Frameworks, v0.4.6-alpha (Commit `22c01ef`), mit unserem Patch |

### Drei Programme

| Programm | Code | Spielstände |
|---|---|---|
| `ParodiusSNESRecomp.exe` | Original, dazu das Startmenü | `save...` |
| `ParodiusMod.exe` | plus `src/mod/` | `mod...` |
| `ParodiusStory.exe` | wie Mod, plus `src/mod/story.c` | `story...` |

Ein Editor als viertes Programm passt in dieses Muster: ein weiterer Aufruf von `parodius_program` in `CMakeLists.txt`, ein Name in `src/sibling.h`,
ein Eintrag in `src/start_menu.c` und `src/main.c`.

### Bauen und testen

```powershell
tools\regen.ps1          # C-Code aus der ROM erzeugen, nur nach Änderungen an Tabellen
tools\regen.ps1 -NurMod  # reicht nach einer neuen Andockstelle
.\build.cmd              # alle Programme bauen (Visual Studio Build Tools, CMake, Ninja)
python tests\run.py      # alles prüfen, rund eine halbe Minute
```

- Erzeugt und nie von Hand zu ändern: `src/gen/`, `src/gen-mod/`, `recomp-mod/`, `recomp/bank*.cfg`. Falsche Sprungtabellen werden in `tools/find_dispatch.py` korrigiert.
- Der Patch `patches/nested-nmi.patch` ist Pflicht: Das ganze Spiel läuft in der Bildunterbrechung (NMI) und wartet dort auf die nächste.
  Ohne ihn hängt es. Er ist die einzige Änderung am Framework. `framework_pins.txt` nennt die Version nicht, sie steht nur hier und im README.
- Neue C-Dateien in `CMakeLists.txt` unter `PARODIUS_MOD_SOURCES` eintragen.

### Ein Bild im Ablauf

1. `before_run_frame` (`src/main.c`): Eingaben, Menüs, Autopilot.
2. Das Spiel rechnet ein Bild. Dabei laufen die Andockstellen.
3. `GameDrawPpuFrame` (`src/game_rtl.c`): Farben und Zusatzbilder einsetzen, zeichnen, wieder zurücksetzen.
4. Danach malen Mods in das fertige Bild (256 x 224 Punkte, BGRX). So entstehen Pausemenü und zweite Leiste.

## 3 Wie ein Mod eingreift

Anleitung: [MODS.md](MODS.md). Schnittstelle: `src/mod/mod_api.h`. Liste der Stellen: `src/mod/mod_points.def`.

Für einen Editor wichtig:

| Stelle | Adresse | Wozu |
|---|---|---|
| `level_draw` | 03:F11F | vor dem ersten Bild der Landschaft: hier wird sie ausgetauscht |
| `enemies_update` | 04:8000 | einmal je Bild vor allen Gegnern: Gegnerliste ändern, Eigenes einsetzen |
| `object_update` | 04:83B6 | Verhalten eines Gegners ersetzen (`MOD_SKIP`) |
| `object_hits` | 04:8CDE | Treffer je Gegner |
| `sprites_build` | 00:9B6C | Sprite-Liste entsteht |
| `pause_check` | 00:B13F | einmal je Bild, Levelsprünge |

Regeln, die Zeit gekostet haben:

- Eine Stelle muss eine Routine sein, die das Spiel mit JSR oder JSL aufruft. „Nach der Routine“ gibt es nicht. Stattdessen die nächste Stelle nehmen
  oder `mod_run_original` aufrufen und `MOD_SKIP` liefern.
- **Der Zufall hängt an der übrigen Rechenzeit je Bild** (`$8E`). Schon der Interpreter statt des übersetzten Codes gibt andere Zufallszahlen.
  Zusätzliche Arbeit eines Mods darf dem Spiel deshalb keine Zeit anrechnen (`charge = false`), sonst springt auch die Punktezeile.
- Was sich ein Mod merkt, gehört in den Spielspeicher oder in `mods_state`. Sonst stimmen Spielstände und Zurückspulen nicht.
  Ändert sich die Größe von `mods_state`, muss die Kennung `parodius-mod-state-v6` in `src/game_rtl.c` hoch, alte Spielstände laden dann nicht mehr.
- Ein Trick ohne neues Spielstandformat: eine Marke in einer Lücke des Spielspeichers. Das Gast-Level benutzt 7F:BFF0.
- Zusätzliche Bilder zeichnet `PpuSetExtraObjects`. Das kostet weder Bildspeicher noch Farben des Spiels und umgeht die Grenze von 128 Sprites.
  Pro Bild gibt es nur eine gemeinsame Liste, sie wird in `two_players_view.c` zusammengestellt.
- In `mods.c` ist Platz für 8 Mods, 5 sind belegt. Die Reihenfolge dort zählt.

## 4 Levelformat

Ausführlich in [LEVEL.md](LEVEL.md). Werkzeug: `python tools/level_data.py liste|karte|pruefen 1`.

`$8A` ist das Level (0 bis 11, 11 = Lollipop), `$8C` der Rücksetzpunkt, `$1AA0` die Scrollstelle in Punkten seit Levelanfang.

### Landschaft

Reihenfolge der Bildschirme → Bildschirm (8 x 8 Bausteine) → Baustein (4 x 4 Kacheln, 32 x 32 Punkte) → Kachel (8 x 8 Punkte).

| Im Speicher | vorn | hinten | Platz |
|---|---|---|---|
| Reihenfolge, 1 Byte je 256 Punkte | 7F:BF00 | 7F:FF00 | längstes Level: 42 |
| Bildschirme, 64 Bytes | 7F:B000 | 7F:F000 | 60, Nummer 0 ist leer |
| Bausteine, 32 Bytes | 7F:9000 | 7F:D000 | 256, `FFnn` in der ROM = Spiegelbild |
| Wände, 1 Byte je Kachel | 7E:4C00 | keine | 1024 |

- Wandwerte: 0, 6, 9 frei. 1, 7, 11 untere Hälfte fest. 2, 8, 12 obere Hälfte fest. Alles andere ganz fest (aus `wall_at` in `autopilot.c`).
- Die Wand hängt an der Kachel. Wer Landschaft malt, malt die Wände also gleich mit. Im Gast-Level funktioniert das.
- Kacheln für die Landschaft liegen im Bildspeicher bei 4000 bis 9FFF (in Bytes). Unterwegs wird nachgeladen.

### Gegnerliste

Das Spiel liest die Liste beim Levelstart aus der ROM und legt sie in sechs Tabellen ab, je ein Wort pro Eintrag, Platz für 335 und die Endmarke:

| Tabelle | Inhalt |
|---|---|
| 7E:F000 | Scrollstelle, `FFFF` = Ende der Liste |
| 7E:F2A0 | Typ. Ab `8000`: Befehl |
| 7E:F540, 7E:F7E0 | x, y als Bildposition |
| 7E:FA80 | welcher Bereich der Gegnerplätze (0 oder 2) |
| 7E:FD20 | Zusatz, landet beim Gegner in `+4E`. Bei Befehlen der Wert. Bei ungeradem Typ die Adresse des festen Platzes |

`$1B62` ist die Nummer des nächsten Eintrags. In jedem Bild werden alle Einträge abgearbeitet, deren Scrollstelle überschritten ist (04:8267).
Daraus folgt **(gelesen)**:

- **Die Liste muss nach Scrollstelle sortiert sein.** Das Spiel hält beim ersten Eintrag an, der noch nicht dran ist.
- Ist kein Gegnerplatz frei, fällt der Gegner ohne Meldung weg.
- Beim Start an einem Rücksetzpunkt überspringt das Spiel alle früheren Einträge, auch die Befehle (04:8242).
- Das Einlesen dauert mehrere Bilder (32 Einträge je Bild). Fertig ist es, wenn `$1B6A` auf `FFFF` steht.
- Im 15. Bild (`$1B6E` = `0F`) sucht das Spiel den ersten Eintrag ab der Startstelle, danach läuft die Liste.

Befehle steuern Farben, Musik, Nachladen und Scrollen. Von 36 benutzten sind nur wenige verstanden: `8004` tut nichts und eignet sich zum Abschalten eines Eintrags,
`8038` startet eine Ladeliste, `800C` schreibt seinen Wert nach `$B0`. Ein Editor sollte unbekannte Befehle anzeigen, aber nicht löschen oder verschieben.

### Größe der Level

Mit dem Werkzeug aus der ROM gezählt. Bausteine und Bildschirme: höchste belegte Nummer, vorn/hinten. Der Rest bis zur Grenze ist Platz für Eigenes.

| Level | Ende bei Scroll | Bildschirme | Bausteine | Einträge von 335 |
|---|---|---|---|---|
| 1 | 4352 | 17/10 | 133/77 | 167 |
| 2 | 4608 | 13/20 | 203/255 | 202 |
| 3 | 5632 | 15/24 | 141/116 | 227 |
| 4 | 4864 | 15/9 | 209/184 | 229 |
| 5 | 2304 | 4/19 | 109/49 | 87 |
| 6 | 6144 | 18/19 | 179/49 | 335 |
| 7 | 4864 | 8/5 | 89/69 | 137 |
| 8 | 5376 | 18/31 | 169/22 | 256 |
| 9 | 3072 | 10/3 | 130/17 | 187 |
| 10 | 5888 | 17/11 | 226/73 | 221 |
| 11 | 4640 | 17/3 | 254/35 | 283 |
| 12 Lollipop | 9728 | 18/8 | 162/72 | 285 |

Level 6 ist bei den Gegnern voll. Eine Dreiergruppe zählt hier als drei Einträge.

## 5 Gegner

### So sitzt ein Gegner im Speicher

36 Plätze zu je `$50` Bytes ab `$0D60`, gemeinsam für Gegner, ihre Schüsse, Glocken und Kapseln. Bis zu 34 waren gleichzeitig belegt.

| Feld | Inhalt | Feld | Inhalt |
|---|---|---|---|
| `+08`, `+0C` | x, y | `+20` | Sperrzeit nach einem Treffer |
| `+0E` | Merkmale (Bit 15: belegt) | `+48` | Art der Explosion |
| `+10` | Typ | `+4A` | Treffer, die er aushält |
| `+12`, `+14` | halbe Breite, halbe Höhe | `+4E` | Zusatz aus der Liste |
| `+16` | Zustand, wählt die Routine | | |

Startwerte je Typ stehen in der ROM in Bank 02 **(gelesen, 04:8267 ff.)**: Merkmale `C42F`, halbe Höhe `B4DB`, halbe Breite `B4DC`, Treffer `B9F7`, Sperrzeit `B9F8`,
Explosion `BC85`, jeweils plus Typ. Damit könnte ein Editor Größe und Stärke anzeigen. Das Verhalten eines Typs beginnt bei der Liste
in `A37E` + Typ, die Bank steht in `A60C` + Typ / 2.

### Welche Typen es gibt

203 Typen stehen in den Gegnerlisten. **Was sie sind, ist nicht aufgeschrieben**, das ist die erste Lücke, die ein Editor braucht.

- 24 Typen kommen in mehreren Leveln vor: 40, 46, 50, 52, 54, 56, 58, 5C, 60, 62, 64, 66, 68, 6A, 6C, 6E, AA, B2, B4, B6, BA, DC, DE, 182.
  Sie sind die besten Kandidaten für den ersten Baukasten. Dass ihre Grafik überall passt, ist **vermutet**.
- AA, B2, B4 und B6 sind Sonderfälle: Sie malen in die Landschaft und brauchen deren Kacheln.
- Bei 46, 54 und anderen zählt der Zusatz hoch (0, 1, 2 ...). Er hat je Typ eine eigene Bedeutung, die noch niemand nachgelesen hat.
- 179 Typen gehören zu genau einem Level. Viele davon sind vermutlich Bosse, Zwischenbosse und Kulissen.

### Grenzen

- Bildspeicher: Die Grafik eines Gegners wird je Abschnitt geladen. In einem fremden Abschnitt kann er falsch aussehen. Ob dabei auch etwas abstürzen kann, ist ungeprüft.
- Höchstens 128 Sprites im Bild. Allein gemessen 77, zu zweit an vollen Stellen 115. Das Flackern in einer Zeile ist abgeschaltet (`NoSpriteLimits = 1`).
- Gegner zielen nur auf Spieler 1.

## 6 Teile aus Gokujou

Einzelheiten: [GAST_LEVEL.md](GAST_LEVEL.md), [NACHFOLGER.md](NACHFOLGER.md).

- **Landschaft lässt sich fast direkt übernehmen.** Aufbau, Speicherstellen und Packformat sind gleich, nur die Kacheln liegen manchmal nach Farbebenen sortiert.
- **Gegner muss man einzeln nachbauen.** Der Greifarm zeigt den Weg: Verhalten lesen, Werte und Bilder mit einem Werkzeug aus der ROM holen, Ablauf in C schreiben,
  Bild für Bild vergleichen. An 154 Stellen waren 148 gleich. Er dauerte etwa eine Viertelstunde, grob 120 Arten gibt es.
- **Nachgebaute Gegner sind für den Editor bequemer als die eingebauten.** Sie bringen Bilder und Farben selbst mit und brauchen keinen Bildspeicher.
  Weil sie einen normalen Gegnerplatz belegen, macht das Spiel Treffer, Punkte, Ton, Explosion und zweiten Spieler von selbst.
- Dafür leiht sich der Greifarm Typnummern aus späteren Leveln (104 und E4) und erkennt sich an einer Marke in `+4C`. Für viele neue Gegner braucht es eine saubere Nummernliste.
- Das Dateiformat `PGL1` (`tools/guest_level.py`, `src/mod/guest_level.c`) ist ein erstes Levelpaket: eine Liste aus Art, Scrollstelle, Ziel und Daten.
  Es kann aber nur ein einziges Level, und die Stelle für das Ende (3040) steht fest im Code.
- Jikkyou Oshaberi Parodius lief im Probebau auch, braucht aber den Zusatzchip SA-1 und mehr Vorarbeit. Von dort ist noch nichts übernommen.

## 7 Lehren und verworfene Wege

### Was sich bewährt hat

- **Das Spiel selbst arbeiten lassen.** Zweiter Spieler, Levelsprung, Gast-Level und Greifarm benutzen alle die Routinen des Spiels und tauschen nur Daten.
  Der Levelsprung nimmt zum Beispiel den Weg nach einem verlorenen Leben (00:B041).
- **Erst im Speicher ausprobieren, dann bauen.** Mit `poke` und `dump` in einem Testablauf sieht man in Minuten, ob eine Idee trägt.
- **Ablauf festhalten und vergleichen.** Die 20 festen Abläufe haben jede ungewollte Änderung am Original gezeigt.
- **Autopiloten als Tester.** Zwei Autopiloten haben alle 11 Level geflogen und Fehler gefunden, die feste Eingaben nicht zeigen. Es gibt sie nur im Zwei-Spieler-Modus.

### Was wir verworfen haben

| Weg | Warum nicht |
|---|---|
| Eigene Engine von null | Steuerung, Waffen, Treffer und rund 200 Gegnertypen müssten neu entstehen |
| Zwischen den Spielen umschalten | Ziel ist ein einziges Spiel. Der alte Plan dazu ist überholt |
| 525 Zugriffe auf den Spieler einzeln umbauen | Daten tauschen und dieselbe Routine zweimal laufen lassen reicht |
| Geänderte Listen in die ROM schreiben | Zwischen den Listen ist kein Platz, der Arbeitsspeicher geht einfacher |
| Glättungsfilter und berechnete feinere Pixel | gefielen nicht, siehe [REMASTER.md](REMASTER.md) |
| Drei frühere Regeln für den Tod zu zweit | ersetzt durch das Retten in der Blase |

### Stolpersteine

- **Echte Controller wirken auch im Hintergrund.** Wer nebenbei spielt, verfälscht Testläufe. Immer `NO_REAL_PADS` aus `tests/run.py` setzen.
- **Testprogramme nie direkt in `build/` starten.** Das hat schon einmal den gemerkten ROM-Pfad überschrieben. `tests/run.py` nutzt einen Wegwerf-Ordner.
- **Läuft das Spiel, lässt sich die exe nicht ersetzen.** Nicht beenden, sondern umbenennen (`….laeuft-noch.exe`) oder in einem eigenen Ordner bauen und mit `--build` testen.
- **Kein Ton:** Windows schickt ihn gern an den PS5-Controller. Das Spiel umgeht das (`src/sound_output.c`).
- **Schwarzes Bild:** OpenGL zeigt auf dem Entwicklungs-PC nichts. In `build/config.ini` steht deshalb `Renderer = direct3d11`. Wer `build/` löscht, muss das neu setzen.
- **Künstlich erzwungene Zustände** lassen auch das Original einfrieren. Fehler erst mit normalen Eingaben bestätigen.

### Testwerkzeug in Kurzform

Das Spiel spielt mit `--script datei` feste Eingaben ab. Befehle: `wait`, `press`, `poke`, `pokefor`, `forcepoke`, `until`, `savestate`, `loadstate`, `turbo`, `dump`, `quit`.
Die volle Liste steht in `tools/snesrecomp-src/runner/src/desktop/host_main.c` über `LoadScript`. Am einfachsten ruft man `play()` aus `tests/run.py` auf.

| Variable | Wirkung |
|---|---|
| `SNESRECOMP_NO_LAUNCHER=1` | ohne Startmenü |
| `SDL_VIDEODRIVER=dummy`, `SDL_AUDIODRIVER=dummy` | unsichtbar und stumm |
| `SNESRECOMP_DUMP_DIR` | Ordner für Speicherabbilder |
| `PARODIUS_AUTOPILOT=1` oder `2` | Computer fliegt Spieler 2 oder beide |
| `PARODIUS_MOD_LOG=1` | Ereignisse mitschreiben |
| `PARODIUS_GAST_LEVEL`, `PARODIUS_PAD_SCRIPT` | andere Leveldatei, simulierte Controller |

Nützliche Speicherstellen: `$96` = 1 unverwundbar, `$70` Ablauf (7 fliegt, 8 Level geschafft, 9 nach Tod), `$6A` Pause, `$98` und `$9A` Leben.

Spielcode lesen, aus `ParodiusSNESRecomp` heraus:

```powershell
python tools\disasm.py "<eigene ROM>" ..\tools\snesrecomp\snesrecomp-cli-windows-x86_64\_internal dis 04:8267 60
```

Mit `refs 1B62` statt `dis` findet man alle Zugriffe auf eine Speicherstelle, mit `calls 04:8267` die Aufrufer.

## 8 Was das für den Level-Editor heißt

Vorschlag vom Mittag des 26.12.2026. Der Editor für Level 1 ist inzwischen gebaut, siehe [FUSION_MAKER.md](FUSION_MAKER.md).

### Schon da

| Der Editor braucht | Vorhanden |
|---|---|
| Level lesen | `tools/level_data.py` für alle 12 Level, mit dem laufenden Spiel verglichen nur Level 1 |
| Karte mit Gegnern zeigen | `level_data.py karte`, die Farben und Kacheln stammen aus einem unsichtbaren Durchflug |
| Eigene Landschaft einsetzen | `guest_level.c` |
| Gegner versetzen | im Speicher ausprobiert (7E:F7E0) |
| Eigene Gegner einsetzen | `guest_claw.c` |
| Test starten, allein, zu zweit, mit Autopilot | Levelsprung in `level_select.c` |
| Level aneinanderreihen | `story.c` |
| Maus und Menü im Spielbild | `pause_menu.c` |

### Noch zu bauen oder zu klären

1. **Eigene Gegnerliste einsetzen.** Gedacht: die sechs Tabellen ab 7E:F000 überschreiben, wenn das Einlesen fertig ist (`$1B6A` = `FFFF`)
   und bevor `$1B6E` auf `0F` steht. Dann sucht das Spiel seinen Startpunkt selbst. Beim Tausch im laufenden Level muss man `$1B62` selbst setzen.
   Bisher wurden nur einzelne Einträge geändert, nie eine ganze Liste.
2. **Katalog der Gegnertypen:** Bild, Name, Bedeutung des Zusatzes, nötige Grafik. Beginnen mit den 24 mehrfach benutzten.
3. **Grafik-Regel:** Welcher Typ funktioniert in welchem Abschnitt? Dazu jeden Typ unsichtbar in Level 1 einsetzen und Bild und Absturz prüfen.
   Dieser Versuch entscheidet, ob der Editor nur warnt oder ob wir Gegner über `PpuSetExtraObjects` selbst zeichnen.
4. **Ab beliebiger Stelle testen.** Bisher geht nur der Levelanfang. Wege: zum nächsten Rücksetzpunkt springen und schnell vorspulen, oder beim Bauen Spielstände anlegen.
5. **Ende eines eigenen Levels.** Die Stelle steht in der ROM (03:A493), danach kommt meist der Boss. Das Gast-Level umgeht das und springt vorher weiter.
6. **Mehrere Level gleichzeitig verwalten.** Marke, Datei und Ende sind im Gast-Level nur für eines ausgelegt.
7. **Bosse und Musik.** Beides ist nicht untersucht. Bosse haben feste Plätze und eigene Abläufe.

### Levelpaket

Eigene Level sollten als Textdatei gespeichert werden (zum Beispiel JSON): Grundlevel, Liste der Gegner, Reihenfolge der Bildschirme, eigene Bildschirme, Ende, Musik.
Bezieht sich die Datei nur auf Nummern im Spiel, enthält sie keine Originaldaten und kann ins Repository oder zu anderen. Ganze Bildschirme aus dem Original gehören nicht hinein.

### Reihenfolge

1. Gegnertypen katalogisieren und den Versuch aus Punkt 3 machen.
2. Level 1 öffnen, Gegner verschieben, löschen, setzen, testen.
3. Landschaft: zuerst ganze Bildschirme neu anordnen, dann einzelne Bausteine.
4. Gokujou-Teile, eigene Level in der Story, danach Bosse.

## 9 Offene Punkte

**Spiel**

- Läuft mit 60 statt 50 Bildern pro Sekunde, also etwa 20 % schneller als die europäische Fassung. Nie mit einem Emulator oder echten Gerät verglichen.
- Tests decken die meisten Bosse und den Abspann nicht fest ab. Level 1 mit seinen Bossen läuft im Story-Test mit.

**Zwei Spieler**, aus den bisherigen Berichten. Eine spätere Behebung ist nirgends vermerkt, neu geprüft wurde es nicht:

- Der Autopilot hängt in Level 3 an einer Wand fest, ähnlich in Level 2 und 11.
- Nach dem Rücksetzpunkt steht „PLAYER ONE START“, obwohl beide starten.
- Der Schutz nach dem Retten endet nach gut zwei Sekunden, an engen Stellen ist man sofort wieder getroffen.
- Nach dem letzten Level bekommt Spieler 2 laut Code die Ausrüstung von Spieler 1.
- Mit zwei echten Controllern hat noch niemand eine Bestätigung gegeben.

**Gokujou-Stück**

- 12 von 14 Gegnerarten, Musik und der Schluss ab 3040 fehlen. Das Blau ist eine Stufe zu hell.

## 10 Wo steht was

| Datei | Inhalt |
|---|---|
| [MODS.md](MODS.md) | Mods, Andockstellen, Pausemenü, Aseprite, Tests |
| [LEVEL.md](LEVEL.md) | Levelformat im Einzelnen |
| [GRAFIKEN.md](GRAFIKEN.md) | Packformat, Ladelisten, alle 817 Blöcke |
| [ZWEI_SPIELER.md](ZWEI_SPIELER.md) | Zwei-Spieler-Modus, Spielerdaten, Regeln |
| [GAST_LEVEL.md](GAST_LEVEL.md) | Gokujou-Landschaft und Greifarme |
| [NACHFOLGER.md](NACHFOLGER.md) | Vergleich mit Gokujou und Jikkyou |
| [STORY.md](STORY.md) | Story-Modus |
| [REMASTER.md](REMASTER.md) | zurückgestellte Remaster-Idee |
