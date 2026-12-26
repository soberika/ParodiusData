# Remaster: Idee für später

Stand 2026-12-26: vorgemerkt, wird vorerst **nicht** umgesetzt. Am Spiel wurde dafür nichts geändert.

## Richtung

- Sauberer, aber originalgetreu, und der Pixel-Look bleibt.
- Feinere Pixel mit mehr Details: 512 x 448 statt 256 x 224.
- Klare Farbflächen, dünne dunkle Umrisse, wenige Farben. Vorbild: Needy Girl Overdose.

## Was wir ausprobiert haben

Bilder und Skripte liegen in `grafiken/vergleich_4x/` (nicht in Git, weil Spielinhalt).

| Versuch | Ergebnis |
|---|---|
| Glättungsfilter, 4-fach (`vergleich.png`) | verworfen, der Pixel-Look geht verloren |
| Berechnete Szene mit 2- und 3-fach feineren Pixeln (`beispiel_pixelart.png`) | verworfen |
| Pinguin neu gezeichnet, 2-fach (`probe_pinguin.png`) | Richtung vorgemerkt |

## Was dafür nötig wäre

- Alle Figuren und Hintergründe neu zeichnen. Das ist die meiste Arbeit.
- Bildausgabe umbauen: Der Host in `tools/snesrecomp-src` lässt höchstens 240 Zeilen zu und hat `render_scale = 1` fest.
- Das Zeichnen je Zeile ist über `snes_beam_frame_driver_draw_ppu_frame_observed` erreichbar. `comp.py` setzt acht Testbilder aus Level 1 bildpunktgenau aus Grafikspeicher und Registern zusammen.
- Offen: Geschwindigkeit im laufenden Spiel, andere Level.
