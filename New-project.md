Creare un nuovo progetto Janox
------------------------------

Dalla barra dei menu (in alto), "File" > "New project" permettere di
accedere all'interfaccia di creazione di un nuovo progetto.

![New project](img/jxob/app-new.png)

Per creare un nuovo progetto inserire:

 - *Application name*: Nome del nuovo progetto (stringa ASCII senza
   spazi).

 - *Janox runtime folder*: folder in cui si trova il file di runtime
   `jxrnt.php` da utilizzare per questa applicazione: se non impostato
   verrà usata la runtime Janox in uso per il JXOB, vedi [impostazioni
   JXOB](JXOB-settings#impostazione-delle-preferenze).

 - *Application root directory*: path alla directory principale della
   nuova applicazione: la directory deve esistere.

   Ad esempio, impostando per l'applicazione `myapp` la *Root directory*
   a `janox/projects/myapp`, verrà creato il main file dell'applicazione
   `janox/projects/myapp/htdocs/myapp.php` (vedi il dettaglio della
   [cartella di applicazione](App-struttura)).

Premendo il pulsante "Generate" la nuova applicazione verrà creata nella
cartella indicata come *Root directory* ed aperta in sviluppo in
[JXOB](JXOB#applicazione).
