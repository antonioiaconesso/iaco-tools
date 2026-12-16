# iaco — randotype

**Disegna un alfabeto modulare, lascia che il caso lo componga, stampalo con cinque secoli di tecnica.**

![Lo stesso poster stampato con le dodici tecniche di iaco — randotype](media/tavola-tecniche-stampa.jpg)

iaco — randotype è un tool open source di type design generativo. Disegni le lettere su una griglia di moduli, le componi in poster per i social e lasci che un `Math.random()` con seed aggiunga copie traslate, riflessi a specchio rotto ed errori di stampa. Il poster si può poi «stampare» con dodici tecniche simulate, dalla xilografia alla stampa 3D, ed esportare in PDF, JPG, PNG, SVG, video o come font OTF.

[Read in English →](README.md)

---

## Perché esiste

A fine Ottocento la Linotype e la Monotype hanno meccanizzato la composizione: una tastiera, una matrice, una riga di metallo fuso, sempre la stessa lettera. randotype tiene la matrice e cambia l'operatore. La lettera si disegna ancora a mano, modulo per modulo, ma ogni modulo può essere spostato, ruotato, duplicato o tolto da un'estrazione casuale. E ogni estrazione si può ripetere identica, perché nasce da un seed.

Il tool è nato da una domanda semplice, fatta da un grafico che lavora dentro una tipografia e il suo museo della stampa: cosa succede se la logica di uno slicer digitale incontra i materiali della stampa? La risposta ha preso tre forme.

- **Il modulo come frammento.** La lettera non è riempita da un'immagine: è fatta di frammenti che la riflettono, come uno specchio rotto. Si può lavorare anche senza immagine, e allora i moduli sono inchiostro pieno.
- **Il caso come parametro.** La casualità non è decorazione. È uno slider (`Math.random() > 0.10 … 0.90`), un seed, un pulsante per estrarre di nuovo. Sei tu a decidere quanto il sistema può decidere.
- **L'errore come materia.** Fuori registro, inchiostro scarico, bordi schiacciati, la carta che prende l'impressione: le cose che uno stampatore cerca di evitare diventano comandi da spingere.

## Cosa fa

| Area | Cosa puoi fare |
|---|---|
| **Glifi** | Disegni ogni carattere sulla griglia, con clic o trascinamento. Puoi partire dall'alfabeto di esempio 5 × 7. Sposti, specchi, inverti, aggiungi caratteri nuovi. |
| **Assi** | La griglia va da 4 a 18 colonne e righe. Tutti i glifi vengono ricalcolati dal tuo disegno, con tratto costante o proporzionale: compressed, condensed, regular, extended, expanded, display. |
| **Poster** | Tre formati verticali per i social (1080 × 1440, 1080 × 1920, 1350 × 1440), margini fissi al 7 % di ogni lato, sfondo di qualsiasi colore, tutti i blocchi di testo che servono, ciascuno in uno dei cinque pesi (Thin, Light, Regular, Bold, Black). Si trascinano sul canvas. |
| **Specchio rotto** | Carichi un'immagine e ogni modulo la riflette: porzione, deriva verso la posizione del modulo, scarto casuale, frammenti capovolti. Oppure usi la foto continua. |
| **Moduli** | Forma (quadrato, arrotondato, cerchio, rombo), spazio, zoom, rotazione e spostamento con variazione, traccia da 1 a 5 pt anche con spessore casuale. |
| **Bordi** | Il contorno del glifo si sgretola, con un alone di frammenti intorno alla lettera. |
| **Generative Math.random** | Per ogni modulo di ogni glifo si estrae un numero: sopra la soglia nasce una copia spostata. Fino a quattro copie, metodi di fusione, opacità e colori propri (unico, palette casuale, un colore per copia). |
| **Motion** | Ricomposizione e respiro in loop, registrati in MP4 o WebM. |
| **Stampa** | Dodici tecniche di stampa simulate sul poster, ognuna con i suoi inchiostri, la sua matrice, la sua carta e i suoi errori. |
| **Scheda di stampa** | Ogni export stampato ha un secondo poster nello stesso formato: tecnica, valori, inchiostri, carta, un dettaglio al 100 %, segni di taglio e crocini di registro, un numero progressivo. |
| **Export** | PDF (poster e scheda in due pagine), JPG, PNG con i credits nei metadati, SVG, video, font OTF (a contorni o a colori OpenType-SVG), progetto JSON. |

## Le dodici tecniche

Le tecniche sono divise per epoca e ognuna parte dagli inchiostri che userebbe davvero.

- **XV–XVIII secolo, rilievo e incisione.** Xilografia (uno o due inchiostri, venatura del legno, segni della sgorbia). Caratteri mobili e torchio (inchiostro schiacciato ai bordi, impressione nella carta). Calcografia (i toni diventano tratti di bulino e tratteggio incrociato, tono di lastra, segno della battuta).
- **Ottocento.** Litografia e cromolitografia (grana della pietra, colori stesi in passaggi separati).
- **Novecento industriale.** Offset (rosetta CMYK, ingrossamento del punto). Rotocalcografia (celle incise, pareti visibili nei pieni). Flessografia (punto molto ingrossato, alone d'inchiostro). Serigrafia (tinte piatte coprenti, trama del telaio, fuori registro).
- **Digitale e 3D.** Laser (retino fine di toner, polvere, bande del tamburo). Getto d'inchiostro (gocce in diffusione d'errore, espansione nella carta, passate della testina). Grande formato (gocce più grandi su tela o vinile). Stampa 3D (strati in rilievo, linee del filamento, luce e ombra).

