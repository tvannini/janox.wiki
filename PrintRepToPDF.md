Installazione di PrintRepToPDF su Linux
---------------------------------------

PrintRepToPDF è il programma utilizzato per produrre le stampe Janox create su template di [ReportManager](https://reportman.sourcefo### Test manuale di report manager

  "/mnt/data/ekovision01/erp/reporter/printreptopdf.sh" -q -pdf
  "/mnt/data/ekovision01/erp/users\root\tmp\tmpfqirfic1dfk80942h77gppa2l4\srcD7A8.tmp"
  "/mnt/data/ekovision01/erp/root\tmp\tmpfqirfic1dfk80942h77gppa2l4\file_output.pdf"
rge.io/index.html).

Scaricare il pacchetto di PrintRepToPDF per Linux da qui: [PrintRepToPDF Linux](https://drive.google.com/file/d/1_cJYkuTIHFXf09KwNqcx7iEbc2yqdBXi).

Oppure dal terminale:

```
wget --no-check-certificate 'https://docs.google.com/uc?export=download&id=1_cJYkuTIHFXf09KwNqcx7iEbc2yqdBXi' -O printreptopdf.zip`
```

> [!NOTE]
> Questa versione di PrintRepToPDF (2.9a) non è la più recente disponibile, ma si consiglia di fare comunque riferimento a questa versione, perché, al momento, è l'unica che consente la corretta renderizzazione dei caratteri italiani (accentati) e di altri caratteri non ASCII (euro) per encoding 1252.
Questa versione di PrintRepToPDF è compilata a 32 bit, quindi sarà necessario garantire il supporto per tali esecuzioni.


### Installare il supporto a 32 bit

Verificare che il supporto a 32 bit sia disponibile sulla macchina, altrimenti installarlo.

Su Ubuntu utilizzare il comando:

```
apt-get install gcc-multilib
```

Su altre distribuzioni, come CentOS, può essere disponibile il comando:

```
yum install glibc.i686
```


### Destinazione dell'installazione e impostazione dei permessi

PrintRepToPDF può essere installato in qualunque luogo (a seconda della distribuzione, o delle specifiche esigenze applicative) che sia raggiungibile dal Web Server.

Normalmente, ad esempio per Ubuntu, la destinazione può essere qualcosa del tipo:

```
/user/lib/repman
```

> [!IMPORTANT]
> Per il resto del testo considerate il path `/user/lib/repman` come alias della cartella di installazione.

A questo punto è indipensabile verificare che il Web Server abbia possibilità di lettura ed esecuzione sulla cartella di installazione.

All'occorrenza utilizzare il comando:

```
  chmod 775 -R /user/lib/repman
```

per impostare i diritti di lettura ed esecuzione per tutti (sconsigliato per ambienti di produzione).


### Link di PrintRepToPDF alla configurazione locale

A questo punto è necessario creare alcuni link simbolici, per rendere disponibile al contesto le configurazioni presenti nella cartella del PrintRepToPDF:

```
  ln -s /user/lib/repman/dbxconnections /usr/local/etc/dbxconnections.conf
  ln -s /user/lib/repman/dbxdrivers /usr/local/etc/dbxdrivers.conf
  ln -s /user/lib/repman/libmidas.so.1 /usr/local/etc/
```


### Stampa di caratteri non ASCII (accentati, euro, ...)

Per renderizzare correttamente i caratteri accentati è necessario che il character-set **it_IT.ISO-8859-15@euro** sia installato ed abilitato.


Per verificarlo digitare il comando:

```
  locale -a
```

La risposta dovrebbe essere del tipo:

```
  C
  C.UTF-8
  POSIX
  en_US.utf8
  it_IT.utf8
  it_IT.iso885915@euro   <--- Verificare che sia presente
```

Nel caso non compaia il set di cui sopra, editare il file `/etc/locale.gen` e decommentare la seguente riga (levando il cancelletto):

```
  it_IT@euro ISO-8859-15
```


Dopo aver salvato il file, digitare il comando:

```
  locale-gen
```

### Impostazioni del file _printreptopdf.sh_

A questo punto è necessario verificare, ed eventualmente editare, il file `/user/lib/repman/printreptopdf.sh` per le corrette impostazioni di path ed encoding.

Il file `printreptopdf.sh` che trovate nel pacchetto ha questa forma:

```
# Use this env.variables to override language locale, if needed
export KYLIX_DEFINEDENVLOCALES=Yes
export KYLIX_THOUSAND_SEPARATOR=.
export KYLIX_DECIMAL_SEPARATOR=,
export KYLIX_DATE_SEPARATOR=/
export KYLIX_TIME_SEPARATOR=:
export KYLIX_DATE_FORMAT=dd/mm/yy

# ------------------------------ JANOX ------------------------------
# IMPORTANT to correctly render not-ASCII characters from Win1252
# encoding
export LANG=it_IT.iso885915@euro
export LANGUAGE=
export LC_CTYPE=it_IT.iso885915@euro
# That is to enable a bugfix, use it only if print does not work, else
# use your LC_CTYPE setting
export LC_NUMERIC=en_US.utf8
export LC_TIME=it_IT.iso885915@euro
export LC_COLLATE=it_IT.iso885915@euro
export LC_MONETARY=it_IT.iso885915@euro
export LC_MESSAGES=it_IT.iso885915@euro
export LC_PAPER=it_IT.iso885915@euro
export LC_NAME=it_IT.iso885915@euro
export LC_ADDRESS=it_IT.iso885915@euro
export LC_TELEPHONE=it_IT.iso885915@euro
export LC_MEASUREMENT=it_IT.iso885915@euro
export LC_IDENTIFICATION=it_IT.iso885915@euro
export LC_ALL=

export LD_LIBRARY_PATH=:$PWD:$(dirname -- $0):$LD_LIBRARY_PATH
# If Web Server user is a session user (desktop, SSH, etc...), then
# ensure to have the correct HOME env variable set for running user
# unremming next line:
#export HOME=/home/$(whoami)
umask 000
# If printreptopdf.sh is in the bin folder, else change path
$(dirname -- $0)/printreptopdf $*
```

Il file, nella sua forma originale, dovrebbe essere utilizzabile nella maggior parte dei contesti, tuttavia è possibile intervenire per:

 - path particolari, per cui l'eseguibile `printreptopdf` e il file `printreptopdf.sh` non si trovano nella stessa cartella:

   in questo caso sostituire la sintassi `$(dirname -- $0)` con il path dell'eseguibile;

 - particolari esigenze di formattazione di numeri, date, ore:

   per impostare queste formattazioni a proprio piacimento, indipendentemente dall'encoding usato, intervenire sulle variabili `KYLIX_*`


È possibile testare le corrette impostazioni del file eseguendo il comando:

```
  /user/lib/repman/printreptopdf.sh
```

e verificndo che non siano presenti errori nell'output prodotto.