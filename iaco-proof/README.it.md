# iaco — proof

**Progetta una pubblicazione pagina per pagina e vedine il dorso prima che esista.**

![iaco — proof](media/screenshot.png)

iaco — proof è un tool open source di timone e mockup per pubblicazioni da 4 a 256 pagine. Disponi le pagine come card trascinabili con il loro stato redazionale, scegli un tipo di carta generico o inserisci la tua, e il tool calcola dorso, scorrimento, segnature e la rilegatura più adatta. Le bozze in PDF si caricano, si rimettono nell’ordine giusto, si commentano e si sfogliano come una copia stampata.

[Read in English →](README.md)

---

## Perché esiste

Il timone di solito è un foglio di calcolo o un foglio appeso al muro. Dice dove vanno le cose, ma non che oggetto ne verrà fuori: quanto spesso, con quale rilegatura, se le pagine cadono sulle segnature giuste. iaco — proof è nato dentro una tipografia per tenere insieme le due domande: ogni cambio di foliazione mostra subito le sue conseguenze sulla carta e sul dorso.

## Cosa fa

| Area | Cosa puoi fare |
|---|---|
| **Pagine** | Card per pagine singole o doppie, con tipologia, titolo e stato redazionale (da fare, in lavorazione, in bozza, in revisione, approvato). Si trascinano sul timone, si cercano e si filtrano. |
| **Carta e dorso** | Tipi di carta generici e *Carta personalizzata*: nome, grammatura, micron, finitura e tinta, da salvare tra le tue carte. Dorso, scorrimento e peso si calcolano dalla foliazione. |
| **Rilegatura** | Il tool suggerisce la rilegatura (punto metallico, brossura e altre) e avvisa quando la foliazione non è compatibile. |
| **Segnature** | Mostra come le pagine si raggruppano in segnature per la stampa. |
| **Bozze** | Carica il PDF delle bozze e controllalo pagina per pagina nel pannello *Bozze*. Riordina le pagine trascinandole, una alla volta o a gruppi, scambiale o aggiungi pagine bianche: timone, sfoglio ed export seguono il nuovo ordine. Commenta ogni pagina e scarica le bozze, commentate e riordinate. Sfoglia la pubblicazione come un mockup. |
| **Vista** | Doppie o pagine singole, zoom e *Adatta* per vedere tutto il timone senza scorrere. *Solo bozze* nasconde le card e mostra solo le pagine delle bozze. Il footer si riduce a una riga. |
| **Export** | PDF del timone (anche con le bozze), PDF di riepilogo, video MP4 dello sfoglio, file di progetto JSON. |

## Guida rapida

1. Apri `index.html` in un browser recente.
2. In *Nuova pubblicazione* imposta nome, foliazione, copertina e formato, poi crea il timone.
3. In *Pagine* crea le pagine e trascinale sul timone.
4. In *Carta* scegli un tipo generico o inserisci la tua carta: dorso e peso si aggiornano subito.
5. Controlla *Riepilogo* e *Segnature* per i dati da mandare in tipografia.
6. Carica il PDF delle bozze in *Bozze* e, se serve, sistemane l’ordine; commentalo e sfoglialo in *Sfoglia*.
7. Esporta il PDF o salva il progetto in JSON.

## Carte

Il tool non contiene cataloghi di produttori. In elenco ci sono solo **tipi di carta generici** (patinata, usomano, avoriata da libro, cartoncino…) con valori medi di spessore.

Per la carta reale scegli **Carta personalizzata** e scrivi i tuoi dati: nome, grammatura, spessore in micron, finitura e tinta. Con *Salva tra le mie carte* la ritrovi nei progetti successivi. L'elenco resta solo nel tuo browser: non viene inviato a nessuno e sparisce se cancelli i dati del sito. La carta usata in un progetto si salva anche nel suo file JSON.

I valori sono indicativi: conferma sempre il dorso con la tipografia. Nome e dati delle carte personalizzate li inserisce chi usa il tool; gli eventuali marchi restano dei rispettivi proprietari, che non sono collegati a questo progetto.

## Come è fatto

- **Interfaccia.** Dalla versione 3.0 il tool usa l'interfaccia comune dei tool iaco «Il titolo è l'interfaccia»: titoli grandi in DM Sans che danno struttura ai pannelli, filetti da 2 px, angoli vivi, niente ombre, testi dell'interfaccia ad almeno 13–14 px; l'azione principale è in arancio.
- Un solo file HTML autonomo in JavaScript, senza framework. I progetti si salvano nel browser.
- Dorso e scorrimento si calcolano da foliazione e spessore della carta: valori indicativi, da verificare sempre con lo stampatore.
- L’ordine delle pagine delle bozze si salva nel progetto e torna quando ricarichi lo stesso PDF.
- **Tutto offline.** Dalla versione 3.3 anche lettura ed export dei PDF funzionano senza connessione: pdf.js, jsPDF e pdf-lib sono dentro il file.
- **File ricevuti da altri.** Dalla versione 3.3 i PDF si leggono con una libreria aggiornata, senza esecuzione di codice, e dei progetti JSON si tengono solo i dati che il tool conosce.

## Credits

iaco — proof ∴ Conceived and designed by Antonio Iaconesso ∴ Released as open source

Font dell'interfaccia: DM Sans (SIL Open Font License 1.1). I componenti di terze parti sono elencati in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Licenza

iaco — proof è software libero: puoi ridistribuirlo e/o modificarlo secondo i termini della GNU General Public License pubblicata dalla Free Software Foundation, versione 3 o (a tua scelta) successiva. Vedi [LICENSE](LICENSE).

Termini aggiuntivi secondo le sezioni 7(b) e 7(c) della GPL: l’attribuzione “Conceived and designed by Antonio Iaconesso”, mostrata nell’interfaccia e nei file che il tool esporta, va mantenuta in tutte le copie e nelle versioni modificate; le versioni modificate devono essere indicate come tali e non presentarsi come l’originale.

Poster, font, immagini e documenti che crei con il tool sono tuoi e non sono coperti da questa licenza.
