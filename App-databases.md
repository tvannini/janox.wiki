Base dati dell'applicazione
---------------------------

Selezionando dal menu ad albero del progetto la pagina

 - ![App](/tvannini/jxob/blob/master/interface_imgs/app.bmp)
   Applications
    - ![Database](/tvannini/jxob/blob/master/interface_imgs/db.bmp)
      Server e database

l'interfaccia mostrerà i repository di server e database:

![Databases](img/jxob/app-dbs.png)

Tramite questa pagina è possibile definire i server e i database
dell'applicazione.


### Server

I server sono le singole istanze di DB-engine disponibili per
l'applicazione. Questi i parametri definibili per i server:

 - #### Nome

   È il nome logico, o *alias*, con cui sarà possibile riferirsi al
   server nella definizione dei database (vedi [sotto](#Database)) e
   nelle funzioni che richiedono il nome di un server come parametro
   ([o2db_engine()](http://www.janox.it/doc/reference/o2db_engine.html),
   [o2db_tables()](http://www.janox.it/doc/reference/o2db_tables.html),
   [o2db_fkeys_seton()](http://www.janox.it/doc/reference/o2db_fkeys_seton.html),
   ecc...).

 - #### Engine

   È il tipo di engine del server. Premere F5 per scegliere uno degli
   engine disponibili, fra:

    - *AS400*
    - *Oracle*
    - *Postgres*
    - *MSSql*
    - *MySql*
    - *SQLite3*


 - #### Nome fisico

   È il nome dell'istanza del server o il parametro *host* come appare
   nella stringa di connessione per il database specifico:

    - *Postgres*

      Inserire una stringa nella forma `host=127.0.0.1 dbname=mydb
      port=5432`.

    - *MSSql*

      Inserire il nome dell'istanza di MSSql a cui ci si vuole
      connettere, del tipo `localhost\MYISTANCE`.

    - *MySql*

      Inserire il nome del server o l'indirizzo IP dell'*host*.

    - *SQLite3*

      Indica il nome fisico del file `[nome-file].db`. Il nome del file
      può essere sia ssoluto che relativo: se relativo verrà cercato
      nella cartella `[app-root]/data/`.

      Se lasciato a blank, per SQLite, verrà creato il file fisico
      `[app-root]/data/[app-name].db`.


 - #### Utente

   È il nome utente (*user*) richiesto per l'accesso al server.


 - #### Password

   È la password associata all'utente fornito per la connessione al 
   server.

 - #### *Chunk size* dei dati