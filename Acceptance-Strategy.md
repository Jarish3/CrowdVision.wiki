## Acceptance strategy
Il nostro sistema raccoglie le immagini da ogni telecamera presente nel luogo considerato, le processa e estrae le informazioni richieste tramite l'utilizzo di Microsoft Azure Computer Vision. Questi dati vengono poi immagazzinati e possono essere richiesti dall'utente finale tramite l'interfaccia specifica.

Nella nostra demo, l'utente finale sceglierà la mensa desiderata usando le modalità di ricerca offerte. Il sistema preleverà l'ultima cattura della webcam e la elaborerà per fornire all'utente i dati necessari (disponibilità, numero di persone presenti, tempo di attesa previsto).  
Collegandosi alla nostra pagina web, si potrà scegliere di:
- visualizzare le informazioni relative una mensa specifica scegliendola da un menù a tendina,
- confrontare le mense più "rapide" (ovvero quelle con il tempo di attesa minore) all'interno delle zone geografiche di Trento (centro città, collina, etc) e cliccando sul tasto corrispondente ad essa, si verrà reindirizzati alla pagina con le informazioni della mensa selezionata.