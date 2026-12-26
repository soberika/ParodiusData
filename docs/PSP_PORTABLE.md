# Parodius Portable (PSP) und Paro Wars (PlayStation)

Stand 26.12.2026. Untersucht wurden Parodius Portable (Japan, ULJM05220, Version 1.02)
und Paro Wars (Japan, SLPM-86016). Zuerst wurden nur die Dateien gelesen, Parodius Portable lief danach auch als PC-Programm.

- ohne Zusatz: steht so in den Dateien
- **(gedeutet)**: aus Aufbau und Zahlen geschlossen, nicht im laufenden Spiel geprüft
- **(Quelle)**: von außen, nicht aus den Dateien

## Kurzfassung

- Fünf getrennte Spiele hinter einem Menü. Es gibt keine gemeinsame Engine.
- Der Code ist für die PSP übersetzt. Teil 2 bis 5 sind eigene PSP-Programme, keine nachgeahmte Konsole **(gedeutet)**.
- Teil 2 bis 5 haben Ereignislisten nach Scrollstelle, wie das SNES-Spiel. Das Prinzip für den Level-Editor passt also zur ganzen Reihe.
- Die Grafik von Jikkyou liegt unkomprimiert und ist lesbar.

## Geprüft im laufenden Spiel (26.12.2026, abends)

Seit dem PC-Programm ([PSP_PC.md](PSP_PC.md)) lässt sich einiges prüfen. Diese Punkte gehen vor, wo unten **(gedeutet)** steht.

- **Kaum gemeinsamer Code:** Von je 490 bis 1709 längeren Funktionen sind höchstens 38 zwischen zwei Spielen gleich (ab 12 Befehlen, Adressen ausgeblendet).
  In allen vier Spielen 2 bis 5 sind es 15. Gemeinsam ist die Hülle `BOOT.BIN`: Alle fünf Spiele rufen dieselben 90 Dienste auf, die Tasten liest nur sie.
- **MSX-Spiel:** keine Spur eines nachgeahmten MSX. Kein ROM-Kopf, keine Sprungtabelle über 35 Einträge (ein Z80-Nachahmer bräuchte meist 256). Es gilt als umgeschrieben, bewiesen ist das nicht.
- **Speicher je Spiel** (Code, Daten, Arbeitsspeicher): MSX 9,1 MB, Parodius! 6,4, Jikkyou 15,2, Gokujou 11,7, Sexy 13,1. Alle liegen ab `08A8D700`.
- **Gegnerlisten sind echt.** Tabellen mit Zeigern darauf, Stelle in der `_rel.bin`:

| Spiel | Tabelle | Teillisten | Einträge |
|---|---|---|---|
| Parodius! | `4C688` | 10 | 2.301 |
| Jikkyou | `1149B0` | 10 | 3.175 |
| Gokujou | `2478A0` | 38 | rund 2.300 |
| Sexy | `416478` | etwa 50, Ende der Tabelle nicht geklärt | rund 2.400 |

  Probe an einer Kopie: alle Zeitpunkte um `100` nach hinten. In allen vier Spielen kamen die ersten Gegner später, sonst lief das Level weiter.
  Nur der Levelanfang wurde angesehen. Typen und Positionen wurden nicht mit Erfolg geändert.
- **Zwei Spieler:** "2P START" in Gokujou und Sexy startet ein Spiel allein mit dem Schiff von Spieler 2. Im Vorführlauf von Gokujou fliegen beide Schiffe gleichzeitig,
  der Code dafür ist also noch da. Ob er sich im Spiel einschalten lässt, ist nicht geprüft.

## Programmteile

`BOOT.BIN` (unverschlüsselt, 0,8 MB) startet das Menü und lädt immer genau einen Teil an dieselbe Adresse (`08A8D700`).
Speichern und Laden steckt in diesem gemeinsamen Teil.

| Datei in `PSP_GAME/USRDIR` | Spiel | Daten | Herkunft |
|---|---|---|---|
| `paro_menu_rel.bin` | Menü | `data/menu`, davon 135 MB Musik (`AllBgmbgm.bin`) | |
| `msx_paro_rel.bin` | 1: Parodius (MSX) | im Programm selbst, Musik in `data/mxs` normal und als Remix | ob darin MSX-Code nachgeahmt wird, ist nicht geklärt |
| `paro2_rel.bin` | 2: Parodius! | `CDData/PARO` | Saturn-Fassung: SH-2-Programm und Tontreiber liegen noch dabei **(gedeutet)** |
| `paro4_rel.bin` | Gokujou | `data1` | Saturn-Fassung: Nachwort der Entwickler (`KAIHATSU.DOC`) nennt sie |
| `paro3_rel.bin` | Jikkyou Oshaberi | `data` | PlayStation-Fassung: Kennung SLPM-86008 im Programm, PSX-Skripte |
| `paro5_rel.bin` | Sexy Parodius | fast alles im Programm, Ton in `data/p5` | nicht geklärt |

Achtung bei den Nummern: Jikkyou heißt hier 3 und Gokujou 4, erschienen sind sie umgekehrt.

