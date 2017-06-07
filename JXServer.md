Janox Mini WEB Server
---------------------

Janox Mini WEB Server è il modo più semplice di eseguire applicazioni
Janox, senza bisogno di una installazione completa di PHP in un WEB
Server.

### Prerequisiti

Per poter eseguire Janox Mini WEB Server servono solo due cose:

 * Un eseguibile PHP: non serve una installazione completa di PHP, ma
   basta un eseguibile reperibile da un qualunque path (anche php-cli o
   php-win) versione 5.4 o superiore. Se non si dispone già di una
   installazione PHP funzionante scaricare PHP dalla pagina di
   [download](http://be2.php.net/downloads.php).

 * Un download del pacchetto Janox versione 2.3.00 o superiore. Se non
   si dispone di una versione recente di Janox scaricare un pacchetto
   dalla pagina di [download](www.janox.it/download) e decomprimerlo in
   una folder a scelta.


### Esecuzione del server

Per eseguire Janox Mini WEB Server basta eseguire, dalla riga di
comando, il file `janox/jxserver.php` tramite un eseguibile PHP 5.4 o
superiore.

Ad esempio in un sistema Unix con PHP installato eseguire:

 `php <path-to>/janox/jxserver.php`

In un sistema Windows, con PHP installato in `c:/Wamp/bin/php` esguire:

 `c:/Wamp/bin/php/php.exe <path-to>/janox/jxserver.php`


### Comandi del server

Janox Mini WEB Server accetta tre comandi, non key-sensitive, che
possono essere passati all'esecuzione dello script, nella forma `php
jxserver.php <command>`.

I comandi accettati sono:

 * `start` (o nessun comando): avvia il server e ritorna le
   impostazioni correnti;

 * `stop`: arresta il server;

 * `check`: ritorna lo stato del server e se il server è attivo ritorna
   le impostazioni correnti del server.

Una volta avviato Janox Mini WEB Server risponderà sull'URL definito
dalle impostazioni di configurazione, come descritto più sotto.


### Configurazione

Janox Mini WEB Server prevede alcuni parametri di configurazione che
possono essere impostati direttamente nello script `jxserver.php`: fare
riferimento alla documentazione interna dello script per maggiori
dettagli.

