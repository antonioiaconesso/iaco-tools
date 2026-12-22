# iaco — text-hool

**Maltratta le texture: i tuoi glifi, una griglia e un campo di noise che non sta mai fermo.**

![iaco — text-hool](media/screenshot.png)

iaco — text-hool è un tool open source per texture generative e composizioni animate. Ogni livello è una griglia di glifi: un campo di noise decide quali celle si accendono, quale glifo usano, come ruota e quanto è grande. Carichi i tuoi SVG o font, dividi una foto in fasce di tono, oppure carichi un file CSV o Excel e lasci che le sue colonne guidino i segni. Esporti PNG, video in loop o HTML animato.

[Read in English →](README.md)

---

## Perché esiste

Spesso la texture è l'ultima cosa che si aggiunge a un progetto: si prende da una libreria e si appoggia sopra. Con iaco — text-hool la costruisci con i tuoi segni. Il nome è text + hooligan, un gioco su «text tool»: qui i glifi non servono a farsi leggere, servono a essere strapazzati.

![Otto composizioni fatte con iaco — text-hool: quattro da glifi e noise, quattro da un'immagine divisa in fasce di tono](media/examples.jpg)

## Cosa fa

| Area | Cosa puoi fare |
|---|---|
| **Glifi** | Carichi fino a 9 glifi da SVG a un colore o dai caratteri di un font OTF, TTF o WOFF. Li riordini trascinandoli. Per iniziare ci sono nove moduli geometrici. |
| **Livelli** | Sovrapponi tutte le griglie che servono. Ognuna usa i tuoi glifi o una forma base (punto, triangolo, rettangolo, stella, binario, ASCII). |
| **Chi sceglie il glifo** | Il noise, il caso (con un peso per ogni glifo), una sequenza per righe, colonne o diagonali, oppure un glifo solo. |
| **Campo** | Casuale, noise morbido, frattale, serpenti, macchie connesse, deriva, gradiente o immagine, con velocità, scala, soglia e regione. |
| **Immagine** | Dividi una foto in fasce di tono con 1–6 soglie, a mano sul grafico dei toni o in automatico. Ogni fascia è un livello con segno, colore e movimento propri. Luminosità, contrasto, sfocatura, dettaglio, dithering, disturbo in loop. |
| **Dati** | Carichi un file CSV o Excel e lo usi come campo. Lo leggi per righe, come mappa (una tabella di numeri) o come punti sulle coordinate; colleghi le colonne ad accensione, corpo, rotazione, colore e glifo; fai scorrere la serie, cambiare colonna nel tempo, ondeggiare o muovere un parametro. Ci sono due esempi sui comuni della Calabria, con legenda a schermo e negli export. |
| **Movimento** | Il campo si muove, i glifi ruotano, cambiano scala e si scambiano. Il loop si chiude sempre esatto. I livelli possono reagire al mouse. |
| **Colore** | Sei colori condivisi da tutto il sistema, 24 inchiostri riso, sovrastampa tra i livelli. |
| **Tavola** | Formati social, quadrato, orizzontali, A4, A3, 50 × 70 cm in proporzione, o misure libere. |
| **Export** | PNG da 1× a 4× (anche con fondo trasparente), MP4 in loop, HTML animato autonomo, progetto JSON. |

## Guida rapida

1. Apri `index.html` in un browser aggiornato.
2. In *Glifi* trascina i tuoi SVG o un font. I tuoi glifi prendono il posto del set iniziale.
3. In *Livelli* scegli la forma e *Chi sceglie*, poi lavora su *Noise*, *Soglia*, *Corpo* e sul movimento nella cella.
4. In *Immagine* carica una foto e sposta le soglie sul grafico dei toni. Per un bianco e nero netto prova una soglia, corpo 6 e dithering al 100 %.
5. In *Colori* cambia la palette o scegli gli inchiostri riso. Metti i livelli in *Sovrastampa* per vederli mescolarsi.
6. In *Dati* carica un file o apri un esempio, poi scegli come leggerlo e quale colonna guida ogni parametro.
7. *Nuovo sistema* estrae tutto di nuovo. Se c'è una foto, la foto resta.
8. *Scarica* esporta PNG, video o HTML. *Progetto → Esporta JSON* salva il progetto: il tool non lo salva da solo.

## Come funziona

- **Interfaccia.** L'interfaccia comune dei tool iaco «Il titolo è l'interfaccia»: titoli grandi in DM Sans che danno struttura ai pannelli, filetti da 2 px, angoli vivi, niente ombre, tema chiaro e scuro; l'azione principale è in arancio.
- Un solo file HTML autonomo: JavaScript e Canvas 2D, nessun framework, nessuna compilazione, nessuna richiesta in rete.
- Il noise è un simplex 4D con seed: due dimensioni per la tavola, due per un cerchio nel tempo. Finito il giro, il campo torna dov'era partito: per questo il loop si chiude esatto.
- I valori del noise sono riportati a una distribuzione uniforme: in un campo di noise la soglia corrisponde quasi alla quota reale di celle vuote.
- La foto viene mediata cella per cella con somme cumulate, così le soglie restano in tempo reale mentre le trascini.
- I fotogrammi del video sono calcolati uno alla volta con WebCodecs, non registrati dallo schermo: il risultato è fluido anche quando l'anteprima non lo è.
- I file di dati sono letti nel browser: separatore, virgola decimale e intestazioni vengono riconosciuti; gli .xlsx sono decompressi con DecompressionStream. Niente viene caricato in rete.
- I credits, e il nome e la fonte del file di dati, sono scritti nei metadati dei file PNG, MP4, HTML e JSON.

## Limiti da conoscere

- La versione 0.7 è una beta.
- I file di dati arrivano a 50.000 righe e 60 colonne; di un Excel si legge solo il primo foglio. È stata provata in Chromium; le segnalazioni da Safari e Firefox sono benvenute.
- L'export video richiede un browser con WebCodecs. Dove manca l'H.264, l'MP4 usa il VP9, che alcuni lettori non aprono.
- Negli SVG il testo va convertito in tracciati. Sfumature, maschere e tracciati di ritaglio vengono ignorati.
- Le foto vengono ridotte a 1200 px sul lato lungo.
- I colori riso a schermo sono solo indicativi.
- Corpi molto piccoli con molti livelli possono rallentare l'anteprima.

## Dati d'esempio

I due esempi (*Comuni della Calabria*, *Calabria in griglia*) usano la popolazione residente 2018–2021 di ISTAT e, per ogni comune, un punto interno al territorio calcolato dai confini amministrativi ISTAT (tramite [geojson-italy](https://github.com/mlocati/geojson-italy)). ISTAT li rilascia con licenza Creative Commons Attribuzione. Dettagli in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Credits

iaco — text-hool ∴ Conceived and designed by Antonio Iaconesso ∴ Released as open source

Font dell'interfaccia: DM Sans (SIL Open Font License 1.1). I componenti di terze parti sono elencati in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Licenza

iaco — text-hool è software libero: puoi ridistribuirlo e/o modificarlo secondo i termini della GNU General Public License pubblicata dalla Free Software Foundation, versione 3 o (a tua scelta) successiva. Vedi [LICENSE](LICENSE).

Termini aggiuntivi secondo le sezioni 7(b) e 7(c) della GPL: l’attribuzione “Conceived and designed by Antonio Iaconesso”, mostrata nell’interfaccia e nei file che il tool esporta, va mantenuta in tutte le copie e nelle versioni modificate; le versioni modificate devono essere indicate come tali e non presentarsi come l’originale.

Poster, font, immagini e documenti che crei con il tool sono tuoi e non sono coperti da questa licenza.
