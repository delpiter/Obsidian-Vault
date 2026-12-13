> L'evoluzione dei *meccanismi di attenzione* ha portato all'architettura **transformer**.

> [!hint] Attenzione
> Un ***meccanismo di attenzione*** è un meccanismo con il quale quando valuto un token, a quali altri token devo *fare attenzione* e quali sono da *ignorare*.

L'elemento chiave sono i layer self-attention che mettono in relazione tra loro le parole nella frase per meglio specificarne la semantica.

I ***transformers*** sono utilizzati nella maggior parte di applicazioni di [[Natural Language Processing]].

## Architettura
---
> I modelli più recenti per la gestione di sequenze sono basati su architettura transformer semplificata *decoder-only*.

> [!abstract] Architettura Colonnare
> Come in tutte le [[Recurrent Neural Network]] per sequenze: i pesi sono *condivisi* da tutte le ***colonne*** e la generazione è ***autoregressiva***.

Per ogni colonna il residual stream veicola le informazioni dal livello di input a quello di output.
Per ogni layer:
- Un `MLP` semplice che può leggere e scrivere solo sul proprio residual stream.
- Un modulo ***Attention*** che può leggere informazioni dai residual stream di tutti i token precedenti e scrivere sul proprio residual stream.

![[LargeLanguageModels.png]]

Ogni ***residual stream*** può essere visto come un *canale di informazione* ad elevata capacità.

I ***moduli di Attention*** e `MLP` possono leggere/scrivere da/su sottospazi dei residual stream anche senza inferire con l'informazioni già presente.

> [!caution] Comunicazione tra Layer
> I layer comunicano tra loro scrivendo e leggendo nello stesso sottospazio di un residual stream (sottospazi in *overlapping*).

I layer possono rimuovere informazioni dallo stream leggendo in un sottospazio e ***scrivendo la versione negativa*** di ciò che ha letto.

> [!question] Dove sono i Pesi?

In una singola colonna di un `LLM` di medie dimensioni ci sono circa $90$ miliardi di parametri e $100$ layers:
- I pesi sono *condivisi tra colonne diverse*, ***non dipendono dalla lunghezza del prompt***.
- Trascurando encoding e decoding ci sono $900$ milioni di *parametri per layer*.
- Una tipica divisione è $2/3$ ($600$ milioni) per il blocco `MLP` e $1/3$ per il modulo ***attention***.

### Transformers vs RNN
> [!hint] Il transformer migliora significativamente due aspetti:

- ***Meccanismo di Attention*** (*globale*) non diluisce informazioni durante la propagazione.
- Tutte le celle dello stesso livello possono essere elaborate in parallelo, perché non dipendono dalle precedenti nello stesso livello ma da quelle del livello precedente.

### Large Language Models
> [!info] 
> Un `LLM` è un *modello linguistico autoregressivi* di enormi dimensioni addestrati su ***grandi corpus di testo***, tra cui news, libri, articoli, codice, etc...

L'efficacia dell'architettura dei ***transformers*** della tecnica di addestramento (next token prediction) e il fattore scala hanno portato a risultati ben oltre le aspettative.
- Non solo nel `NLP` ma anche in altri campi come il problem solving, reasoning, coding, etc...

> Alcuni numeri di modelli allo stato dell'arte nel 2025:
- Numero di parametri: $100$-$2000$ ***miliardi***
- Corpus di addestramento: $10000$-$100000$ ***miliardi di token*** (rapporto di almeno `20:1` rispetto ai parametri).
- Costo di addestramento: $100$-$500$ milioni di dollari (migliaia di `GPU` impiegate per mesi).

#### Next Token Prediction
> [!help] Training
> La ***Next Token Prediction*** è la parte più corposa dell'addestramento di un `LLM`.

Si compone di tre fasi principali:
> 1. ***Pre-training***:

Il modello impara a predire il token successivo su enormi quantità di testo.
- Si ottiene facendo scorrere sul testo una finestra di lunghezza fissa.
- Acquisisce grammatica, conoscenze generali e capacità di ragionamento di base, ma è solo un "*completatore di testo*": se gli fai una domanda, potrebbe continuare con altre domande invece di risponderti.

![[NextTokenPrediction.png]]

> 2. ***Fine-tuning supervisionato (SFT, o instruction tuning)***

Il modello viene addestrato ulteriormente su un insieme più piccolo di esempi di alta qualità, scritti o selezionati da persone, nel formato ***istruzione → risposta***.
- Così *impara a comportarsi da assistente*, seguendo le richieste e rispondendo nel formato giusto.

> 3. ***Allineamento***:

Si rifinisce il comportamento del modello perché sia utile, onesto e sicuro, e rispecchi le preferenze umane.

#### Document Embedding
> Usato in applicazioni che richiedono di individuare analogie o raggruppare testi per [[Pulizia dei Dati#Similarità tra record|similarità]].

> [!tldr] Idea
> Si utilizza un `LLM` per estrarre un vettore di feature semanticamente significative da ciascun testo (***embedding***).

Si possono poi calcolare distanze e/o ***applicare algoritmi di*** [[Clustering]] agli embedding.

> Operativamente
- Dato un archivio di documenti posso usare l'`LLM` per pre calcolare l'embedding e memorizzarli in archivio locale.
- Dato un ***nuovo documento*** posso eseguire ricerche di similarità rispetto a quelli in archivio, estraendo l'embedding del solo nuovo documento e confrontandolo con quelli memorizzati.

###### Esempio
> Voglio usare un `LLM` per rispondere a domande su un macchinario aziendale per il quale esiste un manuale d'uso di $1000$ pagine.

> [!caution] Data Indexing

1. Si suddivide il manuale in ***chunk*** parzialmente sovrapposti.
2. Di ciascun chunk si calcola l'*embedding* usando un `LLM` "$A$" e si crea un indice.
3. Data una ***query in linguaggio naturale***, si calcola l'embedding della query con $A$ e si *identificano chunk simili*.
4. Si sottopone ad un `LLM` "$B$" la query inserendo nel prompt il **testo relativo ai soli chunk simili**.

$A$ può essere un `LLM` leggero, mentre $B$ un `LLM` allo stato dell'arte.
