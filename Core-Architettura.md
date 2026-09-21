# Architettura e game loop

`Game` e il coordinatore dell'applicazione. E un singleton polimorfico: ogni progetto crea una propria sottoclasse, la registra con `Game::setInstance()` e ridefinisce almeno `init()`.

## Avvio

Una sequenza tipica e:

```cpp
agp::Game::setInstance(new MyGame());
agp::Game::instance()->init();
agp::Game::instance()->run();
```

Il costruttore di `Game` sceglie anche il sistema di rendering:

| Modalita | Finestra creata | Uso |
| --- | --- | --- |
| `Rendering::SDL` | `Window` | Rendering SDL3 normale. |
| `Rendering::SDL_CPU_SHADERS` | `CPUShaderWindow` | Post-processing eseguito sulla CPU. |
| `Rendering::SDL_OPENGL_SHADERS` | `GPUShaderWindow` | Post-processing OpenGL opzionale. |

## Un frame

```mermaid
sequenceDiagram
    participant G as Game
    participant S as Scene stack
    participant W as Window
    G->>G: processEvents()
    G->>S: update(frameTime)
    Note over S: dall'alto verso il basso<br/>fino a una scena blocking
    G->>W: render(scenes)
    W->>S: render()
    Note over S: dal basso verso l'alto
    W->>W: SDL_RenderPresent()
```

Il tempo trascorso dall'ultimo frame viene misurato e passato alle scene. `Game` calcola anche gli FPS correnti e supporta una scala temporale utile per debug e dimostrazioni.

## Stack delle scene

Le scene sono organizzate come una pila:

- `pushScene()` aggiunge una scena in primo piano;
- `popSceneLater()` richiede la rimozione in modo differito;
- `blocking()` interrompe la propagazione di update ed eventi verso le scene sottostanti;
- il rendering continua a includere le scene sottostanti, utile per menu in sovraimpressione.

Gli eventi di finestra vengono distribuiti a tutte le scene, perche un ridimensionamento puo cambiare ogni viewport. Gli altri eventi procedono dalla scena superiore verso il basso fino alla prima scena bloccante.

## Due modelli temporali

`GameScene` usa un **timestep semi-fisso**. Accumula il tempo reale e aggiorna gli oggetti con passi costanti `_dt`; questo rende piu stabile la simulazione del mondo.

`UIScene` usa invece il tempo reale del frame. Per menu, cursori e HUD e spesso preferibile una risposta immediata senza simulazione fisica.

## Estendere il ciclo

Il punto normale di estensione non e riscrivere `run()`, ma:

- ridefinire `Game::init()` per costruire le scene;
- ridefinire `GameScene::updateControls()` per i comandi;
- ridefinire `Scene::event()` per eventi specifici;
- ridefinire `Object::update()` per il comportamento degli oggetti.

In questo modo il ciclo principale rimane unico e prevedibile.

## Sorgenti di riferimento

- [`Game.h`](https://github.com/abria/agpunicas/blob/main/core/Game.h) e [`Game.cpp`](https://github.com/abria/agpunicas/blob/main/core/Game.cpp)
- [`Window.h`](https://github.com/abria/agpunicas/blob/main/core/Window.h) e [`Window.cpp`](https://github.com/abria/agpunicas/blob/main/core/Window.cpp)
- [`GameScene.cpp`](https://github.com/abria/agpunicas/blob/main/core/GameScene.cpp)
- [`UIScene.cpp`](https://github.com/abria/agpunicas/blob/main/core/UIScene.cpp)
