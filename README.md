# DudeWeb 2.0

Mappe di rete e monitoraggio ICMP dal container o da MikroTik, con scelta per ogni mappa. Supporta anche importazione di `dude.db` e sincronizzazione SFTP opzionale.

## Installazione su Proxmox VE

Esegui nella shell del nodo come root. Il comando verifica il file prima di eseguirlo.

```bash
f=$(mktemp) &&
curl -fsSL https://raw.githubusercontent.com/araschella82/dudeweb/96ad255c14e04e15617c62adaa5f05c97d5801e6/install-dudeweb-2.0.sh -o "$f" &&
echo "6dd0f4a75e38cea83bd1b2b6c8c5d1acc1b8f0309afe6c65e44e1b2164e1caa4  $f" | sha256sum -c - &&
bash "$f"
```

L’installatore crea un nuovo LXC Debian 12 o 13 amd64 non privilegiato con 2 vCPU, 2 GiB di RAM e 16 GiB di disco. Richiede Internet e uno storage per template e container. Scegli bridge e IPv4 e controlla il riepilogo prima di confermare con `SI`. Il database parte vuoto.

Al termine apri l’indirizzo HTTPS mostrato, verifica l’impronta del certificato autofirmato e recupera la password di `admin` con il comando indicato. Cambiala al primo accesso. Limita l’accesso alla rete di gestione o a una VPN.

## Primo utilizzo

Crea un cliente e una mappa. Seleziona gli IP autorizzati in **Monitoraggio ICMP**. Per la modalità MikroTik scarica lo script della singola mappa e configura il token e un certificato HTTPS riconosciuto dal router.

I controlli sul pacchetto non sostituiscono il collaudo sul nodo Proxmox e sulla propria versione di RouterOS.

## Ripristino del ping

Se una precedente installazione si è interrotta al test ICMP, usa il comando sopra sostituendo l’ultima riga con `bash "$f" --repair 124` e indicando il tuo ID al posto di 124. Il CT deve essere acceso. La procedura verifica ping e login, attiva il timer e abilita l’avvio del CT con il nodo. Se necessario, limita CAP_NET_RAW al servizio dedicato.

## Aggiornamento per eliminare una mappa

Per un CT DudeWeb 2.0 già installato e acceso, sostituisci l’ultima riga del comando di installazione con `bash "$f" --update 124` specificando il tuo ID. Il comando salva i tre file sostituiti in `/root` nel CT. Ricarica la pagina e apri **Elimina mappa** sotto il titolo. La conferma definitiva rimuove anche i campioni e il token della mappa. Disattiva lo scheduler associato sul MikroTik.
