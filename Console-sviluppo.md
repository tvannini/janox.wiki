Strumenti client di sviluppo: la console
========================================

Quando si accede ad una sessione in sviluppo (vedi [accesso di
sviluppo](Login#accesso-di-sviluppo)) si vedrà nell'angolo in basso a
destra questa barra:

![Closed console](img/console_closed.png)

Cliccando sulla barra si aprirà la console di sviluppo:

![Console](img/console.png)

La console ha due usi principali:

 - identificare uno spazio di minimo ingombro, a scomparsa, espandibile,
   riducibile e spostabile, per l'output delle funzioni specifiche di
   sviluppo: vedi la documentazione relativa alle funzioni
   [o2log()](http://www.janox.it/doc/reference/o2log.html) e
   [o2sql_trace()](http://www.janox.it/doc/reference/o2log.html);

 - accedere alle funzioni specifiche della console, per la consultazione
   dello stato di sessione e del programma in esecuzione.


### Aree della console

La console è costituita da tre aree:

 - *area di risultato* (area superiore) dove verrà prodotto l'output sia
   delle funzioni di script sia delle funzioni della console stessa;

 - *area di comando* (area inferiore) dove è possibile inserire codice
   PHP per valutazioni server side, eseguite nel contesto della sessione
   corrente e dello stato del programma in esecuzione;

 - *barra dei bottoni*, da cui si accede alle funzioni esposte dalla
   console stessa.


### Funzioni della console

La barra dei bottoni presente sulla console offre allo sviluppatore una
serie di funzionalità direttamente attivabili dalla console stessa.


#### Esecuzione di comandi

Nell'*area di comando* (area inferiore) è possibile inserire codice PHP
e funzioni Janox per essere valuate server-side, nel contesto esecutivo
dell'applicazione.

Una volta inserito il codice da valutare è possibile eseguirlo premendo
il bottone
![Execute](/tvannini/jxrnt/blob/master/htdocs/img/dev/exe.png). Se il
codice valutato produce un output o un risultato di valore, questo verrà
mostrato nell'*area di risultato* (area superiore).


#### Elenco delle variabili

Premendo il bottone
![Search](/tvannini/jxrnt/blob/master/htdocs/img/dev/select.png)
nell'*area di risultato* (area superiore) verranno elencate tutte le
variabili disponibili.

Nell'elenco verranno mostrate le variabili di applicazione e (se c'è un
programma in esecuzione) le variabili locali e i campi delle singole
viste del programma corrente.

![List](img/console_list.png)

Tramite l'apposito campo testo, presente alla sinistra del bottone, è
possibile filtrare l'elenco risultato per le sole variabili che
contengono il testo di ricerca nel proprio nome.

![Filtered](img/console_filtered.png)


#### SQL trace

Premendo il bottone
![SQLTrace](/tvannini/jxrnt/blob/master/htdocs/img/dev/sql.png) viene
attivata funzionalità di *SQL trace* che permette di tracciare tutte le
successive attività SQL svolte in sessione.

Una volta attivato l'*SQL trace*, eseguendo una qualunque interazione
con la sessione, verrà mostrata l'attività SQL generata da quella
interazione.

Per ogni query mostrata nel log, premendo sul `+`, verrà mostrato anche
lo stack della catena esecutiva che l'ha generata:

![SQL](img/console_sql.png)


#### Log su file

Premendo il pulsante
![LogOnFile](/tvannini/jxrnt/blob/master/htdocs/img/dev/log.png)
è possibile attivare la funzionalità di *log on file*. Quando questa
modalità è attiva tutto l'output diretto all'*area di risultato* viene
diretto anche al file di log specifico dello sviluppatore.

Il file di log è `[app-root]/logs/[developer].log`. Per maggiori
dettagli vedi il secondo parametro della funzione
[o2log()](http://www.janox.it/doc/reference/o2log.html).

Tramite il pulsante
![Mute](/tvannini/jxrnt/blob/master/htdocs/img/dev/mute.png)
è possibile dirigere tutto l'output solo su file di log, sopprimendo il
log a video.

Questa funzionalità è molto comoda quando la funzione in log o il
tracing SQL producono un output eccessivo, che su certi browser può
mettere in difficoltà il caricamento della pagina.


#### Reset

Il bottone
![ClearResult](/tvannini/jxrnt/blob/master/htdocs/img/dev/clear_up.png)
permette di cancellare l'output presente nello spazio di risultato della
console (area superiore).

Il bottone
![ClearCmd](/tvannini/jxrnt/blob/master/htdocs/img/dev/clear_down.png)
permette di cancellare il codice presente nello spazio di comando della
console (area inferiore).
