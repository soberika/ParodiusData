# Parodius: gesammeltes Wissen

Notizen dazu, wie die Parodius-Spiele innen aufgebaut sind, und zu einem privaten Fan-Projekt darum herum.
Hier liegen nur Texte: keine ROMs, keine Grafiken, keine Musik, kein Programmcode. Dateinamen wie `src/...` oder `tools/...` in den Notizen meinen den Programmcode, der nicht Teil dieser Sammlung ist.

Stand 26.12.2026. Die Notizen entstanden mit Hilfe von KI (Claude). Was nur gelesen oder vermutet und nicht im laufenden Spiel geprüft ist, steht meist dabei.

## Stand des Projekts

- Parodius (SNES, Europa) läuft als Windows-Programm, übersetzt mit [snesrecomp](https://github.com/RetroPortingToolKit/snesrecomp) aus der eigenen ROM.
- Mod: zwei Spieler gleichzeitig, eigene Figuren, Autopilot, Pausemenü, Levelauswahl, ein Stück Gokujou-Level, Story-Modus.
- Level-Editor (Fusion Maker): Gegner in Level 1 umbauen und testen. Landschaft und Bosse gehen noch nicht.
- Eigene Engine (C und SDL3): Level 1 komplett bis zum Boss.

## Womit anfangen

[docs/ERFAHRUNGEN.md](docs/ERFAHRUNGEN.md) gibt den Überblick. Danach je nach Frage:

| Datei | Inhalt |
|---|---|
| [docs/LEVEL.md](docs/LEVEL.md) | Landschaft und Gegnerlisten im SNES-Spiel |
| [docs/GRAFIKEN.md](docs/GRAFIKEN.md) | Packformat und Adressen der Grafik |
| [docs/NACHFOLGER.md](docs/NACHFOLGER.md) | Gokujou und Jikkyou Oshaberi (SNES) im Vergleich |
| [docs/GAST_LEVEL.md](docs/GAST_LEVEL.md) | Gokujou-Landschaft und erster nachgebauter Gegner |
| [docs/PSP_PORTABLE.md](docs/PSP_PORTABLE.md) | Parodius Portable (PSP), kurz auch Paro Wars |
| [docs/ZWEI_SPIELER.md](docs/ZWEI_SPIELER.md) | Zwei-Spieler-Modus, Speicherstellen des Spielers |
| [docs/MODS.md](docs/MODS.md) | wie Mods eingreifen, Tests |
| [docs/FUSION_MAKER.md](docs/FUSION_MAKER.md) | Level-Editor |
| [docs/STORY.md](docs/STORY.md) | Story-Modus |
| [docs/ENGINE.md](docs/ENGINE.md) | eigene Engine |
| [docs/REMASTER.md](docs/REMASTER.md) | zurückgestellte Idee: feinere Pixel |
| [recherche/](recherche/) | Bericht zur eigenen Engine und Hintergrund: Versionen, Vorbilder, Werkzeuge (teils Englisch) |

Parodius und alle Figuren gehören Konami. Dieses Projekt hat nichts mit Konami zu tun.
