## Asynchronous Programming
---
> La programmazione asincrona è il principale stile di programmazione per [[Reactive Programming|sistemi reattivi]].

> [!cite] Reactive Systems
> Un ***reactive system*** è un sistema che esegue *reagendo a stimoli dall'ambiente*.

Un sistema reattivo è composto da un insieme di routines che ***gestiscono un evento in arrivo*** (*handlers*).
- Tipicamente gli *event handlers* sono ***terminating process*** (no loop infinito).

Più genericamente la programmazione asincrona si concentra sull'esecuzione e gestione di ***computazioni/richieste/processi asincroni***.

### Programmazione Event-Driven
>[!info]
> Un ***programma event driven*** è fatto di routines (***event handlers***) che vengono chiamate (*triggered*) quando accade un evento.

Un evento può essere un qualsiasi tipo di cambio di stato o input dall'[[../Design di Programmi Concorrenti#Componenti Attivi e Passivi|enviroment]].
- In ogni caso un evento è ***asincrono***.

> ***Esempi di Evento***
- User actions
- Output di sensori
- Messaggi
- Risposte
- ...

> [!quote] Programmazione senza uno stack di chiamate
> Dopo l'esecuzione di un handler lo ***stack è vuoto***.

#### Modello di Esecuzione
> [!abstract] Event Loop
> Un sistema ***event-driven*** si compone di *due componenti principali*:
> - ***Event queue***, una lista a cui vengono aggiunti tutti gli eventi che accadono.
> - ***Event loop***, la porzione di codice che legge dalla event queue ed esegue handlers.

```js
loop {
	Event ev = waitForEvent(eventQueue)
	Handler h = selectHandler(ev)
	execute(h)
}
```

Per interagire con il sistema basta *inviare un evento* nella event queue.

> [!important] Fase di Esecuzione
> L'***esecuzione di un handler*** avviene in maniera *atomica*. Ulteriori eventi ricevuti durante questo tempo vengono **aggiunti alla coda degli eventi**.

Concettualmente un event loop può essere usato come architettura di controllo di un singolo ***active component***.
- Un sistema potrebbe essere composto da più active components, ciascuno con il ***proprio event loop***.
- Senza condividere memoria e interagendo generando eventi.

Questo modello di esecuzione porta ad una importante regola nella progettazione di *event handlers*:

> [!hint] Never Blocking Rule
>  Gli ***event handlers*** non dovrebbero **mai essere bloccati**, non devono contenere chiamate bloccanti e dovrebbero **sempre terminare**.

Questa è la regola d'oro per garantire la *reattività del sistema*.
- Una chiamata bloccante o un loop infinito bloccherebbe l'event loop, gli altri eventi nella coda ***non verrebbero processati***.

### Continuation Passing Style
> [!question] Data la no-blocking rule, come si possono eseguire degli handler di lunga esecuzione senza intaccare la reattività del sistema?

> ***Problema chiave***:
- Come posso processare risultati o errori che sono generati in maniera asincrona dall'esecuzione di un task `{js} async`.

> [!help] Callback Model
> Una funzione (***callback***) viene specificata come ultimo argomento di una funzione `{js icon} async`.

Le callback è chiamata dall'event loop quando (e se) si processa l'evento collegato al risultato o errore generato dall'esecuzione del task. 
- È un tipo di ***handler implicito*** registrato *dinamicamente* all'evento.

In questo modo la callback definisce una "***continuazione***" della computazione.

> [!cite] Continuation Passing Style
> Nella programmazione funzionale, il ***Continuation Passing Style*** è uno stile di programmazione in cui il *controllo* è esplicitamente passato nella forma di una continuazione. 

Una funzione scritta in `CPS` prende un argomento extra: ***una funzione con un argomento***.
- Quando si invoca una funzione `CPS` il chiamante è richiesto di fornire una procedura che deve essere invocata con il *valore di ritorno della routine*.

```js title:"Continuation Passing Style"
void sum (x,y, cont){
	cont(x + y);
}

sum(1, 3, (res) -> {
	print(res)
})
```

Le **callback** sono continuazioni chiamate quando il risultato di una computazione asincrona è pronta.

```js
x = 0						// A
async task(x,(result) -> {	// B
	x += result				// handler block
})
x = x + 1					// C
```

L'esecuzione di ciascuna di queste istruzioni avviene in maniera deterministica:
- `A-> C -> B`
- Anche se `B` (la funzione `{js icon}task()`) è una funzione molto veloce, la sua callback non viene eseguita subito, ma viene aggiunta alla coda degli eventi.

