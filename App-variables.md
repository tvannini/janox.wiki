Variabili di applicazione
-------------------------

Selezionando dal menu ad albero del progetto la pagina

 - ![App](/tvannini/jxob/blob/master/interface_imgs/app.bmp)
   Application
    - ![Variables](/tvannini/jxob/blob/master/interface_imgs/variables.bmp)
      Variables

l'interfaccia mostrerà il repository delle variabili di applicazione:

![Variables](img/jxob/app-vars.png)

Le variabili di applicazione, o variabili di sessione, sono accessibili
da tutti i programmi dell'applicazione e il loro valore viene mantenuto
nel contesto della sessione.

Sono utilizzabili sia come target delle istruzioni di `update`, sia come
argomento delle funzioni di valore, come
[o2val()](http://www.janox.it/doc/reference/o2val.html),
[o2zero()](http://www.janox.it/doc/reference/o2zero.html), ecc...

Le variabili di applicazione equivalgono allo *scope* `$_SESSION` di
PHP, quindi mantengono il proprio valore attraverso le varie interazioni
dell'utente, all'interno di un contesto di sessione.

Per ogni variabile di applicazione definire:

 - #### Nome della variabile

   È il nome univoco della variabile di applicazione con cui sarà
   possibile riferirsi nei programmi.


 - #### Modello di dati

   È il nome logico, o *alias*, di un modello di dati definito nel
   [repository dei modelli di dati](App-data-models). Premere F5 per
   selezionarlo dall'elenco.
