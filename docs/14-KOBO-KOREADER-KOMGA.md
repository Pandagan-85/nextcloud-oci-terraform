# Kobo + KOReader + Komga via Tailscale

Come leggere su un Kobo (KOReader) i manga di Komga, che è raggiungibile solo via
Tailscale, con i progressi di lettura sincronizzati su Komga.

Komga resta l'unico punto di verità: tiene la libreria e i progressi, e ogni client
(Kobo, Komikku, web) legge e scrive lì.

---

## Schema

```
Kobo (KOReader)
  +-- plugin Tailscale (userspace) -- proxy HTTP 127.0.0.1:1056
        |
        v  tailnet (WireGuard)
Server Oracle
  +-- tailscale serve :25601 (HTTP, solo tailnet) --> Komga localhost:25600
  +-- tailscale serve :25600 (HTTPS)              --> Komga localhost:25600
```

### Perché una porta HTTP in più

Sul Kobo Tailscale gira solo in **userspace**: non crea un'interfaccia di rete, quindi
KOReader raggiunge la tailnet solo passando dal proxy HTTP locale del plugin. Attraverso
quel proxy l'**HTTPS non funziona** né per il Progress sync né per il plugin Komga, che
falliscono con errori di connessione o con un `502`.

Per questo Komga è esposto anche in HTTP semplice sulla porta `25601`. Il rischio è
basso:

- la regola è `tailscale serve`, non `funnel`: la porta è raggiungibile solo dai
  dispositivi della tailnet, non da internet;
- il traffico viaggia comunque dentro il tunnel WireGuard di Tailscale, che è cifrato;
- l'accesso a Komga richiede comunque la API key.

---

## Server

La regola **non** è gestita da Terraform né da `docker compose`. `tailscale serve --bg`
la salva nella configurazione di Tailscale e sopravvive ai riavvii, ma se il server
viene ricostruito va rifatta a mano.

```bash
# Aggiungi (oltre alla regola HTTPS su 25600 già presente)
sudo tailscale serve --bg --http=25601 http://localhost:25600

# Verifica
sudo tailscale serve status

# Rimuovi
sudo tailscale serve --http=25601 off
```

Test da un PC della tailnet:

```bash
# Senza chiave: 401 = Komga risponde e la regola funziona
curl -s -o /dev/null -w '%{http_code}\n' http://<tailscale-hostname>:25601/api/v1/series

# Con la chiave: 200 = la API key è valida per il Progress sync
curl -i -H "x-auth-user: <API_KEY>" -H "x-auth-key: x" \
  http://<tailscale-hostname>:25601/koreader/users/auth
```

---

## Komga

1. **Hash per KOReader.** Libreria manga → *Options* → attiva *Compute hash for files
   for KOReader*, poi lancia *Analyze* perché calcoli l'hash dei file già presenti.
   Senza hash il Progress sync non riconosce i volumi.
2. **Ruolo.** L'utente deve avere il ruolo *KOReader Sync*. Komga non permette di
   modificare i ruoli del proprio utente: serve un altro admin.
3. **API key.** *My Account* → *API Keys* → genera una chiave per il Kobo (meglio una
   per dispositivo). Viene mostrata una volta sola.

Non attivare *Automatically convert to CBZ*: la cartella `Fumetti` è montata in sola
lettura (`:ro` in `docker-compose.yml`), e la conversione cambierebbe l'hash dei file,
scollegando i progressi dei volumi già scaricati.

---

## Kobo

### 1. Tailscale

