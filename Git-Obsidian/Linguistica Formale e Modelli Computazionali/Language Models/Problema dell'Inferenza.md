## L'inferenza nei Modelli Generativi
---
> [!cite] Definizione
> Il problema dell'inferenza riguarda la difficoltà di risalire ai **valori nascosti** a partire dai *dati osservati*.

Per una [[Grammatiche Probabilistiche|PCFG]] è il ***parsing*** di una frase: considerare tutti i modi possibili di generarla, inferendo l'*albero sintattico più probabile*.

Per [[Language Models#Mixture of Bag Of Words Model|Mixture of BoW]] è classificare una frase: inferire la *categoria più probabile*.

Per gli [[Hidden Markov Model]] è considerare tutti i modi di generare una sequenza di osservazioni per inferire la *sequenza di categorie più probabili*.

### Concetti di Base
> [!abstract] Maximum A Posteriori
> Il `MAP` ***inference task*** richiede di inferire la *struttura nascosta più probabile*.

Per le `PCFG` è l'albero sintattico, data una stringa $w$ osservata.

> [!hint] Posterior Probability Distribution
> La `PPD` ***inference task*** richiede di inferire la *distribuzione di probabilità* su tutte le strutture nascoste possibili.

In altre parole chiedo la distribuzione di [[../../Matematica Discreta e Probabilità/Probabilità/2 - Unione di Eventi#Probabilità Condizionata|probabilità condizionata]].

Tecnicamente c'è un terzo problema più basico:

> ***Observed String Probability*** $P(w)$ *inference task*
- Inferire la probabilità totale di generare attraverso tutte le possibili strutture nascoste la stringa osservata $w$.

Per le `PCFG` non è altro che la somma delle probabilità di tutti gli  alberi sintattici che generano $w$.
- Anche chiamata [[../../Machine Learning/Clustering/Expectation Maximization#Idea|likelihood]] di $w$ del modello.

##### Esempio
> Nell'[[Grammatiche Probabilistiche#Esempio Ambiguità|esempio delle PCFG]] con la frase "*I can fish*"

Abbiamo mostrato che $Tree_{G}(w)=\{ T_{1},T_{2} \}$ con le relative probabilità.

La `MAP` inference task, formalmente inferisce l'***albero sintattico più probabile***.
$$
T'=\arg\max_{T\in Tre e_{G}(w)}P_{G}(T)
$$
- In generale la cardinalità di $Tree_{G}(w)$ (il numero di alberi sintattici che generano $w$) cresce in maniera esponenziale sulla base della lunghezza di $w$.

La `PPD` inference task, invece cerca la probabilità condizionata di ciascun albero sintattico $T$ che genera $w$, dato $w$.

In pratica si devono trovare $\frac{P_{G}(T_{1})}{P_{G}(w)}$ e $\frac{P_{G}(T_{2})}{P_{G}(w)}$ sapendo che $P_{G}(w)=P_{G}(T_{1})+P_{G}(T_{2})$

Formalmente, ***inferisce*** per un qualsiasi albero $T\in Tree_{G}(w)$
$$
P_{G}(T\mid w) = \frac{P_{G}(T)}{P_{G}(w)}
$$
- $P_{G}(w)$ si calcola sommando le probabilità di ciascun albero sintattico che genera $w$, che in generale cresce in maniera esponenziale sulla lunghezza di $w$.

> [!hint] Osservazione
> La `MAP` inference task inferisce correttamente l'albero sintattico $T'$ con la ***massima probabilità condizionale***.

Infatti:
$$
T'=\arg\max_{T\in Tre e_{G}(w)}P_{G}(T)=\arg\max_{T\in Tre e_{G}(w)}\frac{P_{G}(T)}{P_{G}(w)}
$$
### Algoritmi
> Come per l'algoritmo [[../Linguistica Formale/Grammatiche e Linguaggi Liberi dal contesto#Algoritmo CYK|CYK]] anche le sue varianti probabilistiche richiedono che la `PCFG` sia in [[../Linguistica Formale/Forma Normale di Chomsky|Forma Normale di Chomsky]].

Per ogni `PCFG` ***consistente*** $G$ tale che $P_{G}(\epsilon)=0$ esiste una `PCFG` $G'$ equivalente in ***forma normale di Chomsky***.

> [!warning] Attenzione
> A differenza delle `CFG` normali, in una `PCFG` non è possibile eliminare le ***variabili non generanti***. ([[Grammatiche Probabilistiche#Condizioni Necessarie|motivazione]]).

Ci sono due algoritmi molto simili a `CYK` per risolvere in tempo polinomiale i due problemi di inferenza.

> [!Notazione] 
> $Tree_{G}(t_{i},t_{i+1},\dots,t_{j})$ è l'insieme di [[../Linguistica Formale/Grammatiche e Linguaggi Liberi dal contesto#Alberi Sintattici|alberi sintattici]] $T$ che hanno una qualsiasi variabile come radice $root(T)=A$ (anche diversa da $S$) che genera la sottostringa $t_{i}t_{i+1}\dots t_{j}$.

## Algoritmo Probabilistic Cocke-Younger-Kasami
---
> L'algoritmo si basa sullo stesso concetto del [[../Linguistica Formale/Grammatiche e Linguaggi Liberi dal contesto#Algoritmo CYK|CYK]], ma con un accorgimento sulle probabilità.

> [!info] Mantenimento delle probabilità
> 

$$
\begin{array}{|lllll}
X_{13} & & \\ 
X_{12} & X_{23} & \\ 
X_{11} & X_{22} & X_{33} \\
\hline
t_{1} & t_{2} & t_{3}
\end{array}
$$
Ciascuna variabile $A\in X_{ij}$ è associata con la ***probabilità***: 
$$\max_{T\in Tre e_{G}(t_{i},t_{i+1},\dots,t_{j}):root(T)=A}P_{G}(T)$$
- "La probabilità massima dell'albero sintattico $T$ con $A$ come radice".


> [!quote] A parole
> Quando calcolo il nuovo insieme $X_{ij}$, al posto di mantenere tutti i backpointers che partono dalla variabile, mantengo solo quello con ***probabilità massima***.
## Algoritmo Inside
---
> L'algoritmo ***inside*** esegue l'***observed string probaability task***.

È un'altra variante probabilistica dell'algoritmo `CYK` che *inferisce efficientemente la probabilità*:
$$
P_{G}(w)=\sum_{T\in Tr ee_{G}}P_{G}(T)
$$
> [!info] Mantenimento della Probabilità

$$
\sum_{T\in Tre e_{G}(t_{i},t_{i+1},\dots,t_{j}):root(T)=A}P_{G}(T)
$$

![[attachements/InsideAlgorithm.png]]

> [!quote] A parole
> Come per `PCYK` ma al posto di tenere la massima probabilità mantengo la ***somma delle probabilità***.

I ***backpointers*** visualizzano la foresta di alberi $T$ di cui è stata calcolata la probabilità $P(T)$.

### Inferenza con Bayes
> Per risolvere il problema dell'inferenza è possibile utilizzare la [[2 - Unione di Eventi#Formula di Bayes|formula di Bayes]].

Poiché $P(Categ,w)=P(Categ)P(w\mid Categ)$, la distribuzione di probabilità a posteriori può essere scritta come:
$$
P(Categ\mid w)=\displaystyle{\frac{P(Categ)P(w\mid Categ)}{P(w)}}
$$


> [!cite] Naive Bayes
> Dato che $P(w\mid Categ)=\prod_{i=1}^{N(w)}P(t_{i}\mid Categ)$ con $N(w)=N+1$, $w=t_{1:N}$ e $t_{N+1}=<EOS>$, possiamo dire:
> $$P(Categ\mid w)=\displaystyle{\frac{P(Categ)\prod_{i=1}^{N(w)}P(w\mid Categ)}{P(w)}}$$


Il termine Naive deriva dal fatto che la formula si basa su una assunzione di indipendenza, ***spesso non realistica***.

### Modelli discriminativi
> Diverso da un modello [[Language Models#Language Model|generativo]].

> [!tldr] Idea 
> Un ***modello discriminativo*** è specializzato nella task della classificazione cioè, dato un *dato* nel dataspace, valutare la sua classificazione.
> 

Un modello discriminativo ***non può generare*** parole casuali rappresentati di una categoria.

## Inferenza negli HMM
---
> Prendiamo come esempio di [[Hidden Markov Model]] il seguente:

![[HiddenMarkovModel.png]]

La probabilità di generazione di una stringa $w=0_{1:N}$ è data da:
- Una sequenza di osservazioni tramite una sequenza di stati $Seq=Categ_{1:N}$

$$
P(Seq,w)=P(Seq)P(w\mid Seq)=P(Seq)\prod_{i=1}^{N(w)}P(o_{i}\mid Categ_{i})
$$

> Prendiamo come esempio la sequenza $w=true\ false\ true\ true$

La possiamo generare con la sequenza di stati:
- $Seq=Sunny \to Sunny \to Rainy \to Rainy$

La probabilità di generazione è
$$
\underbrace{ 0.7\cdot0.8 \cdot 0.2 \cdot 0.6 }_{ \text{P(Seq)} }\cdot \underbrace{ 0.2 \cdot 0.8 \cdot 0.9 \cdot0.9 }_{ \text{P(Observ)} } =0.00870912
$$

> [!tldr] Map Inference Task
> $Seq'=\arg\max_{Seq\in Seq(w)}P(Seq,w)$

> [!tldr] PPD Inference Task
> Inferisce la probabilità di una qualsiasi sequenza data una sequenza di osservazioni $w$.
> Cerco $P(w)=\sum_{Seq\in Seq(w)}P(Seq,w)$

In alcune task la `PPD` può essere marginalizzata incentrandosi su alcune componenti della sequenza $Seq$ che può generare $w$.

> [!warning] il numero di sequenze da ***calcolare esplode esponenzialmente***  con $\mid Seq(w)\mid=2^{4}$.
### Algoritmo di Viterbi
> L'algoritmo di Viterbi esegue il ***Map Inference task***.

Algoritmo simile all'algoritmo `PCYK`, inferisce efficientemente le sequenze di stati $Seq'$ tale che la probabilità di generare $w$ attraverso $Seq'$ è massima

> [!caution] Complessità Computazionale
> La ***complessità computazionale*** dell'algoritmo di Viterbi è $O(n)$ con $n=|w|$

L'algoritmo sfrutta la [[Hidden Markov Model#Probabilità di una sequenza di osservazioni|notazione]] degli `HMM`.


> [!tldr] Idea
> Definiamo una "cella" per ***ciascuna osservazione***, in ogni cella metteremo *tutti gli stati possibili* dell'`HMM`.

Nella cella $i$-esima uno stato $Categ$ è associato con:
$$
\max_{Seq\in Seq(o_{1},o_{2},\dots,o_{i}):last(Seq)=Categ}P(Seq,o_{1},o_{2},\dots o_{i})
$$
- La probabilità *massima* di generare il prefisso di lunghezza $i$ delle osservazioni, attraverso una sequenza $Seq$ il cui stato finale è $Categ$.

Denotiamo la formula con:
$$
Viterbi(o_{1},o_{2},\dots,o_{i},Categ)
$$

> [!quote] A parole
> Contiene la probabilità raggiunta dalla ***sequenza di stati migliore*** che finisce con $Categ$. 

> ***Procedimento***

1. Nella prima cella per ciascuno stato consideriamo (in $\color{red}{\text{rosso}}$) la probabilità iniziale dello stato.
![[ViterbiExample.png]]

2. Valutiamo la sua probabilità considerando anche la **probabilità di emissione dell'osservazione**.
![[ViterbiExample2.png]]

3. Nelle celle successive, per *ciascuno stato*:
	1. Consideriamo ($\color{red}{\text{rosso}}$) la massima probabilità basandosi solo sulle transizioni precedenti.

![[ViterbiExample3.png]]

2. Poi aggiorniamo la probabilità considerando anche la probabilità di emissione dell'osservazione.

![[ViterbiExample5.png]]

![[ViterbiExample6.png]]

E così via, fino a ***riempire tutte le celle***.
...
![[ViterbiExampleFinal.png]]

> [!hint] Backpointer
> Nell'implementazione manteniamo un ***backpointer*** che ci permette di seguire il percorso al predecessore scelto.

Quando l'algoritmo conclude, abbiamo costruito la migliore sequenza per ogni stato di ciascuna cella.

Nell'esempio:
- La sequenza che finisce con `Rainy`, ha probabilità: $0.00870912$ (massima)
- La sequenza che finisce con `Sunny`, ha probabilità: $0.00229376$


> [!done] Conclusione
> La massima probabilità di generazione di $w$ tramite una sequenza $Seq$ è:
> $$\max_{Categ\in Q}Viterbi(o_{1},\dots,0_{N},Categ)$$
> Con $N$ lunghezza della sequenza di osservazioni.

Data la probabilità massima, possiamo costruire la sequenza $Seq$ attraverso *i backpointers*.
![[ViterbiBackpointers.png]]

> [!hint] Osservazione
> Dati:
> - La bassa probabilità di cambiamenti atmosferici da un giorno ad un altro
> - Il fatto che la seconda osservazione è falsa
> - L'alta probabilità iniziale che il primo giorno sia `Sunny`
> 
> Una singola osservazione $true$ **non è sufficiente** per cambiare da `Sunny` a `Rainy`, si necessita di ***almeno due osservazioni*** $true$ ***consecutive***.

### Forward Algorithm
> L'algoritmo forward esegue l'***observed string probability inference task***.

Inferisce efficientemente la probabilità
$$
P(w)=\sum_{Seq\in Seq(w)}P(Seq,w)
$$
> [!caution] Complessità Computazionale
> La ***complessità computazionale*** dell'algoritmo di Viterbi è $O(n)$ con $n=|w|$

L'idea è simile a quella di ***Viterbi***.


Nella cella $i$-esima uno stato $Categ$ è associato con:
$$
\sum_{Seq\in Seq(o_{1},o_{2},\dots,o_{i}):last(Seq)=Categ}P(Seq,o_{1},o_{2},\dots o_{i})
$$
- La probabilità *complessiva* di generare il prefisso di lunghezza $i$ delle osservazioni, attraverso una sequenza $Seq$ il cui stato finale è $Categ$.

Denotiamo la formula con:
$$
Forward(o_{1},o_{2},\dots,o_{i},Categ)
$$
> [!quote] A parole
> Contiene la probabilità raggiunta da ***tutte le sequenze di stati*** che finiscono con $Categ$.

> ***Procedimento***

1. Nella prima cella per ciascuno stato consideriamo la *probabilità iniziale* dello stato.
2. Valutiamo la sua probabilità considerando anche la **probabilità di emissione dell'osservazione**.
3. Nelle celle successive, per *ciascuno stato*:
	1. Consideriamo la ***somma*** delle probabilità basandosi solo sulle transizioni precedenti.
	2. Poi aggiorniamo la probabilità considerando anche la probabilità di emissione dell'osservazione.

![[ForwardExample.png]]

![[ForwardExample2.png]]
- Esempio di step con somma di tutte le tracce che finiscono con $R$

E così via, fino a ***riempire tutte le celle***.

Quando l'algoritmo conclude, abbiamo costruito ***tutte le sequenze*** raggruppate per lo stato con cui finiscono.

Nell'esempio:
- La sequenza che finisce con `Rainy`, ha probabilità: $0.022799$
- La sequenza che finisce con `Sunny`, ha probabilità: $0.008104$

> [!done] Conclusione
> La probabilità di generazione della sequenza di osservazioni è:
> $$\sum_{Categ\in Q}Forward(o_{1},\dots,0_{N},Categ)$$
> Con $N$ lunghezza della sequenza di osservazioni.

### Filtering
> In alcune task la ***distribuzione di probabilità a posteriori*** è marginalizzata.

Si marginalizza concentrandosi su un qualche componente di una sequenza $Seq$ che può generare $w$.

> [!cite] Definizione
> Il filtering si concentra sull'ultimo stato, inferendo la distribuzione di probabilità a posteriori sull'ultimo stato ($last(Seq)$) della sequenza $Seq\in Seq(w)$
> $$P(Categ\mid w)=\displaystyle{\frac{P(w,Categ)=\sum_{Seq\in Seq(w):last(Seq)=Categ}P(Seq,w)}{P(w)}}$$

> Nell'esempio ***sunny/rainy***
- Si può vedere come la fiducia che nell'ultima cella sia ***sunny*** o ***rainy***.


> [!tldr] Idea
> Si usa l'algoritmo ***forward***, la somma delle probabilità finali per ciascuno stato, rappresenta il ***divisore normalizzante***.

Il filtering ritorna l'ultimo stato delle ***probabilità a posteriori normalizzate***.

> In realtà il filtering si può definire a ***qualsiasi step dell'algoritmo***.
- Definito su un qualsiasi prefisso di lunghezza $i$ della sequenza di osservazioni $o_{1},o_{2},\dots,o_{i}$

$$
P(Categ\mid o_{1},o_{2},\dots,o_{i})=\displaystyle{\frac{Forward(o_{1},o_{2},\dots,o_{i},Categ)}{P(o_{1},o_{2},\dots,o_{i})=\sum_{Categ'\in Q} Forward(o_{1},o_{2},\dots,o_{i}, Categ)}}
$$

In qualunque caso la fiducia che sia `Sunny` o `Rainy` si basa **solo** sulle osservazioni ***attuali*** e ***passate***.
- Non da osservazioni future.
- Un metodo per calcolare la fiducia basandosi dalle osservazioni *presenti*, *passate* e *future* esiste e si chiama ***smoothing***.

#### Normalized Forward Algorithm
> [!hint] Osservazione
> Mentre eseguiamo il ***task dell'inferenza*** su una stringa $w$, possiamo eseguire il filtering induttivamente sui prefissi di lunghezza $i$ delle sequenze di osservazioni.

Questa è una variante del ***Forward Algorithm*** dove si normalizzano le probabilità in tutte le celle intermedie.
- Migliora la ***stabilità numerica dell'algoritmo***.
