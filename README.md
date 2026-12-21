# BREMAX Updates

Repository pubblico dedicato alla distribuzione degli aggiornamenti ufficiali di BREMAX.

- Il codice sorgente e lo sviluppo rimangono nel repository privato `massimobottello-art/BREMAX`.
- Gli installer Windows sono pubblicati come asset delle release GitHub del repository principale.
- `latest.json` è il manifest pubblico letto dall'updater desktop.
- Ogni manifest deve contenere versione, piattaforma, URL HTTPS dell'installer e checksum SHA-256.

## Manifest attualmente pubblicato

La versione attualmente dichiarata da `latest.json` è **0.2.3** per **Windows x64**. L'installer punta alla release Windows build 12 del repository principale; il checksum è stato copiato dal digest SHA-256 dell'asset pubblicato su GitHub.

## Limiti operativi da completare

La pubblicazione del manifest è stata eseguita per la build 0.2.3. Per rendere automatico anche il passaggio alle versioni successive, la pipeline di rilascio deve aggiornare questo repository dopo aver pubblicato il nuovo installer. Tale passaggio richiede una credenziale GitHub Actions con permesso di scrittura su `massimobottello-art/BREMAX-Updates`; il token non deve essere inserito nel codice sorgente.

L'updater deve essere considerato operativo per una nuova versione solo dopo una prova su un'installazione Windows reale, con download, verifica SHA-256, avvio dell'installer e riapertura dell'applicazione.

## File

- `latest.json`: manifest della versione corrente.
- `releases/`: eventuali pacchetti di distribuzione aggiuntivi.
