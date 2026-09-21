# Quadtree

Il `Quadtree` è una struttura di partizionamento spaziale. Serve a ridurre il numero di oggetti da esaminare quando si cerca ciò che si trova in una zona della scena.

Senza una struttura spaziale, una ricerca deve spesso controllare tutti gli oggetti. Con il quadtree si visitano principalmente i quadranti che intersecano l'area richiesta.

L'indice **non è il contenitore principale** degli oggetti: `Scene` mantiene il vettore usato per l'update, mentre `GameScene` consulta opzionalmente il quadtree per alcune query. Questo spiega perché `objects()` senza parametri restituisce comunque tutti gli oggetti, anche quando `_useQuadtree` è attivo.

## Come organizza lo spazio

Il costruttore riceve il rettangolo che costituisce la radice. `GameScene` usa normalmente il rettangolo della scena ingrandito rispetto al centro, così da lasciare un margine per gli oggetti vicini ai bordi. Quando un nodo contiene molti oggetti, viene diviso in quattro quadranti.

```mermaid
flowchart TD
    R[Radice: intera scena]
    R --> A[Quadrante 0]
    R --> B[Quadrante 1]
    R --> C[Quadrante 2]
    R --> D[Quadrante 3]
```

L'implementazione è di tipo *strict*: un oggetto viene inserito nel nodo più piccolo che contiene interamente il suo rettangolo. Se attraversa il confine tra due quadranti, resta nel nodo padre. In questo modo un oggetto compare una sola volta nella struttura.

Quando una foglia raggiunge la soglia, viene suddivisa; gli oggetti già presenti sono ridistribuiti nei figli quando vi entrano interamente. Una mappa associa l'ID di ogni oggetto al nodo in cui si trova, rendendo possibile trovarlo per rimozione e aggiornamento. Una query visita soltanto i nodi il cui rettangolo interseca l'area richiesta e verifica gli oggetti conservati nei nodi visitati, compresi quelli rimasti nei padri.

I limiti correnti sono:

- massimo 16 oggetti prima della suddivisione;
- profondità massima pari a 8;
- associazione diretta tra ID dell'oggetto e nodo che lo contiene.

## Ciclo di vita degli oggetti

La `GameScene` mantiene sincronizzato il quadtree con la scena:

1. quando nasce un oggetto, lo aggiunge;
2. quando cambia rettangolo, lo aggiorna;
3. quando viene eliminato, lo rimuove.

`GameScene::newObject()` inoltra l'oggetto alla scena e lo inserisce nell'indice se `_useQuadtree` è attivo. `objectMoved()` aggiorna l'indice, salvo per un oggetto già marcato `killed`; `killObject()` lo rimuove. L'indice viene costruito nel costruttore di `GameScene` con `rect.scaleOnCenter(10)`: la radice è più grande della mappa nominale, ma non illimitata.

Per questo un oggetto deve cambiare posizione tramite `setPos()` o sostituire la geometria tramite `setRect()`: entrambi notificano la scena. Il `setSize()` della classe base modifica invece soltanto la dimensione; se una sottoclasse lo usa con il quadtree attivo deve anche garantire l'aggiornamento dell'indice, per esempio passando da `setRect()`.

## Ricerche disponibili

`queryObjects(rect)` restituisce gli oggetti che intersecano un rettangolo. `queryIntersections()` produce invece le coppie di oggetti i cui rettangoli si intersecano.

| Chiamata dalla `GameScene` | Con quadtree attivo | Senza quadtree |
| --- | --- | --- |
| `objects(rect)` | `queryObjects(rect)` | scansione del vettore |
| `objects(point)` | piccola query rettangolare, poi `contains(point)` | scansione con `contains(point)` |
| `isEmpty(rect)` | query rettangolare vuota/non vuota | test sui singoli oggetti |
| `objects()` | vettore completo | vettore completo |

Il core usa queste operazioni per restringere il lavoro di:

