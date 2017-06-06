Installare Janox
----------------

Janox è una libreria PHP pensata per servire applicazioni eseguite in un
WEB Server, uno qualunque dei molti supportati da 
[PHP](http://php.net/manual/it/install.php).

Per poter eseguire le applicazioni Janox sarà necessario provvedere un
virtual-host per la runtime, più un virtual-host per ogni applicazione
eseguita.

Il virtual-host della runtime (default `/janox`) espone la cartella
della gerarchia della runtime `janox/jxrnt/htdocs`.

Il virtual-host dell'applicazione espone la cartella della gerarchia
dell'applicazione `<app>/htdocs`, dove `<app>` è la folder principale 
dell'applicazione.

>  Per evitare che gli errori di PHP spezzino l'HTML delle pagine
>  applicative, impostare nel php.ini `error_reporting = E_ALL &
>  ~E_STRICT & ~E_NOTICE` o ad un livello più basso di reporting.

Una volta creati i due virtual-host (e riavviato il WEB Server se
necessario) aprire il browser e navigare all'indirizzo `<domain>/janox`
dove verrà mostrata la pagina principale di login.

