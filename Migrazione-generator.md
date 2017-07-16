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


### Cosa c'è di nuovo

Modifiche e correzioni sono state necessariamente limitate al
miglioramento delle funzionalità esistenti, senza introdurre
discontinuità rispetto alle sintassi in uso, in modo da poter 
garantire per la release 2.3.00 un periodo di utilizzo parallelo
e interscambiabile delle due interfacce di sviluppo. Ma, anche 
con questo limite, è stato possibile ottenere alcune buone cose.

Ecco alcuni esempi:

 - Adesso l'`F10`, il *cross reference*, è presente praticamente su
   tutti gli elementi, sia dei vari repository che di programma. In
   pratica sono state cablate tutte le ricerche (applicabili ad
   elementi) presenti nelle funzionalità dell'*Inspector*.

   Dalla lista di result dell'`F10` è possibile eseguire il *jump*
   automatico direttamente all'elemento selezionato, mentre la finestra
   di result resta disponibile.


 - L'editor GUI è stato completamente reingegnerizzato: il modello open
   MDI è stato abbandonato in favore di un'unica form, più compatta e
   gestibile.

   L'editor GUI è stato corredato di nuove funzioni per la selezione e
   il rintracciamento dei controlli, in particolare un elenco per
   controlli (tree di struttura) ed uno per campo/variabile collegato.


 - In alcuni casi le interfacce mostravano elementi fuori contesto.
   Abbiamo cercato di rendere ogni interfaccia coerente con il contesto
   corrente, in modo da eliminare le potenziali "azioni sbagliate" dello
   sviluppatore.


 - Similmente alle interfacce abbiamo cercato di rendere coerenti anche
   i contesti di menu (quelli di edit, quelli di check, ecc...). Adesso
   dovrebbero essere abilitate solo le funzioni coerenti con le varie
   situazioni ed ogni funzionalità esposta dovrebbe essere operativa.


 - L'interfaccia per il passaggio dei parametri è stata ridisegnata in
   forma di grid precompilata: i parametri intermedi devono ancora
   essere passati a `NULL` (o a default), ma, a questo scopo, è stata
   introdotta una funzionalità di supporto.


 - L'`F5` dagli script adesso ha un nuovo tab, con l'elenco delle
   funzioni Janox e la relativa documentazione integrata. Quando sarà
   perfezionata questa funzionalità sostituirà i due tab relativi e alle
   *view* e all'*application*.


 - Abbiamo riscritto l'editor dei menu di applicazione: adesso dovrebbe
   essere più utilizzabile e, in particolare, dovrebbero essere risolti
   i problemi di spostamento con *drag&drop*.


 - Abbiamo modificato il look delle istruzioni nelle azioni, rendendo le
   descrizioni più compatte, cercando di valorizzare il *colpo
   d'occhio*. In particolare vedrete il look della *execute-action*,
   estremamente semplificato.


 - Abbiamo corretto le funzionalità relative alla creazione di un nuovo
   progetto.


 - Adesso tutti i file di sviluppo vengono creati sotto le cartelle
   `__source__` e non ci saranno più `.CDS` sparsi per le cartelle
   dell'applicazione. Quindi cancellando le cartelle `__source__` sarete
   sicuri di cancellare tutti i file aggiunti dall'interfaccia di
   sviluppo.


 - Il nuovo JXOB, la prima volta, in assenza del proprio `jxob.ini`,
   legge i parametri da `o2generator.ini`. I parametri, vecchi e nuovi,
   saranno editabili dall'interfaccia di *Edit Settings* (ridisegnata) e
   verranno salvati in `jxob.ini` (vedi
   [sopra](#prima-esecuzione-di-jxob))


 - Pur partendo dallo stesso sorgente applicativo del vecchio Generator,
   nel nuovo JXOB sono stati apportati numerosi *bug-fixes*.

Comincia ad usare il nuovo [Janox Open Builder](JXOB) adesso!
