# iaco — tools

**Tool open source per il graphic, type ed editorial design, ideati e progettati da Antonio Iaconesso.**

![iaco — tools](media/cover.png)

iaco — tools è una raccolta di strumenti piccoli e mirati, nati dentro una tipografia e il suo museo della stampa in Calabria. Rispondono alle domande quotidiane di chi progetta vicino alla stampa: quanto sarà spesso questo libro, come starà questa copertina su uno scaffale, cosa succede a una lettera quando ci entrano il caso e l'inchiostro. Ogni tool è un solo file HTML che funziona offline nel browser, senza installazione, senza account e senza server.

[Read in English →](README.md)

---

## I tool

| Tool | Cosa fa | Online |
|---|---|---|
| [**iaco — proof**](iaco-proof/) | Timone e mockup per pubblicazioni da 4 a 256 pagine: carta, dorso, segnature, rilegatura, bozze commentate. | [Apri](https://antonioiaconesso.github.io/iaco-tools/iaco-proof/) |
| [**iaco — radical bleed**](iaco-radical-bleed/) | Anteprima 3D delle copertine di stampa: dorso, stesa con abbondanze e cordonature, alette, sovraccoperta, scaffale. | [Apri](https://antonioiaconesso.github.io/iaco-tools/iaco-radical-bleed/) |
| [**iaco — randotype**](iaco-randotype/) | Type design generativo: alfabeto modulare, poster social, Math.random con seed, 12 tecniche di stampa simulate, export OTF. | [Apri](https://antonioiaconesso.github.io/iaco-tools/iaco-randotype/) |
| [**iaco — type**](iaco-type/) | Editor di font a pixel su griglia 6 × 11 con arrotondamento, dither di Bayer e grana di Perlin; export OTF vettoriale. | [Apri](https://antonioiaconesso.github.io/iaco-tools/iaco-type/) |
| [**iaco — mappa referenze**](iaco-mappa-referenze/) | Mappa di art direction che collega ogni referenza ai meccanismi visivi che la fanno funzionare. | [Apri](https://antonioiaconesso.github.io/iaco-tools/iaco-mappa-referenze/) |
| [**iaco — identity preview**](iaco-identity-preview/) | Verifica come un layout SVG a livelli si adatta a formati da 9:16 a 16:9 o a misura. | [Apri](https://antonioiaconesso.github.io/iaco-tools/iaco-identity-preview/) |
| [**iaco — inerzia**](iaco-inerzia/) | Monitora i ritardi dei materiali nella produzione di un catalogo di libri, in giorni lavorativi. | [Apri](https://antonioiaconesso.github.io/iaco-tools/iaco-inerzia/) |

Ogni cartella contiene il tool (`index.html`), il README in inglese e in italiano, uno screenshot e l'elenco dei componenti di terze parti.

## Come si usano

1. **Online.** Clicca *Apri* nella tabella qui sopra (GitHub Pages).
2. **Offline.** Scarica il repository (*Code → Download ZIP*), apri la cartella di un tool e fai doppio clic su `index.html`. Basta un Chrome, Safari, Edge o Firefox recente.
3. **Il tuo lavoro resta tuo.** I progetti si salvano nel browser e si esportano in JSON. Non viene inviato nulla, tranne dove il tool lo dice (alcune funzioni PDF caricano la libreria da una CDN al primo uso).

## Principi comuni

- **Un file, nessuna compilazione.** JavaScript, Canvas, SVG. Apri il file e funziona, oggi e tra dieci anni.
- **Un'unica interfaccia.** Tutti i tool condividono lo stesso sistema visivo: token di Web Awesome, una palette campionata e il carattere DM Sans.
- **Numeri veri.** Dove c'entra la stampa (carta, dorso, abbondanze, segnature) i tool calcolano da dati tecnici e dicono chiaramente quando un valore è solo indicativo.
- **I credits viaggiano con il lavoro.** Ogni export porta la riga dell'autore nei metadati.

## Credits

iaco — tools ∴ Conceived and designed by Antonio Iaconesso ∴ Released as open source

Font dell'interfaccia: DM Sans (SIL Open Font License 1.1). I componenti di terze parti sono elencati nella cartella di ogni tool.

## Licenza

iaco — tools è software libero: puoi ridistribuirlo e/o modificarlo secondo i termini della GNU General Public License pubblicata dalla Free Software Foundation, versione 3 o (a tua scelta) successiva. Vedi [LICENSE](LICENSE).

Termini aggiuntivi secondo le sezioni 7(b) e 7(c) della GPL: l’attribuzione “Conceived and designed by Antonio Iaconesso”, mostrata nell’interfaccia e nei file che i tool esportano, va mantenuta in tutte le copie e nelle versioni modificate; le versioni modificate devono essere indicate come tali e non presentarsi come l’originale.

Poster, font, immagini e documenti che crei con i tool sono tuoi e non sono coperti da questa licenza.
