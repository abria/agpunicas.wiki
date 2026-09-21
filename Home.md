# Wiki di agpunicas

Questa wiki accompagna lo studio di **agpunicas**, un framework didattico per videogiochi 2D scritto in C++ e basato su SDL3.

L'obiettivo non e sostituire la lettura del codice, ma offrire una mappa: quali responsabilita ha ogni modulo, come collaborano le classi e dove inserire il codice specifico di un gioco.

## Percorso consigliato

1. [Panoramica del core](Core)
2. [Architettura e game loop](Core-Architettura)
3. [Scene, oggetti e scheduling](Core-Scene-e-Oggetti)
4. [Rendering, camera e livelli](Core-Rendering)
5. [Sprite, animazioni e testo](Core-Sprite-e-Testo)
6. [UI, overlay e clipping](Core-UI-e-Overlay)
7. [Quadtree e query spaziali](Core-Quadtree)
8. [Servizi: audio, font e singleton](Core-Servizi)
9. [Editor dei livelli](Core-Editor)
10. [Post-processing e shader](Core-Shader)

Le pagine dedicate ai tre motori di gioco verranno aggiunte in un secondo momento.

## Come leggere il progetto

Il repository e diviso in tre livelli:

| Livello | Responsabilita |
| --- | --- |
| `utils/` | Tipi geometrici, collisioni, tempo, file, funzioni SDL e altre utilita riusabili. |
| `core/` | Ciclo principale, scene, oggetti, rendering, audio, font, editor e servizi comuni. |
| Progetti di esempio | Regole di gioco, fisica, personaggi, livelli e contenuti specifici. |

Il **core non e un motore fisico**: fornisce l'infrastruttura comune sulla quale i progetti costruiscono sistemi di collisione e dinamica differenti.

## Diagramma delle classi

![Diagramma delle classi del core](https://raw.githubusercontent.com/abria/agpunicas/main/classdiagram_Core.png)

Il diagramma e utile come indice visivo. Per capire il comportamento a runtime conviene seguire prima il game loop e poi il percorso `Game -> Scene -> View -> RenderableObject -> Sprite`.

## Collegamenti

- [Repository agpunicas](https://github.com/abria/agpunicas)
- [Cartella `core`](https://github.com/abria/agpunicas/tree/main/core)
- [Cartella `utils`](https://github.com/abria/agpunicas/tree/main/utils)
- [Licenza BSD-2-Clause](https://github.com/abria/agpunicas/blob/main/LICENSE)
