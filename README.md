# Cable Tag Generator

Make a custom cable name tag: type a name, preview it in 3D, and download an STL to print.
Based on the [Charger Cable Tag](https://www.printables.com/model/49253-charger-cable-tag) model on Printables.

**Use it here: https://chico-cisco.github.io/cable-tag-generator/**

## How to use

1. Type a name. The preview updates as you type.
2. Click **Download STL**. You get one file with 4 bodies: two tag halves and two text inlays.
3. In Bambu Studio, OrcaSlicer or PrusaSlicer, use **Split to parts** and give the inlays a second colour.
4. Print both halves, lay the cable in half A (slots), put half B (pins) on top and tap it with a light hammer to lock it.

The **section view** (the blue plane across the cable) shows the cut through the tag and flags
areas that may print badly: walls thinner than 1 or 2 line widths, steep overhangs and, in
assembled view, how tight the snap fit is. Tune it under **Advanced dimensions**.
Use **Save project** to keep a set of names and settings and open it again later.

## Privacy

Everything runs in your browser. Names, fonts and settings are never uploaded and nothing is
stored by the site. Files are saved only to your Downloads folder. When the page opens it loads
its open-source libraries from cdn.jsdelivr.net.

## Licence

The code is released under the [MIT License](LICENSE). The bundled fonts (Fraunces and Inter)
keep their own SIL Open Font License (`fonts/`).

## Credits

- Tag design: original Fusion 360 model "Charger Cable Tag" (Printables model 49253).
- Default font: [Fraunces](https://github.com/undercasetype/Fraunces) 9pt SuperSoft Black, © The Fraunces Project Authors, SIL Open Font License 1.1 (`fonts/Fraunces-OFL.txt`).
- Interface font: [Inter](https://rsms.me/inter/), © The Inter Project Authors, SIL Open Font License 1.1 (`fonts/Inter-OFL.txt`).
- [three.js](https://threejs.org) (MIT), 3D preview.
- [opentype.js](https://opentype.js.org) (MIT), reading fonts.
- [Manifold](https://github.com/elalish/manifold) (Apache-2.0), solid geometry.
