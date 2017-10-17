## Purpose
Lo scopo di Crowdvision è di creare un sistema di applicazioni per la misurazione dell'affluenza di persone in un determinato luogo. Lo scopo della nostra demo 
aiutare l'utente a scegliere il momento e il luogo più adatto per recarsi a pranzo e/o cena, riducendo i tempi di attesa e migliorando l'esperienza generale della mensa universitaria.

Lo scopo di Crowdvision è di aiutare l'utente a scegliere il momento e il luogo più adatto per recarsi a pranzo e/o cena, riducendo i tempi di attesa e migliorando l'esperienza generale della mensa universitaria.

## Main Features
L'utente sceglie la mensa desiderata usando le tre modalità di ricerca offerta possibilità:
- impostazione di una mensa predefinita
- scelta di una mensa disponibile
- scelta della mensa più vicina tramite la geolocalizzazione.

Il sistema preleva l'ultima cattura della webcam e la elabora per fornire all'utente i dati necessari (disponibilità, numero di persone presenti, tempo di attesa previsto, orari di apertura e indirizzo della mensa).

## Acceptance strategy
1. Il front-end dell'applicazione è composto da:
- una landing page dove si trovano i tre campi per l'immissione dei dati per avviare la ricerca,
- selezionata la mensa desiderata, si viene indirizzati in una nuova pagina dove troviamo l'immagine più recente della coda in questione e una tabella con i dati ricavati. 
Queste sono sviluppate utilizzando il linguaggio HTML per la sezione grafica e JavaScript per l'input dei parametri di ricerca verso il back-end.
2. Il back-end utilizza:
- Node.js che si occupa di gestire il server per processare i dati ricevuti e rimandarli al front-end,
- Heroku che permette la gestione del suddetto server in cloud,
- Postgres che gestisce un piccolo database contenete le informazioni necessarie.
3. API
- L'elaborazione dei dati avviene tramite Google Vision il quale, partendo da un'immagine, permette di ottenere una stima del nummero di persone presenti.