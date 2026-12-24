# DudeWeb 2.39.8

Mappe di rete e monitoraggio ICMP dal container o da MikroTik, con scelta per ogni mappa. Supporta anche importazione di `dude.db` e sincronizzazione SFTP opzionale.

## Installazione su Proxmox VE

Esegui nella shell del nodo come root. Il comando verifica il file prima di eseguirlo.

```bash
f=$(mktemp) &&
curl -fsSL https://raw.githubusercontent.com/araschella82/dudeweb/c08d3f6fb0aa889029b17ec8b283dc05821b06e1/install-dudeweb-2.0.sh -o "$f" &&
echo "3929db64c3aaa2126bcde468c5d898aa14871adafa28b0ac8e1653024b8f0696  $f" | sha256sum -c - &&
bash "$f"
```

L’installatore crea un nuovo LXC Debian 12 o 13 amd64 non privilegiato con 2 vCPU, 2 GiB di RAM e 16 GiB di disco. Richiede Internet e uno storage per template e container. Scegli bridge e IPv4 e controlla il riepilogo prima di confermare con `SI`. Il database parte vuoto.

Al termine apri l’indirizzo HTTPS mostrato, verifica l’impronta del certificato autofirmato e recupera la password di `admin` con il comando indicato. Cambiala al primo accesso. Limita l’accesso alla rete di gestione o a una VPN.

## Navigazione della mappa (2.39.8)

I comandi di monitoraggio, il riepilogo e lo storico sono sotto la mappa. La rotellina del mouse sopra la mappa grafica esegue lo zoom sul punto indicato dal cursore. Tieni premuta la rotellina (tasto centrale) e muovi il mouse per spostare la mappa, anche partendo da un dispositivo. In modalità modifica i dispositivi restano fermi.

## Dashboard e ping della mappa (2.39.6)

Nelle impostazioni cliente, per ciascuna mappa apri **Dashboard e ping**. Puoi escludere gli eventi della mappa dalla dashboard conservando il monitoraggio. Per le mappe locali puoi impostare numero e intervallo dei ping. Le impostazioni individuali prevalgono su quelle della mappa, seguite dai valori generali. Le mappe remote e virtuali seguono il monitoraggio della sorgente. Il servizio ICMP riconosce le risposte di rete irraggiungibile e i timeout, mantenendo distinti gli errori di esecuzione. Il ping locale rispetta il numero di pacchetti configurato anche quando il dispositivo non risponde.

## Monitoraggio della mappa e IP duplicati (2.39.4)

Nelle mappe locali e remote usa **Disattiva monitoraggio di tutti** per sospendere tutti i dispositivi della mappa, anche durante successive sincronizzazioni e importazioni. **Attiva monitoraggio di tutti** riattiva gli IPv4 disponibili conservando, ove presenti, IP, sorgente e impostazioni individuali. Una mappa remota DudeWeb monitora i dispositivi previsti dalla sorgente. Le mappe virtuali seguono il monitoraggio delle mappe di origine. Le importazioni CSV saltano gli IP già presenti nella mappa o nel file, senza aggiornare i dati dei dispositivi esistenti.

## Importa CSV libero (2.39.3)

Nelle mappe locali e nella pagina di importazione puoi aprire **Importa CSV libero**, caricare un file CSV con intestazione facoltativa e scegliere il separatore (automatico, virgola, punto e virgola, tabulazione o barra verticale). Dopo l'anteprima associa nome e IPv4 o DNS; opzionalmente associa MAC, tipo dispositivo, tipo linea, operatore, comune, IP del nodo collegato e note. Puoi scegliere un tipo dispositivo predefinito e salvare le associazioni come modello riutilizzabile. I dispositivi già presenti conservano IP e classificazione. Le righe non valide bloccano l'importazione. L'importazione standard CSV di The Dude resta disponibile.

## Tipologia dispositivo (2.39.2)

Nel modulo **Aggiungi dispositivo** e nella scheda dispositivo puoi selezionare Router proprietà, Router noleggio, Switch, PC, Stampante, Access Point o CPE Micso. La scelta associa l’icona e viene mostrata nella vista grafica e tabellare. I dispositivi esistenti conservano la vista automatica fino alla classificazione. Le mappe virtuali riprendono il tipo della sorgente e le mappe remote DudeWeb possono riceverlo durante la sincronizzazione.

## Visualizzazione delle mappe (2.39.1)

Nelle **Impostazioni cliente → Mappe → Visualizzazione** scegli **Mappa grafica** oppure **Tabella dispositivi**. La scelta vale per tutti gli utenti della mappa locale, remota o virtuale. La tabella mostra indirizzo, DNS, tipo linea, operatore, paese e stato aggiornato automaticamente, con ricerca e filtro per stato. Dalla tabella puoi aprire la scheda dispositivo e, se possibile, modificare le posizioni nella vista grafica.

## Certificati Let's Encrypt (2.39.0)

Nel CT Proxmox, apri **Impostazioni → Impostazioni generali** e salva `baseUrl` con il nome DNS pubblico. In **Let's Encrypt** inserisci l'email, conferma le condizioni del servizio e premi **Richiedi e attiva Let’s Encrypt**. L'emissione avviene in background con Certbot e la challenge HTTP-01. Il certificato precedente e la chiave vengono salvati in `/var/lib/dudeweb-tls` prima dell'attivazione. Se il controllo HTTPS fallisce, viene ripristinata la coppia precedente.

