![Solo Fruitori](https://img.shields.io/badge/SOLO%20FRUITORI-red?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0NDggNTEyIj48cGF0aCBmaWxsPSJ3aGl0ZSIgZD0iTTE0NCAxNDRsMCA0OCAxNjAgMCAwLTQ4YzAtNDQuMi0zNS44LTgwLTgwLTgwcy04MCAzNS44LTgwIDgwek04MCAxOTJsMC00OEM4MCA2NC41IDE0NC41IDAgMjI0IDBzMTQ0IDY0LjUgMTQ0IDE0NGwwIDQ4IDE2IDBjMzUuMyAwIDY0IDI4LjcgNjQgNjRsMCAxOTJjMCAzNS4zLTI4LjcgNjQtNjQgNjRMNjQgNTEyYy0zNS4zIDAtNjQtMjguNy02NC02NEwwIDI1NmMwLTM1LjMgMjguNy02NCA2NC02NGwxNiAweiIvPjwvc3ZnPg%3D%3D)
---

## Contenuto
La pagina degli scambi visualizza gli scambi aperti/chiusi/ritirati dall'utente corrente oppure un messaggio _"Nessun elemento presente"_.  
È possibile anche navigare all'interno di un singolo scambio in modo da visualizzarne i propri dati quali: `ID`, `Oggetto richiesto`, `Oggetto offerto`, `Quantità richiesta`, `Quantità offerta`, `Stato`, Storico dei cambiamenti di stato

È possibile inserire una nuova proposta di scambio con il comando `1`.

### Inserimento nuova proposta di scambio
L'inserimento di una nuova proposta di scambio prevede questo flusso:
1. Selezione dell'oggetto richiesto tramite navigabilità, una volta giunti alla foglia desiderata, usare il comando `y` per selezionarla.
2. Inserimento della quantità richiesta
3. Selezione dell'oggetto offerto tramite navigabilità, una volta giunti alla foglia desiderata, usare il comando `y` per selezionarla.
4. Il sistema calcola la quantità da offrire che sarà necessaria per concludere la proposta di scambio.
5. Il sistema chiede conferma di inserimento all'utente che dovrà rispondere con i comandi `y` o `n`
6. Il sistema salva la proposta inserita e verifica se è automaticamente possibile chiudere la proposta, se possibile notifica all'utente la chiusura automatica. L'utente dovrà ora attendere di essere contattato da un configuratore per i successivi contatti.

## Comandi disponibili
a. Inserisci proposta di scambio