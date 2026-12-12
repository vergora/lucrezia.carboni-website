# Lucrezia Carboni — sito personale

Sito statico HTML, CSS e JavaScript vanilla, pronto per GitHub Pages. Non richiede backend, database o build.

## Struttura
- `index.html` — contenuti, SEO, navigazione e sezioni
- `css/style.css` — palette, tipografia, layout responsive e animazioni
- `js/main.js` — selettore IT/EN, menu mobile, lightbox e animazioni
- `assets/images/` — placeholder SVG da sostituire con fotografie reali
- `assets/fonts/` — cartella predisposta per eventuali font locali

## Personalizzazione prima della pubblicazione
1. Sostituisci `assets/images/portrait-placeholder.svg` con il tuo ritratto. Puoi mantenere il nome del file oppure aggiornare il percorso in `index.html`.
2. Sostituisci `gallery-01.svg` … `gallery-04.svg` con fotografie autentiche dei tuoi progetti. Non sono state inserite immagini stock.
3. In `index.html`, cerca `https://example.com`, `https://www.linkedin.com/` e `https://www.instagram.com/` e inserisci i tuoi URL effettivi. I link social attuali sono segnaposto generici.
4. Aggiorna `TUO-DOMINIO.example` nei metadati Open Graph con il dominio definitivo.
5. Controlla la grafia di “DeepTechVoit Big” prima della pubblicazione, come indicato nel brief.
6. I tre riquadri Fragments e gli spazi per laboratori/associazione sono placeholder modificabili: inserisci solo testi e informazioni confermati.

## Pubblicazione gratuita con GitHub Pages
1. Crea o accedi a un account su https://github.com.
2. Crea un repository, ad esempio `lucrezia-carboni-site`.
3. Carica tutti i file e le cartelle mantenendo la struttura (non caricare solo `index.html`).
4. Nel repository apri **Settings → Pages**.
5. In **Build and deployment**, scegli **Deploy from a branch**, seleziona `main` e `/ (root)`, quindi salva.
6. Dopo la pubblicazione, GitHub mostrerà un indirizzo simile a `https://TUO-USERNAME.github.io/lucrezia-carboni-site/`.

## Dominio personalizzato
- Acquista o usa un dominio già in tuo possesso.
- In **Settings → Pages → Custom domain**, inserisci il dominio (es. `www.tuodominio.it`) e salva.
- Configura presso il gestore DNS i record indicati nella guida GitHub Pages. Per un sottodominio `www` si usa normalmente un record `CNAME` verso `TUO-USERNAME.github.io`; per il dominio principale si configurano i record A/AAAA indicati da GitHub.
- Attendi la propagazione DNS, abilita **Enforce HTTPS** quando disponibile.
- Sostituisci il valore `og:url` in `index.html` con l'indirizzo reale.

## Google Sites
Google Sites non è un hosting per un intero progetto HTML/CSS/JS da caricare come file. Puoi:
- pubblicare questo progetto su GitHub Pages e poi incorporare l'URL in Google Sites con **Inserisci → Incorpora → URL**; oppure
- usare GitHub Pages come sito principale e condividere direttamente il suo URL.

L'incorporamento in una pagina Google Sites può mostrare il sito dentro un riquadro; per un'esperienza a tutto schermo è preferibile condividere il link GitHub Pages come sito autonomo.

## Nota tecnica
Il selettore lingua traduce i contenuti editoriali e conserva la scelta nel browser. La galleria apre una lightbox. I link mailto sono attivi. I link social/showreel sono segnaposto da aggiornare. Le immagini SVG presenti sono solo segnaposto grafici, non fotografie reali.
