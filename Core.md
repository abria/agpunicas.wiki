# Panoramica del core

Il `core` e lo strato comune usato dai progetti agpunicas. Gestisce il ciclo dell'applicazione e i servizi generali, lasciando ai singoli giochi la definizione di fisica, collisioni, intelligenza artificiale e regole.

## Responsabilita principali

| Area | Classi principali | Scopo |
| --- | --- | --- |
| Applicazione | `Game`, `Window` | Avvio SDL, game loop, eventi, stack delle scene e presentazione dei frame. |
| Mondo | `Scene`, `GameScene`, `Object` | Contenimento, aggiornamento e interrogazione degli oggetti. |
| Interfaccia | `UIScene`, `OverlayScene` | Menu, HUD, livelli sovrapposti e parallasse. |
| Rendering | `View`, `RenderableObject` | Camera, viewport, culling, ordinamento per layer e disegno. |
| Immagini | `Sprite` e derivate | Texture, animazioni, composizione a tile, riempimenti e testo. |
| Query spaziali | `Quadtree` | Riduzione degli oggetti da esaminare per rendering e query geometriche. |
| Servizi | `Audio`, `Fonts`, `Scheduler`, `Singleton` | Risorse condivise e azioni differite. |
| Strumenti | `EditorScene`, `EditorUI`, `EditableObject` | Editor visuale e persistenza JSON dei livelli. |
| Post-processing | `CPUShaderWindow`, `GPUShaderWindow` | Effetti applicati al frame completo. |

## Relazioni essenziali

```mermaid
flowchart TD
    Game --> Window
    Game --> SceneStack[Stack di Scene]
    SceneStack --> Scene
    Scene --> View
    Scene --> Object
    Object --> RenderableObject
    RenderableObject --> Sprite
    Scene --> Scheduler
    GameScene --> Quadtree
    GameScene --> OverlayScene
```

La distinzione piu importante e questa:

- una `Scene` decide **quali oggetti esistono e vengono aggiornati**;
- una `View` decide **quale parte della scena viene mostrata**;
- un `RenderableObject` descrive **dove e con quali proprieta disegnare**;
- uno `Sprite` descrive **quale immagine usare e come campionarla**.

## Dipendenze

Il core usa:

- **SDL3** per finestra, eventi e rendering;
- **SDL3_image** per le immagini;
- **SDL3_mixer** per suoni e musica;
- **SDL3_ttf**, opzionale, per il testo;
- **OpenGL e GLEW**, opzionali, per `GPUShaderWindow`.

Le opzioni CMake `WITH_TTF` e `WITH_SHADERS` abilitano i moduli opzionali. Il core viene compilato come libreria statica `agpcore` e collegato dal progetto finale.

## Cosa appartiene ai progetti

Il core non conosce concetti come Mario, Link, Box2D, gravita, vita o nemici. Queste idee appartengono ai progetti concreti, che specializzano `Game`, `GameScene`, `Object` e `RenderableObject` oppure costruiscono classi nuove sopra di esse.

## Sorgenti di riferimento

- [`core/CMakeLists.txt`](https://github.com/abria/agpunicas/blob/main/core/CMakeLists.txt)
- [`core/Game.h`](https://github.com/abria/agpunicas/blob/main/core/Game.h)
- [`core/Scene.h`](https://github.com/abria/agpunicas/blob/main/core/Scene.h)
- [`core/Object.h`](https://github.com/abria/agpunicas/blob/main/core/Object.h)
