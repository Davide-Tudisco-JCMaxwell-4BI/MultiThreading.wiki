## <b> COS'è UN THREAD? </b>
<p> e' una parte di un programma che viene eseguito contemporaneamente ad altre parti dello stesso programma. I threads possono collaborare, condividere risorse e comunicare fra di loro. </p>
## <b> CONCETTI BASE DEL MULTITHREADING </b>
<p> MAIN e' un thread come gli altri e quindi puo' terminare prima che gli altri </p>
<p> Piu' THREADs vengono eseguiti allo stesso tempo </p>
<p> THREADs possono essere interrotti e hanno la possibilita' di interrompersi in modo pulito </p>
<p> THREADs possono essere definiti mediante una CLASSE che implementa un'INTERFACCIA Runnable </p>
<p> THREADs possono essere avviati in modo indipendente da quando sono stati definiti </p>
<p> posso passare parametri al THREADs tramite il costruttore della classe Runnable </p>
## <b> CONCETTI CHE HO IMPARATO SVOLGENDO L'ESERCIZIO TICTACTOE </b>
<p> Creazione di un thread e la partenza immediata di esso tramite il comando thread.start(). </p>
<p> Aspettare che tutti i threads terminino e successivamente stampare il punteggio finale utilizzando il comando thread.join(). </p>
<p> Modificare il tempo di "sleep" (ovvero in quanto tempo il thread si avvia) in modo che sia random utilizzando il comando [esempio: casuale=100+(int)(Math.random()*300) ] e utilizzando la libreria java.lang.Math.random. </p>
<p> Come incrementare il punteggio quando un determinato thread capiti dopo un altro thread , tramite contatore (per incrementare il punteggio)e un operatore booleano che nel caso sia true , il contatore si incrementerà di 1 in caso contrario non succederà nulla. </p>
