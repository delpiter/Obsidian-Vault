## Meccanismi e astrazioni per la coordinazione di processi
---
> Gli algoritmi descritti per risolvere la [[Critical Section/Sezione Critica]] possono essere eseguiti da una macchina basilare.

Gli algoritmi utilizzano solo le istruzioni macchina che il computer offre.
- Spesso troppo a basso livello per essere usate efficientemente.

> [!hint] Strutture
> Si introducono dei meccanismi e delle astrazioni di base per la ***coordinazione di processi***.

## Semafori
---
>Due o più processi possono cooperare attraverso semplici segnali

>[!definizione] Definizione
>Il ***semaforo*** è un tipo di dato astratto per il quale sono definite due operazioni
>>[!note] `V` o "Signal"
>>Invocata per *inviare* un segnale, come il verificarsi di un *evento* o il rilascio di una *risorsa*
>
>>[!cite] `P` o "Wait"
>> Invocata per *attendere* il segnale, come un *evento* o il rilascio della *risorsa*

###### Definizione informale
> Un semaforo può essere visto come una variabile intera

- L'operazione `P` ***attende*** che il valore del semaforo sia *positivo*
	- E *decrementa* il valore del semaforo
- L'operazione `V`  *incrementa* il valore del semaforo

>[!hint] Le azioni `V` e `P` sono ***atomiche***
#### Tipologie di Semafori
##### Semafori Binari
>[!caution] ***Mutex*** o semafori binari
- Semafori la cui componente intera può solo assumere i valori $0$ e $1$.
- Il nome deriva dall'uso tipico per implementare la ***mut***ual ***ex***clusion ([[../../Sistemi Operativi/Teoria/9 - Condivisione di Risorse#Mutua Esclusione|mutex]]).
- Inizializzato con il valore $1$ che rappresenta la ***disponibilità della risorsa***.

> ***General*** o resource semaphores
- Semafori la cui componente intera può assumere un qualsiasi valore $\geq 0$

##### Semafori per Eventi
> ***Event*** semaphores
- Inizializzati con $0$, usati per scopi di sincronizzazione.
	- $0$ significa che l'evento non è ancora accaduto e il processo deve aspettare.
- Il semaforo rappresenta un evento.
- Si mette il wait nel processo che aspetta l'evento, e signal nel processo che lo scatena
- Si possono fare anche ***barriere di sincronizzazione***.
	- Un semaforo per ciascun processo che devo sincronizzare.
	- Un processo $Q$ generico, quando arriva alla barriera, segnala $n$ volte (signal) che $Q$ ha concluso la propria esecuzione, dove $n$ è il numero totale di processi che devono essere sincronizzati $-1$.

>[!hint] Varianti
>Ci sono diverse definizioni per il ***tipo semaforo***.

Le differenze si basano sulla specifica delle ***liveness properties***, e non influenza le *safety properties*.

> Tipologie principali:
- Semafori ***Strong
	- Semafori dove la lista dei processi in attesa è una coda.
> [!important] No starvation
> Uno ***strong semaphore*** la starvation è impossibile per un qualsiasi numero $N$ di processi.

- Semafori ***Weak***
	- Semafori dove la lista dei processi in attesa è un insieme.
- Semafori ***busy-wait***.
	- L'operazione `P` non aggiunge il processo ad una lista ma esegue un busy-wait


### Semaforo Invariante
>Siano $n_{p}$ il numero di operazioni `P` completate, $n_{v}$ il numero di operazioni `V` completate e $init$ il *valore iniziale* del semaforo

>[!abstract] Allora vale la seguente affermazione
>$$n_{p}\leq n_{v}+init$$

#### Politiche di Gestione dei Processi Bloccati
> Per ciascun semaforo:

- Il *sistema operativo* deve mantenere una struttura dati contenente l'***insieme dei processi sospesi***
- Quando un processo deve essere "*svegliato*" è necessario selezionare uno dei processi ***sospesi***

