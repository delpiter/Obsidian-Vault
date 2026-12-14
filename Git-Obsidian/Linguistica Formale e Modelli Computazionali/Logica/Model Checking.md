## Logiche Temporali
---
> [[Logica di Base|Logiche]] classiche considerano un unico mondo sul quale esprimere le proprietà.

> [!tldr] Le ***logiche temporali*** permettono di esprimere ***proprietà temporali***

I "*mondi*" considerati corrispondono a diversi momenti temporali.
Possono esistere diversi modi per mettere in relazione i "mondi".

### Sequenze Lineari
> Una sequenza ***linar time*** di mondi è una sequenza di insiemi di proposizioni che indicano fatti *veri in quell'istante temporale*.

> [!cite] Linear Temporal Logic
> La ***linear temporal logic*** estende la [[Logica Proposizionale]] con operatori per specificare proprietà su *sequenze linear time di mondi*.
#### Sintassi
> La sintassi di un `LTL` si definisce tramite una [[Grammatiche e Linguaggi Liberi dal contesto|CFG]].

$$
\begin{align}
\psi,\varphi \to & p\mid \top \mid \bot \mid \\
& \neg \varphi \mid\\
& \varphi\land \psi \mid \varphi \lor \psi \mid\\
& \circ \varphi \mid\\
& \square \varphi \mid\\
& \Diamond \varphi\mid \\
& \varphi \mathcal{U} \psi
\end{align}
$$

#### Modelli: Sequenze di Mondi
> Si considerino formule di `LTL` che utilizzano proposizioni $p \in P$.

> [!cite] Definizione
> Un ***modello*** $\pi$ è una sequenza finita $\pi_{1},\pi_{2},\pi_{3},\dots$ di *mondi* dove $\pi_{i}$ è una funzione $\pi_{i}:P\mapsto \{ T,F \}$

![[LTLModels.png]]

- Gli insiemi rappresentano l'insieme delle proposizioni vere nello stato.

#### Semantica
> La semantica dell'`LTL` è praticamente uguale a quella proposizionale, al di fuori di una precisione.

