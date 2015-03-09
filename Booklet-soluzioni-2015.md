## Booklet soluzioni 2015

### Scadenze e date importanti

* 9 marzo: inizio lavori.
* 12 aprile: prima bozza di soluzione *per tutti i problemi*.

### Come scrivere le soluzioni

Questa è la parte "difficile", non si può decidere facilmente se una certa spiegazione di una soluzione può andar bene per essere inserita in un booklet, la bellezza di una spiegazione è soggettiva. Una cosa importante è che ci sia chiarezza nei vari passaggi: punti bonus per illustrazioni e figure in generale.

La consuetudine che si segue quando si prepara un booklet è quella di (se opportuno) andare per gradi di difficoltà, partendo quindi da una soluzione più semplice e arrivando per raffinamenti successivi fino alla soluzione ottima. Ciò è anche consistente con l'esistenza dei subtask, ad esempio si potrebbe dire "con l'algoritmo che abbiamo appena trovato riusciamo a risolvere in tempo ragionevole i primi 3 subtask".

A spanne, crediamo che questa sia una buona metrica:
* La soluzione più efficiente, va (ovviamente) spiegata nei dettagli, e va aggiunto anche il codice.
* Le soluzioni più lente possono essere lasciate all'immaginazione del lettore (ad esempio una frase che dice "Alla luce di quanto osservato è possibile implementare un algoritmo quadratico, in grado di totalizzare la metà dei punto.", senza spiegare i dettagli).
* In alcuni casi, tuttavia, le soluzioni più lente sono interessanti/istruttive, e quindi può valere la pena spendere del tempo per descriverle più nei dettagli. Ad esempio, date un'occhiata al problema Taglialegna delle ultime OII (trovate sotto il link al booklet che abbiamo prodotto per quell'occasione).

Un'altra consuetudine che abbiamo seguito fin ora è quella di fornire uno o più (se ad esempio ci sono due approcci fondamentalmente diversi alla risoluzione del problema) codici funzionanti. Questo punto diciamo che più che una consuetudine è oramai un requisito :smile:. Il linguaggio ufficiale (e unico) che abbiamo deciso, per tanti motivi, di adottare per scrivere il codice sorgente "modello" presente nel booklet è il C++11 (se necessario si veda la sezione [*Non conosco il C++11, cosa posso fare?*](#non-conosco-il-c11-cosa-posso-fare)).

#### Esempi dagli anni passati

