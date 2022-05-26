### Panoramica

In questa sezione è descritta in modo sintetica la logica del programma sviluppato. Come già anticipato nella prima sezione, `Trasferimento 4.0` è un eseguibile pensato per girare sul server principale dell'azienda, dove è presente il database Access su cui trasferire i dati di processo relativi alla macchina DMG Mori in modo automatico con cadenza giornaliera.

![network_scheme_PNG](https://user-images.githubusercontent.com/48367624/170463372-49c2f8d2-dd44-4bc2-9bf6-55c170ecd3bc.png)

*semplice schema di come il programma interagisce con i due database*

I dati di processo della macchina DMG sono continuamente acquisiti da un PC nella rete locale dell'azienda, in quale li inserisce in un database SQL apposito. Tale PC è quindi un server SQL a cui il programma può eseguire query tramite il protocollo TCP/IP per recuperare i dati interesse.

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Andrea/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Andrea/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</style>
</head>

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


END