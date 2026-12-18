## Introduzione
---
>[!definizione] Definizione
>Il ***message passing*** è un paradigma di *comunicazione* tra processi
>La *sincronizzazione* avviene tramite lo ***scambio di messaggi***, e non più semplici segnali

Simile alla programmazione ad oggetti, come era pensata in origine.
- L'unica differenza è che **non viene trasferito il flusso di controllo** ma *solo i dati*.

È il modello naturale per la programmazione distribuita.
#### Messaggio
>[!info] Definizione
>Un ***messaggio*** è un insieme di informazioni formattate da un processo *mittente* e interpretate da un processo destinatari

Per scambiare messaggi vengono *copiate* le ***informazioni*** di un messaggio da uno [[19 - Gestione della Memoria#Indirizzi Logici e Fisici|spazio di indirizzamento]] di un processo allo spazio di indirizzamento di un altro

Il passaggio dai *due spazi di indirizzamento* è mediato dal ***sistema operativo***
- Per garantire la ***protezione della memoria***
#### Operazioni
> I messaggi viaggiano all'interno di un *canale*, una struttura dati "condivisa" apposita.

`{go} chan ch(id1 type, ..., idn type)`
- `ch` è il nome del canale
- `type` e `id` sono i tipi e i nomi dei campi nei messaggi trasferiti.

L'accesso al contenuto di ciascun canale è **atomico**.

>[!example] Send
>Funzione usata dal *processo mittente* per "***spedire***" un messaggio ad un processo *destinatario*
>Il destinatario deve essere ***specificato***

>[!abstract] Recieve
>Funzione usata dal *processo destinatario* per "***ricevere***" un messaggio da un processo *mittente*
>Il processo mittente può essere specificato

### Tassonomia
##### Sincrono
>[!example] Send
>Sintassi:
>- `{cpp}p.ssend(m, q)`

Il *mittente* `p` spedisce il messaggio `m` al processo `q`, ***restando bloccato*** fino a quando `q` non esegue l'operazione `{cpp}m = q.srecieve(p)`

>[!abstract] Recieve
>Sintassi:
>- `{cpp}m = q.srecieve(p)`
>

Il *destinatario* `q` riceve il messaggio `m` dal processo `p`
Se il *mittente* non ha ancora spedito alcun messaggio, il *destinatario* si ***blocca*** in attesa di ricevere un messaggio

La comunicazione è ***atomica***
- Il trasferimento del dato nel canale `ch` avviene solo quando il controllo del mittente è sulla istruzione `send` e il controllo del destinatario è sulla istruzione `receive`.

###### Rendez Vous
> Estensione della sincronizzazione

> [!tldr] Idea
> Il *mittente* attende non solo che il ricevitore riceva la richiesta ma anche la **risposta** di un risultato.

Ci sono due ruoli:
> **Processo chiamante**  
- processo che chiama una **entry** su un processo accettante deve conoscere l'identità del *processo accettante* e il *nome della entry*
- primitiva `call`.

> **Processo accettante**  
- processo che accetta richieste su specifiche **entry** e invia i risultati tramite una risposta (*reply*) non ha bisogno di conoscere l'identità del processo chiamante.
- primitiva `accept`

***Esempio***
- richiesta tra client e server
##### Asincrono
>[!example] Send
>Sintassi:
>- `{cpp}p.asend(m, q)`

Il *mittente* `p` spedisce il messaggio `m` al processo `q`, ***senza bloccarsi*** in attesa che il destinatario esegua l'operazione `{cpp}m = q.arecieve(p)`

>[!abstract] Recieve
>Sintassi:
>- `{cpp}m = q.arecieve(p)`

Il *destinatario* `q` riceve il messaggio `m` dal processo `p`
Se il *mittente* non ha ancora spedito alcun messaggio, il *destinatario* si ***blocca*** in attesa di ricevere un messaggio
>[!note] È possibile lasciare il mittente non specificato

 In alcuni modelli, i canali con messaggi asincroni sono chiamati ***ports***.
##### Totalmente Asincrono
>[!example] Send
>Sintassi:
>- `{cpp}p.asend(m, q)`
>
>Il *mittente* `p` spedisce il messaggio `m` al processo `q`, ***senza bloccarsi*** in attesa che il destinatario esegua l'operazione `{cpp}m = q.nb-recieve(p)`

>[!abstract] Recieve
>Sintassi:
>- `{cpp}m = nb-recieve(p)`
>
> Il *destinatario* `q` riceve il messaggio `m` dal processo `p`
> Se il *mittente* non ha ancora spedito alcun messaggio, il la funzione ***termina*** ritornando un *messaggio nullo*
> >[!note] È possibile lasciare il mittente non specificato

### Schemi di Comunicazione
> [!caution] One to One
> Nella comunicazione **one to one** un *canale* può essere usato ***solo da una coppia di processi***.

Tipico in comunicazione *sincrona*.


> [!summary] Many to Many
> Nella comunicazione **many to many** un *canale* può essere usato da ***multipli mittenti*** e ***multipli ricevitori***.

Metodo più *generale*.

> Problemi:
- competizione nella ricezione dei messaggi.
- Non determinismo.


> [!example] Many to One
> Approccio tipicamente usato con le *porte*, ogni porta ha un ***singolo ricevitore***, ma ***multipli mittenti***.

###### Esempio: Allocatore di Risorse

| [[../Critical Section/Meccanismi per la Coordinazione#Monitor\|Monitor]]-Based | Process-Based                              |
| ------------------------------------------------------------------------------ | ------------------------------------------ |
| Variabili Permanenti                                                           | Local Server Variables                     |
| Identificatori di procedura                                                    | `request` channel e tipo delle operazioni  |
| Chiamata di procedura                                                          | `send request(...)` e `receive reply(...)` |
| Entrata in nel monitor                                                         | `receive request()`                        |
| Ritorno della procedura                                                        | `send reply()`                             |
| `wait`                                                                         | Salvataggio delle richieste *pending*      |
| `signal`                                                                       | Recupero delle richieste *pending*         |
| Corpo delle procedure                                                          | Casi nello `switch`                        |

#### Guarded Communication
> Ideato da [[../../Algoritmi e Strutture Dati/Strutture Dati/Grafi/Cammini Minimi/Algoritmo di Dijkstra|Dijkstra]].

> [!question] Come posso ricevere messaggi che arrivano da multipli canali allo stesso momento?

>***Soluzione: Guards***
- Le *guards* sono un meccanismo utilizzato per realizzare una `receive` *selettiva*

```
B ; C -> S
```

Dove:
- `B` è una espressione booleana, se omessa il valore è *true*
- `C` è una operazione di comunicazione (tipicamente `receive`)
- `S` è un blocco o una lista.

`B` e `C` compongono la ***guardia***.
- Una *guard* ha successo se `B` è vera e eseguire `C` non causa un delay
- Fallisce se `B` è falsa
- Blocca `C` se non può essere ancora eseguita

##### Selection
> Una guarded communication può essere inserita all'interno di un simil `switch` statement

```
if B1 ; C1 -> S1;
[] B2 ; C2 -> S2;
[] B3 ; C3 -> S3;
fi B4 ; C4 -> S4;
```

> ***Semantica***
1. Prima si valuta l'espressione booleana delle *guards*.
	- Se tutte falliscono, allora termina senza effetto.
	- Se almeno una o più hanno successo, se ne sceglie una tra quelle in maniera non deterministica.
	- Se tutte sono bloccate, aspetta che una abbia successo.
2. Esegui l'operazione `C` della guard selezionata.
3. Esegui il blocco `S`

``` title:example
if nReqs < max; receive computeSum(a,b,i)
	-> nReqs+=1; send result[i](a+b)
[] nReqs < max; receive computeMul(a,b,i)
	-> nReqs+=1; send result[i](a*b)
fi
```

##### Loop
> Con l'istruzione `loop` il processo di *selezione* è ripetuto fino a quando tutte le guard falliscono.

```
do B1 ; C1 -> S1;
[] B2 ; C2 -> S2;
[] B3 ; C3 -> S3;
od B4 ; C4 -> S4;
```

### Interazione Peer to Peer
> [!info] 
> Tre soluzioni diverse per ***decentralizzare la responsabilità*** tra nodi che interagiscono.

> Esempio:
- Propagazione di un valore in una rete.
- $N$ processi, ciascuno con un valore locale intero $v$
- l'obbiettivo per ciascun processo è quello di imparare il più *piccolo* e *grande* valore tra gli $N$ nodi.

##### Soluzione 1: Centralizzato
> [!tldr] Idea
> Un ***processo coordinatore*** che riceve i valori dagli altri processi e stabilisce il massimo e il minimo.

```go
chan values(int), results[n](int smallest, int largest);
process P[0] { #coordinator
	int v = ....;
	int new, smallest = v, largest = v; # initial state
	for i in [ 1... n-1] {
		receive values(new);
		if (new < smallest)
			smallest = new;
		if (new > largest)
			largest = new;
	}
	# send the result to the other processes
	for i in [1...n-1]{
		send results[i](smallest,largest);
	}
}
process P[i]{
	int v = ..., smallest, largest;
	send values(v);
	receive results[i](smallest, largest);
}
```

- Basso numero di messaggi
- Bottleneck del processo coordinatore
- Ricezioni del coordinatore ritardate

##### Soluzione 2: Simmetrica
> [!tldr] Idea
> Ogni processo esegue lo stesso algoritmo, il primo invia il proprio valore a tutti gli altri.

Ciascun processo calcola il minimo e il massimo.

```go
chan values[n](int);
process P[i = 0 to n - 1] {
	int v = ....;
	int new, smallest = v, largest = v; # initial state
	# send my values to other processes
	for j in [0...n-1], j != i {
		send values[j](v);
		# gather values and save the smallest and largest
		for k in [1...n-1]{
			receive values[i](new);
			if (new < smallest)
				smallest = new;
			if (new > largest)
				largest = new;
		}
	}
}
```

- Alto numero di messaggi ($N\cdot(N-1)$)
- Concorrenza massimizzata

##### Soluzione 3: Anello
> [!tldr] Idea
> Si organizzano i processi in un ***anello logico***.

Ciascun processo $P[i]$ riceve messaggi dal predecessore e li invia al successore.
- 2 stadi: *determinare i valori* max e min e *propagare* l'informazione.

```go
chan values(int), results[n](int smallest, int largest);
process P[0] { #coordinator
	int v = ....;
	int new, smallest = v, largest = v; # initial state
	send values[1](smallest,largest);
	receive values[0](smallest,largest);
	send values[1](smallest,largest);
}

process P[i = 1 to n - 1]{
	int v = ..., smallest, largest;
	receive values[i](smallest, largest);
	if (v < smallest)
		smallest = v;
	if (v > largest)
		largest = v;
	send values[(i+1)%n](smallest,largest);
	receive values[i](smallest, largest);
	send values[(i+1)%n](smallest,largest);
}
```

- Basso numero di messaggi
- Concorrenza limitata

### Actors
> Concetto creato per l'unificazione della programmazione ad oggetti e la [[../Concorrenza nei sistemi|Concorrenza]].

> [!code] Modello
> L'***actor model*** è una teoria matematica che tratta gli "*Attori*" come le primitive universali di una computazione concorrente.

Il passaggio di messaggi asincroni avviene tra oggetti reattivi chiamati *actors*.
- Tutto è un *attore* con **identificatore** e **mailbox** (dove i messaggi sono messi in coda) univoci.

Ogni interazione avviene tramite il ***passaggio di un messaggio asincrono***.


> [!info] Astrazione degli attori
> Un ***attore*** è una entità che incapsula uno *stato*, un *comportamento* e un *flusso di controllo logico*.

Un classico oggetto nella programmazione ad oggetti **non incapsula** un flusso di controllo.

Il concetto degli *attori* è simile a quello dell'[[Programmazione Asincrona#Modello di Esecuzione|event loop]].

```go
for {
	msg <- waitForMsg()
	handler <- selectHandler(msg)
	execute(handler)
}
```

Il comportamento è definito dagli ***handlers***
- Ciascun handler è una sequenza di azioni che modificano lo stato interno dell'attore, inviano messaggi e creano altri attori.
#### Primitive
> Si utilizzano solo tre primitive per comporre il comportamento di un attore.

> [!caution] Send
> ***Invia*** in maniera asincrona un messaggio ad uno *specifico attore*.

Il `send` sta alla programmazione concorrente come l'invocazione di una funzione sta alla programmazione sequenziale.

Nel modello di base, i messaggi inviati verranno prima o poi consegnati.
- Non si possono fare assunzioni su *quanto tempo ci mette* ad essere consegnato.
- Non si possono fare assunzioni sull'*ordine dei messaggi* ricevuti, anche se due messaggi sono inviati sequenzialmente dallo stesso mittente.
	- L'ordine deve essere stabilito attraverso lo scambio con pattern di scambi di messaggi.


> [!def] Create
> ***Crea*** un attore con un *comportamento* specificato.

Sta alla programmazione concorrente come l'astrazione di una funzione sta alla programmazione sequenziale.

> [!code] Become
> Specifica un ***nuovo comportamento*** (*stato locale*) che l'attore userà per rispondere ai prossimi messaggi che processa.

Da agli attori un *comportamento basato sulla storia* necessario per oggetti condivisi mutabili.

Un attore può solo comunicare con gli altri attori a cui è *connesso*.
- Connesso significa che ***si conoscono gli identificatori***.


#### Aspetti Chiave
> Il comportamento di un attore è ***puramente*** [[Reactive Programming|reattivo]].
- Un attore lavora solo quando riceve un messaggio.
- Bloccato quando non riceve messaggi.

> Incapsulamento dello *stato*
- Un attore non può direttamente accedere allo stato di un altro attore.

> Semantica a ***macro step***
- Una volta ricevuto un messaggio, la computazione corrispondente è eseguita completamente prima che venga servito un altro messaggio.
- Evita le [[../../Sistemi Operativi/Teoria/8 - Concorrenza#Race Condition|race conditions]].
- Complica notevolmente la programmazione

> ***Fairness*** nella *consegna* e *processing* dei messaggi
- Un messaggio inviato ad un attore sarà prima o poi consegnato e processato.

> ***Trasparenza*** nella posizione
- Per inviare un messaggio ad un attore non serve conoscere la sua posizione, ma solo l'identificativo.

#### Sincronizzazione e Ordinamento
> Concetti che si ottengono attraverso l'***invio di messaggi***.

> [!caution] Sincronizzazione
> Ci sono due pattern di comunicazione comunemente usati.
> - Remote Procedure Call-like messaging
> - Local Synchronization constraints

>`RPC`

Invio di richieste e attesa delle risposte prima di procedere, si può implementare come un [[../../Reti/Introduzione/Comunicazione#Server e Client|protocollo]]:
1. Il client invia una richiesta
2. Il client inizia ad ascoltare per messaggi in arrivo
3. Se il messaggio in arrivo corrisponde alla risposta della richiesta, il client esegue le sue azioni
	1. Se non corrisponde, il messaggio deve essere gestito.
	2. Continua finché non trova la risposta.


> [!danger] Il problema dell'Ordinamento
> Il numero di possibili ordinamenti con cui i messaggi arrivano è ***esponenziale*** nel numero di messaggi che sono in *sospeso* in un certo momento.

Un mittente potrebbe non conoscere lo stato dell'attore ricevitore.
- Potrebbe essere in uno stato in cui non riesce a processare il messaggio che sta ricevendo.
