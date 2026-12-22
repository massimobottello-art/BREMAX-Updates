# BREMAX Updates

Repository pubblico dedicato al canale di distribuzione degli aggiornamenti ufficiali di BREMAX.

- Il codice sorgente e lo sviluppo rimangono nel repository privato `massimobottello-art/BREMAX`.
- L'updater desktop legge il manifest pubblico `latest.json`.
- Un aggiornamento è distribuibile soltanto quando installer e manifest sono entrambi raggiungibili pubblicamente senza autenticazione e il checksum SHA-256 coincide.

## Stato operativo verificato

**L'aggiornamento automatico end-to-end non è attualmente operativo.**

Il manifest `latest.json` presente in questo repository dichiara la versione 0.2.4, ma il suo URL installer punta a una release del repository privato `BREMAX`. Un'installazione desktop non autenticata non può scaricare quell'asset privato. La corrispondenza del checksum non rende pubblico il file.

Le prerelease 0.2.4 del repository privato sono build candidate e non costituiscono, da sole, un canale di aggiornamento funzionante.

## Condizioni per attivare il canale

1. Pubblicare l'installer Windows in una destinazione accessibile anonimamente.
2. Pubblicare qui un manifest aggiornato che punti a quell'installer pubblico.
3. Verificare da una sessione senza autenticazione il download completo e il checksum SHA-256.
4. Eseguire una prova end-to-end su un'installazione Windows di test: rilevamento versione, download, verifica hash, avvio installer e riapertura dell'app.

La pipeline del repository privato deve ottenere un'autorizzazione di pubblicazione limitata a questo repository pubblico. La connessione GitHub usata per modificare i repository da ChatGPT non è automaticamente disponibile come credenziale nei workflow GitHub Actions. Nessuna credenziale personale deve essere inserita nel codice sorgente.

## File

- `latest.json`: manifest letto dall'updater; non considerarlo prova di disponibilità finché l'URL indicato non è pubblicamente scaricabile.
- `releases/`: eventuali pacchetti di distribuzione aggiuntivi.
