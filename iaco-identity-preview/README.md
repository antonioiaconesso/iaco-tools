# iaco — identity preview

**One layout, every format: check how an identity adapts before you resize it by hand.**

![iaco — identity preview](media/screenshot.png)

**EN** iaco — identity preview is an open source tool that shows how a layout adapts to many formats at once. You load a layered SVG exported from Affinity; every layer becomes an element with its own anchor. The tool redraws it on ratio-based formats from 9:16 to 16:9 or on custom sizes, with guides and warnings for collisions and margins.

**IT** iaco — identity preview è un tool open source che mostra come un layout si adatta a molti formati insieme. Carichi un SVG a livelli esportato da Affinity; ogni livello diventa un elemento con la sua ancora. Il tool lo ridisegna su formati in proporzione da 9:16 a 16:9 o a misura, con guide e avvisi su collisioni e margini.

[Leggi in italiano →](README.it.md)

---

## Why it exists

An identity system is tested when it leaves the master layout: a story, a banner, a poster, a square post. iaco — identity preview shows all of them together from one file, so that the rules of the system are checked before the adaptations are made.

## What it does

| Area | What you can do |
|---|---|
| **Layered SVG** | Each layer exported from Affinity becomes an element with an anchor. |
| **Formats** | Ratio-based formats from 9:16 to 16:9 and custom sizes, with a library. |
| **Adaptation** | Scaling rule, safe area, margins, per-format overrides. |
| **Guides and warnings** | Collisions between elements and margin warnings. |
| **Export** | PNG and SVG board, single formats as SVG in a ZIP, JSON project. |

## Quick guide

1. Open `index.html` in a recent browser. The interface is in Italian.
2. Drop a layered SVG or try the demo.
3. Choose the formats to preview.
4. Adjust anchors and adaptation, fix single formats where needed.
5. Export the board or the single formats.

## Under the hood

- **Interface.** Version 2.0 uses the shared iaco interface «The title is the interface»: large DM Sans titles that give the panels their structure, 2 px rules, square corners, no shadows, interface text at 13–14 px or more; the main action is in orange.
- One self-contained HTML file, vanilla JavaScript and SVG, no network requests.

## Credits

iaco — identity preview ∴ Conceived and designed by Antonio Iaconesso ∴ Released as open source

Interface typeface: DM Sans (SIL Open Font License 1.1). Third-party components are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## License

iaco — identity preview is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. See [LICENSE](LICENSE).

Additional terms under section 7(b) and 7(c) of the GPL: the author attribution “Conceived and designed by Antonio Iaconesso”, shown in the interface and in the files the tool exports, must be preserved in all copies and modified versions; modified versions must be marked as changed and must not be presented as the original.

Posters, fonts, images and documents you create with the tool belong to you and are not covered by this license.