>[!info] Semafori `FIFO`
>La politica più semplice è quella `FIFO`, il processo che è stato in ***sospeso più a lungo*** viene "*svegliato*" per primo
>- Garantisce assenza di [[../../Concurrent Systems/Concorrenza nei sistemi#Starvation|starvation]]
>- Struttura dati usata: ***Coda***

```c title:"Implementazione Semafori"
void P(){
	//[enter CS]
	value--;
	if(value < 0){
		pid = <id of invoker>;
		queue.add(pid);
		suspend(pid);
	}
	//[exit CS]
}

void V(){
	//[enter CS]
	value++;
	if(value <= 0){
		pid = queue.remove();
		wakeup(pid);
	}
	//[exit CS]
}
```

 Con questa soluzione vengono *ridotti notevolmente* i tempi di ***busy-waiting***
>[!warning] Non vengono completamente eliminati

Infatti, vengono semplicemente "*spostati*":
- Prima, il potenziale ***busy-waiting*** era esteso lungo *tutta* la sezione critica del processo
- Ora compare solamente durante la *modifica del semaforo*

### Semafori Binari
>[!cite] Definizione
>I ***semafori binari*** sono una variante dei semafori il cui valore può assumere solo i valori `0` e `1`
>>[!question] A cosa servono?
>>Servono a garantire [[9 - Condivisione di Risorse#Mutua Esclusione|mutua esclusione]]
>>

#### Semaforo creato tramite Semafori Binari
>È possibile utilizzare i *semafori binari* per implementare un semaforo *generale*

>[!abstract] Componenti necessari
>- Un semaforo `mutex` per garantire la ***mutua esclusione***
>- Un semaforo ***privato*** `delay` per ciascun processo che partecipa
>- Una coda per garantire ***fairness***
>- Un `value` che indica quanti processi possono esserci

> Inizializzazione

- Viene inizializzato il semaforo `mutex` a $1$ 
- Inizializzati tutti i semafori `dealy` a $0$
- Inizializzo la *coda*

>Funzionamento `P()`

- Blocco il semaforo `mutex`
- Controllo il valore di `value`
	- Se è minore di $0$ blocco il semaforo privato `delay[pid]`
- Sblocco il semaforo `mutex`

>Funzionamento `V()`

- Blocco `mutex`
- Controlli il valore di `value` 
	- Se è minore o uguale a $0$ sblocco il semaforo privato del *primo processo in coda*
- Sblocco il semaforo `mutex`

>[!done] È possibile anche costruire un semaforo binario con un semaforo generale

>Concetto base:

Il semaforo viene implementato tramite due semafori binari
- Uno che *blocca* i processi che vogliono *diminuire* il valore a $-1$
- Uno che *blocca* i processi che vogliono *aumentare* il valore a $2$

###### Dimostrazione della Correttezza
> Costruiamo il diagramma degli stati dato i seguenti processi

![[attachements/SemaphoreCorrectness.png]]

- La struttura del semaforo nello stato della tupla è $\{ s.V, s.P \}$
- Gli stati bloccati per $P$ e $Q$ sono con l'etichetta: $p_{1B}$ e $q_{1B}$

![[attachements/SemaphoresCorrectness.png]]

## Monitor
---
>[!cite] Definizione
>I ***monitor*** sono un paradigma di *programmazione concorrente* che fornisce un approccio più ***strutturato*** alla programmazione concorrente
>
>>[!quote] In altre parole
>>I monitor sono una ***astrazione della programmazione concorrente*** che incapsula la sincronizzazione e la mutua esclusione nell'accesso.

>[!info] Composizione>Un ***monitor*** è un modulo *software* che consiste di:
- Dati *Locali*
- Una *sequenza di inizializzazione*
- Una o più *procedure*
	- Le procedure sono ***eseguite*** per definizione con *mutua esclusione*.

I dati locali sono ***accessibili*** solo alle procedure del *modulo stesso*

Un processo entra in un ***monitor*** invocando una delle sue *procedure*

Solo **un processo alla volta** può essere all'interno del ***monitor***:
- Gli altri processi che invocano un monitor sono *sospesi*
- Il ***monitor*** fornisce un semplice meccanismo di [[9 - Condivisione di Risorse#Mutua Esclusione|mutua esclusione]].
### Implementazione
```c++ title:monitor
class MonitorName { 
	variable declarations //monitor permanent variables 
	
	public MonitorName() // Initialization Statements
	
	void procedure(or entries)
}
```

>[!hint] Osservazione
>Assomiglia ad un *oggetto* nella programmazione a *oggetti*
### Meccanismi di Sincronizzazione
>`{cpp} Condition c;`

Anche detta ***conditional variable*** (*CV*)

> [!tldr] Idea
> Le ***conditional variables*** sono usate all'interno di un monitor dai programmatori per ritardare un processo che non può continuare l'esecuzione in sicurezza, fino a quando lo *stato del monitor non soddisfa una condizione booleana*.

Le conditional variables vengono anche usate per "*svegliare*" un processo in attesa quando la **condizione diventa vera**.

Ogni conditional variable è associata con una coda `FIFO`

I meccanismi di sincronizzazione sono ***operazioni definite*** sulle *CV*

Ogni conditional variable è associata con una coda `FIFO` che contiene i ***processi bloccati sulla condizione***.

>[!caution] `{cpp} c.wait()`

Attende il ***verificarsi*** della condizione
- Viene rilasciata la [[9 - Condivisione di Risorse#Mutua Esclusione|mutua esclusione]], concetto essenziale per evitare che un processo che si blocca in una `wait()` *blocchi l'accesso al monitor*.

Il processo che chiama `{cpp} c.wait()` viene *sospeso* in una ***coda*** di attesa della condizione `{cpp}c`

>[!asd] `{cpp} c.signal()`

***Segnala*** che la condizione è *vera*
- Causa la ***riattivazione immediata*** di un processo (politica `FIFO`)
- Il chiamante viene posto in *attesa*
	- Verrà riattivato quando il *processo risvegliato* avrà rilasciato la ***mutua esclusione***

Se nessun processo sta attendendo `{cpp} c`, la chiamata non avrà ***nessun effetto***

Altre primitive includono:
- `{cpp} c.empty()`: controlla se la coda è vuota
- `{cpp} c.signalAll()`: tutti i processi in stato di wait, vengono ripresi.
- `{cpp} c.wait(rank)`: attesa in ordine di rank.
- 

### Implementazioni
#### Implementazione Tramite Semafori
>[!info] Componenti Necessari
>1. Una struttura dati per la ***gestione dello stack***
>2. Un [[#Semafori|semaforo]] di [[9 - Condivisione di Risorse#Mutua Esclusione|mutua esclusione]] `{cpp} mutex`
>3. Per ogni variabile di condizione $cond_{i}$, una coppia $(c_{i},nc_{i})$
>	- $c_{i}$ è un *semaforo* correlato alla *condizione*, inizializzato a $0$
>	- $nc_{i}$ è il *numero di processi* che sono in attesa del verificarsi della condizione
>4. Un "***allocatore***" di semafori

```cpp title:Inizialization
Semaphore e = new Semaphore(1);
Stack stack = new Stack();
```

```cpp title="Monitor Entrance/Exit"
// Entrance
e.P();

// Exit
if(!stack.empty()){
	Semaphore s = stack.pop();
	s.V();
} else{
	e.V();
}
```

```cpp title="Wait & Signal"
// wait condition i
nci++;
if(!stack.empty()){
	Semaphore s = stack.pop();
	s.V();
} else{
	e.V();
}
ci.P();

// signal condition i
if (nci > 0) { 
	nci--; 
	ci .V(); 
	Semaphore s = new Semaphore(0); 
	stack.push(s); 
	s.P(); 
}
```

#### Implementazione di un Semaforo tramite Monitor
```c++
public SemaphoreWithMonitor {
	integer s = initialValue; 
	Condition notZero;
	
	void wait(){
		if (s = 0)
			waitC(notZero);
		s := s - 1;
	}
	
	void signal(){
		s := s + 1;
		signalC(notZero);
	}
}
```

### Semaforo vs Condition Variable

| Semaforo                                                                                 | Monitor                                                                                                                                |
| ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| L'operazione `wait()` potrebbe ***non bloccare***                                        | `c.wait()` ***blocca sempre*** il processo.                                                                                            |
| `signal()` ha ***sempre un effetto***                                                    | `c.signal()` potrebbe ***non avere effetto*** se la coda è *vuota*.                                                                    |
| La `signal()` ***sblocca un numero arbitrario*** di processi bloccati.                   | `c.signal()` ***sblocca il processo in testa*** alla coda.                                                                             |
| Un processo sbloccato da `signal()` può ***rincominciare l'esecuzione immediatamente***. | In base all'implementazione, un processo sbloccato da `c.signal()` ***deve aspettare l'uscita del processo segnalatore*** dal monitor. |
### Politiche di Signaling
> Siano $E$, $W$ e $S$, rispettivamente:
- La precedenza del processo ***bloccati*** in una procedura (*entranti*).
- La precedenza dei processi in ***attesa*** (già dentro al monitor, attende solo la condizione).
- La precedenza del processo chiamante (***signaling***).

Diverse politiche di *signaling* danno diverse priorità ai processi $E,W$ e $S$.

>[!caution] `SC` Signal and Continue

La `{cpp}c.signal()` segnala solamente che un processo *può continuare*, il chiamante ***prosegue l'esecuzione***.
- Quando lascia il monitor viene riattivato il *processo segnalato*.
- Non preemptive

$$
E<W<S
$$
```c
while(!B)
    wait(condition)
<access>
```

>[!summary] `SW` *Signal Wait*

Il *signaling* process viene messo nella ***entry queue*** e il chiamante bloccato.
- Il chiamante competirà con gli altri processi in attesa per rientrare nel monitor.
- Preemptive

$$
E=S<W
$$

```c
if(!B)
    wait(condition)
<access>
```


>[!abstract] `SU` *Signal Urgent*

Politica "*classica*" di signaling.
- Come il ***signal and wait*** ma il chiamante ha una priorità superiore sui processi in attesa.

$$
E<S<W
$$

> [!hint] Osservazione
> La funzione `waitC()` è quasi sempre usata all'interno di un blocco `{c} if`
> > [!bug] Spesso se è fuori dall'`{c} if` è un **bug**