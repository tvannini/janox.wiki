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
   ([o2dbs_execute()](http://www.janox.it/doc/reference/o2dbs_execute.html),
   [o2dbs_query()](http://www.janox.it/doc/reference/o2dbs_query.html),
   [o2dbs_commit()](http://www.janox.it/doc/reference/o2dbs_commit.html),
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
   
   Il *chunk size* è un parametro che regola la quantità di dati scambiati
   fra il server di database e la runtime Janox.

   Janox utilizza un sistema di paginazione per l'accesso ai dati: il *chunk
   size* definisce il numero dei record recuperati per ogni *pagina* di
   dataset, secondo la formula:

      chunk-size / record-len

   Il *chunk size* serve principalmente a limitare l'utilizzo di RAM da parte
   dell'*application server* durante fasi elaborative batch su dataset molto
   ampi.

   Purtroppo è impossibile dire quale sia il corretto valore di *chunk size*
   perché dipende strettamente da molti parametri, variabili da installazione 
   ad installazione: RAM disponibile, natura dei programmi, numero di sessioni 
   contemporaneamente servite, esigenze specifiche (priorità di attività,
   disponibilità operativa, orari di esecuzione, ...), ecc...

   Una corretta determinazione del *data chunk* richiede necessariamente un 
   approccio empirico e un raffinamento dei valori sulla base delle risposte
   di sistema.

   Per una indicazione *molto* grossolana, ma che può servire come riferimento 
   iniziale per una corretta determinazione del valore di sistema, possiamo
   identificare due valori: il valore di default (`65535`) per applicazioni 
   [senza validazione](App-properties#validazione) e `2.000.000` per applicazioni
   con [validazione obbligatoria](App-properties#validazione).

   
### Database

I database servono a due scopi principali:

 1. identificare un database fisico di un server piuttosto che un altro;

 2. raggruppare sotto uno stesso database *logico* un gruppo di tabelle o di
    funzionalità.

    Se, ad esempio, gestiamo un gruppo di tabelle di terze parti, che non devono 
    essere modificate dall'applicazione Janox, possiamo creare un database specifico
    con il flag "Modifica tabelle" a `False` (vedi sotto), anche se poi, queste 
    tabelle, saranno su uno stesso database fisico di altre dell'applicazione.

Questi i parametri definibili per i database:

 - #### Nome

   È il nome logico, o *alias*, con cui sarà possibile riferirsi al
   database nella definizione delle [tabelle](App-tables) e
   nelle funzioni che richiedono il nome di un database come parametro
   ([o2db_engine()](http://www.janox.it/doc/reference/o2db_engine.html),
   [o2db_tables()](http://www.janox.it/doc/reference/o2db_tables.html),
   [o2db_fkeys_seton()](http://www.janox.it/doc/reference/o2db_fkeys_seton.html),
   ecc...).


 - #### Server

   È il nome logico, o *alias*, di uno dei [server](#server) definiti. 
   Premere F5 per scegliere dall'elenco.


 - #### Nome fisico

   È il nome fisico del database sul server. Per alcuni *engine*, come 
   *Postgres*, deve coincidere con il `dbname` indicato in stringa di 
   connessione ([*host*](#nome-fisico)).

 - #### Schema

 - #### *ASP*

 - #### Modifica tabelle