- culling della vista;
- ricerca di oggetti in un punto o in un'area;
- generazione delle coppie candidate per le collisioni, se il progetto usa l'API relativa;
- logiche di gioco che devono interrogare una regione.

Il quadtree può svolgere la *broad phase*: seleziona candidati usando i rettangoli di ingombro. La *narrow phase* applica i test di collisione precisi alle forme dei candidati e resta responsabilità del gioco; anche la percorribilità delle celle è una regola del progetto.

`queryIntersections()` è disponibile sull'oggetto `Quadtree`, ma il core non la chiama automaticamente per risolvere le collisioni. Le sottoclassi di gioco possono usare `objects(rect)` per recuperare candidati e poi applicare i propri collider. In `ActionRPG`, per esempio, `CollidableObject` usa la query spaziale, mentre `RPGGameScene::isEmpty()` considera solo gli oggetti statici per la percorribilità.

## Confini della struttura

Un oggetto viene indicizzato solo se il rettangolo della radice lo contiene interamente. Questa regola è importante per mappe con portali, stanze esterne o oggetti che possono uscire temporaneamente dai confini nominali.

La soluzione è definire il rettangolo del quadtree in modo che comprenda tutte le posizioni raggiungibili, eventualmente aggiungendo un margine. Un oggetto fuori dall'indice non può essere trovato dalle sue query; inoltre `GameScene` può eliminare automaticamente gli oggetti che escono dal rettangolo della scena, secondo `autoKillWhenOutsideScene`.

La regola di auto-eliminazione viene controllata quando un oggetto notifica uno spostamento ed esclude `_player`. Sono quindi due confini distinti: quello della scena, usato dall'opzione `autoKillWhenOutsideScene`, e quello più ampio della radice del quadtree, usato per l'indicizzazione. Un portale può portare il player fuori dalla mappa nominale senza eliminarlo, ma se lo porta fuori anche dalla radice l'indice non lo restituirà alle query, incluso il culling della `View`.

## Quando conviene

Il quadtree è utile quando la scena contiene molti oggetti distribuiti nello spazio e le ricerche sono locali. Per scene piccole o molto dense, il costo di manutenzione può superare il vantaggio.

L'opzione `_useQuadtree` di `GameScene` consente di confrontare facilmente i due comportamenti senza cambiare le logiche di gioco. Va attivata prima di creare gli oggetti: abilitarla quando la scena è già popolata non inserisce retroattivamente gli oggetti esistenti.

Il costo di una query dipende dalla distribuzione degli oggetti e dall'area interrogata; aggiornare molti oggetti mobili richiede invece rimozioni e reinserimenti. Per misurare il beneficio, confronta query e frame nelle stesse condizioni, includendo il costo degli update dell'indice. Il quadtree non rende ogni algoritmo più veloce per il solo fatto di essere acceso.

### Rapporto con il pathfinding

Il BFS non è implementato nel core: si trova in `ActionRPG/Pathfinding.cpp`. L'inizializzazione di quella griglia legge `scene()->objects()` senza filtro, quindi parte da tutti gli oggetti; le verifiche successive delle celle chiamano `scene()->isEmpty(rect)`, che `RPGGameScene` implementa tramite il quadtree e un test sugli oggetti statici. L'indice può dunque aiutare le **query di occupazione**, non la visita BFS delle celle in sé. Tenere distinti questi passaggi evita di attribuire al quadtree un'accelerazione che non fornisce.

## Sorgenti

- [`Quadtree.h`](https://github.com/abria/agpunicas/blob/main/core/Quadtree.h)
- [`Quadtree.cpp`](https://github.com/abria/agpunicas/blob/main/core/Quadtree.cpp)
- [`GameScene.h`](https://github.com/abria/agpunicas/blob/main/core/GameScene.h)
- [`GameScene.cpp`](https://github.com/abria/agpunicas/blob/main/core/GameScene.cpp)
- [`Object.cpp`](https://github.com/abria/agpunicas/blob/main/core/Object.cpp)

Prosegui con [Servizi e risorse](Core-Servizi).
