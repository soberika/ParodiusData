# Eigene Parodius-Engine klein anfangen, Originale gezielt studieren

**Deine Idee stimmt im Kern, nur die Reihenfolge würde ich ändern.** Eine eigene Engine (das Grundprogramm, das Figuren, Treffer und Levelablauf steuert) mit Level-Editor ist der richtige Weg, wenn Inhalte aus mehreren Spielen frei zusammenkommen sollen. Auch das Studium der Originale ist nötig. Nicht nötig ist es, vorher alle Fassungen vollständig zu dekompilieren. Das dauerte bei vergleichbaren Projekten Jahre, und danach hättest du noch keine gemeinsame Engine. Ich empfehle, zuerst einen kleinen Ausschnitt aus Level 1 in einer eigenen Engine nachzubauen und ihn automatisch mit dem Original zu vergleichen. Danach entscheidest du, ob es weitergeht.

## „Dekompiliert“ kann drei verschiedene Dinge heißen

**Automatisch übersetzt:** Ein Programm wandelt das Spiel in Code um, der auf dem PC läuft. Das hast du beim SNES-Parodius schon. Der Code umfasst rund 743.000 Zeilen und ahmt nur den alten Prozessor nach, er erklärt also keinen Gegner. Als Vergleichsspiel ist er trotzdem sehr wertvoll.

