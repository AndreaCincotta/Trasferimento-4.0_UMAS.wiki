### Panoramica

In questa sezione è descritta in modo sintetica la logica del programma sviluppato. Come già anticipato nella prima sezione, `Trasferimento 4.0` è un eseguibile pensato per girare sul server principale dell'azienda, dove è presente il database Access su cui trasferire i dati di processo relativi alla macchina DMG Mori in modo automatico con cadenza giornaliera.

![network_scheme_PNG](https://user-images.githubusercontent.com/48367624/170463372-49c2f8d2-dd44-4bc2-9bf6-55c170ecd3bc.png)

*semplice schema di come il programma interagisce con i due database*

I dati di processo della macchina DMG sono continuamente acquisiti da un PC nella rete locale dell'azienda, in quale li inserisce in un database SQL apposito. Tale PC è quindi un server SQL a cui il programma può eseguire query tramite il protocollo TCP/IP per recuperare i dati di interesse.

### Struttura database

Si è stabilito che i dati da trasferire sono quelli contenuti nelle tabelle `Cycle` e `Alarm`, i cui schemi sono riportati a seguire.

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<body link="#0563C1" vlink="#954F72">

TABLE_CATALOG | TABLE_SCHEMA | TABLE_NAME | COLUMN_NAME | ORDINAL_POSITION | COLUMN_DEFAULT | IS_NULLABLE | DATA_TYPE | CHARACTER_MAXIMUM_LENGTH | CHARACTER_OCTET_LENGTH | NUMERIC_PRECISION | NUMERIC_PRECISION_RADIX | NUMERIC_SCALE | DATETIME_PRECISION | CHARACTER_SET_CATALOG | CHARACTER_SET_SCHEMA | CHARACTER_SET_NAME | COLLATION_CATALOG | COLLATION_SCHEMA | COLLATION_NAME | DOMAIN_CATALOG | DOMAIN_SCHEMA | DOMAIN_NAME
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
DMG_MORI_Messenger_V2 | dbo | Cycle | Id | 1 | NULL | NO | bigint | NULL | NULL | 19 | 10 | 0 | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL
DMG_MORI_Messenger_V2 | dbo | Cycle | MachineId | 2 | NULL | NO | int | NULL | NULL | 10 | 10 | 0 | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL
DMG_MORI_Messenger_V2 | dbo | Cycle | ProgramNo | 3 | NULL | NO | nvarchar | 100 | 200 | NULL | NULL | NULL | NULL | NULL | NULL | UNICODE | NULL | NULL | SQL_Latin1_General_CP1_CI_AS | NULL | NULL | NULL
DMG_MORI_Messenger_V2 | dbo | Cycle | StartTime | 4 | NULL | NO | datetime2 | NULL | NULL | NULL | NULL | NULL | 7 | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL
DMG_MORI_Messenger_V2 | dbo | Cycle | StopTime | 5 | NULL | YES | datetime2 | NULL | NULL | NULL | NULL | NULL | 7 | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL
DMG_MORI_Messenger_V2 | dbo | Cycle | Cycle | 6 | NULL | YES | nvarchar | 50 | 100 | NULL | NULL | NULL | NULL | NULL | NULL | UNICODE | NULL | NULL | SQL_Latin1_General_CP1_CI_AS | NULL | NULL | NULL
DMG_MORI_Messenger_V2 | dbo | Cycle | Idle | 7 | NULL | YES | nvarchar | 50 | 100 | NULL | NULL | NULL | NULL | NULL | NULL | UNICODE | NULL | NULL | SQL_Latin1_General_CP1_CI_AS | NULL | NULL | NULL
DMG_MORI_Messenger_V2 | dbo | Cycle | WorkCount | 8 | NULL | YES | int | NULL | NULL | 10 | 10 | 0 | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL
DMG_MORI_Messenger_V2 | dbo | Cycle | StartTimeUtc | 9 | NULL | YES | datetime2 | NULL | NULL | NULL | NULL | NULL | 7 | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL
DMG_MORI_Messenger_V2 | dbo | Cycle | StopTimeUtc | 10 | NULL | YES | datetime2 | NULL | NULL | NULL | NULL | NULL | 7 | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL

</body>

</html>

_schema della tabella `Cycle`_


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<body link="#0563C1" vlink="#954F72">



TABLE_CATALOG | TABLE_SCHEMA | TABLE_NAME | COLUMN_NAME | ORDINAL_POSITION | COLUMN_DEFAULT | IS_NULLABLE | DATA_TYPE | CHARACTER_MAXIMUM_LENGTH | CHARACTER_OCTET_LENGTH | NUMERIC_PRECISION | NUMERIC_PRECISION_RADIX | NUMERIC_SCALE | DATETIME_PRECISION | CHARACTER_SET_CATALOG | CHARACTER_SET_SCHEMA | CHARACTER_SET_NAME | COLLATION_CATALOG | COLLATION_SCHEMA | COLLATION_NAME | DOMAIN_CATALOG | DOMAIN_SCHEMA | DOMAIN_NAME
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
DMG_MORI_Messenger_V2 | dbo | Alarm | AlarmId | 1 | NULL | NO | bigint | NULL | NULL | 19 | 10 | 0 | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL
DMG_MORI_Messenger_V2 | dbo | Alarm | MachineId | 2 | NULL | NO | int | NULL | NULL | 10 | 10 | 0 | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL
DMG_MORI_Messenger_V2 | dbo | Alarm | Time | 3 | NULL | NO | datetime2 | NULL | NULL | NULL | NULL | NULL | 7 | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL
DMG_MORI_Messenger_V2 | dbo | Alarm | AlarmNo | 4 | NULL | NO | nvarchar | 50 | 100 | NULL | NULL | NULL | NULL | NULL | NULL | UNICODE | NULL | NULL | SQL_Latin1_General_CP1_CI_AS | NULL | NULL | NULL
DMG_MORI_Messenger_V2 | dbo | Alarm | AlarmContent | 5 | NULL | YES | nvarchar | 256 | 512 | NULL | NULL | NULL | NULL | NULL | NULL | UNICODE | NULL | NULL | SQL_Latin1_General_CP1_CI_AS | NULL | NULL | NULL
DMG_MORI_Messenger_V2 | dbo | Alarm | ProgramNo | 6 | NULL | YES | nvarchar | 100 | 200 | NULL | NULL | NULL | NULL | NULL | NULL | UNICODE | NULL | NULL | SQL_Latin1_General_CP1_CI_AS | NULL | NULL | NULL
DMG_MORI_Messenger_V2 | dbo | Alarm | ProgramSeq | 7 | NULL | YES | int | NULL | NULL | 10 | 10 | 0 | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL
DMG_MORI_Messenger_V2 | dbo | Alarm | ToolNo | 8 | NULL | YES | nvarchar | 20 | 40 | NULL | NULL | NULL | NULL | NULL | NULL | UNICODE | NULL | NULL | Latin1_General_CI_AS | NULL | NULL | NULL
DMG_MORI_Messenger_V2 | dbo | Alarm | TimeUtc | 9 | NULL | YES | datetime2 | NULL | NULL | NULL | NULL | NULL | 7 | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL

</body>

</html>

_schema della tabella `Alarm`_


Il database Access avrà quindi (almeno) due tabelle con la medesima struttura, più una terza denominata `DateProcessed` che servirà a tenere traccia dei giorni per cui la procedura è stata eseguita con successo. Come verrà chiarito più avanti, tale tabella è di fondamentale importanza per assicurarsi che la migrazione venga finalizzata anche in presenza di errori e situazioni anomale.

Questa tabella consente inoltre di fare ulteriori analisi sui dati raccolti, in quanto per ogni giornata processata (`Data`) riporta anche il numero di record trasferiti per entrambe le tabelle (campi `NumeroRecordCycle` e `NumeroRecordAlarm`), oltre alla data e all'ora in cui la procedura è stata effettivamente eseguita con successo (campo `DataAggiunta`).

Nome campo | Tipo dati | Descrizione (facoltativa)
-- | -- | --
ID | Numerazione automatica | 
Data | Data/ora | 
DataAggiunta | Data/ora | 
NumeroRecordCycle | Numerico | 
NumeroRecordAlarm | Numerico | 

_visualizzazione struttura Access della tabella `DateProcessed`_

Naturalmente è possibile avere qualsiasi altra tabella, maschera o altro elemento disponibile su Access nel file ACCDB scelto come database Access, l'importante è che siano presenti le tre tabelle prima citate. Il file `Database1.accdb` è un modello che contiene le tabelle usate dal programma, ovviamente inizialmente vuote, e che può essere quindi usato come nuovo database o per adattare uno preesistente.

### Procedura giornaliera e recupero manuale

La migrazione automatica dei dati verrà eseguita con cadenza giornaliera, ovvero lo scheduler del programma avvia ogni giorno, ad un orario stabilito dall'utente (l'orario di default è definito dai parametri `default_trigger_hour` e `default_trigger_minutes` del file INI di configurazione come menzionato nella [precedente sezione](Requisiti-di-sistema-ed-installazione)), la procedura per il trasferimento dei dati delle due tabelle relativi all'intera giornata precedente. Il seguente diagramma di flusso schematizza i passaggi di questa procedura:

