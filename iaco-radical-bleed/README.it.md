# iaco — radical bleed

**Guarda la copertina in tre dimensioni prima che vada in stampa.**

![iaco — radical bleed](media/screenshot.png)

iaco — radical bleed è un'anteprima 3D open source delle copertine di stampa. Da formato, pagine, carta e rilegatura calcola il dorso e la stesa con abbondanze e cordonature, poi mostra il libro come oggetto 3D: da solo, sul tavolo o su uno scaffale con altri libri. Gestisce alette, sovraccoperta, fascetta e rilegatura bodoniana.

[Read in English →](README.md)

---

## Perché esiste

Una copertina si progetta in piano e vive in tre dimensioni. La larghezza del dorso dipende da carta e pagine, le alette cambiano con la rilegatura, e la prima volta che si tiene il libro in mano spesso è troppo tardi. iaco — radical bleed mette il calcolo e l'oggetto nella stessa finestra.

## Cosa fa

| Area | Cosa puoi fare |
|---|---|
| **Rilegatura** | Brossura con o senza alette, cartonato, punto metallico, bodoniana; blocco fresato o cucito. |
| **Dorso** | Calcolato da pagine e spessore della carta, con catalogo carte. |
| **Stesa** | Stesa con abbondanze, cordonature, cerniere e unghie del cartonato; cordonatura di cortesia nelle brossure; legenda e margini. |
| **Extra** | Sovraccoperta con file e alette proprie, fascetta. |
| **Scene** | Libro singolo, sul tavolo, a scaffale fino a 10 copie o tra libri casuali. |
| **Export** | Mockup PNG, tavola viste, template SVG e PDF, scheda tecnica, video MP4, progetto JSON. |

## Guida rapida

1. Apri `index.html` in un browser recente.
2. In *Nuovo progetto editoriale* imposta titolo, rilegatura, formato, pagine e carte.
3. Carica la grafica di copertina: la stesa si mostra con abbondanze e cordonature.
4. Ruota il libro in 3D e cambia scena.
5. Esporta il mockup, il template per il grafico o la scheda tecnica per la tipografia.

## Come è fatto

- Un solo file HTML con three.js e mp4-muxer incorporati.
- I valori del dorso sono indicativi e vanno verificati con lo stampatore.
- Export e lettura dei PDF usano jsPDF e pdf.js da cdnjs: al primo uso serve la connessione.

## Credits

iaco — radical bleed ∴ Conceived and designed by Antonio Iaconesso ∴ Released as open source

Font dell'interfaccia: DM Sans (SIL Open Font License 1.1). I componenti di terze parti sono elencati in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Licenza

iaco — radical bleed è software libero: puoi ridistribuirlo e/o modificarlo secondo i termini della GNU General Public License pubblicata dalla Free Software Foundation, versione 3 o (a tua scelta) successiva. Vedi [LICENSE](LICENSE).

Termini aggiuntivi secondo le sezioni 7(b) e 7(c) della GPL: l’attribuzione “Conceived and designed by Antonio Iaconesso”, mostrata nell’interfaccia e nei file che il tool esporta, va mantenuta in tutte le copie e nelle versioni modificate; le versioni modificate devono essere indicate come tali e non presentarsi come l’originale.

Poster, font, immagini e documenti che crei con il tool sono tuoi e non sono coperti da questa licenza.
