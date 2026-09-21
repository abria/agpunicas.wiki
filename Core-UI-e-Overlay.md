# UI e overlay

Il core offre due modi diversi per disegnare elementi sopra o sotto una scena di gioco:

- una `UIScene`, inserita nello stack globale delle scene;
- una `OverlayScene`, collegata direttamente a una `GameScene`.

La differenza non e soltanto grafica: cambia chi possiede la scena, come viene aggiornata e quale sistema di coordinate usa.

## UIScene

`UIScene` deriva da `Scene` ed e pensata per menu, schermate di pausa, HUD e interfacce. Usa un passo temporale variabile: a ogni frame riceve direttamente il tempo trascorso.

Essendo una scena nello stack di `Game`, puo decidere se bloccare quelle sottostanti:

- con `blocking() == true`, input e aggiornamento non raggiungono le scene sotto di essa;
- con `blocking() == false`, puo funzionare come interfaccia trasparente sopra il gioco.

Il rendering parte comunque dalle scene piu basse e arriva a quelle piu alte. Una UI non bloccante puo quindi essere disegnata sopra la scena di gioco senza fermarla.

```cpp
auto hud = new UIScene(gameScene->rect(), gameScene->pixelUnitSize());
hud->setBlocking(false);
Game::instance()->pushScene(hud);
```

## OverlayScene

`OverlayScene` appartiene a una `GameScene` e condivide il suo spazio di gioco. E adatta a sfondi, primi piani e livelli di parallasse che devono seguire la camera.

Il vettore `parallaxVel` stabilisce quanto l'overlay si muove rispetto alla camera:

- `(0, 0)`: l'immagine resta ferma;
- `(1, 1)`: segue completamente la camera;
- valori intermedi: producono l'effetto di profondita.

Con `seamless == true`, il piano viene dimensionato per poter essere ripetuto durante lo scorrimento. In questo caso lo sprite usato come sfondo deve supportare il riempimento ripetuto, normalmente tramite `FilledSprite`.

Una `GameScene` puo separare overlay di sfondo e di primo piano. In questo modo l'ordine concettuale e:

```text
overlay di sfondo -> oggetti di gioco -> overlay di primo piano -> UI
```

## Clipper

`Clipper` e un `RenderableObject` speciale che imposta un rettangolo di clipping nel renderer. Agisce sugli oggetti disegnati nei layer successivi, quindi il suo `layer` determina da quale punto della sequenza di rendering inizia il ritaglio.

Con la modalita invertita il core ridisegna dentro il rettangolo il colore e le immagini di sfondo della scena. Questo permette, per esempio, di nascondere una parte del livello o costruire una finestra visiva.

Poiche modifica uno stato globale del renderer, va posizionato consapevolmente nella sequenza dei layer.

## Quale scegliere

| Necessita | Componente |
| --- | --- |
| Menu o pausa che intercetta l'input | `UIScene` bloccante |
| HUD sopra il gioco | `UIScene` non bloccante |
| Sfondo o primo piano con parallasse | `OverlayScene` |
| Limitare il disegno a una regione | `Clipper` |

## Sorgenti

- [`UIScene.h`](https://github.com/abria/agpunicas/blob/main/core/UIScene.h)
- [`OverlayScene.h`](https://github.com/abria/agpunicas/blob/main/core/OverlayScene.h)
- [`OverlayScene.cpp`](https://github.com/abria/agpunicas/blob/main/core/OverlayScene.cpp)
- [`Clipper.h`](https://github.com/abria/agpunicas/blob/main/core/Clipper.h)
- [`GameScene.h`](https://github.com/abria/agpunicas/blob/main/core/GameScene.h)

Prosegui con [Quadtree](Core-Quadtree).
