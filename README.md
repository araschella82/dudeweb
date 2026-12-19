# DudeWeb 2.0

Mappe di rete e monitoraggio ICMP dal container o da MikroTik, con scelta per ogni mappa. Supporta anche importazione di `dude.db` e sincronizzazione SFTP opzionale.

## Installazione su Proxmox VE

Esegui nella shell del nodo come root. Il comando verifica il file prima di eseguirlo.

```bash
f=$(mktemp) &&
curl -fsSL https://raw.githubusercontent.com/araschella82/dudeweb/main/install-dudeweb-2.0.sh -o "$f" &&
echo "97b1ab08ac6dc30d2f36055dbc00477d10ede0fa4a2ecb4fd5198c6531cd560b  $f" | sha256sum -c - &&
bash "$f"
```

L’installatore crea un nuovo LXC Debian 12 o 13 amd64 non privilegiato con 2 vCPU, 2 GiB di RAM e 16 GiB di disco. Richiede Internet e uno storage per template e container. Scegli bridge e IPv4 e controlla il riepilogo prima di confermare con `SI`. Il database parte vuoto.

Al termine apri l’indirizzo HTTPS mostrato, verifica l’impronta del certificato autofirmato e recupera la password di `admin` con il comando indicato. Cambiala al primo accesso. Limita l’accesso alla rete di gestione o a una VPN.

## Primo utilizzo

Crea un cliente e una mappa. Seleziona gli IP autorizzati in **Monitoraggio ICMP**. Per la modalità MikroTik scarica lo script della singola mappa e configura il token e un certificato HTTPS riconosciuto dal router.

I controlli sul pacchetto non sostituiscono il collaudo sul nodo Proxmox e sulla propria versione di RouterOS.