- Plugin [koreader-tailscale](https://github.com/victoria-riley-barnett/koreader-tailscale)
  in `.adds/koreader/plugins/tailscale.koplugin`.
- Auth key creata nella Tailscale Admin Console: *Reusable*, non *Ephemeral*, senza
  tag, scadenza 90 giorni. Alla scadenza va generata una nuova chiave.
- KOReader → *Impostazioni* → *Rete* → *Proxy HTTP*: `http://127.0.0.1:1056`, attivo.
  Senza proxy si ottengono errori `host not known` e timeout.
- Dopo ogni riavvio del Kobo o di KOReader, Tailscale va **riconnesso a mano** dal menu
  *Tailscale VPN*.

### 2. Progress sync

Con un volume aperto: *Progress sync* → *Custom sync server*.

| Impostazione | Valore |
|---|---|
| Server | `http://<tailscale-hostname>:25601/koreader` |
| Accesso | pulsante **Accedi**, non *Registrati* |
| Username | la API key di Komga |
| Password | un valore qualsiasi (es. `x`): Komga la ignora |
| Metodo di corrispondenza | **Binario** |
| Sincronizzazione automatica | attiva |

Con la sincronizzazione automatica KOReader si collega quando apri e chiudi un volume.
Per non dover accendere il Wi-Fi a mano: *Rete* → *Azione quando il Wi-Fi è spento* →
*Accendi*.

### 3. Plugin Komga (browser e download)

Il plugin [koreader-komga](https://github.com/akamuraasai/koreader-komga) (citato nella
documentazione di Komga come *Komga Bulk Downloader*) mostra la libreria di Komga dentro
KOReader, con lo stato di lettura preso dal server, e scarica i volumi. Non ha un sync
suo: i progressi passano dal Progress sync del punto 2.

Installazione:

1. Scarica `komga.koplugin-vYYYY.MM.DD.zip` dalle
   [release](https://github.com/akamuraasai/koreader-komga/releases) ed estrai la
   cartella `komga.koplugin/` in `.adds/koreader/plugins/`.
2. Riavvia KOReader e riconnetti Tailscale.
3. Menu → *Komga* → *Settings* → *Server*:
   - **URL:** `http://<tailscale-hostname>:25601`. Il campo parte con `https://` già
     scritto: va corretto in `http://`, con la porta `25601` e niente dopo (il plugin
     aggiunge da solo i percorsi `/api/...`).
   - **API key:** la stessa del Progress sync va bene.
4. *Settings* → *Download folder* → `/mnt/onboard/Komga`. I volumi finiscono in
   `Komga/<Serie>/<NNNN>.cbz`.

Uso:

- Accanto ai volumi: **✔** letto, **…** in corso, **⤓** già sul Kobo. Lo stato viene
  da Komga, quindi vale anche per i volumi letti da Komikku o dal web (↻ *Refresh* per
  ricaricarlo).
- La home ha *Current Reading* e *Deck* per sapere cosa leggere dopo.
- Download in blocco: selezione multipla, *Select unread* o *Next N unread…*.
- Un download interrotto riparte da zero, e l'annullamento ferma il download solo alla
  fine del volume in corso: per i download lunghi tieni il Kobo in carica.
- Toccare un capitolo nel plugin lo **seleziona** per il download, non lo apre: i
  capitoli si aprono dal file browser di KOReader.
- Il segno ⤓ guarda solo il nome: compare se il file si trova esattamente dove il
  plugin l'avrebbe salvato, cioè `Komga/<titolo serie>/<NNNN>.cbz` con il template
  predefinito `{number}`. Il template deve contenere `{number}`, che è sempre a quattro
  cifre (`0012`), quindi nessun template produce nomi come `Capitolo 12.cbz`.

Il download passa da Tailscale in userspace sul processore del Kobo ed è lento. Per
molti volumi è più veloce scaricare la serie dal web di Komga, estrarre lo zip sul PC e
copiare i file via USB in `Komga/<Serie>/` (uscendo prima da KOReader, vedi
[Regole](#regole)). I file restano identici a quelli di Komga, quindi il sync funziona;
con nomi diversi da `NNNN.cbz` il plugin non mostra ⤓, ma lo stato ✔ / … sì.

### 4. Catalogo OPDS (non configurato)

Il catalogo OPDS di Komga non è configurato sul Kobo: il plugin lo sostituisce. Se
servisse di nuovo:

- URL: `https://<tailscale-hostname>:25600/opds/v1.2/catalog`, con email e password di
  Komga.
- Nel menu ☰ del catalogo togli *Usa nomi dei file dal server*: altrimenti i file
  prendono nomi codificati (`=_UTF-8_Q_...=`) e non si aprono.
- Lascia **spenta** la sincronizzazione del catalogo, o scaricherebbe tutta la libreria.
- Non usarlo insieme al plugin per gli stessi volumi: salverebbe copie con nomi diversi,
  che il plugin non riconosce come già scaricate.

### 5. Patch per *Apri file successivo* (temporanea)

KOReader fino alla 2026.07.x ha un difetto
([koreader#16117](https://github.com/koreader/koreader/issues/16117)): se a fine
capitolo accetti *Apri file successivo*, il nuovo capitolo può ricevere l'hash
dell'ultimo libro aperto dal file browser invece del proprio. KOReader salva quell'hash
nel sidecar del capitolo (`<capitolo>.sdr/metadata.cbz.lua`, campo
`partial_md5_checksum`) e lo riusa a ogni apertura: da lì in poi il Progress sync
scrive e legge la posizione di **un altro capitolo**. Senza la patch bisognerebbe
tornare ogni volta al file browser per aprire il capitolo seguente.

La correzione ([koreader#16120](https://github.com/koreader/koreader/pull/16120)) è
nel codice di KOReader dal 4 ottobre 2026, ma a dicembre 2026 non è ancora in una
versione stabile. Fino ad allora serve una *user patch* che fa la stessa cosa.

Installazione, con KOReader chiuso e il Kobo collegato al PC (vedi [Regole](#regole)):

1. Crea la cartella `.adds/koreader/patches/` se non c'è.
2. Crea dentro il file `2-fix-md5-next-file.lua` con questo contenuto:

   ```lua
   -- Backport di koreader/koreader#16120 (corregge #16117).
   -- "Apri file successivo" a fine documento poteva assegnare al nuovo libro
   -- il partial_md5_checksum del libro aperto prima dal file browser,
   -- rompendo Progress sync (Komga) e Statistiche.
   -- Da cancellare quando KOReader sara' aggiornato a una versione
   -- successiva al 2026-10-04 che contiene la correzione.
   local ReaderUI = require("apps/reader/readerui")
   local orig_init = ReaderUI.init
   ReaderUI.init = function(self, ...)
       local ret = orig_init(self, ...)
       -- showReader() aperto dal file browser salva questi valori sulla classe
       -- ReaderUI; init() azzera solo la copia dell'istanza. Li azzeriamo qui,
       -- cosi' il libro successivo ricalcola il proprio hash.
       ReaderUI.md5_checksum = nil
       ReaderUI.arc_settings_data = nil
       return ret
   end
   ```

3. Scollega il Kobo e apri KOReader: le patch si caricano all'avvio.

La patch non ripara i capitoli già colpiti, che tengono l'hash sbagliato nel sidecar.
Per ciascuno, con KOReader chiuso e il Kobo collegato al PC, cancella la cartella
`<capitolo>.sdr` accanto al file: perdi solo i dati locali di quel capitolo (posizione,
evidenziazioni) e alla prossima apertura KOReader ricalcola l'hash. Su Komga controlla
anche il capitolo che ha ricevuto i progressi per errore, e correggilo dal web.

> **Da rimuovere.** Quando aggiorni KOReader a una versione stabile uscita dopo il
> 4 ottobre 2026, controlla nelle note di rilascio che contenga #16120 e cancella
> `.adds/koreader/patches/2-fix-md5-next-file.lua`. Lasciata lì non fa danni, ma non
> serve più.

---

## Cosa si sincronizza

| Da | A | Cosa |
|---|---|---|
| Kobo | Komga | pagina esatta, alla chiusura del volume |
| Komga | Kobo | posizione, all'apertura di un volume già scaricato |
| Komikku | Komga | solo volume letto / non letto (tracker Komga) |
| Komga | plugin Komga | stato ✔ / … nella lista dei volumi |

Nel file browser di KOReader un volume letto altrove non risulta letto finché non lo
apri: per vedere lo stato usa il plugin Komga.

## Regole

- **I file non vanno modificati.** Il metodo *Binario* riconosce il volume dall'hash
  del contenuto: il file sul Kobo deve essere identico a quello in Komga. Scaricalo dal
  plugin, dall'OPDS o dal web di Komga e non convertirlo (niente KCC). Il nome invece
  non conta per il sync: rinominarlo toglie solo il segno ⤓ nel plugin.
- **Esci da KOReader prima di collegare il Kobo al PC.** Collegarlo con KOReader aperto
  l'ha fatto crashare (`ljsqlite3[cantopen] unable to open database file`) con lo
  schermo bloccato. Esci da KOReader, torna a Nickel, poi collega il cavo.
- **Un libro, un sistema.** I romanzi restano su BookFusion, i manga su Komga: nessun
  libro in entrambi, per non avere due sync che si contendono la posizione.

## Limiti noti

- **CBR:** il plugin salva tutti i file con estensione `.cbz`, anche quando il
  contenuto è un CBR. Da verificare che KOReader li apra; se no, la soluzione è
  convertire i CBR in CBZ alla fonte (disco esterno) e far rileggere la libreria a
  Komga, poi riscaricare quei volumi.
- **Niente streaming:** il plugin scarica soltanto. Lo streaming OPDS-PSE esiste, ma
  senza file scaricato il Progress sync non può riconoscere il volume.

---

## Troubleshooting

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| `host not known`, timeout | proxy spento o Tailscale scollegato | riattiva il proxy, riconnetti Tailscale dal menu |
| Plugin: `502` | URL in `https://` o sulla porta 25600 | URL `http://<tailscale-hostname>:25601`, niente percorso dopo |
| `502` anche con l'URL giusto | Tailscale sul Kobo scollegato | riconnetti; da PC verifica con `curl` che il server dia `401` |
| Il sync non trova il volume | file modificato, hash non calcolato, metodo non *Binario* | riscarica il file, lancia *Analyze* in Komga, controlla il metodo |
| Sync fallito da un giorno all'altro | regola `25601` sparita | sul server: `sudo tailscale serve status` |
| Un capitolo prende la posizione di un altro | hash sbagliato nel sidecar, difetto di *Apri file successivo* | installa la [patch](#5-patch-per-apri-file-successivo-temporanea), cancella il `.sdr` di quel capitolo |
| Progressi letti offline mai arrivati su Komga | KOReader li invia appena torna il Wi-Fi, quando Tailscale non è ancora connesso, e l'errore non si vede | con Tailscale connesso: *Progress sync* → *Trasferisci ora i progressi da questo dispositivo* |
| Crash e schermo bloccato collegando l'USB | KOReader era aperto | tieni premuto il tasto di accensione 15-20 secondi, riaccendi; la prossima volta esci prima da KOReader |
