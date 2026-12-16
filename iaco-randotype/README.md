# iaco — randotype

**Draw a modular alphabet, let chance set it, print it with five centuries of technique.**

![The same poster printed with the twelve techniques of iaco — randotype](media/tavola-tecniche-stampa.jpg)

**EN** iaco — randotype is an open source tool for generative type design. You draw letters on a grid of modules, compose them into social posters and let a seeded `Math.random()` add offset copies, broken-mirror reflections and printing errors. The poster can then be "printed" with twelve simulated techniques, from woodcut to 3D printing, and exported as PDF, JPG, PNG, SVG, video or as an OTF font.

**IT** iaco — randotype è un tool open source di type design generativo. Disegni le lettere su una griglia di moduli, le componi in poster per i social e lasci che un `Math.random()` con seed aggiunga copie traslate, riflessi a specchio rotto ed errori di stampa. Il poster si può poi «stampare» con dodici tecniche simulate, dalla xilografia alla stampa 3D, ed esportare in PDF, JPG, PNG, SVG, video o come font OTF.

[Leggi in italiano →](README.it.md)

---

## Why it exists

Linotype and Monotype mechanised composition at the end of the nineteenth century: a keyboard, a matrix, a line of cast metal, the same letter every time. randotype keeps the matrix and changes the operator. The letter is still drawn by hand on a grid, but every module can be shifted, rotated, duplicated or dropped by a random draw, and every draw can be repeated exactly because it comes from a seed.

The tool grew out of a simple question asked by a graphic designer who works inside a printing house and its museum of typography: what happens when the logic of a digital slicer meets the materials of print? The answer took three forms:

- **The module as a shard.** A letter is not filled with an image, it is made of fragments that each reflect it, like a broken mirror. A white page with no image is also allowed: then the modules are plain ink.
- **Chance as a parameter.** Randomness is never decoration. It is one slider (`Math.random() > 0.10 … 0.90`), one seed, one button to draw again. You decide how much the system is allowed to decide.
- **Error as material.** Misregistration, worn ink, squashed edges, the paper taking the impression: the things a printer tries to avoid become controls you can push.

## What it does

| Area | What you can do |
|---|---|
| **Glyphs** | Draw each character on a grid by clicking or dragging. Load the sample 5 × 7 alphabet as a starting point. Move, mirror, invert, add new characters. |
| **Axes** | Resize the grid from 4 to 18 columns and rows. All glyphs are recalculated from the drawing you made, with constant or proportional stroke: compressed, condensed, regular, extended, expanded, display. |
| **Poster** | Three vertical formats for social media (1080 × 1440, 1080 × 1920, 1350 × 1440), margins fixed at 7 % of each side, any background colour, as many text blocks as you need, each in one of five weights (Thin, Light, Regular, Bold, Black). Drag them on the canvas. |
| **Broken mirror** | Upload an image and every module reflects it: portion, drift towards the module position, random shift, flipped shards. Or keep the continuous photo mode. |
| **Modules** | Shape (square, rounded, circle, diamond), gap, zoom, rotation and offset with variation, a stroke from 1 to 5 pt with a random-width option. |
| **Edges** | The outline of each glyph can crumble, with a halo of fragments around the letter. |
| **Generative Math.random** | For every module of every glyph a number is drawn: above the threshold, an offset copy appears. Up to four copies, blend modes, opacity, and their own colours (single, random palette, one colour per copy). |
| **Motion** | Assembly and breathing loops, recorded as MP4 or WebM. |
| **Print** | Twelve printing techniques simulated on the poster, each with its own inks, matrix, paper and errors. |
| **Print data sheet** | Every printed export comes with a second poster in the same format: technique, values, inks, paper, a 100 % detail, crop and registration marks, a progressive number. |
| **Export** | PDF (poster and data sheet as two pages), JPG, PNG with credits in the metadata, SVG, video, OTF font (outline or colour OpenType-SVG), JSON project file. |

## The twelve techniques

The techniques are grouped by period and each one starts from the inks it would actually use.

- **15th–18th century, relief and intaglio.** Woodcut (one or two inks, wood grain, gouge marks). Movable type and hand press (ink squeezed at the edges, impression in the paper). Copperplate engraving (tones turned into burin lines and cross-hatching, plate tone, plate mark).
- **19th century.** Lithography and chromolithography (stone grain, colours laid in separate passes).
- **20th century, industrial.** Offset (CMYK rosette, dot gain). Rotogravure (engraved cells, visible cell walls). Flexography (heavy dot gain, ink halo). Screen printing (opaque flat inks, mesh texture, misregistration).
- **Digital and 3D.** Laser (fine toner screen, toner dust, drum banding). Inkjet (error-diffusion droplets, bleed, head passes). Large format (bigger drops on canvas or vinyl). 3D printing (raised layers, filament lines, light and shadow).

