# iaco — identity preview

**Un layout, tutti i formati: verifica come si adatta un'identità prima di ridimensionarla a mano.**

![iaco — identity preview](media/screenshot.png)

iaco — identity preview è un tool open source che mostra come un layout si adatta a molti formati insieme. Carichi un SVG a livelli esportato da Affinity; ogni livello diventa un elemento con la sua ancora. Il tool lo ridisegna su formati in proporzione da 9:16 a 16:9 o a misura, con guide e avvisi su collisioni e margini.

[Read in English →](README.md)

---

## Perché esiste

Un sistema di identità si mette alla prova quando esce dal layout principale: una story, un banner, un manifesto, un post quadrato. iaco — identity preview li mostra tutti insieme da un solo file, così le regole del sistema si verificano prima di fare gli adattamenti.

## Cosa fa

| Area | Cosa puoi fare |
|---|---|
| **SVG a livelli** | Ogni livello esportato da Affinity diventa un elemento con un'ancora. |
| **Formati** | Formati in proporzione da 9:16 a 16:9 e a misura, con libreria. |
| **Adattamento** | Regola di scala, area utile, margini, correzioni per singolo formato. |
| **Guide e avvisi** | Collisioni tra elementi e avvisi sui margini. |
| **Export** | Tavola PNG e SVG, formati singoli in SVG in uno ZIP, progetto JSON. |

## Guida rapida

1. Apri `index.html` in un browser recente.
2. Trascina un SVG a livelli o prova la demo.
3. Scegli i formati da visualizzare.
4. Regola ancore e adattamento, correggi i singoli formati dove serve.
5. Esporta la tavola o i formati singoli.

## Come è fatto

- **Interfaccia.** La versione 2.0 usa l'interfaccia comune dei tool iaco «Il titolo è l'interfaccia»: titoli grandi in DM Sans che danno struttura ai pannelli, filetti da 2 px, angoli vivi, niente ombre, testi dell'interfaccia ad almeno 13–14 px; l'azione principale è in arancio.
- Un solo file HTML autonomo, JavaScript e SVG, nessuna richiesta di rete.

## Credits

iaco — identity preview ∴ Conceived and designed by Antonio Iaconesso ∴ Released as open source

Font dell'interfaccia: DM Sans (SIL Open Font License 1.1). I componenti di terze parti sono elencati in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Licenza

iaco — identity preview è software libero: puoi ridistribuirlo e/o modificarlo secondo i termini della GNU General Public License pubblicata dalla Free Software Foundation, versione 3 o (a tua scelta) successiva. Vedi [LICENSE](LICENSE).

Termini aggiuntivi secondo le sezioni 7(b) e 7(c) della GPL: l’attribuzione “Conceived and designed by Antonio Iaconesso”, mostrata nell’interfaccia e nei file che il tool esporta, va mantenuta in tutte le copie e nelle versioni modificate; le versioni modificate devono essere indicate come tali e non presentarsi come l’originale.

Poster, font, immagini e documenti che crei con il tool sono tuoi e non sono coperti da questa licenza.
