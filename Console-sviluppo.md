Strumenti client di sviluppo: la console
========================================

Quando si accede ad una sessione in sviluppo (vedi [accesso di 
sviluppo](Login#accesso-di-sviluppo)) si vedrà nell'angolo in 
basso a destra questa barra:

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

 - *area di risultato* (area superiore) dove verrà prodotto l'output
   sia delle funzioni di script sia delle funzioni della console 
   stessa;
 
 - *area di comando* (area inferiore) dove è possibile inserire
   codice PHP per valutazioni server side, eseguite nel contesto
   della sessione corrente e dello stato del programma in 
   esecuzione;

 - *barra dei bottoni*, da cui si accede alle funzioni esposte dalla
   console stessa.


### Funzioni della console


 - ![Execute / evaluate](/tvannini/jxrnt/blob/master/htdocs/img/dev/exe.png)


 - ![Search](/tvannini/jxrnt/blob/master/htdocs/img/dev/select.png)
 - ![SQL trace](/tvannini/jxrnt/blob/master/htdocs/img/dev/sql.png)
 - ![Log on file](/tvannini/jxrnt/blob/master/htdocs/img/dev/log.png)
 - ![Mute log on screen](/tvannini/jxrnt/blob/master/htdocs/img/dev/mute.png)

 - Il bottone ![Clear result](/tvannini/jxrnt/blob/master/htdocs/img/dev/clear_up.png)
   permette di cancellare l'output presente nello spazio di risultato della console
   (area superiore).

 - Il bottone ![Clear console](/tvannini/jxrnt/blob/master/htdocs/img/dev/clear_down.png)
   permette di cancellare il codice presente nello spazio di comando della console 
   (area inferiore).

