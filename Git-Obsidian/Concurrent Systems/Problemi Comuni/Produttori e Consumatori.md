## Produttori e Consumatori
---
>[!info] Concetto Base
>Esiste un processo "***produttore***": `Producer` che genera valori e vuole trasferirli ad un processo "***consumatore***": `Consumer` che prende i valori generati e li "*consuma*"

#### Proprietà da Garantire
- `Producer` ***non*** deve *scrivere* l'area di memoria condivisa prima che `Consumer` abbia effettivamente *usato* il ***valore precedente***
- `Consumer` ***non*** deve *leggere* due volte lo stesso valore
- Assenza di [[../Concorrenza nei sistemi#Deadlock|deadlock]]

#### Implementazione
> [!caution] Semafori

```c++ title="Produttore/Consumatore"
shared Object buffer;

Semaphore empty = new Semaphore(1);
Semaphore full = new Semaphore (0);

void Producer(){
	while(true){
		Object val = produce();
		empty.P();
		buffer = val;
		full.V();
	}
}

void Consumer(){
	while(true){
		full.P();
		Object val = buffer;
		empty.V();
		consume(val);
	}
}
```
### Buffer Limitato
---
>[!info] Problema Simile
>Il problema è simile a quello del ***produttore/consumatore***, a differenza che lo scambio ***non*** avviene tramite un *singolo elemento*, ma tramite un ***buffer*** di dimensione limitata

#### Proprietà da Garantire
Le proprietà da garantire sono le [[#Proprietà da Garantire|stesse]] con l'aggiunta:
- Assenza di [[../../Concurrent Systems/Concorrenza nei sistemi#Starvation|starvation]]

#### Implementazione
>Si utilizzano due indici `front` e `rear` che indicano rispettivamente il ***prossimo elemento*** da *scrivere*/*leggere*

Gli indici vengono utilizzati in ***modo ciclico***
![[attachements/CircularArray.png]]

> [!caution] Semafori

```cpp title="Produttore/Consumatore"
shared Object buffer[SIZE];

int front = 0;
int rear = 0;

Semaphore empty = new Semaphore(SIZE);
Semaphore full = new Semaphore (0);

void Producer(){
	while(true){
		Object val = produce();
		empty.P();
		buffrearer[front] = val;
		front = (front + 1) % SIZE;
		full.V();
	}
}

void Consumer(){
	while(true){
		full.P();
		Object val = buffer[rear];
		rear = (rear + 1) % SIZE
		empty.V();
		consume(val);
	}
}
```

>[!question] È possibile usare il codice precedente con produttori e ***consumatori multipli***?

>[!done] Si, basta aggiungere un ***semaforo mutex*** che gestisce l'accesso al *buffer*

> [!Monitor]

```c++
public MonitorBoundedBuffer {
	ElemType buffer = new Buffer();
	Condition notFull, notEmpty;
	
	void Put(ElemType elem) {
		if (buffer is full);
			waitC(notFull);
		append(buffer,elem);
		signalC(notEmpty);
	}
	
	ElemType take() {
		if (buffer is empty);
			waitC(notEmpty);
		ElemType el = head(buffer);
		signalC(notFull);
		return el;
	}
}
```

Data questa implementazione i due processi per ***produttori e consumatori*** sono i seguenti:
```c++
MonitorBoundedBuffer buffer = new MonitorBoundedBuffer(n);

void Producer() {
	while(true){
		ElemType el = produce();
		buffer.put(el);
	}
}

void Consumer() {
	while(true){
		ElemType el = buffer.take();
		consume(el);
	}
}
```
##### Alternativa
> In maniera più ***astratta***:

```cpp title="Produttore/Consumatore"
shared Object buffer[SIZE];

Semaphore availItems = new Semaphore(0);
Semaphore availPlaces = new Semaphore (SIZE);
Semaphore mutex = new Semaphore (1);

void Producer(){
	while(true){
		Object val = produce();
		availPlaces.P();
		mutex.P();
		buffer.append(val);
		mutex.V();
		availItems.V();
	}
}

void Consumer(){
	while(true){
		availItems.P();
		mutex.P();
		Object val = buffer.take();
		mutex.V();
		availPlaces.V();
	}
}
```
