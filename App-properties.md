Proprietà dell'applicazione
---------------------------

Selezionando dal menu ad albero del progetto la pagina 

 - ![App](/tvannini/jxob/blob/master/interface_imgs/app.bmp) 
   "Applications"
    - ![AppProperties](/tvannini/jxob/blob/master/interface_imgs/properties.bmp)
      "Properties" 

l'interfaccia mostrerà le proprietà dell'applicazione:

![Properties](img/jxob/app-prop.png)

>Le proprietà presenti nella pagina delle *Application properties*
>costituiscono il set minimo di proprietà necessarie a poter eseguire
>l'applicazione a runtime.
>
>Una volta eseguito l'[accesso come
>amministratore](Login#accesso-di-amministrazione) sarà possibile accede
>al set completo delle impostazioni dell'applicazione. Per ulteriori
>dettagli vedi la [configurazione avanzata](Configurazione-avanzata)
>dell'applicazione.

Le proprietà presenti sulla pagina sono:

 - #### Titolo dell'applicazione

   È il titolo che verrà mostrato sulla barra del browser accedendo
   all'applicazione. Sarà possibile impostare il titolo anche in maniera
   programmatica tramite la funzione
   [o2app_title()](http://www.janox.it/doc/reference/o2app_title.html).

 - #### Cartella della runtime Janox

   È il path della cartella che contiene la runtime Janox `jxrnt.php`.
   In una installazione standard questo path è `[janox]/jxrnt/`. È
   possibile non impostare questo parametro: in questo caso
   l'applicazione leggerà il path per la runtime dalla variabile di
   ambiente `JXRNT`.


 - #### Default menu

   È il nome del menu da mostrare come barra del menu principale
   dell'applicazione. Sarà possibile impostare il menu anche in maniera
   programmatica tramite l'istruzione `set-menu`.


 - #### Validazione

   Tramite questo parametro è possibile scegliere la modalità di
   validazione delle credenziali di accesso all'applicazione:

    - *Nessuna validazione*: l'accesso sarà sempre garantito senza
      validazione di credenziali; l'utente di sessione sarà sempre
      impostato a `default`. Questo profilo è indicato per applicazioni
      pubbliche.

    - *Obbligatoria*: l'accesso sarà garantito solo a fronte di
      credenziali "user" e "password" validate; ogni tentativo di login
      con credenziali errate risulterà in un messaggio di "Accesso
      negato". Questo profilo è indicato per tutte le applicazioni che
      gestiscono dati sensibili dietro definizione di autorizzazioni.

    - *Mista*: la modalità mista garantisce sempre un accesso: se le
      credenziali fornite vengono validate, allora l'utente sarà quello
      fornito con le credenziali, altrimenti, se le credenziali non
      vengono validate (o non vengono fornite), allora l'utente in
      sessione sarà impostato a `default`. Questo profilo è indicato per
      applicazioni che vogliano mostrare un back-end dietro validazione
      ed un front-end ad eccesso pubblico.

   Per ulteriori dettagli vedere gli argomenti [accedere alle
   applicazioni](Login) e [validazione](Validazione).


 - #### Eventi di applicazione

   Tramite i due campi "Start program" e "On request program" è
   possibile impostare due programmi da utilizzare con trigger di
   evento, rispettivamente, per:

    * "Start program": programma eseguito una sola volta, subito dopo il
      login;

    * "On request program": programma eseguito alle request (non AJAX)
      all'applicazione. Attenzione: questo parametro è riservato ad usi
      molto particolari ed una sua errata impostazione può rallentare
      sensibilmente l'esperienza dell'utente.

