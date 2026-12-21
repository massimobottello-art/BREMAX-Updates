# BREMAX Updates

Questo repository pubblico è il canale ufficiale di distribuzione degli aggiornamenti BREMAX.

## Separazione e sicurezza

- Il codice sorgente e lo sviluppo restano nel repository privato `massimobottello-art/BREMAX`.
- Questo repository contiene esclusivamente installer Windows, manifest di aggiornamento e checksum SHA-256.
- Non contiene codice sorgente, dati personali o credenziali.
- L'updater deve scaricare soltanto file da questo repository e verificare SHA-256 prima di avviare l'installazione.

## Stato verificato — 21 dicembre 2026

- Repository privato di sviluppo: `massimobottello-art/BREMAX`.
- Repository pubblico di distribuzione: `massimobottello-art/BREMAX-Updates`.
- Build BREMAX 0.2.4 RC43: compilazione, test, installazione di prova, avvio, collegamenti e disinstallazione superati nella pipeline Windows.
- Installer RC43 pubblicato nel repository privato.
- Il trasferimento dell'installer nel presente repository e il collegamento del manifest all'updater desktop non sono ancora completati.
- L'aggiornamento automatico NON è ancora operativo e non deve essere dichiarato attivo.

## Struttura prevista

- `latest.json`: versione, piattaforma, URL HTTPS dell'installer e SHA-256.
- `releases/`: esclusivamente pacchetti di installazione Windows.
- `BREMAX-SHA256.txt`: checksum del pacchetto distribuito.

## Requisito per l'automazione

La pipeline privata deve pubblicare gli asset in questo repository usando un'autorizzazione di scrittura limitata al solo repository di distribuzione. Non inserire token personali o credenziali nel programma desktop. Dopo la pubblicazione occorre verificare il download anonimo del manifest e dell'installer, il checksum e l'aggiornamento su Windows prima di attivare il canale.
