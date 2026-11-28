# iaco — radical bleed

**See the cover in three dimensions before it goes to press.**

![iaco — radical bleed](media/screenshot.png)

**EN** iaco — radical bleed is an open source 3D preview of print-ready book covers. From trim size, page count, paper and binding it calculates the spine and the cover spread with bleed and folds, then shows the book as a 3D object: on its own, on a table or on a shelf with other books. It handles flaps, dust jackets, belly bands and Bodoni-style binding.

**IT** iaco — radical bleed è un'anteprima 3D open source delle copertine di stampa. Da formato, pagine, carta e rilegatura calcola il dorso e la stesa con abbondanze e cordonature, poi mostra il libro come oggetto 3D: da solo, sul tavolo o su uno scaffale con altri libri. Gestisce alette, sovraccoperta, fascetta e rilegatura bodoniana.

[Leggi in italiano →](README.it.md)

---

## Why it exists

A cover is designed flat and lives in three dimensions. The spine width depends on paper and page count, the flaps change with the binding, and the first time you hold the book is often too late. iaco — radical bleed puts the calculation and the object in the same window.

## What it does

| Area | What you can do |
|---|---|
| **Binding** | Paperback with or without flaps, hardcover, saddle stitch, Bodoni-style binding; glued or sewn block. |
| **Spine** | Calculated from page count and paper caliper, with a paper catalogue. |
| **Cover spread** | Spread with bleed, folds, hinges and squares for hardcovers; courtesy scoring on paperbacks; legend and margins. |
| **Extras** | Dust jacket with its own file and flaps, belly band. |
| **Scenes** | Single book, on the table, on a shelf with up to 10 copies or among random books. |
| **Export** | Mockup PNG, views board, SVG and PDF template, spec sheet, MP4 video, JSON project. |

## Quick guide

1. Open `index.html` in a recent browser. The interface is in Italian.
2. In *Nuovo progetto editoriale* set title, binding, trim size, pages and papers.
3. Load the cover artwork: the spread is shown with bleed and folds.
4. Rotate the book in 3D and change scene.
5. Export the mockup, the template for the designer or the spec sheet for the printer.

## Under the hood

- One HTML file with three.js and mp4-muxer embedded.
- Spine values are indicative and must be checked with the printer.
- PDF export and PDF loading use jsPDF and pdf.js from cdnjs: they need an internet connection the first time.

## Credits

iaco — radical bleed ∴ Conceived and designed by Antonio Iaconesso ∴ Released as open source

Interface typeface: DM Sans (SIL Open Font License 1.1). Third-party components are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## License

iaco — radical bleed is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. See [LICENSE](LICENSE).

Additional terms under section 7(b) and 7(c) of the GPL: the author attribution “Conceived and designed by Antonio Iaconesso”, shown in the interface and in the files the tool exports, must be preserved in all copies and modified versions; modified versions must be marked as changed and must not be presented as the original.

Posters, fonts, images and documents you create with the tool belong to you and are not covered by this license.
