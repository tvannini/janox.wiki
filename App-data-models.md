Modelli di dati
---------------

Selezionando dal menu ad albero del progetto la pagina 
 - ![App](/tvannini/jxob/blob/master/interface_imgs/app.bmp) 
   "Application"
    - ![Models](/tvannini/jxob/blob/master/interface_imgs/datatypes.bmp)
      "Data models" l'interfaccia mostrerà il repository dei 
      modelli di dati:

![Data models](img/jxob/app-types.png)

I modelli di dati permettono di associare delle definizioni di dati ad
un *nome logico* ("alias").

I modelli definiti, tramite il *nome logico*, saranno utilizzabili per
la definizione di [variabili di
applicazione](Variabili-di-applicazione), [variabili di
programma](Variabili-di-programma), [campi](App-tables) di tabella e in
ogni altro caso in cui sia richiesto un formato per i dati in
input/output (vedi, ad esempio, la funzione
[o2format()](http://www.janox.it/doc/reference/o2format.html)).

I modelli di dati definiscono i formati sia verso SQL che verso i
controlli utente. Ad esempio, una data è storicizzata come
`20170531` e può essere visualizzata come `31-05-2017`, o come
`31/05/17`, o altro.

I parametri configurabili per ogni modello di dati sono:

 - #### Nome logico (alias)

   *Nome logico* con cui sarà possibile riferirsi al modello in tutti i
   casi in cui sarà utilizzabile un modello di dati.


 - #### Tipo

   Tipo di base del dato. Premendo F5 sulla colonna sarà possibile
   scegliere fra:

    - `Alpha`: alfanumerico, accetta qualunque carattere e numero. Il
      campo SQL verrà creato come var-char della lunghezza necessaria
      fino a 250 caratteri, oltre verrà creato un campo di tipo "text".

    - `Number`: accetta solo numeri. Il campo SQL verrà creato secondo
      il formato richiesto dal DBMS, dal numero di cifre e dalla
      precisione (decimali).

    - `Date`: Accetta formati validi di data, secondo la *picture*. Il
      campo SQL verrà creato come una stringa di 8 cifre, nel formato
      `YYYYMMDD`.

    - `Time`: Accetta formati validi di ora, secondo la *picture*. Il
      campo SQL verrà creato come una stringa di 6 cifre, nel formato
      `HHMMSS`.

    - `Logical`: Indica un campo logico di tipo `TRUE` o `FALSE`. Il
      campo SQL verrà creato come singolo carattere, in cui il valore
      `1` corrisponde a `TRUE`, ogni altro valore indica `FALSE`.

    - `Structured`: Indica un campo che non viene gestito dalla runtime,
      ma il cui valore viene mantenuto per quello che è. Questo tipo di
      campo è indicato per la definizione di variabili locali che devono
      accettare array, istanze di oggetti, ed altri valori
      *strutturati*. Se utilizzato per la definizione di campi in
      tabella (sconsigliato) il campo SQL verrà creato come *text* e i
      valori verranno serializzati e deserializzati alla
      scrittura/lettura.


 - #### Maschera

   La maschera di un tipo di dato permette di definire il formato, o i
   formati, validi per un tipo campo o variabile. Premendo F5 sulla
   colonna *Maschera* verrà mostrata una breve descrizione dei formati
   utilizzabili, a seconda del *tipo di base* del dato.


 - #### Programma di selezione

   Come valore di questo parametro è possibile selezionare (F5) un
   programma dell'applicazione da mostrare come "*Zoom*-program". Tutti
   i campi e le variabili derivati da questo modello di dati esporranno
   la funzionalità di [zoom](Zoom). All'attivazione dello [zoom](Zoom)
   verrà richiamato il *programma di selezione* e il valore del campo
   verrà passato come primo parametro.

