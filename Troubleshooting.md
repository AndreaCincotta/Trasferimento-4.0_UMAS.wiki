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

In questo caso possiamo osservare come procedura automatica sia fallita


END