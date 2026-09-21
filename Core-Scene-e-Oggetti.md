# Scene, oggetti e scheduling

`Scene` e `Object` formano il modello base del mondo. Una scena possiede gli oggetti; ogni oggetto conosce la scena alla quale appartiene.

## Gerarchia delle scene

```mermaid
classDiagram
    Scene <|-- GameScene
    Scene <|-- UIScene
    Scene <|-- OverlayScene
    UIScene <|-- EditorScene
    UIScene <|-- EditorUI
```

### `Scene`

Offre i servizi comuni:

- contenitore degli oggetti;
- aggiunta e rimozione differite;
- query per rettangolo o punto;
- raycast e ricerca dell'intersezione piu vicina;
- scheduler associati alla scena;
- stato `visible`, `active` e `blocking`;
- inoltro di eventi e rendering tramite una `View`.

L'aggiunta e la rimozione sono differite per evitare di invalidare il vettore degli oggetti mentre lo si sta attraversando. `newObject()` inserisce in una coda; `killObject()` marca l'oggetto e la cancellazione effettiva avviene in `refreshObjects()`.

### `GameScene`

Rappresenta il mondo di gioco. Aggiunge:

- timestep semi-fisso;
- riferimento al player;
- camera manuale o agganciata al player;
- scene di sfondo e primo piano;
- quadtree opzionale;
- eliminazione opzionale degli oggetti fuori scena;
- accesso all'editor del livello.

Una sottoclasse normalmente implementa `updateControls()` e specializza il comportamento della camera o del mondo.

### `UIScene`

Aggiorna gli oggetti una volta per frame con il delta reale. E adatta a HUD e menu, dove non serve una simulazione a passo fisso.

## Ciclo di vita di un oggetto

Il costruttore di `Object` riceve una `Scene*` e registra automaticamente l'istanza:

```cpp
MyObject::MyObject(Scene* scene, const RectF& rect)
    : RenderableObject(scene, rect, Color(255, 255, 255))
{
}
```

Per rimuoverlo si usa `kill()`, non `delete`:

```cpp
if (health <= 0)
    kill();
```

Questo permette alla scena di completare in sicurezza l'iterazione corrente.

## Dati e comportamento di `Object`

Ogni oggetto possiede:

- un `RectF`, cioe posizione e dimensione nel sistema di coordinate della scena;
- un `layer` usato per l'ordine di disegno;
- un identificatore numerico;
- gli stati `freezed` e `killed`;
- il tempo trascorso e una collezione di scheduler.

Le sottoclassi ridefiniscono soprattutto `update()`, le query geometriche e `name()`. Gli spostamenti devono passare da `setPos()` o `setRect()`, perche la scena usa la notifica `objectMoved()` per aggiornare le strutture spaziali. Il `setSize()` della classe base non invia questa notifica: con il quadtree attivo, un cambio di dimensione va applicato tramite `setRect()` oppure gestito esplicitamente dalla sottoclasse.

## Scheduler

`Scheduler` esegue una funzione dopo un ritardo. Sia `Scene` sia `Object` espongono `schedule()`:

```cpp
schedule("remove", 2.0f, [this]() { kill(); });
```

L'identificatore consente di sovrascrivere un'azione; sugli oggetti, `unschedule()` permette anche di annullarla. Il parametro `loop` permette ripetizioni; `-1` indica una ripetizione indefinita.

Lo scheduler e utile per animazioni logiche, cooldown, cambi di stato e azioni differite. Non crea thread: viene aggiornato nello stesso game loop.

## Query geometriche

La scena offre:

- `objects(rect)` per i candidati che intersecano un'area;
- `objects(point)` per gli oggetti che contengono un punto;
- `raycast(line)` per tutte le intersezioni ordinate lungo un segmento;
- `raycastNearest(line)` per la prima intersezione;
- `isEmpty(rect)` per verificare se un'area e libera.

Le sottoclassi di `Object` possono ridefinire i test per usare collider piu precisi del rettangolo base.

## Sorgenti di riferimento

- [`Scene.h`](https://github.com/abria/agpunicas/blob/main/core/Scene.h) e [`Scene.cpp`](https://github.com/abria/agpunicas/blob/main/core/Scene.cpp)
- [`Object.h`](https://github.com/abria/agpunicas/blob/main/core/Object.h) e [`Object.cpp`](https://github.com/abria/agpunicas/blob/main/core/Object.cpp)
- [`GameScene.h`](https://github.com/abria/agpunicas/blob/main/core/GameScene.h)
- [`UIScene.h`](https://github.com/abria/agpunicas/blob/main/core/UIScene.h)
- [`Scheduler.h`](https://github.com/abria/agpunicas/blob/main/core/Scheduler.h)