- $\pi\vDash p \iff \pi_{1}(p)=T$
- $\pi\vDash \top$
- $\pi\nvDash \bot$
- $\pi\vDash \neg\phi \iff$ *not* $\pi\vDash\phi$
- $\pi\vDash \phi \land \phi' \iff \pi\vDash \phi$ *and* $\pi\vDash \phi'$
- $\pi\vDash \phi \lor \phi' \iff \pi\vDash \phi$ *or* $\pi\vDash \phi'$
- $\pi\vDash \to \lor \phi' \iff \pi\vDash \phi$ *implica* $\pi\vDash \phi'$
#### Operatori Logici
![[Analizzare i Sistemi#Always $ Box$ (globalmente)]]


> [!tl;dr] Semantica

$$
\pi\vDash \square  \varphi\iff \forall  i\geq 1 \quad \pi^{i}\vDash \varphi
$$

***Esempi***
$$
lottery-win \implies \square rich
$$

![[Analizzare i Sistemi#Eventually $ Diamond$ (prima o poi)]]

> [!tl;dr] Semantica

$$
\pi\vDash \Diamond \varphi\iff \exists i\geq 1 : \pi^{i}\vDash \varphi
$$
***Esempi***
$$
\begin{align}
(\neg resigned \land sad) &\implies \Diamond famous \\
sad &\implies \Diamond happy \\
send &\implies \Diamond receive
\end{align}
$$
##### Next: $\circ$
> [!abstract] Definizione
> La formula $\circ p$ è vera in uno stato $s$ di un'esecuzione **se solo se** $p$ è vera nel ***prossimo*** momento temporale (stato che segue $s$).

> **Sinonimo** $X \, p$  (ne*X*t)

Usato per indicare proposizioni vere nel ***prossimo istante temporale***.

> [!tl;dr] Semantica

$$
\pi\vDash \circ \varphi\iff\pi^{2}\vDash \varphi
$$
Con $\pi^{i}$ si rappresenta la sequenza infinita ottenuta da $\pi$ partendo dal mondo $i$-esimo.

***Esempi***
$$
\begin{align}
(sad \land \neg rich)&\implies \circ sad \\
((x=0)\land  add3) &\implies \circ (x=3)
\end{align}
$$

##### Until: $\mathcal{U}$
> [!abstract] Definizione
> La formula $q \, \mathcal{ U}\,p$ significa che $q$ è vera fino a che non lo è $p$.

Usata per mettere in ***relazione due proposizioni***, una ***vera ora*** ed in *tutti i momenti successivi* fino ad un momento in cui ***è vera la seconda***.

> [!tl;dr] Semantica

$$
\begin{align}
\pi\vDash \varphi\; \mathcal{U} \;\psi\iff &\exists i\geq 1:\pi^{i}\vDash \psi  \\
& \forall j=1,\dots,i-1 \quad \pi^{j}\vDash \varphi 
\end{align}
$$
***Esempi***
$$
\begin{align}
start\_lecture &\implies talk\; \mathcal{U} \;end\_lecture \\
born &\implies alive \; \mathcal{U} \;dead \\
request&\implies reply \; \mathcal{U} \;acknowledgement
\end{align}
$$
##### Esempio di utilizzo
> Modelliamo un sistema in cui si richiede l'esecuzione di un *task*.

Tale richiesta viene:
- Ricevuta
- Elaborata
- Eseguita
$$
\begin{align}
& \square (requested\implies \Diamond received) \\
& \square (received \implies \circ processed) \\
& \square (processed \implies\Diamond \square done)
\end{align}
$$

> [!done] In tale sistema se si richiede l'esecuzione del task, questo sarà sicuramente eseguito

Formalmente, la seguente proprietà, per tale sistema è falsa:
$$
requested \land \square \neg done
$$

#### Operatori Minimali
> Always e Eventually sono ***operatori duali***.

$$
\neg \square \varphi\equiv \Diamond \neg \varphi
$$

> [!quote] A parole
> $\varphi$ non vale sempre ***equivale a***  $\varphi$ prima o poi è falso.

> Eventually può essere espresso usando until.

$$
\Diamond \varphi\equiv \top \; \mathcal{U} \;\varphi
$$

> [!quote] A parole
> Prima o poi $\varphi$ è vero ***equivale a*** "vero" è vero fino a che $\varphi$ è vero.

Di conseguenza tutti gli operatori possono essere espressi usando solo ***next*** e ***until***.

#### Relazione con Operatori Classici
> **Eventually** distribuisce su *or* e **always** su *and*.

$$
\Diamond (\varphi\lor \psi)\equiv \Diamond \varphi\lor \Diamond \psi
$$

> [!quote] A parole
> Prima o poi è vero che $\varphi$ o $\psi$ sono veri ***equivale a*** prima o poi $\varphi$ è vero oppure prima o poi $\psi$ è vero.

$$
\square (\varphi\land \psi)\equiv \square \varphi \land \square \psi
$$

> [!quote] A parole
> $\varphi$ e $\psi$ sono sempre veri ***equivale a*** $\varphi$ è sempre vero e $\psi$ è sempre vero.

> Relazione con il not

$$
\begin{align}
\neg \circ \varphi&\equiv \circ \neg \varphi \\
\neg (\varphi\; \mathcal{U} \;\psi)&\equiv (\neg \psi\; \mathcal{U} \;(\neg \varphi\land \neg \psi))\lor \square \neg \psi
\end{align}
$$

> [!quote] A parole
> $\varphi$ diviene falso prima che $\psi$ sia vero oppure $\psi$ non è mai vero.

> Esempio

Prendiamo un contesto di **sistemi**:
- $\varphi$ = "il server è raggiungibile" (_up_)
- $\psi$ = "il backup è completato" (_done_)
 
La specifica $\varphi\ \mathcal{U}\ \psi$ dice:
- "*il server resta raggiungibile finché il backup non è completato (e il backup prima o poi si completa)*".

>[!question] Quando questa specifica è violata?

$\neg(\varphi\ \mathcal{U}\ \psi)$ è vera in due situazioni, che corrispondono ai due disgiunti della formula.
1. **Caso A: $\square\neg\psi$.** Il backup non si completa mai. Il server può anche restare sempre su, ma l'obiettivo non viene mai raggiunto, quindi l'until è falso.
2. **Caso B: $\neg\psi\ \mathcal{U}\ (\neg\varphi\land\neg\psi)$.** Il server va giù _prima_ che il backup sia finito.

#### Proprietà tipiche dei sistemi
![[../../Sistemi Operativi/Teoria/8 - Concorrenza#Proprietà dei Programmi Concorrenti|Safety]]

> Le proprietà di ***safety*** si esprimono tipicamente con $\square\neg\dots$

$$
\square \neg (reactor\_temp > 1000)
$$

> Le proprietà di ***liveness*** si esprimono tipicamente con $\Diamond\dots$

$$
\begin{align}
& \Diamond rich \\
& \Diamond (x>5) \\
& \square (start\implies\Diamond terminate) \\
& \square (trying \implies \Diamond critical)
\end{align}
$$
> Le proprietà di ***fairness*** si esprimono tipicamente con $\square \Diamond\dots$

$$
\square \Diamond ready \implies \square \Diamond run
$$

### LTL come frammento decidibile della logica dei predicati
> Le proposizioni $\pi_{i}(p)$ per $i\geq 1$ sono codificate tramite predicati unari su $p(i)$ su numeri naturali.

> [!hint] Info
> Una formula `LTL` $\varphi$ è ***codificata*** dalla formula $[\![ \varphi ]\!]_{s(z)}$, dove:

- $[\![ p ]\!]_{t}=p(t)$
- $[\![ \circ\varphi ]\!]_{t}=[\![ \varphi ]\!]_{s(t)}$
- $[\![ \Diamond\varphi ]\!]_{t}=\exists t': t'\geq t\land [\![ \varphi ]\!]_{t'}$
- $[\![ \square\varphi ]\!]_{t}=\forall t' : t'\geq t \to [\![ \varphi ]\!]_{t'}$
- $[\![ \varphi\; \mathcal{U} \;\psi ]\!]_{t}=\exists t':t'\land [\![ \psi ]\!]_{t'}\land \forall t'':(t\leq t'' \land s(t'')\leq t')\to [\![ \varphi ]\!]_{t''}$

### Labeled Transition Systems
> [!cite] Definizione
> Un [[Modellazione di Sistemi Concorrenti#Approcci di modellazione|LTS]] è un [[Automi a Stati Finiti non Deterministici|NFA]] senza stati di accettazione $F$.
> Un `LTS` è una ***quadrupla***: $(Q,\Sigma,\delta,q_{0})$, con $\Sigma$ insieme di etichette (**label**).

#### Traccie 
> Una ***traccia*** di un `LTS` è una *sequenza di etichette*.

Le tracce ricordano le stringhe degli `NFA`.
- A differenza degli `NFA`, le tracce ***potrebbero non finire***.

A noi interessano le ***tracce massimali***:
- Lunghezza infinita o terminano in uno stato di *blocco* (no transizioni in uscita).

> [!cite] Definizione Formale
> Una ***traccia*** $\sigma$ di un `LTS` $(Q,\Sigma,\delta,q_{0})$ è una sequenza di *etichette* $l_{1},l_{2},\dots$ tale che esistono **stati** $q_{1},q_{2},\dots$ con $q_{i}\in\delta(q_{i-1},l_{i})$ per ogni $i=1,\dots,len(\sigma)$.

Una traccia $\sigma$ si dice ***massimale*** se la lungheza $len(\sigma)=\infty$ oppure se $q_{len(\sigma)}$ è di blocco, cioé $\delta(q_{len(\sigma)},l)=\varnothing$ per ogni $l\in\Sigma$

#### Esprimere Proprietà LTS
> In ogni stato (*mondo*) attraversato lungo una traccia, ***vale una sola proposizione***, coincidente con l'etichetta della transizione successiva.

Un `LTS` soddisfa una formula di `LTL` se ***tutte le sue tracce massimali*** soddisfano tale formula.

>[!cite] Formalmente
> Una traccia $\sigma=l_{1},l_{2},\dots$ di un `LTS` $(Q,\Sigma,\delta,q_{0})$ individua il modello $\pi$ per formule `LTL` con proposizioni su $\Sigma$ definito da:
> $$\pi_{i}(p)=T\iff i\leq len(\sigma)\land  p=l_{i}$$
> Dove $i\geq 1$ e $p\in\sigma$

Un `LTS` soddisfa una formula $\phi$ di `LTL` se i modelli $\pi$ individuati da tutte le sue tracce massimali sono tali che $\pi\vDash\phi$.

###### Esempio: Mutua Esclusione
![[MutualExclusionExample.png]]

> Analizziamo le **proprietà** del programma.


> [!hint] Safety

- Non esiste una presenza contemporanea dei due utenti in ***sezione critica***.
$$
\square (en_{1}\to (\neg en_{2}\; \mathcal{U} \;ex_{1}))\land \square (en_{2}\to(\neg en_{1}\; \mathcal{U} \;ex_{2}))
$$
> [!done] True

> [!caution] Liveness

- Ogni volta che un utente richiede di entrare, ***successivamente entrerà***.
$$
\square (re_{1}\to (\Diamond en_{1}))\land \square (re_{2}\to\Diamond en_{2})
$$
> [!done] True


> [!abstract] Fairness

- Si noti che si è sempre pronti ad accettare la request di un utente, ma siamo sicuri che la request verrà effettivamente accettata?
$$
\Diamond re_{1}\land \Diamond re_{2}
$$
> [!fail] Falso
> Controesempio: `re2-en2-ex2-re2-en2-ex2...`

#### Process Algebra
![[Finite State Processes]]

##### Composizione Parallela
> [[Finite State Processes#Interaction|Interazione tra processi]]

> [!cite] Definizione Formale
> Dati due `LTS` $A_{i}=(Q_{i},\Sigma_{i},q_{0}^{i})$, la loro composizione parallela $A_{1}\parallel A_{2}$ è l'`LTS` $(Q_{1}\times Q_{2},\Sigma_{1}\cup\Sigma_{2},\delta,(q_{0}^{1},q_{0}^{2}))$, dove $\delta$ è definita come segue:

> Per ogni $a\in \Sigma_{1}\cap \Sigma_{2}$ (caso della ***sincronizzazione***)

$$
\delta((p,q),a)=\delta_{1}(p,a)\times\delta_{2}(q,a)
$$
Cioè:
- Se $p\overset{a}{\to}p'$ e $q\overset{a}{\to}q'$ allora $(p,q)\overset{a}{\to}(p',q')$

> Per ogni $a\notin \Sigma_{1}\cap \Sigma_{2}$ (caso della ***interleaving***)

$$
\delta((p,q),a)=\delta_{1}(p,a)\times\{ q \} \text{ se } a\in\Sigma_{1}
$$
Cioè:
- Se $p\overset{a}{\to}p'$ allora $(p,q)\overset{a}{\to}(p',q)$

$$
\delta((p,q),a)=\{ q \}\times\delta_{2}(q,a) \text{ se } a\in\Sigma_{2}
$$
Cioè:
- Se $q\overset{a}{\to}q'$ allora $(p,q)\overset{a}{\to}(p,q')$

##### Hiding
> [[Finite State Processes#Hiding and Silent Action|Hiding and Silent Action]]

> [!cite] Definizione Formale
> Dato un `LTS` $A=(Q,\Sigma,\delta,q_{0})$, l'`LTS` ottenuto ***limitando il suo alfabeto*** a $\Sigma'\subseteq\Sigma$ è $A@\Sigma'=(Q,\Sigma',\delta',q_{0})$, dove $\delta'$ è definita come segue:

> Per l'azione speciale **tau** $\tau$ (*caso di azioni nascoste*).

$$
\delta'(p,\tau)=\bigcup_{a\notin\Sigma'}\delta(p,a)
$$
Cioè:
- Se $p\overset{a}{\to}p'\land a\notin \Sigma'$ allora in $A@\Sigma'$ si ha $p\overset{\tau}{\to}p'$

> Per ogni $a\in\Sigma'$ (*caso di azioni non nascoste*).

$$
\delta'(p,\tau)=\delta(p,a)
$$
Cioè:
- Se $p\overset{a}{\to}p'\land a\in \Sigma'$ allora in $A@\Sigma'$ si ha $p\overset{a}{\to}p'$

## Petri Nets
---
![[Petri Nets]]

### Definizione Formale
> [!cite] Definizione
> Una ***Petri Net*** è una quintupla del tipo: $PN=(P,T,F,W,M_{0})$

Dove:
- $P=\{ p_{0},p_{1},\dots,p_{m} \}$ è un insieme finito di *piazze* o ***places***.
- $T=\{ t_{1},t_{2},\dots,t_{n} \}$ è un insieme finito di ***transizioni***.
- $F\subseteq(P\times T)\cup (T\times P)$ un insieme di ***archi*** (*relazione di flusso*).
- $W:F\mapsto \{ 1,2,3,\dots \}$ la funzione dei ***pesi***.
- $M_{0}:P\mapsto \{ 0,1,2,3,\dots \}$ il *marking* iniziale.
- $P\cap T=\varnothing$ e $P\cup T\neq \varnothing$
### Marking Graph
> Il ***marking graph*** di una rete di Petri è un `LTS` che ne definisce il comportamento.

La ***configurazione della rete*** (chiamato ***marking***) non è altro che un *multi-insieme* di piazze che indica la quantità di token presenti in ciascuna piazza.

> Passaggio di ***configurazione***
- Indica in che modo l'esecuzione di una transizione della rete ***modifica il marking corrente***.


> [!cite] Definizione Formale
> Un ***marking*** $M$ è un multi-insieme di piazze $M:P\mapsto \{ 0,1,2,\dots \}$
> Una transizione $t\in T$ di una rete è ***abilitata*** in un marking $M$ se:
> $$\forall p\in P \qquad M(p)\geq W(p,t)$$

L'esecuzione di una $t\in T$ abilitata nel marking fa passare la rete al marking $M'$ dato da:
$$
\forall p \in P\qquad M'(p)=M(p)-W(p,t)+W(t,p)
$$
- Si assume che il peso $W$ di un arco non in $F$ sia zero.


> [!warning] Marking Graph Infinito
> Può succedere che il *marking graph* risulti ***infinito***.
> Accade quando la rete è ***unbounded***, cioè può produrre una *quantità illimitata di token*.

###### Esempio
![[MarkingGraph.png]]

Di seguito i markings di questa rete:
- $M_{0}=(1,0,0,0,0)$
- $M_{1}=(0,1,0,0,0)$
- $M_{2}=(0,0,1,0,0)$
- $M_{3}=(0,0,0,1,0)$
- $M_{4}=(0,0,0,0,1)$

Dai marking della rete, otteniamo il seguente grafo:
![[MarkingGraphResult.png]]

### Model Checking
>[!info]
> Su Petri nets "unbounded" si verifica se una formula di `LTL` è soddisfatta come già visto.

Si considera il marking graph come un `LTS` che rappresenta il comportamento della rete.
- Si considerano poi, tutti i modelli $\pi$ di tutte le sue ***tracce massimali***.

In questo caso gli stati sono i ***marking della rete***.
- Sono definite proposizioni che consentono di osservare le piazze:
- Proposizione $p$ *vera* se e solo se la piazza $p$ contiene almeno un token.

