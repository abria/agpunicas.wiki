# Quadtree

Il `Quadtree` e una struttura di partizionamento spaziale. Serve a ridurre il numero di oggetti da esaminare quando si cerca cio che si trova in una zona della scena.

Senza una struttura spaziale, una ricerca deve spesso controllare tutti gli oggetti. Con il quadtree si visitano principalmente i quadranti che intersecano l'area richiesta.

## Come organizza lo spazio

Il costruttore riceve il rettangolo che costituisce la radice. `GameScene` usa normalmente il rettangolo della scena ingrandito rispetto al centro, cosi da lasciare un margine per gli oggetti vicini ai bordi. Quando un nodo contiene molti oggetti, viene diviso in quattro quadranti.

```mermaid
flowchart TD
    R[Radice: intera scena]
    R --> A[Quadrante 0]
    R --> B[Quadrante 1]
    R --> C[Quadrante 2]
    R --> D[Quadrante 3]
```

L'implementazione e di tipo *strict*: un oggetto viene inserito nel nodo piu piccolo che contiene interamente il suo rettangolo. Se attraversa il confine tra due quadranti, resta nel nodo padre. In questo modo un oggetto compare una sola volta nella struttura.

I limiti correnti sono:

- massimo 16 oggetti prima della suddivisione;
- profondita massima pari a 8;
- associazione diretta tra ID dell'oggetto e nodo che lo contiene.

## Ciclo di vita degli oggetti

La `GameScene` mantiene sincronizzato il quadtree con la scena:

1. quando nasce un oggetto, lo aggiunge;
2. quando cambia rettangolo, lo aggiorna;
3. quando viene eliminato, lo rimuove.

Per questo un oggetto deve cambiare posizione tramite `setPos()` o sostituire la geometria tramite `setRect()`: entrambi notificano la scena. Il `setSize()` della classe base modifica invece soltanto la dimensione; se una sottoclasse lo usa con il quadtree attivo deve anche garantire l'aggiornamento dell'indice, per esempio passando da `setRect()`.

## Ricerche disponibili

`queryObjects(rect)` restituisce gli oggetti che intersecano un rettangolo. `queryIntersections()` produce invece le coppie di oggetti i cui rettangoli si intersecano.

Il core usa queste operazioni per restringere il lavoro di:

- culling della vista;
- ricerca di oggetti in un punto o in un'area;
- generazione delle coppie candidate per le collisioni;
- logiche di gioco che devono interrogare una regione.

Il quadtree e una *broad phase*: lavora sui rettangoli di ingombro. Una collisione precisa tra forme diverse, o la decisione se una cella e percorribile, resta responsabilita del gioco.

## Confini della struttura

Un oggetto viene indicizzato solo se il rettangolo della radice lo contiene interamente. Questa regola e importante per mappe con portali, stanze esterne o oggetti che possono uscire temporaneamente dai confini nominali.

La soluzione e definire il rettangolo del quadtree in modo che comprenda tutte le posizioni raggiungibili, eventualmente aggiungendo un margine. Un oggetto fuori dall'indice non puo essere trovato dalle sue query; inoltre `GameScene` puo eliminare automaticamente gli oggetti che escono dal rettangolo della scena, secondo `autoKillWhenOutsideScene`.

## Quando conviene

Il quadtree e utile quando la scena contiene molti oggetti distribuiti nello spazio e le ricerche sono locali. Per scene piccole o molto dense, il costo di manutenzione puo superare il vantaggio.

L'opzione `_useQuadtree` di `GameScene` consente di confrontare facilmente i due comportamenti senza cambiare le logiche di gioco. Va attivata prima di creare gli oggetti: abilitarla quando la scena e gia popolata non inserisce retroattivamente gli oggetti esistenti.

## Sorgenti

- [`Quadtree.h`](https://github.com/abria/agpunicas/blob/main/core/Quadtree.h)
- [`Quadtree.cpp`](https://github.com/abria/agpunicas/blob/main/core/Quadtree.cpp)
- [`GameScene.h`](https://github.com/abria/agpunicas/blob/main/core/GameScene.h)
- [`GameScene.cpp`](https://github.com/abria/agpunicas/blob/main/core/GameScene.cpp)
- [`Object.cpp`](https://github.com/abria/agpunicas/blob/main/core/Object.cpp)

Prosegui con [Servizi e risorse](Core-Servizi).
