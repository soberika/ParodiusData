# Parodius All-Stars: Stand und offene Fragen

Stand 27.12.2026. Ziel ist ein einziges eigenes Parodius mit Teilen aus allen Shootern der Reihe, Level-Editor und zwei Spielern gleichzeitig.
**Entschieden ist die Basis:** die eigene Engine in C mit SDL3 ([ENGINE.md](ENGINE.md)), nach dem Vorbild von Sexy Parodius.

## Warum die eigene Engine

| Mögliche Basis | Stärke | Schwäche |
|---|---|---|
| Parodius Portable (PSP) | alle fünf Spiele, auch Sexy Parodius | fünf getrennte Programme hinter einem Menü, kaum gemeinsamer Code |
| SNES-Mod | ganzes Spiel, Story, zu zweit | an die Grenzen des ersten Spiels gebunden |
| **Eigene Engine (gewählt)** | eigener Code, zu zweit, Level als Textdatei | bisher nur Level 1 |

Parodius Portable liefert Bilder und Vorbilder ([PSP_PORTABLE.md](PSP_PORTABLE.md)). Der SNES-Mod bleibt spielbar und dient als Vorlage für das erste Parodius ([ERFAHRUNGEN.md](ERFAHRUNGEN.md)).
Gegnerverhalten steckt im Code des jeweiligen Spiels und muss nachgebaut werden.

## Was läuft

- Level 1 vom Start bis zum Boss, allein oder zu zweit, mit Ton.
- Hauptmenü, Optionen und Pause.
- Figurenwahl als Gruppenbild wie in Jikkyou, beide Spieler wählen gleichzeitig. Warum so: [MENUE_VERGLEICH.md](MENUE_VERGLEICH.md).
- Alle 18 Figuren aus Jikkyou sind spielbar, mit `AUTO`, `SEMI-AUTO` und `MANUAL`.

## Offen

- **Waffen der 14 neuen Figuren:** nach Namen und Bildern nachgebaut, nicht am Original gemessen. Tempo und Schaden sind nach Gefühl gesetzt.
- **Stimmen:** Die 14 neuen Figuren nutzen Ansagen aus dem ersten Parodius. In den Jikkyou-Tönen der PSP-Fassung ist noch unklar, welcher Eintrag zu welcher Figur gehört.
- **Riesenschiff:** Bei den neuen Figuren wird nur das normale Bild vergrößert.
- **Weitere Level:** Bisher gibt es nur Level 1. Was als Nächstes kommt, ist noch nicht entschieden. Ein früherer Vorschlag war der Anfang von Gokujou Level 1 mit zwei oder drei nachgebauten Gegnern.
- **Editor:** Der [Fusion Maker](FUSION_MAKER.md) gehört zum SNES-Mod. In der Engine ist ein Level bisher eine Textdatei.
