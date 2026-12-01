# Arreda – aggiornamenti

Aggiornamenti automatici di **Arreda**, il programma di arredo 3D dello studio CC architects.

- `manifest.json` e `manifest.sig`: l'ultima versione pubblicata, firmata con la chiave di Arreda (Ed25519).
- `pacchetti/`: le pagine e il codice del programma di ogni versione (mai un programma .exe).

Arreda controlla questo repository all'avvio e ogni 4 ore, scarica la versione nuova e la installa da sola.
La installa solo se la firma è giusta e ogni file corrisponde. La chiave privata non è qui.
