Struttura della cartella di runtime Janox
-----------------------------------------

 - `jxrnt/`
    - `data/` Cartella delle persistenze di sistema (SQLite)
    - `doc/` root di JXDocumentor, integrazione per documentare le applicazioni Janox
    - `htdocs/` WEB root della runtime Janox
       - `css/` Cartella dei temi distribuiti in runtime
       - `doc/` Documentazione: reference delle funzioni
       - `img/` Cartella delle immagini utilizzate in runtime
       - `index/` JS, temi e immagini utilizzati dalla main page
       - `js/` Cartella dei JavaScript Janox 
          - [`dev.js`](/tvannini/jxrnt/blob/master/htdocs/js/dev.js) 
            JavaScript per il controllo delle sessioni di sviluppo
          - [`env_[built-date].js`](/tvannini/jxrnt/blob/master/htdocs/js/env.js) :lock: 
            JavaScript del client Janox
       - `trn/` Transient folder, per la pubblicazione di file
         _transitori_
       - `index.html` Main page della runtime (vedi [pagina di login](login#pagina-di-login-janox))
       - `jxf.php` :lock: End point per le request di risorse in modalità _streaming_
       - `jxr.php` :lock: End point per le request AJAX del client Janox
    - `lib/` Cartella dei moduli di runtime 
       - `dbms/` Cartella dei  gateway di connettività
          - `jxdb_[dbms].inc` :lock: Gateway di connettività specifico per DBMS
       - `prgs/` Cartella dei programmi di sistema
       - `jxapp.inc` :lock: Modulo: classi relative al contesto Applicazione
       - `jxcore.inc` :lock: Modulo: classi relative al contesto Runtime
       - `jxenv.inc` :lock: Modulo: classi relative al contesto Programma
       - `jxfnx.inc` :lock: Modulo: funzioni pubbliche Janox
       - `jxhtml.inc` :lock: Modulo: classi relative al contesto Interfaccia HTML
       - `jxjs.inc` :lock: Modulo: classi relative al contesto AJAX
       - `jxui.inc` :lock: Modulo: classi relative alle astrazioni di interfaccia
    - `developers.std` Modello per l'edizione del file `developers` (vedi [sviluppo](sviluppo))
    - `janox.ini.std` Modello per l'edizione del file `janox.ini`
    - `jxrnt.php` File principale della runtime: file da includere per
      utilizzare Janox

> ATTENZIONE:
> I file PHP e JS contrassegnati dal simbolo :lock: vengono distribuiti
> in forma _compattata_, cioè in un'edizione privata dei remark e degli
> spazi in eccesso, ottimizzata per il caricamento. Per ognuno di questi
> file viene distribuita anche la versione _human readable_ nella folder
> `src`, presente nelle cartelle stesse che ospitano ogni singolo file
> _compattato_.