Il server DNS deve puntare al CT o al suo NAT pubblico. La porta TCP 80 deve raggiungere il CT dalla rete Internet durante la verifica. Nginx sulla porta 80 serve soltanto `/.well-known/acme-challenge/` e restituisce 404 per le altre richieste. È necessario mantenere raggiungibile la porta per i rinnovi automatici; Let's Encrypt non pubblica una lista fissa di IP di verifica. [Documentazione HTTP-01](https://letsencrypt.org/docs/challenge-types/).

Il timer `dudeweb-acme.timer` controlla periodicamente il rinnovo e riutilizza la chiave Let’s Encrypt. In caso di errore consulta la pagina Impostazioni e `journalctl -u dudeweb-acme.service`. Se rigeneri il certificato autofirmato, il rinnovo automatico Let's Encrypt viene disattivato. Gli script RouterOS usano la CA pubblica senza importare il certificato terminale. Le sonde con un certificato fissato vanno riconfigurate per utilizzare la CA pubblica e scaricate nuovamente. Per una mappa remota già collegata, apri **Collegamento remoto → Aggiorna verifica TLS**, svuota l'impronta e salva dopo l'attivazione del certificato pubblico valido.

## Mappe locali e remote (2.38.0)

In **Impostazioni cliente → Aggiungi mappa** scegli **Locale**, **Remota** o **Virtuale**.

- **Locale:** crea la mappa manualmente oppure importa `dude.db`, un CSV UTF-8 di The Dude (`Flag, Name, Addresses, MAC, Type, Maps, Services Down, Notes`) o `.dwmap`. Seleziona DudeWeb, una RouterBOARD o una sonda come sorgente di monitoraggio. Per modificare la sorgente predefinita apri **Monitoraggio locale** nelle impostazioni della mappa.
- **Remota · Dude Server:** collega il CHR/RouterBOARD via SFTP, seleziona le mappe da sincronizzare e configura le notifiche live. I ping seguono gli stati del Dude Server. Per passare al monitoraggio indipendente premi **Trasforma in mappa locale**, scegli la sorgente e conferma. La conversione acquisisce una copia coerente aggiornata del database e scollega solo la mappa selezionata dopo l'importazione riuscita. Se la lettura fallisce il collegamento resta attivo. Controlla l'esito nella pagina Dude Server.
- **Remota · altro DudeWeb:** aggiorna entrambe le installazioni alla 2.38.0. Sul DudeWeb sorgente apri **Condividi con DudeWeb** accanto alla mappa e genera un token di lettura. Sul destinatario scegli **Remota → Altro DudeWeb** e inserisci URL HTTPS e token. Con certificato autofirmato usa l'impronta della chiave TLS mostrata dal sorgente, verificata tramite un canale indipendente. La mappa e gli stati vengono riletti periodicamente (circa 15–20 secondi se il server è raggiungibile). Il destinatario non esegue ping duplicati. I dati diventano scaduti dopo due minuti senza aggiornamenti. Revoca il token sul sorgente per interrompere la condivisione.
- **Virtuale:** riunisce dispositivi di altre mappe mantenendo il monitoraggio originale.

## Primo utilizzo

Crea un cliente e una mappa. Seleziona gli IP autorizzati in **Monitoraggio ICMP**. Per la modalità MikroTik scarica lo script della singola mappa e configura il token e un certificato HTTPS riconosciuto dal router.

I controlli sul pacchetto non sostituiscono il collaudo sul nodo Proxmox e sulla propria versione di RouterOS.

## Ripristino del ping

Se una precedente installazione si è interrotta al test ICMP, usa il comando sopra sostituendo l’ultima riga con `bash "$f" --repair 124` e indicando il tuo ID al posto di 124. Il CT deve essere acceso. La procedura verifica ping e login, attiva il timer e abilita l’avvio del CT con il nodo. Se necessario, limita CAP_NET_RAW al servizio dedicato.

## Aggiornamento del container

Per un CT DudeWeb 2.0 già installato e acceso, sostituisci l’ultima riga del comando di installazione con `bash "$f" --update 124` specificando il tuo ID. Il comando salva database, applicazione e configurazione Nginx in `/root` nel CT. Ricarica la pagina e apri **Elimina mappa** sotto il titolo. La conferma definitiva rimuove anche i campioni e il token della mappa. Disattiva lo scheduler associato sul MikroTik.

## Editor delle mappe manuali

Trascina un dispositivo oppure usa i tasti freccia dopo averlo selezionato. Premi **Salva posizioni** prima di aggiungere altri dispositivi. Usa **Aggiungi dispositivo** per un singolo IP o **Importa qui da CSV o dude.db** per aggiungere alla mappa aperta. CSV UTF-8 con intestazione `nome;ip;collegato` e terza colonna facoltativa. Per The Dude scegli le mappe di origine. Si importa il primo IPv4 valido per dispositivo, mantenendo la disposizione relativa e i collegamenti interni riconosciuti. Lo storico non viene copiato. Gli IP duplicati vengono ignorati. Limite di 1.000 dispositivi per mappa manuale.

## Funzioni ripristinate nella 2.1

