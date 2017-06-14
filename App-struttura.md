 - `demo/` [Cartella root dell'applicazione](#cartella-root)
    - `data/` [Cartella delle persistenze locali (SQLite)](#cartella-delle-persistenze)
    - `htdocs/` [WEB root dell'applicazione](#web-root)
       - `css/` [Cartella degli stili personalizzati dell'applicazione](#cartella-degli-stili)
       - `img/` [Cartella delle immagini dell'applicazione](#cartella-delle-immagini)
       - `trn/` [Transient folder, per la pubblicazione di file _transitori_](#transient-folder)
       - [`jxdemo.php`](/tvannini/jxrnt/blob/master/htdocs/jxapp.php)
         [Pagina principale dell'applicazione](#pagina-principale)
    - `logs/` [Cartella dei log](#cartella-dei-log)
    - `models/` [Cartella dei modelli per la reportistica](#cartella-dei-modelli)
    - `prgs/` [Cartella dei moduli di applicazione (repository e programmi)](#cartella-dei-moduli)
    - `users/` [Cartella degli spazi temporanei per utente](#cartella-utenti)
    - `jxdemo.ini` [File di configurazione dell'applicazione](#file-di-configurazione)

### Cartella root

Un'applicazione Janox è completamente contenuta nella sotto-struttura di
un'unica directory, detta "root" dell'applicazione.

Copiando la cartella principale dell'applicazione si copiano la totalità
dei moduli necessari al suo sviluppo e alla sua esecuzione.

Se si usano persistenze locali, di tipo SQLite, sarà possibile copiare
anche i dati applicativi con il resto dei moduli.


### Cartella delle persistenze

La cartella `data/` contiene i database SQLite dell'applicazione. È
anche il luogo dove eseguire export di tabelle (`.o2x`) e dove creare
tutti gli elementi di file-system necessari alla gestione della base
dati.


### WEB root

La cartella `htdocs/` contiene la struttura applicativa esposta dal WEB
Server. I contenuti di questa cartella sono pubblici, o gestiti tramite
il sistema di autenticazione del WEB Server. Tutte le risorse al di
fuori di questa cartella non saranno direttamente raggiungibili
dall'esterno, ma solo dietro validazione e logiche applicative.


### Cartella degli stili

Un'applicazione Janox può utilizzare i temi distribuiti con la runtime,
introdurre classi di stile personalizzate oppure utilizzare un tema
completamente personalizzato.

La cartella `css/` contiene i file CSS e tutte le risorse ad essi
necessarie (immagini, font, ecc...) per la personalizzazione del look
dell'applicazione.


### Cartella delle immagini

La cartella `img/` contiene le immagini applicative necessarie alle
interfacce.

Se in questa cartella viene trovato il file `[app-name].ico`, questo
verrà usato automaticamente come _favorite icon_ dell'applicazione.


### Transient folder

Cartella per la produzione dei file _transitori_, necessari alla
consegna di risorse per il download. Vedi la documentazione relativa
alla modalità di consegna delle risorse, nella configurazione generale
dell'applicazione.


### Pagina principale

Il nome di un'applicazione Janox non è _hard coded_ nei moduli o nella
configurazione dell'applicazione, ma dipende dal file di accesso
utilizzato di volta in volta.

Se, ad esempio, si entra con main-page `myapp.php` l'applicazione si
chiamerà `myapp`, mentre se si entra tramite la main-page `yourapp.php`
l'applicazione si chiamerà `yourapp` e così via.

Quindi, per ogni applicazione, sarà possibile avere più pagine
principali, ognuna con nome diverso.

Questo sistema è molto comodo per differenziare le configurazioni in
base all'indirizzo di accesso. Infatti la runtime Janox cercherà in root
un file di configurazione che abbia lo stesso nome dell'applicazione.

Quindi, tornando all'esempio precedente, se si entra con main-page
`myapp.php` la runtime cercherà il file di configurazione `myapp.ini`,
mentre se si entra tramite la main-page `yourapp.php` la runtime
caricherà il file di configurazione `yourapp.ini` e così via.

La pagina principale contiene anche la variabile `$jxrnt`, il cui valore
indica la runtime Janox in uso per l'applicazione.


### Cartella dei log

La cartella `logs/` conterrà i log prodotti dall'applicazione. In
particolare in questa cartella saranno creati i log di sviluppo per i
singoli sviluppatori, con nome `[developer].log` (vedi la documentazione
relativa alla funzione
[o2log](http://www.janox.it/doc/reference/o2log.html)).


### Cartella dei modelli

La cartella `models/` contiene i template necessari alle procedure di
stampa e reporting, in particolare i file `.rep` utilizzati da [Report
Manager](http://reportman.sourceforge.net) e i file `.odt` per le suite
di Office.


### Cartella dei moduli

La cartella `prgs/` contiene il cuore delle logiche applicative.

In questa cartella sono presenti file di 3 diverse categorie:

 - file di definizione dei repository applicativi;
 - file `.prg` e `.prf` di definizione dei singoli programmi;
 - file vari di inclusione server-side (librerie PHP, header HTML,
   ecc...).

In questa cartella, durante le attività di sviluppo, verranno create le
sottocartelle personali dei singoli developer, che conterranno le
versioni non ancora confermate degli sviluppi in corso.


### Cartella utenti

La cartella `users/` contiene i file-system associati alle singole
sessioni utente.

I contenuti di questa cartella sono da considerarsi temporanei: per
garantire la persistenza delle risorse prodotte nelle cartelle degli
utenti i file devono essere spostati in altro file-system applicativo,
prima della conclusione della singola sessione utente.


### File di configurazione

Come abbiamo visto con la [pagina principale](#pagina-principale)
l'applicazione caricherà il file di configurazione relativo al nome
applicazione utilizzato.

Quindi i file di configurazione di un'applicazione possono essere più di
uno, ognuno con nome diverso, per rispondere a diverse esigenze di
accesso.

Ad esempio, è possibile avere `myapp.ini` e `myservice.ini` per
differenziare la configurazione in caso di accesso standard e in caso di
utilizzo dell'applicazione come WEB Service, in base alla main-page
utilizzata, `myapp.php` o `myservice.php`.

Per ulteriori dettagli sul file di configurazione vedere la
documentazione relativa alla configurazione generale dell'applicazione.
