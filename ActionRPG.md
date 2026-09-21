# ActionRPG

Questo esempio usa il [core](Core) per un gioco di ruolo d'azione visto dall'alto. A differenza dei due platform, il progetto definisce collisioni proprie, dialoghi, inventario, portali, nemici con inseguimento e una transizione di scena con shader CPU.

![Schermata di ActionRPG](https://raw.githubusercontent.com/abria/agpunicas/main/demo_ActionRPG.png)

## Orientamento

| Modulo | Ruolo |
| --- | --- |
| `RPGGame` e `RPGGameScene` | Stack delle scene, comandi, camera, quadtree e transizioni. |
| `CollidableObject` e derivate | Collider e risposta logica alle collisioni. |
| `Link`, `Soldier`, `Portal` | Giocatore, nemico e collegamento tra aree. |
| `Pathfinding` | Griglia di occupazione e ricerca BFS per l'inseguimento. |
| `HUD`, `DialogBox`, `Menu` | Interfaccia e scene sovrapposte. |
| `LevelLoader`, `SpriteFactory` | Dati del livello e risorse grafiche. |

`RPGGameScene` attiva il [quadtree](Core-Quadtree) per le query spaziali. La ricerca BFS appartiene però a `Pathfinding`, non al quadtree: l'indice interviene nelle verifiche di occupazione eseguite dalla scena. Il progetto usa `CPUShaderWindow` per la maschera circolare dei portali; la pagina [shader del core](Core-Shader) descrive il meccanismo generale.

## Percorso di lettura

1. [Architettura del core](Core-Architettura), [quadtree](Core-Quadtree) e [UI](Core-UI-e-Overlay).
2. [`RPGGame.cpp`](https://github.com/abria/agpunicas/blob/main/ActionRPG/RPGGame.cpp) e [`RPGGameScene.cpp`](https://github.com/abria/agpunicas/blob/main/ActionRPG/RPGGameScene.cpp).
3. [`LevelLoader.cpp`](https://github.com/abria/agpunicas/blob/main/ActionRPG/LevelLoader.cpp) e [`Pathfinding.cpp`](https://github.com/abria/agpunicas/blob/main/ActionRPG/Pathfinding.cpp).

Le pagine di dettaglio di questo esempio verranno sviluppate nella prossima tranche.