Il nome del file di installazione rimane invariato. La pagina Clienti mostra gli apparati offline e la durata. Gestione account permette di creare utenti in lettura per cliente. Seleziona un dispositivo e premi Apri scheda per storico, Management e WinBox integrato (modulo opzionale nel CT). Nella pagina Monitoraggio ICMP delle mappe MikroTik trovi notifiche The Dude e token globale. Il ping globale esclude le mappe locali, quelle con token dedicato e quelle in modalità eventi. Per importare lo stato iniziale seleziona mappe MikroTik con servizio Ping. Quando attivi gli eventi, i ping della mappa vengono sospesi.

## Dashboard 2.2

Gli amministratori aprono **+ Nuovo cliente** dal menu della dashboard. Il riepilogo offline raggruppa le interruzioni su tutte le mappe autorizzate. **Ignora avviso** nasconde la singola interruzione per il proprio account. Per rivederla apri **Avvisi ignorati** e scegli **Ripristina**. Una nuova interruzione dopo il ripristino viene segnalata nuovamente. Il monitoraggio continua.

## Navigazione 2.3

Clicca sul nome del cliente per aprire la prima mappa in ordine alfabetico. Clicca sul nome o sull’IP di un dispositivo offline per aprire la sua mappa con lo zoom centrato sul dispositivo. **Adatta** ripristina la vista completa.

## Impostazioni cliente 2.4

Gli amministratori possono aprire **Impostazioni** dalla scheda cliente o dal titolo della mappa. Qui si creano e importano mappe e si conferma la rimozione della singola mappa. **Gestione cliente** contiene la conferma separata per rimuovere l’intero cliente. L’aggiunta di dispositivi resta sulla mappa manuale.

## Più RouterBOARD per i ping (2.5)

In Impostazioni → RouterBOARD e CHR aggiungi ogni router, copia il token mostrato una sola volta e scarica il relativo script. Importa il file su RouterOS. Il timer è già attivo. Assegna ogni mappa MikroTik a un solo router. Ogni router può gestire più mappe. Le assegnazioni sospendono i token precedenti per i ping della mappa finché non scegli Token originale. La revoca non trasferisce i ping ad altri router. Eventi e sincronizzazione SFTP restano separati.

## Impostazioni (2.6)

Gli amministratori possono modificare titolo, intervallo di aggiornamento e fuso orario della dashboard per tutti. Le preferenze si applicano ricaricando la pagina. Il menu include la gestione di account, router e mappe per cliente.

## Mappe manuali (2.7)

Nel cliente apri Impostazioni → Mappe e scegli Modifica dispositivi e collegamenti accanto alla mappa manuale. Dopo il salvataggio si riapre la mappa.

## Dashboard (2.7.2)

Il riepilogo e le schede cliente mostrano gli avvisi attivi in rosso e quelli ignorati in arancione. Il totale include entrambi i gruppi.

## Indirizzo HTTPS (2.8)

In Impostazioni → Impostazioni generali salva l’indirizzo HTTPS raggiungibile dai router, con eventuale porta e sottocartella. DudeWeb precompila baseUrl nei nuovi script RouterOS e usa lo stesso indirizzo negli esempi degli eventi. Dalla versione 2.9 il download richiede baseUrl. Aggiorna a mano gli script già installati.

## Script pronti per RouterOS (2.9)

Salva baseUrl e scarica il file .rsc come amministratore. Il file contiene il token in chiaro e attiva il timer ogni 30 secondi. Proteggi il file e cancellalo dopo l’importazione. RouterOS deve riconoscere il certificato HTTPS. Per un token precedente inserisci il valore esistente al download oppure rigeneralo invalidando il precedente. I nuovi token sono cifrati con una chiave derivata dal segreto di dw-config.php. Proteggi anche i backup. Se lo script è già installato aggiorna il contenuto in System → Scripts e verifica il timer.

## Certificato HTTPS locale (2.9.1)

Se il certificato autofirmato in /etc/ssl/certs/dudeweb.crt è valido per baseUrl, il download propone di includere la parte pubblica nello script. Verifica l’impronta SHA-256 prima di importare. Lo script richiede RouterOS con supporto per trust-store=fetch e file add. Se usi un proxy che presenta un altro certificato, deseleziona la casella e verifica la catena del proxy. Il file è destinato alla prima installazione.

## Ping per dispositivo (2.10)

Nella scheda dispositivo scegli l’IPv4 e la sorgente in Ping tramite. Salva per usare il container locale, una RouterBOARD registrata con token attivo o la configurazione predefinita della mappa. Le mappe in modalità eventi sospendono i ping. In Monitoraggio ICMP puoi controllare le assegnazioni. Disattivando il monitoraggio di un dispositivo si rimuove anche la sua scelta personalizzata.

## Monitoraggio RouterBOARD (2.11)

La dashboard amministrativa e Impostazioni → RouterBOARD e CHR mostrano stato, ultimo contatto e dispositivi assegnati ai ping. Dopo 90 secondi senza contatti il router risulta in ritardo, dopo 180 disconnesso. Per ricevere versione RouterOS, CPU, RAM e uptime dai router già registrati scegli Scarica aggiornamento .rsc per ciascuno e importa il file sul router corrispondente. Sostituisce il codice di DWRouter con il relativo ID, incluse eventuali personalizzazioni, e conserva il timer. Rimuovi il file contenente il token dopo l’importazione. Gli script precedenti continuano a gestire i ping. In Gestione account le caselle sono allineate ai nomi dei clienti.

