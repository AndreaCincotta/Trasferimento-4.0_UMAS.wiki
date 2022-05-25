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

Sulla destra sono riportati il numero delle giornate per le quali la procedura è fallita e la loro lista (se esistono). Durante il normale funzionamento del programma non dovrebbero mai esserci procedure in coda (e quindi tentativi di migrazione dei dati falliti) e la loro causa va cercata mediante il file di log per capire quale sia il problema (ad esempio server irraggiungibile, percorso file errato, ecc.).

![GUI_procedura_auto_fallita](https://user-images.githubusercontent.com/48367624/170285610-cdd98f1e-cb25-4ad7-b4b3-0f544693d30c.PNG)
*esempio schermata di errore in caso di fallimento*

Come spiegato nella [precedente sezione](Descrizione-logica), la procedura verrà ritentata in automatico fin quando non avrà successo, con un tempo di attesa tra i vari tentativi pari a quello specificato nelle impostazioni dello scheduler. Inoltre si specifica il programma continua a riprovare la procedura per le giornate per cui questa è fallita anche quando lo scheduler è fermo, ovvero a seguito della pressione del tasto rosso 'STOP'.

Il tasto di stop infatti impedisce solamente di iniziare nuove procedure dal momento in cui è premuto, ma quelle eventualmente già presenti in coda verranno comunque riprovate fin tanto che il programma è in esecuzione.

Infine, è importante precisare che quando vengono cambiate le impostazioni relative all'orario dello scheduler (è possibile farlo nella scheda 'Configurazione' meglio descritta in seguito) è necessario un "riavvio" dello scheduler affinché queste abbiano realmente effetto, ovvero serve premere nuovamente il tasto 'START' o 'STOP' perché lo scheduler si aggiorni effettivamente. Per riavvio non si intende quindi che bisogna per forza fermare ed avviare lo scheduler, basta premere uno qualsiasi dei due tasti a prescindere dal fatto che in quel momento sia avviato o meno (chiaramente se si intende non fermarlo si premerà 'START' anche con lo scheduler già avviato, e si potrà subito notare che l'orario per l'attività pianificata sarà aggiornato).

![GUI_procedura_auto_stop_nuovo_orario](https://user-images.githubusercontent.com/48367624/170289064-62457203-3f28-4c23-933c-707e3a4af8c3.PNG)
*in questo caso l'orario è stato cambiato dalle 16:15 dell'immagine precedente alle 17:30, una volta fermato lo scheduler si può notare come il nuovo orario venga mostrato*

Per quanto riguarda invece il tempo tra due tentativi consecutivi, anch'esso facente parte dei parametri dello scheduler, il suo cambiamento ha effetto immediato, ovvero non appena una procedura fallisce il valore corrente del timer viene letto ed usato per impostare per i tentativi successivi.
Tuttavia, se si cambia il timer mentre una giornata è già in coda, questa continuerà ad essere riprovata col suo vecchio timer, mentre tutte quelle che entreranno in coda da dopo il cambio useranno effettivamente il nuovo valore del timer.

![GUI_procedura_auto_fallita_nuovo_timer](https://user-images.githubusercontent.com/48367624/170291147-3946a47c-7097-4d75-adb2-d9196ccfb68a.PNG)
*in questo caso il timer è stato cambiato da 1 a 2 minuti*


### Configurazione

In questa seconda scheda della GUI si possono cambiare tutte le impostazioni già precedentemente citate, le quali sono divise in tre sezioni (esattamente come nel file `default_parameters.ini`).

![GUI_configurazione](https://user-images.githubusercontent.com/48367624/170292617-248004f2-01ef-4f79-85ab-d90fa65c7bf0.PNG)
*scheda per la configurazione*

Per ogni riquadro sono riportate le impostazioni correnti con accanto a delle caselle di testo dove inserire il nuovo valore, mentre sotto è presente un pulsante di conferma.

![GUI_configurazione_conferma_scheduler](https://user-images.githubusercontent.com/48367624/170294352-b1de3493-a4f8-463e-90a0-dcff7d7d1f4f.PNG)
*a seguito del click sul pulsante di conferma viene visualizzata un'ulteriore finestra di conferma, ciò è valido per tutte e tre le sezioni*

L'applicazione effettua dei controlli di base sui valori immessi ed impedisce il loro utilizzo se non sono validi.
In particolare viene controllato che:
* l'indirizzo IP del server SQL sia in formato valido IPV4
* la porta del server SQL sia un numero positivo
* il nome utente non sia una stringa vuota
* la password non sia una stringa vuota
* il path del database Access non sia una stringa vuota
* il timer per la ripetizione automatica sia un numero positivo
* l'ora sia compresa tra 00 e 23 (è possibile omettere gli zeri)
* i minuti siano compresi tra 00 e 59 (è possibile omettere gli zeri)

Ovviamente questi controlli servono solo ad evitare errori palesi, ma non c'è nessuna garanzia che ad esempio l'indirizzo IP corrisponda realmente a quello della macchina, o che la porta o la password siano corrette, è quindi consigliato, ogni volta che si cambiano le impostazioni relative al server SQL o ad Access, di verificare che tutto funzioni eseguendo ad esempio un recupero manuale.

![GUI_configurazione_scegli_accdb](https://user-images.githubusercontent.com/48367624/170299055-755b9648-1bf1-491d-86aa-e05f04132afa.PNG)
*finestra per la scelta del file ACCDB*

Per quanto riguarda la scelta del database Access, non serve scrivere il nuovo path assoluto ma si può scegliere tramite un'apposita finestra di selezione file che si apre cliccando sul tasto 'scegli file'. Una volta scelto il file ACCDB e aver cliccato 'Apri' il suo path apparirà accanto alla casella 'nuovo database Access', per confermare bisogna infine premere il tasto 'conferma nuovo file' e quindi 'Sì' nella finestra di conferma.

Infine, è presente sulla parte superiore destra della scheda un tasto per il reset delle impostazioni di default che ricarica tutti i valori presenti nel file `default_parameters.ini` letti in avvio di programma. Anche in questo caso a seguito del click apparirà una finestra di conferma in cui è possibile confermare o annullare l'operazione.

![GUI_configurazione_reset_default](https://user-images.githubusercontent.com/48367624/170300071-9920b792-b133-43d2-a846-473fbb8b252b.PNG)
*impostazioni di default resettate*


### Minimizzazione e chiusura dell'applicazione

Il programma si presenta come una normale finestra che può quindi essere minimizzata tramite l'icona (-) nella barra delle applicazioni, tuttavia, data la sua natura, è più conveniente poterla minimizzare nell'area delle notifiche.

Se infatti si preme l'icona (X) il programma non viene arrestato, viene invece chiesto di scegliere se:
* uscire
* minimizzare il programma
* annullare l'operazione

![GUI_chiusura_scelta](https://user-images.githubusercontent.com/48367624/170302611-dd6a832b-c351-43ea-bee4-710d3e0d0b8b.PNG)
*possibili scelte*

Mentre il primo e l'ultimo caso sono auto esplicativi, se si sceglie "No" il programma verrà minimizzato nell'area delle notifiche.

![GUI_area_notifiche](https://user-images.githubusercontent.com/48367624/170303925-0393b2f9-9b5d-4180-a991-1ee3da657855.png)

*applicazione nell'area delle notifiche*

Una volta fatto, l'applicazione può essere nuovamente mostrata un semplice click o con click destro -> 'Mostra applicazione'. Da questo momento in poi inoltre l'icona (X) non chiuderà più il programma ma avrà come effetto la minimizzazione nell'area delle notifiche, l'unico modo per arrestarlo è fare click destro e quindi scegliere 'Esci'.


![GUI_area_notifiche_menu](https://user-images.githubusercontent.com/48367624/170304772-29230d0e-54f6-4f12-b328-7da74d0ac66a.png)

*mostra o chiudi il programma una volta che questo è nell'area delle notifiche*

I tasti per minimizzare (-) oppure ingrandire (□) sono invece sempre funzionanti come al solito.