* [Gara online pre OII 2014](https://docs.google.com/file/d/0B8LJqB-JZyRfSTBtZzYxY1FBQjg/view).
* [OII 2014 (sessione di pratica)](https://drive.google.com/file/d/0Bz82dCddeD8idjd4RFk4T3lVRmc/view).
* [OII 2014](https://docs.google.com/file/d/0Bz82dCddeD8ieVZyUU9VMVI5bjA/view).
* [Una selezione locale, svolta a Cesena, per andare alle regionali ACM-ICPC](https://drive.google.com/file/d/0B8LJqB-JZyRfdC1PUVpJQ3g5bjQ/view).
* [IOI 2005](http://www.scribd.com/doc/247150844/Booklet-IOI-2005) (inglese).
* [IOI 2008](http://www.ioinformatics.org/locations/ioi08/contest/IOI2008Booklet1.0.pdf) (inglese).

Per chi capisce l'inglese, altre "ispirazioni" si possono trovare negli editorial pubblicati su Codeforces (ad esempio [questo](http://codeforces.com/blog/entry/1431)).

#### Linee guida

* Non si richiede uno stile di scrittura particolarmente aulico, ma è bene che sia un po' distaccato.
* Preferire quando possibile la forma impersonale ("è possibile, è facile, è immediato"); tuttavia, va anche bene la prima persona plurale qualora non se ne abusi.
* Evitare di usare troppo la retorica e la ricerca del dialogo con chi legge.

#### Stile del codice

Il codice deve essere tenuto in una sezione a parte rispetto alla descrizione (si veda [*Come faccio a inserire una nuova sezione?*](#come-faccio-a-inserire-una-nuova-sezione)).

Inoltre, per uniformità e per rimanere coerenti con quanto fatto negli anni passati, è bene che:

* Commenti e variabili siano in italiano.
* Le parentesi graffe vengano aperte sulla stessa riga.
* Non ci sia un blocco senza graffe che contiene un blocco con le graffe. Tuttavia, il contrario è consentito.
* Le keyword `if`, `for`, `while`, ... siano seguite da uno spazio.
* Non ci sia nessuno spazio prima delle parentesi dopo i nomi di funzione.
* Venga evitato il camel case, noi abbiamo sempre usato i nomi tutti minuscoli con underscore.
* Vengano messi spazi attorno agli operatori aritmetici.
* (Nel caso abbiate bisogno di costanti) Definizioni come `#define MAXN 100010` siano sostituite da `const int MAXN = 100010;`
* (In caso dobbiate allocare vettori statici), questi siano dimensionati correttamente. Allocare vettori sovradimensionati è un trucco sporco e poco elegante. 
* Gli `#include` e i `main` non vanno scritti. Implementate solo la funzione indicate nel testo.

### Preliminari

#### Passo 0a. Iscriversi a github e "watchare" il progetto
Chi non è ancora iscritto a github (questo sito), deve farlo per poter lavorare al progetto. Quando vi siete iscritti e loggati, tornare alla pagina del progetto e cliccate su "Watch", in modo da essere notificati di ogni discussione/cambiamento/pull request e così via.

#### Passo 0b. Iscriversi a ShareLatex
Iscrivetevi a ShareLatex (è gratis ovviamente). Potete farlo da [qui](https://www.sharelatex.com/register).
Una volta iscritti loggatevi e passate al passo 1.

*Nota*: Se siete più esperti, potete invece usare un vostro compilatore LaTeX (ma comunque ShareLatex è gratis e funziona bene, quindi perché no?).

### Aprire il progetto

#### Passo 1a. Aprite il template di progetto ShareLatex (SL)
Cliccate su questo [link](https://it.sharelatex.com/templates/54fa0c010de550c409f3ad12). Si dovrebbe aprire una pagina di SL in cui potete "clonare" il template.

Questo è il contenuto della cartella del template:
* `locale/italian.tex` non toccate
* `cms-contest.cls` questo file nuoce alla salute, non volete davvero leggerlo, fidatevi
* `main.tex` questo è il file principale che dovrete compilare
* `testo.tex` questo è un file "finto". Dovrete cancellarlo e sostituirlo col file del testo (più dettagli dopo)
* `soluzione.tex` questo è il file che dovrete riempire

Questo è uno screen di quello che vedo io quando clono il template:
![SL1](http://s16.postimg.org/h2d0qyeat/SL1.png)

Vi consigliamo di **rinominare il progetto**, che di default si chiama "problema_OIS". Potete farlo cliccando sulla matitina che compare quando portate il mouse sul nome del progetto.

#### Passo 1b. Inviarci il link al vostro progetto SL
Cliccate su "Condividi", e poi "Rendi pubblico":
![SL3](http://i58.tinypic.com/29aurte.png)

A questo punto, impostate che volete che chiunque abbia il link **possa solo leggere**, ma non modificare. Applicate e aprite una issue qui su github con il titolo "Link SL problema \<qui il nome del problema\>", in cui scrivete il link al progetto SL per quel problema. Ad esempio, il link per il progetto dell'immagine sopra era `https://www.sharelatex.com/project/54fa0caf590736ca3075240b` (lo trovate nella barra della URL).

#### Passo 2. Aggiungere il testo vero al progetto
La prima cosa da fare è eliminare il file `testo.tex`. Potete farlo dalla freccina rossa che compare quando selezionate il file:
![SL2](http://s30.postimg.org/vsm2luu6p/SL2.png)

A questo punto scaricate da github il file `italian.tex` del problema su cui state lavorando e caricatelo su SL. Rinominatelo infine in `testo.tex`.

In alternativa (invece di cancellare, caricare un nuovo file, rinominarlo) è sufficiente modificare il `testo.tex` esistente *sostituendo* il suo contenuto con il contenuto dell'`italian.tex` desiderato.

#### Passo 3. Scrivere la soluzione
Aprite `soluzione.tex` e scrivete lì la soluzione. Mentre scriverete la soluzione probabilmente vi verranno in mente dei dubbi, oppure vi mancheranno le figure, oppure vorrete includere il codice formattato ma non saprete come fare. Leggete la prossima sezione e dovreste trovare delle risposte.

### Richieste e contenuti speciali
**Concetto generale:** per qualunque cosa, potete scrivere a noi. Il modo più utile di scrivere a noi in modo che anche gli altri possano imparare dalle domande degli altri è probabilmente quello di aprire delle issue sulla pagina di questo progetto github.
// TODO

#### Non conosco LaTeX, cosa faccio?
Prima di tutto, niente panico. A noi serve solo un piccolo subset di funzioni di LaTeX. In generale se non riuscite a trovare come fare in una googlata, sentitevi liberissimi di chiedere qui, aprendo una issue. 

Per un tuffo di 5 minuti nella sintassi, potete guardare [questo](http://www.howtotex.com/download/FiveMinuteGuideToLaTeX.pdf).

#### Come faccio a chiedere un'immagine?
Creare immagini vettoriali di qualità è un'operazione abbastanza lunga e faticosa. Noi di solito usiamo [asymptote](http://asymptote.sourceforge.net/). La soluzione migliore al problema delle immagini probabilmente è:
* le immagini le facciamo noi (ma può essere che ci metteremo qualche giorno)
* voi scrivete la soluzione, facendo riferimento anche alle immagini (che non ci saranno ancora), poi mano a mano che ne avete bisogno aprite una issue su questo progetto, in cui descrivete che cosa vorreste (magari fate upload di uno schizzo a penna se vi sentite artistici), e noi ve la produciamo.

#### Mi sono accorto di non sapere risolvere il problema in modo ottimo, cosa faccio?
Di nuovo, don't panic. Queste cose succedono e non dovete vergognarvene. Conviene che apriate una issue (in cui indicate chiaramente il nome del problema, quindi con un titolo chiaro del tipo "Chiarimenti soluzione lineare di trampolino").

#### Come faccio a inserire il codice colorato?
Come per le immagini, creare il codice colorato non è facilissimo. Gabriele ha scritto un beautyfier apposta per questo compito. Una volta che avete il codice definitivo della soluzione, aprite una issue apposta e Gabriele vi manda il codice da inserire in `soluzione.tex` per avere il codice colorato giusto.

#### Come faccio a inserire una nuova sezione?
Puoi creare una nuova sezione (per organizzare meglio la tua soluzione o per crearne una per il codice) in due passaggi: prima definisci un comando (per es. `\NlogNVeloce`) scrivendo una cosa simile a:

`\createsection{\NlogNVeloce}{{\small{$\blacksquare$}} \normalsize Una soluzione $O(N \log N)$ efficiente}`

E poi al momento giusto usi il comando (che crea una sezione), semplicemente scrivendo `\NlogNVeloce`.

#### Non conosco il C++11, cosa posso fare?
Se conosci il C++, il problema quasi non si pone. Scrivi il codice in C++ e ci mettiamo un attimo a renderlo più "C++undicioso".

Se non conosci il C++ ma solo C o Pascal, la faccenda si complica. Probabilmente la cosa migliore è aspettare fino all'ultimo a scrivere il codice (te lo scriviamo noi).

### La soluzione è pronta
// TODO