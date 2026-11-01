# ActionRPG

**ActionRPG** usa il [core](Core) per un gioco di ruolo d'azione con vista dall'alto. Come `CustomPlatformer`, implementa collision detection e collision response nel progetto; a differenza dei platform aggiunge dialoghi, inventario, portali e un nemico che usa pathfinding. È l'esempio migliore per seguire una funzione attraverso geometria, AI, input, UI e rendering.

![Schermata di ActionRPG](https://raw.githubusercontent.com/abria/agpunicas/main/demo_ActionRPG.png)

Per scrivere interazioni di gioco nelle tre demo con collisioni personalizzate, parti dalla guida [Usare Contact: BEGIN, STAY ed END](Contatti-BEGIN-STAY-END).

## Mappa del progetto

```mermaid
flowchart TD
    Game[Game del core] --> RPGGame
    GameScene[GameScene del core] --> RPGGameScene
    Renderable[RenderableObject del core] --> Movable[MovableObject]
    Movable --> Collidable[CollidableObject]
    Collidable --> Dynamic[DynamicObject]
    Collidable --> Static[StaticObject]
    Collidable --> Trigger
    Trigger --> Portal
    Dynamic --> Link
    Dynamic --> Enemy
    Enemy --> Soldier
    Dynamic --> NPC
    Dynamic --> Sword
    Soldier --> Pathfinding
```

| Modulo | Ruolo |
| --- | --- |
| `RPGGame`, `RPGGameScene` | Stack, input, camera, quadtree e transizioni. |
| `LevelLoader`, `SpriteFactory` | Livello JSON tramite `LevelData`; texture e sprite. |
| `MovableObject`, `CollidableObject`, `DynamicObject`, `StaticObject` | Movimento top-down, broad/narrow phase e collision response. |
| `Soldier`, `Pathfinding` | State machine e ricerca BFS su griglia. |
| `Link`, `Sword`, `NPC`, `Trigger`, `Portal` | Attacco, interazione e teletrasporto. |
| `HUD`, `Item`, `DialogBox`, `Menu` | Inventario, dialoghi e scene UI. |

`RPGGameScene` attiva il [quadtree](Core-Quadtree) per le query spaziali, comprese quelle usate nella collision detection e per l'occupazione delle celle. **Il quadtree non esegue BFS**: `Pathfinding` mantiene una griglia e calcola il prossimo waypoint. Il progetto usa `GPUShaderWindow` per gli shader condivisi e per la maschera circolare CPU dei portali; la pagina [shader del core](Core-Shader) descrive entrambi i percorsi.

## Dal `main()` al gioco

1. `main()` crea e registra `RPGGame`. Il costruttore del gioco inizializza `SpriteFactory`, `Audio` e i font opzionali; `LevelLoader` offre metodi statici e non richiede inizializzazione.
2. `RPGGame::init()` inserisce `overworld`, HUD e menu iniziale nello stack. Il menu blocca il gioco finché `New Game` non lo rimuove.
3. `LevelLoader::load("overworld")` legge `levels/overworld.json` con `LevelData` e crea la scena con parametri definiti nel C++. `loadJson(world, level)` crea personaggi, collider, portali e clipper dalle regioni JSON; le immagini di sfondo sono definite direttamente nel loader.
4. `RPGGameScene` legge i controlli, aggiorna la scena e usa il quadtree; le classi concrete applicano le regole di movimento, collisione e gameplay.

Le zone fuori dal rettangolo nominale della scena, come la casa raggiunta da un portale, restano possibili perché l'auto-eliminazione degli oggetti è disabilitata e la radice del quadtree è più ampia della mappa. La griglia di `Pathfinding`, invece, è allocata sul rettangolo nominale: i due confini non vanno confusi.

Formato, percorso e caricamento sono uniformi ai tre platformer: `levels/<name>.json`, con `core_version`, `categories` e `objects`. Dimensioni, timestep, colori, layer e grafica sono definiti nel C++. `name` compare soltanto dove serve, come sui portali da collegare. Vedi [LevelData e livelli JSON](Core-Livelli-JSON).

## Percorso consigliato

1. [Scena e risorse](ActionRPG-Scena-e-Risorse): avvio, JSON, coordinate, asset e input.
2. [Movimento e collisioni](ActionRPG-Movimento-e-Collisioni): gerarchia, OBB, SAT, quadtree e collision response.
3. [Pathfinding e NPC](ActionRPG-Pathfinding-e-NPC): griglia, BFS e state machine del Soldier.
4. [Link e gameplay](ActionRPG-Link-e-Gameplay): movimento, spada, interazione e limiti dell'esempio.
5. [UI e portali](ActionRPG-UI-e-Portali): HUD, inventario, dialoghi e teletrasporto.

Per le classi condivise parti da [architettura del core](Core-Architettura), [scene e oggetti](Core-Scene-e-Oggetti) e [quadtree](Core-Quadtree). Il [diagramma completo delle classi](ActionRPG-Diagramma-delle-classi) affianca la mappa semplificata.

## Sorgenti iniziali

- [`levels/overworld.json`](https://github.com/abria/agpunicas/blob/main/ActionRPG/levels/overworld.json)
- [`RPGGame.cpp`](https://github.com/abria/agpunicas/blob/main/ActionRPG/RPGGame.cpp)
- [`RPGGameScene.cpp`](https://github.com/abria/agpunicas/blob/main/ActionRPG/RPGGameScene.cpp)
- [`LevelLoader.cpp`](https://github.com/abria/agpunicas/blob/main/ActionRPG/LevelLoader.cpp)
- [`CollidableObject.cpp`](https://github.com/abria/agpunicas/blob/main/ActionRPG/CollidableObject.cpp)
