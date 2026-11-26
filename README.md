# Tentacolo — pacchetti

Questo repository contiene soltanto i pacchetti compilati del tentacolo, il programma che
sta su un computer e lo rende raggiungibile dal suo centro di controllo. Il codice
sorgente non è pubblico.

## Che cos'è

Il tentacolo è un servizio che si connette in uscita al centro: non apre porte in
ascolto, non chiede credenziali di rete, funziona anche se il computer cambia rete o
indirizzo. Attraverso il canale cifrato il centro può chiedere inventario, file, comandi,
sessioni utente, schermo, browser pilotato e strumenti portatili; il nodo esegue e
restituisce l'esito, tenendo un registro concatenato di quello che riceve e fa.

## Come si installa

Il pacchetto si scarica dalla release, si verifica l'impronta e si installa con il codice
di arruolamento che il centro genera per quel nodo. Il nodo si arruola una volta sola e
da quel momento si aggiorna da sé leggendo `manifest.json`.

## manifest.json

È il file che ogni nodo legge per sapere se c'è una versione nuova:

```json
{
  "versione": "0.1.1",
  "data": "2026-11-26",
  "note": "…",
  "piattaforme": {
    "windows-amd64": { "url": "…", "sha256": "…", "byte": 8279040 }
  }
}
```

L'impronta è obbligatoria: un pacchetto che non la dichiara viene rifiutato dal nodo.
L'impronta protegge da un download corrotto o sostituito, non da chi controlla questo
repository: finché il manifesto non sarà firmato, la fiducia resta nell'URL.
