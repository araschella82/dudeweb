# DudeWeb 2.0

Mappe di rete e monitoraggio ICMP dal container o da MikroTik, con scelta per ogni mappa. Supporta anche importazione di `dude.db` e sincronizzazione SFTP opzionale.

## Installazione su Proxmox VE

Esegui nella shell del nodo come root. Il comando verifica il file prima di eseguirlo.

```bash
f=$(mktemp) &&
curl -fsSL https://raw.githubusercontent.com/araschella82/dudeweb/dd730ebe9c643f1c179aaa51b6e36c8070081c4f/install-dudeweb-2.0.sh -o "$f" &&
echo "16e4062f4dab4cc77312829a5a1ce1db451b4f75608acf0e7534616efe3caa23  $f" | sha256sum -c - &&
bash "$f"
```

L’installatore crea un nuovo LXC Debian 12 o 13 amd64 non privilegiato con 2 vCPU, 2 GiB di RAM e 16 GiB di disco. Richiede Internet e uno storage per template e container. Scegli bridge e IPv4 e controlla il riepilogo prima di confermare con `SI`. Il database parte vuoto.

Al termine apri l’indirizzo HTTPS mostrato, verifica l’impronta del certificato autofirmato e recupera la password di `admin` con il comando indicato. Cambiala al primo accesso. Limita l’accesso alla rete di gestione o a una VPN.

## Primo utilizzo

Crea un cliente e una mappa. Seleziona gli IP autorizzati in **Monitoraggio ICMP**. Per la modalità MikroTik scarica lo script della singola mappa e configura il token e un certificato HTTPS riconosciuto dal router.

I controlli sul pacchetto non sostituiscono il collaudo sul nodo Proxmox e sulla propria versione di RouterOS.

## Ripristino del ping

Se una precedente installazione si è interrotta al test ICMP, usa il comando sopra sostituendo l’ultima riga con `bash "$f" --repair 124` e indicando il tuo ID al posto di 124. Il CT deve essere acceso. La procedura verifica ping e login, attiva il timer e abilita l’avvio del CT con il nodo. Se necessario, limita CAP_NET_RAW al servizio dedicato.
