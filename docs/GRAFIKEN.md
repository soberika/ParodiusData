# Grafiken in der ROM von Parodius (Europe)

Alle Adressen sind SNES-Adressen (LoROM, Bank:Adresse). Position in der Datei = Bank * 0x8000 + (Adresse - 0x8000).

Bilder erzeugen (die ROM wird nur gelesen, `grafiken/` steht in `.gitignore`):

    python tools/extract_graphics.py "../rom/Parodius (Europe).sfc" grafiken

- `grafiken/level/`: alle Grafikbloecke eines Levels untereinander
- `grafiken/bloecke/`: jeder Block einzeln, Name = Adresse in der ROM
- `grafiken/paletten/`: alle Paletten als Bild und als .gpl (fuer GIMP, Aseprite, Krita)

## Was liegt wo

| Bereich | Inhalt |
|---|---|
| 00:A847 | Entpacker |
| 00:A228 | Lader, bekommt in X eine Ladeliste aus Bank 03 |
| 01:9184-9516 | Verzeichnis der Paletten (Quelle in Bank 09, Ziel) |
| 01:C802 | Leveltabelle: je Level und Ruecksetzpunkt drei Ladelisten |
| 03:8021-9F0B | Ladelisten: welcher Block wohin geladen wird |
| 09:8000 ff. | Farbwerte (15 Bit, 0BBBBBGGGGGRRRRR) |
| 05 bis 1F | gepackte Bloecke, siehe Tabelle unten |

RAM: `$8A` = Level (0 bis 11), `$8C` = Ruecksetzpunkt, 7E:3200 = Kopie des Farbspeichers.

## Packformat

Wort Laenge (zaehlt sich selbst mit), danach Befehle:

| Befehl | Wirkung |
|---|---|
| 00-7F nn | (Befehl >> 2) + 2 Bytes aus dem 1024-Byte-Ringpuffer, Position ((Befehl << 8 + nn) - 3DF) & 3FF |
| 80-9F | (n & 1F) Bytes unveraendert |
| A0-BF | (n & 1F) + 2 mal: 0, dann ein Byte |
| C0-DF nn | nn (n & 1F) + 2 mal |
| E0-FE | (n & 1F) + 2 Nullen |
| FF nn | nn + 2 Nullen |

## Grafikformate

- hintergrund, sprite, ram: 4 Bit je Pixel, 32 Bytes je Tile. `ram`-Bloecke landen zuerst im Arbeitsspeicher, meist Animationen.
- schrift: 2 Bit je Pixel, 16 Bytes je Tile.
- mode7: 1 Byte je Pixel, 64 Bytes je Tile.
- karte: Anordnung von Tiles, kein Bild. objekt: Aufbau von Figuren aus Tiles, kein Bild.

Die Art ist aus Ziel und Uebertragungsart abgeleitet, nicht einzeln von Hand geprueft.

## Stand und Grenzen

- 817 Bloecke gefunden, 751 davon Grafik. Alle lassen sich mit exakt passender Laenge entpacken.
- Ein Teil wurde mit dem Bildspeicher des laufenden Spiels verglichen und stimmt ueberein.
- Farben: Die ROM sagt nicht je Tile, welche Palette gilt. `tools/graphics_colors.json` haelt fest, was im laufenden Spiel zu sehen war: 8363 von 24344 nicht leeren Tiles (ohne schrift und mode7).
- Uebrige Tiles bekommen die haeufigste Farbzeile ihres Blocks (geraten). 535 Bloecke ohne jede Beobachtung sind grau.
- Zwischen den Bloecken gibt es noch Luecken, die keine gefundene Ladeliste nennt. Dort koennen weitere Daten liegen.
- Zurueckpacken geaenderter Grafiken gibt es noch nicht.

## Alle Bloecke

