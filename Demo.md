Eseguire l'applicazione Demo
----------------------------

L'esecuzione dell'applicazione Demo richiede la disponibilità di un WEB
Server con PHP abilitato e la possibilità di creare gli alias (o i
virtual-host) necessari.

Per una esecuzione semplice dell'applicazione Demo, senza la necessità
di un WEB Server o di installazioni, vedere l'esecuzione tramite [Janox
Mini WEB Server](JXServer#esecuzione-dellapplicazione-demo).

L'applicazione Demo è presente nel pacchetto Janox in
[download](www.janox.it/download) nella sotto-directory `janox/demo`.

Per eseguire l'applicazione Demo occorre mappare su un WEB Server come
alias (o virtual-host) sia la WEB root della runtime
`janox/jxrnt/htdocs` sia la WEB root dell'applicazione
`janox/demo/htdocs`, come indicato nella pagina di
[installazione](Installazione) di Janox.

Se l'alias assegnato all'applicazione Demo è `/jxdemo` sarà possibile
entrare nell'applicazione aprendo il browser e navigando all'indirizzo
`<domain>/jxdemo/jxdemo.php?user=default` oppure tramite la pagina di
login di Janox, come descritto nella documentazione di [login](Login) di
Janox.

