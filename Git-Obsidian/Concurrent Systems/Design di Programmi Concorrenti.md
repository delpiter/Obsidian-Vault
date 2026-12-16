## Linee Guida
---
> Il processo di design e progettazione di un programma concorrente si divide in due macro step.

> [!hint] Analisi

> [!abstract] Design
> Scelta di una ***architettura concorrente*** adatta.

Si sceglie la maniera con cui i *task* identificati in precedenza vengono assegnati agli ***agenti***.
- Un agente incapsula la logica e il controllo dell'esecuzione di un task

Per funzionare assieme, gli agenti condividono e usano dei ***componenti passivi***.
- Risorse condivise che incapsulano il risultato,
- Strumenti di coordinazione per organizzare l'interazione tra agenti, e gestire le dipendenze tra i task.

### Componenti Attivi e Passivi
> I componenti di un sistema concorrente possono dividersi in due tipologie

> [!caution] Componenti attivi
> I *componenti attivi* (***Agenti***) incapsulano un **thread di controllo**.

**Non** espongono una *interfaccia pubblica*.

> [!abstract] Componenti passivi
> Ogni *interazione* tra agenti è mediata e attivata da un ***componente passivo*** condiviso.

Progettati come ***monitor***.

> [!error] Non esistono componenti ibride

Una ***componente ibrida*** può essere progettata come un *insieme di altre componenti passive e attive*.

Lo spazio dove gli active components "vivono" si chiama ***enviroment***.
### Step 1: Analisi del Problema
> [!hint] Analisi
> Analisi del problema per identificare i ***possibili utilizzi della concorrenza***.
>>[!question] Quali sono i task che il mio sistema deve fare?

Questa fase si divide ulteriormente in due sottofasi:
- Identificazione delle **decomposizioni dei task** e dei **dati**
- Analisi delle loro ***dipendenze***.

> ***Task***
- Un *task* è una sequenza di istruzioni che *operano insieme* come un gruppo.
	- Corrisponde alla parte *logica* di un algoritmo o programma.
- Si parla di una specifica porzione di lavoro che deve essere fatta come ***responsabilità di un agente***.

#### Task e Data Decomposition Pattern
> [!summary] Task Decomposition Pattern

Seguendo il principio [[Divide et Impera]] il problema può essere decomposto in una collezione di task quasi indipendenti.
- Ogni task deve essere sufficientemente indipendente affinché la ***gestione delle dipendenze*** prenda solo una *piccola frazione di tempo di esecuzione* di un programma.
>[!tldr] In questo caso la decomposizione dei dati segue la decomposizione dei task

> Esempio
- Sistemi come [[Produttori e Consumatori]].

> [!info] Data Decomposition Pattern

I dati di un problema possono essere facilmente decomposti in unità che possono operare in maniera relativamente dipendente.

Prima vengono identificate le ***unità di dato***.
- Successivamente si possono identificare i *task* relativi alle ***singole unità di dato***.
>[!tldr] In questo caso la decomposizione dei task segue la decomposizione dei dati

> Esempio
- Moltiplicazione di matrici.
#### Analisi delle Dipendenze
> Si analizzano le dipendenze tra i task in una decomposizione di un problema.

