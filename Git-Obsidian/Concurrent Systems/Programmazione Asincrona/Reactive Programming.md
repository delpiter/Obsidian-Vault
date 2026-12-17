> A volte le applicazione devono gestire degli **stream** asincroni di eventi.

Sia [[Programmazione Asincrona#Continuation Passing Style|CPS]] che le [[Programmazione Asincrona#Promise|promises]] assumono che le computazioni asincrone consegneranno il risultato in ***one shot***.

> [!cite] Reactive Programming
> Il ***reactive programming*** è basato su il *flusso dei dati* e la *propagazione dei cambiamenti*.

Si modella partendo dal flusso dei dati.

Fortemente collegata all'[observer pattern](https://refactoring.guru/design-patterns/observer) e la programmazione [[Programmazione Asincrona#Programmazione Event-Driven|event-driven]].

> [!danger] Inversion of Control Problem
> Il flusso di controllo di un programma nella programmazione asincrona è *guidato da eventi esterni* e ***non da un ordine specificato dal programmatore***.

Quando uno stato cambia in una computazione o in un dato, il programmatore *deve manualmente aggiornare tutti gli altri* che dipendono da esso.

Coordinare callbacks può essere un task impegnativo anche per programmatori esperti.
- Poiché le callback non hanno un valore di ritorno, devono avere dei *side effects* per modificare lo stato dell'applicazione.

## Paradigma Reactive Programming
---
> [!quote] 
> Il ***reactive programming paradigm*** fornisce astrazioni per esprimere programmi come reazioni ad eventi esterni.

Il reactive programming facilita lo sviluppo dichiarativo di applicazioni event-driven.
- I programmatori possono esprimere i programmi in termini di ***che cosa fare***, e lasciare automaticamente al linguaggio la gestione di ***quando farlo***.

Costruito attorno all'idea di continuous time-varying values and propagation of change.

```rust title:"change propagation example"
x <- 1
y <- x + 1
x <- 2
print(x)
```

>[!question] Che valore ha $y$ alla fine della computazione?

Nel reactive programming $y=3$.
- I valori cambiano nel tempo e quando cambiano tutte le computazioni dipendenti vengono ***automaticamente rieseguite***.

> [!caution] Analogia: Assembly Line

Possiamo pensare ai dati processati in una applicazione come ***muoversi in una linea di assemblaggio***.
- Il materiale grezzo parte da una fonte (*publisher*) e finisce come prodotto finale per essere *pushato* al **consumer** (*subscriber*).


###### Backpressure
> Un subscriber può lavorare in modalità *unbounded* e lasciare la fonte spingere i dati il più veloce possibile.

> [!abstract] Backpressure
> Altrimenti può usare un meccanismo di richieste per segnalare la fonte che può processare al massimo $n$ elementi.

### Reactive Programming Abstractions
> La programmazione reattiva astrae time-varying events per il consumo da un programmatore.

Due principali tipi di ***reactive abstractions***:

> [!abstract] Event Streams
> Si modella una ***valore discreto*** che ***varia nel tempo***.

> ***Esempio***
- Gli eventi del mouse possono essere rappresentati da ***stream di eventi***.

> [!caution] Behaviours
> I ***behaviours*** (o *signals*) sono valori continui nel tempo.

Astrazioni che rappresentano un ***flusso ininterrotto di dati*** da un evento stabile.

> ***Esempio***
- Un timer può essere rappresentato come *comportamento*.
#### Composizione di Astrazioni
> Funzione essenziale nella programmazione reattiva.

La composizione consente di evitare la ***callback nightmare***.

```js title:example
var saveTimer = timerE(10000)							// 10 secs
var saveClicked = extractEventE('save-button','click')	
var save = mergeE(saveTimer, saveClicked)
save.map(doSave)										// save data
```

In questo esempio vengono creati tre event-stream:
- `saveTimer` evento che scatta ogni 10 secondi.
- `saveClicked` evento che scatta quando l'utente clicca nel bottone `save-button`/
- `save` evento che scatta quando uno dei due eventi scattano.

Infine, per ogni elemento dello stream `save`, la funzione `doSave` viene chiamata.
### Evaluation Model
> [!example] Info
> Il ***modello di valutazione*** di un linguaggio di programmazione reattivo si interessa a come i *cambiamenti sono propagati nel grafo delle dipendenze* dei valori e computazioni.

Dal punto di vista del programmatore, la propagazione avviene in automatico.

A livello di linguaggio:
>[!question] ***Chi inizializza la propagazione dei cambiamenti***?

Sono le fonti che devono "***spingere***" (*push*) i dati alle dipendenze o le dipendenze che devono "***tirare***" (*pull*) dalle fonti?

#### Modelli Pull and Push
![[attachements/PushPullModels.png]]

> [!abstract] Modello Pull Based
> La computazione che richiede un valore deve "***pullare***" dalla fonte.

La propagazione è guidata dalla ***domanda di nuovi dati*** (*demand driven*)

> [!summary] Modello Push Based
> Quando la fonte ha nuovi dati, li "***pusha***" alle computazioni dipendenti.

La propagazione è guidata dalla ***disponibilità di nuovi dati*** (*data driven*).
#### Glitches
> [!bug] Definizione
> Un ***glitch*** è un *aggiornamento inconsistente* che può accadere durante il processo di propagazione dei cambiamenti.

Problema che affligge solo i modelli **push-based**.

```js
var var1 = 1
var var2 = var1 * 1
var var3 = var1 + var2
```

![[attachements/Glitches.png]]

Il valore di `var3` dovrebbe sempre essere il doppio di `var1`.
- Nel caso io cambi il valore di `var1` e valuto il risultato finale prima di valutare `var2` ottengo *momentaneamente* un ***risultato non corretto***.

#### Lifting
> I valori nelle espressioni che dipendono da valori reattivi devono *essere esso stessi reattivi*.

> [!summary] Lifting
> Il processo di conversione di una variabile normale in una variabile reattiva si chiama ***lifting***.

Per ricalcolare correttamente tutte le espressioni reattive quando un ***event stream*** o ***behaviour*** è innescato la maggior parte delle librerie costruisce un *grafo della dipendenza*.