## Sequence to Sequence
---
> Le reti feedforward (es [[Convolutional Neural Networks|CNN]], MLP, ...) operano su vettori di dimensione prefissata.

> [!Example] Esempio

Per esempio l'input è un vettore immagine e l'output un vettore di probabilità delle classi

Questo caso è rappresentato dalla sequenza ***one to one***

### Tipologie di Sequenze
> Applicazioni diverse richiedono che l'input e/o output possano essere sequenze anche di ***lunghezza variabili***.

![[SequenceTypes.png]]

> [!summary] Tipologie

> ***One to Many***
- *Image capturing*, dove l'input è una immagine e l'output una frase in linguaggio naturale che la descrive.

> ***Many to One***
- *Sentiment Analysis*, dove l'input è un testo e l'output un valore continuo che esprime il giudizio (positivo o negativo).

> ***Many to Many***
- *Language Translation*, dove l'input è una frase in inglese e l'output la versione italiana.

## Reti Ricorrenti
---
![[RecurrentNeuralNetworks.png]]

> [!tldr] Idea
> Le ***reti ricorrenti*** prevedono anche collegamenti all'*indietro* o verso lo *stesso livello*.

Ad ogni step della sequenza il livello riceve, oltre all'input $x_{t}$ anche ***il suo output dello step precedente*** $y_{t-1}$.
- Consente alla rete di basare le sue decisioni sulla storia passata (*memory effect*), su tutti gli elementi di una sequenza e sulla loro **posizione reciproca**.

###### Esempi
> *Text Processing*
- In una frase non è rilevante solo la presenza di specifiche parole ma è importante anche come le parole sono tra loro legate.

> *Video Classification*
- Se devo comprendere il linguaggio dei segni, è necessario invece analizzare le ***interrelazioni tra i frame***.

### Unfolding in Time
![[UnfoldingInTime.png]]


> [!help] Cella
> Una ***cella*** è una parte di rete ricorrente che preserva uno *stato* interno $h_{t}$ per ogni istante temporale.
> $h_{t}$ dipende dall'input $x_{t}$ e dallo stato precedente $h_{t-1}$.

È costituita da un ***numero prefissato di neuroni***.
- Può essere vista come un *layer*

Per poter addestrare una `RNN` è necessario eseguire l'*unfolding* o *unrolling in time*, stabilendo a priori il numero di passi temporali su cui effettuare l'analisi.

Di fatto una `RNN` unfolded su $20$ step equivale a una `DNN` feed forward con $20$ livelli.
#### Basic Cell
> [!important] Basic Cell
> In una cella base di `RNN` lo stato $h_{t}$ dipende dall'input $x_{t}$ e dallo stato precedente $h_{t-1}$

$$h_{t}=\phi(x_{t}^{T}\cdot W_{x}+h_{t-1}^{T}\cdot W_{y}+b)$$

Dove:
- $W_{x}$ e $W_{y}$ sono i vettori dei pesi e $b$ il bias da apprendere.
- $\phi$ è la [[Git-Obsidian/Machine Learning/Reti Neurali/Neurone#Funzioni di Attivazione|funzione di attivazione]].

L'output $y_{t}$ corrisponde allo stato $h_{t}$

Le *celle base* hanno difficoltà a ricordare input di step lontani:
- Per risolvere questo problema sono state proposte celle più evolute.

#### Long Short Term Memory
![[LSTM.png]]


> [!tldr] Idea
> In una cella `LSTM` lo stato $h_{t}$ è suddiviso in due vettori $h_{t}$ e $c_{t}$

$h_{t}$ è lo stato (o *memoria*) a breve termine
- Anche in questo caso uguale all'output della cella $y_{t}$.

$c_{t}$ è uno stato (o *memoria*) a ***lungo termine***.

La cella apprende durante il training cosa è importante dimenticare (***forget gate***) dello stato passato $c_{t-1}$ e cosa estrarre e aggiungere dall'input corrente $x_{t}$.

Per il calcolo dell'output $y_{t}=h_{t}$ si combina l'input corrente (***output gate***) con *informazioni estratte dalla memoria a lungo termine*.

#### Gated Recurrent Unit
![[GRU.png]]

> [!tldr] Idea
> Una `GRU` è una versione semplificata di `LSTM`, che cerca di *mantenere i vantaggi* ***riducendo i parametri e la complessità***.

Le principali semplificazioni sono:
- Un solo ***stato di memoria*** $h_{t}$
- Un solo ***gate*** (con logica invertita) per quantificare quanto dimenticare e quanto aggiungere
	- Se necessario aggiungere, prima devo dimenticare.

## Deep Recurrent Neural Network
---
![[DeepRNN.png]]

In figura una `RNN` costituita da tre layer (*stacked*)
- A destra la versione unfolded su $t+1$ step.

> [!info] 
> Gli **output di un livello** sono gli **input del livello successivo**.

Se l'input sono immagini, i vettori $x_{t}$ non corrispondono ai pixel ma a feature di alto livello estratte da una `CNN`.

Se l'input sono parole i vettori $x_{t}$ sono il risultato di ***word embedding***.

>[!abstract] Classificazione/Regressione su serie temporali con DRNN
> Un semplice `MLP` è collegato al vettore $y_{t}$

Nel caso di classificazione, tanti neuroni di output quante sono le classi.

Nel caso di regressione, tanti neuroni quante sono le prediction ahead.
- Es. Uso tre neuroni per predire $t+1$, $t+2$ e $t+3$.

##### Dati Statici e Dinamici
> Talvolta solo un sottoinsieme dei dati disponibili varia nel time frame considerato (***dati dinamici***).

Altri dati (***statici***) definiscono il contesto. 

>[!example] Esempio: Informazioni di base di un paziente (dati statici)

L'evoluzione dei suoi livelli di glucosio sono i dati dinamici.

Come si può modellare il sistema:
1. Si replicano i dati statici in tutte le osservazioni (da $x_{0}$ a $x_{t}$): *poco efficiente*
2. Si forniscono i dati statici come input al `MLP` finale: il modello ricorrente *non è influenzato* da essi
3. Si utilizzano i ***dati statici per definire lo stato hidden*** $h$ di ***ingresso***
	1. Non è più inizializzato a $0$
	2. Si crea un modello encoder-decoder dove l'encoder opera su un solo istante temporale e produce il contesto per il decoder.

