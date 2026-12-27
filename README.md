# Parodius: gesammeltes Wissen

Notizen dazu, wie die Parodius-Spiele innen aufgebaut sind, und zu einem privaten Fan-Projekt darum herum.
Hier liegen nur Texte: keine ROMs, keine Grafiken, keine Musik, kein Programmcode. Dateinamen wie `src/...` oder `tools/...` in den Notizen meinen den Programmcode, der nicht Teil dieser Sammlung ist.

Stand 27.12.2026. Die Notizen entstanden mit Hilfe von KI (Claude). Was nur gelesen oder vermutet und nicht im laufenden Spiel geprüft ist, steht meist dabei.

## Stand des Projekts

- Parodius (SNES, Europa) läuft als Windows-Programm, übersetzt mit [snesrecomp](https://github.com/RetroPortingToolKit/snesrecomp) aus der eigenen ROM.
- Mod: zwei Spieler gleichzeitig, eigene Figuren, Autopilot, Pausemenü, Levelauswahl, ein Stück Gokujou-Level, Story-Modus.
- Level-Editor (Fusion Maker): Gegner in Level 1 umbauen und testen. Landschaft und Bosse gehen noch nicht.
- Eigene Engine (C und SDL3), die Basis für „Parodius All-Stars“: Level 1 komplett bis zum Boss, allein oder zu zweit, mit Hauptmenü und 18 spielbaren Figuren.
- Parodius Portable (PSP) läuft als Windows-Programm, übersetzt mit [psprecomp](https://github.com/sp00nznet/psprecomp). Mit Controller-Unterstützung, bisher nur kurz getestet.
- Was noch offen ist: [docs/ALL_STARS.md](docs/ALL_STARS.md).

## Womit anfangen

[docs/ERFAHRUNGEN.md](docs/ERFAHRUNGEN.md) gibt den Überblick. Danach je nach Frage:

| Datei | Inhalt |
|---|---|
| [docs/LEVEL.md](docs/LEVEL.md) | Landschaft und Gegnerlisten im SNES-Spiel |
| [docs/GRAFIKEN.md](docs/GRAFIKEN.md) | Packformat und Adressen der Grafik |
| [docs/NACHFOLGER.md](docs/NACHFOLGER.md) | Gokujou und Jikkyou Oshaberi (SNES) im Vergleich |
| [docs/GAST_LEVEL.md](docs/GAST_LEVEL.md) | Gokujou-Landschaft und erster nachgebauter Gegner |
| [docs/PSP_PORTABLE.md](docs/PSP_PORTABLE.md) | Parodius Portable (PSP), kurz auch Paro Wars |
| [docs/PSP_PC.md](docs/PSP_PC.md) | Parodius Portable als PC-Programm |
| [docs/ALL_STARS.md](docs/ALL_STARS.md) | **Parodius All-Stars: Stand, Entscheidungen, offene Fragen** |
| [docs/MENUE_VERGLEICH.md](docs/MENUE_VERGLEICH.md) | Menüs und Figurenwahl der fünf Spiele im Vergleich |
| [docs/ZWEI_SPIELER.md](docs/ZWEI_SPIELER.md) | Zwei-Spieler-Modus, Speicherstellen des Spielers |
| [docs/MODS.md](docs/MODS.md) | wie Mods eingreifen, Tests |
| [docs/FUSION_MAKER.md](docs/FUSION_MAKER.md) | Level-Editor |
| [docs/STORY.md](docs/STORY.md) | Story-Modus |
| [docs/ENGINE.md](docs/ENGINE.md) | eigene Engine |
| [docs/REMASTER.md](docs/REMASTER.md) | zurückgestellte Idee: feinere Pixel |
| [recherche/](recherche/) | Bericht zur eigenen Engine und Hintergrund: Versionen, Vorbilder, Werkzeuge (teils Englisch) |

Parodius und alle Figuren gehören Konami. Dieses Projekt hat nichts mit Konami zu tun.
