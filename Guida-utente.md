### Panoramica interfaccia grafica

L'applicazione è dotata di un'interfaccia grafica intuitiva che consente di avviare e fermare il trasferimento automatico e di tenere traccia del suo corretto funzionamento, recuperare manualmente i dati relativi ad un certo intervallo temporale, nonché modificare tutte le impostazioni in qualunque momento.

La GUI è suddivisa in due schede:
* Pannello di controllo
* Configurazione

Mentre la prima serve a controllare la procedura, sia manuale che automatica, la seconda consente il cambio delle 8 impostazioni disponibili, il cui valore iniziale è stabilito dal contenuto di `default_parameters.ini`.

### Pannello di controllo

Il pannello di controllo è costituito da due sezioni principali:
* Recupero date manuale
* Trasferimento automatico

![GUI_pannello_di_controllo](https://user-images.githubusercontent.com/48367624/170273888-98cf052f-7208-40bf-a3e1-2a9b03f64978.PNG)
*come si presenta il pannello di controllo appena avviato il programma*

La prima sezione consente di scegliere un intervallo di date per le quali avviare il recupero manuale dei dati, le date di inizio e fine di tale periodo si scelgono tramite dei calendari facili da navigare, una volta cliccato il giorno voluto bisogna anche premere il pulsate 'scegli data di inizio' o 'scegli data di fine' per confermare la scelta.
Fatto ciò si può avviare l'effettivo recupero tramite il pulsante giallo 'AVVIA RECUPERO', l'esito verrà visualizzato subito sotto il pulsate stesso con un'apposita casella di testo.

![GUI_procedura_manuale_ok](https://user-images.githubusercontent.com/48367624/170275945-3e8c62cb-0003-4159-974f-d64f51fdf952.PNG)
*esempio di procedura manuale riuscita*

Come anticipato nella [precedente sezione](Descrizione-logica), non è possibile fare il recupero per la giornata odierna né chiaramente per nessuna futura, in tal caso infatti verrà impedito di procedere e verrà visualizzato un messaggio di avvertimento del tipo:

![GUI_procedura_manuale_impedita](https://user-images.githubusercontent.com/48367624/170276968-76d29d74-84ac-4db7-bacf-ff45b6b6c46a.PNG)
*procedura manuale bloccata*

Nel caso infine in cui si sia verificato un errore durante la procedura, anche solo per un singolo giorno, verrà mostrato un messaggio rosso di errore che invita a visionare il file di log per ulteriori dettagli:

![GUI_procedura_manuale_fallita](https://user-images.githubusercontent.com/48367624/170278751-ad799f7c-8da8-4ded-b7bb-df8baf4cb62f.PNG)
*errore durante il recupero*

Si ricorda che per il recupero manuale la procedura non viene mai ripetuta in automatico in caso di fallimento.

Per quanto riguarda invece il trasferimento automatico, sono presenti due soli pulsati per avviare e fermare lo scheduler che si occupa di automatizzare il trasferimento dei dati.

![GUI_procedura_auto_avviata](https://user-images.githubusercontent.com/48367624/170280520-08b95092-a6d3-4881-99a9-6a8c541087b7.PNG)
*primo avvio della procedura automatica*




END