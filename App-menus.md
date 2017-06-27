Menu dell'applicazione
----------------------

Selezionando dal menu ad albero del progetto la pagina

 - ![App](/tvannini/jxob/blob/master/interface_imgs/app.bmp)
   Application
    - ![Menu](/tvannini/jxob/blob/master/interface_imgs/menu.bmp)
      Menu 

l'interfaccia mostrerà il repository dei menu di applicazione:

![Menus](img/jxob/app-menu.png)

Tramite questa interfaccia sarà possibile definire i menu di
applicazione e le sotto-strutture relative.

I menu definiti potranno essere utilizzati come [menu
principale](App-properties#default-menu) di applicazione e come
argomento dell'istruzione `set-menu`.

### Editing degli elementi di menu

Per ogni elemento dei menu sarà possibile impostare i seguenti
parametri:

 - #### Label

   È la descrizione dell'elemento, così come sarà mostrata all'utente.


 - #### Tipo

   È la tipologia di elemento e, dall'apposito combo-box, è possibile
   scegliere fra queste 4 opzioni:

    - *Menu*: l'elemento sarà un contenitore di altri elementi attivi,
      nell'albero comparirà come "cartella" e il suo ID sarà
      utilizzabile in tutti i luoghi in cui sia richiesto come argomento
      un menu.

    - *URL*: l'elemento si comporterà come un link e permetterà di
      mettere a menu indirizzi esterni all'applicazione. Vedi anche la
      funzione 
      [o2app_logout()](http://www.janox.it/doc/reference/o2app_logout.html)

    - *Separatore*: l'elemento verrà mostrato come un linea di
      separazione (orizzontale o verticale, a seconda che compaia nella
      barra dei menu o in un sotto-menu) e non sarà attivo. L'elemento
      *separatore* è utile per raggruppare verti elementi all'interno di
      uno stesso menu.

    - *Programma*: l'elemento sarà attivo e si comporterà come una
      chiamata esecutiva al [programma](App-programs) indicato (vedi
      sotto).


 - #### Valore

   Questa informazione ha significato solo per per due tipologie di
   elemento:

    - *URL*: permette di inserire l'indirizzo a cui far navigare il
      browser;

    - *Program*: premere F5 per selezionare uno dei
      [programmi](App-programs) di applicazione: al click sull'elemento
      del menu verrà eseguito il programma indicato.


 - #### Icona

   È il path di un'immagine da utilizzare come icona dell'elemento di
   menu. Se il path indicato è relativo il file di immagine verrà
   cercato in `[app-root]/htdocs/img/`.


 - #### Bottone *Elimina elemento*

   Permette di cancellare l'elemento selezionato


 - #### Bottone *Crea nuovo sotto-elemento*

   Permette di creare un elemento come sotto-elemento di quello corrente
   (vedi sotto).


### Creazione di un nuovo elemento

Per poter creare un nuovo elemento è necessario selezionare un elemento
di tipo *menu*, perché è l'unica tipologia che consente la presenza di
sotto-elementi.

Premendo il pulsante "Crea nuovo sotto-elemento" verrà creato un
elemento figlio, cioè contenuto, nell'elemento corrente.

L'editing in albero richiederà l'inserimento di un ID univoco, o *nome
logico*, dell'elemento. Questo è particolarmente significativo per gli
elementi di tipo *menu* perché è il nome con cui sarà possibile
riferirsi al menu nelle funzioni che richiedono un menu come argomento.


### Spostamento di elementi

L'albero dei menu consente il *drag&drop* degli elementi. Cliccare e
trascinare un elemento per spostarlo dalla sua posizione attuale ed
assegnarlo ad altro contenitore, oppure per cambiare l'ordine degli
elementi di uno stesso menu.

