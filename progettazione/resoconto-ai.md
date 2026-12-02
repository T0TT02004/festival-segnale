## Sessione 1

**Cosa ho chiesto:**

Ho fornito i file HTML, CSS e JSON iniziali del sito e ho chiesto supporto passo dopo passo per completare le consegne:
  1. completamento di *dati/sedi.json* (3 sedi) e *dati/eventi.json* (6 eventi collegati tramite sede_id);
  2. generazione dinamica delle schede in *programma.html* tramite *fetch*;
  3. integrazione in *info.html* della sezione «Meteo a Torino adesso» tramite l'API di Open-Meteo;
  5. correzione dell'allineamento e dei margini laterali in *programma.html*.

**Cosa ho usato, modificato o scartato:**

*Usato:* le strutture JSON per `sedi.json` ed `eventi.json`, la scheda dati e il diagramma Mermaid per `SCHEMA.md`, e gli script `fetch` per `programma.html` e `info.html`.

*Modificato/Scartato:* invece di sovrascrivere l'intero codice di `programma.html` proposto inizialmente, ho chiesto di isolare solo le righe da sostituire per facilitare un eventuale *undo last commit*.

**Come ho verificato:**

Ho controllato l'assenza di errori di sintassi nell'editor di VS Code e ho verificato nel browser la resa grafica, la responsività e la correttezza dei dati caricati.

**Problemi riscontrati e soluzioni:**

*Errore di sintassi JSON (`End of file expected`):* avevo incollato per errore il contenuto di entrambi i JSON dentro `eventi.json` e creato `SCHEMA` senza estensione `.md`. Ho risolto separando i due array nei rispettivi file e rinominando il file in `SCHEMA.md`.

*Margini laterali mancanti in `programma.html`:* sostituendo il codice avevo lasciato `</main>` chiuso prima della griglia degli eventi, facendola uscire dal `.container`. Ho spostato la chiusura `</main>` dopo `<section class="content-section">` ripristinando i margini coerenti con `index.html` e `info.html`.

## Sessione 2

**Cosa ho chiesto:**

Ho fornito i file `sedi.json`, `eventi.json`, `programma.html`, `index.html` e gli indirizzi di pubblicazione del Google Foglio per completare il passaggio da JSON locali a CSV remoti:
1. conversione di `dati/sedi.json` e `dati/eventi.json` nei rispettivi file CSV
2. aggiornamento di `programma.html` per leggere eventi e sedi tramite la libreria **Papa Parse** dagli indirizzi CSV pubblicati
3. supporto nell'inserimento della formula `IMPORTFEED` + `CHOOSECOLS` in Google Fogli per importare il feed RSS di ANSA Piemonte nella scheda `notizie`

**Cosa ho usato, modificato o scartato:**

*Usato:* i file CSV generati per importare i dati nel foglio di calcolo, la libreria Papa Parse da CDN e gli script per il parsing dei CSV remoti e la formattazione delle date in italiano in `programma.html` e `index.html`.

**Come ho verificato:**

Ho verificato l'importazione delle 3 sedi, dei 6 eventi e delle 5 notizie RSS nelle rispettive schede di Google Fogli e controllato nel browser che sia `programma.html` sia la nuova sezione «Notizie da Torino» in `index.html` caricassero correttamente i dati remoti senza errori in console.

**Problemi riscontrati e soluzioni:**

*Incolla della formula RSS nella scheda `notizie`:* l'incolla speciale (`Ctrl+Maiusc+V`) non inseriva il testo nella cella; ho risolto entrando direttamente nella modalità di modifica della cella `A2` e incollando la formula con `Ctrl+V`, verificando che le celle `B2` e `C2` fossero vuote per permettere l'espansione automatica.

*Sezione notizie non visibile in `index.html`:* in un primo momento avevo aggiunto solo lo `<script>` JavaScript dimenticando di inserire il blocco HTML `<section>` nel `<main>`, quindi lo script non trovava gli elementi `stato-notizie` e `lista-notizie`. Ho risolto inserendo la `<section class="content-section">` prima della chiusura `</main>`.
