# Fratelli Marrazzo — Cloudflare Pages

Progetto unico, senza framework, build o dipendenze di produzione. Tutto il backend e rendering pubblico è in `site/_worker.js` (Pages Advanced Mode). Il pannello è in `site/admin.html` e `site/admin.js`.

## Deploy GitHub + Pages
1. Estrai lo ZIP e carica i file nella radice di un repository GitHub. Non caricare lo ZIP come file unico.
2. Cloudflare > Workers & Pages > Create > Pages > Connect to Git. Framework preset: None. Build command: vuoto (se richiesto: `exit 0`). Build output directory: `site`. Root directory: radice repository.
3. Crea un database D1, ad esempio `marrazzo-db`. Apri la console D1, esegui tutto `schema.sql` (oppure esegui le quattro istruzioni separatamente). Non inserire password nel SQL.
4. Crea bucket R2 privato, ad esempio `marrazzo-media`. Non serve un URL pubblico R2.
5. Nelle impostazioni del progetto Pages, sezione Bindings, aggiungi D1 con nome esatto `DB` e R2 con nome esatto `MEDIA`. Nella sezione Variables and Secrets aggiungi `ADMIN_PASSWORD` come secret, password casuale robusta di almeno 14 caratteri. Configura anche l'ambiente preview se intendi utilizzarlo, preferibilmente con database separato.
6. Esegui un nuovo deploy dopo i binding. Visita l'indirizzo pages.dev e `/admin`. Accedi con la password impostata. Salva una bozza, apri anteprima, pubblica, ricarica la home. Carica una foto e verificane la visualizzazione.
7. Prima del cambio dominio completa le informazioni legali, verifica tutti i contatti, immagini e marchi. Configura il dominio personalizzato da Pages e controlla DNS, redirect e Search Console. Non disattivare il vecchio hosting prima di avere trasferito tutte le immagini autorizzate.

## Uso
- Un solo account amministratore tramite secret Cloudflare. Cookie HttpOnly/Secure/SameSite Strict, sessioni 12 ore, rate limit login. Per cambiare password aggiornare secret e cancellare le sessioni D1 (`DELETE FROM sessions;`).
- Pagine e sezioni modificabili, riordino, duplicazione, rimozione, visibilità, bozze e anteprima. Per un nuovo settore creare anche la relativa pagina con lo stesso slug. Per aggiungere una nuova pagina al menu utilizzare Navigazione. Cambiando slug, aggiornare menu e redirect.
- Portfolio, servizi, marchi, dati aziendali, colori, font, logo, menu, SEO e redirect gestiti dal pannello. I blocchi hanno layout predefiniti, non posizionamento libero. Anteprima con larghezza simulata; salvare prima di pubblicare.
- Media: caricamento JPEG/PNG/WebP/GIF/MP4/PDF fino a 20 MB, copia URL per gallerie (un URL per riga), rimozione protetta da riferimenti nelle bozze, sito pubblico e revisioni. R2 non espone l'elenco pubblicamente. I singoli file caricati sono accessibili tramite URL. Non caricare materiali riservati.
- Cronologia: snapshot del sito precedente a ogni pubblicazione; ripristino come bozza. Non è un backup indipendente: esportare D1 e salvare copie dei file R2 periodicamente.

## Contenuti iniziali e limiti da verificare
Contenuti redazionali sintetizzati dalle pagine pubbliche del vecchio sito, cinque progetti reali con attribuzioni e una foto ciascuno. Foto del portfolio collegate al CDN del vecchio sito, non scaricate: sostituirle con copie autorizzate in R2. Foto dei settori e loghi partner da caricare, logo provvisorio ritagliato dal JPEG fornito. Nessun orario o WhatsApp inventato. Privacy/cookie da completare prima della messa online. Nessun tracker attivo, nessun cookie non necessario nel sito pubblico. Non inclusi: catalogo, e-commerce, modulo contatti, utenti multipli, ritaglio automatico immagini, cartelle media, analytics/pixel e banner consenso per futuri tracker. Non promette la gratuità dei servizi Cloudflare oltre le quote applicabili. Contatti e marchi da riconfermare. Sitemap e redirect iniziali non sostituiscono un crawl SEO completo. Il sito usa link esterni per le mappe, senza iframe di terze parti.

Fonti: https://www.fratellimarrazzoedilizia.it/ e pagine azienda, contatti, edilizia e ferramenta, wellness, riscaldamento del dominio. Immagini: CDN irp.cdn-website.com del sito originario.

## Test
`npm test` (Node 22, nessuna installazione necessaria). Verifica rendering, status, protezione API, redirect e sitemap. Controllo sintassi: `node --check site/_worker.js` e `node --check site/admin.js`. Test D1/R2 e browser reale da eseguire su Pages con binding effettivi. Il pacchetto non crea risorse Cloudflare e non pubblica il dominio automaticamente.
