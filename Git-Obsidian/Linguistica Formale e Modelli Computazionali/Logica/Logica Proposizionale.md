> La logica proposizionale è la forma più **basica** di [[Logica di Base|Logica]].

> [!info]
> La ***logica proposizionale*** è la logica su cui tutte le altre logiche si basano per essere costruite.

È il ***framework*** dove i concetti standard sono formalmente definiti.
## Sintassi di una Formula
---
> [!tldr] Idea
> Dato un insieme finito di simboli proposizionali $P=\{ p,q,r, \dots \}$ una formula $\phi$ è *definita induttivamente* secondo le seguenti regole.

Una formula può essere:

> ***Passo Base***
- $\top$, una costante ***vera***;
- $\bot$, una costante ***falsa***;
- Un ***simbolo proposizionale*** $p\in P$;

> ***Passo Induttivo***
- $\neg\phi$: "not $\phi$"
- $\phi \lor \phi'$: "$\phi$ or $\phi'$"
- $\phi \land \phi'$: "$\phi$ and $\phi'$"
- $\phi \to \phi'$: "$\phi$ implica $\phi'$"

Qualsiasi altra formula ***non è valida***.

> [!help] Modello
> Un ***modello*** $M$ è una funzione che associa un valore booleano a ciascuna proposizione. 
> $$M:P\mapsto \{ F,T \}$$

### Semantica
#### Tabelle di verità
> Di seguito le ***tabelle di verità*** degli operatori logici.

$$
\begin{array}{c@{\qquad\qquad}c}
\begin{array}{c|c}
\phi & \neg\phi \\
\hline
V & F \\
F & V
\end{array}
&
\begin{array}{cc|c}
\phi & \psi & \phi \wedge \psi \\
\hline
V & V & V \\
V & F & F \\
F & V & F \\
F & F & F
\end{array}
\\[2em]
\begin{array}{cc|c}
\phi & \psi & \phi \vee \psi \\
\hline
V & V & V \\
V & F & V \\
F & V & V \\
F & F & F
\end{array}
&
\begin{array}{cc|c}
\phi & \psi & \phi \to \psi \\
\hline
V & V & V \\
V & F & F \\
F & V & V \\
F & F & V
\end{array}
\end{array}
$$


> [!hint] Intuizione per l'Implicazione
> O la **premessa** è falsa o la **conseguenza** è vera.

###### Esempio: la promessa
> Immagina che un genitore dica al figlio:

>[!quote] "Se prendi un bel voto, ti compro la bici."

$P$ = "Prendi un bel voto", $Q$ = "Ti compro la bici".

L'implicazione rappresenta la ***promessa***. Dire che $P \to Q$ è vera significa che la promessa **non viene tradita**.

Vediamo i quattro casi:
1. $P$ **vera**, $Q$ **vera**: prendi un bel voto e ricevi la bici. La promessa è *mantenuta*.
2. $P$ **vera**, $Q$ **falsa**: prendi un bel voto, ma non ricevi la bici. Il genitore ha *mentito*, la promessa è infranta. 
	- È l'unico caso in cui l'implicazione è **falsa**.
3. $P$ **falsa**, $Q$ **vera**: non prendi un bel voto, ma il genitore ti regala comunque la bici.
	- Ha forse infranto la promessa? **No**: aveva detto cosa sarebbe successo _se_ avessi preso un bel voto, ma nulla sul caso contrario.
4. $P$ **falsa**, $Q$ **falsa**: non prendi un bel voto e non ricevi la bici.
	- Anche qui la promessa non è violata, perché la condizione non si è mai verificata.

#### Relazione di Soddisfacibilità
> [!tldr] Idea
> Un ***relazione soddisfacibilità*** $M\vDash\phi$ è definita secondo le seguenti regole:

- $M\vDash p \iff M(p)=T$
- $M\vDash \top$
- $M\nvDash \bot$
- $M\vDash \neg\phi \iff$ *not* $M\vDash\phi$
- $M\vDash \phi \land \phi' \iff M\vDash \phi$ *and* $M\vDash \phi'$
- $M\vDash \phi \lor \phi' \iff M\vDash \phi$ *or* $M\vDash \phi'$
- $M\vDash \to \lor \phi' \iff M\vDash \phi$ *implica* $M\vDash \phi'$
###### Esempio
> Dato il modello $M=\{ p\mapsto F, q\mapsto T \}$

$$
M\vDash \top ,\neg \bot ,q,\neg p,p\lor q, q\land \neg p, p\to q
$$


> [!check] Soddisfacibilità
> Una formula $\phi$ si dice ***soddisfacibile*** se $\exists M:M\vDash \phi$.

