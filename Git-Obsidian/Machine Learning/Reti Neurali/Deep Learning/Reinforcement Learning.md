
> [!hint] Obbiettivo
> L'obbiettivo è ***apprendere un comportamento ottimale*** a partire dalle *esperienze passate*.

Un agente esegue azioni $a$ che modificano l'ambiente, provocando passaggi da uno stato $s$ ad un altro.
Quando l'agente ottiene risultati positivi riceve una ricompensa $r$ (***reward***) che può essere *temporalmente ritardata rispetto all'azione* o alla sequenza di azione che l'hanno determinata.


> [!help] Episodio
> Un ***episodio*** è una sequenza finita di stati, azioni e reward.

$$
s_{0},a_{0},r_{1},s_{1},a_{1},r_{2},s_{2},\dots,s_{n-1},a_{n-1},r_{n},s_{n}
$$
In ciascun stato $s_{t-1}$ l'obbiettivo è scegliere l'azione ottimale $a_{t-1}$, ovvero quella che massimizza il future reward $R_{t}$:
$$
R_{t}=r_{t}+r_{t+1}+r_{t+2}+\dots+ r_{n}
$$

In molte applicazioni reali l'ambiente è ***stocastico***.
- Non è detto che una stessa azione determini sempre la stessa sequenza.
- Per questo si applica la logica del "***meglio un uovo oggi che una gallina domani***", pesando maggiormente i reward temporalmente vicini (*discounted future reward*).

$$
R_{t}=r_{t}+\gamma\cdot r_{t+1}+\gamma^{2}\cdot r_{t+2}+\dots+ \gamma^{n-t}\cdot r_{n}
$$
## Q-Learning
---
> [!caution] Discounted Future Reward
> Il ***discounted future reward*** può essere definito ricorsivamente.
> $$R_{t}=r_{t}+\gamma \cdot R_{t+1}$$

Nel `Q-Learning` la funzione $Q(s,a)$ indica l'*ottimalità* dell'azione $a$ quando ci si trova in uno stato $s$.

Volendo massimizzare il `DFR` si pone:
$$
Q(s_{t},a_{t})=\max R_{t+1}
$$
Nell'ipotesi che la funzione $Q$ sia nota, quando ci si trova in uno stato $s$ si può dimostrare che la policy ottimale è quella che sceglie l'azione $a^{*}$ tale che:
$$
a^{*}=\arg\max_{a} q(s,a)
$$

> [!missing] Il punto cruciale è l'apprendimento della funzione $Q$

Data una transizione (una *quaterna*) $<s_{t},a_{t},r_{t+1},s_{t+1}>$ possiamo scrivere:
$$
Q(s_{t},a_{t})=\max R_{t+1}=\max(r_{t+1}+\gamma\cdot R_{t+2})
$$
$$
Q(s_{t},a_{t})=r_{t+1}+\gamma\max R_{t+2}=r_{t+1}+\gamma Q(s_{t+1},a_{t+1})
$$
L'azione $a_{t+1}$ sarà scelta con la policy ottimale precedente, ottenendo:
$$
Q(s_{t},a_{t})=r_{t+1}+\gamma\max_{a} Q(s_{t+1},a)
$$
nota come ***equazione di Bellman***.

#### Algoritmo di Apprendimento
> L'***algoritmo di apprendimento*** di $Q$ sfrutta l'equazione di Bellman


> [!summary] Inizzializza $Q(s,a)$ in modo casuale e esegui $m$ episodi

1. Seleziona l'azione ottimale $a_{t}$
2. Esegui $a_{t}$ e osserva $r_{t+1}$ e $s_{t+1}$
3. Aggiorna $Q(s_{t},a_{t})=Q(s_{t},a_{t})+\alpha\left(r_{t+1}+\gamma\max_{a} Q(s_{t+1},a) -Q(s_{t},a_{t}) \right)$
4. $t=t+1$
5. Ripeti fino a che l'episodio non termina.

Dove $\alpha$ è il ***learning rate***.

> [!danger] Problema
> Quanto è grande $Q$?
> È grande tanto quanto sono i possibili stati $\times$ le possibili azioni.

###### Esempio
> Braccio robotico con tre giunti e una pinza

> [!hint] Obbiettivo
> L'obbiettivo della braccio robotico è quello di ***prendere una pallina*** posta su un piedistallo di altezza $y$ e posizione $x$ casuali.

> ***Stato***
- Codificato con $\Delta x$ e $\Delta y$ della pinza rispetto alla pallina + stato della pinza (aperto/chiuso).

> ***Azioni*** (7)
- Ruota a destra/sinistra su ognuno dei tre giunti
- Inverti lo stato della pinza

> ***Reward***
- Avvicinamento alla pallina: $+1$
- Allontanamento dalla pallina: $-1$
- Movimento a pinza chiusa: $-0.2$
- Cattura pallina: $+100$

### Deep Reinforcement Learning
---
Nel 2013 i ricercatori di **DeepMind** (subito acquisita da Google) pubblicano *Playing Atari with Deep Reinforcement Learning*: algoritmi di ***Reinforcement Learning*** addestrano un agente a giocare a livello **super-human** a numerosi giochi Atari.

> [!important] Il punto chiave
> Lo ***stato*** $s$ non è un insieme di feature numeriche game-specific (posizione della navicella, velocità, ...) ma sono i ***raw pixel*** dello schermo.
> Lo *stesso algoritmo* può quindi imparare giochi diversi semplicemente giocando.

### Il problema: spazio degli stati
> Stato $s$ = 4 immagini dello schermo, 256 livelli di grigio, risoluzione $84 \times 84$:
$$
|S| = 256^{84 \times 84 \times 4} \approx 10^{67970}
$$

> [!warning] Ordine di grandezza
> Gli atomi nell'universo osservabile sono circa $10^{80}$: una ***Q-table esplicita è impossibile***.
 

> [!done] La soluzione

Approssimare la funzione $Q(s, a)$ con una **rete neurale deep** ([[Convolutional Neural Networks|CNN]]):
- **input**: lo stato $s$ (i pixel)
- **output**: un valore di qualità $Q(s, a)$ per **ogni** azione possibile.