# Istruzioni per agenti e chat che modificano lo Zenchak Hub

Leggi **prima** `README.md` alla radice del repository e `nas/attrezzature/README.md` quando ti occupi di ricerca, selezione o confronto di attrezzature sportive.

## Attrezzature

- Repository: `Zenchak/training-dashboard-bog`
- **File di verità:** `nas/attrezzature/catalogo.json`
- Categoria scarpe: `scarpe`
- Pagina renderizzata: `nas/attrezzature/index.html`
- URL per l'utente: `/attrezzature/` sul NAS; non è il percorso di scrittura.
- Visualizzazione riservata al profilo Bogdan tramite Nginx (sezioni `/attrezzature/` e `/_auth_bogdan`). Non indebolire le regole di accesso.

### Procedura obbligatoria di modifica del catalogo

1. Recupera `nas/attrezzature/catalogo.json` dalla branch principale e leggi il JSON **intero**; non usare un elenco dedotto dalla memoria come fonte.
2. Mantieni tutte le categorie e tutti gli oggetti non coinvolti nella richiesta. Per la chat delle scarpe, cambia unicamente `items` con `category === "scarpe"`, oltre a `updated` se necessario.
3. Preserva `id` stabili e stati «Scartata»/«Acquistata»; usa prezzi e data di controllo solo quando verificati. `imageUrl` è il collegamento foto e `mediaSlot` la preferenza dell'utente, quando presente.
4. Valida il JSON, salva il file completo usando SHA aggiornato e un commit descrittivo, poi rileggi la revisione salvata.
5. Controlla il workflow `Verifica catalogo Attrezzature`. Non dichiarare verificato il NAS senza un controllo reale sull'istanza del NAS.
6. Se una chat non riesce a raggiungere l'URL Tailscale, **continua a lavorare su GitHub**: il browser NAS non è necessario e non sostituisce il connettore di scrittura.

Istruzioni dettagliate e URL diretti: `README.md` e `nas/attrezzature/README.md`.

## Note di sicurezza

Le pagine dell'Hub sono protette, ma il contenuto del repository può essere visibile da GitHub: non salvare segreti, indirizzi, dati finanziari, sanitari o token nel catalogo.
