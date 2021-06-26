## **Descrizione degli obiettivi**
Si vuole sviluppare un’applicazione web che gestisca le prenotazioni per le operazioni di carico e scarico all’interno di un magazzino. La necessità è quella di regolamentare l’accesso al magazzino, per garantire una maggiore efficienza del processo di movimentazione merci e aumentare il livello di sicurezza riducendo il numero di accessi contemporanei.

## **Parti interessate**
Il sistema deve distinguere due diverse tipologie di utente: un gestore del magazzino e un corriere. 

## **Requisiti generali e di qualità**
Il sistema deve permettere di identificare gli utenti attraverso delle credenziali di accesso. Si deve prevedere un utente per il gestore del magazzino, il quale dovrà regolamentare gli accessi al deposito e definire le fasce orarie prenotabili dai corrieri e le aree utilizzabili. Le aree da prevedere saranno delle seguenti tipologie: area di carico, area di scarico, area di sosta. Il gestore del magazzino può inserire degli ordini che potranno essere di carico o di scarico. Una volta inserito l'ordine il sistema genererà una chiave che identificherà univocamente l'ordine. Nel caso del carico, tramite un sistema di notifica il corriere indicato dal gestore di magazzino riceverà, tramite e-mail, la chiave con la quale potrà prenotare l'accesso al deposito. Nel caso dello scarico, l' e-mail verrà inviata al cliente dal quale il gestore sta acquistando che contatterà un corriere al quale verrà comunicata la chiave. Inoltre, deve essere possibile per il gestore la visualizzazione del calendario delle prenotazioni e lo stato di ciascuna di esse. Per ogni prenotazione il gestore deve poter modificarne lo stato, modificando l’ingresso e l’uscita effettiva del mezzo dal deposito. Il gestore del magazzino deve avere la possibilità di specificare le fasce orarie disponibili ed inserire il numero e le tipologie di aree utilizzabili. Una funzionalità da prevedere risulta essere quella del calcolo di alcune statistiche di magazzino, che permettono di monitorare l’andamento delle varie prenotazioni, si vuole dunque permettere di visualizzare:
* Tempo medio di permanenza di un vettore all’interno del magazzino
* Fasce orarie più affollate
* Giorni più affollati
* Aree di carico e scarico più/meno performanti

Deve essere previsto un utente per il corriere che dovrà effettuare una richiesta di associazione ad un magazzino verso il quale vorrà prenotare le fasce orarie. Inoltre, il corriere potrà prenotarsi ad un qualsiasi ordine solo se in possesso della relativa chiave e potrà scegliere tra le varie fasce orarie disponibili. L’utente corriere deve avere la possibilità di verificare lo stato di tutte le prenotazioni effettuate, deve inoltre poter disdire una prenotazione. 
Il sistema deve garantire al corriere che si presenta al deposito, l’assegnazione automatica di un’area (carico, scarico, sosta) in base alla disponibilità ed in base alla puntualità del trasportatore.
Il sistema deve risultare semplice da utilizzare. Si richiede che possa essere utilizzato sia su mobile che su personal computer. É previsto che l’applicazione possa comunicare con sistemi esterni. La risposta del sistema deve essere tempestiva per non causare rallentamenti in fase di associazione area-vettore. Il sistema deve garantire che i dati sensibili non siano condivisi tra diversi utenti.

## **Vincoli**
L’applicazione deve essere sviluppata in un tempo limite pari ad un mese. Si necessita di un browser per l’utilizzo dell’applicazione. É necessario adottare un processo di sviluppo SCRUM o UP. É necessaria la stesura di un patrimonio documentale, comprendente diagrammi e documentazione del codice sorgente.