## Dispositivi per router e ping configurabili (2.12 e 2.13)

Nella dashboard amministrativa seleziona il nome o il conteggio della RouterBOARD per vedere tutti i dispositivi assegnati con stato, cliente, mappa e ultimo test. Seleziona un dispositivo per centrarlo sulla mappa.

In Impostazioni → Monitoraggio ICMP imposta da 1 a 10 ping per test e da 30 a 3600 secondi di attesa minima dalla fine del test precedente. I valori iniziali sono 3 e 60. Il timer RouterOS da 30 secondi e il carico possono allungare i tempi. Gli script precedenti usano sempre 3 ping. Dopo aver aggiornato il server importa una volta il file di aggiornamento .rsc per ciascuno script installato. Il file sostituisce le personalizzazioni del codice e mantiene il timer.

## Ping personalizzati e certificato locale (2.14)

Nella scheda dispositivo lascia vuoto il numero di ping o l’intervallo per ereditare il corrispondente valore generale. Usa valori generali ripristina entrambi i campi. Conferma con Salva ping. Gli script 2.13 sono compatibili. Il server raggruppa i test con lo stesso numero di ping, quindi il tempo di attesa effettivo può aumentare.

Se il certificato pubblico locale è esportabile ma presenta avvisi, controlla l’impronta e seleziona Includi comunque il certificato locale per Fetch solo se lo riconosci. La verifica HTTPS resta attiva. Includere il certificato non ne corregge la scadenza o i nomi.

## Certificato HTTPS locale (2.15)

Salva baseUrl in Impostazioni generali. In Certificato HTTPS locale verifica il nome DNS o IP, apri Rigenera certificato HTTPS e conferma. Il servizio locale dudeweb-tls.socket genera una nuova chiave e un certificato autofirmato di 365 giorni valido solo per quel nome o IP. Conserva la coppia precedente in /var/lib/dudeweb-tls, ricarica Nginx e controlla la connessione locale e l’impronta, con tentativo di ripristino in caso di errore. Verifica la nuova impronta e aggiorna browser e RouterBOARD che si fidavano del vecchio certificato. Il certificato del proxy esterno resta invariato.

## Verifica HTTPS degli script RouterOS (2.16)

In Impostazioni generali seleziona la modalità HTTPS e salva. La verifica è attiva per impostazione predefinita. Senza verifica, i file .rsc di monitoraggio omettono il certificato e usano check-certificate=no per entrambe le richieste. Un intermediario potrebbe intercettare il token e alterare le risposte. Per i router già configurati scarica e importa il file di aggiornamento .rsc. Il certificato del server e i comandi degli eventi The Dude restano invariati.

## Collega Dude Server (2.17)

Apri le impostazioni del cliente e scegli Collega Dude Server. Un amministratore può associare un server per cliente. Il container deve raggiungere il server SSH e avere almeno 2 GiB liberi. Se un timer configurato da terminale gestisce lo stesso cliente, disattivalo prima del passaggio.

