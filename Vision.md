## Purpose
Lo scopo di Crowdvision è quello di creare un sistema di applicazioni per la misurazione dell'affluenza di persone in un determinato luogo. Lo scopo della nostra demo è dimostrare che CrowdVision sia scalabile in diverse realtà e abbiamo scelto il caso d'uso delle mense universitarie perchè è già disponibile un'infrastruttura sulla quale lavorare.
Il problema dell caso d'uso considerato è di aiutare l'utente a scegliere il momento e il luogo più adatto per recarsi a pranzo e/o cena, riducendo i tempi di attesa e migliorando l'esperienza generale della mensa universitaria.

## Who is going to use the system?
CrowdVision potrà essere implementato in vari contesti pubblici e/o privati mentre la nostra demo sarà sviluppata per gli usufruitori delle mense universitarie. 

## Acceptance strategy
Il nostro sistema raccoglie le immagini da ogni telecamera sul luogo, le processa e estrae le informazioni (disponibilità di posti, tempi di attesa, ecc) tramite l'uso di GoogleVision. Questi dati vengono poi immagazzinati e possono essere richiesti dall'utente finale tramite l'interfaccia specifica finale.  
Nella nostra demo, l'utente sceglie la mensa desiderata usando le tre modalità di ricerca offerte. Il sistema preleva l'ultima cattura della webcam e la elabora per fornire all'utente i dati necessari (disponibilità, numero di persone presenti, tempo di attesa previsto, orari di apertura e indirizzo della mensa).