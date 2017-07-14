Janox Open Builder
------------------

Janox Open Builder, in breve JXOB, è l'interfaccia di sviluppo dedicata
alla produzione di progetti in architettura Janox.

JXOB viene distribuito come compilato all'interno del pacchetto Janox in
[download](www.janox.it/download.html), ma i sorgenti Delphi7 sono
disponibili [qui](/tvannini/JXOB).

> Attenzione: se hai progetti sviluppati in Janox con versioni precedenti
> alla 2.3.00, allora potrebbe interessarti la documentazione relativa
> alla [migrazione da o2Generator a JXOB](Migrazione-generator).

JXOB è un eseguibile Windows, ma su piattaforme Linux può essere
eseguito tramite Wine, con piene funzionalità.

Per aprire Janox Open Builder eseguire il file `janox/bin/jxob.exe` (per
Linux `wine janox/bin/jxob.exe`).

### Login

Una volta avviato JXOB mostrerà questa interfaccia di login:

![Login](img/jxob/login.png)

Inserire nel campo il nome del proprio sviluppatore: per i dettagli
vedere l'argomento [sviluppo](sviluppo).

Dopo aver premuto il pulsante "Start", l'interfaccia mostrerà nella
status-bar, in basso a destra, il nome dello sviluppatore con cui è
stato effettuato il login:

![Status right](img/jxob/status-right.png)

### Funzionalità di base

Dopo aver effettuato il login, dalla pagina mostrata e tramite i menu in
barra (in alto) sarà possibile accedere a queste funzionalità di JXOB:

 - [configurare l'interfaccia di sviluppo](JXOB-settings)
 - [creare un nuovo progetto](New-project)
 - [aprire un progetto esistente](Open-project)
 - [riaprire un progetto recente](Recents)

### Applicazione

Una volta aperto un progetto recente o creatone uno nuovo, JXOB mostrerà
nella status-bar, in basso a sinistra, il nome e il path
dell'applicazione in sviluppo:

![Status left](img/jxob/status-left.png)

Inoltre JXOB mostrerà il menu principale ad albero, tramite il quale
sarà possibile accedere alla configurazione dei repository e alle
funzionalità dell'applicazione:

![Main menu](img/jxob/app-tree.png)

> Attenzione: prima di poter procedere al dettaglio delle funzionalità
> di una applicazione è necessario aver consultato la documentazione
> relativa allo [sviluppo](Sviluppo) ed in particolare ai criteri di
> [sviluppo concorrente](CVS) in Jnoax.

Vediamo il dettaglio del menu ad albero:

 * ![App](/tvannini/jxob/blob/master/interface_imgs/app.bmp)
   Impostazioni generali dell'applicazione:
    - ![AppProperties](/tvannini/jxob/blob/master/interface_imgs/properties.bmp)
      [proprietà dell'applicazione](App-properties)
    - ![Models](/tvannini/jxob/blob/master/interface_imgs/datatypes.bmp)
      [repository dei modelli di dati](App-data-models)
    - ![Variables](/tvannini/jxob/blob/master/interface_imgs/variables.bmp)
      [repository delle variabili di applicazione](App-variables)
    - ![Menus](/tvannini/jxob/blob/master/interface_imgs/menu.bmp)
      [repository dei menu](App-menus)
 * ![Connectivity](/tvannini/jxob/blob/master/interface_imgs/connectivity.bmp)
   Connettività:
    - ![Databases](/tvannini/jxob/blob/master/interface_imgs/db.bmp)
      [repository dei server e dei database](App-databases)
    - ![Tables](/tvannini/jxob/blob/master/interface_imgs/tables.bmp)
      [repository delle tabelle](App-tables)
 * ![Prgs](/tvannini/jxob/blob/master/interface_imgs/prgs.bmp)
   [Programmi:](App-programs)
