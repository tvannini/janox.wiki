Migrazione da o2Generator a Janox Open Builder
----------------------------------------------

Per chi abbia precedentemente utilizzato la vecchia interfaccia di
sviluppo o2Generator e voglia passare a JXOB, ecco poche semplici
indicazioni per aprire i progetti già in sviluppo:

 - cancellare le directory `__source__` presenti nel progetto, sia sotto
   `[app-root]/prgs/` che nelle directory dei singoli sviluppatori
   presenti in `prgs`: le cartelle `__source__` verranno ricreate da
   JXOB secondo il nuovo formato;

 - cancellare eventuali file `.CDS` presenti in `[app-root]/prgs/`:
   questi non verranno ricreati, perché JXOB creerà i nuovi file `.CDS`
   solo nelle cartelle `__source__`.

### Prima esecuzione di JXOB

Alla prima esecuzione di JXOB sarà possibile utilizzare le vecchie
impostazioni del Generator: copiare il vecchio file `o2generator.ini`
nella cartella dove è presente l'eseguibile di JXOB (`jxob.exe`) e
rimuovere, se presente, il file `jxob.ini`.

In questo modo JXOB leggerà la configurazione da `o2generator.ini`,
ricavandone le impostazioni comuni. Nuove e vecchie opzioni saranno
editabili dall'apposita interfaccia di
[impostazioni](JXOB-settings#impostazione-delle-preferenze).

Alla chiusura di JXOB le impostazioni verranno salvate nel nuovo file
`jxob.ini`, che d'ora in poi sarà utilizzato per le prossime aperture di
JXOB.

