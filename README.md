# Custom Keyboard

[![View PCB on KiCanvas](https://hack.club/pcb-badge)](https://kicanvas.org/?repo=https://github.com/BrunoGG69/Custom-Keyboard/tree/main/pcb)

![Hero shot](assets/images/collage/hero.png)

I am building a custom keyboard. For this project, I had a few requirements:
- No numpad
- Function key needs to be present
- Has to have a rotary encoder to control volume
- Mechanical Switches


## Why I made this
I wanted to build this keyboard because I wanted a mechanical keyboard which was simple and has everything that
I needed from it, like a rotary encoder for volume controls and a full function row.

## Features
- TKL Layout
- QMK Firmware
- EC11 Rotary Encoder
- Cool PCB Artwork

## Pictures
![PCB Artwork](assets/images/collage/pcb_artwork.png)
![PCB Front and Back](assets/images/collage/pcb_front_back.png)

[//]: # (## 3D Model)

[//]: # (![Full 3D model]&#40;assets/images/3d_full.png&#41;)

[//]: # ()
[//]: # (- STEP file: `cad/<name>.step`)

[//]: # (- CAD source: `cad/<name>.f3d`)

## PCB

<table>
  <tr><th>Schematic</th><th>PCB (front)</th><th>PCB (back)</th></tr>
  <tr>
    <td><img src="assets/images/screenshots/sch-1.jpg" width="300"></td>
    <td><img src="assets/images/screenshots/pcb-1.png" width="300"></td>
    <td><img src="assets/images/screenshots/pcb-2.png" width="300"></td>
  </tr>
</table>

- KiCad project: `pcb/Custom-Keyboard.kicad_pro`
- Gerbers: `pcb/production/gerber.zip`
- All symbols, footprints and 3D models are bundled in `pcb/lib/`

[//]: # (## Firmware)

[//]: # (- Source: `firmware/`)

[//]: # (- Flashing:)

[//]: # (  1. <!-- step -->)

[//]: # (  2. <!-- step -->)

## Repository Structure
```
Custom-Keyboard/
├── README.md
├── assets/
│   ├── images/
│   │   ├── collage/         README collages (hero, PCB front/back, artwork, schematic + layout)
│   │   └── screenshots/     raw KiCad screenshots and renders
│   └── pcb_art/
│       ├── compass/         compass rose SVG used on the back silkscreen
│       ├── logo/            BrunoGG logo (PNG + SVG)
│       └── map/             Hyderabad map art (PNG + SVG)
├── cad/
│   └── Custom-Keyboard-pcb.step   3D model of the assembled PCB
└── pcb/
    ├── Custom-Keyboard.kicad_pro
    ├── Custom-Keyboard.kicad_sch
    ├── Custom-Keyboard.kicad_pcb
    ├── fp-lib-table
    ├── sym-lib-table
    ├── fabrication-toolkit-options.json
    ├── lib/
    │   ├── Keyboard.kicad_sym   all schematic symbols
    │   ├── Keyboard.pretty/     all footprints (switches, diodes, Pico, encoder, M2 holes, logo)
    │   └── 3dmodels/            STEP models used by the footprints
    └── production/
        ├── gerber.zip           gerbers + drill files
        ├── bom.csv              assembly BOM (diodes, LCSC C81598)
        ├── positions.csv        pick-and-place for the diodes (bottom side)
        ├── designators.csv
        └── netlist.ipc
```
