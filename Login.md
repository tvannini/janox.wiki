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
tenterà di connettersi ad una sessione applicativa già istanziata e, in
assenza, ritornerà un "login error". Quindi il parametro `user` sarà
necessario al login anche per applicazioni che non richiedono
credenziali di validazione.


### Parametri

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

