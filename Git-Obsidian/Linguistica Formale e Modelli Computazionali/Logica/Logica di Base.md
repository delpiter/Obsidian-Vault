## Concetto
---
> [!tl;dr] Definizione
> La ***logica*** è un fondamento teorico costruito sopra la *teoria degli insiemi*.

La logica può essere usata per esprimere proposizioni e relazioni tra di loro
- Profondamente in relazione con la *filosofia*.

In *informatica* la logica fornisce un linguaggio per ***esprimere le proprietà di interesse*** di un sistema.

## Elementi di Base
---
> [!cite] Sintassi
> La ***sintassi*** è un insieme di formule ammissibili $\mathcal{F}=\{ \phi_{0},\phi_{1},\dots \}$.

Tipicamente definita da una [[Grammatiche e Linguaggi Liberi dal contesto#Context-Free Grammars|CFG]].
La sintassi si occupa della ***forma delle espressioni***, non del loro significato.
- Stabilisce quali sequenze di simboli sono "*scritte correttamente*" e quindi contano come formule.

> [!summary] Semantica
> La ***semantica*** è definita da due elementi: $\langle \mathcal{M},\vDash \rangle$, dove:
> - $\mathcal{M}$ è un insieme di *modelli* $M\in\mathcal{M}$;
> - $\vDash\subset \mathcal{M}\times \mathcal{F}$ è la *relazione di soddisfazione*.

> ***Terminologia e notazione***
- $M\vDash \phi$, significa che il modello $M$ ***soddisfa*** la formula $\phi$

Notazione ridotta per più formule:
- Si può scrivere $M\vDash \phi,\phi',\dots$ per dire $M\vDash\phi \text{ AND } M\vDash \phi'  \text{ AND }\dots$