Ogni tecnica ha i suoi comandi: grandezza e angolo del retino, ingrossamento del punto, passo del bulino, grana della pietra, pareti delle celle, maglia, goccia, strati. Colore e grana della carta, impressione e luce radente, usura e fuori registro sono comuni a tutte. Anche gli errori hanno un seed: *Nuova estrazione* li cambia, il seed li riporta.

Sono simulazioni fatte da un progettista per i progettisti: fedeli alla logica di ogni procedimento, non alla sua fisica.

## Guida rapida

1. **Apri il tool.** Scarica `index.html` e aprilo in Chrome, Safari, Edge o Firefox aggiornati. Funziona offline, senza installazioni e senza server.
2. **Disegna l'alfabeto.** In *Glifi* scegli un carattere e clicca i moduli sulla griglia. I caratteri da disegnare sono tratteggiati; quelli che usi nei testi ma non hai ancora disegnato diventano rossi. Se vuoi una base, carica l'alfabeto di esempio 5 × 7.
3. **Trova la larghezza.** Muovi *Colonne* e *Righe* tra 4 e 18 e guarda cambiare tutto l'alfabeto. Con il tratto costante il peso resta di un modulo.
4. **Componi il poster.** In *Poster* scegli formato e sfondo, scrivi i testi, dai a ciascuno un peso e trascinalo dentro i margini.
5. **Aggiungi un'immagine (se vuoi).** In *Specchio* carica una foto: ogni modulo diventa un frammento che la riflette. Senza immagine i moduli sono pieni, del colore che scegli.
6. **Dai forma ai moduli.** In *Moduli* regoli forma, spazio, rotazione, zoom e traccia. In *Bordi* lasci sgretolare il contorno.
7. **Fai entrare il caso.** In *Random* attivi il livello, abbassi la soglia per avere più copie, scegli offset, fusione e colori. *Nuova estrazione* prova un altro esito.
8. **Stampa.** In *Stampa* accendi l'anteprima, scegli la tecnica e regoli inchiostri, matrice, carta ed errori. Il tempo di calcolo compare nella barra in basso.
9. **Esporta.** Dal pannello *Stampa* esporti PDF, JPG o PNG: ottieni il poster stampato e la sua scheda. Da *Font OTF* dai un nome al font e lo esporti nel peso che vuoi.
10. **Conserva il lavoro.** *Esporta JSON* salva tutto, immagine compresa; *Importa JSON* lo riapre. Annulla e ripeti con Ctrl/Cmd+Z e Shift+Ctrl/Cmd+Z.

## Come funziona

- **Interfaccia.** La versione 2.0 usa l'interfaccia comune dei tool iaco «Il titolo è l'interfaccia»: titoli grandi in DM Sans che danno struttura ai pannelli, filetti da 2 px, angoli vivi, niente ombre, testi dell'interfaccia ad almeno 13–14 px; l'azione principale è in arancio.
- Un solo file HTML autonomo: JavaScript e Canvas 2D, nessun framework, nessuna compilazione, nessuna richiesta in rete.
- Il caso nasce da una funzione di hash con seed: ogni risultato è ripetibile e l'annulla funziona anche sulle estrazioni. L'interfaccia lo scrive `Math.random() > soglia` perché è così che la regola si legge.
- Il ricampionamento della griglia ridisegna lo scheletro di ogni glifo tra le nuove posizioni dei moduli, così il tratto resta di un modulo anche quando la griglia cresce.
- Il motore di stampa separa i colori (CMYK o tinte piatte), li retina (punti, celle, linee, grana della pietra, diffusione d'errore), stende gli inchiostri su una carta procedurale in moltiplica o in coprenza, poi ricava l'impressione dalle zone inchiostrate e la illumina con luce radente.
- I PDF sono scritti direttamente dal tool, un'immagine JPEG per pagina, con autore e credits nelle proprietà del documento.
- L'export OTF usa opentype.js. La versione a colori aggiunge una tabella OpenType-SVG costruita dal tool: tracciati vettoriali senza immagine, frammenti PNG incorporati con l'immagine.

## Limiti da conoscere

- I font a colori (OpenType-SVG) mostrano i colori nelle applicazioni Adobe, in Safari, in Firefox e nelle app Apple. Altrove si vedono i contorni neri.
- La simulazione di stampa gira sul thread principale: da 0,3 a 2 secondi a 1080 × 1440, di più con export a 2× o 3×.
- La prima volta che il tool scarica due file di seguito (poster e scheda in JPG o PNG) il browser può chiedere il permesso.

## Credits

**iaco — randotype** ∴ Conceived and designed by **Antonio Iaconesso** ∴ Released as open source

Antonio Iaconesso è graphic designer e identity systems designer in Calabria. randotype fa parte di *iaco*, una famiglia di tool che progetta per il proprio lavoro di identità visiva, type design ed editoria.

Il punto di partenza è stato lo slicing a griglia del tool online Slicer Studio, ripensato qui intorno alla tipografia e alla stampa.

I componenti di terze parti sono elencati in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Licenza

iaco — randotype è software libero: puoi ridistribuirlo e/o modificarlo secondo i termini della GNU General Public License pubblicata dalla Free Software Foundation, versione 3 o (a tua scelta) successiva. Vedi [LICENSE](LICENSE).

Termini aggiuntivi secondo le sezioni 7(b) e 7(c) della GPL: l’attribuzione “Conceived and designed by Antonio Iaconesso”, mostrata nell’interfaccia e nei file che il tool esporta, va mantenuta in tutte le copie e nelle versioni modificate; le versioni modificate devono essere indicate come tali e non presentarsi come l’originale.

Poster, font, immagini e documenti che crei con il tool sono tuoi e non sono coperti da questa licenza.