Una formula si dice ***valida*** se e solo se $\neg\phi$ *non è soddisfacibile*.
- Deve essere true in tutti i modelli, è ***equivalente alla tautologia*** nella logica proposizionale #todo ask difference between tautology and validity.
### Conseguenza Logica
> [!cite] Definizione
> Una formula $\phi$ è ***conseguenza logica*** di $\phi_{1},\dots,\phi_{n}$ se per qualsiasi modello $M$, se $M\vDash \phi_{1},\dots,\phi_{n}$ allora $M\vDash \phi$.
>> [!quote] In altre parole
>> Tutti i modelli che soddisfano $\phi_{1},\dots,\phi_{n}$ soddisfano anche $\phi$.

Espresso tramite la seguente notazione:
$$
\phi_{1},\dots,\phi_{n} \vDash \phi
$$
###### Esempio
> Dato un modello $p,q\vDash p\land q, p\lor q$

Allora:
$$
p\land q\vDash p\lor q
$$
>[!done] Se il modello $p,q$ soddisfa l'***and*** allora soddisfa anche l'***or***.

Si può anche vedere anche in funzione di una [[#Tautologia]]:
$$
\phi_{1},\dots,\phi_{n} \iff \vDash (\phi_{1}\land \dots\land \phi_{n})\to \phi
$$
###### Esempio: Dimostrazione per contraddizione
>[!missing] Definizione
>Se $\phi_{1},\dots,\phi_{n},\neg\phi \vDash\bot$ allora $\phi_{1},\dots,\phi_{n} \vDash \phi$.

Nessuna valutazione rende veri contemporaneamente $\phi_{1},\dots, \phi_{n}$ e $\neg \phi$.

Sia ora $v$ una valutazione qualsiasi tale che $v(\phi_{1}) = \dots = v(\phi_{n}) = T$. Dobbiamo mostrare che $v(\phi) = T$.

1. Se fosse $v(\phi) = F$, allora $v(\neg\phi) = T$.
2. Ma allora $v$ renderebbe vere insieme $\phi_{1},\dots,\phi_{n},\neg\phi$ e questo è impossibile per l'ipotesi.
3. Quindi $v(\phi) = T$.

###### Esempio: Premesse contraddittorie
> [!question] Qual è la conseguenza logica di premesse contraddittorie?

Per quale $\alpha$ vale la seguente conseguenza logica?
$$
\phi, \neg \phi \vDash \alpha
$$
Questo significa che per qualsiasi $M$ deve valere:
- Quando $M\vDash \phi,\neg\phi$ allora ($\to$) $M\vDash \alpha$.

> [!done] Vale per qualsiasi formula $\alpha$

Per definizione di implicazione, essendo la premessa falsa, allora l'implicazione è sempre vera.
### Tautologia
> [!cite] Definizione
> Una formula $\phi$ è una ***tautologia*** se è conseguenza logica dell'*insieme vuoto di formule*, cioè se
> $$\varnothing \vDash \phi$$

> ***Notazione***
- Una tautologia si può scrivere anche nel seguente modo:
$$
\vDash \phi
$$
###### Esempi
> Alcuni esempi di **tautologie** nella logica proposizionale.

$$
\vDash \top ,\neg \bot ,p\to p,p\lor \neg p
$$
### Equivalenza Logica
> [!cite] Definizione
> Due formule $\phi$ e $\phi'$ si dicono ***logicamente equivalenti*** se $\phi \vDash \phi'$ e $\phi'\vDash\phi$.

Visto in funzione di una tautologia:
$$
\phi\equiv \phi' \iff \vDash (\phi \to \phi')\land (\phi' \to \phi)
$$
- L'operatore $\leftrightarrow$ è alcune volte aggiunto per indicare l'***equivalenza logica***.

###### Esempi: equivalenza
> [!quote] Legge di De Morgan
> $$\neg (p\lor q)\equiv (\neg p)\land (\neg q)$$

Altro esempio:
$$
p\to q \equiv (\neg p)\lor q \equiv  (\neg q)\to(\neg p)
$$
#### Semplificare la Logica Proposizionale
> [!hint] Osservazione
> Tutti gli operatori possono essere definiti in funzione di $\neg$ e $\to$.

$$
\begin{array}{r c l}
\top  & \equiv  & p\to p \\
\bot  & \equiv  & \neg (p\to p) \\
\phi \lor \phi' & \equiv  & (\neg \phi)\to\phi' \\
\phi\land \phi'  & \equiv & \neg (\phi\to\neg \phi') 
\end{array}
$$