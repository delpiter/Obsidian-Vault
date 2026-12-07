## Da MLP a CNN
---
> $1962$ viene scoperta la presenza nella corteccia visiva di due tipologie di neuroni:

***Simple Cells***
- agiscono come feature detector locali *fornendo selettività*.

***Complex Cells***
- Fondono gli output di simple cell in un intorno *garantendo invarianza*.

> [!tldr] Convolutional Neural Networks
> Una rete `CNN` differisce da una [[Git-Obsidian/Machine Learning/Reti Neurali/Neurone#Neurone Artificiale|MLP]] per due aspetti:
> - ***Processing locale***: i neuroni sono connessi solo *localmente* ai neuroni del livello precedente.
> - ***Pesi condivisi***: i pesi sono condivisi a gruppi, neuroni diversi dello stesso livello eseguono lo ***stesso tipo di elaborazione***.
>
>>[!done] Esplicitamente progettate per ***image processing***

Questo implica:
- Una forte riduzione del **numero di connessioni**
- Una forte riduzione del **numero di pesi**

![[CNN.png]]

### Architettura di una CNN
>[!cite] Info
>Una `CNN` è composta da una gerarchia di livelli.
>Il livello di input è ***direttamente collegato*** ai `pixel` dell'immagine, gli ultimi livelli sono generalmente `MLP` ***fully connected*** e operano come classificatori, mentre nei livelli intermedi si usano ***connessioni locali*** e ***pesi condivisi***.

Le connessioni locali e condivise fanno sì che i neuroni processino nello stesso modo porzioni diverse dell'immagine.

#### Convoluzione
> Operazione più importante di image processing, attraverso si applicano ***filtri digitali***.

> [!summary] Filtri
> Un ***filtro*** digitale è una *piccola maschera di pesi* `2D`, che viene fatta scorrere sulle diverse posizioni di input.

Per ogni posizione viene generato un valore di output, eseguendo il *prodotto scalare* tra la maschera e la porzione dell'input coperta.

![[Git-Obsidian/Machine Learning/Reti Neurali/Deep Learning/attachements/Convolution.png]]

> Esempio di filtro: *evidenzia bordi*

$$
\begin{bmatrix}
-1 & -1 & -1 \\
-1 & 8 & -1 \\
-1 & -1 & -1
\end{bmatrix}
$$
- Se i pixel sono tutti più o meno uguali il prodotto finale si aggira sullo $0$, se sono molto diversi il risultato risalta.

> [!hint] Neuroni
> Consideriamo i `pixel` come **neuroni** e le due immagini di input e di output come **livelli successivi di una rete**.

Dato un filtro $3\times3$ se colleghiamo un neurone ai $9$ neuroni che esso "copre" nel livello precedente e utilizziamo i pesi del filtro come pesi delle connessioni $w$:
- notiamo che un classico neurone ***esegue di fatto una convoluzione***


Ignorando il bias:
$$
net= \sum_{j=1}^{9} w_{j}\cdot in_{j}
$$

##### Volumi
> [!abstract] Info
> I neuroni di ciascun livello sono organizzati in ***griglie o volumi*** `3D`.

![[Volumes.png]]

Sui piani `width` e `height` si conserva l'organizzazione spaziale "*retinotipica*" dell'immagine di input.

La terza dimension `depth` individua le diverse ***feature map***.

Il filtro opera su una *porzione del volume di input*:
- Nell'esempio ogni neurone del volume di output è connesso a $5\times 5 \times 3$ neuroni del livello precedente.

![[3dConvolution.png]]

Ciascuna "***fetta***" di neuroni (`depth`) denota una feature map.

> Nell'esempio troviamo:
- $3$ feature map nel volume di input ($32\times 32$)
- $6$ feature map nel volume di output ($28\times 28$)

I pesi sono ***condivisi a livello di feature map***.
- I neuroni di una stessa feature map processano porzioni diverse del volume di input nello stesso modo.

> Nell'esempio:
- Il numero di connessione tra i livelli è $\underbrace{ (28\times 28\times 6) }_{ \text{Neuroni out} } \times \underbrace{ (5\times 5 \times 3) }_{ \text{Feature map dim} }$
- Il numero di pesi è $6\times(5\times 5\times 3+1)$ rispetto alle $(28\times 28\times 6) \times (32\times 32 \times 3)\approx 63\text{mln}$ di una classica `MLP`.

###### Dimensione di output
> La dimensione della feature map in output varia in base ai seguenti parametri, oltre a quelli già determinati.

> [!caution] Stride
> Il filtro `3D` viene fatto scorrere sul volume di input solitamente con passi unitari.
> È possibile utilizzare un passo (o ***stride***) maggiore.

Riduce la dimensione delle feature map nel volume di output e di conseguenza il numero di connessioni.
- Spesso usato uno stride più elevato ($2$ o $4$) nei *livelli iniziali* della rete.


> [!abstract] Padding
> È possibile aggiungere un ***bordo*** con valori $0$ al volume di input.

Con il parametro `Padding` si denota lo spessore in `pixel` del bordo.


> [!cite] Dimensione di output
> Sia $W_{out}$ la dimensione (*orizzontale*) della feature map di output e $W_{in}$ la corrispondente dimensione dell'input.
> Sia inoltre $F$ la dimensione orizzontale del filtro.

Allora vale la seguente ***relazione***:
$$
W_{out}=\displaystyle{\frac{(W_{in}-F+ 2\cdot \text{Padd})}{Stride}}+1
$$

#### Pooling
> [!tldr] Idea
> Un livello di ***pooling*** esegue una aggregazione delle informazioni nel *volume di input*.

Genera una feature map di ***dimensione inferiore***.
- Si applica a ciascuna feature map del volume.

L'obbiettivo è conferire *invarianza* rispetto a semplici trasformazioni dell'input, **mantenendo le informazioni significative** per la discriminazione.

> Sono due gli operatori di aggregazione più usati:

***Max Pooling***:
- Seleziono massimo tra elementi del filtro
- Ha effetto "*aliasing*", ma preserva di più le informazioni.

***Average Pooling***:
- Calcolo la media degli elementi del filtro


> [!missing] Attenzione
> A differenza di un qualsiasi altro layer della rete, questo non causa un aumento di pesi (***no parametri***)

#### Esempio
> Calcoliamo il numero di pesi e connessioni nella seguente rete:

> ***Architettura***
- *Input*: Immagini `RGB` $32\times32\times3$;
- *Conv1*: Filtri:$5\times5$, FeatureMaps: $16$, stride: $1$, padding: $2$, attivazione: `Relu`
- *Pool1*: Tipo: **Max**, Filtri $2\times2$, stride: $2$
- *Conv2*: Filtri:$5\times5$, FeatureMaps: $20$, stride: $1$, padding: $2$, attivazione: `Relu`
- *Pool2*: Tipo: **Max**, Filtri $2\times2$, stride: $2$
- *Conv3*: Filtri:$5\times5$, FeatureMaps: $20$, stride: $1$, padding: $2$, attivazione: `Relu`
- *Pool3*: Tipo: **Max**, Filtri $2\times2$, stride: $2$
- *Output*: `Softmax`, NumClassi: $10$

![[CNNExample.png]]

- Neuroni totali: $31.562$
- Connessioni totali: $3.942.784$
- Pesi totali $22.466$ (inclusi i bias)


> [!hint] Osservazione
> In una `CNN` comune (es AlexNet) la maggior parte dei pesi si trova nei layer finali `MLP` fully connected.

### Training e Transfer Learning
> Il training di `CNN` complesse su dataset di grandi dimensioni può richiedere giorni/settimane di tempo macchina anche se eseguito su `GPU`.

>[!info] Transfer Training
> Con ***transfer training*** si intende l'insieme di tecniche usate per aggiornare una rete per considerare un nuovo problema (es. una ***nuova classe***).

> ***Fine Tuning***
- Si parte da una rete pre addestrata su un problema simile
	- Si rimpiazza il livello di output con un ***nuovo livello di output***.
	- si eseguono nuove iterazioni di addestramento ([[Git-Obsidian/Machine Learning/Reti Neurali/Training#Stochastic Gradient Descent|SGD]]) per ottimizzare i pesi rispetto alle peculiarità del nuovo dataset (solo i pesi rimpiazzati).
		- Non si usa `Adam` in quanto non serve un aggressivo cambio di pesi.

> ***Riutilizzo Features***
- si utilizza una rete esistente (pre-trained) senza fine-tuning.
- Si estraggono (a livelli intermedi) le feature generate dalla rete durante il passo forward.
- Si utilizzano queste feature per addestrare un classificatore esterno (es. [[Support Vector Machines|SVM]]) a classificare i pattern del nuovo dominio applicativo.

