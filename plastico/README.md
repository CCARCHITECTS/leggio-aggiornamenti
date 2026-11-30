# Plastico – aggiornamenti

Aggiornamenti automatici di **Plastico**, il modellatore 3D dello studio CC architects.

- `manifest.json` e `manifest.sig`: l'ultima versione pubblicata, firmata con la chiave di Plastico (Ed25519).
- `file/`: le pagine e il codice del programma, ognuno con il nome uguale alla sua impronta SHA-256 (mai un programma .exe).

Plastico controlla qui all'avvio e ogni 4 ore, scarica la versione nuova, verifica firma e impronte e chiede conferma prima di installarla. La chiave privata non è qui.
