# iaco — radical bleed

**See the cover in three dimensions before it goes to press.**

![iaco — radical bleed](media/screenshot.png)

**EN** iaco — radical bleed is an open source 3D preview of print-ready book covers. From trim size, page count, paper and binding it calculates the spine and the outer and inner cover spread with sizes and folds, then shows the book as a 3D object: on its own, on a table or on a shelf with other books. It handles flaps, dust jackets, belly bands and Bodoni-style binding.

**IT** iaco — radical bleed è un'anteprima 3D open source delle copertine di stampa. Da formato, pagine, carta e rilegatura calcola il dorso e la stesa esterna e interna con quote e cordonature, poi mostra il libro come oggetto 3D: da solo, sul tavolo o su uno scaffale con altri libri. Gestisce alette, sovraccoperta, fascetta e rilegatura bodoniana.

[Leggi in italiano →](README.it.md)

---

## Why it exists

A cover is designed flat and lives in three dimensions. The spine width depends on paper and page count, the flaps change with the binding, and the first time you hold the book is often too late. iaco — radical bleed puts the calculation and the object in the same window.

## What it does

| Area | What you can do |
|---|---|
| **Binding** | Paperback with or without flaps, hardcover, saddle stitch, Bodoni-style binding; glued or sewn block. |
| **Spine** | Calculated from page count and paper caliper, with generic paper types or your own custom paper (name, weight, microns, finish and tint). |
| **Cover spread** | Outer and, when loaded, inner spread at trim size: folds, hinges and squares for hardcovers; courtesy scoring on paperbacks; legend and margins. |
| **Extras** | Dust jacket with its own file, paper and flaps, belly band. A real barcode in the placeholder when the ISBN is valid. |
| **Checks** | Warnings on spine, pages, flaps, resolution, ISBN and papers, with the count always visible next to the spine. |
| **Scenes** | Single book, on the table, on a shelf with up to 10 copies or among random books. |
| **Export** | Mockup PNG, views board, cover spread in PDF or SVG with the elements you choose (artwork, sizes, trim, folds, margins, crop marks, legend), spec sheet, MP4 video, JSON project. |

## Quick guide

1. Open `index.html` in a recent browser. The interface is in English and Italian: the *EN / IT* button switches language.
2. In *New book project* set title, binding, trim size, pages and papers.
3. Load the cover artwork at trim size. A two-page PDF fills outer and inner cover at once.
4. Rotate the book in 3D and change scene.
5. Export the mockup, the cover spread with the elements you need or the spec sheet for the printer.

## Papers

The tool contains no manufacturer catalogue. The list only holds **generic paper types** (coated, uncoated, cream book paper, cover board…) with average caliper values.

For the real paper choose **Custom paper** and enter your own data: name, weight, caliper in microns, finish and tint. With *Save to my papers* you will find it again in your next projects. The list stays in your browser only: it is not sent to anyone, and it is lost if you clear the site data. The paper used in a project is also saved in its JSON file.

Values are indicative: always confirm the spine with your printer. Names and data of custom papers are entered by the user; any trademark belongs to its owner, and no owner is connected with this project.

## Under the hood

- **Interface.** Since version 3.0 the tool uses the shared iaco interface «The title is the interface»: large DM Sans titles that give the panels their structure, 2 px rules, square corners, no shadows, interface text at 13–14 px or more; the main action is in orange.
- One HTML file with three.js and mp4-muxer embedded.
- **Trim size only.** Since version 3.2 the tool always works at trim size, without bleed: bleed for printing must be prepared in the final artwork file.
- **Spec sheet.** Since version 3.1 it prints on a single A4 page.
- Spine values are indicative and must be checked with the printer.
- **Fully offline.** Since version 3.4 loading and exporting PDFs also work without a connection: pdf.js and jsPDF are embedded in the file.
- **Files from others.** Since version 3.4 PDFs are read with an up-to-date library that does not execute code, and only the data the tool knows is kept from JSON projects.
- **English and Italian.** Since version 3.4 interface, spec sheet and exports are in both languages.
- **Keyboard.** Every choice can also be made with Tab, arrow keys and Enter.
- The PDF or SVG spread holds an RGB image of the artwork: use it for checks and quotes, not as the final print file.

## Credits

iaco — radical bleed ∴ Conceived and designed by Antonio Iaconesso ∴ Released as open source

Interface typeface: DM Sans (SIL Open Font License 1.1). Third-party components are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## License

iaco — radical bleed is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. See [LICENSE](LICENSE).

Additional terms under section 7(b) and 7(c) of the GPL: the author attribution “Conceived and designed by Antonio Iaconesso”, shown in the interface and in the files the tool exports, must be preserved in all copies and modified versions; modified versions must be marked as changed and must not be presented as the original.

Posters, fonts, images and documents you create with the tool belong to you and are not covered by this license.
