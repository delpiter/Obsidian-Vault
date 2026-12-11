## Sistemi di Deduzione
---
> Data una [[Logica di Base|logica]] $\langle\mathcal{F},\vDash \rangle$

Supponiamo di voler controllare se $\phi\in\mathcal{F}$ è [[Logica Proposizionale#Relazione di Soddisfacibilità|valida]].

> [!example] Esempio
> $$\vDash \neg ((a\land b\land c\land d\land e)\to c)\to (f\lor g\lor h\lor i)$$

Nella *logica proposizionale* basterebbe costruire la ***tabella di verità della formula***.
- In questo caso dovrei creare un tableau di $2^{9}$ righe.

> [!fail] Non un'ottima idea
> 

Posso invece utilizzare un meccanismo che assomiglia alle semplificazioni di una espressione matematica.

> [!tldr] Idea
> Posso trasformare una qualsiasi formula in una ***congiunzione di clausole in disgiunzione*** tra di loro.
> >[!hint] Conjunctive Normal Form
>> Una formula con questa struttura si dice `CNF`.

Una `CNF` si compone di:
- Una **congiunzione** di clausole $\land$
- Una clausola è una **disgiunzione** ($\lor$) di *literal*.
- Un **literal** può essere ($a$) positivo o ($\neg a$) negativo.

A questo punto basta controllare che ogni clausola contenga una ***coppia di literal opposti***.

> Nell'esempio precedente:

$((a\land b\land c\land d\land e)\to c)$ è sempre `true` in quanto sulla sinistra c'è una congiunzione che ***include la formula implicata***.
- Di conseguenza $\neg ((a\land b\land c\land d\land e)\to c)$ è sempre falso.

> [!done] La formula completa è sempre vera.

Abbiamo utilizzato degli "***assiomi***":
- $\phi\land \phi'\to \phi$
- $\neg\neg\top$
- $\bot \to \phi$


> [!cite] Deduzione
> Introduciamo la ***relazione di deduzione***:
> $\phi_{1},\dots,\phi_{n}\vdash\phi$ significa che $\phi$ può essere dedotto da $\phi_{1},\dots,\phi_{n}$

In particolare $\vdash \phi$ significa che $\phi$ si può dedurre ***senza nessuna formula***.
### Assiomi e Regole
> Mentre la relazione $\vDash$ può essere definita in un qualsiasi modo matematico la relazione $\vdash$ è sempre definita tramite **assiomi** e **regole**.


> [!abstract] Assiomi
> Un ***assioma*** ha la seguente forma:
> $$\vdash \phi$$

> [!cite] Regole
> Una ***regola*** ha la seguente forma:
> $$\displaystyle{\frac{\vdash \phi_{1}\dots\vdash \phi_{n}}{\vdash \phi}}$$
>> [!warning] Attenzione
>> La linea non è una linea di frazione, ma prende il significato di ***implicazione***

Assumendo che tutte le condizioni "*sopra*" valgano, questo implica che $\phi$ è vero.
- Un assioma **non ha la premessa**, ha soltanto la "**parte sotto**".
#### Sistema deduttivo di Hilbert
> Data la seguente sintassi minimale: $\phi::= p\mid \neg\phi\mid\phi\to\phi$
##### Definizione
> [!abstract] Assiomi

- $\vdash \alpha\to (\beta\to\alpha)$
	- Se $\alpha$ è vero, allora qualunque ipotesi $\beta$ aggiunta non lo cambia: $\alpha$ resta vero.
- $\vdash (\alpha\to(\beta\to\gamma))\to((\alpha\to\beta)\to(\alpha\to\gamma))$
	- Dice che l'*implicazione* si **distribuisce**
- $\vdash (\neg\alpha\to\neg\beta)\to(\beta\to\alpha)$
	- Se negare $\alpha$ porta a negare $\beta$, allora $\beta$ porta ad $\alpha$.

> [!cite] Regole (Modus Ponens)

$$
\displaystyle{\frac{\vdash \alpha \quad\vdash \alpha \to \beta}{\vdash \beta}}
$$
È l'unica regola:
- se hai dimostrato $\alpha$ e hai dimostrato che $\alpha$ implica $\beta$, puoi concludere $\beta$.
- Gli assiomi sono "***mattoni di partenza***", `MP` è il collante che li combina.
##### Esempio deduzione con Hilbert
> [!todo] Dimostrazione della transitività dell'implicazione

Costruisco l'albero delle deduzioni sfruttando le regole e gli assiomi:

Dimostriamo che: $\alpha \to \gamma,\, \gamma \to \beta \vdash \alpha \to \beta$ che sarebbe:
$$\frac{\vdash \alpha \to \gamma \quad \vdash \gamma \to \beta}{\vdash \alpha \to \beta}$$

$$
\scriptsize
\dfrac{
\textcolor{#2563eb}{\vdash \alpha \to \gamma}
\qquad
\dfrac{
\dfrac{
\textcolor{#2563eb}{\vdash \gamma \to \beta}
\quad
\dfrac{\text{---}}{\textcolor{#16a34a}{\vdash (\gamma \to \beta) \to (\alpha \to (\gamma \to \beta))}}\ \textcolor{#16a34a}{\text{[A1]}}
}{
\textcolor{#9333ea}{\vdash \alpha \to (\gamma \to \beta)}
}\ \textcolor{#9333ea}{\text{[MP]}}
\qquad
\dfrac{\text{---}}{\textcolor{#ea580c}{\vdash (\alpha \to (\gamma \to \beta)) \to ((\alpha \to \gamma) \to (\alpha \to \beta))}}\ \textcolor{#ea580c}{\text{[A2]}}
}{
\textcolor{#9333ea}{\vdash (\alpha \to \gamma) \to (\alpha \to \beta)}
}\ \textcolor{#9333ea}{\text{[MP]}}
}{
\textcolor{#dc2626}{\vdash \alpha \to \beta}
}\ \textcolor{#dc2626}{\text{[MP]}}
$$

### Completezza e Correttezza
> [!abstract] Soundness o Correttezza
> Se $\phi_{1},\dots,\phi_{n}\vdash\phi$ allora $\phi_{1},\dots,\phi_{n}\vDash \phi$.

Questo significa che deduzioni derivate sono [[Logica Proposizionale#Conseguenza Logica|conseguenze logiche]].

> [!hint] Completezza
> Se $\phi_{1},\dots,\phi_{n}\vDash \phi$ allora $\phi_{1},\dots,\phi_{n}\vdash\phi$.

Questo significa che tutte le deduzioni che sono conseguenze logiche possono essere derivate.


##### Decidibilità
> [!quote] Decidibilità del sistema deduttivo di Hilbert
> Nel mondo della [[Logica Proposizionale]] esiste un algoritmo che **determina l'esistenza** di una derivazione per $\phi_{1},\dots,\phi_{n}\vdash\phi$ e *calcola tale derivazione*.

I sistemi deduttivi sono sintassi pura:
- Se mi fido del sistema deduttivo, non devo neanche conoscere la ***logica degli operatori***.



```query
hilbert
```