Il callback, quando pronto **non è eseguito dallo stesso thread**, ma *viene aggiunto alla lista degli eventi*.
- Questo garantisce l'***assenza di race conditions***.

Questo è il principale modello di esecuzione di web app moderne.

> [!help] Closures
> Una ***closure*** è una funzione messa assieme con il riferimento alle variabili dallo scope in cui è stata creata.

Poiché una closure cattura le variabili e non i valori, una callback vede il valore che la variabile contiene quanto *viene eseguita*, ***non quando era stata creata***.

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// Prints: 3, 3, 3
```

##### Alcuni Pattern
```js title:Sequence
asyncTask1(...,(res1) -> {
	asyncTask2(...,(res2) -> {
		//...
	})
})
```

```js title:Parallel
asyncTask1(...,(res1) -> {
	// ...
})
asyncTask2(...,(res2) -> {
	// ...
})
```
#### Punti Chiave
> Il ***continuation based asynchronous programming*** ha i seguenti concetti.

> [!caution] Utilizzo di un singolo thread

- Un solo thread viene usato per coordinare e gestire multipli task asincroni
- Basso utilizzo di memoria rispetto a una soluzione multi thread, dove ciascun thread ha uno stack separato.
- Si basa su un event loop implicito.

#### Problemi
> Oltre ai benefit, ci sono alcuni principali problemi ben conosciuti che toccano `CPS` e la programmazione ad eventi:

> [!fail] Asynchronous Spaghetti
> La computazione è ***frammentata in tanti handler asincroni***.

Questo intacca la modularità e la struttura dei programmi.
- Ciò rende *difficile capire e mantenere* i codici sorgenti.

> [!fail] Callback Hell
> La **callback hell** è un *antipattern* della programmazione asincrona in cui più operazioni **dipendenti l'una dall'altra** vengono scritte con callback annidate dentro altre callback.

Il risultato è codice che si **sposta sempre più a destra**, assumendo la forma di una piramide (da qui "***pyramid of doom***").

```js
getUser(id, function (err, user) {
  if (err) return handleError(err);
  getOrders(user.id, function (err, orders) {
    if (err) return handleError(err);
    getOrderDetails(orders[0].id, function (err, details) {
      if (err) return handleError(err);
      getPayment(details.paymentId, function (err, payment) {
        if (err) return handleError(err);
        console.log(payment);
      });
    });
  });
});
```

#### Promise
> La ***callback hell*** può essere parzialmente risolta adottando il meccanismo delle ***promise***.

> [!cite] Promise
> Le ***Promises*** rappresentano l'eventuale completamento e risultato di una singola operazione *asincrona*.

Un oggetto `Promise` può essere in uno di tre stati:
- ***Pending***: quando la promise è stata inizialmente create
- ***Resolved***: quando il task viene concluso correttamente.
- ***Rejected***: quando il task conclude con un errore.

Quando una promise non è più in stato "pending" si dice in stato ***settled*** (o resolved o rejected).

Incapsulano azioni asincrone, agendo come il valore ritornato dal risultato di una computazione.
- Una promise può essere `rejected` o `resolved` ***solo una e una sola volta***.

Permettono l'*appiattimento* di un ***callback nesting***.

In generale una operazione che potrebbe impiegare un po' di tempo, ritorna un oggetto `Promise` subito e poi completa il task in background.
`{js} let myPromis = asyncFunc(args)`

Una promise si può pensare come una "***promessa***" a consegnare un futuro valore.
- Possiamo specificare cosa succede quando una `asyncFunc` si completa.
```js
myPromise.then(
	onComplete((result)-> {
	//...
	}),
	onError((error)-> {
	//...
	})
)
```


> [!caution] Chaining

Il chaining è la feature chiave che permette l'abbattimento delle ***pyramid of doom***:
- Il metodo `.then` ritorna esso stesso una promise, in modo tale da poter concatenare promises.
```js
getUser(id)
  .then(user => getOrders(user.id))
  .then(orders => getOrderDetails(orders[0].id))
  .then(details => getPayment(details.paymentId))
  .then(payment => console.log(payment))
  .catch(handleError);
```

> [!abstract] Combinare Promises 

```js
let myTotalProm = Promise.all([myProm1,myProm2]).then((values)->{
// Called when all promises are resolved or at least one is rejected
// values[0]=myProm1 result, values[1]=myProm2 result
})

