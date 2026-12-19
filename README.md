# DudeWeb 2.0

Mappe di rete e monitoraggio ICMP dal container o da MikroTik, con scelta per ogni mappa. Supporta anche importazione di `dude.db` e sincronizzazione SFTP opzionale.

## Installazione su Proxmox VE

Esegui nella shell del nodo come root. Il comando verifica il file prima di eseguirlo.

```bash
f=$(mktemp) &&
curl -fsSL https://raw.githubusercontent.com/araschella82/dudeweb/e0df9d9aae9ccd1cb5acd614a9d5146b06bed2e8/install-dudeweb-2.0.sh -o "$f" &&
echo "49106fdd8407b8604827fe991d927fdd43b9334a84822aec7a673552d8e58eb3  $f" | sha256sum -c - &&
bash "$f"
```

L’installatore crea un nuovo LXC Debian 12 o 13 amd64 non privilegiato con 2 vCPU, 2 GiB di RAM e 16 GiB di disco. Richiede Internet e uno storage per template e container. Scegli bridge e IPv4 e controlla il riepilogo prima di confermare con `SI`. Il database parte vuoto.

Al termine apri l’indirizzo HTTPS mostrato, verifica l’impronta del certificato autofirmato e recupera la password di `admin` con il comando indicato. Cambiala al primo accesso. Limita l’accesso alla rete di gestione o a una VPN.

## Primo utilizzo

Crea un cliente e una mappa. Seleziona gli IP autorizzati in **Monitoraggio ICMP**. Per la modalità MikroTik scarica lo script della singola mappa e configura il token e un certificato HTTPS riconosciuto dal router.

I controlli sul pacchetto non sostituiscono il collaudo sul nodo Proxmox e sulla propria versione di RouterOS.

## Ripristino del ping

Se una precedente installazione si è interrotta al test ICMP, usa il comando sopra sostituendo l’ultima riga con `bash "$f" --repair 124` e indicando il tuo ID al posto di 124. Il CT deve essere acceso. La procedura verifica ping e login, attiva il timer e abilita l’avvio del CT con il nodo. Se necessario, limita CAP_NET_RAW al servizio dedicato.

## Aggiornamento del container

Per un CT DudeWeb 2.0 già installato e acceso, sostituisci l’ultima riga del comando di installazione con `bash "$f" --update 124` specificando il tuo ID. Il comando salva i cinque file sostituiti in `/root` nel CT. Ricarica la pagina e apri **Elimina mappa** sotto il titolo. La conferma definitiva rimuove anche i campioni e il token della mappa. Disattiva lo scheduler associato sul MikroTik.

## Editor delle mappe manuali

Trascina un dispositivo oppure usa i tasti freccia dopo averlo selezionato. Premi **Salva posizioni** prima di aggiungere altri dispositivi. Usa **Aggiungi dispositivo** per un singolo IP o **Importa qui da CSV o dude.db** per aggiungere alla mappa aperta. CSV UTF-8 con intestazione `nome;ip;collegato` e terza colonna facoltativa. Per The Dude scegli le mappe di origine. Si importa il primo IPv4 valido per dispositivo, mantenendo la disposizione relativa e i collegamenti interni riconosciuti. Lo storico non viene copiato. Gli IP duplicati vengono ignorati. Limite di 1.000 dispositivi per mappa manuale.
