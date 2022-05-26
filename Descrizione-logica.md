### Panoramica

In questa sezione è descritta in modo sintetica la logica del programma sviluppato. Come già anticipato nella prima sezione, `Trasferimento 4.0` è un eseguibile pensato per girare sul server principale dell'azienda, dove è presente il database Access su cui trasferire i dati di processo relativi alla macchina DMG Mori in modo automatico con cadenza giornaliera.

![network_scheme_PNG](https://user-images.githubusercontent.com/48367624/170463372-49c2f8d2-dd44-4bc2-9bf6-55c170ecd3bc.png)

*semplice schema di come il programma interagisce con i due database*

I dati di processo della macchina DMG sono continuamente acquisiti da un PC nella rete locale dell'azienda, in quale li inserisce in un database SQL apposito. Tale PC è quindi un server SQL a cui il programma può eseguire query tramite il protocollo TCP/IP per recuperare i dati interesse.

END