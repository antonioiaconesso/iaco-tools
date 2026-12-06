# iaco — proof

**Progetta una pubblicazione pagina per pagina e vedine il dorso prima che esista.**

![iaco — proof](media/screenshot.png)

iaco — proof è un tool open source di timone e mockup per pubblicazioni da 4 a 256 pagine. Disponi le pagine come card trascinabili con il loro stato redazionale, scegli la carta da un catalogo di oltre 190 tipi con spessori reali e il tool calcola dorso, scorrimento, segnature e la rilegatura più adatta. Le bozze in PDF si caricano, si rimettono nell’ordine giusto, si commentano e si sfogliano come una copia stampata.

[Read in English →](README.md)

---

## Perché esiste

Il timone di solito è un foglio di calcolo o un foglio appeso al muro. Dice dove vanno le cose, ma non che oggetto ne verrà fuori: quanto spesso, con quale rilegatura, se le pagine cadono sulle segnature giuste. iaco — proof è nato dentro una tipografia per tenere insieme le due domande: ogni cambio di foliazione mostra subito le sue conseguenze sulla carta e sul dorso.

## Cosa fa

| Area | Cosa puoi fare |
|---|---|
| **Pagine** | Card per pagine singole o doppie, con tipologia, titolo e stato redazionale (da fare, in lavorazione, in bozza, in revisione, approvato). Si trascinano sul timone, si cercano e si filtrano. |
| **Carta e dorso** | Catalogo di carte generiche e di oltre 190 sorte di 24 cartiere, con spessori da scheda tecnica. Dorso, scorrimento e peso si calcolano dalla foliazione. |
| **Rilegatura** | Il tool suggerisce la rilegatura (punto metallico, brossura e altre) e avvisa quando la foliazione non è compatibile. |
| **Segnature** | Mostra come le pagine si raggruppano in segnature per la stampa. |
| **Bozze** | Carica il PDF delle bozze e controllalo pagina per pagina nel pannello *Bozze*. Riordina le pagine trascinandole, una alla volta o a gruppi, scambiale o aggiungi pagine bianche: timone, sfoglio ed export seguono il nuovo ordine. Commenta ogni pagina e scarica le bozze, commentate e riordinate. Sfoglia la pubblicazione come un mockup. |
| **Vista** | Doppie o pagine singole, zoom e *Adatta* per vedere tutto il timone senza scorrere. *Solo bozze* nasconde le card e mostra solo le pagine delle bozze. Il footer si riduce a una riga. |
| **Export** | PDF del timone (anche con le bozze), PDF di riepilogo, video MP4 dello sfoglio, file di progetto JSON. |

## Guida rapida

1. Apri `index.html` in un browser recente.
2. In *Nuova pubblicazione* imposta nome, foliazione, copertina e formato, poi crea il timone.
3. In *Pagine* crea le pagine e trascinale sul timone.
4. In *Carta* scegli la carta: dorso e peso si aggiornano subito.
5. Controlla *Riepilogo* e *Segnature* per i dati da mandare in tipografia.
6. Carica il PDF delle bozze in *Bozze* e, se serve, sistemane l’ordine; commentalo e sfoglialo in *Sfoglia*.
7. Esporta il PDF o salva il progetto in JSON.

## Come è fatto

- Un solo file HTML autonomo in JavaScript, senza framework. I progetti si salvano nel browser.
- Dorso e scorrimento si calcolano da foliazione e spessore della carta: valori indicativi, da verificare sempre con lo stampatore.
- L’ordine delle pagine delle bozze si salva nel progetto e torna quando ricarichi lo stesso PDF.
- Le funzioni PDF caricano jsPDF, pdf.js e pdf-lib da cdnjs al primo uso: serve la connessione.

## Credits

iaco — proof ∴ Conceived and designed by Antonio Iaconesso ∴ Released as open source

Font dell'interfaccia: DM Sans (SIL Open Font License 1.1). I componenti di terze parti sono elencati in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Licenza

iaco — proof è software libero: puoi ridistribuirlo e/o modificarlo secondo i termini della GNU General Public License pubblicata dalla Free Software Foundation, versione 3 o (a tua scelta) successiva. Vedi [LICENSE](LICENSE).

Termini aggiuntivi secondo le sezioni 7(b) e 7(c) della GPL: l’attribuzione “Conceived and designed by Antonio Iaconesso”, mostrata nell’interfaccia e nei file che il tool esporta, va mantenuta in tutte le copie e nelle versioni modificate; le versioni modificate devono essere indicate come tali e non presentarsi come l’originale.

Poster, font, immagini e documenti che crei con il tool sono tuoi e non sono coperti da questa licenza.
