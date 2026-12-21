# iaco — proof

**Plan a publication page by page, see its spine before it exists.**

![iaco — proof](media/screenshot.png)

**EN** iaco — proof is an open source flatplan and mockup tool for publications from 4 to 256 pages. You lay out the pages as drag-and-drop cards with their editorial status, choose a generic paper type or enter your own paper, and the tool calculates spine, creep, signatures and the binding that fits. Proof PDFs can be loaded, put back in the right order, commented and flipped through like a printed copy.

**IT** iaco — proof è un tool open source di timone e mockup per pubblicazioni da 4 a 256 pagine. Disponi le pagine come card trascinabili con il loro stato redazionale, scegli un tipo di carta generico o inserisci la tua, e il tool calcola dorso, scorrimento, segnature e la rilegatura più adatta. Le bozze in PDF si caricano, si commentano e si sfogliano come una copia stampata.

[Leggi in italiano →](README.it.md)

---

## Why it exists

A flatplan is usually a spreadsheet or a sheet of paper on the wall. It tells you where things go, but not what the object will be: how thick, which binding, whether the pages fall on the right signatures. iaco — proof was born inside a printing house to keep those two questions together, so that every change in the page count immediately shows its consequences on the paper and on the spine.

## What it does

| Area | What you can do |
|---|---|
| **Pages** | Cards for single pages or spreads, with type, title and editorial status (to do, in progress, in proof, in review, approved). Drag them on the flatplan, search and filter. |
| **Paper and spine** | Generic paper types and custom papers: name, weight, microns, finish and tint, to save in your own list. Spine, creep and weight are calculated from the page count. |
| **Binding** | The tool suggests the binding (saddle stitch, perfect binding and others) and warns when the page count does not fit it. |
| **Signatures** | See how the pages are grouped into signatures for printing. |
| **Proofs** | Load the proof PDF and check it page by page in the *Bozze* panel. Reorder the pages by dragging them, one at a time or in groups, swap them or add blank pages: flatplan, flipbook and exports follow the new order. Comment each page and download the proofs, commented and in the new order. Flip through the publication as a mockup. |
| **View** | Spreads or single pages, zoom, and *Adatta* to fit the whole flatplan on screen without scrolling. *Solo bozze* hides the cards and shows only the proof pages. The footer folds down to one line. |
| **Export** | Flatplan PDF (also with proofs), summary PDF, MP4 flipbook video, JSON project file. |

## Quick guide

1. Open `index.html` in a recent browser. The interface is in Italian.
2. In *Nuova pubblicazione* set name, page count, cover type and trim size, then create the flatplan.
3. In *Pagine*, create the pages and drag them onto the flatplan.
4. In *Carta*, choose a generic type or enter your own paper: spine and weight update immediately.
5. Check *Riepilogo* and *Segnature* for the numbers you will send to the printer.
6. Load the proof PDF in *Bozze* and fix the page order if needed; comment it and flip through it in *Sfoglia*.
7. Export the PDF or save the project as JSON.

## Papers

The tool contains no manufacturer catalogue. The list only holds **generic paper types** (coated, uncoated, cream book paper, cover board…) with average caliper values.

For the real paper choose *Carta personalizzata* (custom paper) and enter your own data: name, weight, caliper in microns, finish and tint. With *Salva tra le mie carte* (save to my papers) you will find it again in your next projects. The list stays in your browser only: it is not sent to anyone, and it is lost if you clear the site data. The paper used in a project is also saved in its JSON file.

Values are indicative: always confirm the spine with your printer. Names and data of custom papers are entered by the user; any trademark belongs to its owner, and no owner is connected with this project.

## Under the hood

- **Interface.** Since version 3.0 the tool uses the shared iaco interface «The title is the interface»: large DM Sans titles that give the panels their structure, 2 px rules, square corners, no shadows, interface text at 13–14 px or more; the main action is in orange.
- One self-contained HTML file in vanilla JavaScript. Projects are saved in the browser.
- Spine and creep are calculated from page count and paper caliper; values are indicative and must be checked with the printer.
- The page order of the proofs is saved with the project and comes back when you reload the same PDF.
- **Fully offline.** Since version 3.3 loading and exporting PDFs also work without a connection: pdf.js, jsPDF and pdf-lib are embedded in the file.
- **Files from others.** Since version 3.3 PDFs are read with an up-to-date library that does not execute code, and only the data the tool knows is kept from JSON projects.

## Credits

iaco — proof ∴ Conceived and designed by Antonio Iaconesso ∴ Released as open source

Interface typeface: DM Sans (SIL Open Font License 1.1). Third-party components are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## License

iaco — proof is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. See [LICENSE](LICENSE).

Additional terms under section 7(b) and 7(c) of the GPL: the author attribution “Conceived and designed by Antonio Iaconesso”, shown in the interface and in the files the tool exports, must be preserved in all copies and modified versions; modified versions must be marked as changed and must not be presented as the original.

Posters, fonts, images and documents you create with the tool belong to you and are not covered by this license.