let myTotalProm2 = Promise.race([myProm1,myProm2]).then((value)->{
// called when a promise is resolved or rejected})
```

##### Promise: Il problema
> Non è possibile passare parametri a funzioni usate in un `.then`
- Una volta costruita eseguono immediatamente il lavoro.
```js
function delay(t){
	let promise = new Promise(
		(resolve,reject) => {
			setTimeout(function(){
			resolve();
		},t);
	});
	return promise;
}

function printTime(){
	var time = new Date().getTime();
	console.log(time);
}

printTime();		// instant			t0
delay(1000)			// wait a second
.then(printTime)	// print time		t0 + ~1s
.then(delay(1000))	// execute immediatly when building the promise 
.then(printTime);	// print time 		t0 + ~1s
```

> Una promise non può essere usata con **loop** o **iterazioni**:

```js
for (let i = 0; i < 3; i++){
	delay(1000).then(() => {
		let time = new Date().getTime();
		console.log(i + " > " + time);
	})
}

// ❌ n sequential calls
// ✅ n parallel calls
```

> Le promise ***non possono essere cancellate***
##### Promise vs Future
> I due concetti sono ***strettamente imparentati***

Entrambi rappresentano **un valore che sarà disponibile in futuro**. 

> [!tl;dr] La distinzione teorica

Nella formulazione originale del concetto i due ruoli sono separati:
- **Future**: la parte di **sola lettura**. Chi la possiede può attendere il risultato o registrare callback, ma non può impostarlo.
- **Promise**: la parte di **sola scrittura**. Chi la possiede può completarla (con un valore o un errore), una volta sola.

È un modo per separare chi _produce_ il risultato da chi lo _consuma_. Il produttore tiene la promise, il consumatore riceve il future.


> [!example] Esempio

**JavaScript** ha solo `Promise`, che fonde i due ruoli in un unico oggetto.
Il lato "scrittura" è però incapsulato nelle funzioni `resolve` e `reject` passate all'executor:

```javascript
const p = new Promise((resolve, reject) => {
  setTimeout(() => resolve(42), 100);   // production side
});
p.then(v => console.log(v));            // consumer side
```

### Async e Await
> Estensione di un linguaggio per il supporto delle funzioni asincrone.

> [!hint] Obbiettivo
> L'obbiettivo è quello di fornire un *stile di programmazione sincrono* mantenendo un ***core asincrono***.

```js
let p = asyncFunc(...)

p.then(onCompleteFunc, onErrorFunc)

// Becomes

let res = await p
// use res
```

Concettualmente, attende per il risultato di `asyncFunc` e poi ***continua con il programma*** quando la promise è risolta.

`{js} await` si applica a una qualsiasi promise, sospendendo l'esecuzione della funzione finché la promise non viene risolta.

```js
async {
	x = 0						// A
	await task(x,(result) -> {	// B
		x += result				// handler block
	})
	x = x + 1					// C
}
```

Nell'esempio precedente, ora l'ordine delle operazioni è:
- `A -> B -> C`

`{js} await` può essere usato unicamente nel body di una funzione etichettata come asincrona.
- Converte una **promise** in un risultato o una eccezione *come se fosse il risultato di una chiamata sincrona*.
- Quando una funzione esegue un `{js} await`, il thread restituisce al chiamante una promise creata dalla funzione `{js} async()=> ()` in uno stato ***Pending***.
- Lo stato della computazione è salvato per essere ripristinato quando il controllo viene ritornato.
- La funzione è ripristinata appena l'event loop gestisce l'evento nella coda.

Per rilasciare e ripristinare il controllo nell'implementazione di `{js} async() /await`, si sfrutta il meccanismo delle [[#Coroutines]].

> [!summary] Funzioni Async
> Una funzione `{js} async` è una funzione *sospendibile* che ritorna una ***promise***.

```js
var myFunc = async ()=> {
	return 1 + 2
}

console.log(myFunc)		// [AsyncFunction]
console.log(myFunc())		// Promise {}
```

Una funzione async può essere chiamata senza specificare `{js} await`.
- L'esecuzione si comporterà come prima.
- `A-> C -> B`

#### Problemi
> Await può essere usato solo all'interno di un blocco `{js}async`.
- È necessario introdurre almeno una funzione `{js} async()` principale.

> Una funzione async ***non può riprendere il controllo*** quando il thread sta *eseguendo altri handlers*
- La semantica dell'event loop è preservata.

> I blocchi `{}` ***non hanno più la garanzia di essere atomici***.

#### Coroutines
> [!cite] Definizione
> Generalizzazione del concetto delle subroutines che permettono all'*esecuzione* di essere ***sospesa*** e ***ripristinata***.

Usate in origine per multitasking non-preemptive e cooperativo.

Una coroutine può **sospendersi** a metà esecuzione, passare il controllo ad altre coroutine, e **riprendere esattamente da dove si era fermata** quando qualcuno le restituisce il controllo.