> [!cite] Info
> Si **raggruppano** e **riordinano** i task in base al [[Parallelizzare i Loop#Data Dependence|tipo di dipendenza]].

Esistono due tipologie di dipendenze:
- Dipendenze ***temporali***
- Dipendenze dei ***dati/risorse***

### Step 2: Design della Soluzione
> Nella fase di progettazione si sceglie la classe concettuale più adatta per la soluzione.

> [!caution] Utilizzo delle classi

Per scrivere un programma concorrente:
- Si sceglie il la classe che è più naturale per il problema
- Scrivi il programma usando quel metodo
- Se il programma risultante non è accettabile in termini di efficienza, trasformalo in maniera metodica in una versione più efficiente, cambiando in un metodo più efficiente che naturale.

#### Classi di Design
##### Result Parallelism
>[!tldr] Idea
> Design di un sistema attorno la ***struttura dei dati prodotta come risultato***.

Si ottiene il parallelismo calcolando tutti gli elementi del risultato finale simultaneamente.
- Strettamente in relazione con il ***Data decomposition pattern***.

Ad ogni *agente* viene assegnata la produzione di un ***pezzo del risultato***.

> ***Esempio: Assemblamento di un murale stile jigsaw***
- Il murale è diviso in una griglia di pannelli $4\times 4$.
- Con $16$ *pittori*, assegno ciascuno ad **un solo pannello**.
- Tutti lavorano allo stesso tempo, e quando tutti hanno finito il murale è completo

La struttura del risultato (*griglia* $4\times 4$) determina la struttura del lavoro ($16$ *task*).
##### Specialist Parallelism
> [!tldr] Idea
> Si progetta il sistema attorno un ***insieme di specialisti*** connessi in una rete logica.

Il parallelismo è risultato da tutti i nodi della rete (gli *specialisti*) che sono attivi simultaneamente.

Ad ogni *agente* viene assegnata l'esecuzione di un ***tipo specifico di task***.
- Si organizza attorno alle diverse aree di esperienza.
- Ogni worker esegue un **task differente** e operano allo stesso momento.
- Spesso si passa il lavoro tra lavoratori come in una [[Pipelining|pipeline]].

Metodi di coordinazione, come protocolli o strutture dati condivise, sono usate per supportare la comunicazione tra gli specialisti.

> ***Esempio: il ristorante di una cucina***
- Il cuoco alla griglia cucina *solo carne*.
- Il "salad prep cook" lavora *solo con piatti freddi*.
- Il pasticciere prepara *solo i dessert*.
- Il coordinatore delle comande (The expediter) *assembla i piatti e li manda fuori*.

Ogni persona è specializzata e lavora simultaneamente in diverse parti di uno stesso pasto.
##### Agenda Parallelism
> [!tldr] Idea
> Si progetta il sistema attorno una ***agenda di task*** o attività a cui si assegnano diversi worker a ciascuno step.

Si possono anche eseguire ***diversi step in parallelo***.

Ogni agente è assegnato per *aiutare* ad eseguire il ***task corrente nell'agenda***.

> ***Esempio: supermercato con diverse casse***
- I clienti formano *una linea condivisa* (L'agenda)
- Quando una cassiera diventa libera, il prossimo cliente in fila viene processato.
- Ogni cassiera esegue lo stesso lavoro ed è distribuito dinamicamente in base a chi è libero e quanto ci mette il cliente.

Questo ***distribuisce bene il carico*** che può variare di dimensione.

##### Confini tra le strategie
> I confini tra le tre classi ***non sono rigidi***.

> [!quote] Spesso si mischiano diversi approcci per completare uno specifico lavoro

> ***Esempio***
- Un ***approccio specialistico*** potrebbe fare un uso secondario di un ***parallelismo ad agenda***, per esempio assegnando un team di worker ad una specializzazione.

Nonostante questo i tre approcci rappresentano tre modi diversi di pensare al problema.
- Il ***result parallelism*** si concentra sulla forma del prodotto finito.
- Il ***specialist parallelism*** si concentra sulla specializzazione del lavoratore.
- L'***agenda parallelism*** si concentra sulla lista di task che devono essere eseguiti.

#### Architetture Concorrenti
> Alcune architetture specifiche possono aiutare ad accorciare lo spazio tra classi concettuali e le implementazioni

Ci sono diverse architetture, tra cui:
- Master worker
- Filter Pipeline
- Shared space / Blackboard
- Announcer-Listeners
##### Master-Worker
> [!cite] Info
> L'architettura è composta da un ***agente master*** e un insieme dinamico di ***agenti worker*** che interagiscono attraverso un mediano come un *bag of task*.

###### ***Componenti Passivi***
> [!help] Bag of Tasks

Contenitore delle task da eseguire.
- Tipicamente implementato come un ***bounded buffer***.
###### ***Componenti attivi***
> [!hint] Master Agent

Ha il compito di decomporre il task globale in più subtasks.
- Assegna poi, i subtask inserendo la loro descrizione nella "***sacca***".
- Colleziona i risultati dei task.

> [!abstract] Worker Agent

Prende un task dalla "*sacca*", esegue il task e comunica il risultato.

###### Fork-Join
> Si applica l'architettura master-worker in ***maniera ricorsiva***.

Un worker diventa master, producendo ulteriori task e collezionando risultati.
- Metodo efficacie per implementare una strategia di ***divide et impera*** concorrente.

Realizzabile attraverso l'utilizzo di una ***bag of task***.

##### Filter Pipeline
> [!cite] Info
> L'architettura è composta da una ***catena lineare di agenti*** che interagiscono attraverso un canale, un bounded buffer.

###### ***Componenti attivi***
> [!abstract] Generator Agent

L'***agente che inizia la catena***, generando i dati che verranno processati dalla pipeline.

> [!summary] Filter Agent

***Agente intermedio della catena***, consuma una informazione in input e produce informazione da inserire in un'altra pipeline.

> [!help] Sink Agent

***Agente che termina la catena***, colleziona il risultato.

##### Announcer Listener
> [!cite] Info
> L'architettura è composta da un ***agente annunciatore*** e un insieme dinamico di ***agenti ascoltatori***, che interagiscono attraverso un *event-service*.

###### ***Componenti Passivi***
> [!help] Event-Service Resource

Disaccoppia l'interazione tra announcer e listener.
- Collezione e distribuisce eventi.
###### ***Componenti attivi***
> [!hint] Announcer Agent

Annuncia l'occorrenza di eventi nell'*event service*.

> [!abstract] Listener Agent

Si registra nell'*event service* per essere notificato di una occorrenza di eventi che lo interessano.
## Tasks e Programmazione Asincrona
---
> L'esecuzione di un task avviene in maniera asincrona, rispettando il flusso di controllo che ha creato e inviato il task.
### Framework Task Oriented
> [!cite] Concetto di Task
> Un ***task*** è una astrazione discreta di una ***unità indipendente di lavoro***.

È un concetto separato rispetto a quello di un *thread*.
- Un *task* è eseguito da un qualche thread o processo nel sistema.
- Un *task* è ad un livello di astrazione più alto rispetto ad un thread.
	- ***Concorrenza logica*** - ***Concorrenza fisica***
	- In java il concetto di task si rappresenta con un `virtual thread`.

Nei *framework task-oriented* ci sono due ruoli distinti:
- Chi **sottomette** il task (prende il ruolo di ***master***).
- Chi **esegue** il task (prende il ruolo di ***worker thread***).

> [!tldr] Idea Chiave
> Il **task** è eseguito in maniera *asincrona* con il rispetto al flusso di controllo del master.
> La ***sottomissione del task*** non blocca l'esecuzione del master, in attesa che finisca.

> [!question] Come fa il master a recuperare i risultati di una serie di task?

Ci sono diverse possibilità tra cui:
- Attraverso una ***bag of results***
- Attraverso un ***monitor aggregatore*** progettato specificatamente.
- Attraverso il ***meccanismo del future***.

### Future
> [!cite] Info
> Emettendo una ***computazione asincrona*** (task), un oggetto che rappresenta il *risultato futuro* o lo stato stesso della computazione viene immediatamente ritornato.

L'oggetto fornisce operazioni per:
- ***Controllare*** lo stato del task (*poll*)
- ***Bloccare*** quando il risultato del task è necessario.
- ***Cancellare*** il task in esecuzione, quando possibile.
- ***Catturare*** errori/eccezioni correlate all'esecuzione del task.

> [!important] Nota Bene
> Con il meccanismo dei ***future***, si ha la [[Programmazione Asincrona/Programmazione Asincrona|Programmazione Asincrona]] ma si permette comunque un ***comportamento bloccante***.
> Nella programmazione event-driven un comportamento bloccante *non è più possibile*.