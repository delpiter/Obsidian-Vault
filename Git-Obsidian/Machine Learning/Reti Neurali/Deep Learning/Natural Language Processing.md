> Il natural language processing è uno dei settori in cui il [[Deep Learning]] ha dato maggiori contributi.

> [!summary] Alcune Applicazioni

- Text ***Classification***
- Entity Extraction o Named Entity Recognition.
- Summarization
- Generation
- Machine Translation
- Coding
- Question Answering
- Digital Assistant e Chatbots
- Automatic Speech Recognition

## Tokenization
---
> [!cite] Definizione
> La ***tokenization*** è il processo di *suddivisione di un testo* in unità più piccole dette [[Grammatiche a Struttura di Frasi#Tokenization|token]] che costituiscono la sequenza di input fornita ai modelli di `NLP` e quella prodotta in output dagli stessi.

I token possono essere:
- Parole intere
- Parti di parole
- Singoli caratteri o simboli (emoji).

> [!question] Perché i token?

Usare un **token** invece di **parole** consente di lavorare:
- simultaneamente con *più lingue* anche basate su alfabeti diversi
- con simboli usati nei linguaggi di programmazione, etc

L' insieme *totale* di token utilizzabili da un modello definisce il suo ***vocabolario***.
- `GPT-2` e `GPT-3` hanno un vocabolario di circa $50k$ token.

### Word Embedding
> Fornire ai modelli gli `ID` dei token non è efficace, non codifica la semantica e la similarità tra parole.

> [!abstract] Info
> Le tecniche di ***word*** o ***token embedding*** associano a ogni parola/token del vocabolario un *vettore* di dimensionalità contenuta (es $512$).

Token di significato simile sono associate a ***vettori vicini nello spazio***.
- `Word2Vec` è uno dei primi modelli di rete neurale che può essere addestrato per produrre l'embedding a partire da un corpus di testi.

Nei modelli più recenti l'embedding ***viene appreso insieme al resto dei parametri*** durante il training.

La rappresentazione delle parole con vettori nello spazio multimediale consente di calcolare ***similarità semantica*** tramite distanza Euclidea.
- Consente di manipolare concetti con operazioni algebriche

Per esempio $\text{king} - \text{man} + \text{woman}\approx \text{queen}$

Questo è possibile anche in contesti più complessi, manipolando embedding di input multimediali nello spazio latente.

![[WordEmbedding.png]]

>[!hint] Generazione Autoregressiva
> In un modello generativo [[Recurrent Neural Network|sequence to sequence]] il risultato viene prodotto ***token by token*** in maniera *autoregressiva*.

Il token $i$-esimo prodotto è appeso all'input che produce il token $i+1$-esimo e continua iterando in questo modo.

L'inizio e la fine della sequenza di token (frasi di lunghezza variabile) sono gestiti da token speciali:
- Start of Seqeuence: `<SOS>`
- Endo of Sequence: `<EOS>`


#### Neural Machine Translation con RNN
>Elaborazione di sequenze in modalità *many-to-many*.

> [!caution] Traduzione di frasi in lingue

La traduzione è l'applicazione più nota:
- I modelli più utilizzati sono architetture `RNN` di tipo *encoder-decoder* con meccanismi di attenzione.
- Nel decoder si opera in modo autoregressivo, ovvero si genera un token per volta, che viene riportato in input per la successiva generazione.

