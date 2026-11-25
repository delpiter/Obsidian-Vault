## Data Fabric
---
> Si crea una piattaforma che leghi virtualmente i dati tra di loro.

> [!abstract] Info
> Il ***data fabric*** permette un accesso e una *condivisione* in un **ambiente distribuito** anche multi-cloud.

È un'architettura unificata con un insieme integrato di tecnologie e servizi progettata per fornire dati integrati e arricchiti:
- Al **momento** giusto
- Nel **metodo** giusto
- Al giusto **consumatore** di dati.

Si usa quando il sistema ha ***sempre più sorgenti*** e di conseguenza ***sempre più informazioni***.

> [!tldr] Idea
> L'obbiettivo è quello di estrarre metadati attraverso algoritmi complessi (spesso modelli di ***machine learning***) e creare legami virtuali forti.


## Data Ops
---
> Evoluzione del DevOps (***dev***elopment and ***op***eration***s***) inteso come sviluppo e messa in produzione.


> [!cite] Data Ops
> Il ***data ops*** è una pratica di data management il cui focus è quello di migliorare la comunicazione, l'integrazione e l'automazione dei flussi di dati tra manager e consumer.
> 

Regole di Base:
- Stabilire misure di progresso e performance
- Automatizzare il massimo numero di fasi del flusso di dati
- Stabilire una disciplina di governance
- Progettare il processo per la crescita e estensione

## Data Mesh
---
> [!tldr] Idea
> Il ***data mesh*** è un approccio *socio-tecnico decentralizzato* per la gestione e accesso di dati analitici su larga scala.

La forza sta nell'organizzazione.
- È anche un "***patto***" che si fa all'interno dell'organizzazione

L'obbiettivo è quello di abilitare le organizzazione a diventare ***maggiormente data driven*** cambiando il modo in cui organizzano i propri team e le proprie architetture dati.

L'**integrazione è fondamentale**, ma più si ingrandisce l'azienda **meno è possibile** creare un *hub centralizzato*.

![[attachements/DataMesh.png]]

> Prendo atto che una integrazione complessiva non è fattibile e mi adatto ad un sistema non centralizzato.

> [!tldr] Idea
> Delego l'***ownership dei dati*** a diverse divisioni in base ai domini.

I team di lavoro sono organizzati per competenza tecnologica e non per competenza di business.
- Rischio di difficoltà nel comprendere a pieno le esigenze del business.
- Il business ha scarsa fiducia nel dato.

>[!warning] C'è una grande difficoltà nell'individualizzazione di chi ha l'ownership del dato.


> [!missing] Data mesh vs Data Fabric

Data fabric e data mesh definiscono architetture per accedere ai dati attraverso più tecnologie e piattaforme
- ***Fabric*** cerca di centralizzare e coordinare la gestione dei dati, si basa molto sui metadati.
- ***Mesh*** fa enfasi sulla decentralizzazione e sulla autonomia del dominio dei dati, si concentra più sul cambiamento organizzativo, sulle persone e sui processi.
### Principi del Data Mesh
#### Domain Ownership
> [!quote] Info
> I ***domini sono responsabili delle pipeline*** di ingestion, pulizia e aggregazione dei dati al fine di generare assets utilizzabili e consumabili.

Una volta che i dati sono stati forniti e trasformati dal rispettivo dominio, gli owners possono sfruttare i dati per esigenze ***analitiche o operazionali***.

#### Data as a Product
> [!quote] Info
> L'idea è trattare i *dati* come un ***prodotto vero e proprio***, destinato a consumatori interni ed esterni al dominio, anziché come un semplice sottoprodotto dei processi operativi.

Caratteristiche più importanti di un *data product*:
- **Individuabile** (discoverable), tramite un catalogo
- **Indirizzabile** (addressable), con un identificatore univoco e stabile
- **Comprensibile**, con documentazione e metadati chiari
- **Affidabile e veritiero**, con garanzie di qualità
- **Interoperabile**, con standard comuni per combinarlo con altri prodotti
- **Sicuro**, con accessi e policy ben definiti
- **Accessibile in modo nativo**, tramite interfacce adatte ai diversi consumatori

#### Federated Computational Governance
> [!quote] Info
> Una implementazione di *data mesh* richiede un ***modello di governance*** che abbracci allo stesso tempo:
> - ***Decentralizzazione in domini*** e ampia autonomia dei team nella definizione di data product
> - Definizione di un ***set di regole globali*** da applicare a tutti i data product e alle interfacce di comunicazione.

Un fattore critico di successo per il ***data mesh*** è riuscire a trovare e mantenere un giusto equilibrio tra *centralizzazione* e *decentralizzazione*.
- Va definito quali *decisioni* devono essere **prese localmente** e quali invece **definite globalmente**.

#### Self-Service Platform
> [!quote] Info
> La data platform ***deve fornire i servizi utili*** ai team di dominio al fine di poter *creare*, *gestire* e *pubblicare* i propri data product in ***autonomia***, senza dipendere da un team centrale.

È necessario predisporre una ***self serve data infrastructure***:
- Una data platform che espone servizi e funzionalità che abilitano i team di dominio a gestire il ciclo di vita dei data product in autonomia.

Rende *sostenibile la decentralizzazione*:
- I domini ottengono **autonomia** e **velocità**
- L'organizzazione mantiene **coerenza**, **sicurezza** e **interoperabilità** grazie a strumenti e standard comuni.