# Sipario – aggiornamenti

Aggiornamenti automatici di **Sipario**, il programma di presentazioni dello studio CC architects.

- `manifest.json` e `manifest.sig`: l'ultima versione pubblicata, firmata con la chiave di Sipario (Ed25519).
- `file/`: le pagine e il codice del programma, ognuno con il nome uguale alla sua impronta SHA-256 (mai un programma .exe).

Sipario controlla qui all'avvio e ogni 4 ore, scarica la versione nuova, verifica firma e impronte e la installa da solo.
Se non c'è lavoro aperto si riavvia subito sulla versione nuova, altrimenti la usa alla prossima apertura. La chiave privata non è qui.
