# Zenchak Hub — punto di accesso per le chat di ricerca attrezzature

Questo repository contiene il codice dell'Hub e l'archivio **canonico** delle attrezzature sportive da valutare. Per aggiornare le ricerche di scarpe, bici, occhialini o accessori **non** serve accedere al NAS, a Tailscale, a un browser autenticato o alla vecchia pagina Allenamenti.

## Percorso esatto da usare sempre

- **Repository:** `Zenchak/training-dashboard-bog` — https://github.com/Zenchak/training-dashboard-bog
- **Archivio unico:** `nas/attrezzature/catalogo.json`
- **File GitHub:** https://github.com/Zenchak/training-dashboard-bog/blob/main/nas/attrezzature/catalogo.json
- **URL RAW (lettura):** https://raw.githubusercontent.com/Zenchak/training-dashboard-bog/main/nas/attrezzature/catalogo.json
- **Guida dettagliata:** https://github.com/Zenchak/training-dashboard-bog/blob/main/nas/attrezzature/README.md
- **Pagina Hub:** `https://ds920plus.taild7745a.ts.net/attrezzature/` (autenticazione personale richiesta).

Il catalogo è un file JSON con `categories` e `items`; ogni prodotto ha un `category`. Per le scarpe usare **esattamente** `"category": "scarpe"`. Le altre categorie sono `bici`, `nuoto` e `altro`.

## Istruzioni operative per qualunque chat sulle scarpe

1. Recupera `nas/attrezzature/catalogo.json` dal repository `Zenchak/training-dashboard-bog` tramite connettore **GitHub**. Per esempio, con l'azione di lettura file usa `repository_full_name="Zenchak/training-dashboard-bog"` e `path="nas/attrezzature/catalogo.json"`. Non cercare l'archivio nel repository Gare, nella cartella `/training/`, nel file `data.js` o in Google Drive.
2. Leggi la struttura esistente e i prodotti già presenti; quando aggiungi confronti, inserisci o aggiorna le voci nella categoria `scarpe`. **Mantieni intatte tutte le altre categorie e le loro schede**.
3. Per aggiornare, usa l'azione GitHub di modifica del file con il suo SHA corrente, l'**intero JSON** valido e un messaggio di commit. Rileggi il file dopo il commit per verificare la modifica. Non confondere il percorso del repository (`nas/attrezzature/catalogo.json`) con l'URL pubblico del browser (`/attrezzature/catalogo.json`).
4. Campi tipici: `id`, `category`, `brand`, `model`, `status`, `priority`, `priceEur`, `priceCheckedAt`, `url`, `imageUrl`, `specs`, `advantages`, `drawbacks`, `notes`. Le colonne visibili sono definite in `categories.find(x=>x.id==="scarpe").fields`. Per una foto usa `imageUrl` con un URL di immagine pertinente, non un'immagine inventata.
5. Le caratteristiche e i prezzi non verificati vanno indicati come `Da verificare` o `null`, non ipotizzati. Mantieni i modelli già presenti, gli stati «Acquistata» e «Scartata» e i riferimenti `mediaSlot` quando presenti.
6. Dopo l'aggiornamento verifica che il workflow «Verifica catalogo Attrezzature» sia passato; l'Hub sincronizza il repository dal NAS. Il successo GitHub **non** dimostra da solo che il NAS abbia completato la sincronizzazione.

## Se una chat dice «non trovo l'Hub»

L'Hub su Tailscale è **una pagina protetta**, quindi un errore 401/403 o l'impossibilità di aprire il NAS dal browser della chat è normale: **non** serve accedervi per scrivere il catalogo. Il file si aggiorna su GitHub.

Se il connettore GitHub non è visibile, la chat deve cercare la connessione GitHub disponibile nel proprio ambiente; la sola lettura può usare il link RAW sopra. Se manca il permesso di **scrittura GitHub**, non dichiarare l'Hub aggiornato e non proporre percorsi inventati: segnala precisamente il blocco di autorizzazione.

**Questo README è il riferimento iniziale da seguire in ogni chat relativa alle attrezzature.**
