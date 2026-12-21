# Attrezzature · catalogo comparativo (solo profilo Bogdan nell'Hub)

Pagina: `/attrezzature/`
Archivio: `nas/attrezzature/catalogo.json`
Interfaccia: `nas/attrezzature/index.html`
Icona Home personalizzabile: slot `home-attrezzature`.

## Come aggiornare le tabelle nelle chat future

**Per qualsiasi chat, il punto di partenza è il README alla radice del repository:** https://github.com/Zenchak/training-dashboard-bog/blob/main/README.md (e `AGENTS.md`).

**Per le scarpe usare `category: "scarpe"` e aggiornare soltanto le relative schede**. Non ricercare il catalogo nel NAS/Tailscale, né nei file storici di Allenamenti.

Modificare soltanto `nas/attrezzature/catalogo.json` per inserire, eliminare o correggere prodotti, salvo nuove funzionalità grafiche. Il sito genera automaticamente tutte le tabelle e le schede mobili leggendo questo JSON, senza aggiungere HTML manuale.

Schema:
- `categories`: `{id,label,icon,subtitle,criteria,fields:[{key,label}]}`.
- `items`: `{id,category,brand,model,status,priority,priceEur,priceCheckedAt,url,imageUrl,mediaSlot,specs,advantages,drawbacks,notes}`.
- `specs`: oggetto con chiavi indicate in `categories[].fields`.
- `priceEur`: numero in euro oppure `null` se non verificato.
- `priceCheckedAt`: data ISO `YYYY-MM-DD` quando il prezzo è stato realmente controllato, altrimenti `null`.
- `url`: link specifico alla scheda/offerta del prodotto (HTTPS o HTTP), oppure stringa vuota.
- `imageUrl`: URL della fotografia del prodotto (se pertinente e verificato); `mediaSlot`: slot di personalizzazione già assegnato dall'utente, da preservare se presente.
- `status`: usare di preferenza `Da valutare`, `In shortlist`, `Da provare`, `Scartata`, `Acquistata`.
- `priority`: `Alta`, `Media`, `Bassa`.
- `updated`: data ISO del cambiamento.

Categorie attuali: `scarpe`, `bici`, `nuoto`, `altro`. Nuove categorie funzionano senza cambiare la pagina: basta aggiungere la relativa definizione e i prodotti.

Non inventare prezzi, disponibilità, compatibilità, peso, stack, drop, componenti e idoneità regolamentare. Se sconosciuto, usare `null` per prezzo e `Da verificare` nei campi di testo. Distinguere caratteristiche dichiarate, fatti verificati e valutazioni soggettive nelle `notes`.

Gli articoli attuali sono **punti di partenza dalle conversazioni**, non raccomandazioni definitive né annunci live verificati. Le sezioni Bici, Nuoto e Altro contengono già prodotti; non sostituirle o eliminarle quando si lavora sulle scarpe.

## Sicurezza e pubblicazione
- Visibilità: tessera `data-visible-profile="Bogdan"` subito dopo Allenamenti in `nas/public-index.html`.
- Autorizzazione server: `/_auth_bogdan` in `nas/nginx.conf` per pagina, elenco e JSON. Camilla non ha accesso via sito.
- I dati del JSON sono mantenuti nel repository GitHub. **Non inserirvi password, dati sanitari, indirizzi o altre informazioni personali riservate**, perché la visibilità nel sito non equivale alla riservatezza del repository.
- L'updater NAS sincronizza GitHub periodicamente. La risposta HTTP e l'autorizzazione NAS vanno provate da client autenticato.
