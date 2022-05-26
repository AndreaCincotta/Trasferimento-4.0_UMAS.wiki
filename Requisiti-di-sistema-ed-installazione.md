### Requisiti di sistema

`Trasferimento 4.0` è un eseguibile a 32 bit sviluppato e testato per Windows 10. Il suo utilizzo su versioni differenti di Windows, sebbene tecnicamente possibile senza il bisogno di particolari modifiche, non è stato verificato.

Questo software utilizza i seguenti driver ODBC a 32 bit di Windows per interfacciarsi, rispettivamente, con il server SQL e con Access:
* SQL Server
* Microsoft Access Driver (*.mdb, *.accdb)

I driver presenti nel sistema possono essere visionati in dettaglio tramite il pannello di controllo andando su 'Pannello di controllo -> Sistema e sicurezza -> Strumenti di amministrazione -> ODBC Data Sources (32-bit)'

![driver_ODBC_esempio](https://user-images.githubusercontent.com/48367624/170220462-4a321f7f-019c-4d15-a61b-cc9d5140d2e2.PNG)

*esempio di driver per Access presenti*

Nel caso in cui il driver per Access dovesse mancare sarà necessario procedere alla sua installazione, il relativo download è disponibile tramite il sito ufficiale di Microsoft al seguente [link](https://www.microsoft.com/it-it/download/details.aspx?id=13255).
Assicurarsi di scaricare la versione a 32 bit, ovvero il file `AccessDatabaseEngine.exe`, e procedere quindi con la sua installazione.

Per quanto riguarda il driver per SQL denominato 'SQL Server' non è necessario fare nulla in quanto questo è parte integrante del sistema operativo. Si tratta del driver più vecchio della sua categoria ma è perfettamente in grado di interfacciarsi con Microsoft SQL Server 2008 R2, che è il software usato da DMG per l'acquisizione e storicizzazione dei dati di processo.

Non è necessario nessun altro software per eseguire correttamente il programma.


### Installazione

La cartella `dist` contiene la cartella `Trasferimento 4.0`, la quale contiene a sua volta l'eseguibile vero e proprio, chiamato `Trasferimento 4.0.exe`, oltre ad una serie di altre cartelle e file di diversa natura necessari al suo corretto funzionamento. Nessuno di questi file deve essere alterato in alcun modo, con l'unica eccezione del file di configurazione denominato `default_parameters.ini`, il cui compito verrà descritto nel dettaglio in seguito.

Per tale ragione si consiglia caldamente di posizionare la cartella `dist` in un posto "sicuro", ovvero dove si ritiene sia più difficile che venga spostata o modificata accidentalmente, e di creare da subito un collegamento all'eseguibile `Trasferimento 4.0.exe` posizionandolo quindi nel desktop o dove si desidera.
In questo modo è possibile avviare in sicurezza l'applicazione. Per quanto riguarda il database Access su cui il programma scriverà di volta in volta i dati di processo, questo deve essere un file ACCDB avente tre tabelle:
1. Alarm
2. Cycle
3. DateProcessed

Le prime due conterranno i dati di processo di interesse ed avranno dunque sostanzialmente la stessa identica struttura delle omonime tabelle in SQL; la terza invece serve a tenere traccia di quali giorni sono già stati processati. La procedura di trasferimento è descritta in dettaglio nella sezione [descrizione logica](Descrizione-logica).

Il file denominato `Database1.accdb` funge da template per quanto riguarda il database di Access, naturalmente non è necessario che venga usata una copia di questo file (che non contiene alcun dato), ma è sufficiente che queste tre tabelle siano presenti con la stessa identica struttura nel file ACCDB che si intende usare per la migrazione dei dati.
Se lo si desidera, si può quindi semplicemente aggiungere tali tabelle in un database preesistente, che può continuare ad essere usato esattamente come prima e che verrà adesso impiegato anche per la migrazione automatica.

Nell'esempio riportato di seguito si è scelto di creare il database da zero, il file denominato `Database1.accdb` andrà quindi copiato (e possibilmente rinominato con un nome più descrittivo) dove si desidera e costituirà dunque il database target a cui il programma punta per trasferire i dati in automatico con cadenza giornaliera.
Vale per tale database la stessa indicazione già fatta per la cartella `dist`, ovvero è conveniente posizionare questo file dove non può essere accidentalmente spostato o modificato (può essere utile creare quindi un collegamento per raggiungerlo più facilmente)

![possibile_installazione](https://user-images.githubusercontent.com/48367624/170239810-f7bcb4c0-e9b4-4ed7-9a7a-9252ca1c92bd.PNG)
*possibile installazione dove il database e la cartella `dist` sono copiati nei Documenti dell'utente, mentre un collegamento all'eseguibile è posizionato nel Desktop*

Per completare l'installazione è necessario editare il file `default_parameters.ini` che è presente in 'dist -> Trasferimento 4.0', tale file contiene infatti 8 parametri (tutti modificabili anche run-time) che regolano il funzionamento di tutto il programma e sono divisi in tre sezioni:
1. SQL_Server
2. Access
3. scheduler

Nella prima sezione troviamo i parametri per la connessione al server SQL:
* `default_server_IP`       : indirizzo IP del server SQL
* `default_server_port`     : porta del server SQL
* `default_UID`             : nome account di accesso del server SQL
* `default_PWD`             : password di accesso del server SQL

Nella seconda sezione troviamo i parametri per la connessione al database Access (locale):
* `default_database_path`   : path assoluto del database ACCDB

Nell'ultima sezione troviamo i parametri dello scheduler, che saranno discussi nel dettaglio nella [prossima sezione](Descrizione-logica):
* `default_interval_minutes`: minuti che intercorrono tra due esecuzioni consecutive di una procedura giornaliera in caso di fallimento di quest'ultima
* `default_trigger_hour`    : ora in cui è programmata la procedura giornaliera (00-23)
* `default_trigger_minutes` : minuto in cui è programmata la procedura giornaliera (00-59)

L'individuazione del path assoluto del file ACCDB, una volta che questo è stato rinominato e spostato nella locazione voluta, è immediata; per quanto concerne al server SQL è invece necessario conoscere l'IP della relativa macchina (che deve ovviamente essere impostato come statico) e le credenziali di accesso SQL, nonché la porta impostata per la comunicazione TCP/IP.

Per ottenere quindi tali informazione, e assicurarsi contestualmente della corretta configurazione del protocollo TCP/IP lato server SQL, è sufficiente aprire l'applicativo 'Sql Server Configuration Manager' sulla relativa macchina, navigare in 'Configurazione di rete SQL Server -> Protocolli per SQLEXPRESS' e verificare che il protocollo TCP/IP sia abilitato e che la porta sia impostata su `1433` (porta di default per SQL Server).

![SQL_server_configurazione](https://user-images.githubusercontent.com/48367624/170247714-76d69fd0-0214-4a15-a31a-dd1a93390150.PNG)
*esempio di configurazione corretta del server SQL*

Va impostato infine l'orario a cui si vuole avviare il trasferimento automatica giornaliero tramite gli ultimi due parametri `default_trigger_hour` e `default_trigger_minutes`, oltre al tempo di attesa per la ripetizione della procedura in caso di fallimento tramite `default_interval_minutes`.

Ecco come si presenta il file INI inizialmente:
~~~
[SQL_Server]
# SQL Server parameters for the connection
default_server_IP = 127.0.0.1
default_server_port = 1433
default_UID = sa
default_PWD = SYSADM

[Access]
# Access file parameters for the connection
default_database_path = C:/Users/Andrea/Documents/Database1.accdb

[scheduler]
# scheduler timings
default_interval_minutes = 1
default_trigger_hour = 16
default_trigger_minutes = 15
~~~

Come sarà meglio chiarito nelle seguenti sezioni, questi parametri sono le impostazioni di default che il programma carica al suo avvio, leggendo il file `default_parameters.ini`, e che possono essere cambiate in ogni momento a run-time tramite l'apposita sezione della GUI.

Si noti che, a differenza della modifica tramite interfaccia grafica, l'editing del file INI non è in alcun modo soggetto a controlli relativi ad eventuali errori di formato, e bisogna porre quindi particolare attenzione durante la sua modifica.
Normalmente comunque si rende necessario modificare questo file di configurazione solo una volta in fase di installazione.
