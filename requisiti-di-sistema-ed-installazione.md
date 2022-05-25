### Requisiti di sistema

Trasferimento 4.0 è un eseguibile a 32 bit sviluppato e testato per Windows 10. Il suo utilizzo su versioni differenti di Windows, sebbene tecnicamente possibile senza il bisogno di particolari modifiche, non è stato verificato.

Questo software utilizza i seguenti driver ODBC a 32 bit di Windows per interfacciarsi con il server SQL ed Access:
* SQL Server
* Microsoft Access Driver (*.mdb, *.accdb)

I driver presenti nel sistema possono essere visionati in dettaglio tramite il pannello di controllo andando su 'Pannello di controllo -> Sistema e sicurezza -> Strumenti di amministrazione -> ODBC Data Sources (32-bit)'

![driver_ODBC_esempio](https://user-images.githubusercontent.com/48367624/170220462-4a321f7f-019c-4d15-a61b-cc9d5140d2e2.PNG)
*esempio di driver per Access presenti*

Nel caso in cui il driver per Access dovesse mancare sarà necessario procedere alla sua installazione, il relativo download è disponibile tramite il sito ufficiale di Microsoft al seguente [link](https://www.microsoft.com/it-it/download/details.aspx?id=13255).
Assicurarsi di scaricare la versione a 32 bit, ovvero il file 'AccessDatabaseEngine.exe'

Per quanto riguarda il driver per SQL denominato 'SQL Server' non è necessario fare nulla in quanto questo è parte integrante del sistema operativo. Si tratta del driver più vecchio della sua categoria ma è perfettamente in grado di interfacciarsi con Microsoft SQL Server 2008 R2, che è il software usato da DMG per l'acquisizione e storicizzazione dei dati di processo.