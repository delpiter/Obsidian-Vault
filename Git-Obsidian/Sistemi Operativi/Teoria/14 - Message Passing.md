![[../../Concurrent Systems/Programmazione Asincrona/Message Passing Model#Introduzione]]
###### Modello Sincrono, dato quello Asincrono
```cpp title:"Message Passing Sincrono dato l'Asincrono"
void ssend(Object msg, Process q) { 
	asend(msg, q); 
	ack = areceive(q);
} 

Object sreceive(p) { 
	Object msg = areceive(p); 
	asend(ack, p); 
	return msg; 
}
```

###### Modello Asincrono, dato quello Sincrono
```cpp title:"Message Passing Asincrono dato il Sincrono"
/* p identifies the calling process */ 
void asend(Object m, Process q) { 
	ssend(“SND(m,p,q)”, server); 
} 

void areceive(Process q) { 
	ssend(“RCV(p,q)”, server); 
	Object m = sreceive(server); 
	return m; 
} 

process server { 
/* One element x process pair */ 
	int[][] waiting; 
	Queue[][] queue; 
	while (true) { 
		handleMessage(); 
	} 
} 

void handleMessage() { 
	msg = sreceive(*); 
	if (msg == ) { 
		if (waiting[p,q]>0) { 
			ssend(m, q); 
			waiting[p,q]--; 
		} else { 
			queue[p,q].add(m); 
		}
	} else if (msg == ) { 
		if (queue[p,q].isEmpty()) { 
			waiting[p,q]++; 
		} else { 
			m = queue[p,q].remove(); 
			ssend(m, dest); 
		} 
	}
}
```