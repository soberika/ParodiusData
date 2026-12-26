# Wie die Level gespeichert sind

Stand 26.12.2026, untersucht an Level 1. Adressen sind SNES-Adressen (Bank:Adresse), `$8A` = Level (0 bis 11), `$8C` = Ruecksetzpunkt.

    python tools/level_data.py liste 1     Gegnerliste
    python tools/level_data.py karte 1     ganzes Level als Bild nach grafiken/karten/ (Gegnertyp gelb eingezeichnet)
    python tools/level_data.py pruefen 1   ROM-Daten mit dem laufenden Spiel vergleichen

Jedes Level hat eigene Listen fuer Landschaft und Gegner. Beide haengen nur an der Scrollstelle (`$1AA0`, Punkte seit Levelanfang).

## Tabellen je Level (Bank 03, ein Wort je Level)

| Adresse | Inhalt |
|---|---|
| 03:A651 | Zeiger auf die Gegnerliste (03:A669 bis 03:E8DA, direkt hintereinander) |
| 03:A37B | Ladeliste des Levelaufbaus (Format wie in GRAFIKEN.md) |
| 03:A3AB | Zeiger je Ruecksetzpunkt auf die Reihenfolge der Bildschirme (Bank 0C) |
| 03:A493 | Levelende: ab dieser Scrollstelle haelt das Bild an |
| 03:A4AB | je Ruecksetzpunkt: Scrollstelle (Bit 15: hintere Ebene startet anders) und Zeiger auf das Scrolltempo |

## Landschaft: drei Stufen

1. Reihenfolge: Anzahl, dann je 256 Punkte Levellaenge eine Bildschirmnummer. Erst vordere, dann hintere Ebene.
2. Bildschirm: 64 Bytes, 8 x 8 Bausteinnummern, zeilenweise. Gezaehlt wird ab 1, Bildschirm 0 ist leer.
3. Baustein: 32 x 32 Punkte, 16 Kachelwoerter (4 x 4, zeilenweise). `FFnn` = Spiegelbild von Baustein nn.

Kachelwort: Bit 0-9 Kachel, 10-12 Farbzeile, 13 Vorrang, 14/15 gespiegelt. Kachel `0300` allein = nichts zeichnen.

Bildschirme und Bausteine liegen gepackt in der ROM, die Bausteine getrennt nach unteren und oberen Bytes. Entpackt:

| | Bildschirme | Bausteine | Reihenfolge |
|---|---|---|---|
| vorn | 7F:B000 | 7F:9000 | 7F:BF00 |
| hinten (in Level 1 halbes Tempo) | 7F:F000 | 7F:D000 | 7F:FF00 |

Waende: 7E:4C00 hat ein Byte je Kachel der vorderen Ebene. 03:F40C traegt es beim Zeichnen in die Karte ab 7F:8000 ein.
Wer die Landschaft aendert, aendert laut Code also auch die Waende. Im Spiel ist das noch nicht ausprobiert.

## Gegnerliste

Nach Scrollstelle sortiert. Das Spiel liest sie am Levelanfang nach 7E:F000 ein (04:808B) und arbeitet sie beim Scrollen ab (04:8267).

| Eintrag | Bytes |
|---|---|
| Gegner | Wort Scrollstelle, Wort Typ, Byte x, Byte y, Byte Zusatz |
| Dreiergruppe | wie Gegner, Typ `FFF0` (dreimal Typ 50) oder `FFF1` (der letzte ist Typ 52), y, y - 16 und y + 16 |
| Befehl | Wort Scrollstelle, Wort `8000` bis `804A`, Wort Wert (Ziele: Tabelle 02:A76C) |
| Ende | Wort `FFFF`, Wort `FFFF` |

- Bildposition = Byte * 2 - 128. Meistens x = 272, also knapp rechts ausserhalb.
- Bit 15 der Scrollstelle waehlt den zweiten Bereich der Gegnerplaetze.
- Ungerader Typ: Der Zusatz ist ein fester Objektplatz (Bosse und mehrteilige Figuren). Sonst landet er im Objekt bei `+4E` und bedeutet je Typ etwas anderes.
- Befehle steuern Farben, Musik, Nachladen von Grafik und Scrollen. `800C` haelt das Scrollen an oder setzt Merker (`$B0`), `8038` laedt eine Ladeliste.

Gezaehlt mit dem Werkzeug (Eintraege, davon Befehle): 1: 151/21, 2: 184/29, 3: 207/19, 4: 199/32, 5: 87/14, 6: 335/15, 7: 129/19, 8: 222/31,
9: 183/42, 10: 211/30, 11: 275/23, 12 (Lollipop): 285/35.

## Geprueft

- Level 1: Aufbau und alle 167 Eintraege der Gegnerliste stimmen Byte fuer Byte mit dem Speicher des laufenden Spiels ueberein.
- Bildspeicher waehrend des Durchflugs: hintere Ebene ganz gleich, vordere 37896 von 38192 Kacheln. Die uebrigen liegen dort, wo Objekte
  der Typen B2, B4 und AA erscheinen. Vermutlich veraendern diese den Hintergrund, das ist nicht nachgelesen.
- Umbau nur im Arbeitsspeicher: Eine Gegnerkette kam auf anderer Hoehe (7E:F7E0), an Stelle 1280 stand ein anderer Landschaftsteil mit Palmen (7F:BF05).
- Level 2 bis 12: Alle Listen lassen sich sauber bis zum Ende lesen. Mit dem laufenden Spiel verglichen sind sie nicht.

## Was beim Umbauen zu beachten ist

- Hoechstens 336 Eintraege je Level (Platz bis 7E:F2A0, eine Dreiergruppe zaehlt drei). Level 6 ist fast voll.
- In der ROM ist zwischen den Listen kein Platz. Ein Mod gibt dem Spiel besser nach dem Laden eigene Listen im Arbeitsspeicher.
- Gegner brauchen ihre Grafik. Sie wird unterwegs nachgeladen, ein Gegner aus einem anderen Abschnitt oder Level kann also falsch aussehen.
- Nicht untersucht: Was jeder Gegnertyp und jeder Zusatz bedeutet, und Bosse (sie haben eigene Ablaeufe).
