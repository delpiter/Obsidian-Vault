## First Order Logic
---
> I predicati dovrebbero essere più strutturati, e dovrebbero poter discutere proprietà individuali e globali.

> [!example] Esempio

- Tutti gli **uomini** sono *mortali*, ***Socrate*** è un **uomo**, allora ***Socrate*** è *mortale*. (*Tautologia*)
$$
\vDash (\forall x(\text{man}(x)\to\text{mort}(x)) \land  \text{man}(socrat))\to\text{mort}(socrat)
$$

- Ogni studente è più giovane di almeno un istruttore
$$
M\vDash (\forall x(\text{stud}(x)\to (\exists y(\text{instr}(y)\land \text{younger}(x,y))))
$$
- Per un dato modello, se $x$ è studente, allora esiste un istruttore $y$ più vecchio di $x$.
### Sintassi
#### Ingredienti
> [!abstract] Quantificatori

Due ***quantificatori***:
- Universale: $\forall$
- Esistenziale: $\exists$

> [!caution] Predicati e Funzioni

Le formule atomiche non sono più solo simboli proposizionali come $q,p, \dots$ ma sono ***predicati*** o ***funzioni*** applicati a **termini**.
- `man/1`, `younger/2`, ... (`name/num_args`).

I termini possono essere variabili ($x$ o $y$) oppure costanti ($socrat$).


> [!hint] Notazioni Equivalenti
> Ci sono modi diversi per ***descrivere e utilizzare*** una funzione/predicato:
> - Notazione Infisso: `fName/num_args`.
> - Notazione funzione: `fName(arg1, arg2,...)`
> - Notazione speciale?: `arg1 fName arg2` 

#### Struttura di un Modello
> [!cite] Definizione
> Un ***modello*** $M$ per le formule su $(C,F,P)$ è del tipo: $\langle \mathcal{A},\mathcal{C},\mathcal{F},\mathcal{P}\rangle$

Dove:
- $C$ è l'insieme dei ***simboli costanti***, etichette senza significato.
- $F$ è l'insieme dei ***simboli di funzione***, ciascuno con la sua arità (`+` binario, $\neg$ unario, ...).
- $P$ è l'insieme dei ***simboli di predicato***, ciascuno con la sua arità.

E inoltre:
- $\mathcal{A}$ è un ***universo non vuoto*** di valori *concreti* (gli individui).
- $\mathcal{C}:C\mapsto A$ una funzione che associa ad ogni **costante** un valore **concreto**.
- $\mathcal{F}:F\mapsto (A^{n}\mapsto A)$ una funzione che associa ad ogni *nome di una funzione* una **funzione concreta**.
- $\mathcal{P}:P\mapsto (A^{n}\mapsto \{ F,T \})$ una funzione che associa ad ogni nome di un predicato un vero predicato.

> [!quote] Osservazione
> Funzioni e Predicati si distinguono in base al "*tipo di ritorno*", una funzione ritorna un ***valore dell'universo***, mentre un predicato ritorna un ***valore booleano***.
###### Esempio
> Nell'esempio studente-istruttore:

$$
\begin{aligned}
\mathcal{A} &= \{\text{bravetti}, \text{rossi}, \text{omicini}, \text{bianchi}, \text{natali}\}\\
\mathcal{C} &= \{\}, \quad \mathcal{F} = \{\}\\
\mathcal{P} &= \{\ \text{stud}(\text{bravetti}) = F,\ \text{stud}(\text{rossi}) = T,\ \text{stud}(\text{omicini}) = F,\\
  &\quad\ \ \text{stud}(\text{bianchi}) = T,\ \text{stud}(\text{natali}) = F,\\
  &\quad\ \ \text{instr}(\text{bravetti}) = T,\ \text{instr}(\text{rossi}) = F,\ \text{instr}(\text{omicini}) = T,\\
  &\quad\ \ \text{instr}(\text{bianchi}) = F,\ \text{instr}(\text{natali}) = T,\\
  &\quad\ \ \text{younger}(\text{rossi}, \text{natali}) = T,\ \text{younger}(\text{natali}, \text{omicini}) = F,\\
  &\quad\ \ \text{younger}(\text{bianchi}, \text{bravetti}) = T,\ \dots\ \}
\end{aligned}
$$

> Esempio: Aritmetica di Peano

$$
\begin{aligned}
C&= \{z\}\\
F&= \{s/1, +/2, */2\}\\
P&= \{>/2, =/2\}\\
\mathcal{A} &= \mathbb{N}=\{0,1,2,\dots\}\\
\mathcal{C} &= \{z\mapsto0\}\\
\mathcal{F} &= \{s(x) \mapsto x+1,\\
&\quad \ \ +(x,y) \mapsto x+y, \\
&\quad \ \ *(x,y)\mapsto x\cdot y\}\\
\mathcal{P} &= \{>(x,y)\mapsto x>y\}
\end{aligned}
$$

> [!example] Esempi

- La formula $s(z)+s(z)$ è associata al numero $2$.
- $M_{P}\vDash \exists y\neg\exists x(x\cdot x=y)$
	- Esiste un numero senza la radice quadrata.
- $M_{P}\vDash \forall q\exists p(p>q \land \forall x \forall y((x>s(z)\land y > s(z)) \to \neg(x\cdot y=p)))$
	- La formula afferma che **per ogni $q$ esiste un primo più grande di $q$**, cioè che **esistono infiniti numeri primi**.
#### Definizioni formali
> [!hint] Termini
> Un ***termine*** $t$ su $(C,F)$ ha una sintassi: $t::=x\mid c\mid f(t_{1},\dots,t_{n})$

In altre parole un termine può essere:
- una *variabile* $(x,y,\mathbf{z}..)$
- una *costante* $(c,d,e, \dots, \in C)$
- un **termine composto**: una funzione $n$-aria $f\in F$ con $t_{i}$ termini come argomenti.

> [!caution] Formule
> Una ***formula*** $\phi$ su $(C,F,P)$ ha la sintassi:
> $$\phi::=p(t_{1},\dots,t_{n})\mid\top \mid\bot \mid \neg \phi\mid\phi\land \phi'\mid\phi\lor \phi' \mid \phi\to \phi' \mid\forall x\phi\mid \exists x\phi$$

In altre parole una formula può essere:
- Una *formula atomica*: un predicato $n$-ario $p \in P$ con $t_{i}$ termini su $(C,F)$ come argomenti ($n$ può anche essere $0$).
- Una *formula* $\top,\bot,\neg \phi,\phi\land \phi',\phi\lor \phi' , \phi\to \phi'$
- Una **quantificazione universale** di $x$ in $\phi$
- Una **quantificazione esistenziale** di $x$ in $\phi$.

##### Formule Chiuse
> [!help] Bounded Variable
> L'occorrenza di una variabile $x$ in una formula $\phi$ si dice *vincolata* (***bound***) se quella occorrenza è dentro a un *legante* (***binder***) di tipo $\forall x$ o $\exists x$.

Una variabile si dice *libera* (***free***), se **non è vincolata**.

> [!cite] Definizione
> $\phi$ è una ***formula chiusa*** se non include occorrenze di *variabili libere*.
###### Esempio
> Nella formula $p(x)\land \forall x (p(x)\lor c)$

- L'occorrenza di $x$ più a sinistra è una variabile ***libera***;
- L'occorrenza di $x$ più a destra è una variabile ***vincolata***.
### Semantica
> La seguente semantica è definita per le ***formule chiuse***

> [!tldr] Idea
> Un ***relazione soddisfacibilità*** $M\vDash\phi$ è definita secondo le seguenti regole:

- $M\vDash p(t_{1},\dots,t_{n}) \iff M(p(t_{1},\dots,t_{n}))=T$
- $M\vDash \top$, $M\nvDash \bot$
- $M\vDash \neg\phi \iff$ $M\nvDash\phi$
- $M\vDash \phi \land \phi' \iff M\vDash \phi$ *and* $M\vDash \phi'$
- $M\vDash \phi \lor \phi' \iff M\vDash \phi$ *or* $M\vDash \phi'$
- $M\vDash \to \lor \phi' \iff M\vDash \phi$ *implica* $M\vDash \phi'$
- $M\vDash \forall x\phi\iff$ per ciascun $v\in A$ si ha $M\vDash \phi[v/x]$
- $M\vDash \exists x\phi\iff$ esiste una $v\in A$ tale che $M\vDash \phi[v/x]$

Dove $\phi[v/x]$ significa ***sostituire occorrenze libere*** di $x$ in $\phi$ con valori $v$ appartenenti all'universo.

> [!cite] Definizione di $M()$

> Per formule atomiche
- $M(p(t_{1},\dots,t_{n}))=\mathcal{P}(p)(M(t_{1}),\dots,M(t_{n}))$

> Per termini $t$ (con variabili $x$ sostituite da valori $v$)
- $M(v)=v$
- $M(c)=\mathcal{C}(c)$
- $M(f(t_{1},\dots,t_{n}))=\mathcal{F}(f)(M(t_{1}),\dots,M(t_{n}))$


> [!done] Le definizioni di Conseguenza/Equivalenza logica e Validità/soddisfacibilità sono le stesse della [[Logica Proposizionale]].

> Esempio
- $\exists x\phi\equiv \neg\forall x\neg\phi$
	- "esiste una $x$ che soddisfa la formula" $\equiv$ "non è vero che tutte le $x$ non la soddisfano".


### Indecidibilità della Validità
> Turing e Church lo hanno dimostrato indipendentemente.

> [!fail] $\vDash \phi$
> Il problema $\vDash\phi$ è in generale ***indecidibile***.

Una procedura che implementa $\vDash \phi$, per un $\phi$ generico **esiste**, *ma*:
- Se $\vDash\phi$, ritorna un *risultato positivo* in un periodo di tempo finito.
- Se $\nvDash\phi$, la procedura ***non termina***.

La procedura consiste nel provare le derivazioni in un sistema deduttivo in ordine di lunghezza crescente.

#### Sistema deduttivo di Hilbert
> Possiamo definire il sistema deduttivo di Hilbert anche nella *logica dei predicati*.

Partiamo dalla definizione originale:
![[Deduzione#Definizione]]

Aggiungiamo i seguenti ***assiomi***:
- $\vdash(\forall x\alpha)\to \alpha[t/x]$
- $\vdash \forall x(\alpha\to\beta)\to(\alpha\to \forall x\beta)$

E la seguente ***regola*** (Universal Generalisation):
$$
\displaystyle{\frac{\vdash \phi}{\vdash \forall x\phi}}
$$

> [!fail] Non decidibilità
> Anche $\vdash$ è ***indecidibile***.

