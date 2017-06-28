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
      può essere sia assoluto che relativo: se relativo verrà cercato
      nella cartella `[app-root]/data/`.

      Se lasciato a blank, per SQLite, verrà creato il file fisico
      `[app-root]/data/[app-name].db`.


 - #### Utente

   È il nome utente (*user*) richiesto per l'accesso al server.


 - #### Password

   È la password associata all'utente fornito per la connessione al
   server.


 - #### *Chunk size* dei dati

   Il *chunk size* è un parametro che regola la quantità di dati
   scambiati fra il server di database e la runtime Janox.

   Janox utilizza un sistema di paginazione per l'accesso ai dati: il
   *chunk size* definisce il numero dei record recuperati per ogni
   *pagina* di dataset, secondo la formula:

      `chunk-size / record-len`

   Il *chunk size* serve principalmente a limitare l'utilizzo di RAM da
   parte dell'*application server* durante fasi elaborative batch su
   dataset molto ampi.

   Purtroppo è impossibile dire quale sia il corretto valore di *chunk
   size* perché dipende strettamente da molti parametri, variabili da
   installazione ad installazione: RAM disponibile, natura dei
   programmi, numero di sessioni contemporaneamente servite, esigenze
   specifiche (priorità di attività, disponibilità operativa, orari di
   esecuzione, ...), ecc...

   Una corretta determinazione del *data chunk* richiede necessariamente
   un approccio empirico e un raffinamento dei valori sulla base delle
   risposte di sistema.

   Per una indicazione *molto* grossolana, ma che può servire come
   riferimento iniziale per una corretta determinazione del valore di
   sistema, possiamo identificare due valori: il valore di default
   (`65535`) per applicazioni [senza
   validazione](App-properties#validazione) e `2.000.000` per
   applicazioni con [validazione
   obbligatoria](App-properties#validazione).


### Database

I database servono a due scopi principali:

 1. identificare un database fisico di un server piuttosto che un altro;

 2. raggruppare sotto uno stesso database *logico* un gruppo di tabelle
    o di funzionalità.

    Se, ad esempio, gestiamo un gruppo di tabelle di terze parti, che
    non devono essere modificate dall'applicazione Janox, possiamo
    creare un database specifico con il flag "Modifica tabelle" a
    `False` (vedi sotto), anche se poi, queste tabelle, saranno su uno
    stesso database fisico di altre dell'applicazione.

Questi i parametri definibili per i database:

 - #### Nome

   È il nome logico, o *alias*, con cui sarà possibile riferirsi al
   database nella definizione delle [tabelle](App-tables) e nelle
   funzioni che richiedono il nome di un database come parametro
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

   Impostare lo *schema* da utilizzare per il database. Per alcuni
   database, come MSSql, corrisponde al parametro *owner*.

   Per Postgres il default è `public`, per MSSQL è `dbo`. In Oracle lo
   schema di default è impostato al nome dell'[utente](#utente) con cui
   viene effettuata la connessione. In SQLite questo parametro viene
   ignorato.


 - #### *ASP*

   Imposta la modalità di ASP da utilizzare per questo database. Quando
   la modalità ASP è attiva per un database i dati contenuti nelle
   tabelle del db verranno suddivisi in contesti isolati in base al
   codice di ASP (ASP-ID) in uso.

   Questa modalità permette di servire più contesti di dati con una
   stessa installazione di applicazione. Per maggiori dettagli vedere la
   documentazione relativa all'argomento [ASP](ASP).

   La modalità può essere scelta dal combo-box fra questi valori:

    - *Nessuno*

      Nessuna modalità ASP impostata per il database: il contesto dei
      dati delle tabelle contenute nel db sarà unico, indipendentemente
      dall'ASP-ID impostato in sessione.

    - *Colonna*

      Permette di servire più contesti di dati da una stessa tabella.

      Quando una tabella viene creata in un db con questa modalità ASP,
      alla tabella viene aggiunta una colonna, che conterrà, per ogni
      record, il valore di ASP-ID.

      La colonna verrà aggiunta in prima posizione anche in tutte le
      chiavi definite, di modo da mantenere il valore di ASP-ID
      trasparente rispetto ai criteri di univocità definiti in tabella.

      In tutte le query eseguite sulla tabella verrà aggiunto il valore
      di ASP-ID impostato, nelle clausole *WHERE*, nei valori di
      *INSERT*, ecc...


    - *Schema*

      Permette di servire più contesti di dati da uno stesso database,
      differenziando per *schema*.

      Questa modalità è particolarmente utile su database server come
      Postgres o Oracle che non consentono di eseguire *query join* fra
      database diversi.


    - *Database*

      Permette di servire più contesti di dati da database diversi.

      Questa modalità è particolarmente indicata per database server
      come MSSql o MySql, che consentono di utilizzare più database in
      una stessa connessione.


 - #### Modifica tabelle

   Questo flag permette di indicare alla runtime Janox se deve
   provvedere a gestire le tabelle definite sul db o se deve usarle
   senza apportarvi modifiche.

   Quando una tabella è definita su un database con flag "modifica
   tabelle" la runtime provvede a creare la tabella (se non esiste),
   alterarne la struttura per tenerla allineata a quella definita in
   [repository](App-tables), attivare e disattivare le chiavi esterne
   (*foreign-keys*), attivare e disattivare gli indici ed eseguire la
   drop
   (se richiesto).

   Quando, invece, una tabella è definita su un database con flag
   "modifica tabelle" a `False`, allora ogni azione di modifica è
   inibita per la tabella.

   È particolarmente utile mantenere questo flag a `False` per gestire
   gruppi di tabelle di terze parti, a cui non si vuole, o non si può,
   apportare modifiche di alcun tipo.
