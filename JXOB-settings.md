Configurazione di Janox Open Builder
------------------------------------

Di default JXOB legge la propria configurazione dal file
`janox/bin/jxob.ini` ma con due eccezioni:

 - prima esecuzione di JXOB dalla directory della vecchia interfaccia di
   sviluppo o2Generator (vedi [migrazione da
   Generator](Migrazione-Generator));

 - diversa indicazione di file di configurazione (vedi sotto).

### Indicazione del file di configurazione

È possibile passare all'eseguibile di JXOB il file di configurazione da
utilizzare, come parametro.

Per indicare il file di configurazione passare il file (completo di
path, assoluto o relativo) all'eseguibile di JXOB, del tipo
`janox/bin/jxob.exe myconf.ini`.

Questa sintassi risulta molto comoda quando, in un ambiente di sviluppo
condiviso, i vari sviluppatori utilizzano tutti lo stesso eseguibile di
JXOB (in cartella di rete) ma ognuno vuole mantenere le proprie
configurazioni di base.

### Impostazione delle preferenze

Il file di configurazione in uso può essere editato sia come file di
testo, sia tramite l'apposita interfaccia di configurazione di JXOB,
accessibile dalla barra dei menu (in alto) *"Edit"* > *"Preferences"* o
premendo la combinazione di tasti `CTRL+P`.

![Settings](img/jxob/settings.png)

L'interfaccia della impostazioni mostra in alto il file INI in uso e
permette di configurare questi parametri *generali*:

 - *Default developer*: è il nome dello sviluppatore da mostrare come
   preimpostato nella pagina di [login](JXOB-login).

 - *Janox runtime*: è il file della runtime Janox
   `janox/jxrnt/jxrnt.php`: in una installazione standard della 
   struttura delle directory Janox non sarà necessario impostare 
   questo parametro, perché il corretto path del file verrà determinato 
   dalla posizione dell'eseguibile JXOB stesso.

   NOTA: Su piattaforme Linux, a meno che non sia stata eseguita una 
         installazione completa dell'intera gerarchia `janox` sotto Wine,
         sarà necessario indicare questo parametro: utilizzare una 
         mappatura del tipo `J:` -> `[path-to]/janox` e, ad esempio, un 
         path come `J:/jxrnt/jxrnt.php`.

 - *Temporary folder*: cartella in cui creare i file temporanei e 
   personali dello sviluppatore. A meno di particolari esigenze, 
   non sarà necessario impostare questo parametro, perché JXOB userà
   la cartella temporanea di default per l'utente nel sistema in uso.

 - *Design report executable*: path all'eseguibile di ReportManager 
   per l'editing dei template di stampa. Questo parametro aiuta 
   l'integrazione dell'editor in caso si utilizzino stampe tramite 
   ReportManager (vedi [stampe](Stampe)).

 - Flag *Integrate external CVS*: questo flag, quando abilitato, 
   integra l'utilizzo di strumenti esterni di *versioning*, come 
   *CVS* o *Git*, per la gestione dello sviluppo concorrente.
   
   Per maggiori dettagli vedi l'argomento [CVS](CVS).
