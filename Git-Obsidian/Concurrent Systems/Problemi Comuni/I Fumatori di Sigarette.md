## Il problema dei fumatori
---
> Problema di sincronizzazione proposto da ***S. Patil*** per investigare i limiti dei [[../Critical Section/Meccanismi per la Coordinazione#Semafori|semafori]]

>[!cite] Definizione
> Si assume di avere un gruppo di 4 persone, 3 ***fumatori*** e un ***agente***.
> Per "*rollare*" una sigaretta sono necessari 3 ingredienti:
> - Cartine
> - Tabacco
> - Accendini
> 
> Ciascuno dei 3 fumatori hanno una ***fonte infinita*** di una delle 3 risorse, mentre l'agente ha una fonte infinita di tutte le risorse.

I quattro partecipanti ripetutamente eseguono le seguenti azioni:
1. L'agente mette due dei 3 ingredienti sul tavolo
2. Il fumatore che ha l'ingrediente rimanente si fa una sigaretta e la fuma


> [!todo] Problema
> L'obbiettivo è scrivere un programma per ***sincronizzare gli agenti e i fumatori***.

Patil inserì dei vincoli molto restrittivi:
- La soluzione non può usare un ***array di semafori***
- Non può usare i *conditional statements*.

 Con questi vincoli il problema è ***impossibile***.