1. Scarica dudeweb.pub e caricalo nei Files di RouterOS. Associa la chiave a un account SFTP dedicato con accesso in lettura al database e al WAL. Per un utente già esistente chiamato dudeweb usa `/user ssh-keys import public-key-file=dudeweb.pub user=dudeweb`. [Documentazione MikroTik](https://help.mikrotik.com/docs/spaces/ROS/pages/132350014/SSH)
2. Inserisci IPv4, porta SSH, utente, percorso assoluto di dude.db e impronta SHA256 della chiave host SSH verificata tramite un canale indipendente.
3. Leggi l’anteprima e seleziona le mappe. Conferma le eventuali sostituzioni. Scegli aggiornamento manuale o automatico da 5 minuti a 24 ore.
4. La lettura trasferisce due volte dude.db e dude.db-wal in una cartella temporanea, con controlli SQLite. Le copie incoerenti vengono scartate. Il trasferimento a caldo non garantisce una copia atomica. L’anteprima elaborata rimane disponibile per 30 minuti. Le sincronizzazioni aggiornano la topologia, conservando i ping compatibili. Scollegare il server mantiene le mappe.

## Configurazione SFTP RouterOS (2.18)

Apri Impostazioni cliente → Collega Dude Server, inserisci l’IPv4 del CHR e premi Rileva impronta SSH. Confronta il valore con host-key-fingerprint in /ip ssh print sul router. Verifica l’IPv4 sorgente di DudeWeb visto dal CHR e scarica il file .rsc. Il file richiede il supporto RouterOS per host-key-fingerprint e creazione file. Verifica l’impronta, crea un nuovo utente con permessi ssh,read limitato all’indirizzo indicato e importa la chiave pubblica. Il permesso read permette anche di leggere la configurazione. Il file contiene una password casuale, quindi cancellalo dopo l’importazione. Non sostituisce utenti esistenti. Dopo aver verificato il messaggio di conferma, seleziona Leggi dude.db e mostra anteprima. [Manuale SSH di MikroTik](https://manual.mikrotik.com/docs/management-tools/ssh/)

## Rete del container (2.19)

L’installazione attiva sul nodo Proxmox il timer dudeweb-net@ID.timer con un servizio locale eseguito come root per quel CT. Non apre porte. Ogni 15 secondi il servizio legge la richiesta del container, valida i dati e può modificare IPv4 di net0 (eth0), gateway e DNS con pct set e riavviare il CT. Stato e configurazione precedente durante la prova sono in /var/lib/dudeweb-pve/ID.json. Il servizio è legato al MAC e va reinstallato sul nuovo nodo dopo una migrazione. Disabilitare il timer con systemctl disable --now dudeweb-net@ID.timer solo dopo la conclusione di eventuali prove.

Apri Impostazioni → Rete del container. Prima di applicare verifica IP libero, sottorete, bridge e VLAN e tieni aperta la console Proxmox. Dopo il riavvio accedi dal nuovo indirizzo e conferma entro 5 minuti. Se manca la conferma il nodo tenta il ripristino, salvo interventi esterni. DHCP può assegnare un IP diverso. Per leggere l’IP usa `pct exec ID -- ip -4 addr show dev eth0`. Aggiorna baseUrl, certificato, script e autorizzazioni SFTP se necessario. Il solo aggiornamento di DudeWeb non cambia la rete.

## Avvio di PHP-FPM (2.19.1)

Prima installazione e aggiornamento individuano la versione PHP-FPM configurata nel sito Nginx di DudeWeb. Un override systemd ricrea /run/php prima di ogni avvio di PHP-FPM. Lo script riconosce la stessa direttiva se inserita manualmente. Verifica le configurazioni, riavvia PHP-FPM e Nginx e controlla il socket e il modulo di login con risposta HTTP 200. Se i controlli falliscono mostra i log dei servizi. Un errore di configurazione diverso dalla directory mancante richiede una diagnosi separata.

## MariaDB in 2.19.2
Installazione e aggiornamento configurano systemd per ricreare `/run/mysqld` a ogni avvio di MariaDB. Lo script avvia il servizio se fermo e verifica la connessione SQL prima del backup di aggiornamento.

## SFTP in 2.19.3
Il generatore accetta impronte SSH SHA256 con o senza il carattere `=` finale di RouterOS. Dopo l’aggiornamento scarica nuovamente il file `.rsc` da Collega Dude Server.

## Stati Dude Server via SFTP in 2.20.0

Nelle impostazioni cliente apri **Collega Dude Server**. Seleziona la frequenza e premi **Attiva Dude Server su tutte le mappe collegate** per avviare subito una lettura. Per una sola mappa usa **Monitoraggio → Usa Dude Server via SFTP** e configura la frequenza nella pagina del server. Per tornare ai ping usa **Ripristina ping della mappa**. Le mappe esistenti conservano la modalità precedente fino alla selezione.

DudeWeb legge il servizio Ping M2 e verifica le interruzioni aperte in dude.db a ogni sincronizzazione. I dispositivi IPv4 senza uno stato Ping univoco e coerente rimangono senza dati. La modalità sospende sia i ping locali sia quelli delegati da DudeWeb alle RouterBOARD, incluse le eccezioni per dispositivo. Altre mappe con gli stessi IP possono continuare a monitorarli. Lo scollegamento lascia sospesi i ping. Gli stati scadono dopo due intervalli più cinque minuti, con un minimo di quindici minuti anche in modalità manuale. La freschezza indica l'ultima lettura del database. Ogni sincronizzazione trasferisce due volte database e WAL, quindi valuta il traffico prima di scegliere la frequenza.

## Contatti in dashboard · 2.20.1
La dashboard amministrativa mostra il contatto di ogni RouterBOARD e l’ultima lettura SFTP riuscita di ogni Dude Server, incluse le anteprime. Seleziona un router per vedere i dispositivi o un server per gestire la sincronizzazione.

## Stati in tempo reale · 2.21.0

Attiva Dude Server sulle mappe collegate e configura baseUrl HTTPS. In Collega Dude Server genera i comandi e conserva il token privato. Verifica TEST OK dal CHR. Nel client The Dude crea la notifica Execute on server con il secondo comando e attivala per i passaggi a up e down dei servizi Ping. Dopo il primo evento verificato scegli Ogni giorno e salva la frequenza SFTP. Il comando usa la preferenza di verifica TLS generale.

La mappa aperta interroga DudeWeb ogni 3 secondi, la dashboard con mappe Dude Server ogni 5 secondi al massimo come intervallo configurato. La rilevazione dipende dai tempi di The Dude. Lo stesso IPv4 principale può comparire su più mappe dello stesso cliente per lo stesso ID dispositivo. Gli IP ambigui vengono rifiutati. Un evento perso può lasciare uno stato errato fino alla prossima sincronizzazione. La revoca elimina gli stati live e ripristina la lettura SFTP.

## Notifica globale · 2.21.1

Da Collega Dude Server scarica il file .rsc per il CHR. Contiene il token privato, il test HTTPS e, se valido e richiesto, il certificato locale da importare per fetch. Elimina il file dal CHR dopo la prova. Per un server dedicato al cliente, crea una sola notifica Execute on server con il comando globale mostrato nella pagina e riportato come commento nel file. Selezionala nelle impostazioni globali Settings → Polling → Use Notifications mantenendo le notifiche esistenti. Questa attivazione avviene nel client The Dude. Controlla eventuali eccezioni locali e il nome della sonda Ping.

## Commenti sugli avvisi ignorati · 2.21.2
Premi Ignora avviso per aggiungere un commento facoltativo di massimo 500 caratteri. Fino alla versione 2.21.2 il commento era personale. Puoi modificarlo in Avvisi ignorati. Ripristina rimuove il commento insieme alla preferenza.

## Avvisi condivisi ed esclusioni · 2.22.0

Gli avvisi ignorati e i commenti, inclusi quelli precedenti, diventano visibili a tutti gli utenti autorizzati per il cliente. La data e l’ora sono disponibili per le nuove azioni. Per quelle precedenti viene usato il nome attuale dell’account se disponibile. Ogni autore può modificare il proprio commento. L’autore o l’amministratore può ripristinare l’avviso per tutti. Quando coesistono più commenti storici sullo stesso avviso il ripristino è riservato all’amministratore.

Nella scheda dispositivo l’amministratore può selezionare **Escludi dagli avvisi della dashboard** e salvare la preferenza. L’esclusione interessa quel dispositivo sulla mappa scelta e resta attiva fino alla disattivazione. Monitoraggio e storico proseguono.

## Browser remoto · 2.23.0

Dopo l’installazione o l’aggiornamento esegui sul nodo Proxmox `bash install-dudeweb-2.0.sh --browser 124` usando lo stesso file verificato e il tuo ID container. Il modulo aggiunge Chromium Debian, Node.js, Playwright Core e un servizio locale su socket Unix. Richiede accesso ai repository Debian e a registry.npmjs.org. Il controllo esegue Chromium con sandbox e prova il socket. Se il CT blocca i namespace utente la prova può fallire. Consulta `journalctl -u dudeweb-browser-check -u dudeweb-browser` nel CT.

Come amministratore, apri la scheda dispositivo, seleziona IPv4, protocollo e porta, poi Browser remoto. Il CT deve avere una rotta diretta. Usa HTTPS con verifica del certificato. Ogni sessione avvia un profilo temporaneo, massimo due sessioni simultanee, chiusura dopo cinque minuti di inattività o un’ora totale. I filtri del browser limitano le richieste alla destinazione selezionata. Mantieni i controlli di rete del CT e usa solo apparati fidati. Pagine con risorse esterne, finestre secondarie, autenticazione HTTP nativa e trasferimenti file possono richiedere Management esterno.

## WebFig · 2.24.0

L’amministratore può configurare WebFig nella scheda dispositivo. Scegli HTTPS, IPv4 e porta del servizio www-ssl. Salva utente e password nella sezione WebFig, poi premi Apri WebFig. Il browser remoto tenta un solo accesso sul modulo RouterOS riconosciuto. In HTTPS richiede un certificato valido per l’IPv4 e riconosciuto dal browser del container. Non usa eccezioni TLS. Pagine personalizzate o accessi con ulteriori verifiche possono richiedere l’accesso manuale.

I dati sono cifrati con una chiave derivata dal segreto di configurazione e vincolata al cliente, alla mappa, al dispositivo, all’indirizzo e alla porta. Proteggi anche i backup e il file di configurazione. Il pulsante Elimina accesso cancella le credenziali salvate, senza revocare sessioni già aperte.

## WebFig HTTP · 2.24.1
Seleziona HTTP e la porta del servizio www nella scheda dispositivo. Salva separatamente le credenziali HTTP. Apri WebFig mostra IP e porta e chiede conferma a ogni apertura. Il collegamento HTTP tra il container e il dispositivo non è cifrato. Preferisci HTTPS. La selezione HTTP non riutilizza le credenziali salvate per HTTPS.

## Scheda Management · 2.25.0
Apri la scheda dispositivo e seleziona Management come amministratore. Oltre a WebFig, browser remoto e WinBox, puoi aggiungere, modificare o eliminare collegamenti a uno degli IPv4 del dispositivo. Per HTTP e HTTPS indica anche un eventuale percorso come `/status`. Dalla versione 2.25.1 ogni collegamento web offre Browser integrato tramite il container e Browser PC in una nuova scheda. Entrambi usano la porta e il percorso salvati. Il login WebFig automatico rimane nel browser integrato. SSH e SFTP richiedono un programma associato. Desktop remoto scarica un file `.rdp` senza password. Non inserire segreti nei percorsi.

In Management, Salva rimane accanto ai campi. I quattro pulsanti di apertura sono sotto, su due righe negli schermi piccoli.

## Linee e guasti di zona · 2.30.0

Nella scheda Monitoraggio del dispositivo scegli tipo linea, operatore e paese (comune o località). Usa **Aggiungi alla lista** per inserire un valore personalizzato e **Salva linea** per renderlo disponibile. Per località omonime indica anche la provincia. I dati sono legati agli identificativi di cliente, mappa, nodo e dispositivo.

In **Guasti di zona** compaiono automaticamente almeno due dispositivi offline visibili con stesso comune e tipo di linea. Contano anche gli avvisi ignorati, esclusi i dispositivi nascosti dalla dashboard. Il gruppo scompare sotto soglia. I casi precedenti restano nel database.

In **Impostazioni → Email e SMTP** configura un server autenticato con TLS o STARTTLS, mittente e destinatario. Con **Apri segnalazione** ogni utente può verificare e confermare la mail relativa a un proprio avviso. Il server ricontrolla l’interruzione prima dell’invio.

**Impostazioni → Log connessioni** mostra agli amministratori accessi riusciti e uscite esplicite da questa versione, con IP osservato dal server.

**Mappe virtuali** · In Cliente → Impostazioni → Crea mappa puoi creare una mappa virtuale o assegnare una vista precedente. Compare tra le mappe del cliente, con posizioni indipendenti e monitoraggio originale. Tutti gli utenti autorizzati sul cliente della mappa vedono i dispositivi selezionati. Senza accesso al cliente di origine la scheda mostra solo nome, IP e stato nella mappa virtuale. La dashboard presenta ogni avviso una sola volta, con collegamenti alle mappe virtuali accessibili. Ogni cliente mostra i contatori dei dispositivi delle proprie mappe, comprese quelle virtuali. Gli utenti delle mappe virtuali possono ignorare gli avvisi, gestire i propri commenti e aprire segnalazioni SMTP con conferma. Stato ignorato e commenti sono condivisi con gli utenti delle mappe originali.

## WinBox integrato

Dopo l’aggiornamento alla 2.29.0 esegui `bash "$f" --winbox 124` sul nodo con lo stesso script verificato, sostituendo 124 con il tuo CT. Il modulo scarica [WinBox Linux 4.5](https://mikrotik.com/download/winbox), verifica SHA-256 e prova l’avvio in isolamento. Richiede amd64 e namespace utente e rete disponibili per bubblewrap. Se il test fallisce, controlla il messaggio prima di usare WinBox.

Come amministratore apri **Dispositivo → Management → WinBox integrato**. Il CT deve raggiungere l’IPv4 selezionato e la porta configurata (predefinita 8291). Verifica la destinazione nell’intestazione. Dentro WinBox usa sempre `127.0.0.1:8291` in Connect To. Apri **Management → Credenziali WinBox**, inserisci utente e password e premi **Salva accesso WinBox**. Lo stesso menu permette sostituzione ed eliminazione. Le credenziali sono cifrate per dispositivo, indirizzo IPv4 e porta WinBox. WebFig resta indipendente e le sue credenziali non vengono copiate. Alla prima apertura dopo l’aggiornamento occorre salvare i dati WinBox. Se il metodo di accessibilità fallisce, DudeWeb cerca il modulo WinBox 4.5 sul display privato e controlla con testo fittizio che il campo mascheri i caratteri. Lo stato in alto indica se il comando di accesso è stato inviato. Il test locale prova il modulo con credenziali fittizie senza contattare il router. Se il modulo non viene riconosciuto o manca la configurazione, accedi manualmente. Usa DudeWeb su HTTPS fidato. La sessione usa un profilo temporaneo e il display privato. È ammessa una sola sessione alla volta per CT, per un massimo di un’ora e cinque minuti di inattività. Premi Chiudi al termine.

## Importazione da DudeWeb Map Extractor per Windows

In Impostazioni cliente → Importa da The Dude, seleziona un file .dwmap (DWMAP1) e l’origine del monitoraggio. Si crea una mappa separata con nodi IPv4, ritagli delle icone e collegamenti. Vista originale apre l’intera immagine statica, disponibile agli utenti del cliente. Rimuovi i dati riservati prima della cattura e verifica le proposte OCR e i collegamenti prima di attivare il monitoraggio. Il file non trasferisce servizi o storico.


## Sonda DudeWeb

Da Impostazioni generali → RouterBOARD, CHR e sonde DudeWeb crea una sonda con un nome, URL HTTPS pubblico, modalità di verifica TLS e reti CIDR autorizzate. Scarica lo script personalizzato Linux (Debian, Ubuntu o Raspberry Pi OS) o Windows, eseguilo con privilegi amministrativi e assegna i dispositivi alla sonda come sorgente del ping. Il token è riservato. La sonda apre una connessione WebSocket su HTTPS verso l’URL della sonda, verifica il certificato mediante CA e nome host oppure mediante l’impronta SHA-256 del certificato DudeWeb e si riconnette automaticamente. Usa la scheda Management per HTTP/HTTPS, WinBox, SSH e RDP integrati. I client grafici integrati richiedono i moduli browser e WinBox sul container. La revoca del token interrompe la connessione entro 20 secondi circa.


### Disinstallazione e RouterOS

I collegamenti Disinstalla Linux e Disinstalla Windows scaricano script che fermano il servizio o il task di avvio e rimuovono i file della sonda. Il token si revoca separatamente da DudeWeb. Per una RouterBOARD o CHR con RouterOS 7, pacchetto Container attivato e architettura ARMv7, ARM64 o x86 compatibile, usa Installa su RouterBOARD / CHR nella scheda della sonda. Indica il bridge LAN, un IPv4 libero, il gateway, il disco esterno e la sintassi Container della versione installata. Il file `.rsc` usa Alpine e le reti autorizzate nel token della sonda. Importalo sul router dopo aver attivato Container con conferma fisica. Il primo avvio richiede accesso a Docker Hub e ai repository Alpine. Il monitoraggio RouterOS nativo continua a supportare i router senza Container; per il management via tunnel HTTPS su quei modelli serve una sonda esterna.


La dashboard permette di cercare un dispositivo per nome, indirizzo IP, cliente o mappa. I risultati mostrano i collegamenti autorizzati e aprono la topologia centrata sul dispositivo scelto.


## Avvisi Telegram

In Impostazioni → Avvisi Telegram salva il token ricevuto da BotFather, avvia una chat con il bot o aggiungilo a un gruppo e rileva il Chat ID. Configura la destinazione di ciascuna mappa e invia una prova. Le notifiche automatiche includono offline, ripristino e guasti di zona per paese e tipo di linea. La coda conserva gli avvisi dopo un riavvio e usa un solo avviso per dispositivo e chat, comprese le mappe virtuali. Gli avvisi individuali ignorati o esclusi non producono nuove notifiche. Le zone considerano i dispositivi offline non esclusi. I dati scaduti non generano ripristini. In caso di timeout di rete durante un invio la ripetizione può occasionalmente consegnare un messaggio già accettato da Telegram.

## Consultazione interattiva Telegram (2.35.0)

In Avvisi Telegram assegna il Chat ID e abilita Menu consultazione offline. In Telegram invia `/menu` oppure `/start` al bot. Seleziona cliente e mappa tramite i pulsanti, poi scorri gli offline oppure aggiorna i risultati. Il menu funziona anche con le notifiche automatiche disattivate. Ogni chat consulta esclusivamente le mappe assegnate e abilitate, anche virtuali. Le destinazioni esistenti hanno la consultazione attiva e possono disattivarla per singola mappa.

## Avvisi Telegram (2.35.1)

Al ripristino il bot elimina gli avvisi individuali precedenti del medesimo dispositivo nella stessa chat e conserva il nuovo messaggio di ripristino, se abilitato. Telegram consente la cancellazione entro 48 ore. Gli avvisi precedenti alla versione 2.35.1 non hanno un identificativo registrato. I messaggi automatici e i risultati del menu non includono URL di DudeWeb.

## Import CSV e scheda dispositivo (2.36.0)

Importa i CSV UTF-8 esportati da The Dude con intestazione `Flag,Name,Addresses,MAC,Type,Maps,Services Down,Notes`. Puoi creare una nuova mappa da Impostazioni cliente → Importa da The Dude oppure aggiungere dispositivi alla mappa manuale aperta. Il primo IPv4 valido identifica il dispositivo. Gli IP duplicati vengono deduplicati e i metadati mancanti integrati. I MAC abbreviati dal produttore sono mantenuti come esportati. Gli amministratori possono modificare il MAC sulla scheda dispositivo. Il ping di prova permette di scegliere IPv4, numero di ping e sorgente locale o RouterBOARD registrata. Il test è indipendente dallo storico e la RouterBOARD lo riceve tramite il protocollo di polling già installato.

## Destinatario segnalazioni per mappa (2.36.0)

In Impostazioni cliente → Mappe → Segnalazioni salva il destinatario predefinito della mappa. Se il campo è vuoto viene utilizzato il destinatario generale di Email e SMTP. Apri segnalazione dalla dashboard, scegli l’indirizzo dal menu e conferma l’invio.

## Più destinatari di segnalazioni per mappa (2.36.1)

In Impostazioni cliente → Mappe → Segnalazioni aggiungi più indirizzi e seleziona il predefinito. Il destinatario precedente è conservato. Quando apri una segnalazione, il menu mostra gli indirizzi salvati nelle mappe autorizzate del dispositivo e il destinatario generale SMTP. Il predefinito della mappa è selezionato automaticamente. Se viene rimosso, si torna al destinatario generale.

## Cambio IP automatico Dude Server e colori delle linee (2.36.2)

Con una notifica Ping da un IP nuovo o condiviso, DudeWeb programma una lettura SFTP degli indirizzi e degli stati, associandoli ai dispositivi tramite il loro identificativo in The Dude. Il controllo IP e stati è indipendente dalla sincronizzazione della topologia, con intervallo predefinito di 15 minuti e impostazioni 5, 15, 30, 60 minuti oppure solo in risposta a un evento. Gli eventi già associabili continuano a essere elaborati immediatamente. Quando si rileva un IP cambiato, le mappe aggiornano le etichette al successivo controllo live. Le notifiche installate sul CHR continuano a funzionare con lo stesso formato.

La versione 2.36.2 introduce la classificazione dei collegamenti per tipo linea. Dalla 2.37.0 la colorazione è applicata alle icone dei dispositivi.

## Dispositivi DNS e aggiornamenti dalle impostazioni (2.37.0)

Nel modulo Aggiungi dispositivo indica il nome, il DNS o IPv4, il tipo linea, operatore e paese. Il DNS ha la precedenza e DudeWeb risolve l’IPv4 dal container. Il controllo DNS viene ripetuto automaticamente e aggiorna gli indirizzi e i riferimenti della mappa. In caso di errore DNS il monitoraggio automatico attende un indirizzo valido. Le icone dei dispositivi disponibili sono azzurre per FTTH, verde scuro per FWA, gialle per FTTC e verdi per le altre tipologie. Gli stati offline, parziale e senza dati conservano i colori rosso, arancione e grigio.

Dopo un primo aggiornamento su Proxmox alla 2.37.0, apri Impostazioni DudeWeb → Aggiornamento DudeWeb. Verifica gli aggiornamenti, poi conferma la versione disponibile. Il servizio sul nodo verifica il pacchetto pubblicato e usa la stessa procedura con backup del comando `--update`. Durante l’installazione la pagina può risultare temporaneamente irraggiungibile. Il registro del nodo è `/var/lib/dudeweb-pve/update-<CT>.log`.