| Adresse | gepackt | entpackt | Art | Level | Ladeliste |
|---|---|---|---|---|---|
| 05:8000 | 2632 | 6848 | mode7 | - | 03:9125 |
| 05:8A48 | 2562 | 6848 | mode7 | - | 03:9125 |
| 05:944A | 2463 | 6848 | mode7 | - | 03:9125 |
| 05:9DE9 | 2664 | 6848 | mode7 | - | 03:9125 |
| 05:A851 | 148 | 2048 | karte | - | 03:9118 |
| 05:A8E5 | 191 | 2048 | karte | - | 03:9118 |
| 05:A9A4 | 130 | 16384 | karte | - | 03:81D5 |
| 05:AA26 | 3655 | 5248 | hintergrund | 9 | 03:9270 |
| 05:B86D | 1586 | 3008 | hintergrund | 9 | 03:9270 |
| 05:BE9F | 4468 | 6144 | ram | 9 | 03:93D8 |
| 05:D013 | 1165 | 1760 | ram | 8 | 03:91E1 |
| 05:D4A0 | 333 | 2048 | karte | - | 03:80B2 |
| 05:D5ED | 1988 | 3520 | sprite | 2 | 03:8AC6 |
| 05:DDB1 | 177 | 320 | sprite | 2 | 03:8AC6 |
| 05:DE62 | 622 | 1472 | sprite | 2 | 03:8AC6 |
| 05:E0D0 | 799 | 1120 | sprite | 2 | 03:8AC6 |
| 05:E3EF | 544 | 1120 | sprite | 7 | 03:9056 |
| 05:E60F | 752 | 1152 | sprite | 7 | 03:9056 |
| 05:E8FF | 1828 | 2336 | sprite | 7 | 03:9056 |
| 05:F023 | 3874 | 5952 | sprite | - | 03:9702 |
| 06:8000 | 6533 | 7776 | hintergrund | 7 | 03:8FFE |
| 06:9985 | 6596 | 8192 | hintergrund | 7 | 03:8FFE |
| 06:B349 | 29 | 96 | hintergrund | 7 | 03:8FFE |
| 06:B366 | 24 | 96 | hintergrund | 7 | 03:8FFE |
| 06:B37E | 26 | 96 | hintergrund | 7 | 03:8FFE |
| 06:B398 | 2945 | 3072 | hintergrund | 7 | 03:8FFE |
| 06:BF19 | 1951 | 2496 | hintergrund | 9 | 03:9270 |
| 06:C6B8 | 5406 | 8192 | hintergrund | 10 11 | 03:944A |
| 06:DBD6 | 254 | 2048 | karte | - | 03:8077 |
| 06:DCD4 | 111 | 2048 | karte | - | 03:80B2 |
| 06:DD43 | 111 | 2048 | karte | - | 03:80B2 |
| 06:DDB2 | 202 | 2048 | karte | - | 03:80B2 |
| 06:DE7C | 157 | 2048 | schrift | - | 03:80B2 |
| 06:DF19 | 150 | 1536 | karte | - | 03:810B |
| 06:DFAF | 152 | 1536 | karte | - | 03:810B |
| 06:E047 | 44 | 64 | sprite | 7 | 03:9056 |
| 06:E073 | 1434 | 2880 | sprite | - | 03:87B7 |
| 07:8000 | 2862 | 4800 | ram | 10 | 03:95A7 |
| 07:8B2E | 1432 | 2560 | ram | 10 | 03:95A7 |
| 07:90C6 | 600 | 928 | hintergrund | 10 | 03:944A |
| 07:931E | 1929 | 3712 | ram | 10 | 03:95A7 |
| 07:9AA7 | 614 | 768 | hintergrund | 10 | 03:944A |
| 07:9D0D | 2075 | 3072 | ram | 10 | 03:95CE |
| 07:A528 | 664 | 2880 | ram | 10 | 03:95CE |
| 07:A7C0 | 434 | 704 | hintergrund | 10 | 03:944A |
| 07:A972 | 1638 | 2816 | ram | 10 | 03:95A7 |
| 07:CB76 | 5611 | 6144 | ram | - | 03:9610 |
| 07:E161 | 1667 | 3456 | ram | - | 03:9610 |
| 07:E7E4 | 1121 | 1728 | ram | - | 03:9610 |
| 07:EC45 | 873 | 1728 | ram | - | 03:9610 |
| 07:EFAE | 2083 | 3072 | sprite | - | 03:816E |
| 07:F7D1 | 1742 | 2752 | sprite | - | 03:816E |
| 07:FE9F | 95 | 1024 | karte | - | 03:821E |
| 08:91A7 | 7536 | 16128 | mode7 | - | 03:81DD |
| 08:AF17 | 2448 | 5376 | mode7 | - | 03:8215 |
| 08:B8A7 | 2330 | 5312 | mode7 | - | 03:8226 |
| 08:C1C1 | 2325 | 5568 | mode7 | - | 03:8237 |
| 08:CAD6 | 2026 | 5056 | mode7 | - | 03:8248 |
| 08:D2C0 | 87 | 1024 | karte | - | 03:81E5 |
| 08:D317 | 82 | 1024 | karte | - | 03:81F5 |
| 08:D369 | 84 | 1024 | karte | - | 03:81FD |
| 08:D3BD | 79 | 1024 | karte | - | 03:8205 |
| 08:D40C | 78 | 1024 | karte | - | 03:820D |
| 08:D45A | 85 | 1024 | karte | - | 03:822F |
| 08:D4AF | 86 | 1024 | karte | - | 03:8251 |
| 08:D505 | 122 | 1024 | karte | - | 03:8259 |
| 08:D57F | 2267 | 3168 | hintergrund | 11 | 03:965B |
| 08:DE5A | 687 | 1088 | hintergrund | 11 | 03:965B |
| 08:E109 | 2157 | 3072 | hintergrund | 11 | 03:96B6 |
| 08:FA06 | 602 | 704 | ram | 1 | 03:8930 |
| 08:FC60 | 804 | 1152 | sprite | - | 03:96DC |
| 09:8CFC | 888 | 3328 | hintergrund | - | 03:8077 |
| 09:9074 | 723 | 928 | hintergrund | 7 | 03:8FFE |
| 09:9347 | 2909 | 7424 | mode7 | - | 03:8102 |
| 09:BA7A | 794 | 1024 | sprite | 10 | 03:949D |
| 09:BD94 | 969 | 1088 | sprite | 10 | 03:949D |
| 09:C15D | 125 | 128 | sprite | 10 | 03:949D |
| 09:C1DA | 1248 | 1664 | sprite | 10 | 03:949D |
| 09:C6BA | 1877 | 3136 | sprite | 10 | 03:94FA |
| 09:CE0F | 259 | 384 | sprite | 10 | 03:94FA |
| 09:CF12 | 280 | 384 | sprite | 10 | 03:94FA |
| 09:D02A | 3409 | 5120 | sprite | - | 03:957E |
| 09:DD7B | 52 | 128 | sprite | - | 03:957E |
| 09:DDAF | 113 | 128 | sprite | - | 03:957E |
| 09:DE20 | 104 | 128 | sprite | - | 03:957E |
| 09:DE88 | 115 | 128 | sprite | - | 03:957E |
| 09:E055 | 3631 | 6720 | sprite | - | 03:8E98 |
| 09:EE84 | 3237 | 5088 | sprite | 4 11 | 03:8D63 |
| 0A:8210 | 499 | 2048 | karte | - | 03:8021 |
| 0A:8403 | 43 | 512 | karte | - | 03:8021 |
| 0A:842E | 36 | 512 | karte | - | 03:8021 |
| 0A:8452 | 2784 | 5088 | hintergrund | - | 03:8021 |
| 0A:8F32 | 230 | 2048 | karte | - | 03:8156 |
| 0A:9018 | 1039 | 2032 | schrift | - | 03:804E |
| 0A:9427 | 78 | 112 | schrift | - | 03:804E |
| 0A:9475 | 19 | 16 | schrift | - | 03:8479 |
| 0A:9488 | 19 | 16 | schrift | - | 03:8490 |
| 0A:949B | 19 | 16 | schrift | - | 03:84B1 |
| 0A:94AE | 18 | 16 | schrift | - | 03:84D2 |
| 0A:94C0 | 2119 | 3072 | sprite | 0 1 2 3 4 5 6 7 8 9 10 11 | 03:8669 |
| 0A:9D07 | 1737 | 2976 | sprite | - | 03:8479 |
| 0A:A3D0 | 1895 | 2688 | ram | 0 | 03:8721 |
| 0A:AB37 | 1446 | 2880 | ram | 0 | 03:8721 |
| 0A:B0DD | 99 | 320 | ram | 0 | 03:8721 |
| 0A:B140 | 386 | 480 | ram | 0 | 03:8721 |
| 0A:B2C2 | 1568 | 2112 | ram | 0 | 03:8721 |
| 0A:B8E2 | 262 | 448 | ram | 0 | 03:8721 |
| 0A:B9E8 | 253 | 288 | ram | 0 | 03:8721 |
| 0A:BAE5 | 160 | 192 | ram | - | 03:82B6 |
| 0A:BB85 | 97 | 192 | ram | - | 03:82B6 |
| 0A:BBE6 | 99 | 192 | ram | - | 03:82B6 |
| 0A:BC49 | 129 | 192 | ram | - | 03:82B6 |
| 0A:BCCA | 159 | 192 | ram | - | 03:82B6 |
| 0A:BD69 | 26 | 192 | ram | - | 03:82B6 |
| 0A:BD83 | 102 | 192 | ram | - | 03:82B6 |
| 0A:BDE9 | 81 | 192 | ram | - | 03:82B6 |
| 0A:BE3A | 77 | 192 | ram | - | 03:82B6 |
| 0A:BE87 | 46 | 192 | ram | - | 03:82B6 |
| 0A:BEB5 | 41 | 128 | ram | - | 03:82B6 |
| 0A:BEDE | 55 | 128 | ram | - | 03:82B6 |
| 0A:BF15 | 68 | 128 | ram | - | 03:82B6 |
| 0A:BF59 | 34 | 128 | ram | - | 03:82B6 |
| 0A:BF7B | 33 | 128 | ram | - | 03:82B6 |
| 0A:BF9C | 41 | 128 | ram | - | 03:82B6 |
| 0A:BFC5 | 1848 | 3072 | sprite | - | 03:8490 |
| 0A:C6FD | 721 | 1280 | sprite | - | 03:8490 |
| 0A:C9CE | 4 | 256 | sprite | - | 03:8490 |
| 0A:C9D2 | 173 | 192 | ram | - | 03:831F |
| 0A:CA7F | 170 | 192 | ram | - | 03:831F |
| 0A:CB29 | 177 | 192 | ram | - | 03:831F |
| 0A:CBDA | 174 | 192 | ram | - | 03:831F |
| 0A:CC88 | 174 | 192 | ram | - | 03:831F |
| 0A:CD36 | 184 | 192 | ram | - | 03:831F |
| 0A:CDEE | 77 | 192 | ram | - | 03:831F |
| 0A:CE3B | 113 | 192 | ram | - | 03:831F |
| 0A:CEAC | 99 | 192 | ram | - | 03:831F |
| 0A:CF0F | 53 | 192 | ram | - | 03:831F |
| 0A:CF44 | 40 | 192 | ram | - | 03:831F |
| 0A:CF6C | 186 | 192 | ram | - | 03:831F |
| 0A:D026 | 187 | 192 | ram | - | 03:831F |
| 0A:D0E1 | 192 | 192 | ram | - | 03:831F |
| 0A:D1A1 | 175 | 192 | ram | - | 03:831F |
| 0A:D250 | 2147 | 3072 | sprite | - | 03:84B1 |
| 0A:DAB3 | 207 | 1344 | sprite | - | 03:84B1 |
| 0A:DB82 | 68 | 320 | sprite | - | 03:84B1 |
| 0A:DBC6 | 99 | 192 | ram | - | 03:8382 |
| 0A:DC29 | 108 | 192 | ram | - | 03:8382 |
| 0A:DC95 | 120 | 192 | ram | - | 03:8382 |
| 0A:DD0D | 132 | 192 | ram | - | 03:8382 |
| 0A:DD91 | 136 | 192 | ram | - | 03:8382 |
| 0A:DE19 | 30 | 192 | ram | - | 03:8382 |
| 0A:DE37 | 94 | 192 | ram | - | 03:8382 |
| 0A:DE95 | 158 | 192 | ram | - | 03:8382 |
| 0A:DF33 | 118 | 192 | ram | - | 03:8382 |
| 0A:DFA9 | 42 | 192 | ram | - | 03:8382 |
| 0A:DFD3 | 59 | 128 | ram | - | 03:8382 |
| 0A:E00E | 74 | 128 | ram | - | 03:8382 |
| 0A:E058 | 97 | 128 | ram | - | 03:8382 |
| 0A:E0B9 | 42 | 128 | ram | - | 03:8382 |
| 0A:E0E3 | 36 | 128 | ram | - | 03:8382 |
| 0A:E107 | 51 | 128 | ram | - | 03:8382 |
| 0A:E13A | 62 | 192 | ram | - | 03:8382 |
| 0A:E178 | 57 | 192 | ram | - | 03:8382 |
| 0A:E1B1 | 41 | 128 | ram | - | 03:8382 |
| 0A:E1DA | 47 | 128 | ram | - | 03:8382 |
| 0A:E209 | 49 | 128 | ram | - | 03:8382 |
| 0A:E23A | 1750 | 2944 | sprite | - | 03:84D2 |
| 0A:E910 | 147 | 192 | ram | - | 03:8409 |
| 0A:E9A3 | 144 | 192 | ram | - | 03:8409 |
| 0A:EA33 | 143 | 192 | ram | - | 03:8409 |
| 0A:EAC2 | 142 | 192 | ram | - | 03:8409 |
| 0A:EB50 | 152 | 192 | ram | - | 03:8409 |
| 0A:EBE8 | 149 | 192 | ram | - | 03:8409 |
| 0A:EC7D | 110 | 192 | ram | - | 03:8409 |
| 0A:ECEB | 153 | 192 | ram | - | 03:8409 |
| 0A:ED84 | 132 | 192 | ram | - | 03:8409 |
| 0A:EE08 | 121 | 192 | ram | - | 03:8409 |
| 0A:EE81 | 54 | 192 | ram | - | 03:8409 |
| 0A:EEB7 | 157 | 192 | ram | - | 03:8409 |
| 0A:EF54 | 180 | 192 | ram | - | 03:8409 |
| 0A:F008 | 166 | 192 | ram | - | 03:8409 |
| 0A:F0AE | 165 | 192 | ram | - | 03:8409 |
| 0A:F153 | 469 | 1024 | sprite | - | 03:84D2 |
| 0A:F328 | 427 | 1024 | sprite | - | 03:85E0 |
| 0A:F4D3 | 547 | 1024 | sprite | - | 03:85E8 |
| 0A:F6F6 | 213 | 768 | sprite | - | 03:85F0 |
| 0B:8000 | 1931 | 2144 | sprite | 0 1 2 3 4 5 6 7 8 9 10 11 | 03:8156 |
| 0B:878B | 156 | 256 | sprite | 0 1 2 3 5 6 7 8 9 10 11 | 03:8669 |
| 0B:8827 | 111 | 192 | sprite | 0 1 2 3 5 6 7 8 9 10 11 | 03:8669 |
| 0B:8896 | 951 | 1376 | sprite | 0 1 3 5 6 7 8 9 10 11 | 03:8669 |
| 0B:8C4D | 367 | 512 | sprite | 0 1 5 7 9 10 | 03:8721 |
| 0B:8DBC | 1105 | 1408 | sprite | 0 1 3 5 9 10 | 03:8721 |
| 0B:920D | 303 | 384 | sprite | 0 1 3 10 | 03:8669 |
| 0B:933C | 297 | 384 | sprite | 0 1 3 10 | 03:8669 |
| 0B:9465 | 758 | 1056 | sprite | 1 3 5 6 11 | 03:88BA |
| 0B:975B | 211 | 256 | sprite | 1 2 3 7 9 10 11 | 03:88BA |
| 0B:982E | 211 | 256 | sprite | 1 2 3 7 9 10 11 | 03:88BA |
| 0B:9901 | 67 | 64 | sprite | 0 9 | 03:8669 |
| 0B:9944 | 58 | 64 | sprite | 0 9 | 03:8669 |
| 0B:997E | 128 | 128 | sprite | 0 9 | 03:8669 |
| 0B:99FE | 392 | 448 | sprite | 0 9 | 03:8669 |
| 0B:9B86 | 318 | 320 | sprite | 0 9 | 03:8669 |
| 0B:9CC4 | 302 | 320 | sprite | 0 | 03:8669 |
| 0B:9DF2 | 603 | 768 | sprite | 0 | 03:8669 |
| 0B:A04D | 349 | 448 | sprite | 0 | 03:8669 |
| 0B:A1AA | 106 | 192 | sprite | 0 9 | 03:8669 |
| 0B:A214 | 179 | 192 | sprite | 0 9 | 03:8669 |
| 0B:A2C7 | 12 | 32 | sprite | 0 | 03:8669 |
| 0B:A2D3 | 56 | 64 | sprite | 1 | 03:88BA |
| 0B:A30B | 293 | 384 | sprite | 1 | 03:88BA |
| 0B:A430 | 235 | 320 | sprite | 1 | 03:88BA |
| 0B:A51B | 165 | 224 | sprite | 1 | 03:88BA |
| 0B:A5C0 | 957 | 1152 | ram | 0 | 03:8721 |
| 0B:A97D | 4642 | 8192 | ram | - | 03:897E |
| 0B:BB9F | 3178 | 6144 | ram | - | 03:897E |
| 0B:D41C | 734 | 1024 | sprite | 2 | 03:8A9B |
| 0B:D6FA | 1730 | 2400 | sprite | 2 | 03:8A9B |
| 0B:DDBC | 1838 | 2144 | sprite | - | 03:8CA4 |
| 0B:E4EA | 59 | 64 | sprite | - | 03:8CA4 |
| 0B:E525 | 58 | 64 | sprite | - | 03:8CA4 |
| 0B:E55F | 2869 | 3456 | sprite | - | 03:8CA4 |
| 0B:F094 | 300 | 320 | sprite | 5 | 03:8DE8 |
| 0B:F1C0 | 272 | 320 | sprite | 5 | 03:8DE8 |
| 0B:F2D0 | 1297 | 1792 | sprite | - | 03:96DC |
| 0B:F7E1 | 497 | 1024 | sprite | 7 | 03:9056 |
| 0C:805B | 237 | 767 | ram | - | 03:8A12 |
| 0C:8148 | 4 | 1 | ram | - | 03:8A1B |
| 0C:81D0 | 41 | 742 | ram | - | 03:8D44 |
| 0C:8256 | 75 | 468 | ram | - | 03:8DB5 |
| 0C:CD6A | 1326 | 1664 | hintergrund | - | 03:8E98 |
| 0C:D298 | 4163 | 4608 | ram | 4 | 03:8D8E |
| 0C:E2DB | 6624 | 8192 | ram | - | 03:80E7 |
| 0D:8000 | 5895 | 8192 | hintergrund | 0 | 03:8669 |
| 0D:9707 | 5184 | 6144 | hintergrund | 0 | 03:8669 |
| 0D:AB47 | 4682 | 6592 | hintergrund | 2 | 03:8AC6 |
| 0D:BD91 | 158 | 384 | hintergrund | 0 1 2 3 4 5 6 7 8 9 10 11 | 03:8661 |
| 0D:BE2F | 559 | 640 | hintergrund | 0 2 3 5 7 10 | 03:8669 |
| 0D:C05E | 667 | 1024 | hintergrund | 0 | 03:8669 |
| 0D:C2F9 | 450 | 1120 | schrift | 0 | 03:8669 |
| 0D:C4BB | 3829 | 7168 | hintergrund | 0 | 03:8669 |
| 0D:D3B0 | 4 | 64 | hintergrund | 0 | 03:8669 |
| 0D:D3B4 | 658 | 1280 | ram | 0 2 3 5 | 03:8721 |
| 0D:D646 | 2203 | 3072 | ram | - | 03:878A |
| 0D:DEE1 | 2133 | 3072 | ram | - | 03:878A |
| 0D:E736 | 1995 | 3072 | ram | - | 03:878A |
| 0D:EF01 | 1537 | 2176 | ram | - | 03:878A |
| 0D:F502 | 1310 | 2176 | ram | - | 03:878A |
| 0D:FA20 | 1364 | 1856 | ram | - | 03:878A |
| 0D:FF74 | 84 | 96 | hintergrund | 1 | 03:88BA |
| 0E:8000 | 140 | 200 | objekt | - | 03:8118 |
| 0E:808C | 699 | 1212 | objekt | - | 03:8040 |
| 0E:8347 | 322 | 546 | objekt | - | 03:8077 |
| 0E:8489 | 1523 | 2284 | objekt | - | 03:81A2 |
| 0E:8A7C | 295 | 614 | objekt | - | 03:816E |
| 0E:8BA3 | 267 | 496 | objekt | 0 1 2 3 4 5 6 7 8 9 10 11 | 03:8669 |
| 0E:8CAE | 179 | 368 | objekt | 0 1 2 3 4 5 6 7 8 9 10 11 | 03:8156 |
| 0E:8D61 | 41 | 57 | objekt | 0 1 2 3 5 6 7 8 9 10 11 | 03:8669 |
| 0E:8D8A | 253 | 406 | objekt | 0 1 3 5 6 7 8 9 10 11 | 03:8669 |
| 0E:8E87 | 103 | 148 | objekt | 0 1 3 5 7 9 10 | 03:8669 |
| 0E:8EEE | 72 | 102 | objekt | 0 1 3 5 9 10 | 03:8669 |
| 0E:8F36 | 72 | 79 | objekt | 1 3 5 6 11 | 03:887C |
| 0E:8F7E | 19 | 23 | objekt | 1 2 3 7 9 10 11 | 03:887C |
| 0E:8F91 | 59 | 77 | objekt | 0 1 3 10 | 03:8669 |
| 0E:8FCC | 50 | 118 | objekt | 0 | 03:8669 |
| 0E:8FFE | 378 | 588 | objekt | 0 | 03:8669 |
| 0E:9178 | 618 | 905 | objekt | 0 | 03:8669 |
| 0E:93E2 | 62 | 73 | objekt | 1 | 03:887C |
| 0E:9420 | 170 | 339 | objekt | 1 | 03:887C |
| 0E:94CA | 240 | 586 | objekt | 1 | 03:887C |
| 0E:95BA | 345 | 613 | objekt | 2 | 03:8A24 |
| 0E:9713 | 1115 | 1708 | objekt | 3 | 03:8B4F |
| 0E:9B6E | 348 | 455 | objekt | 4 11 | 03:8D4D |
| 0E:9CCA | 306 | 756 | objekt | 4 | 03:8D4D |
| 0E:9DFC | 229 | 459 | objekt | 5 | 03:8DBE |
| 0E:9EE1 | 898 | 1530 | objekt | 6 | 03:8EA5 |
| 0E:A263 | 290 | 471 | objekt | 6 | 03:8EC5 |
| 0E:A385 | 374 | 690 | objekt | 7 | 03:8FD9 |
| 0E:A4FB | 943 | 1525 | objekt | 8 | 03:9148 |
| 0E:A8AA | 776 | 1451 | objekt | 9 | 03:9246 |
| 0E:ABB2 | 503 | 1037 | objekt | 10 | 03:941B |
| 0E:ADA9 | 446 | 889 | objekt | 11 | 03:9631 |
| 0E:AF67 | 1446 | 1728 | ram | 9 | 03:93D8 |
| 0E:B88F | 6581 | 7968 | ram | 9 | 03:93D8 |
| 0E:D244 | 4994 | 8192 | hintergrund | - | 03:93ED |
| 0E:E5C6 | 6021 | 8192 | hintergrund | - | 03:93ED |
| 0F:8000 | 3496 | 8192 | hintergrund | - | 03:8118 |
| 0F:8DA8 | 271 | 2048 | hintergrund | - | 03:8118 |
| 0F:8EB7 | 904 | 2048 | ram | - | 03:813F |
| 0F:923F | 2669 | 5120 | sprite | - | 03:8118 |
| 0F:9CAC | 653 | 2624 | sprite | - | 03:8118 |
| 0F:9F39 | 280 | 2048 | karte | - | 03:8118 |
| 0F:A051 | 922 | 2048 | karte | - | 03:8118 |
| 0F:A3EB | 46 | 128 | sprite | - | 03:8148 |
| 0F:A419 | 1405 | 2816 | sprite | - | 03:804E |
| 0F:A996 | 384 | 640 | sprite | - | 03:804E |
| 0F:AB16 | 4252 | 7520 | sprite | - | 03:8040 |
| 0F:BBB2 | 678 | 2336 | hintergrund | - | 03:8261 |
| 0F:BE58 | 26 | 128 | sprite | - | 03:8261 |
| 0F:BE72 | 260 | 288 | schrift | - | 03:8261 |
| 0F:BF76 | 1357 | 2432 | sprite | - | 03:828D |
| 0F:C4C3 | 1478 | 2432 | sprite | - | 03:8295 |
| 0F:CA89 | 1342 | 2432 | sprite | - | 03:829D |
| 0F:CFC7 | 1489 | 2432 | sprite | - | 03:82A5 |
| 0F:D598 | 200 | 2048 | karte | - | 03:8261 |
| 0F:D660 | 228 | 2048 | karte | - | 03:8261 |
| 0F:DA56 | 50 | 96 | schrift | - | 03:8479 |
| 0F:DA88 | 52 | 96 | schrift | - | 03:8490 |
| 0F:DABC | 52 | 96 | schrift | - | 03:84B1 |
| 0F:DAF0 | 39 | 96 | schrift | - | 03:84D2 |
| 0F:DB17 | 51 | 96 | schrift | - | 03:8479 |
| 0F:DB4A | 4494 | 6464 | sprite | - | 03:81A2 |
| 0F:ECD8 | 3944 | 7168 | sprite | - | 03:81A2 |
| 0F:FC40 | 304 | 2048 | karte | - | 03:819A |
| 10:9AAB | 6507 | 8192 | hintergrund | 5 | 03:8DE8 |
| 10:D440 | 5124 | 8064 | sprite | - | 03:8077 |
| 10:E844 | 5565 | 8192 | sprite | - | 03:8077 |
| 10:FE01 | 421 | 448 | sprite | - | 03:96DC |
| 11:8000 | 5690 | 7808 | hintergrund | 1 11 | 03:88BA |
| 11:963A | 4140 | 5664 | hintergrund | 1 11 | 03:88BA |
| 11:A666 | 1088 | 1504 | ram | 1 | 03:8930 |
| 11:AAA6 | 1181 | 1504 | ram | 1 | 03:8930 |
| 11:AF43 | 1244 | 1504 | ram | 1 | 03:8930 |
| 11:B41F | 110 | 128 | hintergrund | 1 | 03:88BA |
| 11:B48D | 1189 | 1376 | ram | 1 | 03:8930 |
| 11:B932 | 1276 | 1376 | ram | 1 | 03:8930 |
| 11:BE2E | 578 | 704 | hintergrund | 1 | 03:88BA |
| 11:C070 | 602 | 704 | ram | 1 | 03:8930 |
| 11:C2CA | 2084 | 2720 | hintergrund | 1 | 03:88BA |
| 11:CAEE | 104 | 1024 | karte | - | 03:8240 |
| 11:D59C | 5482 | 7136 | hintergrund | 2 11 | 03:8A3F |
| 11:EB06 | 564 | 1024 | sprite | - | 03:93FF |
| 11:ED3A | 4806 | 6272 | hintergrund | 2 | 03:8A3F |
| 12:B48C | 1678 | 2048 | ram | - | 03:8969 |
| 12:BB1A | 20 | 32 | hintergrund | 1 | 03:88BA |
| 12:BB2E | 120 | 256 | hintergrund | - | 03:8077 |
| 12:BBA6 | 1406 | 2048 | sprite | - | 03:8D05 |
| 12:C124 | 174 | 288 | sprite | - | 03:8CF8 |
| 12:C1D2 | 171 | 192 | sprite | - | 03:8CF8 |
| 12:C27D | 50 | 192 | sprite | - | 03:8D05 |
| 12:C2AF | 133 | 192 | sprite | - | 03:8D05 |
| 12:C334 | 247 | 352 | sprite | - | 03:8D05 |
| 12:C42B | 56 | 96 | sprite | 3 | 03:8261 |
| 12:C463 | 785 | 1504 | sprite | - | 03:8CD7 |
| 12:C90A | 1152 | 2112 | sprite | 3 | 03:8C50 |
| 12:CD8A | 142 | 256 | sprite | 3 | 03:8C50 |
| 12:CE18 | 812 | 1024 | sprite | 3 | 03:8C50 |
| 12:D144 | 69 | 128 | sprite | 5 | 03:8DE8 |
| 12:D189 | 870 | 1024 | sprite | 5 11 | 03:8DE8 |
| 12:D4EF | 5597 | 8192 | sprite | 6 | 03:8F10 |
| 12:EACC | 2285 | 3520 | sprite | 6 | 03:8F36 |
| 12:F3B9 | 198 | 320 | sprite | 6 | 03:8F36 |
| 12:F47F | 1492 | 2656 | sprite | 6 | 03:8F36 |
| 12:FA53 | 222 | 288 | sprite | 6 | 03:8F36 |
| 12:FB31 | 337 | 640 | hintergrund | 4 11 | 03:8D63 |
| 12:FC82 | 323 | 2048 | karte | - | 03:80B2 |
| 13:8000 | 1403 | 1952 | hintergrund | 6 | 03:8ED6 |
| 13:857B | 5128 | 8192 | hintergrund | 6 | 03:8ED6 |
| 13:9983 | 5372 | 7328 | hintergrund | 6 | 03:8ED6 |
| 13:AE7F | 489 | 864 | hintergrund | 6 | 03:8ED6 |
| 13:B068 | 516 | 864 | ram | 6 | 03:8F70 |
| 13:B26C | 4609 | 6240 | ram | 6 | 03:8F85 |
| 13:C46D | 4062 | 5856 | ram | 6 | 03:8F85 |
| 13:D44B | 4272 | 5856 | ram | 6 | 03:8F85 |
| 13:E4FB | 4157 | 5856 | ram | 6 | 03:8F85 |
| 13:F538 | 407 | 672 | hintergrund | 11 | 03:9734 |
| 13:F92A | 1679 | 2400 | ram | - | 03:9610 |
| 14:8000 | 6626 | 8192 | hintergrund | 8 | 03:9163 |
| 14:99E2 | 6433 | 7808 | hintergrund | 8 | 03:9163 |
| 14:B303 | 2906 | 3488 | hintergrund | 8 | 03:9163 |
| 14:BE5D | 1296 | 1760 | ram | 8 | 03:91E1 |
| 14:C36D | 1256 | 1760 | ram | 8 | 03:91E1 |
| 14:C855 | 1019 | 1760 | ram | 8 | 03:91E1 |
| 14:CC50 | 817 | 1760 | ram | 8 | 03:91E1 |
| 14:CF81 | 841 | 1760 | ram | 8 | 03:91E1 |
| 14:D2CA | 1298 | 1760 | ram | 8 | 03:91E1 |
| 14:D7DC | 1449 | 1760 | hintergrund | 8 | 03:9163 |
| 14:DD85 | 4719 | 6912 | hintergrund | 2 | 03:8A3F |
| 15:B296 | 7088 | 8192 | hintergrund | - | 03:8077 |
| 15:CE46 | 7106 | 8192 | hintergrund | - | 03:8077 |
| 15:FDAF | 247 | 320 | sprite | 9 | 03:9270 |
| 15:FEA6 | 335 | 2048 | karte | - | 03:80B2 |
| 16:8000 | 4953 | 7168 | hintergrund | 3 | 03:8B83 |
| 16:9359 | 614 | 928 | sprite | 3 | 03:8B83 |
| 16:95BF | 5612 | 7264 | hintergrund | 3 | 03:8B83 |
| 16:ABAB | 6375 | 8032 | hintergrund | 3 | 03:8B83 |
| 16:C492 | 6342 | 8192 | hintergrund | - | 03:8D37 |
| 16:DD58 | 2234 | 2944 | hintergrund | - | 03:8D37 |
| 16:E84D | 5462 | 8192 | hintergrund | - | 03:959A |
| 16:FDA3 | 510 | 640 | hintergrund | - | 03:959A |
| 17:8000 | 6008 | 8192 | hintergrund | 4 | 03:8D63 |
| 17:9778 | 4195 | 6848 | hintergrund | 4 | 03:8D63 |
| 17:A7DB | 2962 | 4608 | hintergrund | 4 | 03:8D63 |
| 17:B36D | 4576 | 7104 | ram | 4 | 03:8D8E |
| 17:C54D | 3810 | 6784 | ram | 4 | 03:8D8E |
| 17:D42F | 2490 | 4032 | hintergrund | 11 | 03:8DA3 |
| 17:DDE9 | 4039 | 6784 | hintergrund | - | 03:8DA3 |
| 17:EDB0 | 535 | 864 | ram | 6 | 03:8F70 |
| 17:EFC7 | 773 | 1728 | sprite | - | 03:81B5 |
| 17:F2CC | 1038 | 1728 | sprite | - | 03:81BD |
| 17:F6DA | 832 | 1728 | sprite | - | 03:81C5 |
| 17:FA1A | 923 | 1728 | sprite | - | 03:81CD |
| 17:FDB5 | 201 | 320 | sprite | - | 03:96DC |
| 18:8000 | 65 | 320 | sprite | - | 03:9AE4 |
| 18:8041 | 101 | 320 | sprite | - | 03:9AE4 |
| 18:80A6 | 94 | 320 | sprite | - | 03:9B57 |
| 18:8104 | 134 | 320 | sprite | - | 03:9B57 |
| 18:818A | 100 | 320 | sprite | - | 03:9BCA |
| 18:81EE | 165 | 320 | sprite | - | 03:9BCA |
| 18:8293 | 100 | 320 | sprite | - | 03:9C3D |
| 18:82F7 | 166 | 320 | sprite | - | 03:9C3D |
| 18:839D | 67 | 320 | sprite | - | 03:9AFB |
| 18:83E0 | 87 | 320 | sprite | - | 03:9AFB |
| 18:8437 | 72 | 320 | sprite | - | 03:9B6E |
| 18:847F | 118 | 320 | sprite | - | 03:9B6E |
| 18:84F5 | 123 | 320 | sprite | - | 03:9BE1 |
| 18:8570 | 142 | 320 | sprite | - | 03:9BE1 |
| 18:85FE | 115 | 320 | sprite | - | 03:9C54 |
| 18:8671 | 154 | 320 | sprite | - | 03:9C54 |
| 18:870B | 71 | 320 | sprite | - | 03:9B12 |
| 18:8752 | 91 | 320 | sprite | - | 03:9B12 |
| 18:87AD | 93 | 320 | sprite | - | 03:9B85 |
| 18:880A | 122 | 320 | sprite | - | 03:9B85 |
| 18:8884 | 138 | 320 | sprite | - | 03:9BF8 |
| 18:890E | 147 | 320 | sprite | - | 03:9BF8 |
| 18:89A1 | 164 | 320 | sprite | - | 03:9C6B |
| 18:8A45 | 138 | 320 | sprite | - | 03:9C6B |
| 18:8ACF | 80 | 320 | sprite | - | 03:9B29 |
| 18:8B1F | 96 | 320 | sprite | - | 03:9B29 |
| 18:8B7F | 100 | 320 | sprite | - | 03:9B9C |
| 18:8BE3 | 130 | 320 | sprite | - | 03:9B9C |
| 18:8C65 | 141 | 320 | sprite | - | 03:9C0F |
| 18:8CF2 | 162 | 320 | sprite | - | 03:9C0F |
| 18:8D94 | 148 | 320 | sprite | - | 03:9C82 |
| 18:8E28 | 172 | 320 | sprite | - | 03:9C82 |
| 18:8ED4 | 85 | 320 | sprite | - | 03:9B40 |
| 18:8F29 | 104 | 320 | sprite | - | 03:9B40 |
| 18:8F91 | 122 | 320 | sprite | - | 03:9BB3 |
| 18:900B | 140 | 320 | sprite | - | 03:9BB3 |
| 18:9097 | 151 | 320 | sprite | - | 03:9C26 |
| 18:912E | 164 | 320 | sprite | - | 03:9C26 |
| 18:91D2 | 147 | 320 | sprite | - | 03:9C99 |
| 18:9265 | 177 | 320 | sprite | - | 03:9C99 |
| 18:9316 | 34 | 256 | sprite | - | 03:9AE4 |
| 18:9338 | 42 | 256 | sprite | - | 03:9AE4 |
| 18:9362 | 39 | 256 | sprite | - | 03:9B57 |
| 18:9389 | 69 | 256 | sprite | - | 03:9B57 |
| 18:93CE | 59 | 256 | sprite | - | 03:9BCA |
| 18:9409 | 72 | 256 | sprite | - | 03:9BCA |
| 18:9451 | 55 | 256 | sprite | - | 03:9C3D |
| 18:9488 | 67 | 256 | sprite | - | 03:9C3D |
| 18:94CB | 32 | 256 | sprite | - | 03:9AFB |
| 18:94EB | 33 | 256 | sprite | - | 03:9AFB |
| 18:950C | 43 | 256 | sprite | - | 03:9B6E |
| 18:9537 | 46 | 256 | sprite | - | 03:9B6E |
| 18:9565 | 55 | 256 | sprite | - | 03:9BE1 |
| 18:959C | 51 | 256 | sprite | - | 03:9BE1 |
| 18:95CF | 60 | 256 | sprite | - | 03:9C54 |
| 18:960B | 37 | 256 | sprite | - | 03:9C54 |
| 18:9630 | 38 | 256 | sprite | - | 03:9B12 |
| 18:9656 | 34 | 256 | sprite | - | 03:9B12 |
| 18:9678 | 49 | 256 | sprite | - | 03:9B85 |
| 18:96A9 | 41 | 256 | sprite | - | 03:9B85 |
| 18:96D2 | 73 | 256 | sprite | - | 03:9BF8 |
| 18:971B | 42 | 256 | sprite | - | 03:9BF8 |
| 18:9745 | 69 | 256 | sprite | - | 03:9C6B |
| 18:978A | 42 | 256 | sprite | - | 03:9C6B |
| 18:97B4 | 43 | 256 | sprite | - | 03:9B29 |
| 18:97DF | 39 | 256 | sprite | - | 03:9B29 |
| 18:9806 | 53 | 256 | sprite | - | 03:9B9C |
| 18:983B | 58 | 256 | sprite | - | 03:9B9C |
| 18:9875 | 59 | 256 | sprite | - | 03:9C0F |
| 18:98B0 | 71 | 256 | sprite | - | 03:9C0F |
| 18:98F7 | 61 | 256 | sprite | - | 03:9C82 |
| 18:9934 | 72 | 256 | sprite | - | 03:9C82 |
| 18:997C | 46 | 256 | sprite | - | 03:9B40 |
| 18:99AA | 45 | 256 | sprite | - | 03:9B40 |
| 18:99D7 | 49 | 256 | sprite | - | 03:9BB3 |
| 18:9A08 | 68 | 256 | sprite | - | 03:9BB3 |
| 18:9A4C | 50 | 256 | sprite | - | 03:9C26 |
| 18:9A7E | 87 | 256 | sprite | - | 03:9C26 |
| 18:9AD5 | 52 | 256 | sprite | - | 03:9C99 |
| 18:9B09 | 81 | 256 | sprite | - | 03:9C99 |
| 18:9B5A | 41 | 128 | sprite | - | 03:9CB0 |
| 18:9B83 | 39 | 128 | sprite | - | 03:9CB0 |
| 18:9BAA | 48 | 128 | sprite | - | 03:9CBD |
| 18:9BDA | 47 | 128 | sprite | - | 03:9CBD |
| 18:9C09 | 58 | 128 | sprite | - | 03:9CCA |
| 18:9C43 | 58 | 128 | sprite | - | 03:9CCA |
| 18:9C7D | 69 | 128 | sprite | - | 03:9CD7 |
| 18:9CC2 | 70 | 128 | sprite | - | 03:9CD7 |
| 18:9D08 | 70 | 320 | sprite | - | 03:9CE4 |
| 18:9D4E | 95 | 320 | sprite | - | 03:9CE4 |
| 18:9DAD | 81 | 320 | sprite | - | 03:9D6E |
| 18:9DFE | 113 | 320 | sprite | - | 03:9D6E |
| 18:9E6F | 119 | 320 | sprite | - | 03:9DF8 |
| 18:9EE6 | 128 | 320 | sprite | - | 03:9DF8 |
| 18:9F66 | 181 | 320 | sprite | - | 03:9E82 |
| 18:A01B | 171 | 320 | sprite | - | 03:9E82 |
| 18:A0C6 | 65 | 320 | sprite | - | 03:9CFB |
| 18:A107 | 92 | 320 | sprite | - | 03:9CFB |
| 18:A163 | 76 | 320 | sprite | - | 03:9D85 |
| 18:A1AF | 105 | 320 | sprite | - | 03:9D85 |
| 18:A218 | 100 | 320 | sprite | - | 03:9E0F |
| 18:A27C | 124 | 320 | sprite | - | 03:9E0F |
| 18:A2F8 | 162 | 320 | sprite | - | 03:9E99 |
| 18:A39A | 172 | 320 | sprite | - | 03:9E99 |
| 18:A446 | 73 | 320 | sprite | - | 03:9D12 |
| 18:A48F | 89 | 320 | sprite | - | 03:9D12 |
| 18:A4E8 | 90 | 320 | sprite | - | 03:9D9C |
| 18:A542 | 90 | 320 | sprite | - | 03:9D9C |
| 18:A59C | 114 | 320 | sprite | - | 03:9E26 |
| 18:A60E | 100 | 320 | sprite | - | 03:9E26 |
| 18:A672 | 171 | 320 | sprite | - | 03:9EB0 |
| 18:A71D | 168 | 320 | sprite | - | 03:9EB0 |
| 18:A7C5 | 78 | 320 | sprite | - | 03:9D29 |
| 18:A813 | 87 | 320 | sprite | - | 03:9D29 |
| 18:A86A | 90 | 320 | sprite | - | 03:9DB3 |
| 18:A8C4 | 97 | 320 | sprite | - | 03:9DB3 |
| 18:A925 | 115 | 320 | sprite | - | 03:9E3D |
| 18:A998 | 123 | 320 | sprite | - | 03:9E3D |
| 18:AA13 | 172 | 320 | sprite | - | 03:9EC7 |
| 18:AABF | 169 | 320 | sprite | - | 03:9EC7 |
| 18:AB68 | 89 | 320 | sprite | - | 03:9D40 |
| 18:ABC1 | 81 | 320 | sprite | - | 03:9D40 |
| 18:AC12 | 104 | 320 | sprite | - | 03:9DCA |
| 18:AC7A | 103 | 320 | sprite | - | 03:9DCA |
| 18:ACE1 | 134 | 320 | sprite | - | 03:9E54 |
| 18:AD67 | 132 | 320 | sprite | - | 03:9E54 |
| 18:ADEB | 190 | 320 | sprite | - | 03:9EDE |
| 18:AEA9 | 181 | 320 | sprite | - | 03:9EDE |
| 18:AF5E | 93 | 320 | sprite | - | 03:9D57 |
| 18:AFBB | 82 | 320 | sprite | - | 03:9D57 |
| 18:B00D | 99 | 320 | sprite | - | 03:9DE1 |
| 18:B070 | 85 | 320 | sprite | - | 03:9DE1 |
| 18:B0C5 | 124 | 320 | sprite | - | 03:9E6B |
| 18:B141 | 97 | 320 | sprite | - | 03:9E6B |
| 18:B1A2 | 161 | 320 | sprite | - | 03:9EF5 |
| 18:B243 | 196 | 320 | sprite | - | 03:9EF5 |
| 18:B307 | 85 | 256 | sprite | - | 03:9CE4 |
| 18:B35C | 66 | 256 | sprite | - | 03:9CE4 |
| 18:B39E | 108 | 256 | sprite | - | 03:9D6E |
| 18:B40A | 99 | 256 | sprite | - | 03:9D6E |
| 18:B46D | 120 | 256 | sprite | - | 03:9DF8 |
| 18:B4E5 | 128 | 256 | sprite | - | 03:9DF8 |
| 18:B565 | 140 | 256 | sprite | - | 03:9E82 |
| 18:B5F1 | 144 | 256 | sprite | - | 03:9E82 |
| 18:B681 | 56 | 256 | sprite | - | 03:9CFB |
| 18:B6B9 | 64 | 256 | sprite | - | 03:9CFB |
| 18:B6F9 | 74 | 256 | sprite | - | 03:9D85 |
| 18:B743 | 104 | 256 | sprite | - | 03:9D85 |
| 18:B7AB | 100 | 256 | sprite | - | 03:9E0F |
| 18:B80F | 123 | 256 | sprite | - | 03:9E0F |
| 18:B88A | 136 | 256 | sprite | - | 03:9E99 |
| 18:B912 | 123 | 256 | sprite | - | 03:9E99 |
| 18:B98D | 58 | 256 | sprite | - | 03:9D12 |
| 18:B9C7 | 62 | 256 | sprite | - | 03:9D12 |
| 18:BA05 | 68 | 256 | sprite | - | 03:9D9C |
| 18:BA49 | 106 | 256 | sprite | - | 03:9D9C |
| 18:BAB3 | 96 | 256 | sprite | - | 03:9E26 |
| 18:BB13 | 120 | 256 | sprite | - | 03:9E26 |
| 18:BB8B | 129 | 256 | sprite | - | 03:9EB0 |
| 18:BC0C | 117 | 256 | sprite | - | 03:9EB0 |
| 18:BC81 | 66 | 256 | sprite | - | 03:9D29 |
| 18:BCC3 | 66 | 256 | sprite | - | 03:9D29 |
| 18:BD05 | 91 | 256 | sprite | - | 03:9DB3 |
| 18:BD60 | 99 | 256 | sprite | - | 03:9DB3 |
| 18:BDC3 | 108 | 256 | sprite | - | 03:9E3D |
| 18:BE2F | 126 | 256 | sprite | - | 03:9E3D |
| 18:BEAD | 128 | 256 | sprite | - | 03:9EC7 |
| 18:BF2D | 132 | 256 | sprite | - | 03:9EC7 |
| 18:BFB1 | 71 | 256 | sprite | - | 03:9D40 |
| 18:BFF8 | 83 | 256 | sprite | - | 03:9D40 |
| 18:C04B | 103 | 256 | sprite | - | 03:9DCA |
| 18:C0B2 | 106 | 256 | sprite | - | 03:9DCA |
| 18:C11C | 131 | 256 | sprite | - | 03:9E54 |
| 18:C19F | 130 | 256 | sprite | - | 03:9E54 |
| 18:C221 | 141 | 256 | sprite | - | 03:9EDE |
| 18:C2AE | 146 | 256 | sprite | - | 03:9EDE |
| 18:C340 | 69 | 256 | sprite | - | 03:9D57 |
| 18:C385 | 54 | 256 | sprite | - | 03:9D57 |
| 18:C3BB | 90 | 256 | sprite | - | 03:9DE1 |
| 18:C415 | 96 | 256 | sprite | - | 03:9DE1 |
| 18:C475 | 111 | 256 | sprite | - | 03:9E6B |
| 18:C4E4 | 104 | 256 | sprite | - | 03:9E6B |
| 18:C54C | 117 | 256 | sprite | - | 03:9EF5 |
| 18:C5C1 | 131 | 256 | sprite | - | 03:9EF5 |
| 18:C644 | 46 | 128 | sprite | 8 | 03:91A2 |
| 18:C672 | 109 | 128 | sprite | 8 | 03:91A2 |
| 18:C6DF | 168 | 256 | sprite | 8 | 03:91A2 |
| 18:C787 | 1553 | 2816 | sprite | 8 | 03:91A2 |
| 18:CD98 | 2721 | 3520 | sprite | 8 | 03:9163 |
| 18:D839 | 1920 | 3328 | ram | 8 | 03:91E1 |
| 18:DFB9 | 2962 | 3840 | sprite | - | 03:921A |
| 18:EB4B | 328 | 448 | sprite | - | 03:9222 |
| 18:EC93 | 321 | 448 | sprite | - | 03:9222 |
| 18:EDD4 | 777 | 1024 | ram | 0 | 03:8721 |
| 18:F0DD | 115 | 2048 | karte | - | 03:80B2 |
| 18:F150 | 3722 | 5632 | hintergrund | - | 03:93ED |
| 19:8000 | 40 | 64 | sprite | - | 03:85CB |
| 19:8028 | 29 | 64 | sprite | - | 03:85CB |
| 19:8045 | 333 | 384 | ram | - | 03:80E7 |
| 19:8192 | 455 | 1088 | sprite | - | 03:8508 |
| 19:8359 | 32 | 64 | sprite | - | 03:8508 |
| 19:8379 | 382 | 1152 | sprite | - | 03:8515 |
| 19:84F7 | 38 | 128 | sprite | - | 03:8515 |
| 19:851D | 474 | 1216 | sprite | - | 03:8522 |
| 19:86F7 | 50 | 192 | sprite | - | 03:8522 |
| 19:8729 | 472 | 1152 | sprite | - | 03:852F |
| 19:8901 | 54 | 128 | sprite | - | 03:852F |
| 19:8937 | 501 | 1216 | sprite | - | 03:853C |
| 19:8B2C | 87 | 192 | sprite | - | 03:853C |
| 19:8B83 | 516 | 1216 | sprite | - | 03:8549 |
| 19:8D87 | 88 | 192 | sprite | - | 03:8549 |
| 19:8DDF | 561 | 1280 | sprite | - | 03:8556 |
| 19:9010 | 122 | 256 | sprite | - | 03:8556 |
| 19:908A | 489 | 1216 | sprite | - | 03:8563 |
| 19:9273 | 87 | 192 | sprite | - | 03:8563 |
| 19:92CA | 513 | 1216 | sprite | - | 03:8570 |
| 19:94CB | 81 | 192 | sprite | - | 03:8570 |
| 19:951C | 545 | 1280 | sprite | - | 03:857D |
| 19:973D | 113 | 256 | sprite | - | 03:857D |
| 19:97AE | 523 | 1280 | sprite | - | 03:858A |
| 19:99B9 | 84 | 256 | sprite | - | 03:858A |
| 19:9A0D | 456 | 1280 | sprite | - | 03:8597 |
| 19:9BD5 | 124 | 256 | sprite | - | 03:8597 |
| 19:9C51 | 496 | 1216 | sprite | - | 03:85A4 |
| 19:9E41 | 73 | 192 | sprite | - | 03:85A4 |
| 19:9E8A | 464 | 1088 | sprite | - | 03:85B1 |
| 19:A05A | 18 | 64 | sprite | - | 03:85B1 |
| 19:A06C | 434 | 1216 | sprite | - | 03:85BE |
| 19:A21E | 58 | 192 | sprite | - | 03:85BE |
| 19:A258 | 93 | 320 | sprite | - | 03:9750 |
| 19:A2B5 | 98 | 320 | sprite | - | 03:9750 |
| 19:A317 | 117 | 320 | sprite | - | 03:9791 |
| 19:A38C | 113 | 320 | sprite | - | 03:9791 |
| 19:A3FD | 178 | 320 | sprite | - | 03:97D2 |
| 19:A4AF | 166 | 320 | sprite | - | 03:97D2 |
| 19:A555 | 180 | 320 | sprite | - | 03:9813 |
| 19:A609 | 169 | 320 | sprite | - | 03:9813 |
| 19:A6B2 | 67 | 320 | sprite | - | 03:975D |
| 19:A6F5 | 58 | 320 | sprite | - | 03:975D |
| 19:A72F | 90 | 320 | sprite | - | 03:979E |
| 19:A789 | 82 | 320 | sprite | - | 03:979E |
| 19:A7DB | 116 | 320 | sprite | - | 03:97DF |
| 19:A84F | 108 | 320 | sprite | - | 03:97DF |
| 19:A8BB | 99 | 320 | sprite | - | 03:9820 |
| 19:A91E | 133 | 320 | sprite | - | 03:9820 |
| 19:A9A3 | 60 | 320 | sprite | - | 03:976A |
| 19:A9DF | 64 | 320 | sprite | - | 03:976A |
| 19:AA1F | 87 | 320 | sprite | - | 03:97AB |
| 19:AA76 | 84 | 320 | sprite | - | 03:97AB |
| 19:AACA | 126 | 320 | sprite | - | 03:97EC |
| 19:AB48 | 101 | 320 | sprite | - | 03:97EC |
| 19:ABAD | 139 | 320 | sprite | - | 03:982D |
| 19:AC38 | 118 | 320 | sprite | - | 03:982D |
| 19:ACAE | 88 | 320 | sprite | - | 03:9777 |
| 19:AD06 | 71 | 320 | sprite | - | 03:9777 |
| 19:AD4D | 104 | 320 | sprite | - | 03:97B8 |
| 19:ADB5 | 106 | 320 | sprite | - | 03:97B8 |
| 19:AE1F | 136 | 320 | sprite | - | 03:97F9 |
| 19:AEA7 | 145 | 320 | sprite | - | 03:97F9 |
| 19:AF38 | 142 | 320 | sprite | - | 03:983A |
| 19:AFC6 | 179 | 320 | sprite | - | 03:983A |
| 19:B079 | 104 | 320 | sprite | - | 03:9784 |
| 19:B0E1 | 102 | 320 | sprite | - | 03:9784 |
| 19:B147 | 121 | 320 | sprite | - | 03:97C5 |
| 19:B1C0 | 131 | 320 | sprite | - | 03:97C5 |
| 19:B243 | 171 | 320 | sprite | - | 03:9806 |
| 19:B2EE | 175 | 320 | sprite | - | 03:9806 |
| 19:B39D | 156 | 320 | sprite | - | 03:9847 |
| 19:B439 | 195 | 320 | sprite | - | 03:9847 |
| 19:B4FC | 38 | 320 | sprite | - | 03:9854 |
| 19:B522 | 130 | 320 | sprite | - | 03:9854 |
| 19:B5A4 | 42 | 320 | sprite | - | 03:9861 |
| 19:B5CE | 151 | 320 | sprite | - | 03:9861 |
| 19:B665 | 65 | 320 | sprite | - | 03:986E |
| 19:B6A6 | 177 | 320 | sprite | - | 03:986E |
| 19:B757 | 80 | 320 | sprite | - | 03:987B |
| 19:B7A7 | 159 | 320 | sprite | - | 03:987B |
| 19:B846 | 102 | 320 | sprite | - | 03:9888 |
| 19:B8AC | 100 | 320 | sprite | - | 03:9888 |
| 19:B910 | 143 | 320 | sprite | - | 03:9912 |
| 19:B99F | 108 | 320 | sprite | - | 03:9912 |
| 19:BA0B | 160 | 320 | sprite | - | 03:999C |
| 19:BAAB | 138 | 320 | sprite | - | 03:999C |
| 19:BB35 | 205 | 320 | sprite | - | 03:9A26 |
| 19:BC02 | 158 | 320 | sprite | - | 03:9A26 |
| 19:BCA0 | 103 | 320 | sprite | - | 03:989F |
| 19:BD07 | 102 | 320 | sprite | - | 03:989F |
| 19:BD6D | 139 | 320 | sprite | - | 03:9929 |
| 19:BDF8 | 109 | 320 | sprite | - | 03:9929 |
| 19:BE65 | 155 | 320 | sprite | - | 03:99B3 |
| 19:BF00 | 137 | 320 | sprite | - | 03:99B3 |
| 19:BF89 | 199 | 320 | sprite | - | 03:9A3D |
| 19:C050 | 164 | 320 | sprite | - | 03:9A3D |
| 19:C0F4 | 116 | 320 | sprite | - | 03:98B6 |
| 19:C168 | 99 | 320 | sprite | - | 03:98B6 |
| 19:C1CB | 154 | 320 | sprite | - | 03:9940 |
| 19:C265 | 113 | 320 | sprite | - | 03:9940 |
| 19:C2D6 | 175 | 320 | sprite | - | 03:99CA |
| 19:C385 | 148 | 320 | sprite | - | 03:99CA |
| 19:C419 | 228 | 320 | sprite | - | 03:9A54 |
| 19:C4FD | 190 | 320 | sprite | - | 03:9A54 |
| 19:C5BB | 108 | 320 | sprite | - | 03:98CD |
| 19:C627 | 104 | 320 | sprite | - | 03:98CD |
| 19:C68F | 156 | 320 | sprite | - | 03:9957 |
| 19:C72B | 111 | 320 | sprite | - | 03:9957 |
| 19:C79A | 189 | 320 | sprite | - | 03:99E1 |
| 19:C857 | 154 | 320 | sprite | - | 03:99E1 |
| 19:C8F1 | 234 | 320 | sprite | - | 03:9A6B |
| 19:C9DB | 193 | 320 | sprite | - | 03:9A6B |
| 19:CA9C | 109 | 320 | sprite | - | 03:98E4 |
| 19:CB09 | 95 | 320 | sprite | - | 03:98E4 |
| 19:CB68 | 162 | 320 | sprite | - | 03:996E |
| 19:CC0A | 119 | 320 | sprite | - | 03:996E |
| 19:CC81 | 192 | 320 | sprite | - | 03:99F8 |
| 19:CD41 | 155 | 320 | sprite | - | 03:99F8 |
| 19:CDDC | 221 | 320 | sprite | - | 03:9A82 |
| 19:CEB9 | 183 | 320 | sprite | - | 03:9A82 |
| 19:CF70 | 103 | 320 | sprite | - | 03:98FB |
| 19:CFD7 | 112 | 320 | sprite | - | 03:98FB |
| 19:D047 | 139 | 320 | sprite | - | 03:9985 |
| 19:D0D2 | 142 | 320 | sprite | - | 03:9985 |
| 19:D160 | 172 | 320 | sprite | - | 03:9A0F |
| 19:D20C | 202 | 320 | sprite | - | 03:9A0F |
| 19:D2D6 | 199 | 320 | sprite | - | 03:9A99 |
| 19:D39D | 224 | 320 | sprite | - | 03:9A99 |
| 19:D47D | 67 | 256 | sprite | - | 03:9888 |
| 19:D4C0 | 66 | 256 | sprite | - | 03:9888 |
| 19:D502 | 94 | 256 | sprite | - | 03:9912 |
| 19:D560 | 88 | 256 | sprite | - | 03:9912 |
| 19:D5B8 | 121 | 256 | sprite | - | 03:999C |
| 19:D631 | 111 | 256 | sprite | - | 03:999C |
| 19:D6A0 | 167 | 256 | sprite | - | 03:9A26 |
| 19:D747 | 121 | 256 | sprite | - | 03:9A26 |
| 19:D7C0 | 65 | 256 | sprite | - | 03:989F |
| 19:D801 | 67 | 256 | sprite | - | 03:989F |
| 19:D844 | 104 | 256 | sprite | - | 03:9929 |
| 19:D8AC | 88 | 256 | sprite | - | 03:9929 |
| 19:D904 | 139 | 256 | sprite | - | 03:99B3 |
| 19:D98F | 115 | 256 | sprite | - | 03:99B3 |
| 19:DA02 | 165 | 256 | sprite | - | 03:9A3D |
| 19:DAA7 | 143 | 256 | sprite | - | 03:9A3D |
| 19:DB36 | 69 | 256 | sprite | - | 03:98B6 |
| 19:DB7B | 67 | 256 | sprite | - | 03:98B6 |
| 19:DBBE | 111 | 256 | sprite | - | 03:9940 |
| 19:DC2D | 91 | 256 | sprite | - | 03:9940 |
| 19:DC88 | 145 | 256 | sprite | - | 03:99CA |
| 19:DD19 | 109 | 256 | sprite | - | 03:99CA |
| 19:DD86 | 162 | 256 | sprite | - | 03:9A54 |
| 19:DE28 | 149 | 256 | sprite | - | 03:9A54 |
| 19:DEBD | 67 | 256 | sprite | - | 03:98CD |
| 19:DF00 | 67 | 256 | sprite | - | 03:98CD |
| 19:DF43 | 119 | 256 | sprite | - | 03:9957 |
| 19:DFBA | 97 | 256 | sprite | - | 03:9957 |
| 19:E01B | 146 | 256 | sprite | - | 03:99E1 |
| 19:E0AD | 120 | 256 | sprite | - | 03:99E1 |
| 19:E125 | 171 | 256 | sprite | - | 03:9A6B |
| 19:E1D0 | 144 | 256 | sprite | - | 03:9A6B |
| 19:E260 | 69 | 256 | sprite | - | 03:98E4 |
| 19:E2A5 | 67 | 256 | sprite | - | 03:98E4 |
| 19:E2E8 | 123 | 256 | sprite | - | 03:996E |
| 19:E363 | 104 | 256 | sprite | - | 03:996E |
| 19:E3CB | 152 | 256 | sprite | - | 03:99F8 |
| 19:E463 | 128 | 256 | sprite | - | 03:99F8 |
| 19:E4E3 | 182 | 256 | sprite | - | 03:9A82 |
| 19:E599 | 133 | 256 | sprite | - | 03:9A82 |
| 19:E61E | 66 | 256 | sprite | - | 03:98FB |
| 19:E660 | 68 | 256 | sprite | - | 03:98FB |
| 19:E6A4 | 95 | 256 | sprite | - | 03:9985 |
| 19:E703 | 93 | 256 | sprite | - | 03:9985 |
| 19:E760 | 126 | 256 | sprite | - | 03:9A0F |
| 19:E7DE | 87 | 256 | sprite | - | 03:9A0F |
| 19:E835 | 181 | 256 | sprite | - | 03:9A99 |
| 19:E8EA | 130 | 256 | sprite | - | 03:9A99 |
| 19:E96C | 4 | 192 | sprite | - | 03:9AB0 |
| 19:E970 | 51 | 192 | sprite | - | 03:9AB0 |
| 19:E9A3 | 4 | 192 | sprite | - | 03:9ABD |
| 19:E9A7 | 64 | 192 | sprite | - | 03:9ABD |
| 19:E9E7 | 4 | 192 | sprite | - | 03:9ACA |
| 19:E9EB | 64 | 192 | sprite | - | 03:9ACA |
| 19:EA2B | 27 | 192 | sprite | - | 03:9AD7 |
| 19:EA46 | 67 | 192 | sprite | - | 03:9AD7 |
| 19:EA89 | 4510 | 5984 | hintergrund | 5 | 03:8DE8 |
| 19:FC27 | 567 | 672 | hintergrund | 7 | 03:8FFE |
| 19:FE5E | 116 | 288 | sprite | 7 | 03:9056 |
| 19:FED2 | 121 | 2048 | karte | - | 03:80B2 |
| 1A:F007 | 3739 | 5056 | sprite | - | 03:8DA3 |
| 1A:FEA2 | 291 | 320 | sprite | 9 | 03:9270 |
| 1B:F5D6 | 531 | 896 | ram | - | 03:82B6 |
| 1B:F7E9 | 1772 | 3200 | ram | - | 03:878A |
| 1E:C1E1 | 3126 | 6912 | sprite | - | 03:9110 |
| 1E:CE17 | 4097 | 5760 | hintergrund | 10 11 | 03:944A |
| 1E:DEC7 | 329 | 2048 | karte | - | 03:80B2 |
| 1E:E010 | 1043 | 1600 | sprite | 9 | 03:9270 |
| 1E:E423 | 41 | 128 | sprite | 9 | 03:92C6 |
| 1E:E44C | 415 | 512 | sprite | 9 | 03:92C6 |
| 1E:E5EB | 281 | 384 | sprite | 9 | 03:92C6 |
| 1E:E704 | 1228 | 1856 | sprite | 9 | 03:9270 |
| 1E:EBD0 | 677 | 1216 | sprite | 9 | 03:9270 |
| 1E:EE75 | 108 | 192 | sprite | 9 | 03:9270 |
| 1E:EEE1 | 3375 | 5376 | sprite | - | 03:93FF |
| 1E:FC10 | 161 | 256 | sprite | - | 03:93FF |
| 1F:A5F3 | 218 | 800 | hintergrund | - | 03:8077 |
| 1F:A6CD | 321 | 352 | hintergrund | 8 | 03:9163 |
| 1F:A80E | 60 | 128 | sprite | - | 03:85F8 |
| 1F:A84A | 26 | 128 | sprite | - | 03:85F8 |
| 1F:A864 | 136 | 160 | sprite | - | 03:85F8 |
| 1F:A8EC | 110 | 128 | sprite | - | 03:85F8 |
| 1F:A95A | 157 | 160 | sprite | - | 03:860F |
| 1F:A9F7 | 129 | 128 | sprite | - | 03:860F |
| 1F:AA78 | 134 | 160 | sprite | - | 03:8626 |
| 1F:AAFE | 107 | 128 | sprite | - | 03:8626 |
| 1F:AB69 | 155 | 160 | sprite | - | 03:863D |
| 1F:AC04 | 123 | 128 | sprite | - | 03:863D |
| 1F:AC7F | 73 | 96 | sprite | - | 03:8654 |
| 1F:ACC8 | 56 | 64 | sprite | - | 03:8654 |