Übrig geblieben sind auch Tondateien aus Gradius 1 (`data/g1`). Kein Programmteil nennt diesen Ordner.

## Ereignislisten **(gedeutet)**

Die Adressen gelten in der jeweiligen `_rel.bin`. Alle Werte sind 16 Bit, kleines Ende zuerst.

| Spiel | Größe je Eintrag | Bereich | Beispiel |
|---|---|---|---|
| Parodius! | 16 Bytes | `90950` bis etwa `99900`, grob 2.300 Einträge | `97920` |
| Jikkyou | 16 Bytes | `103818` bis etwa `10FD00`, grob 3.100 Einträge | `107BA8` |
| Gokujou | 12 Bytes | etwa `23F000` bis `246500` | `24103C` |
| Sexy | 12 Bytes | etwa `40B000` bis `414600` | `40F608` |

- Das erste Wort ist die Scrollstelle, die Einträge sind danach sortiert.
- Jikkyou: danach x, y, ein Zusatz und der Typ. Typen ab `8000` sind Befehle, genau wie im SNES-Spiel. `DDDD` heißt unbenutzt.
- Bei den anderen dreien stehen Typ, Position und Zusatz in anderer Reihenfolge. Einige Einträge enthalten Zeiger auf Code oder Daten.
- Für das MSX-Spiel hat die Suche keine solche Liste gefunden.

## Grafik von Jikkyou

`STn_OBJ.BIN` (Gegner), `STn_BGC.BIN` (Landschaft), `O_PL_nn.BIN` (Figuren) bestehen aus Blöcken hintereinander:

| Art | Inhalt |
|---|---|
| 0 | Bild: x, y, Breite, Höhe (je 32 Bit), dann die Punkte. Meist 128 x 128 mit 16 Farben |
| 7 | Farbtabelle, gleicher Kopf, 16 Bit je Farbe |
| 5 | Sprite-Teile zu 12 Bytes: Ende-Marke, Bildseite, x, y, Breite, Höhe, Farbtabelle, u, v (PlayStation-Aufbau) |
| 6 | unbekannt |
| 8 | vermutlich Landschaftsplan |
| `FFFFFFFF` | Ende |

Level 1 wurde in Farbe ausgegeben und sieht stimmig aus. Die Farbzeilen gehören im PlayStation-Bildspeicher ab y = 480.
Für Level 1 liegen sie in `GAME_COM.BIN` und in `ST1_BGC.BIN` bei `3A124` und `3A338`. Welche Tabelle ein Bild benutzt, steht im Sprite-Teil.
Die Grafik der anderen vier Spiele ist nicht untersucht.

## Paro Wars

Rundenstrategie auf der PlayStation **(Quelle: Wikipedia)**, also kein Shooter und nicht auf der PSP-Sammlung.

- `DATA/MAP1.BIN` und weitere: zwölf 16-Bit-Werte Kopf (Breite, Höhe zuerst), danach je Feld ein Byte fürs Gelände. Größe von 20 x 16 bis 50 x 40.
- `DATA/P_nn.BIN` Einheiten mit Beschreibung, `BTL` Kampfbilder, `NYANTV` Fernsehbilder, `SOUND/XA` Sprachausgabe.
- Regeln wie Treibstoff, Sichtweite und Kontrollzonen sind an- und abschaltbar (`SEL_HELP.BIN`).
- Einen Karteneditor hat die Textsuche nicht gefunden.

## Was das fürs eigene Parodius heißt

1. **Als Vorlage gut:** Reihenfolge und Zeitpunkte der Gegner sowie Sprites, vor allem aus Jikkyou.
2. **Nicht direkt übernehmbar:** Der Code gehört zur PSP. Gegnerverhalten muss wie beim Greifarm nachgebaut werden.
3. **Editor:** Ein eigenes gemeinsames Format aus Scrollstelle, Typ, x, y und Zusatz deckt vermutlich alle vier Spiele ab. Je Spiel braucht es dann einen Umwandler.
4. **SNES bleibt näher:** Für Gokujou-Landschaft passt die SNES-Fassung fast direkt, siehe [GAST_LEVEL.md](GAST_LEVEL.md).

## Übersetzungswerkzeuge (Projektseiten gelesen am 26.12.2026, nichts ausprobiert)

| Konsole | Werkzeug | Stand laut Projektseite |
|---|---|---|
| PlayStation | [psxrecomp](https://github.com/mstan/psxrecomp) | Beta, erzeugt C, Windows, Rest per Interpreter, unterstützt nachgeladene Programmteile und Mods. Lizenz: nur nicht kommerziell |
| PlayStation | [RecompOne](https://github.com/BlackLabelHQ/RecompOne) | erzeugt C#, nennt keine spielbaren Spiele |
| PSP | psprecomp, benutzt von [PSP2I_Recomp](https://github.com/zmbkilla/PSP2I_Recomp) | Windows, in Entwicklung |
| lesbarer Code | [splat](https://github.com/ethteck/splat) | zerlegt N64-, PSX-, PS2- und PSP-Programme als Hilfe für Handarbeit |

