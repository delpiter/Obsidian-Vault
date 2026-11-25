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


> [!quote] A parole
> Come per `PCYK` ma al posto di tenere la massima probabilità mantengo la ***somma delle probabilità***.

I ***backpointers*** visualizzano la foresta di alberi $T$ di cui è stata calcolata la probabilità $P(T)$.