Struttura della cartella di runtime Janox
-----------------------------------------

 - [`jxrnt/`](/tvannini/jxrnt)
    - [`data/`](/tvannini/jxrnt/tree/master/data) 
      Cartella delle persistenze di sistema (SQLite)
    - [`doc/`](/tvannini/jxrnt/tree/master/doc) 
      root di JXDocumentor, integrazione per documentare le applicazioni Janox
    - [`htdocs/`](/tvannini/jxrnt/tree/master/htdocs) 
      WEB root della runtime Janox
       - [`css/`](/tvannini/jxrnt/tree/master/htdocs/css) 
         Cartella dei temi distribuiti in runtime
       - [`doc/`](/tvannini/jxrnt/tree/master/htdocs/doc) 
         Documentazione: reference delle funzioni
       - [`img/`](/tvannini/jxrnt/tree/master/htdocs/img) 
         Cartella delle immagini utilizzate in runtime
       - [`index/`](/tvannini/jxrnt/tree/master/htdocs/index) 
         JS, temi e immagini utilizzati dalla main page
       - [`js/`](/tvannini/jxrnt/tree/master/htdocs/js) 
         Cartella dei JavaScript Janox 
          - [`dev.js`](/tvannini/jxrnt/blob/master/htdocs/js/dev.js) 
            JavaScript per il controllo delle sessioni di sviluppo
          - [`env_[built-date].js`](/tvannini/jxrnt/blob/master/htdocs/js/env.js) :lock: 
            JavaScript del client Janox
       - `trn/` Transient folder, per la pubblicazione di file _transitori_
       - [`index.html`](/tvannini/jxrnt/blob/master/htdocs/index.html) 
         Main page della runtime (vedi [pagina di login](login#pagina-di-login-janox))
       - [`jxf.php`](/tvannini/jxrnt/blob/master/htdocs/jxf.php) :lock: 
         End point per le request di risorse in modalità _streaming_
       - [`jxr.php`](/tvannini/jxrnt/blob/master/htdocs/jxr.php) :lock: 
         End point per le request AJAX del client Janox
    - [`lib/`](/tvannini/jxrnt/tree/master/lib) Cartella dei moduli di runtime 
       - [`dbms/`](/tvannini/jxrnt/tree/master/lib/dbms) Cartella dei  gateway di connettività
          - [`jxdb_[dbms].inc`](/tvannini/jxrnt/blob/master/lib/dbms/jxdb_postgres.inc) :lock: 
            Gateway di connettività specifico per DBMS
       - [`prgs/`](/tvannini/jxrnt/tree/master/lib/prgs) Cartella dei programmi di sistema
       - [`jxapp.inc`](/tvannini/jxrnt/blob/master/lib/jxapp.inc) :lock: 
         Modulo: classi relative al contesto Applicazione
       - [`jxcore.inc`](/tvannini/jxrnt/blob/master/lib/jxcore.inc) :lock: 
         Modulo: classi relative al contesto Runtime
       - [`jxenv.inc`](/tvannini/jxrnt/blob/master/lib/jxenv.inc) :lock: 
         Modulo: classi relative al contesto Programma
       - [`jxfnx.inc`](/tvannini/jxrnt/blob/master/lib/jxfnx.inc) :lock: 
         Modulo: funzioni pubbliche Janox
       - [`jxhtml.inc`](/tvannini/jxrnt/blob/master/lib/jxhtml.inc) :lock: 
         Modulo: classi relative al contesto Interfaccia HTML
       - [`jxjs.inc`](/tvannini/jxrnt/blob/master/lib/jxjs.inc) :lock: 
         Modulo: classi relative al contesto AJAX
       - [`jxui.inc`](/tvannini/jxrnt/blob/master/lib/jxui.inc) :lock: 
         Modulo: classi relative alle astrazioni di interfaccia
    - [`developers.std`](/tvannini/jxrnt/blob/master/developers.std) 
      Modello per l'edizione del file `developers` (vedi [sviluppo](sviluppo))
    - [`janox.ini.std`](/tvannini/jxrnt/blob/master/janox.ini.std) 
      Modello per l'edizione del file `janox.ini`
    - [`jxrnt.php`](/tvannini/jxrnt/blob/master/jxrnt.php) 
      File principale della runtime: file da includere per utilizzare Janox

> ATTENZIONE:
> I file PHP e JS contrassegnati dal simbolo :lock: vengono distribuiti
> in forma _compattata_, cioè in un'edizione privata dei remark e degli
> spazi in eccesso, ottimizzata per il caricamento. Per ognuno di questi
> file viene distribuita anche la versione _human readable_ nella folder
> `src`, presente nelle cartelle stesse che ospitano ogni singolo file
> _compattato_.