**Gezielt studiert:** Man liest nur die Teile, die man braucht, baut sie neu und vergleicht das Ergebnis Bild für Bild mit dem Original. So entstand der Zelda-Nachbau [zelda3](https://github.com/snesrev/zelda3), der sich auf eine vorhandene Analyse stützte. Näher an deinem Ziel ist [Axelay Native](https://github.com/joehonko/axelay-native). Dieses Konami-Ballerspiel vom SNES wurde mit KI-Hilfe neu geschrieben, ist laut Projekt vom Start bis zum Abspann spielbar und lädt die Daten aus der eigenen Spielkopie.

**Vollständig lesbar dekompiliert:** Man stellt den gesamten Programmcode verständlich wieder her. Bei [Metal Gear Solid](https://github.com/FoxdieTeam/mgs_reversing) sind nach sieben Jahren und mit 38 Beteiligten noch einzelne Teile offen. Die Touhou-Ballerspiele von [ReC98](https://rec98.nmlgc.net/) standen nach zwölf Jahren bei 64 %, dann hörte der Entwickler auf. KI beschleunigt das deutlich: Ein N64-Spiel war in [84 Tagen](https://blog.chrislewis.au/decompiling-a-nintendo-64-game-in-84-days/) dekompiliert. Der Autor hatte aber fast zwei Jahre Erfahrung und betont, dass solcher Code noch nicht verstanden ist.

## Vier Wege im Vergleich

Die Bewertung ist meine Schlussfolgerung aus den Vorbildern.

| Weg | Vorteil | Nachteil |
|---|---|---|
| Original weiter modden | Schnell, echtes Spielgefühl | Grenzen des SNES-Spiels bleiben |
| Erst alles dekompilieren | Genauestes Wissen | Jahre Arbeit, noch keine Engine |
| Engine ohne Studium | Schneller Start | Fühlt sich kaum wie Parodius an |
| **Engine plus gezieltes Studium** | Freies Mischen, prüfbar | Grundlagen müssen neu gebaut werden |

Für den letzten Weg spricht auch der [Mega Man Maker](https://www.shacknews.com/article/100605/mega-makers-creator-on-building-your-own-mega-man-levels). Dort entstand zuerst die Engine und dann der Editor. Die erste Fassung enthielt bewusst nur einen Teil der Spiele. Ein fertiges Ballerspiel, das mehrere Originale so vereint, habe ich nicht gefunden.

## Die fünf echten Shooter: Was es gibt

| Spiel | Beste Fassung zum Studieren | Öffentlich bekannt |
|---|---|---|
| Parodius (1988) | MSX | [Vollständig zerlegt](https://github.com/antxiko/Parodius-disassembly), 40 % der Befehle kommentiert, alle Karten |
| Parodius Da! (1990) | SNES | [Öffentliches Projekt](https://github.com/parodius-project/parodius-da-recomp) ist nur ein Gerüst |
| Gokujou (1994) | SNES | Kaum etwas; ein [Arcade-Patch](https://github.com/alamone/gokuparo-mod) |
| Jikkyou Oshaberi (1995) | SNES | [Läuft übersetzt](https://github.com/parodius-project/parodius-recomp), mit technischen Notizen |
| Sexy Parodius (1996) | PlayStation | [Übersetzung](https://github.com/NJH-1001/SexyParoRecomp) zeigt Titel und Demo |

Einen fertigen Level-Editor für ein Parodius-Spiel habe ich nicht gefunden.

Die Spiele sind innen verwandt, aber nicht gleich. Alle drei SNES-Spiele speichern die Landschaft im selben Format. Ihre Gegnerlisten folgen demselben Prinzip: An einer bestimmten Stelle im Level erscheint ein bestimmter Gegner. Auch in vier der fünf PSP-Spiele fanden wir solche Listen, allerdings nur in den Dateien und nicht im laufenden Spiel geprüft. Eine gemeinsame Levelform ist deshalb realistisch (Schlussfolgerung). Das Verhalten der Gegner steckt dagegen im Programmcode und muss einzeln nachgebaut werden.

## Der frühere Einwand gilt noch, aber nicht für den kleinen Anfang

Das Projekt hat eine Engine von null schon einmal verworfen. Steuerung, Waffen, Treffer und rund 200 Gegnertypen müssten neu entstehen. **Für einen vollständigen Nachbau stimmt das weiterhin.** Ein eigenes Spiel braucht aber nicht alle Typen. Nach unserer eigenen Zählung machen die 24 mehrfach verwendeten SNES-Typen 52 % aller platzierten Gegner aus. Einige davon sind Sonderfälle.

Steuerung, Waffen, Treffer und Ton bleiben echte Arbeit. Der nachgebaute Greifarm aus Gokujou entstand laut Projektnotiz in etwa einer Viertelstunde. Er schießt und zielt aber nicht und nutzt Treffer, Punkte und Ton des Originals. Daraus lässt sich keine Gesamtzeit ableiten.

## Mein Vorschlag: fünf Stufen mit einem Haltepunkt

**Stufe 1: Den jetzigen Editor fertig machen.** Er entsteht gerade für Level 1 auf Basis des Mods. *Prüfung:* Du verschiebst Gegner, speicherst, testest und findest alles richtig wieder.

**Stufe 2: Der erste kleine Meilenstein.** Die eigene Engine zeigt einen kurzen Abschnitt aus Level 1 mit Schiff, einfachem Schuss und einem Gegnertyp. Geeignet ist das Küken, der häufigste Typ. Technisch rate ich zu C mit SDL3, einem kostenlosen Baukasten für Fenster, Bild und Eingabe, denn der Editor nutzt ihn schon. *Prüfung:* Bei gleicher Eingabe stimmen Positionen und Treffer Bild für Bild mit dem übersetzten Original überein. Vorher sollte dieses selbst kurz mit einem Emulator verglichen werden, denn das ist noch nie geschehen.

**Haltepunkt: Hier entscheidest du.** Weiter geht es, wenn der Vergleich klappt, sich das Spiel für dich richtig anfühlt und ein zweiter Gegnertyp deutlich leichter fällt als der erste. Sonst bleibst du beim Mod. Ist dir die genaue Nachbildung nicht wichtig, wäre die fertige Engine [Godot](https://github.com/godotengine/godot) einfacher.

**Stufe 3: Level 1 vollständig.** Dazu kommen Waffen, Glocken, die übrigen Gegner, Boss, Ton und zwei Spieler. *Prüfung:* Level 1 ist allein und zu zweit durchspielbar.

**Stufe 4: Den Editor an die Engine anschließen.** *Prüfung:* Du baust ohne Programmieren ein neues kurzes Level mit eigener Landschaft und eigenem Ende.

**Stufe 5: Das zweite Spiel.** Ich würde Gokujou nehmen, weil Landschaft und Greifarm schon untersucht sind. *Prüfung:* Gegner aus beiden Spielen funktionieren im selben Level. Erst danach folgen Jikkyou, Sexy Parodius und das MSX-Spiel. Studiert wird jeweils nur, was die Bibliothek als Nächstes braucht.

### Was vom jetzigen Editor bleibt

**Übernehmen lassen sich** die Bedienung, die Gegnernamen und die Grundangaben je Gegner: Stelle im Level, Typ, Position und Zusatzwert. Das Dateiformat speichert bisher nur Änderungen am Originallevel. Für die Engine braucht es ein eigenständiges Levelformat und einen Umwandler.

**Verloren gingen** die Anbindung an den SNES-Speicher und die Regeln, die nur dessen Grenzen abbilden. Auch der Zwei-Spieler-Umbau müsste neu entstehen. Der Mod bleibt aber als Vergleichsspiel nützlich. Stufe 1 lohnt sich also in beiden Fällen.

**Ob du vom Mod zur eigenen Engine wechselst, ist deine Entscheidung.** Bis zum Haltepunkt können beide nebeneinander bestehen.

## Was unsicher bleibt

- **Zeit:** Ich kann keine verlässliche Dauer nennen. Kein Vorbild veröffentlicht seine gesamten Arbeitsstunden.
- **Fremde Projekte:** Ihre Angaben habe ich gelesen, aber nicht durch Spielen geprüft. Beim KI-Nachbau von [Gradius](https://github.com/fabulu/mixup) widersprechen sich sogar die eigenen Dokumente.
- **Eigene Daten:** Nur Level 1 ist genau mit dem laufenden Spiel verglichen. Die 52 % sind unsere Zählung und sagen nichts über den Aufwand je Gegner.
- **Lücken:** Bosse, Musik und viele Steuerbefehle der Level sind noch nicht untersucht.

## Rechtliches in Kürze

Dies sind Fakten und keine Rechtsberatung. Das Gesetz erlaubt Dekompilieren ohne Zustimmung nur in engen Grenzen, vor allem damit Programme [zusammenarbeiten können](https://www.gesetze-im-internet.de/urhg/__69e.html). Bearbeitungen geschützter Werke dürfen in der Regel nur [mit Zustimmung](https://www.gesetze-im-internet.de/urhg/__23.html) veröffentlicht werden. Konami hat 2016 einen [Castlevania-Nachbau](https://www.mcvuk.com/development/konami-hit-unreal-engine-castlevania-remake-with-cease-and-desist-) gestoppt. Das größte Risiko liegt daher im Veröffentlichen von Originalcode, Grafik, Musik, Figuren und Namen (Schlussfolgerung). Daten erst aus der eigenen Spielkopie zu laden, verringert das Risiko, beseitigt es aber nicht. Die Übersetzer [psxrecomp](https://github.com/RetroPortingToolKit/psxrecomp/blob/HEAD/LICENSE) und [snesrecomp](https://github.com/RetroPortingToolKit/snesrecomp/blob/HEAD/LICENSE) dürfen nur nicht kommerziell genutzt werden.

## Quellen

**Aus dem Projekt** (Ordner `ParodiusSNESRecomp`, Stand 26. Dezember 2026)

- `docs/ERFAHRUNGEN.md`: Grenzen des Mods, Gegnertypen, frühere Ablehnung der Engine
- `docs/LEVEL.md`, `docs/NACHFOLGER.md`: Levelformate der drei SNES-Spiele
- `docs/GAST_LEVEL.md`: Gokujou-Landschaft und Greifarm
- `docs/PSP_PORTABLE.md`: Aufbau der PSP-Sammlung
- `src/fusion/`: Editor und Dateiformat, noch in Arbeit
- `tools/level_data.py`: Grundlage der eigenen Zählung (1.192 von 2.306 Platzierungen)

**Aus dem Netz**

- Nachbauten: [zelda3](https://github.com/snesrev/zelda3), [Axelay Native](https://github.com/joehonko/axelay-native), [mixup mit Gradius](https://github.com/fabulu/mixup)
- Dekompilierungen: [Metal Gear Solid](https://github.com/FoxdieTeam/mgs_reversing), [ReC98](https://rec98.nmlgc.net/), [Abschied von ReC98](https://rec98.nmlgc.net/blog/2026-10-05), [N64-Spiel in 84 Tagen](https://blog.chrislewis.au/decompiling-a-nintendo-64-game-in-84-days/)
- Engine und Editor: [Mega Man Maker](https://www.shacknews.com/article/100605/mega-makers-creator-on-building-your-own-mega-man-levels), [SDL3](https://github.com/libsdl-org/SDL), [Godot](https://github.com/godotengine/godot)
- Parodius: [MSX](https://github.com/antxiko/Parodius-disassembly), [Da!](https://github.com/parodius-project/parodius-da-recomp), [Gokujou](https://github.com/alamone/gokuparo-mod), [Jikkyou](https://github.com/parodius-project/parodius-recomp), [Sexy](https://github.com/NJH-1001/SexyParoRecomp), [Unterschiede der Fassungen](https://www.hardcoregaming101.net/parodius-da/)
- Recht: [§ 69e UrhG](https://www.gesetze-im-internet.de/urhg/__69e.html), [§ 23 UrhG](https://www.gesetze-im-internet.de/urhg/__23.html), [Castlevania-Fall](https://www.mcvuk.com/development/konami-hit-unreal-engine-castlevania-remake-with-cease-and-desist-), [Lizenz psxrecomp](https://github.com/RetroPortingToolKit/psxrecomp/blob/HEAD/LICENSE), [Lizenz snesrecomp](https://github.com/RetroPortingToolKit/snesrecomp/blob/HEAD/LICENSE)