Every technique exposes its own controls: screen size and angle, dot gain, burin spacing, stone grain, cell walls, mesh, drop size, layers. Paper colour and grain, impression and raking light, wear and misregistration are shared. Errors are seeded too: *Nuova estrazione* changes them, the seed brings them back.

These are simulations made by a designer for designers. They are faithful to the logic of each process, not to its physics.

## Quick guide

1. **Open the tool.** Download `index.html` and open it in a recent Chrome, Safari, Edge or Firefox. It runs offline, with no installation and no server. The interface is in Italian; panel names are given below as they appear.
2. **Draw the alphabet.** In *Glifi* (glyphs), pick a character and click the modules on the grid. Characters you still have to draw are dashed; the ones used in your texts but not yet drawn turn red. If you want a starting point, load the sample 5 × 7 alphabet.
3. **Find the width.** Move *Colonne* and *Righe* (columns, rows) between 4 and 18 and watch the whole alphabet change. Choose constant stroke to keep the weight of one module.
4. **Compose the poster.** In *Poster*, choose the format and the background, write your texts, give each one a weight and drag it inside the margins.
5. **Add an image (optional).** In *Specchio* (mirror), upload a photo: each module becomes a shard that reflects it. Without an image the modules are solid ink in the colour you choose.
6. **Shape the modules.** In *Moduli* (modules), set shape, gap, rotation, zoom and stroke. In *Bordi* (edges), let the outline crumble.
7. **Let chance in.** In *Random*, switch on the layer, lower the threshold to get more copies, set the offset, the blend mode and the colours. *Nuova estrazione* (new draw) tries another outcome.
8. **Print.** In *Stampa* (print), turn on the preview, choose a technique and adjust inks, matrix, paper and errors. The calculation time is shown in the status bar.
9. **Export.** From *Stampa*, export PDF, JPG or PNG: you get the printed poster and its data sheet. From *Font OTF*, name your font and export it in the weight you want.
10. **Keep your work.** *Esporta JSON* saves everything, image included. *Importa JSON* brings it back. Undo and redo work with Ctrl/Cmd+Z and Shift+Ctrl/Cmd+Z.

## Under the hood

- **Interface.** Version 2.0 uses the shared iaco interface «The title is the interface»: large DM Sans titles that give the panels their structure, 2 px rules, square corners, no shadows, interface text at 13–14 px or more; the main action is in orange.
- One self-contained HTML file: vanilla JavaScript and Canvas 2D, no framework, no build step, no network requests.
- Randomness comes from a seeded hash function, so every result is reproducible and undo works across random draws. The interface shows it as `Math.random() > threshold` because that is how the rule reads.
- Grid resampling redraws the skeleton of each glyph between the new module positions, so strokes stay one module thick when the grid grows.
- The print engine separates colours (CMYK or spot inks), screens them (round dots, cells, lines, stone grain, error diffusion), lays the inks on a procedural paper with multiply or opaque compositing, then derives the impression from the inked areas and lights it at a raking angle.
- PDF files are written directly by the tool, one JPEG image per page, with author and credits in the document properties.
- The OTF export uses opentype.js. The colour version adds an OpenType-SVG table built by the tool, with vector paths when there is no image and embedded PNG shards when there is one.

## Limits worth knowing

- Colour fonts (OpenType-SVG) show their colours in Adobe applications, Safari, Firefox and Apple apps. Elsewhere you see the black outlines.
- The print simulation runs on the main thread: 0.3 to 2 seconds at 1080 × 1440, longer at 2× or 3× export scale.
- Browsers may ask permission the first time the tool downloads two files in a row (poster and data sheet in JPG or PNG).

## Credits

**iaco — randotype** ∴ Conceived and designed by **Antonio Iaconesso** ∴ Released as open source

Antonio Iaconesso is a graphic designer and identity systems designer based in Calabria, Italy. randotype is part of *iaco*, a family of tools he designs for his own work in visual identity, type and editorial design.

The starting point was the grid slicing of the online tool Slicer Studio, reworked here around typography and print.

Third-party components are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## License

iaco — randotype is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. See [LICENSE](LICENSE).

Additional terms under section 7(b) and 7(c) of the GPL: the author attribution “Conceived and designed by Antonio Iaconesso”, shown in the interface and in the files the tool exports, must be preserved in all copies and modified versions; modified versions must be marked as changed and must not be presented as the original.

Posters, fonts, images and documents you create with the tool belong to you and are not covered by this license.
