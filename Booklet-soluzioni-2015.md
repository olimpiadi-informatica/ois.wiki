## Booklet soluzioni 2015

### Scadenze e date importanti

### Come scrivere le soluzioni

#### Esempi dagli anni passati

#### Linee guida

### Preliminari

#### Passo 0a. Iscriversi a github e "watchare" il progetto
Chi non è ancora iscritto a github (questo sito), deve farlo per poter lavorare al progetto. Quando vi siete iscritti e loggati, tornare alla pagina del progetto e cliccate su "Watch", in modo da essere notificati di ogni discussione/cambiamento/pull request e così via.

#### Passo 0b. Iscriversi a ShareLatex
Iscrivetevi a ShareLatex (è gratis ovviamente). Potete farlo da [qui](https://www.sharelatex.com/register).
Una volta iscritti loggatevi e passate al passo 1.

*Nota*: Se siete più esperti, potete invece usare un vostro compilatore LaTeX (ma comunque ShareLatex è gratis e funziona bene, quindi perchè no?).

### Aprire il progetto

#### Passo 1. Aprite il template di progetto ShareLatex (SL)
Cliccate su questo [link](https://it.sharelatex.com/templates/54fa0c010de550c409f3ad12). Si dovrebbe aprire una pagina di SL in cui potete "clonare" il template.

Questo è il contenuto della cartella del template:
* `locale/italian.tex` non toccate
* `cms-contest.cls` questo file nuoce alla salute, non volete davvero leggerlo, fidatevi
* `main.tex` questo è il file principale che dovrete compilare
* `testo.tex` questo è un file "finto". Dovrete cancellarlo e sostituirlo col file del testo (più dettagli dopo)
* `soluzione.tex` questo è il file che dovrete riempire

Questo è uno screen di quello che vedo io quando clono il template:
![SL1](http://s16.postimg.org/h2d0qyeat/SL1.png)

#### Passo 2. Aggiungere il testo vero al progetto
La prima cosa da fare è eliminare il file `testo.tex`. Potete farlo dalla freccina rossa che compare quando selezionate il file:
![SL2](http://s30.postimg.org/vsm2luu6p/SL2.png)

A questo punto scaricate da github il file `italian.tex` del problema su cui state lavorando e caricatelo su SL. Rinominatelo infine in `testo.tex`.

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

#### Non conosco il C++11, cosa posso fare?
Se conosci il C++, il problema quasi non si pone. Scrivi il codice in C++ e ci mettiamo un attimo a renderlo più "C++unidicioso".

Se non conosci il C++ ma solo C o Pascal, la faccenda si complica. Probabilmente la cosa migliore è aspettare fino all'ultimo a scrivere il codice (te lo scriviamo noi).

### La soluzione è pronta
// TODO