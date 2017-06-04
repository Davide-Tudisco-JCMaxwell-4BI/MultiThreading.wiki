## <b> VISUALIZZAZIONE ESERCIZIO 2 SENZA SYNCHRONIZED </b> <a href="https://imgbb.com/"><img src="https://image.ibb.co/kCStFv/esercizio_2_senza_sync.png" alt="esercizio_2_senza_sync" border="0"></a>
<p> Noteremo che senza il synchronized, altri threads possono intromettersi  senza che il programma se ne accorga. In questo modo il programma non funzionerà più in modo corretto.</p>



## <b> VISUALIZZAZIONE ESERCIZIO 2 </b> <a href="https://imgbb.com/"><img src="https://image.ibb.co/mbeUoF/esercizio_2.png" alt="esercizio_2" border="0"></a><br /><a target='_blank' href='https://it.imgbb.com/'>image upload</a><br />





## <b> VISUALIZZAZIONE ESERCIZIO 1 </b> ![![visualizzazione esercizio 1](http://i65.tinypic.com/25tdjzn.png)
## <b> COS'è UN THREAD? </b>
<p> Un thread è un filo che unito a più fili dello stesso tipo forma un fascio di fili che lavorano insieme (contemporaneamente) e costituiscono un unico programma che verrà successivamente unito ad altre parti dello stesso programma. I threads possono collaborare, condividere risorse e comunicare fra di loro. </p>
<b> CONCETTI BASE DEL MULTITHREADING </b>
<p> - MAIN è il thread principale da cui vengono creati e avviati tutti gli altri threads. </p>
<p> - Più threads possono essere eseguiti nello stesso momento </p>
<p> - I threads possono essere interrotti e hanno la possibilità di terminare in modo pulito </p>
<p> - I threads possono essere definiti mediante una classe che implementa un'interfaccia runnable </p>
<p> - I threads possono essere avviati in modo indipendente da quando sono stati definiti </p>
<p> - Tramite il costruttore della classe runnable si possono passare parametri al thread </p>
<b> CONCETTI CHE HO IMPARATO SVOLGENDO L'ESERCIZIO TICTACTOE </b>
<p> - Creazione di un thread e la partenza immediata di esso tramite il comando thread.start(). </p>
<p> - L'utilizzo di "static" che nel caso sia messo nella dichiarazione della variabile del thread, visualizzi non più un solo thread con accanto un valore, ma visualizzi 2 thread diversi con accanto un solo valore. In questo caso non sapremo più di che thread farà parte quel valore. </p>
<p> - Aspettare che tutti i threads terminino e successivamente stampare il punteggio finale utilizzando il comando thread.join(). </p>
<p> - Modificare il tempo di "sleep" (ovvero in quanto tempo il thread si avvia) in modo che sia random utilizzando il comando [esempio: casuale=100+(int)(Math.random()*300) ] e utilizzando la libreria java.lang.Math.random. </p>
<p> - Come incrementare il punteggio quando un determinato thread capiti dopo un altro thread , tramite contatore (per incrementare il punteggio)e un operatore booleano che nel caso sia true , il contatore si incrementerà di 1 in caso contrario non succederà nulla. </p>

## <b> COS'è UN MONITOR? <b> 
<p> Il monitor (semaforo) è un oggetto che fornisce delle variabili ai threads. Si sostituisce alla variabile static, e  fa si che i thread non utilizzino la stessa variabile (con il probabile conflitto) dato che più threads potrebbero accedere nello stesso momento senza controlli. Il monitor ha dei metodi che forniscono l'accesso alla variabile condivisa , questi metodi sono contraddistinti dalla parola SYNCHRONIZED, e grazie a questo metodo (SYNCHRONIZED) riusciremmo a gestire la  problematica  di accesso, estinguendo i conflitti tra i vari threads. </p>
 <b> SYNCHRONIZED </b>
<p> Il SYNCHRONIZED rispecchia i colori rosso e verde del semaforo proprio perchè da l'accesso ad un solo thread, e quando esso ha terminato passa l'accesso al thread seguente, riuscendo così a gestire tutti i threads. </p>
## <b> WAIT </b>
<p> Il metodo Wait mette il thread corrente in attesa che un altro thread chiami i metodi notify o notifyAll sullo stesso oggetto. Inoltre il metodo Wait è un metodo bloccante (mette in attesa il thread) e quando esso viene  chiamato su un thread, Java sospende il metodo e lo aggiunge alla coda d’attesa dei threads. Il wait nel codice è stato utilizzato per mettere in attesa i filosofi per l'utilizzo delle forchette (dato che un filosofo per mangiare ha bisogno di 2 forchette). </p>
<b> NOTIFY </b>
<p> Il metodo Notify ha il compito di risvegliare un thread, il thread risvegliato è casuale, e se più thread sono in
attesa (metodo Wait), la scelta avviene in maniera arbitraria (scelta dipendente dall’implementazione della macchina
virtuale Java).</p>
<b> NOTIFY ALL </b> 
<p> Esattamente come Notify, ma risveglia tutti i
threads in attesa per l’oggetto in questione. Nel codice è stato utilizzato per notificare (dire) a tutti i filosofi che le forchette erano di nuovo disponibili. </p>
<b> ENUM </b>
<p> ENUM  può essere semplicemente pensato come un modo per vincolare una variabile a poter assumere solo un determinato set di valori (definiti dallo sviluppatore) senza ricorrere alla mediazione di costanti intere, con la possibilità di avere una classe.  Le variabili di tipo Enum definiscono un tipo di dati che può assumere un insieme limitato e fissato di valori. Nel codice viene utilizzato nella classe Azione definendo appunto delle azioni contrassegnate con dei valori (0,1,2,ecc..). Infatti viene poi utilizzato con lo switch in cui ogni case richiamerà una delle azioni definite precedentemente. </p>