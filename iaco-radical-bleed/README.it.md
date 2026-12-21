# iaco — radical bleed

**Guarda la copertina in tre dimensioni prima che vada in stampa.**

![iaco — radical bleed](media/screenshot.png)

iaco — radical bleed è un'anteprima 3D open source delle copertine di stampa. Da formato, pagine, carta e rilegatura calcola il dorso e la stesa esterna e interna con quote e cordonature, poi mostra il libro come oggetto 3D: da solo, sul tavolo o su uno scaffale con altri libri. Gestisce alette, sovraccoperta, fascetta e rilegatura bodoniana.

[Read in English →](README.md)

---

## Perché esiste

Una copertina si progetta in piano e vive in tre dimensioni. La larghezza del dorso dipende da carta e pagine, le alette cambiano con la rilegatura, e la prima volta che si tiene il libro in mano spesso è troppo tardi. iaco — radical bleed mette il calcolo e l'oggetto nella stessa finestra.

## Cosa fa

| Area | Cosa puoi fare |
|---|---|
| **Rilegatura** | Brossura con o senza alette, cartonato, punto metallico, bodoniana; blocco fresato o cucito. |
| **Dorso** | Calcolato da pagine e spessore della carta, con tipi di carta generici o con la tua *Carta personalizzata* (nome, grammatura, micron, finitura e tinta). |
| **Stesa** | Stesa esterna e, se caricata, interna, al rifilo: cordonature, cerniere e unghie del cartonato; cordonatura di cortesia nelle brossure; legenda e margini. |
| **Extra** | Sovraccoperta con file, carta e alette proprie, fascetta. Codice a barre vero nel segnaposto, se l'ISBN è valido. |
| **Verifica** | Avvisi su dorso, pagine, alette, risoluzione, ISBN e carte, con il conteggio sempre visibile accanto al dorso. |
| **Scene** | Libro singolo, sul tavolo, a scaffale fino a 10 copie o tra libri casuali. |
| **Export** | Mockup PNG, tavola viste, copertina stesa in PDF o SVG con elementi a scelta (grafica, quote, rifilo, cordonature, margini, crocini, legenda), scheda tecnica, video MP4, progetto JSON. |

## Guida rapida

1. Apri `index.html` in un browser recente. Il tasto *EN / IT* cambia la lingua dell'interfaccia.
2. In *Nuovo progetto editoriale* imposta titolo, rilegatura, formato, pagine e carte.
3. Carica la grafica di copertina al rifilo. Un PDF di due pagine riempie da solo esterno e interno.
4. Ruota il libro in 3D e cambia scena.
5. Esporta il mockup, la copertina stesa con gli elementi che ti servono o la scheda tecnica per la tipografia.

## Carte

Il tool non contiene cataloghi di produttori. In elenco ci sono solo **tipi di carta generici** (patinata, usomano, avoriata da libro, cartoncino…) con valori medi di spessore.

Per la carta reale scegli **Carta personalizzata** e scrivi i tuoi dati: nome, grammatura, spessore in micron, finitura e tinta. Con *Salva tra le mie carte* la ritrovi nei progetti successivi. L'elenco resta solo nel tuo browser: non viene inviato a nessuno e sparisce se cancelli i dati del sito. La carta usata in un progetto si salva anche nel suo file JSON.

I valori sono indicativi: conferma sempre il dorso con la tipografia. Nome e dati delle carte personalizzate li inserisce chi usa il tool; gli eventuali marchi restano dei rispettivi proprietari, che non sono collegati a questo progetto.

## Come è fatto

- **Interfaccia.** Dalla versione 3.0 il tool usa l'interfaccia comune dei tool iaco «Il titolo è l'interfaccia»: titoli grandi in DM Sans che danno struttura ai pannelli, filetti da 2 px, angoli vivi, niente ombre, testi dell'interfaccia ad almeno 13–14 px; l'azione principale è in arancio.
- Un solo file HTML con three.js e mp4-muxer incorporati.
- **Al rifilo.** Dalla versione 3.2 il tool lavora sempre al rifilo, senza abbondanze: quelle per la stampa vanno preparate nel file esecutivo.
- **Scheda tecnica.** Dalla versione 3.1 si stampa in una sola pagina A4.
- I valori del dorso sono indicativi e vanno verificati con lo stampatore.
- **Tutto offline.** Dalla versione 3.4 anche lettura ed export dei PDF funzionano senza connessione: pdf.js e jsPDF sono dentro il file.
- **File ricevuti da altri.** Dalla versione 3.4 i PDF si leggono con una libreria aggiornata, senza esecuzione di codice, e dei progetti JSON si tengono solo i dati che il tool conosce.
- **Italiano e inglese.** Dalla versione 3.4 interfaccia, scheda tecnica ed export sono nelle due lingue.
- **Tastiera.** Tutte le scelte si fanno anche con Tab, frecce e Invio.
- La stesa in PDF o SVG contiene un'immagine RGB della grafica: serve per controllo e preventivo, non come esecutivo di stampa.

## Credits

iaco — radical bleed ∴ Conceived and designed by Antonio Iaconesso ∴ Released as open source

Font dell'interfaccia: DM Sans (SIL Open Font License 1.1). I componenti di terze parti sono elencati in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Licenza

iaco — radical bleed è software libero: puoi ridistribuirlo e/o modificarlo secondo i termini della GNU General Public License pubblicata dalla Free Software Foundation, versione 3 o (a tua scelta) successiva. Vedi [LICENSE](LICENSE).

Termini aggiuntivi secondo le sezioni 7(b) e 7(c) della GPL: l’attribuzione “Conceived and designed by Antonio Iaconesso”, mostrata nell’interfaccia e nei file che il tool esporta, va mantenuta in tutte le copie e nelle versioni modificate; le versioni modificate devono essere indicate come tali e non presentarsi come l’originale.

Poster, font, immagini e documenti che crei con il tool sono tuoi e non sono coperti da questa licenza.
