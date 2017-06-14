 - `demo/` [Cartella root dell'applicazione](#cartella-root)
    - `data/` [Cartella delle persistenze locali (SQLite)](#cartella-delle-persistenze)
    - `htdocs/` [WEB root dell'applicazione](#web-root)
       - `css/` Cartella degli stili personalizzati dell'applicazione
       - `img/` Cartella delle immagini dell'applicazione
       - `trn/` Transient folder, per la pubblicazione di file _transitori_
       - [`jxdemo.php`](/tvannini/jxrnt/blob/master/htdocs/jxapp.php) 
         Pagina principale dell'applicazione
    - `logs/` Cartella dei log 
    - `models/` Cartella dei modelli per la reportistica
    - `prgs/` Cartella dei moduli di applicazione (repository e programmi)
    - `users/` Cartella degli spazi temporanei per utente
    - `jxdemo.ini` File di configurazione dell'applicazione

### Cartella root

Un'applicazione Janox è completamente contenuta nella sotto-struttura di un'unica directory, detta "root" dell'applicazione.

Copiando la cartella principale dell'applicazione si copiano la totalità dei moduli necessari al suo sviluppo e alla sua esecuzione.

Se si usano persistenze locali, di tipo SQLite, sarà possibile copiare anche i dati applicativi con il resto dei moduli.


### Cartella delle persistenze

La cartella `data/` contiene i database SQLite dell'applicazione. È anche il luogo dove eseguire export di tabelle (`.o2x`) e dove creare tutti gli elementi di file-system necessari alla gestione della base dati.


### WEB root

La cartella `htdocs/` contiene la struttura applicativa esposta dal WEB Server. I contenuti di questa cartella sono pubblici, o gestiti tramite il sistema di autenticazione del WEB Server. Tutte le risorse al di fuori di questa cartella non saranno direttamente raggiungibili dall'esterno, ma solo dietro validazione e logiche applicative.