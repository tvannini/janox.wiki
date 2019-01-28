Login ad applicazioni Janox
---------------------------

Per eseguire il login ad una applicazione Janox basta navigare
all'indirizzo della pagina principale dell'applicazione, passando una
serie di parametri, descritti sotto.

Prendiamo ad esempio l'applicazione Demo, mappata sull'alias `/jxdemo`.
La pagina principale dell'applicazione sarà richiamabile all'indirizzo
`<domain>/jxdemo/jxdemo.php`.

Per richiedere un nuovo acceso ad una applicazione Janox sarà necessario 
passare il parametro `user` (vedi [sotto](#parametri)). Senza questo
parametro Janox tenterà di connettersi ad una sessione applicativa già
istanziata e validata e, in assenza, ritornerà un "login error". Quindi
il parametro `user` sarà necessario al login anche per applicazioni che
non richiedono credenziali di validazione, per poter avviare una nuova
sessione utente.


### Tipologie di accesso

Janox prevede tre diverse modalità di accedere ad una applicazione. La
tipologia di accesso effettuato verrà determinata dai
[parametri](#parametri) passati alla pagina di login.

Le tre modalità di accesso sono:

 - #### Accesso standard

   Quando si effettua il login tramite un nome utente registrato
   (applicazioni con validazione o validazione mista) o con utente
   `default` (applicazioni senza validazione) si accede ad una sessione
   standard di esecuzione (per ulteriori dettagli vedere l'argomento
   [validazione](Validazione)).

   L'utente, in oltre, può essere collegato ad un'area specifica in un
   contesto ASP e quindi limitato automaticamente ad un sottoinsieme dei 
   dati, in base al proprio ASP-ID (Per i dettagli vedi [ASP -
   Application Service Provider](asp)).

   L'utente validato sarà utilizzato per tutte le attività, nei limiti
   dei [ruoli e diritti](granting) assegnati all'utente e delle
   profilazioni impostate per il suo ruolo. All'utente saranno
   disponibili solo le risorse esposte dall'applicazione e, se non
   esplicitamente indicato, non avrà accesso a funzionalità al di fuori
   di quelle strettamente applicative.


 - #### Accesso di amministrazione

   Per ogni applicazione viene automaticamente creata una figura di
   amministrazione. L'accesso come amministratore si ottiene effettuando 
   il login col nome utente `root`. L'utente `root` viene inizialmente 
   creato senza password ma sarà possibile impostarne una al primo
   accesso o ad ogni successivo accesso di amministrazione.

   L'utente `root` ha per definizione tutti i [ruoli](granting) e tutti
   i [diritti](granting) definiti e quindi avrà accesso a tutte le
   funzionalità applicative. In un contesto ASP l'utente `root` non è
   limitato ad un singolo ASP-ID, ma può impostare a piacimento quello
   che vuole fra gli ASP-ID definiti, oltre ad avere accesso a
   funzionalità di amministrazione trasversali alle varie aree ASP.

   L'utente `root` di amministrazione potrà accedere ad una serie di
   funzionalità di alto livello, accessibili tramite il tasto destro del 
   mouse, sotto la voce "Administrator" (vedi
   [amministrazione](Amministrazione) delle applicazioni Janox).


 - #### Accesso di sviluppo

   Per accedere ad una sessione di sviluppo sarà necessario fornire al
   login, oltre alle credenziali relative ad utente e password, anche il 
   nome ed eventualmente la password di uno sviluppatore abilitato (vedi 
   [sotto](#parametri)).

   Per abilitare uno sviluppatore in una piattaforma occorre aggiungerlo 
   nel file `janox/jxrnt/developers` dove è possibile anche assegnargli
   una password, comunemente detta "key", per distinguerla dalla
   password dell'utente.

   Il file `developers` accetta la definizione di sviluppatori con
   questa sintassi:

   ```php
   o2def::developer("developer", "key");
   ```

   dove `developer` è il nome del nuovo sviluppatore e `key` è la
   password assegnata, in chiaro o in formato MD5. Se non si vuole
   assegnare alcuna password allo sviluppatore è possibile omettere il
   parametro `key`.

   Di default, per ragioni di sicurezza, il file `developers` non viene
   fornito con la runtime ma ne viene fornito il modello
   `devolpers.std`. Per abilitare il file sarà necessario rimuovere
   l'estensione `.std`. Di default il file di modello contiene la
   definizione dello sviluppatore `superuser` senza password.

   Accedendo come sviluppatore, indipendentemente dalle credenziali
   utente utilizzate, sarà possibile accedere sempre a tutte le
   funzionalità di amministrazione dell'utente `root`, oltre ad una
   serie di funzionalità specifiche dedicate allo sviluppo, sempre dal
   tasto destro del mouse, sotto il menu con il nome dello sviluppatore. 
   In un contesto di sviluppo concorrente, lo sviluppatore potrà
   accedere alla propria versione delle risorse in check.

   Per ulteriori dettagli sulle attività dello sviluppatore vedi
   l'argomento [sviluppo](sviluppo).


### Parametri

La pagina principale dell'applicazione prevede il passaggio di una serie 
di parametri. Il modo più semplice di comporre l'URL dell'applicazione
con i relativi parametri è quello di utilizzare la pagina di login della 
runtime Janox (vedi sotto) o di allestire una pagina di login dedicata,
generabile anche in automatico dall'applicazione, tramite la funzione
"Create login page" del context menu (click sul tasto destro del mouse).

La pagina principale dell'applicazione accetta questi parametri:

 * `user`: Indica il nome utente richiesto per il login (vedi
   l'argomento [validazione](validazione)). Nel caso che l'applicazione
   non richieda credenziali di accesso il parametro `user` può essere
   passato a qualunque valore (compreso blank), ma dovrà comunque essere 
   presente per poter effettuare il login.

 * `password`: Indica la password di autenticazione per l'utente
   indicato come `user`. La password dell'utente può essere fornita sia
   in chiaro che in formato MD5 (Vedi l'argomento
   [validazione](validazione)). Se l'utente non prevede una password
   questo parametro può essere omesso.

 * `developer`: Serve ad indicare il nome dello sviluppatore, per
   attivare una sessione di sviluppo. Il nome del developer fornito deve 
   essere uno di quelli attivati in runtime tramite il file
   `jxrnt/devopers` (vedi [sopra](#accesso-di-sviluppo)).

 * `key`: Fornisce la password dello sviluppatore indicato tramite il
   parametro `developer`. La password deve coincidere, testualmente o
   come MD5, a quella associata allo sviluppatore nel file
   `jxrnt/devopers` (vedi l'argomento [sviluppo](sviluppo)). Se lo
   sviluppatore non ha alcuna password associata allora questo parametro 
   può essere omesso.


### Esempi

Vediamo qualche esempio di URL per il login ai vari casi applicativi.
Per gli esempi useremo l'applicazione "myapp" mappata sull'alias
`myapp`.

Login ad una applicazione senza richiesta di credenziali:

 `<domain>/myapp/myapp.php?user`

Login ad una applicazione con richiesta di credenziali. Con password in
chiaro:

 `<domain>/myapp/myapp.php?user=myname&password=mysecret`

o con password in formato MD5:

 `<domain>/myapp/myapp.php?user=myname&password=06c219e5bc8378f3a8a3f83b4b7e4649`

Login ad una applicazione con richiesta di credenziali ed apertura di
una sessione di sviluppo per il developer autorizzato "supervisor":

 `<domain>/myapp/myapp.php?user=myname&password=06c219e5bc8378f3a8a3f83b4b7e4649&developer=superuser&key=09348c20a019be0318387c08df7a783d`

oppure, se lo sviluppatore non richiede una password:

 `<domain>/myapp/myapp.php?user=myname&password=06c219e5bc8378f3a8a3f83b4b7e4649&developer=superuser`


### Pagina di login Janox

Il modo più semplice, durante le sessioni di sviluppo, di accedere alle
applicazioni Janox registrate (vedi l'argomento
[installazione](installazione)) è quello di utilizzare la pagina di
login fornita dalla runtime.

Per accedere alla pagina di login aprire il browser e navigare
all'indirizzo `<domain>/janox` dove `/janox` è l'alias assegnato alla
WEB root della runtime (`janox/jxrnt/htdocs`).

La pagina di login permette di registrare più applicazioni, memorizzando 
per ognuna tutte le informazioni necessarie. Una volta registrata
un'applicazione sarà selezionabile da un elenco di applicazioni
disponibili, senza dover ogni volta reinserire i vari parametri.

Per registrare un'applicazione sulla pagina di login premere il bottone
"Register" e fornire il nome dell'applicazione. Il nome
dell'applicazione è il nome del main file PHP
`<app>/htdocs/<app-name>.php`.

Una volta registrata l'applicazione si potranno fornire i successivi
parametri, a cominciare dall'alias dell'applicazione, che servirà a
comporre l'URL della main page (vedi l'argomento
[installazione](installazione)).

Oltre ai parametri descritti sopra sarà possibile indicare queste
opzioni:

 * "Clear password" nella sezione "Credentials": serve a forzare il
   passaggio in chiaro (non MD5) della password utente, per le 
   validazioni di tipo LDAP (vedi l'argomento 
   [validazione](Validazione));

 * "DB log" nella sezione "Development": serve ad iniziare una sessione
   di sviluppo con il database tracing delle query attivo (vedi la 
   documentazione relativa alla funzione 
   [o2sqltrace()](http://www.janox.it/doc/reference/o2sqltrace.html) e 
   l'argomento [console di sviluppo](Console-sviluppo#sql-trace)).

Ad ogni login verranno memorizzate le informazioni impostate per
l'applicazione corrente.
