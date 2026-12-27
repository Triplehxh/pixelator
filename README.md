# Pixelator

A web app that turns images into bead patterns and sends them over Bluetooth to the **smART Pixelator 2.0**, the LED board that lights up where each bead goes.

**Open it:** https://triplehxh.github.io/pixelator/

[Deutsch weiter unten](#deutsch)

## Features

- Find images online (Openverse, freely licensed), choose one from the gallery, or take a photo
- Four modes, shown as small previews to tap: bead template (detects the bead grid of a pattern), pixel art, photo, dithered photo
- 1 to 4 plates (up to 48 × 48), align with one tap, zoom, brightness, contrast, saturation
- Limit the number of colours, mirror for the ironing side, rotate by 90°
- Device colours or Hama Midi colours, with "My beads" so only the colours you own are used
- Edit mode with pen, picker, fill and eraser, plus two-finger zoom
- "As it lights up" preview of what the LEDs really show
- Step by step on the device: colour by colour, building up, or row by row
- Remembers your progress and reopens where you stopped
- Save designs in the browser or as a file, share or print a template with a shopping list
- English and German, light and dark mode, installable on the home screen

## Use on a phone

1. Open the address above in **Chrome** on Android (Web Bluetooth does not work in Safari on iPhone).
2. Menu (⋮) → **Add to home screen** / **Install app**.
3. Tap **Connect** and pick `smART_pixelator2.0`.

The Pixelator accepts one connection at a time. If another phone is still connected, it will not show up.

## Files

Everything is in `index.html`. `manifest.webmanifest`, `sw.js` and the icons make it installable and usable offline.

---

## Deutsch

Eine Web-App, die Bilder in Perlenmotive umwandelt und sie per Bluetooth an den **smART Pixelator 2.0** sendet. Die Sprache stellst du oben rechts um (**DE** / **EN**).

**Am Handy:** Die Adresse oben in **Chrome** öffnen, dann Menü (⋮) → **Zum Startbildschirm hinzufügen**. Anschließend auf **Verbinden** tippen und `smART_pixelator2.0` wählen.

Der Pixelator nimmt nur eine Verbindung gleichzeitig an. Ist noch ein anderes Handy verbunden, wird er nicht gefunden.
