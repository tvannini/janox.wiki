Variabili di applicazione
-------------------------

Selezionando dal menu ad albero del progetto la pagina "Application" >
"Variables" l'interfaccia mostrerà il repository delle variabili di
applicazione:

![Variables](img/jxob/app-vars.png)

Le variabili di applicazione, o variabili di sessione, sono accessibili
da tutti i programmi dell'applicazione e il loro valore viene mantenuto
nel contesto della sessione.

Sono utilizzabili sia come target delle istruzioni di `update`, sia come
argomento delle funzioni di valore, come
[o2val()](http://www.janox.it/doc/reference/o2val.html),
[o2zero()](http://www.janox.it/doc/reference/o2zero.html), ecc...

Le variabili di applicazione equivalgono allo scope `$_SESSION` di PHP.

