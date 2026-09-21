# Box2DPlatformer

Questo esempio conserva la struttura del [core](Core), ma affida la simulazione fisica a **Box2D 3.x** invece di risolvere le collisioni con il codice di `CustomPlatformer`. È utile per confrontare due modi di costruire un platform sopra le stesse astrazioni di scena, vista, sprite e UI.

![Schermata di Box2DPlatformer](https://raw.githubusercontent.com/abria/agpunicas/main/demo_Box2DPlatformer.png)

## Orientamento

| Modulo | Ruolo |
| --- | --- |
| `ComplexPlatformerGameScene` | Crea il mondo Box2D, esegue `b2World_Step()` a passo fisso e traduce gli eventi di contatto in chiamate di gioco. |
| `RigidObject` | Collega un oggetto renderizzabile del core a un corpo e alle forme Box2D. |
| `Player`, `Box`, `Slime` | Esempi di entità con comportamento specifico. |
| `LevelLoader`, `SpriteFactory` | Costruzione della scena e caricamento delle immagini. |

`ComplexPlatformerGameScene::updateWorld()` sostituisce l'aggiornamento fisico generico di `GameScene`: per ogni passo `_dt` avanza Box2D e legge gli eventi di inizio/fine contatto. La classe conserva comunque input, camera e rendering del core. Nella `View` l'asse Y del mondo è orientato verso l'alto (`yUp`), coerentemente con l'impostazione del livello.

## Percorso di lettura

1. [Architettura del core](Core-Architettura) e [scene e oggetti](Core-Scene-e-Oggetti).
2. [`ComplexPlatformerGameScene.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/ComplexPlatformerGameScene.cpp): creazione e avanzamento del mondo.
3. [`RigidObject.h`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/RigidObject.h) e [`RigidObject.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/RigidObject.cpp): ponte tra Box2D e core.
4. [`LevelLoader.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/LevelLoader.cpp): composizione del livello.

Le pagine di dettaglio di questo esempio verranno sviluppate nella prossima tranche.
