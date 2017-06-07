Login ad applicazioni Janox
---------------------------

Per eseguire il login ad una applicazione Janox basta navigare
all'indirizzo della pagina principale dell'applicazione, passando una
serie di parametri, descritti sotto.

Prendiamo ad esempio l'applicazione Demo, mappata sull'alias `/jxdoc`.
La pagina principale dell'applicazione sarà richiamabile all'indirizzo
`<domain>/jxdemo/jxdemo.php`.

Per richiedere un nuovo acceso ad una applicazione Janox sarà necessario 
passare il parametro `user` (vedi sotto). Senza questo parametro Janox
tenterà di connettersi ad una sessione applicativa già istanziata e
validata e, in assenza, ritornerà un "login error". Quindi il parametro
`user` sarà necessario al login anche per applicazioni che non
richiedono credenziali di validazione, per poter richiedere una nuova
sessione utente.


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
   `jxrnt/devopers` (vedi l'argomento [sviluppo](sviluppo)).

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
   passaggio in chiaro (non MD5) della password utente.

 * "DB log" nella sezione "Development": serve ad iniziare una sessione
   di sviluppo con il database tracing delle query attivo.

Ad ogni login verranno memorizzate le informazioni impostate per 
l'applicazione corrente.