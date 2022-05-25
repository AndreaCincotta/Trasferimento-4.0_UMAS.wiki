### Log file

Durante la sua esecuzione, il programma scrive continuamente un file di log chiamato `api.log` situato nella cartella `dist\Trasferimento 4.0\logs` che tiene traccia dell'attività svolta.

Un esempio di parte del suo contenuto è:

~~~
[2022-05-25 16:48:00] INFO [api_logger:58] +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
[2022-05-25 16:48:00] INFO [api_logger:24] Begin Access day check function..
[2022-05-25 16:48:00] ERROR [api_logger:53] WARNING: pyodbc exception thrown while trying to connect to Access:
[2022-05-25 16:48:00] ERROR [api_logger:54] ('HY000', '[HY000] [Microsoft][Driver ODBC Microsoft Access] Impossibile trovare il file "(sconosciuto)". (-1811) (SQLDriverConnect); [HY000] [Microsoft][Driver ODBC Microsoft Access] Impossibile trovare il file "(sconosciuto)". (-1811)')
[2022-05-25 16:48:00] ERROR [api_logger:56] args list of the pyodbc exception (total number: 2):
[2022-05-25 16:48:00] ERROR [api_logger:59] arg 1: HY000
[2022-05-25 16:48:00] ERROR [api_logger:59] arg 2: [HY000] [Microsoft][Driver ODBC Microsoft Access] Impossibile trovare il file "(sconosciuto)". (-1811) (SQLDriverConnect); [HY000] [Microsoft][Driver ODBC Microsoft Access] Impossibile trovare il file "(sconosciuto)". (-1811)
[2022-05-25 16:48:00] INFO [api_logger:105] End of Access day check function
[2022-05-25 16:48:00] ERROR [api_logger:180] Procedure FAILED for day 24/5/2022, report: 
 Failed to read the log table in Access
[2022-05-25 16:48:00] WARNING [api_logger:185] Procedure for day 24/5/2022 will be tried again in 1 minutes..
[2022-05-25 16:48:00] INFO [api_logger:195] +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
[2022-05-25 16:49:00] INFO [api_logger:58] +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
[2022-05-25 16:49:00] INFO [api_logger:24] Begin Access day check function..
[2022-05-25 16:49:00] INFO [api_logger:48] Connection to Access established..
[2022-05-25 16:49:00] WARNING [api_logger:80] The day 2022-5-24 is already present in the table DateProcessed
[2022-05-25 16:49:00] INFO [api_logger:105] End of Access day check function
[2022-05-25 16:49:00] WARNING [api_logger:68] Procedure NOT NEEDED for day 24/5/2022, this date has already been processed
[2022-05-25 16:49:00] INFO [api_logger:74] +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
~~~

In questo caso possiamo osservare come la procedura automatica sia fallita alle 16:48 del 25/05/2022 a causa di un errore nella connessione al database Access, mentre 1 minuto dopo è stata riprovata in automatico ed è andata a buon fine.
Le righe del tipo:
~~~
[2022-05-25 16:48:00] INFO [api_logger:58] +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
~~~
separano le esecuzioni delle varie procedure che si susseguono, rendendo più chiaro il flusso degli eventi.

Si può notare come in ogni linea, oltre al timestamp, è presente un'indicazione relativa alla severità dell'evento. Durante il normale funzionamento ci si aspetta di trovare solo righe di tipo INFO, mentre la presenza di righe di tipo WARNING indica possibili anomalie, mentre le righe di tipo ERROR indica un fallimento vero e proprio della procedura durante una delle sue fasi.

Nel caso si riscontrino problemi, che vengono riportati in prima battuta nel pannello di controllo dell'applicazione, il primo passo è quindi la lettura di `api.log` per stabilire cosa non abbia funzionato ed adottare di conseguenza le opportune contromisure.


### Un possibile problema noto

È possibile incappare nell'errore del tipo:

`[Microsoft][ODBC Microsoft Access Driver]General error Unable to open registry key Temporary (volatile)...`

che è dovuto generalmente dalla mancanza di un appropriato permesso per una chiave nel registro di sistema. La soluzione è semplice ed è visionabile, con la relativa spiegazione, ai seguenti link:
* [link 1](http://support.sas.com/kb/40/228.html)
* [link 2](https://stackoverflow.com/questions/26244425/general-error-unable-to-open-registry-key-temporary-volatile-from-access)

Per quanto è stato provato, non si tratta di un problema che appare ciclicamente, dunque, se presente, sarà evidente subito alla prima prova e si potrà quindi risolvere con facilità ed in modo definitivo.