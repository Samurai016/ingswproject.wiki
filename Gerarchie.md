![Configuratori e Fruitori](https://img.shields.io/badge/CONFIGURATORI%20E%20FRUITORI-green?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA1NzYgNTEyIj48cGF0aCBmaWxsPSJ3aGl0ZSIgZD0iTTM1MiAxNDRjMC00NC4yIDM1LjgtODAgODAtODBzODAgMzUuOCA4MCA4MGwwIDQ4YzAgMTcuNyAxNC4zIDMyIDMyIDMyczMyLTE0LjMgMzItMzJsMC00OEM1NzYgNjQuNSA1MTEuNSAwIDQzMiAwUzI4OCA2NC41IDI4OCAxNDRsMCA0OEw2NCAxOTJjLTM1LjMgMC02NCAyOC43LTY0IDY0TDAgNDQ4YzAgMzUuMyAyOC43IDY0IDY0IDY0bDMyMCAwYzM1LjMgMCA2NC0yOC43IDY0LTY0bDAtMTkyYzAtMzUuMy0yOC43LTY0LTY0LTY0bC0zMiAwIDAtNDh6Ii8%2BPC9zdmc%2B
)
---

## Contenuto
La pagina delle gerarchie visualizza le gerarchie esistenti oppure un messaggio _"Nessun elemento presente"_.  
È possibile navigare all'interno delle gerarchie in modo da poter vedere le categorie sotto una certa categoria padre/gerarchia.  
La navigabilità interna è possibile fino al livello di una foglia, riconoscibile dal fatto che viene mostrato il messaggio _"Nessun elemento presente"_ al posto degli eventuali figli.  

**Solo per i configuratori** è possibile:
* Creare una nuova gerarchia
* Creare una nuova foglia
* Visualizzare i fattori di conversione
* Visualizza gli scambi

**Per i fruitori è possibile solo navigare le gerarchie in modalità di sola lettura.**

### Creare una nuova gerarchia
L'inserimento di un nuova gerarchia prevede che vengano inseriti: `Nome`, `Descrizione` (opzionale), `Nome attributo` (opzionale).  
In caso si cerchi di inserire una gerarchia con un nome che già esiste, il sistema impedirà l'inserimento e lo segnalerà all'utente.  

In caso non si inserisca il `Nome attributo`, l'inserimento termina e il risultato è la creazione di una gerarchia che è anche foglia.  
In caso si inserisca anche il `Nome attributo`, allora verrà richiesto di inserire il dominio dell'attributo (ovvero i possibili valori che può assumere l'attributo, non è obbligatorio inserirli tutti subito) come valori separati da una virgola.

Successivamente verrà richiesto l'inserimento delle foglie associate ai valori di dominio inseriti.
Per ogni foglia viene richiesto: `Nome`, `Descrizione` (opzionale)

Successivamente il sistema chiederà di inserire i fattori di conversioni necessari. Sono ammessi valori tra 0.5 e 2 (anche decimali).

Alla fine dell'operazioni il sistema salverà la gerarchia creata.

### Creare una nuova foglia
L'inserimento di un nuova foglia prevede che vengano inseriti: `Valore dell'attributo` riferito alla categoria/gerarchia padre, `Nome`, `Descrizione` (opzionale).  
In caso si cerchi di inserire una gerarchia con un valore attributo che già esiste all'interno del dominio della categoria/gerarchia padre, il sistema impedirà l'inserimento e lo segnalerà all'utente.  
In caso si cerchi di inserire una gerarchia con un nome che già esiste all'interno del dominio della categoria/gerarchia padre, il sistema impedirà l'inserimento e lo segnalerà all'utente.  

Successivamente il sistema chiederà di inserire i fattori di conversioni necessari. Sono ammessi valori tra 0.5 e 2 (anche decimali).

Alla fine dell'operazioni il sistema salverà la foglia creata.

### Visualizzare i fattori di conversione
Quando si raggiunge, tramite la navigazione, un nodo foglia, si abiliterà l'opzione per visualizzare i fattori di conversioni relativi alla foglia selezionata.  
Il sistema quindi calcolerà e mostrerà tutti i fattori di conversione dalla foglia selezionata a tutte le altre foglie di tutte le gerarchie esistenti.    
Per le foglie di gerarchie diverse da quella della foglia selezionata, viene mostrato il nome della gerarchie tra parentesi tonde.  

### Visualizza gli scambi
Quando si raggiunge, tramite la navigazione, un nodo foglia, si abiliterà l'opzione per visualizzare gli scambi relativi alla foglia selezionata.  
Il sistema quindi mostrerà tutti gli scambi aperti/chiusi/ritirati in cui la foglia selezionata compare come oggetto della richiesta o offerta di scambio.  
È possibile anche navigare all'interno di un singolo scambio in modo da visualizzarne i propri dati quali: `ID`, `Oggetto richiesto`, `Oggetto offerto`, `Quantità richiesta`, `Quantità offerta`, `Stato`, `Autore`, Eventuale scambio da cui è stato chiuso, Eventuale stato della notifica, Storico dei cambiamenti di stato.  

---
## Comandi disponibili
a. Aggiungi gerarchia/Aggiungi foglia  
b. Visualizza fattori di conversione (solo foglie)  
c. Visualizza scambi (solo foglie)  