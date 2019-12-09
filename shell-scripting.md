### Shell
programma che da la possibilità di interagire con il sistema operativo, interprete dei comandi

> nano nome.sh |
for nome in "Mario Bianchi" "Roberto Rossi" "Veronica Verdi"|
do|
echo $nome|
done

### Variabile
contenitore di dati(stringhe)

### ""
scrivere nome attaccato

### For
guardare file script.sh e nome.sh; (for)per una variabile,(do)fai, (done)finisci   

### PATH
PATH=$PATH;/home/user : per cercare comandi esterni

### If
if[$nome="Lorenzo"] || [$nome="Riccardo"]| 
then|
* ||= or
* &&= and
* **Programma**|
echo inserisci la tua età|
read età|
if[$età -gt 18]
then|
echo puoi accedere|
else|
echo non sei idoneo

### nc
creare un collegamento tra cliente e servizio