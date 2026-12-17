# iaco — tools

**Open source tools for graphic, type and editorial design, conceived and designed by Antonio Iaconesso.**

![iaco — tools](media/cover.png)

**EN** iaco — tools is a collection of small, focused tools born inside a printing house and its museum of typography in Calabria, Italy. They deal with the everyday questions of a designer who works close to print: how thick will this book be, how will this cover look on a shelf, what happens to a letter when chance and ink get into it. Every tool is a single HTML file that runs offline in the browser, with no installation, no account and no server.

**IT** iaco — tools è una raccolta di strumenti piccoli e mirati, nati dentro una tipografia e il suo museo della stampa in Calabria. Rispondono alle domande quotidiane di chi progetta vicino alla stampa: quanto sarà spesso questo libro, come starà questa copertina su uno scaffale, cosa succede a una lettera quando ci entrano il caso e l'inchiostro. Ogni tool è un solo file HTML che funziona offline nel browser, senza installazione, senza account e senza server.

[Leggi in italiano →](README.it.md)

---

## The tools

| Tool | What it does | Online |
|---|---|---|
| [**iaco — proof**](iaco-proof/) | Flatplan and mockup for publications from 4 to 256 pages: paper, spine, signatures, binding, reorderable and commented proofs. | [Open](https://antonioiaconesso.github.io/iaco-tools/iaco-proof/) |
| [**iaco — radical bleed**](iaco-radical-bleed/) | 3D preview of print-ready book covers: spine, outer and inner cover spread with sizes and folds, flaps, dust jacket, shelf mockups. | [Open](https://antonioiaconesso.github.io/iaco-tools/iaco-radical-bleed/) |
| [**iaco — randotype**](iaco-randotype/) | Generative type design: a modular alphabet, social posters, seeded Math.random, 12 simulated printing techniques, OTF export. | [Open](https://antonioiaconesso.github.io/iaco-tools/iaco-randotype/) |
| [**iaco — identity preview**](iaco-identity-preview/) | Checks how a layered SVG layout adapts to formats from 9:16 to 16:9 or custom sizes. | [Open](https://antonioiaconesso.github.io/iaco-tools/iaco-identity-preview/) |
| [**iaco — text-hool**](iaco-text-hool/) | Generative textures and animated compositions: your own glyphs on noise-driven grids, photos split into tonal bands, risograph inks, looping video. Beta. | [Open](https://antonioiaconesso.github.io/iaco-tools/iaco-text-hool/) |

Each folder contains the tool (`index.html`), its README in English and Italian, a screenshot and the list of third-party components.

## How to use them

1. **Online.** Click *Open* in the table above (GitHub Pages).
2. **Offline.** Download the repository (*Code → Download ZIP*), open a tool folder and double-click `index.html`. A recent Chrome, Safari, Edge or Firefox is enough.
3. **Your work stays with you.** Projects can be exported as JSON; most tools also save them in your browser. Nothing is sent anywhere, except where a tool says so (a few PDF features load their library from a CDN the first time).

The interfaces are in Italian; every README has a quick guide in English that names the panels as they appear.

## Shared principles

- **One file, no build.** Vanilla JavaScript, Canvas, SVG. Open the file and it works, today and in ten years.
- **One interface.** All tools share the same visual system, «The title is the interface»: large DM Sans titles that give each panel its structure, 2 px rules, square corners, no shadows, a sampled palette with the main action in orange.
- **Real numbers.** Where print is involved (paper, spine, signatures) the tools calculate from technical data, and say clearly when a value is only indicative.
- **No branded papers.** The tools only offer generic paper types with average values. You enter name, weight and microns of the real paper.
- **Credits travel with the work.** Every export carries the author line in its metadata.

## Credits

iaco — tools ∴ Conceived and designed by Antonio Iaconesso ∴ Released as open source

Interface typeface: DM Sans (SIL Open Font License 1.1). Third-party components are listed in each tool folder.

## License

iaco — tools is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. See [LICENSE](LICENSE).

Additional terms under section 7(b) and 7(c) of the GPL: the author attribution “Conceived and designed by Antonio Iaconesso”, shown in the interface and in the files the tools export, must be preserved in all copies and modified versions; modified versions must be marked as changed and must not be presented as the original.

Posters, fonts, images and documents you create with the tools belong to you and are not covered by this license.