![procedure_flowchart_PNG](https://user-images.githubusercontent.com/48367624/170472330-ca94a47e-2627-416d-b9f8-4e367fa19afa.png)

*diagramma di flusso della procedura giornaliera*

Il programma è pensato per garantire la riuscita della procedura anche in caso di errori imprevisti, per fare ciò è previsto che in caso di fallimento della procedura questa venga ritentata nuovamente in automatico fin quando non avrà successo. Il tempo di attesa tra due tentativi successivi è regolato da un timer, che può essere impostato anche run-time al valore che si desidera (in minuti).

Dunque, per come è strutturato il codice, il programma è resistente a qualunque problema di carattere "temporaneo", ad esempio se il server SQL fosse irraggiungibile (anche per un lungo lasso di tempo) tutte le giornate verrebbero messe in coda e le relative procedure verrebbero provate continuamente finché non avranno successo.

![program_fsm_PNG](https://user-images.githubusercontent.com/48367624/170492520-5dc28978-a9d5-4857-9570-76dbe981237b.png)

*macchina a stati finiti che mostra la logica del programma in merito ad eventuali fallimenti della procedura*

Naturalmente è compito dell'utente verificare periodicamente che l'esecuzione del programma continui come previsto ed attuare le opportune misure correttive se necessario. L'interfaccia grafica, discussa nello specifico nella [sezione successiva](Guida-utente), segnala infatti ogni anomalia riscontrata, mentre un report dettagliato dell'attività dell'applicazione è reperibile tramite un apposito file di log (vedi [troubleshooting](Troubleshooting)).

Un'altra feature importante del programma è la possibilità di recuperare "manualmente" i dati relativi ad un intervallo di date arbitrario; di fatti, la procedura automatica si occuperà della migrazione dei dati raccolti a partire dal giorno in cui il programma è avviato, mentre se si vuole importare su Access anche dati più vecchi (relativi a quando il programma non c'era ancora o per lo meno non era in funzione) è possibile farlo dall'interfaccia grafica specificando le date di inizio e fine per il recupero.

Si noti che, differentemente da quanto accade per la procedura automatica, in caso di errore durante il recupero manuale non verrà fatto alcun ulteriore tentativo ma verrà solo indicato il problema invitando l'utente ad investigarlo tramite il file di log (questo corrisponde al caso in cui non è impostata la 'ripetizione attiva' nella macchina a stati mostrata in precedenza).

Il programma impedisce di effettuare il recupero manuale per date successive a quella di ieri; se infatti fosse concesso di eseguire la procedura, ad esempio, per la data odierna si potrebbero perdere record relativi ad attività future della macchina (cioè che accadono da quel momento fino alla fine della giornata) e tali record non verrebbero mai recuperati nemmeno dalla procedura automatica, in quanto la data sarà stata ormai contrassegnata come processata. Tale ragionamento vale chiaramente anche per le giornate future.