# iaco — text-hool

**Be rough with textures: your glyphs, a grid and a noise field that never sits still.**

![iaco — text-hool](media/screenshot.png)

**EN** iaco — text-hool is an open source tool for generative textures and animated compositions. Each layer is a grid of glyphs: a noise field decides which cells light up, which glyph they use, how it rotates and how large it is. You load your own SVGs or fonts, split a photo into tonal bands, or load a CSV or Excel file and let its columns drive the signs. You export PNG, looping video or animated HTML.

**IT** iaco — text-hool è un tool open source per texture generative e composizioni animate. Ogni livello è una griglia di glifi: un campo di noise decide quali celle si accendono, quale glifo usano, come ruota e quanto è grande. Carichi i tuoi SVG o font, dividi una foto in fasce di tono, oppure carichi un file CSV o Excel e lasci che le sue colonne guidino i segni. Esporti PNG, video in loop o HTML animato.

[Leggi in italiano →](README.it.md)

---

## Why it exists

A texture is often the last thing added to a project, taken from a library and laid on top. iaco — text-hool turns it into something you build with your own signs. The name is text + hooligan, a pun on “text tool”: here glyphs are not there to be read, they are there to be pushed around.

![Eight compositions made with iaco — text-hool: four from glyphs and noise, four from an image split into tonal bands](media/examples.jpg)

## What it does

| Area | What you can do |
|---|---|
| **Glyphs** | Load up to 9 glyphs from single-colour SVGs or from the characters of an OTF, TTF or WOFF font. Reorder them by dragging. Nine geometric modules are included as a starting set. |
| **Layers** | Stack as many grids as you need. Each one uses your glyphs or a basic shape (dot, triangle, rectangle, star, binary, ASCII). |
| **Who chooses the glyph** | The noise, chance (with a weight for each glyph), a sequence along rows, columns or diagonals, or one glyph only. |
| **Field** | Random, smooth noise, fractal, snakes, connected blobs, drift, gradient or image, with speed, scale, threshold and region. |
| **Image** | Split a photo into tonal bands with 1 to 6 thresholds, set by hand on the histogram or automatically. Each band is a layer with its own sign, colour and motion. Brightness, contrast, blur, detail, dithering, looping disturbance. |
| **Data** | Load a CSV or Excel file and use it as a field. Read it in rows, as a map (a table of numbers) or as points on their coordinates; link columns to lighting, size, rotation, colour and glyph; let the series scroll, change column over time, run as a wave or move a parameter. Two examples on the municipalities of Calabria are included, with a legend on screen and in exports. |
| **Motion** | The field moves, glyphs rotate, scale and swap. The loop always closes exactly. Layers can react to the mouse. |
| **Colour** | Six colours shared by the whole system, 24 risograph inks, overprint between layers. |
| **Canvas** | Social, square, landscape, A4, A3, 50 × 70 cm in proportion, or custom sizes. |
| **Export** | PNG from 1× to 4× (also with a transparent background), looping MP4, self-contained animated HTML, JSON project. |

## Quick guide

1. Open `index.html` in a recent browser. The interface is in Italian; panel names are given below as they appear.
2. In *Glifi* (glyphs), drop your SVGs or a font. Your glyphs replace the starting set.
3. In *Livelli* (layers), choose the shape and *Chi sceglie* (who chooses), then work on *Noise*, *Soglia* (threshold), *Corpo* (size) and on the motion inside the cell.
4. In *Immagine* (image), load a photo and move the thresholds on the histogram. For a sharp black and white, try one threshold, size 6 and dithering at 100 %.
5. In *Colori* (colours), change the palette or pick risograph inks. Set layers to *Sovrastampa* (overprint) to see them mix.
6. In *Dati* (data), load a file or open an example, then pick how to read it and which column drives each parameter.
7. *Nuovo sistema* (new system) draws everything again. If a photo is loaded, the photo stays.
8. *Scarica* (download) exports PNG, video or HTML. *Progetto → Esporta JSON* saves the project: the tool does not save it on its own.

## Under the hood

- **Interface.** The shared iaco interface «The title is the interface»: large DM Sans titles that give the panels their structure, 2 px rules, square corners, no shadows, light and dark mode; the main action is in orange.
- One self-contained HTML file: vanilla JavaScript and Canvas 2D, no framework, no build step, no network requests.
- The noise is a seeded 4D simplex: two dimensions for the canvas, two for a circle in time. Going round the circle brings the field back where it started, so loops close exactly.
- Noise values are remapped to a uniform distribution, so on a noise field the threshold is close to the real share of cells left empty.
- Photos are averaged cell by cell with summed-area tables, so thresholds stay live while you drag them.
- Video frames are rendered one by one with WebCodecs, not recorded from the screen: the result is smooth even when the preview is not.
- Data files are parsed in the browser: delimiter, decimal comma and header are detected; .xlsx files are unzipped with DecompressionStream. Nothing is uploaded anywhere.
- Credits, and the name and source of any data file, are written in the metadata of PNG, MP4, HTML and JSON files.

## Limits worth knowing

- Version 0.7 is a beta.
- Data files are limited to 50,000 rows and 60 columns; only the first sheet of an Excel file is read. It has been tested in Chromium; reports from Safari and Firefox are welcome.
- Video export needs a browser with WebCodecs. Where H.264 is not available the MP4 uses VP9, which some players do not open.
- Text inside SVG files must be converted to outlines. Gradients, masks and clipping paths are ignored.
- Photos are reduced to 1200 px on the long side.
- Risograph colours on screen are only indicative.
- Very small sizes with many layers can slow down the preview.

## Example data

The two examples (*Comuni della Calabria*, *Calabria in griglia*) use the resident population 2018–2021 from ISTAT and, for each municipality, a point inside its territory computed from ISTAT administrative boundaries (via [geojson-italy](https://github.com/mlocati/geojson-italy)). Both are released by ISTAT under a Creative Commons Attribution licence. Details in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Credits

iaco — text-hool ∴ Conceived and designed by Antonio Iaconesso ∴ Released as open source

Interface typeface: DM Sans (SIL Open Font License 1.1). Third-party components are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## License

iaco — text-hool is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. See [LICENSE](LICENSE).

Additional terms under section 7(b) and 7(c) of the GPL: the author attribution “Conceived and designed by Antonio Iaconesso”, shown in the interface and in the files the tool exports, must be preserved in all copies and modified versions; modified versions must be marked as changed and must not be presented as the original.

Posters, fonts, images and documents you create with the tool belong to you and are not covered by this license.
